# Signature vs Anomaly Detection

> [!NOTE]
> **TLDR**
> Two [detection models](https://en.wikipedia.org/wiki/Intrusion_detection_system#Detection_methods), each with a fatal flaw. **Signature-based** matches known-bad patterns — and signatures can be altered. **Anomaly-based** flags deviations from normal — and defining "normal" at scale is the hard part. Every monitoring tool in the course sits somewhere between the two.

## The logging problem underneath

Before either model applies, there is a prior question the lecture raises: **most logs are not forensics or audit logs at all.** They are developer debugging output, or informational. And even where they *are* audit logs — what is being measured? Network activity? Unusual CPU? Disk activity? Especially at scale, knowing what normal looks like is genuinely challenging.

## Signature-based

Matches traffic, files or behaviour against a database of known-bad patterns.

- Cheap, precise, explains itself, and catches everything already catalogued.
- Fails completely on anything novel — and signatures can be deliberately altered. [[Windows Defender and AMSI (Antimalware Scan Interface)|AMSI]] and [[Smart App Control and WDAC]] are both signature-based, which is exactly why obfuscators exist.
- The sharpest current example is AI-generated malware: every build is unique, so there is no signature to match. See [[AI-Coded Malware - Vibe Coding Against Active Directory]] — the lesson there being that AI can change the syntax but not the underlying mechanics, so detection has to move to **behaviour**.

## Anomaly-based

Builds a baseline of expected activity and flags deviations.

- Can in principle catch the unknown.
- "What is an anomaly?" is unanswered in the general case. Baselining is also what [[Zero Trust Architecture (Zero Trust Computing)|zero trust]] demands, and the same objection applies: every flagged condition costs real time and expertise to investigate.
- Drives the false-positive problem that makes [[SIEM (Security Information and Event Management)|SIEM]] output hard to act on and keeps [[SOC (Security Operations Centre)|Tier 1 analysts]] busy.

## Attacker responses to monitoring

Whichever model is used, detection is also a *rate* problem, and attackers tune to it:

- **Slow the attack down** below the monitoring interval — trivial, and defeats threshold-based rules outright. (The lecture illustrates this with Cisco firewall sensitivity settings: the thresholds are a published, tunable number.)
- **Spread the scan** over multiple hosts or a botnet, so no single source crosses a threshold.
- **[[Password Spraying and Credential Stuffing|Password spraying]]** — one common password against many accounts, as slowly as once a day, instead of brute-forcing one account.
- **[[Password Spraying and Credential Stuffing|Credential stuffing]]** — reuse credentials leaked from another system entirely, so there is no failed-login pattern to detect at all.

## See also

- [[SIEM (Security Information and Event Management)]] · [[SOC (Security Operations Centre)]] · [[Windows Event Log and Event Viewer]]
- [[Network IDS Tools (Snort, Suricata and Zeek)]] · [[Host IDS Tools (OSSEC and Samhain)]] · [[Honeypot]]
- [[Password Spraying and Credential Stuffing]] · [[Smart App Control and WDAC]] · [[Windows Defender and AMSI (Antimalware Scan Interface)]]
- Reading: [[Week 08 - Identity and Access Management]]
