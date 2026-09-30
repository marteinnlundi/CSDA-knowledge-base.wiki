# Week 06 — Defence in Depth

> [!NOTE]
> **TLDR**
> - Security spend should follow [[Defence in Depth|cost-benefit analysis]], not panic — "back of the envelope" estimates, rounded generously, are good enough to decide where to invest.
> - The lecture's own worked example is virtualization ransomware: compromise one [[ESXi Hypervisor Ransomware (Babuk, ALPHV, LockBit and Others)|ESXi hypervisor]] and every VM on it goes down at once — "N birds, 1 stone."
> - Defence is layered, not singular: host hardening → network segmentation/[[VLAN Attacks (Hopping, MAC Flooding and STP Manipulation)|VLANs]] → firewalls/[[Deep Packet Inspection (DPI)|DPI]] → monitoring → vulnerability scanning.
> - People are still the weakest link, on both ends: a [[The Burglar for Hire - Physical Penetration Testing|professional social engineer]] talks his way past physical security, while [[Smart TVs and Voice Assistants Leaking Private Data|consumer IoT]] quietly leaks data to whoever's authenticated with nothing more than a voice.

## Lecture — Defence in Depth (Jacky Mallett, 22 Sep 2026)

This week's lecture builds a layered model of defence, roughly in this order:

1. **Testing** — prevention via programming/design quality, bug bounties (manufacturers pay small sums to report bugs), and nation-states paying large sums for zero-days instead — market pricing ends up acting as a rough guide to relative security.
2. **[[Defence in Depth|Cost-benefit analysis]]** — assign a real cost to each risk, estimate generously, and only spend where prevention is cheaper than expected loss. Worked example: tape backups (~$15K + engineer time) vs. no backup (months of rewriting software, lost records, ransom, legal exposure) — see [[ESXi Hypervisor Ransomware (Babuk, ALPHV, LockBit and Others)|the ESXi ransomware case]] for the real-world version of this trade-off.
3. **Example: simple Linux hardening** — a concrete ten-step checklist for a single host; see [[How to Harden a Linux Host (Baseline Checklist)]].
4. **Network defence** — [[VLAN Attacks (Hopping, MAC Flooding and STP Manipulation)|VLANs]] (and why they aren't inherently secure), firewalls vs. [[Network Address Translation (NAT)|NAT]], and [[Deep Packet Inspection (DPI)|DPI]]'s fundamental tension with encryption/HSTS.
5. **Network monitoring tools** — [[Network IDS Tools (Snort, Suricata and Zeek)|Snort, Suricata]], [[psad]], [[Simple Network Management Protocol (SNMP)|SNMP]], and general-purpose monitoring platforms ([[Network Monitoring Tools (Nagios, Zabbix and rrdtool)|Nagios, Zabbix, rrdtool]]).
6. **Detecting vulnerabilities** — [[Vulnerability Scanners (Nessus, OpenVAS and OpenSCAP)|Nessus, OpenVAS, OpenSCAP]], and where to keep tracking newly disclosed ones (NVD, CVE, Exploit-DB, SANS ISC).

A recurring thread across all six sections: **checklists and rehearsed procedures beat improvisation** — see [[Defence in Depth]] for the full argument, including why "fog of war" during an actual incident is the worst possible time to be designing a response from scratch.

## Cost-Benefit Analysis — *Practical UNIX & Internet Security*, ch. 2.3 (Garfinkel & Spafford)

The classic text this week's cost-benefit section draws directly from: after risk assessment, cost each possible loss, work out the yearly cost of preventing it, and spend only where avoidance is cheaper than the expected loss (probability × damage). Worked examples (UPS vs. power outage; one-time-password cards vs. password sniffing) show when to invest and when to deliberately do nothing.

- **Why it matters:** the textbook version of exactly the framework the lecture applies — ties directly into [[Defence in Depth]].
- [Read the chapter](https://www.cs.ait.ac.th/~on/O/oreilly/tcpip/puis/ch02_03.htm)

## ESXi-Targeting Ransomware — VMware TAU (Vigna & Boyarchuk), Sep 2022

A survey of the ransomware families (Babuk, AvosLocker, BlackCat/ALPHV, Hive, LockBit, Conti and others) that specifically target VMware ESXi hosts, encrypting the `.vmdk`/`.vmem`/`.vswp` files behind every VM on a hypervisor at once — see [[ESXi Hypervisor Ransomware (Babuk, ALPHV, LockBit and Others)]] for the full writeup.

- **Why it matters:** why virtualization concentrates ransomware blast radius onto a single management plane.
- [Read the post](https://blogs.vmware.com/security/2022/09/esxi-targeting-ransomware-the-threats-that-are-after-your-virtual-machines-part-1.html)

## ESXi Hosts & Ransomware Attacks — Altaro / Virtualization DOJO (X. Avrillier)

The practitioner's companion piece: attackers typically reach the hypervisor by lateral movement from an ordinary LAN box into the management subnet, or by reusing stolen vCenter/vSphere credentials — rarely an exploit against ESXi itself. Covers detection, hardening, and rebuild-from-scratch recovery.

- **Why it matters:** the practical access path and recovery playbook behind the TAU survey above.
- [Read the article](https://www.altaro.com/vmware/esxi-hosts-ransomware-attacks/)

## "I have to think like a criminal": how I became a burglar for hire — The Guardian (J. Radcliffe), Feb 2023

A physical-penetration tester's own account of talking his way past locked doors and security guards using pretexting and confidence rather than tools — see [[The Burglar for Hire - Physical Penetration Testing]].

- **Why it matters:** people remain the cheapest, weakest link even against top-grade physical controls.
- [Read the extract](https://www.theguardian.com/books/2023/feb/04/im-not-snow-white-i-have-to-think-like-a-criminal-how-i-became-a-burglar-for-hire)

## Smart TVs sending private data to Netflix and Facebook — Financial Times, Sep 2019

Two academic studies find smart TVs and IoT devices leaking IP, location, ad IDs and viewing habits to major platforms — even while idle. See [[Smart TVs and Voice Assistants Leaking Private Data]] for the full summary alongside this week's companion voice-assistant paper.

- **Why it matters:** consumer IoT as a pervasive, largely invisible data-exfiltration surface.
- [Coverage](https://www.techspot.com/news/81954-new-studies-find-smart-tvs-sending-sensitive-data.html)

## The Insecurity of Home Digital Voice Assistants — Lei, Tu, Liu, Li & Xie (IEEE CNS 2018)

Alexa and Google Home rely on voice-only, single-factor authentication with no physical-presence check — the authors demonstrate working burglary and fake-order proofs-of-concept. See [[Smart TVs and Voice Assistants Leaking Private Data]] for the full summary.

- **Why it matters:** access-control failure, not a novel exploit — the same lesson as the rest of the course, applied to consumer IoT.
- [Read the paper (PDF)](https://www.cse.msu.edu/~ghtu/cns-Alexa.pdf)

## Quick terms this week

| Term | Definition |
|---|---|
| [Pi-hole](https://pi-hole.net/) | Network-level DNS sinkhole that blocks ad/tracker domains for every device on a network at once. See [[Pi-hole]]. |
| [Software-Defined Networking (SDN)](https://en.wikipedia.org/wiki/Software-defined_networking) | Splits the network's control plane from the data plane so a central controller can program network behaviour in software. See [[Software-Defined Networking (SDN)]]. |
| [IPsec](https://en.wikipedia.org/wiki/IPsec) | Protocol suite authenticating and encrypting IP packets at the network layer; the basis of most VPNs. See [[IPsec]]. |
| [VLAN Hopping](https://en.wikipedia.org/wiki/VLAN_hopping) | Sending traffic out of its VLAN into another, via switch spoofing or double tagging. See [[VLAN Attacks (Hopping, MAC Flooding and STP Manipulation)]]. |
| [Spanning Tree Protocol (STP) attack](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) | Forged BPDUs elect the attacker as root bridge, enabling MitM or DoS. See [[VLAN Attacks (Hopping, MAC Flooding and STP Manipulation)]]. |

## See also

- **KnowledgeBase:** [[Defence in Depth]] · [[Deep Packet Inspection (DPI)]] · [[VLAN Attacks (Hopping, MAC Flooding and STP Manipulation)]] · [[Vulnerability Scanners (Nessus, OpenVAS and OpenSCAP)]] · [[Network Monitoring Tools (Nagios, Zabbix and rrdtool)]] · [[How to Harden a Linux Host (Baseline Checklist)]]
- **Previous week:** [[Week 05 - Man-in-the-Middle and Injection Attacks]]
- **Next week:** [[Week 07 - Windows Inside]]
