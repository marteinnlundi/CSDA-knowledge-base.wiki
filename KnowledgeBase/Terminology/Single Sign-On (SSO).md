# Single Sign-On (SSO)

> [!NOTE]
> **TLDR**
> [SSO](https://en.wikipedia.org/wiki/Single_sign-on) means authenticate once, reach many systems. It solves a long list of real problems — and creates one very large single point of trust and failure. [[Kerberos]] (and therefore [[Active Directory]]) is the course's worked example of how it is actually implemented.

## Historically, why it exists

- Mainframes had user/password systems; Unix-derived systems inherited them — but with **no single sign-on**: every system maintained its own identities.
- Early Microsoft and Apple systems had no users at all. Users were introduced for business, and then for internet, customers.
- The consequence: applications that needed identities **rolled their own** users and passwords — MySQL and other database systems being the standard example. Every one of those is a separate credential store to leak, rotate and de-provision.

## What it solves

Server-based virtual machines, shared data sources, home/work desktops and laptops, and controlling user access to resources such as printers — all become one administrative problem instead of *n*. [[Multi-Factor Authentication (MFA)]] is effectively compulsory on top of it these days.

## The costs

- **Local recovery if the centre fails.** If cloud identity is down — "the east coast goes down" — what is the fallback or manual recovery plan? Most organisations do not have one.
- **Decide once, suffer endlessly.** Once an SSO system is in place, its central role makes it very hard to replace.
- **Delay.** Centralised management means permission changes can lag; revocation is not instant.
- **Caching.** Credentials and tickets often *have* to be cached, especially for API access — so "logged out" and "no longer has access" are not the same thing. See [[Kerberos]] on ticket lifetimes, and [[Windows Privilege Escalation|pass-the-ticket]] for what happens when a cached ticket is stolen.
- **Decision fatigue** on the user's side, which is its own attack surface.

## The questions SSO does not answer by itself

The lecture poses them directly:

- How do I know this user is this person?
- How do I know this user really works for my organisation?
- That they should have the roles that they have?
- That they have the correct access — e.g. that permissions granted for a special project aren't still there?

Those are governance questions, not authentication questions — see [[Three Pillars of Identity (AM, IGA and PAM)|IGA]].

## Sharing authentication between organisations

Can an authentication performed somewhere else be trusted here? That is federation — eduroam is the course's everyday example, [[Active Directory Federation Services (ADFS)]] the Windows one, and [[Federated Identity (OIDC, SAML and Entra ID)]] the general case.

## See also

- [[Identity and Access Management (IAM)]] · [[Multi-Factor Authentication (MFA)]] · [[Federated Identity (OIDC, SAML and Entra ID)]]
- [[Kerberos]] · [[Active Directory]] · [[Active Directory Federation Services (ADFS)]] · [[LDAP]]
- [[Three Pillars of Identity (AM, IGA and PAM)]] · [[Quis Custodiet Ipsos Custodes]]
- Reading: [[Week 08 - Identity and Access Management]]
