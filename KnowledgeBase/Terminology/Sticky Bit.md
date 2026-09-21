# Sticky Bit

> [!NOTE]
> **TLDR**
> A [Unix permission bit](https://en.wikipedia.org/wiki/Sticky_bit) that stops users deleting each other's files inside a shared, world-writable directory. The lecture notes it's "becoming obsolete" — but it's exactly why `/tmp` doesn't turn into a free-for-all.

## Definition

A Unix permission bit that stops users deleting each other's files in a shared directory (e.g. `/tmp`), even though that directory itself is writable by everyone.

## Why `/tmp` needs it

`/tmp` is always writable by any process — that's *useful* (it's how an attacker with limited access might stage a downloaded tool, for instance — see [[Lab 01 - Linux Command Line and Living off the Land]]) but also *risky*, since without the sticky bit, any user could delete or overwrite any other user's temporary files in the same directory. The sticky bit narrows "everyone can write here" down to "everyone can write here, but only the owner (or root) can delete their own files."

## See also

- [[UID, GID and EUID]] · [[Setuid and Setgid]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
