# Jump Host

A **jump host** (bastion) is a hardened machine that bridges network segments. Users cannot
reach the inner network directly; they log in to the jump host, then reach internal machines
from there.

## Why it exists
- Segments networks so sensitive machines are not directly exposed.
- Centralises and monitors privileged access (all admin traffic passes one controlled point).

## In practice
```text
ssh -J <user>@<jump-host-ip> <user>@<target-ip>
```
You authenticate to the jump host, and it proxies you to the internal target.

## Security angle
- **Defender:** one place to log, patch, and watch. Harden it heavily.
- **Attacker:** compromising the jump host unlocks the segment behind it — high-value target.

See **[Tools/ssh](Tools/ssh)**.
