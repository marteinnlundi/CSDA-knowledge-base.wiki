# How to Find Setuid Backdoors on Linux

> [!NOTE]
> **Goal**
> Enumerate the classic Linux privilege-escalation vectors — including the "easy stage" of many CTFs: an attacker-planted [[Setuid and Setgid|setuid-root]] binary left behind as a backdoor for later re-entry.

## Steps

1. **Check what you can already run as root.**
   ```bash
   sudo -l
   ```
   This is the fastest possible check — if it returns something like `(ALL : ALL) ALL`, no exploit is needed at all.

2. **Confirm your current identity.**
   ```bash
   id
   ```

3. **Hunt for setuid-root binaries.** A hacker may leave a setuid-root binary sitting in an unexpected location as a hidden backdoor to regain privileged access later — this is common enough to be a standard "easy stage" in Capture the Flag contests.
   ```bash
   find . -user root -perm -4000 -exec ls -ldb {} \;   # scoped search
   find / -perm -4000 -type f 2>/dev/null               # full filesystem search
   ```

4. **Check for Linux capabilities** granted directly to binaries (a subtler alternative to full setuid):
   ```bash
   getcap -r / 2>/dev/null
   ```

5. **Check scheduled jobs** — cron and systemd timers are common places for a planted persistence mechanism:
   ```bash
   cat /etc/crontab
   systemctl list-timers --all
   ```

6. **Check for known unpatched local-root exploits.** For example, **PwnKit (CVE-2021-4034)** — a real, widely-deployed `pkexec` privilege-escalation bug. A patched system is not exploitable via it; an unpatched one is a near-guaranteed win.

> [!TIP]
> **A hardened box is a valid result**
> If none of the above turns anything up, that's not a failed exercise — it's an honest, correct finding. Don't fabricate a vector that isn't there just to have something to report.

## See also

- [[Setuid and Setgid]] · [[UID, GID and EUID]] · [[Sticky Bit]]
- [[Linux Privilege Escalation]] · [[Windows Privilege Escalation]]
- [[How to Manage Unix File Permissions and ACLs]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
- Lab: [[Lab 01 - Linux Command Line and Living off the Land]]
