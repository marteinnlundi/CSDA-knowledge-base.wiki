# Week 05 — Man-in-the-Middle and Injection Attacks

> [!NOTE]
> **TLDR**
> - Your own network can be secretly relaying strangers' traffic — check with "Have I Been Proxied?"
> - HTTPS's protections have a surprisingly deep dependency chain: [[SSL Stripping and HSTS Bypass|SSL stripping]] downgrades HTTPS to HTTP, and even [[HTTP Strict Transport Security (HSTS)|HSTS]] — built specifically to stop that — can be defeated by spoofing the victim's NTP clock.
> - LAN-level MitM (ARP/DNS/DHCP spoofing) and [[LDAP Injection]] round out the week: same underlying idea as SQL injection, aimed at the network and the identity backbone instead of a database.

## Have I Been Proxied? — Spur Intelligence

A free tool that checks whether your public IP has been seen in a residential proxy network — i.e. whether apps, browser extensions, VPNs, or smart-TV SDKs on your home network are secretly routing strangers' traffic through your connection. Explains what was observed and which apps/devices to check.

- **Why it matters:** residential proxies as hidden infrastructure for anonymising malicious traffic, and a way to check your own exposure.
- [Check your IP](https://haveibeenproxied.com)

## Crouching Tiger, Hidden DNS — WeLiveSecurity / ESET (J. Rodewald), Jun 2016

An analysis of the "DNS Unlocker" [PUA](https://en.wikipedia.org/wiki/Potentially_unwanted_program), which points a victim's machine at rogue DNS servers to inject ads/scam pop-ups into web pages (via a poisoned `google-analytics.com`). The trick: it writes DNS entries as a space-delimited list directly in the Windows registry, so the Control Panel GUI still shows "obtain DNS automatically" while hidden static servers are actually in use — hard to spot and hard to remove. Microsoft declined to treat it as a vulnerability, since it requires admin rights to install.

- **Why it matters:** DNS hijacking and ad injection, and how attacks hide from the tools admins rely on.
- [Read the analysis](https://www.welivesecurity.com/2016/06/02/crouching-tiger-hidden-dns/)

## New Tricks for Defeating SSL in Practice (sslstrip) — M. Marlinspike, Black Hat DC 2009

The talk that introduced SSL stripping. Since users typically reach HTTPS via an HTTP link or a 302 redirect, a man-in-the-middle can rewrite `https://` to `http://` (and strip secure-cookie flags, sessions, favicons) so the victim stays on unencrypted HTTP while the attacker alone speaks HTTPS to the real server — no certificate warning fires. Also covers cert-chain `basicConstraints` abuse and homograph/IDN look-alike URL tricks. In 24 hours of live testing: hundreds of captured logins, credit cards, and PayPal sessions — nobody balked.

- **Why it matters:** the foundational MiTM technique — HTTPS security often collapses to HTTP's insecurity.
- [Read the slides (PDF)](https://blackhat.com/presentations/bh-dc-09/Marlinspike/BlackHat-DC-09-Marlinspike-Defeating-SSL.pdf)

## Man-in-the-Middle (MitM) Attacks — Survey — Vaadata (A. Traoré), 2024

An overview of [MiTM attacks](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) (intercepting, altering, or injecting into traffic between two parties) and the main LAN techniques: [ARP poisoning](https://en.wikipedia.org/wiki/ARP_spoofing) (fake ARP replies bind the attacker's MAC to a gateway IP), DNS spoofing (poisoning the resolver to redirect to fake sites), and DHCP spoofing (a rogue DHCP server hands out an attacker gateway/DNS). Defences: static ARP, IDS, VLAN segmentation, DHCP snooping, DNSSEC, and TLS/HSTS.

- **Why it matters:** a systematic map of how MiTM is achieved on a network, and how to defend against it.
- [Read the survey](https://www.vaadata.com/en/blog/what-is-a-man-in-the-middle-mitm-attack-types-and-security-best-practices/)

## Bypassing HTTP Strict Transport Security (Delorean) — J. Selvi, Black Hat EU 2014

[HSTS](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) was built to stop sslstrip by forcing HTTPS-only for a `max-age` window. Selvi shows you can defeat it by MiTM-ing the victim's *unauthenticated* NTP time sync (tool: "Delorean") to jump their clock far into the future, expiring the HSTS policy — then sslstrip works again. "Time skimming" chains small jumps to get past OS-level correction limits. Windows was the hardest target (weekly sync, correction caps); Safari's static preload list resisted the attack entirely.

- **Why it matters:** shows how a defence (HSTS) can fail via an unexpected dependency (insecure NTP).
- [Read the paper (PDF)](https://blackhat.com/docs/eu-14/materials/eu-14-Selvi-Bypassing-HTTP-Strict-Transport-Security-wp.pdf)

## How to Avoid LDAP Injection Attacks — Trend Micro, Mar 2023

Explains [LDAP injection](https://en.wikipedia.org/wiki/LDAP_injection) — feeding unsanitised input into LDAP filter queries used for authentication/authorisation. Wildcards (`*`) and injected `)(&)`/OR/AND clauses can bypass login, leak directory data (usernames, passwords, emails), or escalate privileges. Since LDAP commonly backs directory services like Active Directory, it hits the app's identity backbone directly. Fixes: sanitise/escape input, allow-lists, least privilege, and size/timeout limits.

- **Why it matters:** injection against the identity/directory layer, not just a database.
- [Read the article](https://www.trendmicro.com/en_us/research/23/c/avoid-ldap-injection-attacks.html)

## Quick terms this week

| Term | Definition |
|---|---|
| [LAMP](https://en.wikipedia.org/wiki/LAMP_(software_bundle)) | A software stack of Linux, Apache, MySQL, and PHP, commonly used to build and run dynamic websites. |
| [MITM Proxy](https://en.wikipedia.org/wiki/Proxy_server) | A proxy that intercepts communication between a client and server so the traffic can be inspected or modified. See [[mitmproxy]]. |
| [SSLStrip](https://en.wikipedia.org/wiki/SSL_stripping) | A technique that downgrades a user's HTTPS connection to HTTP, letting an attacker intercept unencrypted traffic. |
| [HSTS](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) | A web security policy telling browsers to access a site only through HTTPS. |

## See also

- **KnowledgeBase:** [[SSL Stripping and HSTS Bypass]] · [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]] · [[LDAP Injection]] · [[mitmproxy]]
- **Previous week:** [[Week 04 - The Wild Wide Web]]
- **Next week:** [[Week 06 - Defence in Depth]]
- **Lab:** [[Lab 05 - Exposing the AI-Generated Site to the Internet]]
