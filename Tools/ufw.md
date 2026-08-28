# ufw (Uncomplicated Firewall)

A front-end for Linux `iptables`/`nftables`. Manages host firewall rules with simple commands
and feeds firewall logs to detectors like **[psad](Tools/psad)**.

## Core usage
```bash
sudo ufw status numbered           # list rules with index numbers
sudo ufw allow <port>/tcp          # permit a port
sudo ufw allow from <ip> to any port 22   # permit a port from one source only
sudo ufw delete <n>                # remove rule number n
sudo ufw reload                    # apply changes
```

## Logging (needed for psad)
```bash
sudo ufw logging on
sudo ufw logging medium            # low | medium | high | full
```
Logs land in `/var/log/ufw.log` (and syslog), which **[psad](Tools/psad)** parses for scans.

## Rule ordering — the key security point
> ufw matches rules **top → down and stops at the first match** (first-match-wins).
> A *specific* ALLOW must sit **above** a *general* DENY. Put a blanket
> `DENY 22 from Anywhere` first and it matches every SSH packet — the later
> jump-host ALLOW is never evaluated, locking you out. **Specific before general.**

## Security angle
- **Defender:** reduce **[attack surface](Concepts/Attack-Surface)** by closing unused ports;
  log the rest for detection.
- **Attacker:** an open, unexpected port is a foothold — egress rules also matter, since a
  strict inbound policy (only `22`) defeats naive reverse shells.

## See also
- **[Tools/psad](Tools/psad)** — consumes ufw logs
- **[Tools/fail2ban](Tools/fail2ban)** — bans IPs by writing firewall rules
- **[Concepts/Attack-Surface](Concepts/Attack-Surface)**
