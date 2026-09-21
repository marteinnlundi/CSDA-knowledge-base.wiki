# Network Address Translation (NAT)

> [!NOTE]
> **TLDR**
> [NAT](https://en.wikipedia.org/wiki/Network_address_translation) maps private internal IP addresses to a shared public one. It originated purely to solve IPv4 address shortages, but evolved into rudimentary home-user protection — even though, per the lecture, it's **"not strictly a security measure, and also not a good one, but often is effectively"** one.

## Definition

Maps private internal IP addresses to a public one, letting many devices share a single public address and hiding internal addressing from outside. It prevents a random attacker from simply connecting straight in to a home machine — a side effect of address translation, not a designed security boundary.

## NAT traversal — and the security cost of punching through it

Legitimate applications (VOIP, games, IoT) need to get through NAT. Every strategy for doing so carries risk — see [[UPnP]] and [[Router and NAT Attacks]] for the full breakdown of traversal techniques (SOCKS, STUN, hole punching, UPnP IGDP, NAT-PMP) and the vulnerabilities each one opens up.

## See also

- [[UPnP]] · [[Router and NAT Attacks]] · [[Demilitarized Zone (DMZ)]]
- [[nmap]]
- Reading: [[Week 02 - Scanners Live in Vain]]
