# UPnP

> [!NOTE]
> **TLDR**
> [Universal Plug and Play](https://en.wikipedia.org/wiki/Universal_Plug_and_Play) lets devices auto-discover each other and open router ports without manual setup. Convenient — and, per the lecture, **"eminently hackable."**

## Definition

Universal Plug and Play — a protocol letting devices auto-discover each other and open ports on a router without user setup. Convenient, but a common security risk when exposed to the internet.

## Why it's risky

UPnP is one of the [[Network Address Translation (NAT)|NAT]]-traversal mechanisms (alongside SOCKS, STUN, hole punching, and NAT-PMP) that let an application punch a hole through the router automatically. The lecture singles it out: **"All of these equally offer potential security issues, especially UPnP."** Any local device or piece of malware can typically request a port be opened with no authentication — see [[Router and NAT Attacks]] for concrete attack vectors that build on this.

## See also

- [[Network Address Translation (NAT)]] · [[Router and NAT Attacks]]
- Reading: [[Week 02 - Scanners Live in Vain]]
