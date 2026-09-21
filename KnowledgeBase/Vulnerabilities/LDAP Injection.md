# LDAP Injection

> [!NOTE]
> **TLDR**
> [LDAP injection](https://en.wikipedia.org/wiki/LDAP_injection) is the same underlying idea as [[SQL Injection]], aimed at a directory service's query filters instead of a database — and because [[LDAP]] commonly backs [[Active Directory]], a successful injection can hit an organisation's entire identity backbone.

## How it works

LDAP filters ([RFC 4515](https://www.rfc-editor.org/rfc/rfc4515)) allow `*` as a wildcard character, which is directly exploitable when unsanitised user input is dropped into a filter. Injected clauses such as `)(&)`, `OR`, and `AND` can restructure the filter's logic entirely, in the same way a SQL injection restructures a query.

The lecture highlights a specific real-world pattern: a login page that visibly sends **both** a username and password field, but whose backend query only actually evaluates the username against LDAP — meaning the password check can potentially be bypassed entirely via the filter, regardless of what password is submitted.

**Reference:** *LDAP Injection & Blind LDAP Injection*, Alonso et al., 2008.

## Impact

- Bypass authentication/login checks.
- Leak directory data — usernames, passwords, email addresses.
- Escalate privileges, since LDAP often governs both authentication *and* authorisation.

Because LDAP typically sits behind directory services like [[Active Directory]], this is an attack on the identity layer itself, not just one application.

## Defences

- Sanitise and escape all input before it reaches an LDAP filter.
- Use allow-lists for expected input shapes rather than trying to blacklist dangerous characters.
- Apply least privilege to the service account performing LDAP queries.
- Enforce query size and timeout limits to blunt enumeration attempts.

## See also

- [[SQL Injection]] · [[Shell Command Injection]] — the same injection principle against different backends.
- [[LDAP]] · [[Active Directory]] · [[Kerberos]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
