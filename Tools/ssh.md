# ssh

Secure remote shell — the standard way to reach lab machines, often **through a jump host**
(see **[Concepts/Jump-Host](Concepts/Jump-Host)**).

### Basic connect
```text
ssh <user>@<target-ip>
```
**What it does:** opens an encrypted interactive session on a remote host.
**Security use:** legitimate remote admin; also the most common lateral-movement channel.

### Connect through a jump host
```text
ssh -J <user>@<jump-host-ip> <user>@<target-ip>
```
**What it does:** transparently proxies the connection through a bridge host (`-J`).
**Security use:** matches the segmented-network model where the target is only reachable via the jump host.

### Detection / defence
- ssh logins are logged (see **[Logs & Auditing](Linux/Logs-and-Auditing)**).
- Prefer key-based auth, disable root login, restrict source IPs, and monitor for brute force.
