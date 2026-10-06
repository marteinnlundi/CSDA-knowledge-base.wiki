# Active Directory Federation Services (ADFS)

> [!NOTE]
> **TLDR**
> [ADFS](https://en.wikipedia.org/wiki/Active_Directory_Federation_Services) provides single sign-on **across organisations**. A federation trust lets a user log in once and reach resources in another organisation's [[Active Directory]] realm, without needing a separate account there.

## What it does

Where an **[[Active Directory Forests, Trees and OUs|AD forest]]** is a security boundary *within* one organisation, ADFS extends identity *between* organisations. A federation trust between two AD environments means a user authenticated in their home organisation can be handed access to resources in the partner organisation, without the partner ever holding that user's password.

## Why it matters for security

Federation trust is a way of deliberately widening the AD security boundary — which means it's also a way an attacker can potentially pivot from a compromised partner organisation into yours, or vice versa. Any trust relationship is worth treating as an extension of your own attack surface.

## See also

- [[Active Directory]] · [[Active Directory Forests, Trees and OUs]]
- [[Federated Identity (OIDC, SAML and Entra ID)]] · [[Single Sign-On (SSO)]]
- [[Attack Surface]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
