# Privacy by Design (GDPR)

> [!NOTE]
> **TLDR**
> Data protection has to be built in at the system **design phase**, not bolted on afterwards: an explicit and legitimate purpose for collection, access limited to those who actually need it, and no further processing for purposes incompatible with the original one. See [[GDPR (General Data Protection Regulation)]].

## The requirement

- Data protection is included **from the beginning of the project**, not retrofitted.
- The purpose/reason for collection must be **explicit and legitimate**.
- Access to personal data is **limited to those who need it** — the same least-privilege instinct that runs through [[DAC, MAC and RBAC|access control generally]].
- Data **cannot be further processed** for purposes incompatible with why it was originally collected.

## Where the course already does this

This is the same principle [[Week 09 - Fuzzing and Other Animals|Week 09's defence checklist]] opens on — "where do we defend?" starts at design, with GDPR compliance documented from the start, before a single line of code exists.

## See also

- [[GDPR (General Data Protection Regulation)]] · [[Six Principles of Data Collection (GDPR)]]
- [[DAC, MAC and RBAC]]
- Reading: [[Week 10 - Law and Standards]] · [[Week 09 - Fuzzing and Other Animals]]
