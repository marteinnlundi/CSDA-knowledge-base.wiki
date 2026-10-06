# PAM (Pluggable Authentication Modules)

> [!NOTE]
> **TLDR**
> [PAM](https://en.wikipedia.org/wiki/Pluggable_authentication_module) is the Linux framework that lets programs hand off authentication to configurable back-ends — like [[Kerberos]] — without each program having to implement authentication logic itself.

> [!WARNING]
> **Not the other PAM**
> In identity management, **PAM** means *Privileged Access Management* — vaulting and monitoring admin accounts. Unrelated to this page; see [[Three Pillars of Identity (AM, IGA and PAM)]].

## What it does

Instead of every Linux program (login, `su`, `sshd`, and so on) implementing its own password-checking logic, PAM provides a common interface. The actual authentication method is swapped in as a "module" — which could check a local password file, or hand off to a networked service like [[Kerberos]], [[RADIUS]], or [[LDAP]]. This is what lets an admin change *how* a system authenticates without changing every program that needs authentication.

## Where it shows up in this course

Listed in Week 3's access-control material as the mechanism Linux uses for remote/networked authentication — paired specifically with Kerberos ("uses PAM for remote auth").

## See also

- [[Kerberos]] · [[RADIUS]] · [[LDAP]]
- [[Active Directory]] · [[Three Pillars of Identity (AM, IGA and PAM)]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
