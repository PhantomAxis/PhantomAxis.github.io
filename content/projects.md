+++
title = 'Projects'
description = "Achilles, a Rust tool I'm building for running recon tools under a bug bounty program's rules."
hideMeta = true
ShowPostNavLinks = false
+++

## Achilles

**In progress.** Rust, Linux. The code is private for now.

### The problem

Bug bounty programs set rules: which hosts you may test and, in some programs, how fast you may send requests and which header must identify you. Each recon tool has its own settings for this. One careless command can break the rules.

### How it works

This is the full design. Only part of it is built.

You put the program's rules in one file. Achilles runs your tool in a sandbox with no network of its own. The only way out is a proxy that:

- checks the hostname and the IP address it resolves to
- applies one rate cap across every tool in the run
- checks for the required header
- logs what it allowed and refused

HTTPS limits this. The proxy can't read headers or count requests inside encrypted traffic. So the plan is to cap new connections, and to check each tool's header against a local test server before the real run.

### What works today

- `achilles run --roe <file> -- <command>` checks the rules file, runs the command and returns its exit code. Achilles doesn't pass the command through a shell.
- The rules file is checked strictly. Unknown keys, empty values and IP ranges wider than /16 (IPv4) or /48 (IPv6) are refused, and the command doesn't run.
- I tested it with hostile rules files. A named pipe made it hang. Escape codes in a bad file could write to my clipboard through the error message. Both are fixed and have tests.

**Not built yet:** the sandbox, the proxy, the rate cap, the header check and the log entries. Commands still run with full network access, so it isn't ready for real targets.

### What's next

- Finish the security review of the rules file loader.
- Build the sandbox and the proxy.
- Measure it in my own lab: how many out-of-scope connections get through with and without Achilles.
