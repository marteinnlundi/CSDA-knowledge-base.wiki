# Pharming

> [!NOTE]
> **TLDR**
> [Pharming](https://en.wikipedia.org/wiki/Pharming) redirects a user from a legitimate site to a fake one — via DNS poisoning or hosts-file tampering — to harvest credentials. Unlike phishing, **no bad-link click is needed**: the user can type the correct address and still land on the attacker's site.

## Definition

Redirecting users to a fake website that impersonates a legitimate one, typically by corrupting DNS resolution or a local hosts file, so that normal navigation (not a phishing link) delivers the victim to attacker-controlled infrastructure.

## Related techniques

- **DNS spoofing** — poisoning a resolver so it returns a malicious IP for a legitimate domain; see [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]].
- **Registry-based DNS hijacking** — malware can silently point a Windows machine at rogue DNS servers by editing the registry directly, bypassing the normal Control Panel view; see [[The DNS Unlocker Adware Campaign]] for a worked example.

## See also

- [[Spoofing]] · [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]] · [[The DNS Unlocker Adware Campaign]]
- Reading: [[Week 02 - Scanners Live in Vain]] · [[Week 05 - Man-in-the-Middle and Injection Attacks]]
