# Attack Surface

> [!NOTE]
> **TLDR**
> The [attack surface](https://en.wikipedia.org/wiki/Attack_surface) is every point where an attacker could try to subvert a system. **Cyber Defence Rule 0: define the attack surface for the situation before doing anything else.**

## Definition

> "The sum of all potential vulnerabilities in a system where an attacker could try to subvert the intended purpose of the system and organisation or person who is using it."

## What counts as attack surface

- All network points of access — including Bluetooth and RF (radio frequency)
- USB, CD-ROM, hard drives (floppy drives)
- Email — can carry viruses, malware, links to malicious sites
- Files containing viruses/malware, sometimes embedded in legitimate documents (e.g. Excel macros)
- SMS messages
- Humans — cognitive warfare, bribery, blackmail, scams, fraud
- Electrical / [EMF](https://en.wikipedia.org/wiki/Electromagnetic_interference) interference
- Software distributions, external software, BIOS, chips
- In short: **any form of input or control over software or machine.**

## Read / Modify / Inject / Control

The lecture models what an attacker can actually *do* once they reach a point on the attack surface, against what they're after:

| Attacker action | Target: Information | Target: Games | Target: Money | Target: Infrastructure |
|---|---|---|---|---|
| **Read** | Trade secrets, medical information, records | — | — | — |
| **Modify** | — | Free play, cheating, special equipment | — | — |
| **Inject** | — | — | Banks, cryptocurrency, online ads | — |
| **Control** | — | — | — | Botnets, network equipment, power stations, trains/buses/planes, autonomous cars |

## Cyber Defence Rule 0

> [!TIP]
> **Rule 0**
> Define the attack surface for the situation. "Every computer we own" may be an accurate answer, but it isn't a *useful* one.

## Seven principles for identifying an attack surface

1. **Always assume the worst case.**
2. **Consider the system as well as the computer.**
3. **Distinguish between concerns with similar attacks** — e.g. data destruction (remediation: backups) vs. loss of sensitive data (industrial espionage, privacy).
4. **Not everything needs to be protected** — concentrate effort on critical systems.
5. **Not everything needs to be stored** — only keep data if absolutely necessary ([GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation)).
6. **Do not disregard the human element** — bribery, blackmail, or plain carelessness.
7. **A secure system is a redundant system** — many security issues overlap with hardware failure and other reliability concerns.

### Worked example: a website

- **Read** — may not even apply, depending on whether the site is internal- or external-facing.
- **Modify** — remediation is restoring from backup (assuming the backup itself wasn't also modified).
- **Inject / Control** — the dangerous case if undetected: e.g. diverted payments from a shopping site, or a sleeper program installed for a later attack.

## The attack surface grows with the system

| Era | System | New attack vectors added |
|---|---|---|
| 1990 | Standalone PC, no network | Virus via floppy disk |
| 2000 | Wired network | + Email viruses |
| 2018 | Full web application | + Network, web server/cookies, JavaScript, email-borne trojan URLs, WiFi, hardware-level (see Intel ME) |

## See also

- [[nmap]] — the main reconnaissance tool used in this course to *find* what's on the attack surface.
- [[Router and NAT Attacks]] — a concrete instance of the attack surface at the network boundary.
- Reading: [[Week 02 - Scanners Live in Vain]]
