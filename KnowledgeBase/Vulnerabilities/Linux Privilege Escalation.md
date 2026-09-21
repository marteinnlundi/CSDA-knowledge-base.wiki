# Linux Privilege Escalation

> [!NOTE]
> **TLDR**
> The attacker's goal on Unix is root. The classic path in is a misused [[Setuid and Setgid|setuid]] binary; a common *backdoor* is a setuid-root binary an attacker leaves behind after breaking in the first time.

## Hunting for setuid-root binaries

A single command finds every setuid-root file on the system:

```bash
find . -user root -perm -4000 -exec ls -ldb {} \;
```

This is presented in lecture as a genuinely dual-use technique: a defender runs it to audit what shouldn't be there, and an attacker runs it to find (or leave) an easy way back in. It's common enough as an "easy stage" in Capture the Flag contests that it's worth checking as a matter of habit on any box you get a foothold on. See [[How to Find Setuid Backdoors on Linux]] for the fuller enumeration workflow.

## Why an attacker leaves a setuid binary behind

Once an attacker has root once, dropping a setuid-root copy of `/bin/bash` (or similar) somewhere quiet means they can regain root instantly next time, without needing to re-exploit anything — a persistence mechanism hiding in plain sight as a permission bit.

## Other common vectors

- **`/tmp` writability** — `/tmp` is writable by any process on the system by default. An attacker with any foothold can copy a program in (needing only a compiler to build it locally, or execute permission to run a copied binary — or fall back to a shell like `bash`/`csh`/`tcsh` if neither is available). It's also just worth *looking* in `/tmp`: all sorts of artefacts (temp fingerprints, torrent files, forgotten scripts) get dumped there.
- **Macro / `system()` escape vectors** — applications that support macros or shell out via calls to `system()` (Word, Excel, and equivalents) can be used to escape to a shell (`vi`, `ed`, etc.); the resulting child process inherits the parent's privileges, and can chain into further known bugs from there.
- **Shared libraries** (`.so` files) — a writable or hijackable shared library gets loaded, and executed, by anything that links against it.

## Defences

- Minimise setuid-root binaries to the smallest possible set; audit regularly with the `find` command above.
- Restrict who can write to directories a privileged process might load code or config from.
- Keep macro-capable software patched and macros disabled by default.

## See also

- [[Setuid and Setgid]] · [[chmod, setuid and setgid]] · [[UID, GID and EUID]]
- [[How to Find Setuid Backdoors on Linux]]
- [[Windows Privilege Escalation]] — the equivalent problem on the other major OS family
- Reading: [[Week 03 - Access Control and Privilege Escalation]] · Lab: [[Lab 01 - Linux Command Line and Living off the Land]]
