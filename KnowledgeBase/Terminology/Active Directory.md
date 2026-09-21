# Active Directory

> [!NOTE]
> **TLDR**
> [Active Directory](https://en.wikipedia.org/wiki/Active_Directory) (AD) is Microsoft's directory and identity service for Windows networks — it authenticates users and authorises access, organised into domains, trees, and forests, and managed by a domain controller. An attacker's ultimate goal against AD is usually **Domain Admin** rights.

## What it does

AD grew out of the same need that drove [[DAC, MAC and RBAC|RBAC]] generally: as Windows spread into networked company environments, something had to centrally manage who could access what across many machines. Every object AD manages — users, computers, groups — gets a **GUID/UUID** (Global/Universally Unique Identifier). Access decisions are enforced via Windows [[Access Control List vs Capability|ACLs]] built from Access Control Entries, and authentication is based on [[Kerberos]].

## Structure

AD is organised hierarchically. For the detail on domains, trees, forests, Organizational Units, and Group Policy, see **[[Active Directory Forests, Trees and OUs]]**.

Related pieces:
- **[[Active Directory Federation Services (ADFS)]]** — single sign-on across organisations.
- **[[Read-Only Domain Controller (RODC)]]** — a hardened, read-only copy of AD for less-trusted locations.

## Attack surface (from lecture)

The lecture's own list of attack methods against AD, without further elaboration on each: PowerShell (extensive CLI/scripting access), malware injection (spear-phishing, web exploits), internal reconnaissance, credential theft, exploitation and privilege escalation, data access and exfiltration, and persistence. The concrete, step-by-step version of these — enumeration with PowerView, `net user`; dumping hashes with Mimikatz; Kerberoasting; pass-the-hash; pass-the-ticket — is covered on **[[Windows Privilege Escalation]]**.

## Security mental model (from lecture)

For any centralised system like AD, the lecture frames the right questions as: where are its servers, where are its config files, how is it monitored, what are the default policies, and what's lost if central support is lost?

## See also

- [[Active Directory Forests, Trees and OUs]] · [[Active Directory Federation Services (ADFS)]] · [[Read-Only Domain Controller (RODC)]]
- [[Kerberos]] · [[Windows Privilege Escalation]] · [[DAC, MAC and RBAC]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
