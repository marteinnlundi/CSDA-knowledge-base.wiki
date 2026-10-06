# Identity and Access Management (IAM)

> [!NOTE]
> **TLDR**
> [IAM](https://en.wikipedia.org/wiki/Identity_management) (also written **I&AM**) is the overall framework for *who is who* and *who may do what* across an organisation's systems — the choice of tools and protocols that answers "is this person who they claim to be, and should they be allowed to do this?" The lecture's framing: it is **not** a pure IT project. Requirements come from the business, and it lives in the intersection of scaling and consensus, which is why it is genuinely hard.

## Myth vs reality (Crowe/NetSecure deck)

| | |
|---|---|
| **Myth** | Involvement outside of IT is unnecessary. |
| **Reality** | Requirements come from the business. HR involvement is crucial for anything addressing internal employees, and training/communication is necessary for an I&AM solution to be *accepted* by users. |
| **Moral** | Communicate with and involve every business area **before** implementing. Form a steering committee with a representative from each area, and get C-level support. |

## Functionality vs identity population

Capability has to be balanced against the size of the population it is rolled out to. The deck's ladder, baseline upward:

1. **Reconciliation and reporting** — know what accounts and entitlements actually exist.
2. **Automated approvals** — route access requests through policy rather than email.
3. **Automated provisioning** — accounts and entitlements created/changed/removed automatically.

Effort rises steeply along both axes at once: advanced functionality for a large identity population is the expensive corner.

## Strategy framework

**Assess → Solution → Roadmap.** Assess defines the business drivers, the current state of the security environment, the future vision, and stakeholder support. Solution defines requirements, solution architecture, application prioritisation and vendor proof-of-concepts. Roadmap defines scope, timeline, release schedule and resource allocation.

## Why the architecture matters

The deck's "typical IT architecture" is the problem statement: multiple identity stores (HR, contractor data, [[Active Directory]], extranet directory, a division's own HR source), multiple administration points, redundant synchronisation and replication between them — and users forced to authenticate separately to each application. The target I&AM architecture collapses that into a **single identity store** with the ability to present multiple data views, a **single administration point**, reduced replication/synchronisation, and [[Single Sign-On (SSO)|single sign-on]] out to web applications in the [[Demilitarized Zone (DMZ)|DMZ]].

## Core problems (from lecture)

- **Real time vs cached** — authenticate against a central server on every request, or authenticate once and reuse a cached ticket? Modern applications authenticate constantly; non-ticket-based authorisation would be too expensive. See [[Kerberos]].
- **Identity vs accounts** — one person can hold many accounts. The identity is the thing you actually want to govern.
- **Non-trivial by nature** — IAM sits in the intersection of scaling and consensus (compare [[Fischer Consensus (FLP Impossibility)]]) and has to integrate with a large number of other systems.
- **WWW-centric vs enterprise-centric** — [[OAuth 2.0 and the Authorization Code Flow|OAuth]]/[[Federated Identity (OIDC, SAML and Entra ID)|OIDC]] grew out of the web; [[Federated Identity (OIDC, SAML and Entra ID)|SAML]]/[[LDAP]]/[[Active Directory]] grew out of the enterprise. Most organisations end up running both.

## Discipline, not tooling

The lecture's "Important" slide is a governance point, not a technical one:

- Have clear roles and definitions — and **stick to them**; avoid making exceptions.
- Have **independent verification** of the system: are these entries properly authorised? How would an additional unauthorised entry be detected — a new user added, or permissions on an existing user slightly modified?

That is the same [[Quis Custodiet Ipsos Custodes|who-watches-the-watchmen]] problem the course keeps returning to, and the reason [[How to Harden Active Directory (Baseline Checklist)|AD hardening guidance]] leans so hard on auditing.

## See also

- [[Three Pillars of Identity (AM, IGA and PAM)]] · [[AAA (Authentication, Authorisation and Accountability)]] · [[Single Sign-On (SSO)]] · [[Multi-Factor Authentication (MFA)]]
- [[Federated Identity (OIDC, SAML and Entra ID)]] · [[OAuth 2.0 and the Authorization Code Flow]] · [[Secure Administrative Hosts (Privileged Access Workstations)]]
- [[Active Directory]] · [[Kerberos]] · [[LDAP]] · [[Zero Trust Architecture (Zero Trust Computing)]]
- Reading: [[Week 08 - Identity and Access Management]]
