# NotPetya (2017)

> [!NOTE]
> **TLDR**
> June 2017: Russian GRU-built malware disguised as ransomware, but actually built purely to **destroy** data. Delivered via a poisoned update to Ukrainian tax software **M.E.Doc** (a supply-chain compromise), it then wormed through networks using the NSA-derived **EternalBlue** SMB exploit plus [[Mimikatz|credential theft]] — and spread far beyond Ukraine. The White House put total global damage near **$10 billion**.

## What happened

NotPetya looked like ransomware (encrypted files, a ransom note) but had no real way to decrypt what it encrypted — its actual objective was destruction, dressed up as extortion. Distribution used a **supply-chain attack**: a compromised update to M.E.Doc, tax-filing software mandatory for doing business in Ukraine, silently pushed the malware to every machine that updated it. From there, it spread laterally using:

- **EternalBlue** — the leaked NSA exploit against the Windows SMB protocol (the same exploit class behind WannaCry weeks earlier).
- **[[Mimikatz]]** — harvesting credentials from memory to move to machines EternalBlue alone couldn't reach.

## Cost

| Organisation | Estimated damage |
|---|---|
| Maersk (shipping) | $250–300M |
| Merck (pharma) | $870M |
| FedEx / TNT Express | $400M |
| Mondelēz | $190M |
| **Total (White House estimate)** | **~$10B** |

## Why it matters here

- **A worm, not a targeted intrusion**: once inside one network via the supply-chain foothold, NotPetya needed no further attacker input to spread — this is [[Windows Privilege Escalation|lateral movement]] and [[Mimikatz|credential theft]] running fully automated, the same primitives covered elsewhere in this course applied at worm speed and scale.
- **Cross-border spillover**: intended for Ukraine specifically, NotPetya's self-propagating design meant it didn't respect any boundary — a direct illustration of why [[Defence in Depth]]'s segmentation argument matters even for organisations with no obvious connection to the original target.
- **Backup design matters, not just backup existence**: Maersk's own public account of recovery credits a single domain controller in Ghana — offline at the moment of infection purely due to a power outage — with saving their entire Active Directory forest. Contrast with [[South Korean Data Centre Fire (858TB Lost, No Backup)|the 2025 NIRS data-centre fire]], where "too large to back up" meant 858TB was simply never backed up at all.
- Columbia SIPA's case study frames the concrete lessons as: network segmentation, and backups tested against the assumption of **total** failure, not partial.

## See also

- [[Mimikatz]] · [[Windows Privilege Escalation]] · [[Defence in Depth]]
- [[The Hafnium Exchange Attack (ProxyLogon)]] · [[South Korean Data Centre Fire (858TB Lost, No Backup)]]
- Reading: [[Week 07 - Windows Inside]]
- [Columbia SIPA case study (PDF)](https://www.sipa.columbia.edu/sites/default/files/2022-11/NotPetya%20Final.pdf)
