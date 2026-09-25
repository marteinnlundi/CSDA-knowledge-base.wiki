# How to Harden a Linux Host (Baseline Checklist)

> [!NOTE]
> **Goal**
> The lecture's own worked example of [[Defence in Depth|defence in depth]] applied to a single local machine — a concrete, ordered checklist rather than an abstract principle.

## The checklist

1. **Update the OS and all packages** — and keep updating; this isn't a one-time step.
2. **Set permissions on all user directories.**
3. **Audit suid-root executables** — see [[How to Find Setuid Backdoors on Linux]].
4. **Set up `iptables` rules** — avoid having too many rules, and make sure every rule that exists is actually valid (stale or contradictory rules are worse than none).
5. **Harden `ssh` configuration** — see [[ssh]].
6. **Check for weak passwords**; enable account lockout after repeated failed password attempts.
7. **Periodically scan for rootkits.**
8. **Enable accounting** — a periodic report of user activity (see below).
9. **Add `.login` / `.logout` scripts on all accounts** (see the tricks below).
10. **Enable [[fail2ban]].**

## Turn on Linux process accounting

Process accounting logs every command executed on the machine — independent of shell history, which a user can clear.

```bash
apt-get install acct
sudo /usr/sbin/accton on
```

Logs land in `/var/log/account`. Query them with:

| Command | Effect |
|---|---|
| `sa` | Summarise accounting records |
| `last` | Show login history |
| `lastcomm` | Show recently executed commands |

## Tricks worth knowing

- **`PROMPT_COMMAND`** — a bash environment variable evaluated before every primary prompt is printed. Can be used to run a script automatically whenever a shell lands in a given directory:
  ```bash
  export PROMPT_COMMAND='test -x ./.script && ./.script'
  ```
- **`.login` / `.logout`** — scripts executed automatically on account login/logout. Example use: mail a copy of the session's history out on logout:
  ```bash
  cat .history | mail user@gmail.com
  ```
  ([`msmtp`](https://marlam.de/msmtp/) is a lightweight SMTP client suited to this.) Note this still depends on the attacker having shell access in the first place — it's a detection/forensics trick, not a prevention one.

## See also

- [[Defence in Depth]] · [[fail2ban]] · [[ssh]] · [[How to Find Setuid Backdoors on Linux]] · [[How to Manage Unix File Permissions and ACLs]]
- Reading: [[Week 06 - Defence in Depth]]
