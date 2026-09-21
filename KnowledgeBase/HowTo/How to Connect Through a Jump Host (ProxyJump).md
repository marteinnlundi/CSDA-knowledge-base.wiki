# How to Connect Through a Jump Host (ProxyJump)

> [!NOTE]
> **Goal**
> Reach a private target machine that's only reachable via a [[Jump Host]] — the access pattern used throughout every lab in this course.

## The two-hop pattern

Log in to the bastion first, then hop from there to the actual target:

```bash
ssh <user>@<jump-host-ip>      # log in to the jump host
ssh <user>@<target-ip>         # from there, hop to the inner target
```

## The one-line ProxyJump form

`ssh` can do both hops in a single command with `-J`:

```bash
ssh <user>@<target-ip> -J <user>@<jump-host-ip>
```

> [!TIP]
> **Gotcha — local SSH config can silently break password login**
> A `Host *` block in your local `~/.ssh/config` that forces `PasswordAuthentication no` will make password-based login **silently fail** ("No more auth methods") for every host, including a jump host that genuinely expects a password. Override it explicitly:
> ```bash
> ssh -F /dev/null -o PubkeyAuthentication=no -o PreferredAuthentications=password <user>@<jump-host-ip>
> ```

## SOCKS tunnel form (for GUI tools like OWASP ZAP)

When a graphical tool needs to reach the target network through the jump host, open a SOCKS proxy instead of a direct shell hop:

```bash
ssh -D 1080 <user>@<jump-host-ip>
```

Point the tool's proxy settings (e.g. ZAP's Network/Local Servers settings) at `localhost:1080`.

## See also

- [[Jump Host]] · [[ssh]]
- Labs: [[Lab 01 - Linux Command Line and Living off the Land]] · [[Lab 02 - Firewall Monitoring, IDS and Honeypots]] · [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
