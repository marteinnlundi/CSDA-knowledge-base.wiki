# Federated Identity (OIDC, SAML and Entra ID)

> [!NOTE]
> **TLDR**
> [Federated identity](https://en.wikipedia.org/wiki/Federated_identity) means trusting credentials issued by *another* organisation: a user authenticated over there is accepted over here. The lecture's everyday example is eduroam; the enterprise one is [[Active Directory Federation Services (ADFS)]]; the standards underneath are **OIDC** (web/consumer) and **SAML 2.0** (enterprise/government).

## The protocol stack

| Standard | What it does |
|---|---|
| **[X.400](https://en.wikipedia.org/wiki/X.400)** (1984 Red Book) | ITU specification for electronic messages — the ancestor |
| **[X.500](https://en.wikipedia.org/wiki/X.500)** (ITU, 1988) | The directory standard |
| **[[LDAP]]** ([RFC 4511](https://www.rfc-editor.org/rfc/rfc4511)) | The lightweight protocol derived from X.500 that everything actually uses |
| **OAuth 2.0** ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) | Delegated *access*. Google, Facebook, Microsoft — see [[OAuth 2.0 and the Authorization Code Flow]] |
| **[OIDC](https://en.wikipedia.org/wiki/OpenID_Connect)** | Built on top of OAuth 2.0; adds *identity* (an ID token) |
| **[SAML 2.0](https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language)** | XML-based cross-domain SSO; predominantly enterprise and government |

## OIDC vs SAML

Both answer "who is this user, according to someone I trust?" OIDC is JSON/HTTP-shaped and is what "Log in with Google/Microsoft" uses. SAML is XML-shaped, older, and is what inter-organisation and government federation runs on — including the agency-to-agency trust in CISA's ICAM reference architecture. Being XML, SAML assertions also inherit XML's parsing problems; compare [[XML External Entity (XXE) Injection]].

## Entra ID (Azure AD)

[Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/whatis) is Microsoft's cloud identity service, renamed from Azure Active Directory. Per the lecture: it **supports all of the above** — OAuth 2.0, OIDC and SAML — and uses [[Kerberos]] for itself. It is the cloud counterpart to on-prem [[Active Directory]], and the main vehicle for the shift-to-the-cloud framing of this week's lecture.

## Why it is also attack surface

A federation trust is a deliberate widening of your security boundary: an attacker who compromises the partner can arrive already authenticated. [[Active Directory Federation Services (ADFS)]] makes this point for AD specifically; it applies to any OIDC/SAML trust. Treat every trust relationship as part of your own [[Attack Surface|attack surface]].

## See also

- [[OAuth 2.0 and the Authorization Code Flow]] · [[Single Sign-On (SSO)]] · [[Identity and Access Management (IAM)]]
- [[Active Directory Federation Services (ADFS)]] · [[Active Directory]] · [[LDAP]] · [[Kerberos]]
- [[Attack Surface]] · [[Zero Trust Architecture (Zero Trust Computing)]]
- Reading: [[Week 08 - Identity and Access Management]]
