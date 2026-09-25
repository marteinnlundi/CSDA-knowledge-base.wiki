# Defence in Depth

> [!NOTE]
> **TLDR**
> [Defence in depth](https://en.wikipedia.org/wiki/Defense_in_depth_(computing)) layers independent defences (host, network, monitoring, process) so that no single failure is fatal — paired with a short list of architecture principles and the idea that rehearsed checklists, not improvisation, are what actually hold up during an incident.

## Security architecture design principles

From the lecture, the working checklist for designing any defence:

- **Minimise the attack surface area** — see [[Attack Surface]].
- **Separation of duties, access, control** — no single account or role should be able to do everything.
- **Establish secure defaults** — the out-of-the-box configuration should be the safe one, not the convenient one.
- **Principle of least privilege** — a user or process should only have the access it needs, and no more.
- **Fail securely** — when something breaks, it should break closed, not open.
- **Don't trust third parties** — vendors, contractors, and dependencies are part of the attack surface.
- **Trust but verify** — even trusted parties and systems should be audited, not assumed correct.
- **Keep security as simple as possible, but no simpler** — complexity itself is a source of vulnerabilities.

## Why checklists matter

The lecture frames checklists as more than paperwork:

- They **fossilize procedure** — a known-good expected process and outcome, rather than reinventing the response under pressure.
- They're **audited and reviewed** — refined specifically when mistakes happen.
- They act as a **synchronisation point** for a team, and allow training/practice in advance.
- Critical for "real-time" incidents — the "fog of war" when an attack is actually underway is the worst possible time to be designing a response from scratch.
- Widely adopted by other critical industries (aviation, medicine) for exactly this reason.

## Given limited resources

The lecture's own priority order when you can't defend everything at once:

1. **Backups** — the single highest-leverage defence.
2. **Focus on critical risks** — critical systems (power control, banking infrastructure, databases), and the assets most attractive to attackers (intellectual/commercial intelligence, accounting and money-transfer procedures — see CEO/[[Business Email Compromise (BEC)|BEC]] attacks).
3. **Focus on recovery procedures** — policies for dealing with an attack must be prepared *in advance*, not written during the incident.
4. **Rehearse procedures** — Red Team (attack), Blue Team (defend), Green Team (fix) exercises.
5. **Focus on monitoring for abnormal activity** — see [[Network IDS Tools (Snort, Suricata and Zeek)|IDS]] and [[Network Monitoring Tools (Nagios, Zabbix and rrdtool)|network monitoring tools]].

## See also

- [[Cost of a Data Breach 2025 (IBM)]] — what happens when these layers fail anyway.
- [[Attack Surface]] · [[DAC, MAC and RBAC]] · [[How to Harden a Linux Host (Baseline Checklist)]]
- Reading: [[Week 06 - Defence in Depth]]
