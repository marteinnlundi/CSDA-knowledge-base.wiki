# Week 02 — Scanners Live in Vain

> [!NOTE]
> **TLDR**
> - Root-cause thinking beats blame: the NCSC's outgoing tech director argues most "user error" security failures are really bad design.
> - A rogue [Raspberry Pi](https://en.wikipedia.org/wiki/Raspberry_Pi) in a network closet shows how far physical-access and insider threats can be traced with basic forensics.
> - [[nmap]] banner-grabbing can leak real backend hostnames straight out of a load balancer's TLS certificate.
> - [Ransomware](https://en.wikipedia.org/wiki/Ransomware) in 2025 is more targeted and pricier per victim, even as fewer victims pay.
> - This week's vocabulary is mostly social-engineering and network-boundary terms — see the table at the bottom.

## NCSC — "So long and thanks for all the bits" (Ian Levy, 27 Oct 2022)

The outgoing Technical Director of the UK's [National Cyber Security Centre](https://en.wikipedia.org/wiki/National_Cyber_Security_Centre_(United_Kingdom)) used his leaving blog to distill ten career lessons. Core argument: the industry keeps blaming users and programmers for insecure systems instead of fixing root causes — his analogy is a Boeing B-17 cockpit that had identical landing-gear and flap switches, which pilots kept confusing. Also flags: memory-safety bugs still unfixed after 50 years, weak assurance schemes, misaligned commercial incentives, and standards bodies as a battleground for geopolitical power.

- **Why it matters:** frames security as a systems/economics problem, not just a technical one.
- [Read the blog](https://www.ncsc.gov.uk/blog-post/so-long-thanks-for-all-the-bits)

## "The curious case of the Raspberry Pi in the network closet" (C. Haschek, 2019)

A rogue Raspberry Pi — fitted with a WiFi/Bluetooth/RFID dongle — turns up in a company's network closet. The author images the SD card and finds a [Balena](https://en.wikipedia.org/wiki/Balena_(company))/Resin IoT "logger" app phoning home over a VPN. A username left in its config file, combined with the device's saved WiFi credentials and a lookup on [wigle.net](https://www.wigle.net/), traces the setup location to a part-owner of the company. Access logs show an ex-employee — who had kept a physical key — planted it.

- **Why it matters:** a real physical-access / insider-threat case with a full forensic trail; ties into [[Attack Surface]] (physical access is part of the surface) and evidence handling.
- [Read the writeup](https://blog.haschek.at/2019/the-curious-case-of-the-RasPi-in-our-network.html)

## "NMap Experiment: Banner Grabbing to Bypass a Load Balancer" (Psycho Cod3r, 2021)

A walkthrough of using [[nmap]] against a site sitting behind a load balancer. The scan pulls the TLS certificate's **Subject Alternative Name** field, which leaks a list of the real backend domains — letting the author reach servers the load balancer was meant to shield. Also demonstrates slowing a scan down (`nmap -T2`) to dodge an [[Network IDS Tools (Snort, Suricata and Zeek)|IDS]], and finding risky HTTP methods (`PUT`/`DELETE`/`TRACE`) left exposed.

- **Why it matters:** concrete reconnaissance example, and a reminder that defensive layers (the load balancer) can leak the very information they're meant to hide.
- [Read the writeup](https://psychocod3r.wordpress.com/2021/06/08/nmap-experiment-using-a-banner-grabbing-attack-to-bypass-a-load-balancer/)

## Kaspersky — "State of ransomware in 2025" (7 May 2025)

Kaspersky's yearly [ransomware](https://en.wikipedia.org/wiki/Ransomware) review, covering 2024 data. Detections fell 18%, but attacks got more targeted and far pricier — the average ransom payment jumped to ~$3.96M even as fewer victims paid (a record-low 25% in Q4). [Ransomware-as-a-Service](https://en.wikipedia.org/wiki/Ransomware_as_a_service) (e.g. RansomHub) now dominates the ecosystem; groups are shifting toward data-theft/double extortion. New angles for 2025: AI-written malware (FunkSec) and BYOVD (bring-your-own-vulnerable-driver) abuse. Law-enforcement takedowns (LockBit, BlackCat) help, but the ecosystem regroups quickly.

- **Why it matters:** current threat-landscape data on the dominant malware business model.
- [Read on Securelist](https://securelist.com/state-of-ransomware-in-2025/116475/)

## Quick terms this week

| Term | Definition |
|---|---|
| [Vishing](https://en.wikipedia.org/wiki/Voice_phishing) | "Voice phishing" — a social-engineering scam by phone or voicemail to trick someone into handing over info, credentials, or money. |
| [Pharming](https://en.wikipedia.org/wiki/Pharming) | Redirecting a user from a legitimate site to a fake one (DNS poisoning or hosts-file tampering) to harvest credentials — no bad-link click needed. |
| [Business Email Compromise (BEC)](https://en.wikipedia.org/wiki/Business_email_compromise) | Attacker impersonates an executive, vendor, or colleague by email to trick staff into wiring money or sending sensitive data. |
| [Email Account Compromise (EAC)](https://www.fbi.gov/how-we-can-help-you/scams-and-safety/common-frauds-and-scams/business-email-compromise) | Attacker takes control of a *real* email account (not just spoofing it) and uses that genuine access for fraud. Often paired with BEC. |
| [Romance scam](https://en.wikipedia.org/wiki/Romance_scam) | Fraudster builds a fake romantic relationship online to gain trust, then extracts money or financial info from the victim. |
| [Spoofing](https://en.wikipedia.org/wiki/Spoofing_attack) | Faking the identity of a source — email sender, caller ID, IP address, or website — so it looks trusted. |
| [Firewall](https://en.wikipedia.org/wiki/Firewall_(computing)) | Hardware or software that filters network traffic based on a set of rules; a core network boundary defence. |
| [Honeypot](https://en.wikipedia.org/wiki/Honeypot_(computing)) | A decoy system set up to attract attackers so their behaviour can be studied without risking real assets. |
| [DMZ](https://en.wikipedia.org/wiki/DMZ_(computing)) | A subnet between the internet and the internal LAN that hosts public-facing services, isolating them from the internal network. |
| [NAT](https://en.wikipedia.org/wiki/Network_address_translation) | Maps private internal IP addresses to a public one, letting many devices share one public address. |
| [UPnP](https://en.wikipedia.org/wiki/Universal_Plug_and_Play) | Universal Plug and Play — lets devices auto-discover each other and open router ports without setup. Convenient, but a common security risk if exposed to the internet. |

## See also

- **Lecture-derived pages:** [[Attack Surface]] · [[nmap]] · [[Router and NAT Attacks]]
- **Next week:** Week 03 — Access Control and Identity
