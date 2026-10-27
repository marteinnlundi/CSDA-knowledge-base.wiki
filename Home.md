# T-742-CSDA — Computer Security: Defence Against the Dark Arts

A course wiki built entirely from `data/` — the assigned readings and lecture slides for CSDA-2026. Nine weeks, five labs, and a cross-linked knowledge base of terms, tools, how-tos, vulnerabilities, and real-world case studies.

> [!WARNING]
> **Placeholders only**
> Lab pages use `<target-ip>`, `<jump-host-ip>`, `<user>`, `<port>` and similar in place of real infrastructure addresses and credentials. Never commit real IPs, hostnames, or passwords to this wiki.

---

## Reading

One page per week — a TLDR of that week's assigned readings.

- [[Week 01 - Course Introduction and the New Era of AI]]
- [[Week 02 - Scanners Live in Vain]]
- [[Week 03 - Access Control and Privilege Escalation]]
- [[Week 04 - The Wild Wide Web]]
- [[Week 05 - Man-in-the-Middle and Injection Attacks]]
- [[Week 06 - Defence in Depth]]
- [[Week 07 - Windows Inside]]
- [[Week 08 - Identity and Access Management]]
- [[Week 09 - Fuzzing and Other Animals]]
- [[Week 10 - Law and Standards]]
- [[Week 11 - AI Will Save Us]]

## Labs

Walkthroughs and the actual commands used. Labs 01–03 include full worked walkthroughs; Labs 04–05 are written from the instructor's lab description only (no completed walkthrough exists yet — see the note at the top of each page). No Lab 06 description has been assigned yet.

- [[Lab 01 - Linux Command Line and Living off the Land]]
- [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
- [[Lab 03 - Web App, SQL Injection and Reverse Shell]]
- [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
- [[Lab 05 - Exposing the AI-Generated Site to the Internet]]

## KnowledgeBase

### Terminology — definitions of key terms

Social engineering & threat categories · [[CIA Triad]] · [[Categories of Security Threat]] · [[Vishing]] · [[Pharming]] · [[Business Email Compromise (BEC)]] · [[Email Account Compromise (EAC)]] · [[Romance Scam]] · [[Spoofing]] · [[Honeypot]]

Network & protocols · [[Demilitarized Zone (DMZ)]] · [[Network Address Translation (NAT)]] · [[UPnP]] · [[Internet Control Message Protocol (ICMP)]] · [[MTU and Packet Fragmentation]] · [[Broadcast Storm]] · [[LAMP Stack]] · [[Fischer Consensus (FLP Impossibility)]]

Access control & identity · [[Attack Surface]] · [[Reference Monitor]] · [[DAC, MAC and RBAC]] · [[Access Control List vs Capability]] · [[UID, GID and EUID]] · [[Setuid and Setgid]] · [[Sticky Bit]] · [[Quis Custodiet Ipsos Custodes]]

Identity & access management · [[Identity and Access Management (IAM)]] · [[Three Pillars of Identity (AM, IGA and PAM)]] · [[AAA (Authentication, Authorisation and Accountability)]] · [[Single Sign-On (SSO)]] · [[Multi-Factor Authentication (MFA)]] · [[OAuth 2.0 and the Authorization Code Flow]] · [[Federated Identity (OIDC, SAML and Entra ID)]] · [[Secure Administrative Hosts (Privileged Access Workstations)]] · [[Biometric Authentication and Liveness Detection]]

Windows / Active Directory · [[Kerberos]] · [[RADIUS]] · [[LDAP]] · [[PAM (Pluggable Authentication Modules)]] · [[Active Directory]] · [[Active Directory Forests, Trees and OUs]] · [[Active Directory Federation Services (ADFS)]] · [[Read-Only Domain Controller (RODC)]] · [[SID, RID and GUID (Windows Identifiers)]] · [[SPN (Service Principal Name)]] · [[LSASS (Local Security Authority Subsystem Service)]] · [[SAM (Security Account Manager)]] · [[Windows Defender and AMSI (Antimalware Scan Interface)]] · [[AppLocker and Group Policy (gpedit.msc)]] · [[Smart App Control and WDAC]] · [[SMB (Server Message Block)]] · [[Windows Event Log and Event Viewer]]

Web & hardware defence mechanisms · [[Same-Origin Policy]] · [[Content Security Policy (CSP)]] · [[HTTP Strict Transport Security (HSTS)]] · [[Intel Management Engine (ME)]]

Memory safety & fuzzing · [[Fuzzing]] · [[Stack Canaries]] · [[Adversarial Machine Learning]]

AI & machine learning · [[Artificial Intelligence, Machine Learning and Deep Learning (AI-ML-DL)]] · [[Large Language Model (LLM) and Tokens]] · [[AI Agents and Coding Agents (Autonomy Levels and SWE-bench)]] · [[Local vs Frontier (Cloud) AI Models and Sycophancy]] · [[Trusting Trust Attack and Diverse Double-Compiling (DDC)]]

Attacker tradecraft · [[Advanced Persistent Threat (APT)]] · [[Remote Access Trojan (RAT)]] · [[Living off the Land]] · [[Jump Host]] · [[Reverse Shell]] · [[Lateral Movement]] · [[Password Spraying and Credential Stuffing]]

Defence & architecture · [[Defence in Depth]] · [[Zero Trust Architecture (Zero Trust Computing)]] · [[Deep Packet Inspection (DPI)]] · [[Simple Network Management Protocol (SNMP)]] · [[IPsec]] · [[Software-Defined Networking (SDN)]] · [[SIEM (Security Information and Event Management)]] · [[SOC (Security Operations Centre)]] · [[Signature vs Anomaly Detection]]

Law, policy & standards · [[Cybersecurity Standards and Frameworks]] · [[RFC and the IETF Standards Process]] · [[GDPR (General Data Protection Regulation)]] · [[Personal Data (GDPR)]] · [[Six Principles of Data Collection (GDPR)]] · [[Consent (GDPR)]] · [[GDPR Data Subject Rights (Access, Erasure and Breach Notification)]] · [[Data Portability (GDPR)]] · [[Privacy by Design (GDPR)]] · [[Data Protection Officer (DPO) and Data Protection Authority (DPA)]] · [[Extra-Territorial Jurisdiction (ETJ)]] · [[Health Data (GDPR)]] · [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]]

### HowTo — things you need to know how to do

[[How to Identify an Attack Surface]] · [[How to Find Setuid Backdoors on Linux]] · [[How to Set Up mitmproxy]] · [[How to Read Browser Cookies from the Command Line]] · [[How to Manage Unix File Permissions and ACLs]] · [[How to Manually Test for SQL Injection]] · [[How to Connect Through a Jump Host (ProxyJump)]] · [[How to Bypass a Naive XSS Filter]] · [[How to Set Up a Reverse or Bind Shell]] · [[How to Investigate a Suspicious Scanning IP]] · [[How to Harden a Linux Host (Baseline Checklist)]] · [[How to Harden Active Directory (Baseline Checklist)]]

### CommandLine — tools & commands

Recon & exploitation · [[nmap]] · [[netcat]] · [[masscan and zmap]] · [[netdiscover]] · [[mitmproxy]] · [[sqlmap]] · [[delorean]] · [[THC Hydra]] · [[BeEF]] · [[Directory Brute-Forcing (dirb and gobuster)]] · [[searchsploit]] · [[nikto]] · [[OWASP ZAP]] · [[Firewalk]] · [[Vulnerability Scanners (Nessus, OpenVAS and OpenSCAP)]] · [[SMB Enumeration Tools (enum4linux, netexec, smbclient and smbmap)]]

Fuzzing · [[AFL and AFL++ (American Fuzzy Lop)]] · [[OSS-Fuzz and ClusterFuzz]] · [[Web Fuzzers (ffuf and wfuzz)]] · [[Protocol Fuzzers (Spike, Fuzzowski and Autodafe)]] · [[Embedded Fuzzing (Renode and Zephyr)]]

Permissions & filesystem · [[chmod, setuid and setgid]] · [[getfacl, setfacl and chacl]] · [[sqlite3 for Browser Cookies]]

Monitoring & defence · [[Network IDS Tools (Snort, Suricata and Zeek)]] · [[Host IDS Tools (OSSEC and Samhain)]] · [[ufw]] · [[psad]] · [[fail2ban]] · [[tcpdump]] · [[ssh]] · [[Network Monitoring Tools (Nagios, Zabbix and rrdtool)]] · [[Pi-hole]]

Windows internals · [[PowerShell]] · [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)]] · [[Mimikatz]] · [[ILSpy (.NET Decompiler)]] · [[BloodHound]]

### Vulnerabilities — types of vulnerabilities, how they work

Web · [[Cross-Site Scripting (XSS)]] · [[Cross-Site Request Forgery (CSRF)]] · [[XML External Entity (XXE) Injection]] · [[Clickjacking]] · [[SQL Injection]] · [[LDAP Injection]] · [[Shell Command Injection]] · [[IDOR (Indirect Object Reference)]] · [[JWT Vulnerabilities and Attacks]] · [[Broken Authentication and Session Attacks]]

Privilege & platform · [[Windows Privilege Escalation]] · [[Linux Privilege Escalation]] · [[Login Screen Bypass (Sticky Keys and utilman.exe)]] · [[Hardware Backdoors and Firmware Implants]] · [[Spectre and Speculative Execution Attacks]] · [[Buffer Overflow (Stack Smashing)]]

Network · [[Router and NAT Attacks]] · [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]] · [[SSL Stripping and HSTS Bypass]] · [[VLAN Attacks (Hopping, MAC Flooding and STP Manipulation)]]

### UseCases — real-world scenarios & applications

[[The Raspberry Pi in the Network Closet]] · [[The OpenAI-Hugging Face Agentic Breach]] · [[Hacking Slack via postMessage and WebSocket Reconnect]] · [[Conti Ransomware and Intel ME Firmware Implants]] · [[God Mode Unlocked - A Hardware Backdoor in the VIA C3]] · [[Defeating SSL in Practice - The Original sslstrip Test]] · [[A Conspiracy to Kill IE6]] · [[State of Ransomware 2025 (Kaspersky)]] · [[Cost of a Data Breach 2025 (IBM)]] · [[The DNS Unlocker Adware Campaign]] · [[Bypassing a Load Balancer via Nmap Banner Grabbing]] · [[ESXi Hypervisor Ransomware (Babuk, ALPHV, LockBit and Others)]] · [[Smart TVs and Voice Assistants Leaking Private Data]] · [[The Burglar for Hire - Physical Penetration Testing]] · [[The Hafnium Exchange Attack (ProxyLogon)]] · [[NotPetya (2017)]] · [[South Korean Data Centre Fire (858TB Lost, No Backup)]] · [[AI-Coded Malware - Vibe Coding Against Active Directory]] · [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks]] · [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)]] · [[SweynTooth (Bluetooth Low Energy Fuzzing Vulnerabilities)]] · [[How People Use ChatGPT (OpenAI-NBER Usage Study 2025)]]

---

## Quick navigation by theme

| Theme | Start here |
|---|---|
| Reconnaissance & scanning | [[nmap]] · [[Attack Surface]] · [[Bypassing a Load Balancer via Nmap Banner Grabbing]] |
| Web app attacks | [[SQL Injection]] · [[Cross-Site Scripting (XSS)]] · [[Cross-Site Request Forgery (CSRF)]] |
| Network MitM | [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]] · [[SSL Stripping and HSTS Bypass]] · [[mitmproxy]] |
| Access control & identity | [[DAC, MAC and RBAC]] · [[Active Directory]] · [[Windows Privilege Escalation]] · [[Linux Privilege Escalation]] |
| Monitoring & defence | [[ufw]] · [[psad]] · [[fail2ban]] · [[tcpdump]] · [[Honeypot]] · [[Network Monitoring Tools (Nagios, Zabbix and rrdtool)]] |
| Hardware & firmware | [[Intel Management Engine (ME)]] · [[Hardware Backdoors and Firmware Implants]] · [[Spectre and Speculative Execution Attacks]] |
| Getting a shell | [[Reverse Shell]] · [[How to Set Up a Reverse or Bind Shell]] · [[netcat]] |
| Defence in depth & cost-benefit | [[Defence in Depth]] · [[How to Harden a Linux Host (Baseline Checklist)]] · [[VLAN Attacks (Hopping, MAC Flooding and STP Manipulation)]] |
| Windows internals & AD attacks | [[Active Directory]] · [[Kerberos]] · [[Windows Privilege Escalation]] · [[The Hafnium Exchange Attack (ProxyLogon)]] |
| Identity, SSO & federation | [[Identity and Access Management (IAM)]] · [[Single Sign-On (SSO)]] · [[OAuth 2.0 and the Authorization Code Flow]] · [[Federated Identity (OIDC, SAML and Entra ID)]] |
| Monitoring at scale | [[SIEM (Security Information and Event Management)]] · [[SOC (Security Operations Centre)]] · [[Signature vs Anomaly Detection]] · [[Windows Event Log and Event Viewer]] |
| Fuzzing & automated testing | [[Fuzzing]] · [[AFL and AFL++ (American Fuzzy Lop)]] · [[OSS-Fuzz and ClusterFuzz]] · [[Buffer Overflow (Stack Smashing)]] |
| Law, standards & compliance | [[GDPR (General Data Protection Regulation)]] · [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]] · [[Cybersecurity Standards and Frameworks]] |
| AI, agents & AI attacks | [[AI Agents and Coding Agents (Autonomy Levels and SWE-bench)]] · [[Adversarial Machine Learning]] · [[Trusting Trust Attack and Diverse Double-Compiling (DDC)]] |

---

## Source material

Built from `data/` only — 11 lecture decks (L1–L11), 11 weekly reading-source notes, and 5 lab description PDFs (cross-referenced with the previously-run labs' recorded walkthroughs for Labs 01–03). The old wiki is preserved, untouched, in `_old/`.
