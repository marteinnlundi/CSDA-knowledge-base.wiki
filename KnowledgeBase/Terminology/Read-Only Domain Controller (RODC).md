# Read-Only Domain Controller (RODC)

> [!NOTE]
> **TLDR**
> An [RODC](https://en.wikipedia.org/wiki/Read-only_domain_controller) (introduced in Windows Server 2008) holds a **read-only** copy of [[Active Directory]], intended for less-trusted or physically less-secure locations — limiting the damage if the machine itself is seized or compromised.

## What it does

A normal domain controller holds a fully writable copy of the AD database — compromise it, and you can write changes back to the whole domain. An RODC instead holds a copy that cannot be written to directly, which is exactly the point when the controller is sitting somewhere with weaker physical security (a branch office, for instance) than a company's main data centre.

## Why it matters for security

RODCs are a direct application of the **principle of least privilege** at the infrastructure level: a site that only needs to *read* directory data for local authentication doesn't need — and shouldn't be trusted with — the ability to *write* to the domain. If that machine is stolen or compromised, the blast radius is contained to what it could read, not what the whole domain could be made to do.

## See also

- [[Active Directory]] · [[Active Directory Forests, Trees and OUs]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
