# chmod, setuid and setgid

[`chmod`](https://en.wikipedia.org/wiki/Chmod) changes a file's Unix permission bits, including the [[Setuid and Setgid]] bits that make a program run with its *owner's* privileges rather than the caller's. This page covers the command syntax; see [[Setuid and Setgid]] for why the mechanism exists and [[Linux Privilege Escalation]] for how it gets abused.

## Quick reference

| Command | Effect |
|---|---|
| `chmod 4755 <file>` | Set the setuid bit (numeric form — the leading `4`) plus `rwxr-xr-x` |
| `chmod u+s <file>` | Set the setuid bit (symbolic form) |
| `chmod g+s <file>` | Set the setgid bit |
| `find . -user root -perm -4000 -exec ls -ldb {} \;` | Find setuid-root files under the current directory |

A setuid file shows an `s` in place of the owner's execute bit in `ls -l` output.

## Example commands

Grant setuid root on a file — **use with caution**, especially on shell scripts:

```bash
chmod 4755 <file>
# or, equivalently:
chmod u+s <file>
```

Hunt for setuid-root binaries — a classic first move for both attackers planting a backdoor and defenders/CTF players looking for one:

```bash
find . -user root -perm -4000 -exec ls -ldb {} \;
```

> [!WARNING]
> **setuid root is discouraged**
> `setuid root` is strongly discouraged, especially on shell or Python scripts — the underlying file can be edited, and the interpreter itself may offer an escape hatch to a shell with the inherited elevated privilege. It's a genuine backdoor technique: an attacker who already has root can leave a setuid-root binary behind to regain privilege later without needing to escalate again. This is common enough to appear as an "easy stage" in Capture the Flag contests.

See **How to Find Setuid Backdoors on Linux** for the full enumeration workflow.

## See also

- [[Setuid and Setgid]] — what the bit means and why it exists
- [[Linux Privilege Escalation]] — how setuid binaries get abused
- [[UID, GID and EUID]] — the identifiers the kernel actually checks
- How to Find Setuid Backdoors on Linux
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
