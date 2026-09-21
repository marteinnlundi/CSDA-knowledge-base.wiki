# ssh

[SSH](https://en.wikipedia.org/wiki/Secure_Shell) is the encrypted remote-login protocol used for every piece of lab access in this course. Because lab targets sit behind a [[Jump Host]] and are not directly reachable, the way you invoke `ssh` matters — this page covers the three patterns used across the labs.

## Pattern 1 — two-hop login

The straightforward way to reach a target behind a jump host: log in to the jump host first, then log in again from there to the target.

```bash
ssh <user>@<jump-host-ip>
ssh <user>@<target-ip>
```

## Pattern 2 — ProxyJump, in one command

`-J` tells `ssh` to tunnel the connection through an intermediate host automatically, without a separate manual hop:

```bash
ssh <user>@<target-ip> -J <user>@<jump-host-ip>
```

## Pattern 3 — SOCKS proxy tunnel

Used in [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]] to point a local tool (like [[OWASP ZAP]]) at a target through the jump host, without that tool needing to know anything about SSH:

```bash
ssh -D 1080 <user>@<jump-host-ip>
```

`-D` opens a local SOCKS proxy on port 1080; traffic sent through it is tunnelled out via the jump host.

> [!TIP]
> **Local SSH config can silently break password login**
> A `Host *` block in your own `~/.ssh/config` that forces `PasswordAuthentication no` will make password login fail — often with a confusing "No more auth methods" rather than a clear error, because it also disables interactive fallback. Force it explicitly if you hit this:
> ```bash
> ssh -F /dev/null -o PubkeyAuthentication=no -o PreferredAuthentications=password <user>@<jump-host-ip>
> ```

## See also

- [[Jump Host]] — what a jump host is and why labs are structured this way
- How to Connect Through a Jump Host (ProxyJump)
- [[netcat]] — often paired with `ssh` access for setting up a [[Reverse Shell]]
- Labs: [[Lab 01 - Linux Command Line and Living off the Land]] · [[Lab 03 - Web App, SQL Injection and Reverse Shell]] · [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
