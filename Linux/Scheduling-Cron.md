# Linux — Scheduling (cron)

Scheduled jobs are a top **persistence** mechanism — attackers love them, defenders audit them.

### crontab
```text
crontab -l
crontab -e
```
**What it does:** lists (`-l`) or edits (`-e`) the scheduled jobs for the current account.
**Security use:** review what runs automatically; a rogue cron entry can re-open a backdoor after cleanup.

### Where cron stores files
**Question this answers:** *where does crontab store its files?* (`man crontab`)
Per-user crontabs live under the spool directory, typically `/var/spool/cron/` (exact path
varies by distro, e.g. `/var/spool/cron/crontabs/`). System-wide schedules live in
`/etc/crontab` and `/etc/cron.d/`, `/etc/cron.{daily,hourly,weekly,monthly}/`.
**Security use:** audit **all** of these locations, not just `crontab -l`, when hunting persistence.
