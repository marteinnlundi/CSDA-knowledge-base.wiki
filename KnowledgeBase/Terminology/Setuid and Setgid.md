# Setuid and Setgid

> [!NOTE]
> **TLDR**
> [setuid](https://en.wikipedia.org/wiki/Setuid) makes a program run with the **file owner's** privilege instead of the caller's, regardless of who executes it. Setting it on a root-owned binary is strongly discouraged — and hunting for stray setuid-root binaries is a real, common privilege-escalation and backdoor-detection technique.

## Definition

Sets the effective user/group ID a program runs as to somebody else — typically the file's owner — instead of the caller's own ID. Shown as an `s` in a file listing (e.g. `rwsr-xr-x`).

```bash
chmod 4755 <filename>       # set setuid via octal mode
chmod u+s <filename>        # equivalent, symbolic form
```

`setuid root` is especially discouraged on shell or Python scripts, since the script's contents can potentially be edited between the permission check and execution.

## Hunting for setuid-root binaries — a real attacker (and defender) technique

```bash
find . -user root -perm -4000 -exec ls -ldb {} \;
```

Attackers sometimes leave a setuid-root binary in place as a hidden backdoor for later access — this exact search is a common "easy stage" in Capture the Flag contests, and it's a legitimate defensive check to run on any host you administer. See [[How to Find Setuid Backdoors on Linux]] for the full walkthrough, and [[Lab 01 - Linux Command Line and Living off the Land]]'s privilege-escalation bonus section, which uses this exact technique.

## See also

- [[UID, GID and EUID]] · [[Sticky Bit]] · [[Linux Privilege Escalation]]
- [[chmod, setuid and setgid]] · [[How to Find Setuid Backdoors on Linux]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
- Lab: [[Lab 01 - Linux Command Line and Living off the Land]]
