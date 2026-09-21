# State of Ransomware 2025 (Kaspersky)

> [!NOTE]
> **TLDR**
> Fewer [ransomware](https://en.wikipedia.org/wiki/Ransomware) detections in 2024, but far more targeted and far more expensive attacks — and a business model, Ransomware-as-a-Service, that keeps regrouping faster than law enforcement can dismantle it.

## The numbers

Kaspersky's Securelist report (7 May 2025, covering 2024 data):

| Metric | 2024 |
|---|---|
| Detections | Down 18% year-on-year |
| Average ransom payment | ~$3.96M (up sharply) |
| Victims who paid, Q4 | 25% (a record low) |

Fewer attacks, but each one is now more targeted and priced much higher — the ecosystem is optimising for value per victim rather than volume.

## The trends behind the numbers

- **Ransomware-as-a-Service (RaaS)** — platforms like RansomHub now dominate, letting less technical affiliates run ransomware campaigns using someone else's tooling and infrastructure for a cut of the proceeds.
- **Shift to data-theft / double extortion** — encrypting a victim's files is no longer the whole attack; stealing data first and threatening to leak it adds a second pressure point even if backups make encryption alone survivable.
- **AI-written malware** — the report specifically names FunkSec as an example of AI-assisted malware development entering the ransomware space.
- **BYOVD (Bring-Your-Own-Vulnerable-Driver) abuse** — attackers install a legitimately-signed but vulnerable driver specifically to exploit its known flaws for privilege escalation or to disable security tooling.
- **Takedowns help, but only temporarily** — law enforcement actions against LockBit and BlackCat disrupted major operations, but the report notes the wider ecosystem regroups quickly around new brands and affiliates.

## Why it matters

This report is the course's main current data point on the dominant malware business model students are likely to encounter professionally. The RaaS structure in particular explains why ransomware attacks can come from technically unsophisticated actors — the sophistication lives in the platform, not necessarily the affiliate running any given attack.

## See also

- [[Conti Ransomware and Intel ME Firmware Implants]] · [[Cost of a Data Breach 2025 (IBM)]]
- Reading: [[Week 02 - Scanners Live in Vain]]
- [Read on Securelist](https://securelist.com/state-of-ransomware-in-2025/116475/)
