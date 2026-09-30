# SID, RID and GUID (Windows Identifiers)

> [!NOTE]
> **TLDR**
> Windows identifies every account, group, and managed object with a unique identifier rather than a name. A **GUID** identifies objects generally; a **SID** identifies security principals (users/groups) specifically; a **RID** is the trailing part of a SID that's often shared and well-known across every Windows install.

## GUID vs UUID

A **Global Unique Identifier (GUID)** is Microsoft's version of the industry-standard **Universally Unique Identifier (UUID)** — similar but not byte-identical (some GUIDs store parts of the value in a different byte order). [[Active Directory]] assigns a GUID to every object it manages (users, computers, groups). In practice, treat GUID ≈ UUID: a 128-bit value unique enough to identify one specific object anywhere.

## SID (Security Identifier)

A **SID** uniquely identifies a *security principal* — a user, group, or computer — in the form `S-1-5-21-<domain-identifier>-<RID>`. [[Active Directory]] assigns every **Security Principal Object** (as opposed to plain container or leaf objects) its own SID; SIDs can belong to either users or groups. Windows access control is built around SIDs, not usernames — a username is just a friendly label pointing at one.

## RID (Relative Identifier)

The **RID** is the last segment of a SID. Well-known RIDs are shared across every Windows install, so their meaning is predictable regardless of domain:

| RID | Group |
|---|---|
| `-500` | Built-in Administrator account |
| `-544` | `DOMAIN_ALIAS_RID_ADMINS` — local group for domain administration |
| `-545` | `DOMAIN_ALIAS_RID_USERS` — local group representing all domain users |
| `-546` | `DOMAIN_ALIAS_RID_GUESTS` — local group representing domain guests |
| `-547` | `DOMAIN_ALIAS_RID_POWER_USERS` — users treated as owning their own workstation |

Because these RIDs are constant, an attacker who has *any* valid SID from a domain can usually infer the Administrators group's SID just by swapping the trailing RID to `-544` — the [[The Hafnium Exchange Attack (ProxyLogon)|Hafnium case study]] does exactly this to forge an admin token once it has one legitimate user's SID.

## Where this shows up

- [[Active Directory]] assigns a GUID to every managed object, and a SID to every security principal.
- Sysinternals' `PsGetSid` reads a computer's or account's SID directly — see [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)]].
- Forged or impersonated tokens (as in the Hafnium case study) are built by constructing a value containing a target SID.

## See also

- [[Active Directory]] · [[SPN (Service Principal Name)]] · [[LSASS (Local Security Authority Subsystem Service)]]
- [[The Hafnium Exchange Attack (ProxyLogon)]]
- Reading: [[Week 07 - Windows Inside]]
