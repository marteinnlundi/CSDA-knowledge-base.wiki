# Advanced Persistent Threat (APT)

An **APT** is a well-resourced adversary (often state-linked) that gains access and stays
hidden long-term, prioritising stealth and persistence over quick payoff.

## Hallmarks
- **Persistence:** multiple footholds (accounts, cron jobs, backdoors) so cleanup fails.
- **Stealth:** **[Living off the Land](Concepts/Living-off-the-Land)**, log tampering, slow/quiet actions.
- **Objectives:** espionage, pre-positioning in infrastructure, data theft, sabotage.

## Defensive implications
- Assume one indicator means more hidden footholds — hunt broadly.
- Persistence audit: accounts, **[cron](Linux/Scheduling-Cron)**, services, startup items.
- Strong, tamper-resistant **[logging](Linux/Logs-and-Auditing)** is essential.
