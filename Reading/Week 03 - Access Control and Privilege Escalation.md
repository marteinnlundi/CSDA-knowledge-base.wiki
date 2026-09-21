# Week 03 — Access Control and Privilege Escalation

> [!NOTE]
> **TLDR**
> - Two practical attacker's-eye guides this week: turning a low-privilege foothold into Administrator on Windows, and attacking Active Directory specifically.
> - Then the floor drops out from under the OS entirely — a real, demonstrated hardware backdoor in an x86 CPU, and criminal (not just nation-state) use of the Intel Management Engine for persistence.
> - Heavy vocabulary week: access-control models, Windows identity terms, and Unix permission bits all show up — see the table at the bottom.

## Privilege Escalation on Windows (Delinea, J. Carson, May 2022)

Billed as "read this if you read nothing else" for the week. Explains how an attacker turns a low-privilege foothold into Administrator / `NT AUTHORITY\SYSTEM` (**vertical** escalation) or into a different account with more rights (**horizontal** escalation). Walks through enumeration, then real escalation vectors: insecure service permissions, unquoted service paths, weak registry permissions, stored passwords, over-privileged users, SAM hash dumping, pass-the-hash, and kernel exploits (e.g. PrintNightmare). Names automation tools — BloodHound, WinPEAS, PowerUp, Seatbelt — and defences: least privilege, MFA, PAM, patching, logging.

- **Why it matters:** the core mechanics of privilege escalation and how to defend against it.
- [Read the blog](https://delinea.com/blog/windows-privilege-escalation)

## Exploiting Microsoft Active Directory (Medium, A. Zatezalo, Jan 2023)

A primer-plus-walkthrough on attacking [Active Directory](https://en.wikipedia.org/wiki/Active_Directory). Covers the AD services (Domain Services, LDS, Certificate, Federation, Rights Management), its logical structure (objects, domains, trees, forests), then the attack chain: enumeration (PowerView, `net user`), authentication protocols ([NTLM](https://en.wikipedia.org/wiki/NT_LAN_Manager) vs [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol))), and credential attacks — dumping hashes with Mimikatz, Kerberoasting, pass-the-hash, overpass-the-hash, and pass-the-ticket (silver tickets). Points to Hack The Box boxes to practise on.

- **Why it matters:** a concrete attacker's-eye view of AD, the dominant enterprise identity system.
- [Read the walkthrough](https://medium.com/offensive-security-walk-throughs/exploiting-microsofts-active-directory-47aa5eb4b47d)

## God Mode Unlocked — Hardware Backdoors in x86 CPUs (C. Domas, Black Hat / DEF CON 2018)

A talk demonstrating a **real, hidden hardware backdoor** in a specific x86 line (VIA C3): an undocumented second processor core that, once unlocked, jumps a normal user straight to ring-0 (kernel) privilege. Used as proof that manufacturer-level hardware backdoors are feasible, not just theoretical — framed against the CPU privilege-ring model and deep modes like [System Management Mode](https://en.wikipedia.org/wiki/System_Management_Mode).

- **Why it matters:** privilege escalation *below* the OS — you can't defend against what your own silicon lets through.
- [Watch on YouTube](https://www.youtube.com/watch?v=GQE3a8WLeds) · [Slides (Black Hat)](https://i.blackhat.com/us-18/Thu-August-9/us-18-Domas-God-Mode-Unlocked-Hardware-Backdoors-In-x86-CPUs.pdf)

## Intel ME Secrets (I. Skochinsky, Recon 2014 slides)

A reverse-engineering overview of the [Intel Management Engine](https://en.wikipedia.org/wiki/Intel_Management_Engine) — the separate coprocessor and mini-OS baked into Intel chipsets that runs independently of the main CPU/OS for out-of-band management. Walks through its architecture, firmware, and reach. In short: "a computer inside your computer" that you don't control.

- **Why it matters:** establishes what the ME is and why its privileged, always-on access is a security concern.
- [Read the slides (PDF)](https://recon.cx/2014/slides/Recon%202014%20Skochinsky.pdf)

## Cybercriminals look to exploit Intel ME vulnerabilities (CSO Online, L. Constantin, Jun 2022)

Leaked Conti ransomware chat logs show the gang built a proof-of-concept to attack Intel ME and, through it, rewrite UEFI firmware and run code in System Management Mode. The appeal of firmware implants: they sit below the OS, **survive reinstalls and disk wipes**, and dodge endpoint security. Most machines remain unpatched for known ME CVEs. Firmware attacks, once considered nation-state-only, are moving to criminal groups.

- **Why it matters:** real-world criminal use of ME/firmware attacks for highly persistent, stealthy access.
- [Read the article](https://www.csoonline.com/article/572885/cybercriminals-look-to-exploit-intel-me-vulnerabilities-for-highly-persistent-implants.html)

## Family Tree of Operating Systems, incl. dead ends (A. Eylenburg)

A large, searchable family tree/timeline mapping roughly 1,400 operating systems (including dead ones), colour-coded by vendor and alive/dead status. A companion to the lecture's OS family-tree slides, last updated March 2026.

- **Why it matters:** shows the lineage and interdependence of OSes — why legacy code and old exploits persist.
- [Browse the tree](https://eylenburg.github.io/os_familytree.htm)

## Quick terms this week

| Term | Definition |
|---|---|
| [Fischer Consensus (FLP impossibility)](https://en.wikipedia.org/wiki/Consensus_(computer_science)) | 1985 result (Fischer, Lynch, Paterson): a set of asynchronously connected nodes can't be guaranteed to agree on even one bit if any node can fail. Underlies why distributed access control can't guarantee consensus. |
| [Broadcast storm](https://en.wikipedia.org/wiki/Broadcast_radiation) | A traffic flood where broadcast/multicast messages keep being forwarded and multiply, swamping the network. Mesh topologies grow more vulnerable as node count increases. |
| [Reference monitor](https://en.wikipedia.org/wiki/Reference_monitor) | The component every access request must pass through to be checked against policy. Must be tamper-proof and non-bypassable. |
| DAC / MAC / RBAC | Three access-control models — see [[DAC, MAC and RBAC]]. |
| ACL vs Capability | See [[Access Control List vs Capability]]. |
| [setuid](https://en.wikipedia.org/wiki/Setuid) / setgid | Unix permission bits that run a program with the file owner's (or group's) privileges instead of the caller's. |
| [Sticky bit](https://en.wikipedia.org/wiki/Sticky_bit) | Unix permission bit that stops users deleting each other's files in a shared directory (e.g. `/tmp`). Becoming obsolete. |
| [UID / GID / EUID](https://en.wikipedia.org/wiki/User_identifier) | User and group identifiers the Unix kernel uses for access control. Each process carries at least three: Real (RUID), Effective (EUID — the one actually checked), and Saved (SUID). |
| [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)) | Ticket-based network authentication protocol built on key distribution (MIT Athena project). Underpins Windows AD auth. |
| [RADIUS](https://en.wikipedia.org/wiki/RADIUS) | Protocol for authenticating users against a remote server; can be pointed at Active Directory. |
| [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol) | Lightweight Directory Access Protocol — a network directory system for looking up users/resources, typically used with AD and Kerberos. |
| [PAM](https://en.wikipedia.org/wiki/Pluggable_authentication_module) | Pluggable Authentication Modules — Linux framework that lets programs hand off authentication to configurable back-ends without being rewritten. |
| [Active Directory](https://en.wikipedia.org/wiki/Active_Directory) | Microsoft's directory + identity service for Windows networks, organised into domains, trees, and forests, managed by a domain controller. |
| [Access Control Entry (ACE)](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-entries) | A single entry in a Windows ACL: type (Allow/Deny), access mask, inheritance flag, and the object it applies to. |
| [Organizational Unit (OU) / Group Policy](https://en.wikipedia.org/wiki/Group_Policy) | An OU is an AD container for grouping users/computers and delegating admin; Group Policy pushes rules to users, groups, or OUs. |
| [AD Forest](https://en.wikipedia.org/wiki/Active_Directory#Forests,_trees,_and_domains) | The top-level AD container — a collection of domain trees sharing a schema and global catalog; a security boundary. |
| [ADFS / Federation Trust](https://en.wikipedia.org/wiki/Active_Directory_Federation_Services) | Active Directory Federation Services — single sign-on across organisations. |
| [RODC](https://en.wikipedia.org/wiki/Read-only_domain_controller) | Read-Only Domain Controller — holds a read-only copy of AD for less-trusted or branch locations. |
| [Intel Management Engine (ME)](https://en.wikipedia.org/wiki/Intel_Management_Engine) | A coprocessor + mini-OS inside most Intel chipsets for out-of-band remote management. |
| [Quis custodiet ipsos custodes](https://en.wikipedia.org/wiki/Quis_custodiet_ipsos_custodes%3F) | "Who watches the watchmen?" — the core problem of access control: whoever enforces access is itself a thing that must be trusted, and can be compromised. |

## See also

- **KnowledgeBase:** [[DAC, MAC and RBAC]] · [[Active Directory]] · [[Windows Privilege Escalation]] · [[Intel Management Engine (ME)]]
- **Previous week:** [[Week 02 - Scanners Live in Vain]] · **Next week:** [[Week 04 - The Wild Wide Web]]
- **Lab:** [[Lab 03 - Web App, SQL Injection and Reverse Shell]]
