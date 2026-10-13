# Week 08 — Identity and Access Management

> [!NOTE]
> **TLDR**
> - [[Identity and Access Management (IAM)|I&AM]] is not an IT project. Requirements come from the business, HR involvement is what makes it work, and the deck's "myth vs reality" slide is the week's thesis: involve every business area *before* implementing, with C-level support.
> - The modern [[Attack Surface|attack surface]] has moved — cloud infrastructure, personal phones and tablets, IoT, identity itself, and [[SMB (Server Message Block)|file-sharing endpoints]] — so this week's offensive aside is [[SMB Enumeration Tools (enum4linux, netexec, smbclient and smbmap)|hacking SMB]].
> - Monitoring is a *research* problem, not a product purchase: most logs aren't audit logs, [[SIEM (Security Information and Event Management)|SIEM]] funnels 55 million log lines down to 7 tickets, and attackers simply [[Password Spraying and Credential Stuffing|slow down below the detection threshold]].
> - The [[Active Directory]] case study runs from a [[Login Screen Bypass (Sticky Keys and utilman.exe)|Sticky Keys login bypass]] to SYSTEM, new admin accounts and registry persistence — then the defences, including [[Smart App Control and WDAC|Smart App Control]], which cannot be switched back on once off.
> - Identity ends up borrowed from whoever already has it — SIMs, platform accounts, [[Biometric Authentication and Liveness Detection|biometrics]], bureaucracy — and every one of those layers is now being [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks|deepfaked]], down to the fingerprint.

## Lecture — Defence in Depth, Windows (Jacky Mallett, 6 Oct 2026)

Five sections:

1. **Customer: Identity and Access Management** — the consultant's view of an I&AM programme: myth vs reality (involvement outside IT is *not* optional), balancing functionality against the size of the identity population (reconciliation and reporting → automated approvals → automated provisioning), and the Assess → Solution → Roadmap strategy framework. See [[Identity and Access Management (IAM)]].
2. **The Shift to the Cloud** — where the [[Attack Surface|attack surface]] actually is now: cloud servers and SaaS, personal computers/phones/tablets, IoT devices, [[Identity and Access Management (IAM)|identity and access management]] itself, and file-sharing endpoints (NFS on Linux, [[SMB (Server Message Block)|SMB]] on Windows, both running everywhere). Includes **Aside: Hacking SMB** — see [[SMB Enumeration Tools (enum4linux, netexec, smbclient and smbmap)]] — and AWS's and Microsoft's own hardening guidance, covered on [[How to Harden Active Directory (Baseline Checklist)]].
3. **The (Research) Problem of Monitoring** — [[Windows Event Log and Event Viewer|Windows Event Logger]], what/how often/what action/how likely to fail/useful for forensics, [[Signature vs Anomaly Detection|signature vs anomaly detection]], attacker responses to monitoring intervals, and [[SIEM (Security Information and Event Management)|SIEM]] with its log-flow funnel, compliance pitch and [[SOC (Security Operations Centre)|SOC]] staffing cost.
4. **Case Study: Microsoft Active Directory** — bypassing the login screen via [[Login Screen Bypass (Sticky Keys and utilman.exe)|sethc.exe/utilman.exe]], what local SYSTEM buys you (`net user`, new administrators, netcat on port 443 from the registry), "Aside: getting in" and the dark-market trade in footholds, then the anti-Sticky-Keys measures and [[Smart App Control and WDAC]].
5. **Identity and Access Management** — [[Three Pillars of Identity (AM, IGA and PAM)|the three pillars]], [[AAA (Authentication, Authorisation and Accountability)|authentication/authorisation/accountability]], the history (mainframes → Unix → applications rolling their own), [[Single Sign-On (SSO)|single sign-on]] and its costs, the typical-vs-target I&AM architecture, core problems, an example [[LDAP]] entry, the protocol stack ([[Federated Identity (OIDC, SAML and Entra ID)|X.400/X.500/LDAP/OAuth/OIDC/SAML/Entra ID]]), [[BloodHound]] and `setspn`, the [[OAuth 2.0 and the Authorization Code Flow|Authorization Code Flow]], "parasitical" identity management, and [[Biometric Authentication and Liveness Detection|biometric hacking at all levels of abstraction]].

## Best Practices for Securing Active Directory — Microsoft Learn

Microsoft's reference guide to hardening AD. Three attack vectors: common entry points (missing AV/patches, misconfiguration, old software), credential theft (targeting Enterprise/Domain Admins, DCs and PKI), and DC compromise. Core defences: least privilege with no permanent membership in the three high-privilege groups, dedicated [[Secure Administrative Hosts (Privileged Access Workstations)|secure administrative hosts]], GPO baselines and application allow-listing on DCs, Advanced Audit Policy monitoring, and planning for compromise. Full checklist: [[How to Harden Active Directory (Baseline Checklist)]].

- **Why it matters:** the canonical AD-hardening checklist, and the lecture's own source for the slides quoted verbatim.
- [Read the guide](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory)

## Pentesting SMB — HackTricks

Reference on attacking [[SMB (Server Message Block)|SMB]] (ports 139/445): enumerate with [[nmap]] SMB scripts, `enum4linux`, `smbclient`/`smbmap` and `netexec` (formerly CrackMapExec); check for null/guest sessions that list shares and users without credentials, weak share permissions, and old vulnerable versions (SMBv1 / EternalBlue). On a Windows host, `Get-SmbShare` and `net share` do the same. See [[SMB Enumeration Tools (enum4linux, netexec, smbclient and smbmap)]].

- **Why it matters:** file-sharing endpoints are a core Windows attack surface and recon target.
- [Read the reference](https://hacktricks.wiki/en/network-services-pentesting/pentesting-smb/index.html)

## Identity and Access Management — Crowe (K. Wang, NetSecure '08)

The consultant's deck the lecture's first section is built from, figures and all. Myth vs reality: I&AM isn't just IT — requirements come from the business, and HR involvement plus a cross-business steering committee with C-level support are what make it succeed. Stresses balancing functionality against the size of the identity population, and an Assess → Solution → Roadmap framework. See [[Identity and Access Management (IAM)]].

- **Why it matters:** the organisational and business side of deploying IAM, not just the tech.
- [Read the deck (PDF)](http://www.cpd.iit.edu/netsecure08/KEVIN_WANG.pdf)

## ICAM Reference Architecture — CISA (CDM), 2023

US federal reference architecture for Identity, Credential and Access Management — "the right individual accessing the right resource at the right time for the right reason." Capability areas: identity management (the Joiner-Mover-Leaver lifecycle), credential management (PIV cards and similar), access management (least privilege, policy decision and enforcement points), governance, and federation between agencies via OIDC/OAuth 2.0 — all aimed at moving agencies toward [[Zero Trust Architecture (Zero Trust Computing)|zero trust]]. See [[Three Pillars of Identity (AM, IGA and PAM)]] and [[Federated Identity (OIDC, SAML and Entra ID)]].

- **Why it matters:** a standards-grade blueprint for how the IAM pieces fit together.
- [Read the architecture (PDF)](https://www.cisa.gov/sites/default/files/2023-09/CDM-ICAM_Reference_Architecture_508c.pdf)

## The Essential Guide to SIEM — Exabeam

Primer on [[SIEM (Security Information and Event Management)|SIEM]], and the source of the lecture's SIEM figures. Evolution from Gen I early SIEM (2005) through Gen II big-data SIEM (2010) to Gen III automation and machine learning / SOAR (2017). The "log flow funnel" whittles millions of raw logs down to a handful of actionable alerts (gather → filter → index → analyze → correlate → threshold). Pros: a whole-network view. Cons: high false positives, attackers hiding by altering local endpoints, and costly staffing — see [[SOC (Security Operations Centre)]]. Also pitched for GDPR, NIS2 and PCI compliance.

- **Why it matters:** the main enterprise monitoring tool, and an honest account of its limits.
- Exabeam — *The Essential Guide to SIEM* (course PDF; [exabeam.com](https://www.exabeam.com/))

## Deepfake Fraud — Group-IB

How deepfakes defeat bank KYC and biometric face checks: virtual-camera apps feeding pre-recorded or AI video into a cloned banking app, real-time face-swapping, and AI-edited stolen IDs passing document checks. One Indonesian bank saw 1,100+ deepfake loan-fraud attempts; estimated nationwide exposure ~$138.5M in three months. Full writeup: [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks]].

- **Why it matters:** biometrics as a breakable identity layer, and AI-enabled fraud at scale.
- [Read the post](https://www.group-ib.com/blog/deepfake-fraud/)

## The Threat of Deepfake Fingerprints — Hacmon, Gorelik & Mirsky (WDC '25, ACM)

The first end-to-end pipeline from a minutiae template to a physical fake fingerprint: NIST tools for preprocessing and minutiae extraction, a Pix2Pix network to generate a realistic fingerprint image, then a 3D-printed mold and a silicone cast at ~$0.07 each — around 75% success against commercial scanners. A leaked template database is therefore a leaked set of working spoofs. See [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks]].

- **Why it matters:** even fingerprint biometrics can be faked from the stored template, and templates leak like any other data.
- [Read the paper](https://dl.acm.org/doi/10.1145/3709022.3736542)

## Diagrams and Movies of all the OAuth 2.0 Flows — Takahiko Kawasaki (darutk, Medium)

Visual walkthrough of OAuth 2.0 ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) — giving an app limited access to resources *without* handing over the user's password. Roles: client, resource owner, authorization server, resource server. Flows: Authorization Code (the most secure, and the one in the slides), Implicit, Client Credentials, and Resource Owner Password (discouraged). See [[OAuth 2.0 and the Authorization Code Flow]].

- **Why it matters:** how modern delegated access and SSO actually work on the wire.
- [Read the post](https://darutk.medium.com/diagrams-and-movies-of-all-the-oauth-2-0-flows-194f3c3ade85)

## AI-Coded Malware: "Vibe Coding" Against Active Directory — Huntress

Huntress recovered `Untitled1.ps1` (June 2026), a PowerShell AD-enumeration tool built by iteratively prompting an LLM until it worked: five redundant methods of finding the domain controller, users/computers/groups/OUs/trusts dumped to CSV, and a tidy HTML report plus zip. Tells of AI authorship — the filename "100% Working… FULLY FIXED", a leftover template placeholder, over-engineering, excess console styling. Full writeup: [[AI-Coded Malware - Vibe Coding Against Active Directory]].

- **Why it matters:** AI lowers the bar for bespoke AD attack tooling, so detection has to be behavioural — "AI can change the syntax but not the underlying mechanics."
- [Read the post](https://www.huntress.com/blog/ai-coded-malware-vibe-coding-active-directory)

## Quick terms this week

| Term | Definition |
|---|---|
| [Null session](https://en.wikipedia.org/wiki/Server_Message_Block) | An unauthenticated SMB/IPC$ connection that, on weak configurations, still enumerates shares, users and groups. See [[SMB (Server Message Block)]]. |
| [Joiner-Mover-Leaver](https://en.wikipedia.org/wiki/Provisioning_(technology)#User_provisioning) | The provisioning lifecycle — accounts and entitlements created, changed and removed as people join, change role and leave. See [[Three Pillars of Identity (AM, IGA and PAM)]]. |
| [X.400 / X.500](https://en.wikipedia.org/wiki/X.500) | ITU messaging (1984) and directory (1988) standards; LDAP is the lightweight protocol derived from X.500. See [[LDAP]]. |
| [SAML 2.0](https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language) | XML-based cross-domain SSO standard, predominantly enterprise and government. See [[Federated Identity (OIDC, SAML and Entra ID)]]. |
| [OIDC](https://en.wikipedia.org/wiki/OpenID_Connect) | Identity layer on top of OAuth 2.0 — OAuth handles access, OIDC adds who the user is. See [[Federated Identity (OIDC, SAML and Entra ID)]]. |
| [Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/whatis) | Microsoft's cloud identity service, renamed from Azure Active Directory; supports OAuth/OIDC/SAML and uses Kerberos internally. See [[Federated Identity (OIDC, SAML and Entra ID)]]. |
| [BloodHound](https://github.com/SpecterOps/BloodHound) | Maps Active Directory as a graph to reveal attack paths to Domain Admin. See [[BloodHound]]. |
| [SOAR](https://en.wikipedia.org/wiki/Security_orchestration) | Security Orchestration, Automation and Response — the Gen III SIEM addition that automates incident response. See [[SIEM (Security Information and Event Management)]]. |

## See also

- **KnowledgeBase:** [[Identity and Access Management (IAM)]] · [[Three Pillars of Identity (AM, IGA and PAM)]] · [[AAA (Authentication, Authorisation and Accountability)]] · [[Single Sign-On (SSO)]] · [[Multi-Factor Authentication (MFA)]] · [[OAuth 2.0 and the Authorization Code Flow]] · [[Federated Identity (OIDC, SAML and Entra ID)]] · [[SIEM (Security Information and Event Management)]] · [[SOC (Security Operations Centre)]] · [[Signature vs Anomaly Detection]] · [[Windows Event Log and Event Viewer]] · [[Password Spraying and Credential Stuffing]] · [[SMB (Server Message Block)]] · [[Secure Administrative Hosts (Privileged Access Workstations)]] · [[Smart App Control and WDAC]] · [[Biometric Authentication and Liveness Detection]] · [[Login Screen Bypass (Sticky Keys and utilman.exe)]] · [[How to Harden Active Directory (Baseline Checklist)]] · [[SMB Enumeration Tools (enum4linux, netexec, smbclient and smbmap)]] · [[BloodHound]]
- **Previous week:** [[Week 07 - Windows Inside]]
- **Next week:** [[Week 09 - Fuzzing and Other Animals]]
