# Zero Trust Architecture (Zero Trust Computing)

> [!NOTE]
> **TLDR**
> "Never trust, always verify" — no user, device, or network segment is trusted by default just because it's inside the perimeter. [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) (2020) formalised it; NIST (US) and NCSC (UK) both recommended it from 2018/19. The idea itself dates to 1994 (Stephen Marsh).

## What it replaces

The old model is the lecture's own image: **firewalls as Gandalf on the bridge at Moria** — "thou shalt not pass" at the perimeter, but once you're inside, you're mostly trusted. That collapses badly once *anything* gets past the firewall (phishing, a compromised laptop, a supply-chain package) — see [[NotPetya (2017)]] for what happens when a single trusted update channel is the entire perimeter.

## What zero trust requires instead

- A single strong source of user identity.
- Both **user and machine** authentication — not just the human.
- Additional context: e.g. machine health, not just "is this the right password."
- Authorization and access-control policies enforced **within each application**, not only at the network edge.
- **Baselining**: monitor network activity, CPU load, and user access/behaviour against an expected norm, and flag deviations.
- **Whitelisting over blacklisting**: restrict and secure access to a known-good set, rather than trying to enumerate every bad thing in advance — blacklisting is provably impossible to complete, since proving a negative ("this is definitely not a threat") can't be done for all future threats.

## The catch

- Each abnormal condition flagged costs real time, money, and expertise to investigate.
- It's considerable overhead layered onto the whole organisation.
- It creates expertise clashes, especially with development teams who want fewer gates.
- And it runs straight into [[Quis Custodiet Ipsos Custodes]]: continuous verification just relocates the trust problem rather than solving it — something still has to be the source of truth for identity, and that something can itself be wrong or compromised. [[Fischer Consensus (FLP Impossibility)]] is the course's formal grounding for why that guarantee can't be made perfectly, even in principle.
- And, per the lecture's pivot into its tools section: zero trust assumes you can verify what's running — but do you actually know what's running on your own computer? (See [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)]] and [[Windows Defender and AMSI (Antimalware Scan Interface)]] for the tools that try to answer that.)

## See also

- [[Quis Custodiet Ipsos Custodes]] · [[Fischer Consensus (FLP Impossibility)]] · [[Defence in Depth]]
- [[Advanced Persistent Threat (APT)]] · [[Remote Access Trojan (RAT)]]
- [[Adversarial Machine Learning]] — Week 11 re-raises the same "don't trust any single input" problem, this time with the model itself as an untrusted input.
- Reading: [[Week 07 - Windows Inside]] · [[Week 11 - AI Will Save Us]]
