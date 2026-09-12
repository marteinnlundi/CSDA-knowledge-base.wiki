# Defence — Overview

> **Cyber defence:** acting in anticipation to oppose an attack through cyber and cognitive domains — proactive, not just reactive.

Defence is not a single tool but a set of overlapping layers. This section collects strategies, checklists, and concepts for building and maintaining defensive posture.

---

## Defence layers (covered in this wiki)

### Network-level defence

| Tool / Concept | Role |
|----------------|------|
| **[ufw](Tools/ufw)** | Host firewall — controls inbound and outbound traffic |
| **[psad](Tools/psad)** | Port-scan detection — reads firewall logs for reconnaissance |
| **[fail2ban](Tools/fail2ban)** | Auto-banning — blocks repeat offenders via firewall rules |
| **[tcpdump](Tools/tcpdump)** | Packet capture — ground-truth visibility of what is on the wire |
| **[Honeypot](Concepts/Honeypot)** | Intent capture — observe what attackers actually send |

### Identity and access

| Concept | Role |
|---------|------|
| **[Access Control — Linux](Concepts/Access-Control-Linux)** | Unix DAC, setuid, ACLs, RUID/EUID |
| **[Access Control — Windows](Concepts/Access-Control-Windows)** | ACEs, Active Directory, GPOs, federation |
| **[Privilege Escalation](Concepts/Privilege-Escalation)** | What to harden against |
| **[Lateral Movement](Concepts/Lateral-Movement)** | Credential and trust hygiene |

### Web application defence

| Concept | Role |
|---------|------|
| **[Content Security Policy](Concepts/Content-Security-Policy)** | Restricts script execution and framing |
| **[XSS](Concepts/XSS)** — defences section | Output encoding, HTTPOnly cookies, sanitisation |
| **[CSRF](Concepts/CSRF)** — defences section | Anti-CSRF tokens, SameSite cookies |
| **[SQL Injection](Concepts/SQL-Injection)** — defences section | Parameterised queries, least-privilege DB accounts |
| **[Clickjacking](Concepts/Clickjacking)** — defences section | `frame-ancestors 'none'` |

---

## Core principles

### Reduce the attack surface
Close unused ports, remove stale accounts, uninstall unnecessary software, and remove compilers/interpreters from production hosts. See **[Concepts/Attack-Surface](Concepts/Attack-Surface)**.

### Assume breach
Assume one indicator means more hidden footholds — hunt broadly. See **[Concepts/APT](Concepts/APT)**.

### Minimal privilege
Every account, process, and service should have only the rights it strictly needs — no more. See **[Concepts/Privilege-Escalation](Concepts/Privilege-Escalation)**.

### Defence in depth
No single control is sufficient. Layer network controls, host controls, application controls, and monitoring so that failure of one layer is caught by another.

### Detection over prevention alone
Perimeter-only defence fails. Log everything, alert on anomalies, and treat logs as tamper-sensitive. See **[Linux/Logs-and-Auditing](Linux/Logs-and-Auditing)** and **[Concepts/Intrusion-Detection](Concepts/Intrusion-Detection)**.

---

## Pages to add

- Hardening checklists (Linux / Windows)
- Incident response basics
- Business continuity and disaster recovery
- Building a small-business defence plan
- Emerging European security standards (NIS2, DORA)
- Log strategy and alerting

Follow the entry format in **[Conventions](Getting-Started/Conventions)**.
