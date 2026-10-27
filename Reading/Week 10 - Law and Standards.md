# Week 10 — Law and Standards

> [!NOTE]
> **TLDR**
> - The week turns from attack technique to the law and committees sitting above all of it. [[Cybersecurity Standards and Frameworks|Standards and frameworks]] are, in theory, a neutral point of agreement; in practice a small group writes them, membership is expensive, and big companies dominate — exactly the tension the [[RFC and the IETF Standards Process|IETF's own process]] ("rough consensus and running code," not a vote) was built to resist.
> - [[GDPR (General Data Protection Regulation)|GDPR]] gets the bulk of the lecture: what counts as [[Personal Data (GDPR)|personal data]], the [[Six Principles of Data Collection (GDPR)|six principles]] governing it, [[Consent (GDPR)|consent]], the cluster of [[GDPR Data Subject Rights (Access, Erasure and Breach Notification)|access/erasure/breach-notification rights]], [[Data Portability (GDPR)|portability]], [[Privacy by Design (GDPR)|privacy by design]], the [[Data Protection Officer (DPO) and Data Protection Authority (DPA)|DPO and DPA]], and its reach via [[Extra-Territorial Jurisdiction (ETJ)|extra-territoriality]].
> - [[Health Data (GDPR)|Health data]] gets its own section — higher protection, but a contested Article 89 research exemption that opens the door to "standard shopping" across member states.
> - The week closes on [[NIS1, NIS2 and DORA (EU Network and Information Security Law)|EU network-security law]]: NIS1's CSIRTs, NIS2's essential-vs-important split and 24h/72h/1-month reporting clock, and DORA doing the same for finance. Running joke on the slide: "wait until he finds out about DORA."

## Lecture — Law and Standards (Jacky Mallett, 20 Oct 2026)

Seven sections:

1. **Introduction** — opens on the NIS2 Directive's own two dates (adopted 16 January 2024, effective 17 October 2024) as the week's organising example of how slowly and formally this kind of law actually lands. See [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]].
2. **Cybersecurity Standards** — why standards exist in theory vs. practice, the standards/frameworks distinction, and the industry-specific examples: [[Cybersecurity Standards and Frameworks|ISO/IEC 27001, NIST CSF, MITRE ATT&CK, HIPAA and NERC-CIP]].
3. **GDPR (2016)** — opens with Iceland's own pre-GDPR data-protection history (Persónuvernd, the 1995 EU predecessor directive, the Biobanks Act) before the regulation itself. See [[GDPR (General Data Protection Regulation)]].
4. **History** — a quick run through electronic-crime law: 1872 US Code 1341 (wire fraud, originally about telegraphy), the 1984 US Computer Fraud and Abuse Act, 1995's lifting of commercial restrictions on the internet, the 1998 G8 communiqué on cybercrime, and a 2000 UN resolution on criminal misuse of IT. Pairs this with a taxonomy of electronic crime (wire fraud, spam, data theft, identity theft, ransomware, information warfare, physical infrastructure attacks) and an aside on the particular shape of **state-level attacks** — better-resourced, playing a long strategic game across several fronts at once (DoS as distraction, website defacement, probing financial infrastructure, attacking power-grid control systems, interfering with cryptographic standards), sometimes acting in concert with domestic companies, and sometimes simply choosing not to disclose a known issue. See [[Advanced Persistent Threat (APT)]] and [[Categories of Security Threat]] for the course's existing vocabulary for this.
5. **Legal Frameworks** — the bulk of the lecture: [[Extra-Territorial Jurisdiction (ETJ)|extra-territoriality]] as a general legal concept, then GDPR in depth — [[Personal Data (GDPR)|what counts as personal data]] (plus the prohibited/special categories and their exemptions), [[GDPR Data Subject Rights (Access, Erasure and Breach Notification)|data subject rights]] (breach notification, access, the one-month clock, right to be forgotten, backups), [[Data Portability (GDPR)|portability]], [[Privacy by Design (GDPR)|privacy by design]], [[Six Principles of Data Collection (GDPR)|the six principles of data collection]], [[GDPR (General Data Protection Regulation)|penalties]], and the [[Data Protection Officer (DPO) and Data Protection Authority (DPA)|DPO/DPA]]. Closes on practical implications (know your data's physical origin and storage location, encryption effectively required, network segregation) — and a one-slide joke foreshadowing DORA.
6. **Health Data** — [[Health Data (GDPR)|higher protection under Recital 53]], the Article 89 scientific-research exemption, Recital 159's broad reading of "research," and the real-world tension of "standard shopping" across jurisdictions, plus a UK 2022 survey on GDPR's impact on cybersecurity practice and a closing checklist of practical data questions.
7. **European Network and Information Security (NIS)** — [[NIS1, NIS2 and DORA (EU Network and Information Security Law)|NIS1's CSIRT/authority requirement]], NIS2's strengthened governance and essential-vs-important entity split, and NIS2's penalty structure (€10M/2% vs €7M/1.4%, whichever higher).

## The Making of an RFC in Today's IETF — APNIC Blog, 2020

How an internet standard actually gets made now, versus the informal early days: an idea starts as an **Internet-Draft**, gets adopted into a **working group** if there's interest, is argued over on mailing lists and at meetings until the group reaches **rough consensus** (not a vote — "the sense of the room," no serious unanswered objections), then clears **IETF Last Call** and **IESG** review before the **RFC Editor** publishes it as a numbered **RFC**. Only some RFCs are actual standards; others are informational, experimental, or best-current-practice. See [[RFC and the IETF Standards Process]].

- **Why it matters:** shows how the standards underpinning security protocols are actually produced and governed — slow, social, consensus-driven, not handed down from on high.
- [Read the post](https://blog.apnic.net/2020/07/13/the-making-of-an-rfc-in-todays-ietf/)

## DoD Cybersecurity Policy Chart — DoD CIO / CSIAC

A single wall-chart mapping essentially every US Department of Defense cybersecurity-related policy, law and standard onto one picture, organised around "Build and Operate a Trusted DoDIN." A concrete look at how tangled "law and standards" gets at the scale of a real organisation. Full writeup: [[Cybersecurity Standards and Frameworks]].

- **Why it matters:** a real-world example of how standards and frameworks stack up and overlap.
- [Read the chart (CSIAC)](https://csiac.org/the-dod-cybersecurity-policy-chart/)

## NIS2 Directive (Directive (EU) 2022/2555) — EUR-Lex

The EU's main cybersecurity law, in force since 16 January 2023, with national transposition due by 17 October 2024. Replaces the 2016 NIS directive and widens the net to many more sectors, split into **essential** and **important** entities, each with risk-management obligations, a staged reporting clock (24h/72h/1 month), and accountable senior management. See [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]].

- **Why it matters:** the primary legal text behind the emerging European security standard the course flags most heavily.
- [Read the directive (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2022/2555)

## New EU Cyber Law NIS2 Enters Into Force — InsidePrivacy (Covington), 2023

A plain-language law-firm summary of NIS2: the size thresholds (essential ≈ 250+ staff / €50M turnover; important ≈ 50+ staff / €10M turnover), the sector lists, the staged 24h/72h/1-month reporting, and the enforcement regime (essential entities auditable any time; important entities mainly after an incident). Fines reach €10M/2% (essential) and €7M/1.4% (important), whichever is higher. Member states had to list their covered entities by April 2025. See [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]].

- **Why it matters:** turns the legal text into the practical obligations a business actually has to meet.
- [Read the summary](https://www.insideprivacy.com/cybersecurity-2/new-eu-cyber-law-nis2-enters-into-force/)

## Quick terms this week

| Term | Definition |
|---|---|
| [Cybersecurity standard](https://en.wikipedia.org/wiki/Cyber_security_standards) | A codified agreement on best practice/acceptable implementation, meant to give consistency and shared expectations — in theory neutral, in practice committee-dominated. See [[Cybersecurity Standards and Frameworks]]. |
| [ISO/IEC 27001](https://en.wikipedia.org/wiki/ISO/IEC_27001) | The international ISMS certification standard — an organisation-level "are you managing security properly" check. See [[Cybersecurity Standards and Frameworks]]. |
| [NIST Cybersecurity Framework (CSF)](https://www.nist.gov/cyberframework) | US framework organising security into Identify/Protect/Detect/Respond/Recover + Govern. See [[Cybersecurity Standards and Frameworks]]. |
| [MITRE ATT&CK](https://attack.mitre.org/) | Catalogue of real adversary tactics and techniques, used for detection mapping and red-teaming. See [[Cybersecurity Standards and Frameworks]]. |
| [HIPAA](https://en.wikipedia.org/wiki/Health_Insurance_Portability_and_Accountability_Act) | US industry-specific legal standard for health-data privacy and security. See [[Cybersecurity Standards and Frameworks]]. |
| [NERC-CIP](https://en.wikipedia.org/wiki/North_American_Electric_Reliability_Corporation#Critical_infrastructure_protection) | US electric-grid critical-infrastructure protection standards. See [[Cybersecurity Standards and Frameworks]]. |
| [RFC](https://en.wikipedia.org/wiki/Request_for_Comments) | A numbered, permanent internet technical document published by the RFC Editor; some are standards, others informational. See [[RFC and the IETF Standards Process]]. |
| [IETF & Internet-Draft](https://www.ietf.org/) | The body that develops internet standards through working groups; a proposal starts life as a temporary, 6-month Internet-Draft. See [[RFC and the IETF Standards Process]]. |
| [Rough consensus](https://en.wikipedia.org/wiki/Rough_consensus) | The IETF's decision rule — "the sense of the room," not a vote. See [[RFC and the IETF Standards Process]]. |
| [IESG / IAB / IRTF](https://en.wikipedia.org/wiki/Internet_Engineering_Steering_Group) | The IETF's standards-approval, architectural-oversight, and research bodies respectively. See [[RFC and the IETF Standards Process]]. |
| [BCP & STD](https://en.wikipedia.org/wiki/Best_current_practice) | Labels on an RFC number: Best Current Practice vs. full Internet Standard status. See [[RFC and the IETF Standards Process]]. |
| [Personal data](https://gdpr-info.eu/art-4-gdpr/) | Any information relating to an identifiable individual — broad by design, and can arise by cross-reference. See [[Personal Data (GDPR)]]. |
| [Six principles of data collection](https://gdpr-info.eu/art-5-gdpr/) | Lawful, purpose-limited, minimal, accurate, time-limited, secure. See [[Six Principles of Data Collection (GDPR)]]. |
| [Consent](https://gdpr-info.eu/art-7-gdpr/) | Must be intelligible, purpose-stated, and as easy to withdraw as to give; age 16, not lowerable below 13. See [[Consent (GDPR)]]. |
| [Right to be forgotten](https://gdpr-info.eu/art-17-gdpr/) | Erasure of personal data, weighed against public interest; applies even to backups. See [[GDPR Data Subject Rights (Access, Erasure and Breach Notification)]]. |
| [Data portability](https://gdpr-info.eu/art-20-gdpr/) | Right to receive and transmit your data in a machine-readable format. See [[Data Portability (GDPR)]]. |
| [Privacy by design](https://gdpr-info.eu/art-25-gdpr/) | Data protection built in from the design phase, not bolted on later. See [[Privacy by Design (GDPR)]]. |
| [Data Protection Officer (DPO)](https://gdpr-info.eu/art-37-gdpr/) | Mandated, impartial compliance officer — required above certain thresholds or for sensitive data. See [[Data Protection Officer (DPO) and Data Protection Authority (DPA)]]. |
| [Data Protection Authority (DPA)](https://en.wikipedia.org/wiki/Data_protection_authority) | National regulator enforcing GDPR; no clean "one-stop shop" across member states. See [[Data Protection Officer (DPO) and Data Protection Authority (DPA)]]. |
| [Extra-Territorial Jurisdiction (ETJ)](https://en.wikipedia.org/wiki/Extraterritorial_jurisdiction) | A law reaching beyond its own borders — GDPR, piracy, war-crimes courts. See [[Extra-Territorial Jurisdiction (ETJ)]]. |
| [NIS Directive (NIS1, 2016)](https://en.wikipedia.org/wiki/NIS_Directive) | The EU's first network-and-information-security directive — CSIRTs, a national authority, operators of essential services. See [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]]. |
| Essential vs important entities (NIS2) | NIS2's two supervision tiers, by sector and risk. See [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]]. |
| [DORA](https://en.wikipedia.org/wiki/Digital_Operational_Resilience_Act) | EU regulation for financial-sector ICT operational resilience, applies 17 Jan 2025. See [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]]. |
| [CSIRT](https://en.wikipedia.org/wiki/Computer_emergency_response_team) | Computer Security Incident Response Team — the national/organisational incident-response body NIS1 mandated. See [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]]. |

## See also

- **KnowledgeBase:** [[Cybersecurity Standards and Frameworks]] · [[RFC and the IETF Standards Process]] · [[GDPR (General Data Protection Regulation)]] · [[Personal Data (GDPR)]] · [[Six Principles of Data Collection (GDPR)]] · [[Consent (GDPR)]] · [[GDPR Data Subject Rights (Access, Erasure and Breach Notification)]] · [[Data Portability (GDPR)]] · [[Privacy by Design (GDPR)]] · [[Data Protection Officer (DPO) and Data Protection Authority (DPA)]] · [[Extra-Territorial Jurisdiction (ETJ)]] · [[Health Data (GDPR)]] · [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]]
- [[Advanced Persistent Threat (APT)]] · [[Categories of Security Threat]] · [[Zero Trust Architecture (Zero Trust Computing)]]
- **Previous week:** [[Week 09 - Fuzzing and Other Animals]]
- **Next week:** [[Week 11 - AI Will Save Us]]
