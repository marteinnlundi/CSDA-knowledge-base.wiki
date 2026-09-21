# masscan and zmap

`masscan` and `zmap` are both full-internet-scale port scanners — where [[nmap]] does deep scanning of a limited range, these are built to scan the **entire IPv4 internet in a few hours**.

> [!WARNING]
> **Do not use without permission**
> Lecture is explicit: **do not run these on a campus or shared network without permission.** Both tools are extremely noisy and reliably trip an [[Attack Surface|IDS]] — see [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)|network monitoring]] and stealth-scanning notes on the [[nmap]] page.

## Tools

| Tool | Source | Notes |
|---|---|---|
| `zmap` | [github.com/zmap/zmap](https://github.com/zmap/zmap) | Scans the entire IPv4 address space in a few hours |
| `masscan` | [github.com/robertdavidgraham/masscan](https://github.com/robertdavidgraham/masscan) | Same class of tool — very fast, very noisy |

## Why this scale of scanning is different from nmap

- IPv4's address space (~4.3 billion addresses) is small enough to brute-force scan in hours with enough parallelism.
- IPv6's address space is far larger — brute-force scanning it directly isn't practical, which is why IPv6 reconnaissance instead relies on sampling known allocation blocks (see [[netdiscover]] and [[nmap]] for the IPv6-specific approach).
- Both tools are commonly followed up with [[nmap]] for deep inspection of whatever hosts they find responsive.

## See also

- [[nmap]] · [[netdiscover]]
- [[Attack Surface]] · [[Router and NAT Attacks]]
- Reading: [[Week 02 - Scanners Live in Vain]]
