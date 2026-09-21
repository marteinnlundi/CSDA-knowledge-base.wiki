# The DNS Unlocker Adware Campaign

> [!NOTE]
> **TLDR**
> A [potentially unwanted application](https://en.wikipedia.org/wiki/Potentially_unwanted_program) that hijacks a victim's DNS settings to inject ads — and hides the change from the very Windows control panel a user would check to look for it.

## What happened

ESET's WeLiveSecurity (J. Rodewald, 2016) analysed "DNS Unlocker," a PUA that points a victim's machine at rogue DNS servers. Once in place, it poisons responses for domains like `google-analytics.com`, redirecting them to inject ads and scam pop-ups into pages the victim visits — pages that would otherwise have nothing to do with the attacker at all.

The clever part is how it hides. Windows normally lets a user check their DNS configuration through the Control Panel GUI, which shows either "obtain DNS automatically" or a specific static server. DNS Unlocker writes its rogue DNS servers as a **space-delimited list directly into the Windows registry** — a format the Control Panel GUI doesn't parse or display. The result: the GUI keeps showing "obtain DNS automatically" as if nothing were configured, while the hidden static entries are what the system actually uses. A user checking the normal way finds nothing wrong.

Microsoft **declined to classify this as a vulnerability**, since installing it requires administrator rights in the first place — the same reasoning that classifies a lot of adware/PUA behaviour as a grey area rather than outright malware.

## Why it matters

This is a concrete case for two ideas the course returns to: **DNS as an attack surface** (see [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]]) even without a network-level MitM — this attack works entirely through local configuration — and how attacks specifically target the *tools a user would use to check for compromise*, not just the compromise itself. Hiding from the GUI that's supposed to reveal your configuration is a small, effective piece of tradecraft.

## See also

- [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
- [Read the analysis](https://www.welivesecurity.com/2016/06/02/crouching-tiger-hidden-dns/)
