# netdiscover

`netdiscover` is an internal network discovery tool based on [ARP](https://en.wikipedia.org/wiki/Address_Resolution_Protocol) — it is used to scan **within** a local network, not across the open internet.

## How it works

ARP is the network layer 2/3 protocol used to associate MAC addresses with IP addresses. Because ARP traffic only travels within a local broadcast domain, `netdiscover` can only enumerate hosts on the same local segment as the machine running it — unlike [[nmap]], [[masscan and zmap|masscan/zmap]], which operate over routed IP and can reach (or scan) the whole internet.

## When to reach for it

- Enumerating "what else is on this LAN" from a foothold machine, as opposed to scanning a known external target.
- A natural first step before running [[nmap]] against specific hosts it turns up.

## See also

- [[nmap]] · [[masscan and zmap]]
- [[Attack Surface]]
- Reading: [[Week 02 - Scanners Live in Vain]]
