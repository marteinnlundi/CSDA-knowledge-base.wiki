# Multi-Factor Authentication (MFA)

> [!NOTE]
> **TLDR**
> [MFA](https://en.wikipedia.org/wiki/Multi-factor_authentication) requires two or more independent factors to log in — something you **know**, something you **have**, something you **are**. The lecture's position is blunt: it is compulsory these days, and it is the headline recommendation in effectively every [[How to Harden Active Directory (Baseline Checklist)|AD]] and [[Identity and Access Management (IAM)|IAM]] hardening guide.

## The factors

| Factor | Examples | Attacked by |
|---|---|---|
| Something you know | Password, PIN | [[Password Spraying and Credential Stuffing]], phishing |
| Something you have | Security token, phone, PIV/smart card | SIM swap, token theft, pass-the-ticket against the resulting session — see [[Windows Privilege Escalation]] |
| Something you are | [[Biometric Authentication and Liveness Detection]] | Deepfakes, silicone/3D-printed replicas |

## Why it is the standard recommendation

[[Single Sign-On (SSO)]] concentrates risk: one credential now opens many systems, so the cost of that one credential leaking is much higher. MFA is what makes that concentration tolerable. It is specifically required by Microsoft's AD guidance whenever privileged accounts are used or administrative tasks are performed — see [[Secure Administrative Hosts (Privileged Access Workstations)]] — and it is the direct counter to the two cheapest credential attacks in existence, [[Password Spraying and Credential Stuffing|password spraying and credential stuffing]], both of which assume a password is the only thing in the way.

## Where it stops helping

- A factor you *are* is not a secret and cannot be rotated. Once a face or a fingerprint template leaks, it leaks permanently — see [[Biometric Authentication and Liveness Detection]] and [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks]].
- MFA protects the *login*. It does nothing about a cached ticket, a stolen session token, or a [[Login Screen Bypass (Sticky Keys and utilman.exe)|local SYSTEM shell obtained without logging in at all]].
- Fatigue/push-bombing turns "something you have" into "something you will eventually tap to make the notifications stop."

## See also

- [[Single Sign-On (SSO)]] · [[AAA (Authentication, Authorisation and Accountability)]] · [[Identity and Access Management (IAM)]]
- [[Password Spraying and Credential Stuffing]] · [[Biometric Authentication and Liveness Detection]]
- [[How to Harden Active Directory (Baseline Checklist)]] · [[Secure Administrative Hosts (Privileged Access Workstations)]]
- Reading: [[Week 08 - Identity and Access Management]]
