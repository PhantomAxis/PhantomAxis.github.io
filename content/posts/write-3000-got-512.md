+++
title = "I asked write() for 3000 bytes and got 512. Why wasn't that an error?"
date = '2026-12-17'
draft = false
tags = ['x86-64', 'assembly', 'linux', 'syscalls']
+++

**The question:** I asked `write()` to write 3000 bytes. It wrote 512 and reported success. Why wasn't that an error?

In late November I was practising the `write` syscall in assembly, writing to a file. I ran my program under a file size limit to see what would happen. I didn't save the output, and by the time I came back to it I'd forgotten the result. So I ran everything again, and wrote down a prediction before each run.

## The program

`w` writes 3000 capital A's to stdout. If `write()` takes only part of them, it loops and sends the rest.

```
.intel_syntax noprefix
.global _start
.text
_start:
    lea rsi, [rip+buf]
    mov edx, 3000
again:
    mov eax, 1
    mov edi, 1
    syscall
    test rax, rax
    jle fail          # error, or no progress
    add rsi, rax      # skip what was written
    sub rdx, rax      # that many fewer left
    jnz again
    jmp success
fail:
    mov edi, 1
    mov rax, 60
    syscall
success:
    mov edi, 0
    mov rax, 60
    syscall
.data
buf: .fill 3000, 1, 0x41
```

Build: `as w.s -o w.o && ld w.o -o w`, GNU Binutils 2.47. Rebuilding gives the same sha256 as the binary I ran.

All runs: Linux 7.3.8-arch1-1, zsh 5.9.2, strace 7.3, AMD Ryzen 5 7520U. Man pages are from Linux man-pages 6.20. I trimmed the strace output below, and left the option that saves it to a file out of the commands.

With no limit there's nothing to see: one `write()`, it returns 3000, exit status 0.

## What I expected

Then I set a file size limit with `ulimit -f 1`. In zsh that's one 512-byte block ([`zshbuiltins(1)`, `ulimit -f`](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html#index-ulimit)).

I thought the limit was how much I could write *at a time*. So I expected the 3000 bytes to be split into chunks, the way network data is split into packets: five writes of 512, one of 440, all 3000 bytes in the file, exit status 0.

Just before looking at the output, I changed my mind: one write, 512 bytes in the file, and some "no storage" code. Closer, but still wrong.

## Run 1: the limit, with a loop

```
strace -e trace=execve,setrlimit,prlimit64,write,exit zsh -f -c 'ulimit -f 1; exec ./w > out.txt'
```

```
prlimit64(0, RLIMIT_FSIZE, {rlim_cur=512, rlim_max=RLIM64_INFINITY}, NULL) = 0
execve("./w", ["./w"], 0x7ffdc972e1e0 /* 77 vars */) = 0
write(1, "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"..., 3000) = 512
write(1, "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"..., 2488) = -1 EFBIG (File too large)
--- SIGXFSZ {si_signo=SIGXFSZ, si_code=SI_USER, si_pid=53003, si_uid=1000} ---
+++ killed by SIGXFSZ (core dumped) +++
```

`out.txt` has 512 bytes, and the exit status is 153.

**The limit isn't how much I can write at a time. It's how big the file can get.** [`setrlimit(2)`](https://man7.org/linux/man-pages/man2/setrlimit.2.html#DESCRIPTION), under `RLIMIT_FSIZE`, calls it "the maximum size in bytes of files that the process may create". More exactly, it's about position: if a write starts at or past the limit, the kernel refuses it; if it starts before the limit but would run past it, the kernel cuts it short there ([`fs/read_write.c:1721`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/read_write.c?h=v7.3.8#n1721), v7.3.8).

The first `write()` started at position 0, so it put in as much as would fit: 512 bytes. That's a success. [`write(2)`](https://man7.org/linux/man-pages/man2/write.2.html#DESCRIPTION) says the number of bytes written "may be less than count", and lists this limit as one of the reasons.

The second `write()` asked for the other 2488, starting at position 512. That's already at the limit, so that one was the error.

## Run 2: the same, but ignore the signal

That second write caused two things, and I mixed them up at first:

- **EFBIG** is an error code, "File too large" ([`write(2)`, ERRORS](https://man7.org/linux/man-pages/man2/write.2.html#ERRORS)). It's what `write()` comes back with, like EBADF or ENOENT. In rax it's -27 ([`fs/read_write.c:1723`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/read_write.c?h=v7.3.8#n1723); EFBIG is 27 in `errno-base.h:31`), and strace shows it as `-1 EFBIG`. It does nothing unless the program checks it.
- **SIGXFSZ** is a signal, "File size limit exceeded" ([`signal(7)`, "Standard signals"](https://man7.org/linux/man-pages/man7/signal.7.html#DESCRIPTION)). The kernel sends it to the process. If the program does nothing about it, the default action is to kill the process and dump core.

That's where 153 comes from: the shell reports 128 plus the signal number ([`zshmisc(1)`, "Simple Commands & Pipelines"](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html#Simple-Commands-_0026-Pipelines)), and SIGXFSZ is 25 on x86 (`signal(7)`, "Signal numbering for standard signals"). I ran everything under strace, which ends the same way as the program it traces, so the status is still `w`'s ([`strace(1)`, DIAGNOSTICS](https://man7.org/linux/man-pages/man1/strace.1.html)).

One thing in the trace looks wrong: `si_code=SI_USER`. That normally means someone called `kill()`, and nobody did. The kernel sends this signal without any extra details, and a signal like that gets labelled SI_USER, with the pid of the process that was running: `w` itself ([`kernel/signal.c:1116`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/signal.c?h=v7.3.8#n1116)).

To see the error without the kill, I ran it again under the same strace command, but ignored the signal first. An ignored signal stays ignored across `exec` ([`execve(2)`, "Effect on process attributes"](https://man7.org/linux/man-pages/man2/execve.2.html#DESCRIPTION)).

```
zsh -f -c 'trap "" XFSZ; ulimit -f 1; exec ./w > out.txt'
```

```
write(1, "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"..., 3000) = 512
write(1, "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"..., 2488) = -1 EFBIG (File too large)
--- SIGXFSZ {si_signo=SIGXFSZ, si_code=SI_USER, si_pid=64175, si_uid=1000} ---
exit(1)                                 = ?
+++ exited with 1 +++
```

strace still shows the signal, but `w` survived it, reached its own `fail` path and exited with 1.

## Run 3: take the loop away

Then I deleted one line, `jnz again`, and called the result `w1`. It still checks for errors. It just doesn't notice a short count. The signal is back to its default.

```
zsh -f -c 'ulimit -f 1; exec ./w1 > out.txt'
```

```
write(1, "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"..., 3000) = 512
exit(0)                                 = ?
+++ exited with 0 +++
```

There's no second `write()`, so nothing fails. No error, no signal, exit status 0, and 2488 bytes are gone.

| Run | Program | Bytes in the file | How you find out |
|---|---|---|---|
| 1 | loop | 512 | killed by SIGXFSZ, status 153 |
| 2 | loop, signal ignored | 512 | EFBIG, status 1 |
| 3 | no loop | 512 | you don't, status 0 |

The loop can't get the rest of the data in here, because the file is already at the limit. What it does is make the second `write()` happen, and that's the one that tells you.

## Does the limit apply everywhere?

I ran `w` with the same limit, but with stdout going somewhere other than a file.

| stdout | First `write()` returns | Exit status |
|---|---|---|
| file | 512 | 153 |
| terminal | 3000 | 0 |
| pipe to `wc -c` | 3000 | 0 |

I got the terminal wrong too: I predicted the same EFBIG and signal as with the file. My reading is that a terminal or a pipe has no file size to limit. I saw the limit not apply, but I haven't traced the reason in the kernel source.

**If you try this in bash, expect 1024, not 512.** Bash counts `ulimit -f` in 1024-byte units unless it's in posix mode ([Bash manual, `ulimit`](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html#index-ulimit), or `help ulimit`). In bash 5.3.20 my first `write()` returned 1024.

## tl;dr

- **A short write is a success.** `write()` returns how many bytes it took. If something is still in the way, the error shows up on the next call.
- **Compare the return value with what you asked for.** Checking only for a negative number misses this. If it's short, write the rest, or report a failure.
- **Exit status 0 only means the program thinks it went fine.** In run 3, 2488 of 3000 bytes were lost and the status was still 0. If that file were a log or a backup, you'd find out when you needed it.
