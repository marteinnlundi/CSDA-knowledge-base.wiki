# VLAN Attacks (Hopping, MAC Flooding and STP Manipulation)

> [!NOTE]
> **TLDR**
> [VLANs](https://en.wikipedia.org/wiki/Virtual_LAN) segment a LAN in software, not hardware — and the lecture is explicit that **VLANs are not inherently secure**. Switch spoofing, double tagging, MAC flooding, and Spanning Tree Protocol manipulation all let an attacker cross or subvert a VLAN boundary that was assumed to isolate them.

## VLAN hopping

VLANs are created by adding tags to network packets. Two distinct techniques let an attacker cross a VLAN boundary they shouldn't have access to:

- **Switch spoofing** — the attacker manipulates the switch into creating an additional trunking link. Requires the switch port to be in a *dynamic auto* or *dynamic desirable* mode; the attacker sends a [Dynamic Trunking Protocol (DTP)](https://en.wikipedia.org/wiki/Dynamic_Trunking_Protocol) packet to negotiate trunking directly with the switch. DTP (Cisco switches) is itself considered a security risk for exactly this reason.
- **Double tagging** — switches route VLAN traffic based on tags; if an attacker can add or modify tags on an Ethernet frame, they can manipulate which VLAN it's routed into. Note this technique requires the attacker already have internal network presence — i.e. it's a lateral-movement technique for an already-established [[Advanced Persistent Threat (APT)|APT]], not an initial-access one.

## Other VLAN-adjacent attacks

- **[[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)|ARP spoofing]]** — works within a VLAN the same as on any flat LAN. Countered with Dynamic ARP Inspection.
- **MAC flooding** — overwhelms a switch's MAC address table until it fails open and starts broadcasting traffic to every port like a hub, letting an attacker sniff traffic meant for other VLANs/hosts.
- **Spanning Tree Protocol (STP) attack** — [STP](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) exists to prevent switch loops by electing a root bridge. An attacker injects forged [BPDUs](https://en.wikipedia.org/wiki/Bridge_Protocol_Data_Unit) to get themselves elected root bridge, letting them redirect traffic for a MitM position or simply cause a denial of service. Countered with **root guard** and **BPDU guard**.

## Defences

- Disable auto-trunking (dynamic auto/desirable) on access ports — don't let a host negotiate a trunk link.
- Don't use the native VLAN for actual hosts.
- Enable root guard and BPDU guard to prevent STP manipulation.
- Enable Dynamic ARP Inspection to blunt ARP spoofing.
- For genuinely important network segments (e.g. accounting), the lecture recommends **actual physical separation** over VLAN segmentation alone — VLANs are a convenience, not a guaranteed security boundary.
- **Static port assignment** — restrict a switch port to a defined MAC address.
- Treat wireless VLANs with extra caution — the wireless medium itself is already less controlled than physical cabling.

## See also

- [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]] · [[Advanced Persistent Threat (APT)]] · [[Lateral Movement]]
- [[Defence in Depth]] · [[Demilitarized Zone (DMZ)]]
- Reading: [[Week 06 - Defence in Depth]]
