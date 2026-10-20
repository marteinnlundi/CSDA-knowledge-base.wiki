# How to Identify an Attack Surface

> [!NOTE]
> **Goal**
> Turn "every computer we own" into a useful, scoped answer. This is the step-by-step method behind [[Attack Surface|Cyber Defence Rule 0]] — define the attack surface for the situation before doing anything else.

## Steps

1. **Assume the worst case.** Don't start from "this probably isn't reachable" — start from "assume it is," then work out what that would mean.
2. **Consider the system, not just the computer.** A single machine's attack surface is only part of the picture — networks, people, and process all belong to the same system.
3. **Split similar-looking concerns apart.** Data *destruction* and data *theft* look like the same "attack" at first glance, but they have completely different remediations: destruction is fixed by restoring from backup; theft (industrial espionage, privacy exposure) can't be undone by a backup at all. Treat them as separate risks with separate defences.
4. **Decide what actually needs protecting.** Not everything does — concentrate effort on the critical systems, not everything with a network port.
5. **Decide what actually needs storing.** Not everything does either — data you don't keep can't be stolen. ([[GDPR (General Data Protection Regulation)|GDPR]]'s own [[Six Principles of Data Collection (GDPR)|data-minimisation principle]] makes this a legal requirement as well as a security one.)
6. **Don't forget the human element.** Bribery, blackmail, and plain carelessness are part of the attack surface, not a separate category.
7. **Build in redundancy.** A secure system is a redundant one — most security issues overlap with ordinary hardware failure and reliability concerns, so the same redundancy that protects against a disk dying also limits blast radius from an attack.

## Worked example: a public-facing website

Apply the [[Attack Surface|Read / Modify / Inject / Control]] framework to a concrete target:

| Action | Applies here? | Notes |
|---|---|---|
| **Read** | Maybe not | Depends entirely on whether the site is internal- or external-facing — an external site may have nothing sensitive to *read* in the first place. |
| **Modify** | Yes | Remediation is restoring from backup — **but only if the backup itself wasn't also modified.** Check backup integrity, don't just assume it. |
| **Inject / Control** | Yes — the dangerous case | Dangerous specifically *if undetected*: e.g. diverted payments from a shopping site, or a sleeper program planted for a later attack. Detection matters more than prevention alone here. |

## See also

- [[Attack Surface]] — the underlying concept and framework this method applies.
- [[nmap]] — how you go find what's actually on the surface once you've scoped it.
- [[GDPR (General Data Protection Regulation)]] · [[Six Principles of Data Collection (GDPR)]]
- Reading: [[Week 02 - Scanners Live in Vain]]
