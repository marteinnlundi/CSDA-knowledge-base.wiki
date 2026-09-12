# Concepts

Security and networking concepts used throughout the course. Each page explains what something is, why it matters for attackers and defenders, and links to the relevant tools and labs.

---

## Threat model & fundamentals

| Page | What it covers |
|------|---------------|
| **[CIA Triad & Threats](Concepts/CIA-Triad-and-Threats)** | Confidentiality, Integrity, Availability — and the threat categories that attack each |
| **[Attack Surface](Concepts/Attack-Surface)** | The sum of all points where an attacker can try to enter or extract data |
| **[APT](Concepts/APT)** | Advanced Persistent Threat — stealthy, long-term, well-resourced adversaries |

---

## Attacker techniques

| Page | What it covers |
|------|---------------|
| **[Living off the Land](Concepts/Living-off-the-Land)** | Using tools already present on the system — evades signature-based detection |
| **[Lateral Movement](Concepts/Lateral-Movement)** | Moving from one compromised host to others using native tools and trust |
| **[Reverse Shell](Concepts/Reverse-Shell)** | Reverse vs bind shells — who initiates the connection determines firewall bypass |
| **[Privilege Escalation](Concepts/Privilege-Escalation)** | Going from low-privilege to root/admin — sudo, SUID, CVEs, Windows ACEs |

---

## Access control

| Page | What it covers |
|------|---------------|
| **[Access Control — Linux](Concepts/Access-Control-Linux)** | DAC, setuid/SUID, ACLs, RUID/EUID/SUID, Kerberos, RADIUS, LDAP, FreeIPA |
| **[Access Control — Windows](Concepts/Access-Control-Windows)** | ACEs, ACLs, Active Directory, Kerberos, RODC, federation trusts, AD attack methods |

---

## Network & infrastructure

| Page | What it covers |
|------|---------------|
| **[Jump Host](Concepts/Jump-Host)** | Bastion host bridging network segments — centralises and monitors privileged access |
| **[Honeypot](Concepts/Honeypot)** | Deliberately exposed service to observe attacker behaviour — high signal, low noise |
| **[Intrusion Detection](Concepts/Intrusion-Detection)** | Signature-based vs behavioural; IDS vs IPS; the layered detection stack |

---

## Web application attacks

| Page | What it covers |
|------|---------------|
| **[SQL Injection](Concepts/SQL-Injection)** | Injecting SQL into application queries — error, union, blind, time-based |
| **[XSS — Cross-Site Scripting](Concepts/XSS)** | Injecting scripts into pages seen by other users — Stored, Reflected, DOM |
| **[CSRF — Cross-Site Request Forgery](Concepts/CSRF)** | Forging authenticated requests via the browser's automatic cookie sending |
| **[IDOR — Insecure Direct Object Reference](Concepts/IDOR)** | Accessing other users' objects by manipulating URL ID parameters |
| **[XXE — XML External Entity](Concepts/XXE)** | Abusing XML parsers to read local files or exfiltrate data out-of-band |
| **[Clickjacking](Concepts/Clickjacking)** | Transparent iframe overlay — user clicks something other than what they see |

---

## Browser security

| Page | What it covers |
|------|---------------|
| **[Browser Security](Concepts/Browser-Security)** | Sandboxing, multi-process architecture, AppContainer, Spectre side-channels |
| **[Same-Origin Policy](Concepts/Same-Origin-Policy)** | The browser boundary all web attacks try to cross — definition, examples, exceptions |
| **[Content Security Policy](Concepts/Content-Security-Policy)** | HTTP header restricting script sources and framing — defends XSS and Clickjacking |

---

## See also

- **[Tools](Tools)** — the tools that implement these techniques
- **[Defence/Overview](Defence/Overview)** — how defenders counter these concepts
- **[Labs](Labs)** — where these concepts are applied in practice
