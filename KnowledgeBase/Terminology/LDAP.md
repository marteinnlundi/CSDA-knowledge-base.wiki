# LDAP

> [!NOTE]
> **TLDR**
> [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol) (Lightweight Directory Access Protocol) is a network directory system for looking up users and resources — typically paired with [[Active Directory]] and [[Kerberos]] in mixed Windows/Linux environments.

## What it does

LDAP is how systems query a directory of users, groups, and resources over the network. In Week 5's material it's described simply as an "old Microsoft directory services protocol" — Week 8 gives the actual lineage: [X.500](https://en.wikipedia.org/wiki/X.500) was the ITU's directory standard (1988, following X.400 for electronic messages in 1984), and LDAP ([RFC 4511](https://www.rfc-editor.org/rfc/rfc4511)) is the lightweight protocol derived from it. See [[Federated Identity (OIDC, SAML and Entra ID)]] for where it sits in the modern identity stack. Queries against it use **filters** — per [RFC 4515](https://www.rfc-editor.org/rfc/rfc4515), the wildcard character `*` is allowed in a filter, which is exactly what makes it exploitable (see below).

## Injection risk

LDAP filters are built the same way SQL queries often are — by concatenating user input into a query string — which makes them vulnerable to the same class of attack as [[SQL Injection]]. This course covers that exploitation in depth on a separate page: **[[LDAP Injection]]**.

## Where it shows up in this course

Named in Week 3 alongside [[Kerberos]], [[RADIUS]], and [[PAM (Pluggable Authentication Modules)|PAM]] as part of how Linux systems do networked authentication, and again in Week 5 as the target of a specific injection technique. Week 8 returns to it as a directory format, with a worked entry:

```
dn: cn=John Doe,dc=example,dc=com
cn: John Doe
givenName: John
sn: Doe
telephoneNumber: +1 888 555 6789
mail: john@example.com
manager: cn=Barbara Doe,dc=example,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
```

## See also

- [[LDAP Injection]] — the attack against this protocol
- [[Active Directory]] · [[Kerberos]] · [[RADIUS]]
- [[Federated Identity (OIDC, SAML and Entra ID)]] · [[Identity and Access Management (IAM)]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]] · [[Week 05 - Man-in-the-Middle and Injection Attacks]] · [[Week 08 - Identity and Access Management]]
