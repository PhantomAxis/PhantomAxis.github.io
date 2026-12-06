+++
title = 'Two different bugs, one crash report: a jump table on x86-64'
date = '2026-12-06'
draft = false
tags = ['x86-64', 'assembly', 'gdb', 'linux']
+++

**The question:** why did two different bugs give me the exact same crash report?

I learned about jump tables while studying x86-64 assembly. A jump table is one common way a compiler builds a `switch` statement: a list of code addresses, one per case. The input picks a slot, the CPU reads the address in that slot, and jumps there.

Everything works while the input stays inside the table. I wanted to see what happens when it doesn't. Memory mapping is one heck of a concept, and this is where it finally clicked for me.

## The programs

```
.intel_syntax noprefix
.global _start
.text
_start:
    mov rsi, [rsp+16]          # rsi = address of argument 1 (a string)
    movzx eax, BYTE PTR [rsi]  # eax = its first character
    sub eax, '0'               # '0'..'2' -> 0..2
    lea rbx, [rip+table]       # rbx = address of the table
    lea rcx, [rbx+rax*8]       # rcx = address of slot rax (8 bytes per slot)
    mov rdx, [rcx]             # rdx = the address stored in that slot
    jmp rdx                    # jump to it
L0: mov edi, 10
    jmp done
L1: mov edi, 11
    jmp done
L2: mov edi, 12
done:
    mov eax, 60                # exit(edi)
    syscall
.data
table:
    .quad L0, L1, L2
    .ascii "hack2028"
```

That's `jt2`. `./jt2 1` exits with 11. There is no range check, on purpose. In C, a value that matches no case just skips the `switch` (or goes to `default`; C11 draft N1570, 6.8.4.2 paragraph 5), so a compiler-built jump table needs a check in front of it. Mine has none.

I also built `jt`, a cut-down version with no input. It hardcodes the slot number, and the slot read and the jump are one instruction:

```
_start:
    lea rbx, [rip+table]
    mov rax, 0x1a3f7
    jmp QWORD PTR [rbx+rax*8]
    # L0, L1, L2, done and table: same as jt2
```

`0x1a3f7` is just a slot far past the end of the table. In runs 2 and 3 below, GDB overwrites rax with 0 before the jump, so that number doesn't matter there.

Build: `as jt2.s -o jt2.o && ld jt2.o -o jt2` (same for `jt`), GNU Binutils 2.47. Rebuilding gives the same sha256 as the binaries I ran.

All runs: AMD Ryzen 5 7520U, Linux 7.3.6-arch1-2, GDB 18.1. The table is at `0x403030` (`nm`), and the program's memory ends at `0x404000` (`info proc mappings`).

## Run 1: index -1 that isn't -1

`./jt2 /` under GDB. The character `/` is 0x2F, one below `0` (0x30), so `sub eax, '0'` computes -1.

```
Program received signal SIGSEGV, Segmentation fault.
=> 0x401016 <_start+22>:	mov    rdx,QWORD PTR [rcx]
+p/x $_siginfo.si_code
$2 = 0x1
+p/x $_siginfo._sifields._sigfault.si_addr
$3 = 0x800403028
+p/x $rax
$4 = 0xffffffff
```

I expected it to read the 8 bytes just before the table. It read `0x800403028` instead: `0x7fffffff8` bytes past the table, 8 bytes short of 32 GiB.

Why: `sub eax, '0'` is a 32-bit operation. Its result is 32-bit -1, `0xffffffff`, and in 64-bit mode **writing a 32-bit register zeroes the top 32 bits**. Every general-purpose register works this way, not only eax. So rax was `0x00000000ffffffff`, a big positive number, and `rbx + rax*8` landed far away. 8-bit and 16-bit writes don't do this; they leave the upper bits alone (Intel SDM Vol. 1, 3.4.1.1, order no. 325462-093, September 2026). My test:

```
mov rbx, -1
mov ebx, 5      # 32-bit write
mov rcx, -1
mov cx, 5       # 16-bit write
```

```
+stepi 4
+p/x $rbx
$1 = 0x5
+p/x $rcx
$2 = 0xffffffffffff0005
```

si_code 1 is `SEGV_MAPERR`, "address not mapped to object" (`/usr/include/asm-generic/siginfo.h:227`). `0x800403028` isn't in any mapping. It crashed on the slot read (`mov rdx,[rcx]`), not on the `lea` before it, because `lea` only computes an address and never touches memory. And it never reached the jump.

A page fault tells you the bad address because the CPU saves it (in the CR2 register) and the kernel reads it from there: `read_cr2()` ([`arch/x86/mm/fault.c:1497`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/arch/x86/mm/fault.c?h=v7.3.4#n1497), v7.3.4). That line also has a FRED branch; my CPU has no `fred` flag in `/proc/cpuinfo`, so `read_cr2()` is what runs.

## Runs 2 and 3: two bugs, one report

On a CPU with 48-bit addresses, bits 47 to 63 of an address must all be equal: all 0s or all 1s. That is a *canonical* address (Intel SDM Vol. 1, 3.3.7.1, order no. 325462-093, September 2026; AMD64 APM Vol. 2, 1.1.3 "Canonical Address Form", pub. 24593 rev. 3.46). My CPU reports `48 bits virtual` in `/proc/cpuinfo`.

In `jt` I stopped at the `jmp` and planted bad values with GDB. The program never makes these values itself.

Run 2, **bad slot address**: the slot itself is non-canonical.

```
break *0x40100e
run
set $rbx = 0x800000000000
set $rax = 0
stepi
```

Run 3, **bad target**: the slot is fine (real table memory), but the address *in* it is non-canonical.

```
break *0x40100e
run
set {long}0x403030 = 0x4141414141414141
set $rbx = 0x403030
set $rax = 0
stepi
```

| | Run 2 (bad slot) | Run 3 (bad target) |
|---|---|---|
| rip | `0x40100e` (the jmp) | `0x40100e` (the jmp) |
| si_code | `0x80` | `0x80` |
| si_addr | `0x0` | `0x0` |

Same report. Before I read run 2's output, I predicted si_addr = `0x800000000000`. I was wrong: it was `0x0`.

What I observed: SIGSEGV, si_code `0x80`, si_addr `0`. What I infer from the manuals and the kernel source: a general protection fault, not a page fault. A non-canonical address never reaches the page tables. The JMP page in the Intel manual lists both cases under "64-Bit Mode Exceptions": "#GP(0) If a memory address is non-canonical. If target offset in destination operand is non-canonical." (Intel SDM Vol. 2A, JMP, p. 3-503, order no. 325383-089, October 2025). AMD's manual says the same for my CPU: "The target offset exceeded the code segment limit or was non-canonical" (AMD64 APM Vol. 3, JMP (Near), p. 209, pub. 24594 rev. 3.39). My runs are on AMD only; I haven't tested Intel. A GP fault saves no address. In the kernel, a user-mode GP fault ends in `force_sig(SIGSEGV)` with no address ([`arch/x86/kernel/traps.c:911`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/arch/x86/kernel/traps.c?h=v7.3.4#n911), called from `exc_general_protection` at [:945](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/arch/x86/kernel/traps.c?h=v7.3.4#n945), v7.3.4). si_code `0x80` is `SI_KERNEL`, "sent by the kernel from somewhere" (`siginfo.h:175`).

I also had a rule in my head: "if rip stays on the jmp, the slot read failed; otherwise it would have jumped." Run 3 broke it. The slot read worked, and rip still stayed on the jmp, because the CPU checks the target before jumping.

## Runs 4 and 5: split the jump, and the report talks again

Run 4: `./jt2 3`. Slot 3 is one past the end of the table. It holds the 8 bytes of `"hack2028"`. No GDB tricks this time.

```
=> 0x401019 <_start+25>:	jmp    rdx
+p/x $_siginfo.si_code
$2 = 0x80
+p/x $_siginfo._sifields._sigfault.si_addr
$3 = 0x0
+p/x $rcx
$4 = 0x403048
+p/x $rdx
$5 = 0x383230326b636168
```

The slot read worked, and rdx holds the text "hack2028" as a little-endian number. Bits 63 to 47 are `00111000001100100`, mixed, so it's non-canonical, and the `jmp rdx` faults. My input picked which 8 bytes became the jump target.

Run 5: the other half. A non-canonical **slot** address in `jt2`, planted with GDB like run 2:

```
break *0x401016
run 1
set $rcx = 0x800000000000
stepi
```

```
=> 0x401016 <_start+22>:	mov    rdx,QWORD PTR [rcx]
+p/x $_siginfo.si_code
$2 = 0x80
+p/x $_siginfo._sifields._sigfault.si_addr
$3 = 0x0
```

| jt2 run | What was bad | si_code | si_addr | Crashing instruction |
|---|---|---|---|---|
| 5 | slot address (planted) | `0x80` | `0x0` | `mov rdx,[rcx]` |
| 4 | target address (from input) | `0x80` | `0x0` | `jmp rdx` |

Same si_code, same si_addr, but now the crashing instruction tells you which part failed.

## tl;dr

- **si_code 1 with a real si_addr:** a page fault. The address is right there. In my runs, it came from a bad slot address, so compare it to `rbx + rax*8`.
- **si_code 0x80 with si_addr 0:** in my runs, a non-canonical address. The report can't tell you if it was the slot or the target. Compute the slot address from the registers; if it's fine, read the slot (`x/gx`), and the target is your answer.
- **Out-of-range index on a jump table:** the index picks *which 8 bytes become a jump target*. A 32-bit -1 isn't -1 in a 64-bit address.
- If you write it yourself, split the load and the jump. Then the crashing line tells you which part broke.
