# Password Spraying and Credential Stuffing

> [!NOTE]
> **TLDR**
> Two cheap credential attacks that exist specifically to **avoid tripping monitoring**. [Password spraying](https://en.wikipedia.org/wiki/Password_spraying) tries *one* common password against *many* accounts, slowly. [Credential stuffing](https://en.wikipedia.org/wiki/Credential_stuffing) skips guessing entirely and replays username/password pairs leaked from somewhere else.

## Password spraying

The inverse of brute-forcing a single account. Brute force hammers one account and trips lockout immediately; spraying tries one password — the predictable organisational one — against the whole user list, and can do it **as slowly as once a day**. No account ever accumulates enough failures to lock, and no single account's failure rate looks unusual.

It is listed in the lecture under *attacker responses to monitoring*, alongside slowing an attack below the detection interval and distributing a scan across a botnet. The defence is therefore not account lockout, which it is designed around, but correlation across accounts — see [[SIEM (Security Information and Event Management)]] — plus [[Multi-Factor Authentication (MFA)]], which makes a correct password insufficient.

## Credential stuffing

Uses credentials harvested from one breach against other systems, exploiting password reuse. Hundreds of millions of password/account combinations are in circulation. From the defender's side there is nothing anomalous to detect at the login itself: the credentials are correct, on the first attempt, from a plausible client.

Defences are all indirect — [[Multi-Factor Authentication (MFA)|MFA]], breached-password screening, per-account rate limiting, and device/behaviour signals of the kind [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks|fraud-detection vendors]] use.

## Why they matter in an AD context

Both produce *valid* domain credentials, which is all that is needed to begin the [[Windows Privilege Escalation|AD kill chain]] — [[SPN (Service Principal Name)|SPN]] enumeration and Kerberoasting require nothing more than one working account. Microsoft's AD guidance treats credential theft as one of three primary attack vectors for exactly this reason; see [[How to Harden Active Directory (Baseline Checklist)]].

## See also

- [[Multi-Factor Authentication (MFA)]] · [[Signature vs Anomaly Detection]] · [[SIEM (Security Information and Event Management)]]
- [[Windows Privilege Escalation]] · [[How to Harden Active Directory (Baseline Checklist)]] · [[THC Hydra]]
- [[Broken Authentication and Session Attacks]]
- Reading: [[Week 08 - Identity and Access Management]]
