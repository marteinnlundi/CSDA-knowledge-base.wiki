# IPsec

> [!NOTE]
> **TLDR**
> [IPsec](https://en.wikipedia.org/wiki/IPsec) authenticates and encrypts IP packets at the network layer — the basis for most VPNs — and is listed in the lecture alongside VLANs and firewalls as one of the standard network-equipment defences.

## Definition

A protocol suite operating at the network layer that provides:

- **AH (Authentication Header)** — packet authentication and integrity, without encryption.
- **ESP (Encapsulating Security Payload)** — encryption and (optionally) authentication of packet contents.
- **IKE (Internet Key Exchange)** — negotiates and manages the cryptographic keys used by AH/ESP.

Because it operates at the network layer rather than the application layer, IPsec can secure *any* IP traffic transparently, without individual applications needing to know about it — which is why it underpins most site-to-site and remote-access VPNs.

## Where it fits among network defences

The lecture lists it as one line among the standard set of network-equipment defences, alongside [[Demilitarized Zone (DMZ)|firewalls, VLANs and VLAN ACLs]] — i.e. one layer in a [[Defence in Depth|defence-in-depth]] network design, not a replacement for the others.

## See also

- [[Defence in Depth]] · [[Demilitarized Zone (DMZ)]]
- [[Deep Packet Inspection (DPI)]] — the encrypted-traffic problem IPsec traffic also poses to inspection tools.
- Reading: [[Week 06 - Defence in Depth]]
