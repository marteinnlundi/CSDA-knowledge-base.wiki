# Living off the Land (LotL)

**Living off the Land** means an attacker uses tools already present on the system —
`ssh`, `nc`, `cron`, shell built-ins — instead of dropping obvious malware.

## Why it works
- No new binary to flag, so signature-based defences miss it.
- Blends into normal admin activity.

## Typical LotL building blocks in this course
- **[cron](Linux/Scheduling-Cron)** for persistence.
- **[netcat](Tools/netcat)** / **[reverse shells](Concepts/Reverse-Shell)** for access.
- Native enumeration (`ps`, `ss`, `id`, `history`) for recon.

## Detection / defence
- Baseline what "normal" looks like, then alert on deviations (odd cron entries, unexpected
  listeners, new accounts).
- Behavioural monitoring beats signatures here.
