# NIS1, NIS2 and DORA (EU Network and Information Security Law)

> [!NOTE]
> **TLDR**
> The EU's network-security law in two generations: **NIS1** (2016) got every member state a CSIRT and a national authority, and made "operators of essential services" take security measures and report serious incidents. **NIS2** (in force 16 Jan 2023, effective 17 Oct 2024) replaces it, widens the net into **essential** and **important** entities with a strict reporting clock — 24h early warning, 72h notification, 1-month final report — and fines that scale with turnover. **DORA** (applies 17 Jan 2025) does the same job specifically for the financial sector's ICT resilience. See [[GDPR (General Data Protection Regulation)]] for the EU's parallel data-protection regulation, and [[Cybersecurity Standards and Frameworks]] for standards outside the EU.

## NIS1 (2016)

The original NIS directive instructed member states to:

- Establish appropriate infrastructure: a **Computer Security Incident Response Team (CSIRT)** — a national (or organisational) team that handles and coordinates responses to security incidents — and a competent **NIS authority**.
- Introduce a "culture of security."
- Identify **operators of essential services**, who must take appropriate security measures and notify national authorities of serious incidents. Key providers — cloud computing, search engines, and similar — had to comply too.

## NIS2 (16 January 2024 / effective 17 October 2024)

NIS2 replaces NIS1 to strengthen the regulatory framework, ensure uniform application across member states, establish effective governance at EU level, and let the EU react to global threats in a considered, structured way. National transposition was due by 17 October 2024; member states had to have their covered-entity lists published by April 2025.

### Essential vs important entities

| Tier | Examples | Supervision |
|---|---|---|
| **Essential** | Energy, transport, banking, health, water, digital infrastructure, public administration | Proactively supervised — can be audited at any time |
| **Important** | Postal, waste, chemicals, food, manufacturing, digital providers | Supervised mainly **after** an incident |

Rough size thresholds (per legal commentary, not the directive's own text): essential ≈ 250+ staff or €50M turnover; important ≈ 50+ staff or €10M turnover.

### Obligations

All covered entities must run a risk-management programme — risk analysis, incident handling, business continuity, supply-chain security, cryptography, MFA (see [[Multi-Factor Authentication (MFA)]]) — and make senior management accountable, and personally liable, for it.

### The reporting clock

A staged incident-reporting timeline:

- **24 hours** — early warning.
- **72 hours** — fuller notification.
- **1 month** — final report.

### Penalties

**Whichever is higher**:

- Essential entities: up to **€10 million or 2%** of global annual turnover.
- Important entities: up to **€7 million or 1.4%** of global annual turnover.

Authorities can also impose non-monetary remedies — compliance orders, binding instructions, and orders to inform customers about cyber threats.

## DORA (Digital Operational Resilience Act)

An EU regulation (applies from **17 January 2025**) aimed at making the financial sector withstand and recover from ICT disruptions, cyberattacks included. It harmonises operational-resilience rules across roughly 20 types of financial entity and their ICT third-party providers — complementing GDPR and NIS2 rather than replacing either for that sector.

## See also

- [[GDPR (General Data Protection Regulation)]] · [[Cybersecurity Standards and Frameworks]] · [[RFC and the IETF Standards Process]]
- [[SIEM (Security Information and Event Management)]] (also pitched as a NIS2/GDPR compliance tool) · [[SOC (Security Operations Centre)]] · [[Multi-Factor Authentication (MFA)]]
- Reading: [[Week 10 - Law and Standards]]
