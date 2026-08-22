# Linux — Logs & Auditing

Logs are where attacks are detected and reconstructed — and what attackers try to erase.

### Where logs live
**Question this answers:** *where are logs stored on Linux?*
Most system logs live under `/var/log/`. On systemd hosts, the binary journal is queried with
`journalctl`.

### journalctl
```text
journalctl
journalctl -u <service>
```
**What it does:** queries the systemd journal, optionally per service unit.
**Security use:** central place to review service and auth events.

### Authentication / ssh logs
**Question this answers:** *where do I find who ran ssh commands / logged in?*
Authentication events (including ssh logins) are typically in `/var/log/auth.log`
(Debian/Ubuntu) or `/var/log/secure` (RHEL family). Filter with:
```text
grep sshd /var/log/auth.log
```
**Security use:** find login sources, failed brute-force attempts, and session starts.

### Tips
- Correlate log timestamps with **[history](Linux/System-and-Environment)** and
  **[last](Linux/System-and-Environment)** for a timeline.
- Missing or truncated logs are themselves an indicator of compromise.
