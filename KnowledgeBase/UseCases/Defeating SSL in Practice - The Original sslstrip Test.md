# Defeating SSL in Practice - The Original sslstrip Test

> [!NOTE]
> **TLDR**
> The 2009 Black Hat talk that introduced [[SSL Stripping and HSTS Bypass|SSL stripping]] to the world — and a live 24-hour test proving it worked devastatingly well against ordinary internet users.

## What happened

At Black Hat DC 2009, Moxie Marlinspike presented "New Tricks for Defeating SSL in Practice," introducing the technique now known as SSL stripping (see [[SSL Stripping and HSTS Bypass]] for the mechanism itself). Alongside the core technique, the talk covered abusing certificate-chain `basicConstraints` fields and homograph/IDN look-alike URLs to make forged certificates and spoofed domains look convincing.

To demonstrate the attack wasn't just theoretical, Marlinspike ran it live against real internet traffic for **24 hours**. The result: **hundreds of captured logins, credit card numbers, and PayPal sessions** — with no victims noticing anything was wrong. No certificate warning ever fired, because the victims' connections were never actually encrypted in the first place; the attack simply kept them on plain HTTP the whole time.

## Why it matters

This talk is the direct ancestor of [[HTTP Strict Transport Security (HSTS)|HSTS]] — HSTS exists specifically because this demonstration showed how easily "the user will notice the padlock is missing" fails as a security assumption in practice. It's also a good early example of a MitM attack that requires no sophisticated cryptographic break at all — it works entirely by exploiting a *behavioural* gap (users following HTTP links to reach HTTPS sites), not a flaw in TLS itself.

## See also

- [[SSL Stripping and HSTS Bypass]] · [[HTTP Strict Transport Security (HSTS)]] · [[mitmproxy]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
- [Read the slides (PDF)](https://blackhat.com/presentations/bh-dc-09/Marlinspike/BlackHat-DC-09-Marlinspike-Defeating-SSL.pdf)
