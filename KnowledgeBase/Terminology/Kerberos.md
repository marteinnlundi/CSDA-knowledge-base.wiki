# Kerberos

> [!NOTE]
> **TLDR**
> [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)) is a ticket-based network authentication protocol built on key distribution (from MIT's Athena project). It underpins Windows [[Active Directory]] authentication, and on Linux it's used via [[PAM (Pluggable Authentication Modules)|PAM]] with a cached ticket.

## What it does

Kerberos authenticates a user once and issues a ticket that can be reused to prove identity to other services, without re-sending a password each time. On Windows networks it is the authentication protocol behind [[Active Directory]]. On Linux, a user authenticates and then uses a cached ticket for further access; PAM hands off remote authentication to Kerberos rather than every program implementing it itself.

## Architecture: the Key Distribution Centre

Kerberos needs three parties: a **client**, a **server**, and a **Key Distribution Centre (KDC)**. It's built entirely on **third-party symmetric-key cryptography** — everyone shares a key with the KDC, nobody needs a direct shared key with everyone else. The KDC itself splits into two roles:

- **Authentication Server (AS)** — handles the client's initial login, issuing a **Ticket Granting Ticket (TGT)** in exchange for proof of identity (`AS_REQ` → `AS_REP`, containing the TGT).
- **Ticket Granting Server (TGS)** — once a client holds a TGT, it presents that TGT to request a **service ticket** for a specific resource (`TGS_REQ` + TGT → `TGS_REP`, containing the service ticket). The client then presents the service ticket directly to the target server (`FS_REQ` → `FS_RES` → access).

This two-step ticket design is what lets a user authenticate once and then reach many services without re-entering credentials — but it's also exactly what [[Windows Privilege Escalation|Kerberoasting]] abuses: a TGS ticket is encrypted with the *target service's* password, and any authenticated domain account can request one for any [[SPN (Service Principal Name)|SPN]].

## Where it shows up in this course

- **Windows/AD:** Kerberos is the basis for domain authentication — see [[Active Directory]]. Attacks against it include **[[Windows Privilege Escalation|Kerberoasting]]** and **pass-the-ticket** (Golden/Silver tickets) — see [[Windows Privilege Escalation]] for the full attack chain, and [[Mimikatz]] for the tool that extracts and forges the tickets themselves.
- **Linux:** used together with [[PAM (Pluggable Authentication Modules)|PAM]] for networked authentication, alongside [[RADIUS]] and [[LDAP]].

## See also

- [[Active Directory]] · [[PAM (Pluggable Authentication Modules)]] · [[RADIUS]] · [[LDAP]]
- [[Windows Privilege Escalation]] · [[SPN (Service Principal Name)]] · [[Mimikatz]] · [[LSASS (Local Security Authority Subsystem Service)]]
- [[Single Sign-On (SSO)]] · [[Identity and Access Management (IAM)]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]] · [[Week 07 - Windows Inside]] · [[Week 08 - Identity and Access Management]]
