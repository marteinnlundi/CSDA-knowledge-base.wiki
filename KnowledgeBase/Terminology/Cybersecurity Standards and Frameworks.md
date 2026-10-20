# Cybersecurity Standards and Frameworks

> [!NOTE]
> **TLDR**
> A **standard** is a codified point of agreement on best practice or acceptable implementation within a technology; a **framework** is a higher-level, system-organisation statement for assessing and improving a security posture. In theory both exist to give consistency and shared expectations; in practice quality is wildly variable, committee membership is expensive, and big companies routinely dominate the process that writes them. See [[RFC and the IETF Standards Process]] for how one of the oldest examples of that process actually runs.

## Why standards exist — theory vs practice

- **In theory:** a single, (hierarchical) point of "agreement" on a process/protocol/framework; defines what's acceptable within a technology; provides consistency and shared expectations.
- **In practice:** quality is extremely variable; a standard is typically proposed by a small group of people and discussed; membership of standards committees — and the process of creating them — is often expensive; standards can be enormously powerful, and many are overly influenced by the big companies that can afford a seat at the table.

## Standards vs frameworks

Standards tend to be **industry-specific** — HIPAA for US healthcare, NERC-CIP for the US electric grid (both below). Frameworks tend to be **higher-level, system-organisation statements** not tied to one technology — MITRE ATT&CK, NIST CSF. A recurring theme across both: defining methods for authentication, redundancy, and similar baseline controls.

## ISO/IEC 27001

The international standard for an **Information Security Management System (ISMS)** — a certifiable framework of roughly 18 control areas (security policy, access control, cryptography, incident management, supplier relationships, business continuity…). It certifies at the organisation level — "are you managing security properly" — rather than certifying a single product or protocol.

## NIST Cybersecurity Framework (CSF)

A US framework, used well beyond the US, organising security into functions: **Identify, Protect, Detect, Respond, Recover**, plus **Govern**. It's not technology-specific — a system-organisation statement for assessing and improving a security posture, the same role [[Zero Trust Architecture (Zero Trust Computing)|zero trust]] plays for architecture specifically. NIST is also the body behind [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) (zero trust) and the adversarial-ML taxonomy referenced in [[Adversarial Machine Learning]].

## MITRE ATT&CK

A framework that catalogues real adversary **tactics and techniques** — how attackers get in, move, persist, exfiltrate — each with a description. Used to map detections, plan red-team exercises (alongside tools like [[BloodHound]] for AD-specific attack paths), and give defenders and attackers a shared vocabulary.

## HIPAA

US Health Insurance Portability and Accountability Act — an industry-specific **legal** standard governing the privacy and security of health data. See [[Health Data (GDPR)]] for the EU's equivalent treatment of the same category of data.

## NERC-CIP

US North American Electric Reliability Corporation — Critical Infrastructure Protection standards for the electric grid. A sector-specific set of rules protecting physical and operational infrastructure, the same category of target as the previous week's [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)|IoT/OT attacks]].

## The DoD Cybersecurity Policy Chart

A single wall-chart (DoD CIO / CSIAC) that maps essentially every US Department of Defense cybersecurity-related policy, law and standard onto one picture, organised around "Build and Operate a Trusted DoDIN" (DoD Information Network). Boxes are grouped by function — design/secure the network, operate & defend, govern, train the workforce, manage access, protect data — and each links to the actual issuance (DoD Instructions, NIST SP 800-series, CNSS policies, laws like FISMA). It's a navigation aid for an otherwise overwhelming body of regulation, and a concrete illustration of how standards and frameworks stack up and overlap inside a real organisation.

- [DoD Cybersecurity Policy Chart (CSIAC)](https://csiac.org/the-dod-cybersecurity-policy-chart/)

## See also

- [[RFC and the IETF Standards Process]] · [[GDPR (General Data Protection Regulation)]] · [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]]
- [[Zero Trust Architecture (Zero Trust Computing)]] · [[Adversarial Machine Learning]]
- Reading: [[Week 10 - Law and Standards]]
