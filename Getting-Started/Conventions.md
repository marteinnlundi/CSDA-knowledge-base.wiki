# Conventions

Rules so pages stay consistent, safe, and useful.

## Placeholders
Wrap anything environment-specific in angle brackets. Never paste real values.

| Placeholder | Meaning |
|---|---|
| `<target-ip>` | IP of the machine you are acting on |
| `<jump-host-ip>` | Bridge/gateway host |
| `<port>` | TCP/UDP port number |
| `<user>` | A username |
| `<file>` / `<dir>` | A file or directory path |
| `<iface>` | Network interface name |
| `<domain>` | A DNS name |

## No identifying information
Do **not** commit: real IPs, hostnames, credentials, API keys/tokens, student or staff
names, or anything that could deanonymise a system or person. Scrub before you push.

## Page entry format
Each command entry follows the same shape:

```text
command <placeholder> [options]
```

- **What it does:** one or two lines.
- **Security use:** why an attacker or defender cares.
- Optional: **Detection / defence** notes.

Keep it generic. If a command only makes sense in one lab, put the lab-specific context on
the relevant page under **Labs**, not here.

## Style
- Prefer short entries over long prose.
- Link to a Concept page instead of re-explaining a concept.
- Mark anything destructive with a **⚠ Destructive** note.
