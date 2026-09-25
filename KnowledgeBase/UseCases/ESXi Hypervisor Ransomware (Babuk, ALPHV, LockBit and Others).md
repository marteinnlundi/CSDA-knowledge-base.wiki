# ESXi Hypervisor Ransomware (Babuk, ALPHV, LockBit and Others)

> [!NOTE]
> **TLDR**
> Ransomware families increasingly target the [VMware ESXi](https://en.wikipedia.org/wiki/VMware_ESXi) hypervisor directly rather than individual VMs — one compromised host takes down every VM running on it at once, and attackers usually get there via stolen management credentials, not a hypervisor exploit.

## What's happening

VMware's Threat Analysis Unit (Vigna & Boyarchuk, Sep 2022) surveyed the ransomware families that specifically encrypt ESXi hosts: **Babuk, AvosLocker, BlackCat/ALPHV, Hive, Luna, REvil, HelloKitty, Black Basta, DarkSide/BlackMatter, Conti, LockBit**, and others. Most operate as **Ransomware-as-a-Service**, targeting the VM disk/memory/swap files (`.vmdk`, `.vmem`, `.vswp`) under `/vmfs/volumes`. The more careful families use `esxcli` to cleanly shut VMs down *before* encrypting them; the less careful ones skip that step and risk corrupting the files outright.

Altaro's practitioner write-up (X. Avrillier) frames the appeal in one line: **"N birds, 1 stone"** — compromise a single hypervisor and every VM on it goes down together. Typical access paths: landing on an ordinary LAN machine and moving laterally into the management subnet, or simply reusing stolen vCenter/vSphere credentials — rarely an exploit against ESXi itself.

## Why it matters

This is the concrete case behind the lecture's own [[Defence in Depth|cost-benefit "encryption ransom" example]]: a single ransom payment is often the *smallest* line item compared to lost data, rebuild time, and lost business — and virtualization concentrates that blast radius onto one management plane instead of many independent machines.

## Defences

- Isolate the management network (vCenter/vSphere access) from general LAN traffic — this is the lateral-movement path both write-ups describe.
- Multi-factor authentication on hypervisor management credentials.
- Patch ESXi and management tooling promptly.
- Lock down or disable SSH on ESXi hosts unless actively needed.
- Plan for **rebuilding hosts from scratch** as part of recovery — not just restoring VM backups onto a potentially still-compromised host.

## See also

- [[State of Ransomware 2025 (Kaspersky)]] · [[Conti Ransomware and Intel ME Firmware Implants]]
- [[Defence in Depth]]
- Reading: [[Week 06 - Defence in Depth]]
- [VMware Security Blog](https://blogs.vmware.com/security/2022/09/esxi-targeting-ransomware-the-threats-that-are-after-your-virtual-machines-part-1.html) · [Altaro / Virtualization DOJO](https://www.altaro.com/vmware/esxi-hosts-ransomware-attacks/)
