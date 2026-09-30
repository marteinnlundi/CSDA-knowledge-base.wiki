# Remote Access Trojan (RAT)

> [!NOTE]
> **TLDR**
> A [Remote Access Trojan](https://en.wikipedia.org/wiki/Remote_access_trojan) (also "Remote Administration Tool") is malware that hands an attacker interactive remote control of a compromised machine, typically over some form of Command and Control (C2), while masquerading as legitimate software.

## How it hides

- Filenames with spaces or characters that look like legitimate software — e.g. `"bash "` with a trailing space.
- Dot-files (hidden on Linux by convention: `.something`).
- Code embedded inside otherwise-legitimate `.dll`s or shared libraries.

## Detection strategies (from lecture)

- **Monitor the network** for abnormal behaviour — e.g. internal honeypots that shouldn't ever see traffic.
- **Monitor computers** for abnormal behaviour — e.g. unexpectedly altered files.
- **Monitor for specific, known-bad indicators** — filenames, dot-files, and other tells, while accepting that "human ingenuity is boundless": no fixed list of indicators will ever be complete.

## Where it connects

A RAT is the payload that follow-on techniques ([[Windows Privilege Escalation|credential theft, lateral movement]]) build on once it's running — see [[The Hafnium Exchange Attack (ProxyLogon)]] for a worked example (web shells plus Nishang/PowerCat-based reverse-shell access) and [[NotPetya (2017)]] for one that used a worm instead of a RAT to spread, but the same C2-adjacent tradecraft to move laterally.

## See also

- [[Advanced Persistent Threat (APT)]] · [[Reverse Shell]] · [[Lateral Movement]]
- [[The Hafnium Exchange Attack (ProxyLogon)]] · [[NotPetya (2017)]]
- Reading: [[Week 07 - Windows Inside]]
