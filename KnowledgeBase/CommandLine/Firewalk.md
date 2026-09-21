# Firewalk

Firewalk (Kali Linux) is a reconnaissance tool that uses the IP [Time to Live](https://en.wikipedia.org/wiki/Time_to_live) (TTL) field to probe **through** a firewall, mapping what it actually allows past it.

## How it works

Some firewalls behave differently — for example, in response timing — depending on whether a probed host exists on the far side or not. Firewalk exploits this by crafting packets whose TTL expires exactly one hop past the firewall, using the resulting ICMP "time exceeded" (or its absence) to infer what the firewall is willing to forward, without needing a direct response from the target itself.

This is one of the [[Router and NAT Attacks|firewall limitation]] techniques covered in Week 2: firewalls generally allow outgoing traffic but block incoming, and behavioural side-channels like response timing can be used to probe them from the outside.

## See also

- [[Router and NAT Attacks]] · [[Attack Surface]]
- [[nmap]]
- Reading: [[Week 02 - Scanners Live in Vain]]
