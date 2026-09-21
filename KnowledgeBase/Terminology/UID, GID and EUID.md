# UID, GID and EUID

> [!NOTE]
> **TLDR**
> Every Unix process carries at least three [user identifiers](https://en.wikipedia.org/wiki/User_identifier) — Real, Effective, and Saved — plus group equivalents. The **Effective UID (EUID)** is the one the kernel actually checks for access decisions.

## Definitions

- **UID (User Identifier)** — identifies the user a process belongs to.
- **GID (Group Identifier)** — puts a UID into one or more groups.
- **RUID (Real UID)** — who actually started the process.
- **EUID (Effective UID)** — what's actually checked for access control decisions. This is the one [[Setuid and Setgid|setuid]] changes.
- **SUID (Saved UID)** — a saved copy the process can revert to after temporarily dropping privilege.

## Checking a process's IDs

```bash
ps -eo pid,euid,ruid,suid
```

## Why the Real/Effective split exists

It lets a process temporarily run with elevated (or reduced) privilege without permanently losing track of who actually launched it — the classic use case is a [[Setuid and Setgid|setuid]] binary that needs root briefly (e.g. to bind a low-numbered port) and then can drop back down.

## See also

- [[Setuid and Setgid]] · [[Access Control List vs Capability]] · [[Sticky Bit]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
- Lab: [[Lab 01 - Linux Command Line and Living off the Land]]
