# LDAP

> [!NOTE]
> **TLDR**
> [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol) (Lightweight Directory Access Protocol) is a network directory system for looking up users and resources — typically paired with [[Active Directory]] and [[Kerberos]] in mixed Windows/Linux environments.

## What it does

LDAP is how systems query a directory of users, groups, and resources over the network. In Week 5's material it's described simply as an "old Microsoft directory services protocol." Queries against it use **filters** — per [RFC 4515](https://www.rfc-editor.org/rfc/rfc4515), the wildcard character `*` is allowed in a filter, which is exactly what makes it exploitable (see below).

## Injection risk

LDAP filters are built the same way SQL queries often are — by concatenating user input into a query string — which makes them vulnerable to the same class of attack as [[SQL Injection]]. This course covers that exploitation in depth on a separate page: **[[LDAP Injection]]**.

## Where it shows up in this course

Named in Week 3 alongside [[Kerberos]], [[RADIUS]], and [[PAM (Pluggable Authentication Modules)|PAM]] as part of how Linux systems do networked authentication, and again in Week 5 as the target of a specific injection technique.

## See also

- [[LDAP Injection]] — the attack against this protocol
- [[Active Directory]] · [[Kerberos]] · [[RADIUS]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]] · [[Week 05 - Man-in-the-Middle and Injection Attacks]]
