# AAA (Authentication, Authorisation and Accountability)

> [!NOTE]
> **TLDR**
> [AAA](https://en.wikipedia.org/wiki/AAA_(computer_security)) is the three-way terminology distinction underneath every access-control system: **authentication** = verifying identity, **authorisation** = allowing or denying a request for a resource, **accountability** = tracking and monitoring what was actually done. Conflating them is where a surprising amount of confusion (and insecurity) comes from.

## The three

| | What it answers | Mechanisms |
|---|---|---|
| **Authentication** | Are you who you say you are? | Passwords, biometrics, security tokens — see [[Biometric Authentication and Liveness Detection]] and [[Multi-Factor Authentication (MFA)]] |
| **Authorisation** | Are you allowed to do this? | Role-based permissions and access lists — see [[DAC, MAC and RBAC]] and [[Access Control List vs Capability]] |
| **Accountability** | What did you actually do? | Logging, auditing, monitoring — see [[Windows Event Log and Event Viewer]] and [[SIEM (Security Information and Event Management)]] |

## Why the distinction matters

- Authenticating correctly says nothing about whether the request should be permitted; that is the [[Reference Monitor]]'s job, separately.
- Authorising correctly says nothing about whether anyone would *notice* misuse. Accountability is the layer that exists purely for detection and forensics, and it is the one most often skipped — see [[SIEM (Security Information and Event Management)]] on why "we have logs" is not the same as "we have audit logs."
- The third A is sometimes written "Accounting" (as in [[RADIUS]], the classic AAA protocol). The lecture uses **Accountability**, which keeps the emphasis on *who is answerable*, not just on metering.

## See also

- [[Identity and Access Management (IAM)]] · [[Three Pillars of Identity (AM, IGA and PAM)]]
- [[DAC, MAC and RBAC]] · [[Access Control List vs Capability]] · [[Reference Monitor]] · [[RADIUS]]
- [[Multi-Factor Authentication (MFA)]] · [[Biometric Authentication and Liveness Detection]]
- Reading: [[Week 08 - Identity and Access Management]]
