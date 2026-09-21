# Bypassing a Load Balancer via Nmap Banner Grabbing

> [!NOTE]
> **TLDR**
> A load balancer is supposed to shield the real backend servers from the internet. Its own TLS certificate can leak exactly what it's hiding.

## What happened

Security researcher "Psycho Cod3r" documented a reconnaissance technique against a site sitting behind a load balancer. Running [[nmap]] against the load balancer's public IP pulled back its TLS certificate — and the certificate's **Subject Alternative Name** field listed a set of real backend hostnames the load balancer was meant to shield from direct access. With those hostnames in hand, the author could reach the actual backend servers directly, bypassing whatever protection the load balancer was supposed to provide.

Two further techniques from the same writeup:

- **Slowing the scan (`nmap -T2`)** to reduce the chance of tripping an [[Network IDS Tools (Snort, Suricata and Zeek)|IDS]] watching for scan activity.
- **Checking for risky exposed HTTP methods** — `PUT`, `DELETE`, `TRACE` — left enabled on the discovered backend servers, each a potential further foothold beyond simple read access.

## Why it matters

This is a clean example of the course's recurring theme that **defensive layers can leak exactly the information they exist to hide**. A load balancer's entire job is to present one face to the internet and route behind the scenes — but TLS certificates are, by design, public-facing metadata, and a Subject Alternative Name field covering multiple backend hosts defeats the load balancer's isolation before an attacker ever touches the backend itself.

It also demonstrates that "scanning" isn't limited to open-port enumeration — metadata incidentally exposed by a scan (here, certificate contents) can be just as valuable as the scan's primary result.

## See also

- [[nmap]] · [[Router and NAT Attacks]] · [[Attack Surface]]
- Reading: [[Week 02 - Scanners Live in Vain]]
- [Read the writeup](https://psychocod3r.wordpress.com/2021/06/08/nmap-experiment-using-a-banner-grabbing-attack-to-bypass-a-load-balancer/)
