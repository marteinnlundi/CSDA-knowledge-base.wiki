# fail2ban

Watches log files for repeated failures (e.g. SSH brute force, repeated scans) and **bans the
source IP** by inserting a temporary firewall rule. Active intrusion *prevention*, not just
detection.

## Setup
```bash
sudo apt-get install -y fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local   # edit the .local copy only
sudo nano /etc/fail2ban/jail.local
sudo systemctl restart fail2ban
```
> Never edit `jail.conf` directly — package updates overwrite it. `jail.local` overrides it and
> survives upgrades.

## Key settings (in jail.local)
- `bantime` — how long a ban lasts (e.g. `200h`). `-1` = permanent.
- `findtime` — window in which failures are counted.
- `maxretry` — failures within `findtime` that trigger a ban.
- `[sshd]` and other jails — set `enabled = true` per service to protect.

To ban repeated scans across any port you define a custom jail/filter — a good task to work
through with an AI tutor, then verify.

## Monitoring
```bash
sudo fail2ban-client status            # list active jails
sudo fail2ban-client status <jail>     # banned IPs + counters for one jail
sudo fail2ban-client set <jail> unbanip <ip>   # lift a ban (e.g. if you ban yourself)
```

## Security angle
- **Defender:** blunts automated brute force and noisy scanners; raises attacker cost.
- **Attacker:** low-and-slow attempts and rotating source IPs evade `maxretry`/`findtime`.
- **Gotcha:** aggressive rules can ban *you* — keep jump-host access in mind and know the
  `unbanip` command.

## See also
- **[Tools/ufw](Tools/ufw)** — fail2ban enforces bans via firewall rules
- **[Concepts/Intrusion-Detection](Concepts/Intrusion-Detection)**
