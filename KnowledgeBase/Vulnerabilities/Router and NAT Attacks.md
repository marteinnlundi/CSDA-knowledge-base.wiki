# Router and NAT Attacks

> [!NOTE]
> **TLDR**
> Home/SOHO routers doing [NAT](https://en.wikipedia.org/wiki/Network_address_translation) are a common weak point: default or vendor-set passwords, unpatched firmware bugs, and [UPnP](https://en.wikipedia.org/wiki/Universal_Plug_and_Play) misconfiguration let an attacker reprogram the router itself rather than attacking the hosts behind it.

## Why the router is a target

NAT originated in response to IPv4 address shortages, but it also evolved into rudimentary protection for home users — it stops a random attacker from simply logging straight on to a home machine. Lecture's own caveat: **NAT is "not strictly a security measure, and also not a good one, but often is effectively" one.** It's a side effect of address translation, not a designed security boundary.

## NAT traversal — and its security cost

Legitimate applications (VOIP, games, IoT) need to punch through NAT. Every strategy for doing so carries its own risk:

| Strategy | What it does |
|---|---|
| SOCKS | Proxy server relay |
| STUN (Session Traversal Utilities for NAT) | Helps a client discover its public IP/port mapping |
| NAT hole punching | Coordinates both peers to open a path through their NATs simultaneously |
| UPnP Internet Gateway Device Protocol (IGDP) | Lets an app auto-open a port on the router |
| NAT-PMP | Apple's alternative to IGDP |
| IPv6 | Sidesteps the problem by not needing NAT at all |

> [!WARNING]
> "All of these equally offer potential security issues, especially UPnP" — UPnP is described in lecture as "eminently hackable."

## Known attack vectors

- **Trojans reprogramming the router** — once compromised, the router controls all traffic behind it.
- **Hardcoded default passwords** — vendors ship devices with well-known default credentials (see [routerpasswords.com](http://www.routerpasswords.com/)).
- **Weak passwords set by vendor/ISP** — not hardcoded, but still guessable/documented.
- **Unpatched firmware bugs** — vendors do fix router bugs, but users have to actually install the update (tracked at [routersecurity.org](https://routersecurity.org/bugs.php)).
- **UPnP and similar protocol weaknesses** — see traversal table above.

Post-2020, more expensive equipment tends to offer better protection: VLANs, automatic updates, etc.

## Case study: Netgear Nighthawk RAX43 (2021)

Multiple vulnerabilities were found allowing **unauthenticated command injection as root** — i.e. no login required to run arbitrary commands with full router privileges. See the [Tenable advisory](https://www.tenable.com/security/research/tra-2021-55) (TRA-2021-55).

## Defences

- Change all default passwords before deployment.
- Keep router firmware updated — treat it like any other network device on a patch schedule.
- Disable UPnP unless a specific application genuinely needs it.
- On higher-end / newer equipment, use VLAN segmentation to isolate untrusted devices (IoT, guest WiFi) from the main network.
- Remember NAT is not a firewall — don't rely on it as your only network boundary defence.

## See also

- [[Attack Surface]] — the router sits squarely on the network attack surface.
- [[nmap]] — used to discover what a router / NAT boundary is actually exposing.
- Reading: [[Week 02 - Scanners Live in Vain]]
