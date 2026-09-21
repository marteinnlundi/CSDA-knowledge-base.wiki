# nmap

[Nmap](https://en.wikipedia.org/wiki/Nmap) ("Network Mapper", [nmap.org](http://nmap.org)) is described in lecture as the **"swiss army knife of network scanning."** It does deep scanning of IP ranges, including OS detection, and is the main reconnaissance tool used in this course.

> [!WARNING]
> **Get permission first**
> Only scan systems or networks you own or have explicit **written** permission to test. See the course's Week 1 hazard warning. Broad scanning on the open internet is very detectable — firewalls and an [[Network IDS Tools (Snort, Suricata and Zeek)|IDS]] will log and block it.

## Quick reference

| Flag | Effect |
|---|---|
| `-vv` | Increased verbosity |
| `--script vuln <target>` | Look for common vulnerabilities |
| `-sC <target>` | Scan for commonly used ports and services |
| `-sS` | TCP SYN scan |
| `-A` | Identify host OS, version detection, traceroute |
| `-T0` … `-T5` | Tune scan speed: `0` = paranoid (slowest, stealthiest), `5` = aggressive (fastest, loudest) |
| `-6 <ipv6-address>` | Scan an IPv6 target |

Parallel scans are possible with nmap but can be dangerous (easy to overload a target or trip an IDS).

## Example commands

Scan every host on a local /24 network, aggressively, with OS/version detection:

```bash
nmap -A -T4 192.168.1.1/24
```

Scan a single IPv6 target:

```bash
nmap -6 ::ffff:c0a8:1
```

## Stealth scanning

Slowing a scan down trades speed for a lower chance of detection:

```bash
nmap -T2 <target>
```

- `masscan` and `zmap` can scan the entire IPv4 internet in a few hours, but are noisy and get flagged by IDS tooling — **do not run these on a campus/shared network without permission.**
- Attackers evading detection typically randomise address order and stretch a scan over days, or distribute it across a botnet so no single source IP looks suspicious.

## Case study: bypassing a load balancer via banner grabbing

An `nmap` scan against a site behind a load balancer can pull the TLS certificate's **Subject Alternative Name** field — which sometimes leaks the real backend hostnames the load balancer was meant to hide, letting an attacker reach servers directly. The same writeup also used `-T2` to slow the scan and dodge an IDS, and looked for risky exposed HTTP methods (`PUT`/`DELETE`/`TRACE`). See [[Week 02 - Scanners Live in Vain]] for the full reading summary.

## See also

- [[Attack Surface]] — nmap is how you go find it.
- [[Router and NAT Attacks]]
- Reading: [[Week 02 - Scanners Live in Vain]]
