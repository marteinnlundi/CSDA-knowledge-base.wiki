# fail2ban

[fail2ban](https://en.wikipedia.org/wiki/Fail2ban) is an intrusion-**prevention** tool: it watches log files for repeated failed login attempts (or other misbehaviour) and actively bans the offending IP via the firewall, rather than just alerting on it like [[psad]] or a network IDS does.

## Setup

```bash
apt-get install fail2ban
cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local   # never edit jail.conf directly
nano /etc/fail2ban/jail.local                         # set the ban time
systemctl restart fail2ban
```

> [!WARNING]
> **Never edit jail.conf directly**
> Configuration changes go in `jail.local`, which overrides `jail.conf` — this survives package updates that would otherwise overwrite your edits.

## Quick reference

| Command | Effect |
|---|---|
| `fail2ban-client status` | Show currently active jails |
| `fail2ban-client status <jail>` | Show ban status for a specific jail |

A default `jail.local` bans repeated SSH login failures; extending it to catch repeated scans across *any* port takes additional jail configuration.

> [!TIP]
> **Context**
> This is the tool responsible for locking students out of the shared jump host in [[Lab 01 - Linux Command Line and Living off the Land]] after too many failed logins — a live demonstration of what it's for before you configure it yourself in [[Lab 02 - Firewall Monitoring, IDS and Honeypots]].

## See also

- [[ufw]] · [[psad]] · [[Host IDS Tools (OSSEC and Samhain)]]
- Reading: [[Week 02 - Scanners Live in Vain]]
- Labs: [[Lab 01 - Linux Command Line and Living off the Land]] · [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
