# Deep Packet Inspection (DPI)

> [!NOTE]
> **TLDR**
> [DPI](https://en.wikipedia.org/wiki/Deep_packet_inspection) examines the actual contents of network packets (not just headers) against a whitelist or virus signatures — but encryption breaks it, so inspecting HTTPS traffic requires the inspecting device to actively man-in-the-middle its own network.

## What it does

- Inspects the contents of packets, rejecting anything not on an allow-list.
- Examines traffic patterns for anomalies.
- Used for virus-signature scanning on email attachments and links, and for spam prevention.

The core problem the lecture calls out immediately: **encryption**. If traffic is encrypted, DPI can't see inside it without breaking that encryption first.

## DPI-SSL inspection — DPI vs. encryption

To inspect encrypted (HTTPS) traffic, DPI-SSL products require:

- Their own trusted Certificate Authority, installed on every managed machine.
- Control over all machines on the network (to trust that CA).
- A deliberate [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)|man-in-the-middle]] position to decrypt, inspect, and re-encrypt web traffic — with no warning shown on the end device, because the traffic is signed by a CA the device already trusts.

Commercial vendors: SonicWall, Cisco.

## Why DPI-SSL is under threat

Because DPI-SSL fundamentally depends on being able to MitM its own network, it's directly threatened by the same HTTPS hardening mechanisms covered elsewhere in the course:

- [HTTP Public Key Pinning (HPKP)](https://en.wikipedia.org/wiki/HTTP_Public_Key_Pinning) — pins a site to a specific certificate/key, breaking a DPI CA substitution.
- [[HTTP Strict Transport Security (HSTS)]] — forces HTTPS-only, closing the downgrade path DPI could otherwise exploit.

A proposed alternative that sidesteps the conflict entirely: **BlindBox** (Sherry et al.) — performing DPI-style inspection directly on encrypted traffic, without decrypting it first.

## See also

- [[HTTP Strict Transport Security (HSTS)]] · [[SSL Stripping and HSTS Bypass]] · [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]]
- [[Network IDS Tools (Snort, Suricata and Zeek)]]
- Reading: [[Week 06 - Defence in Depth]]
