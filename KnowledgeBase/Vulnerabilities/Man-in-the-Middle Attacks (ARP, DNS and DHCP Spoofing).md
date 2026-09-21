# Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)

> [!NOTE]
> **TLDR**
> Three LAN-level ways to insert yourself between a victim and the network they think they're talking to, by lying to one of the protocols that binds identity (MAC, hostname, or gateway) to an address.

## ARP poisoning

[ARP](https://en.wikipedia.org/wiki/Address_Resolution_Protocol) maps IP addresses to MAC addresses on a local network, and has no built-in authentication. An attacker sends forged ARP replies claiming *their* MAC address belongs to the gateway's IP — nearby hosts update their ARP cache to match, and now send all outbound traffic to the attacker first, who can forward it on (invisibly) after inspecting or altering it.

## DNS spoofing

Poisoning a DNS resolver — or answering a DNS query before the legitimate server can — to redirect a victim to an attacker-controlled site instead of the real one. See [[The DNS Unlocker Adware Campaign]] for a real-world case where this was achieved not over the network but by quietly rewriting a victim's own DNS settings via the Windows registry.

## DHCP spoofing

A rogue DHCP server on the network answers a client's DHCP request before the real one does, handing out an attacker-controlled gateway and/or DNS server. Once a victim's traffic is configured to route through the attacker by default, no further trickery is needed per-connection.

## Defences

| Technique | Defends against |
|---|---|
| Static ARP entries | ARP poisoning |
| IDS | All three — detects the anomalous traffic pattern |
| VLAN segmentation | Limits the blast radius of any of the three |
| DHCP snooping | DHCP spoofing |
| [DNSSEC](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions) | DNS spoofing |
| TLS / [[HTTP Strict Transport Security (HSTS)|HSTS]] | Makes a successful MitM much less useful, even if it succeeds |

## See also

- [[SSL Stripping and HSTS Bypass]] · [[mitmproxy]] · [[The DNS Unlocker Adware Campaign]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
