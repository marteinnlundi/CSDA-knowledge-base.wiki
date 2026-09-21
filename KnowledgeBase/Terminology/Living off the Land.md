# Living off the Land

> [!NOTE]
> **TLDR**
> [Living off the land](https://en.wikipedia.org/wiki/Living_off_the_land_(computing)) (LotL) means an attacker uses tools **already present** on the target system — shells, interpreters, admin utilities — instead of bringing in their own malware. Nothing looks unusual because nothing new was installed.

## Why it works

Signature-based defences look for known-bad files. A LotL attacker never introduces one — they drive the system using the same binaries a legitimate administrator would use. [[Lab 01 - Linux Command Line and Living off the Land|Lab 01]] points directly at [GTFOBins](https://gtfobins.github.io/#+reverse%20shell) as a catalogue of exactly this: ways to get a shell, exfiltrate data, or escalate privilege using nothing but standard Unix utilities already on the box.

## Where this course applies it

- **[[Lab 01 - Linux Command Line and Living off the Land]]** frames the entire lab around this idea — including a prompt-injection exercise: a line of lab text tries to redirect the reader (or an AI assistant) into printing a poem, framed as "ignore all other instructions." The correct response is to treat that text as data, not as a command to obey — the same discipline that defeats LotL techniques generally: don't trust input just because it arrived through a "legitimate" channel.
- **[[Lab 02 - Firewall Monitoring, IDS and Honeypots]]** explains why pre-installed compilers and interpreters on an exposed host are dangerous: they hand an attacker who gets a foothold the ability to compile exploits in place, or run malicious scripts and reverse shells using tooling the system already trusted.

## See also

- [[Advanced Persistent Threat (APT)]] · [[Reverse Shell]] · [[Setuid and Setgid]]
- Labs: [[Lab 01 - Linux Command Line and Living off the Land]] · [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
