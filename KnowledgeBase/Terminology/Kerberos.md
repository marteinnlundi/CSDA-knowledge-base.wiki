# Kerberos

> [!NOTE]
> **TLDR**
> [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)) is a ticket-based network authentication protocol built on key distribution (from MIT's Athena project). It underpins Windows [[Active Directory]] authentication, and on Linux it's used via [[PAM (Pluggable Authentication Modules)|PAM]] with a cached ticket.

## What it does

Kerberos authenticates a user once and issues a ticket that can be reused to prove identity to other services, without re-sending a password each time. On Windows networks it is the authentication protocol behind [[Active Directory]]. On Linux, a user authenticates and then uses a cached ticket for further access; PAM hands off remote authentication to Kerberos rather than every program implementing it itself.

## Where it shows up in this course

- **Windows/AD:** Kerberos is the basis for domain authentication — see [[Active Directory]]. Attacks against it include **Kerberoasting** and **pass-the-ticket** (silver tickets) — see [[Windows Privilege Escalation]].
- **Linux:** used together with [[PAM (Pluggable Authentication Modules)|PAM]] for networked authentication, alongside [[RADIUS]] and [[LDAP]].

## See also

- [[Active Directory]] · [[PAM (Pluggable Authentication Modules)]] · [[RADIUS]] · [[LDAP]]
- [[Windows Privilege Escalation]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
