# Three Pillars of Identity (AM, IGA and PAM)

> [!NOTE]
> **TLDR**
> Modern identity security is usually split into three components: **Access Management (AM)**, **Identity Governance & Administration (IGA)**, and **Privileged Access Management (PAM)**. AM handles the login, IGA handles whether that access should exist at all, and PAM handles the accounts that can do real damage. Automation and interoperability between all three is what makes [[Identity and Access Management (IAM)|IAM]] actually work.

> [!WARNING]
> **Two different PAMs**
> **PAM** here is *Privileged Access Management*. On Linux, **[[PAM (Pluggable Authentication Modules)|PAM]]** means *Pluggable Authentication Modules* — an unrelated thing. The abbreviation collides; the contexts rarely do.

## Access Management (AM)

Controls access to on-premises and cloud applications and infrastructure. Most AM solutions grant access through three steps — **identification**, **authentication**, and **authorisation** — ensuring users have authorised access to the resources appropriate for their job function. This is the pillar that [[Single Sign-On (SSO)]], [[Multi-Factor Authentication (MFA)]] and [[OAuth 2.0 and the Authorization Code Flow|OAuth]]/[[Federated Identity (OIDC, SAML and Entra ID)|OIDC]] live in. See [[AAA (Authentication, Authorisation and Accountability)]] for the terminology distinctions.

## Identity Governance & Administration (IGA)

The policy side: provisioning, role management, access reviews/certification, and audit, so access stays *correct over time* rather than only at the moment it was granted.

The lifecycle is normally written as **Joiner-Mover-Leaver (JML)**:

- **Joiner** — account and entitlements created when someone arrives.
- **Mover** — entitlements changed when they change role; crucially, the *old* ones removed.
- **Leaver** — everything de-provisioned when they leave.

Stale access is the classic failure mode here, and the lecture gives the canonical example: permissions granted for a special project that are never removed afterwards. CISA's ICAM reference architecture makes this same lifecycle a named capability area.

## Privileged Access Management (PAM)

Controls, vaults and monitors high-privilege (admin/root) accounts: just-in-time elevation, session recording, and credential rotation. The guidance that goes with it is "no permanent membership in the high-privilege groups" — in [[Active Directory]] terms, Enterprise Admins, Domain Admins and Administrators (see [[How to Harden Active Directory (Baseline Checklist)]]). The workstation-side counterpart is [[Secure Administrative Hosts (Privileged Access Workstations)]].

## Where identity actually is

User identity is described as the most significant element in an organisation's security framework, and "user" is a broad range: employees, contractors, consumers, servers, service accounts, APIs, and IoT devices. Not all of them are people — which is what makes [[SPN (Service Principal Name)|service accounts]] and their weak, rarely-rotated passwords such a persistent problem.

## See also

- [[Identity and Access Management (IAM)]] · [[AAA (Authentication, Authorisation and Accountability)]] · [[Single Sign-On (SSO)]]
- [[Secure Administrative Hosts (Privileged Access Workstations)]] · [[DAC, MAC and RBAC]] · [[PAM (Pluggable Authentication Modules)]]
- [[Active Directory]] · [[How to Harden Active Directory (Baseline Checklist)]]
- Reading: [[Week 08 - Identity and Access Management]]
