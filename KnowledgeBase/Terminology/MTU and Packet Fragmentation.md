# MTU and Packet Fragmentation

> [!NOTE]
> **TLDR**
> Every link has a maximum packet size ([MTU](https://en.wikipedia.org/wiki/Maximum_transmission_unit)). When a packet is too big, it either gets fragmented or dropped — and both outcomes create real attack and reliability surface.

## Key terms

- **MTU (Maximum Transmission Unit)** — the size of a packet a link can carry.
- **PDU (Protocol Data Unit)** — a generic unit of data at some protocol layer.
- **Header** — protocol information for a packet.
- **Payload** — the user data being transmitted.
- **Fragmentation** — breaking a packet up into smaller pieces for transmission across a link with a smaller MTU.
- **DF (Do Not Fragment) flag** — set in the IP header (RFC 791); if a router can't honour it, it should return an [[Internet Control Message Protocol (ICMP)|ICMP]] "destination unreachable" message.

## Protocol packet sizes (bytes)

| Protocol | Minimum | Maximum | Comment |
|---|---|---|---|
| IPv4 | 68 | 65,555 | |
| IPv6 | 1280 | up to 4GB | with optional jumbogram |
| Ethernet v2 | 64 | 1500 | |
| Token Ring (802.5) | — | 4352 | |
| Frame Relay | 46 | 4,470 | |
| ATM | 53 | 53 | Fixed length |

## Why this matters for security and reliability

- **Fragment loss loses the whole packet** — if all fragments must arrive for reassembly, losing just one fragment means retransmitting the entire original packet (fragments themselves can't be individually retransmitted).
- **ICMP is often blocked** (see [[Internet Control Message Protocol (ICMP)|ICMP]]), so DF-triggered "too big" signals frequently never make it back to the sender — silently breaking path-MTU discovery.
- **Large packets cost memory** at receivers, which have to buffer fragments until reassembly completes.
- **Load balancing and fragmentation interact badly** — if fragments of one logical message get routed to different backend devices, the load balancer itself has to do reassembly.
- In practice, most devices run Ethernet with a 1500-byte MTU, which sidesteps most of this — but it's exactly the kind of edge case that shows up when things get scanned, tunnelled, or deliberately abused.

## See also

- [[Internet Control Message Protocol (ICMP)]] · [[nmap]]
- Reading: [[Week 02 - Scanners Live in Vain]]
