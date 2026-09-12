# Computer Security — Defence Against the Dark Arts · Course Wiki

A knowledge base for commands, tools, concepts, and attack/defence techniques covered in this course. Focus: modern cyber defence — active and passive — in the era of AI and state cyber warfare.

> All entries use **placeholders** (e.g. `<target-ip>`, `<port>`). Never commit real hostnames, IPs, credentials, or personal data. See **[Conventions](Getting-Started/Conventions)**.

---

## What this wiki contains

| Section | Contents |
|---------|---------|
| **[Linux](Linux)** | Command reference — files, users, processes, networking, logs, scheduling |
| **[Windows](Windows/Overview)** | Windows access control, Active Directory, PowerShell |
| **[Tools](Tools)** | ssh, nmap, netcat, ufw, psad, fail2ban, tcpdump, sqlmap, dirb, honeypot, and more |
| **[Concepts](Concepts)** | Threat model, attack techniques, access control, web attacks, browser security |
| **[Defence](Defence/Overview)** | Defensive strategies, principles, hardening guidance |
| **[Labs](Labs)** | Step-by-step how-to notes for each lab |
| **[References](References)** | Where to find current security information |

---

## Course overview

The course examines theory and practice of modern cybersecurity with emphasis on active and passive defence: common programming flaws, red team / blue team activity, introductory cryptography, security architectures, mobile security, and state-based cyber warfare. AI tools are used throughout.

Labs build Windows and Linux operating/network knowledge and give practical experience defending and attacking systems in controlled and open environments.

### Learning outcomes

- Identify common security flaws in applications on Windows and Linux.
- Understand the challenges of monitoring environments for violations.
- Analyse a small business and build a strategic defence plan.
- Understand contingency planning: business continuity, disaster recovery, incident response.
- Know sources of current information (conferences, bug bounties, mailing lists).
- Know the tool landscape for vulnerability assessment — including AI-assisted attacks.
- Identify insecure practices and procedures.
- Be familiar with emerging European security standards.

---

## Safety first

Only test systems you own or have **written permission** to test. Read **[Safety and Ethics](Getting-Started/Safety-and-Ethics)** before doing anything in a lab.

---

## Quick navigation

**By topic:**
- Network security → **[Linux/Networking](Linux/Networking)** · **[Tools/nmap](Tools/nmap)** · **[Tools/ufw](Tools/ufw)** · **[Tools/tcpdump](Tools/tcpdump)**
- Web attacks → **[Concepts/SQL-Injection](Concepts/SQL-Injection)** · **[Concepts/XSS](Concepts/XSS)** · **[Concepts/CSRF](Concepts/CSRF)** · **[Concepts/IDOR](Concepts/IDOR)**
- Browser security → **[Concepts/Browser-Security](Concepts/Browser-Security)** · **[Concepts/Same-Origin-Policy](Concepts/Same-Origin-Policy)**
- Access control → **[Concepts/Access-Control-Linux](Concepts/Access-Control-Linux)** · **[Concepts/Access-Control-Windows](Concepts/Access-Control-Windows)**
- Getting a shell → **[Concepts/Reverse-Shell](Concepts/Reverse-Shell)** · **[Tools/netcat](Tools/netcat)**
- Privilege escalation → **[Concepts/Privilege-Escalation](Concepts/Privilege-Escalation)**
- Monitoring & detection → **[Concepts/Intrusion-Detection](Concepts/Intrusion-Detection)** · **[Concepts/Honeypot](Concepts/Honeypot)**

**By lab:**
- **[Lab 01](Labs/Lab-01-Linux-and-LotL)** — Linux basics, LotL, jump host, reverse shell, log analysis
- **[Lab 02](Labs/Lab-02-Monitoring-and-Honeypots)** — ufw, psad, fail2ban, tcpdump, honeypot
- **[Lab 03](Labs/Lab-03-Web-SQLi-and-Reverse-Shell)** — nmap, dirb, sqlmap, credential reuse, sudo privesc, reverse shell
