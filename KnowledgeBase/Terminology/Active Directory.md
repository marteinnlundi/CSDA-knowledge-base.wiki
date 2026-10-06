# Active Directory

> [!NOTE]
> **TLDR**
> [Active Directory](https://en.wikipedia.org/wiki/Active_Directory) (AD) is Microsoft's directory and identity service for Windows networks — it authenticates users and authorises access, organised into domains, trees, and forests, and managed by a domain controller. An attacker's ultimate goal against AD is usually **Domain Admin** rights.

## What it does

AD grew out of the same need that drove [[DAC, MAC and RBAC|RBAC]] generally: as Windows spread into networked company environments, something had to centrally manage who could access what across many machines. It runs on one or more servers acting as **Domain Controllers (DCs)** — best practice is at least two per organisation, which in principle back each other up, though in practice **offline backups are still mandatory** (see [[NotPetya (2017)]] for why: Maersk's entire AD forest survived only because one DC happened to be offline during the outbreak). Access decisions are enforced via Windows [[Access Control List vs Capability|ACLs]] built from Access Control Entries, and authentication is based on [[Kerberos]].

## AD is a database system

AD assigns a unique attribute to every object it manages:

- **Container objects** — contain other objects, e.g. folders/OUs.
- **Leaf objects** — contain only themselves, e.g. individual users or files.
- **Security Principal Objects** — users or groups, each assigned a unique **[[SID, RID and GUID (Windows Identifiers)|SID]]** (Security Identifier).

Every object generally — container, leaf, or security principal — also gets a **[[SID, RID and GUID (Windows Identifiers)|GUID]]** (Global Unique Identifier, Microsoft's version of a UUID). The whole design objective is **single sign-on (SSO)**: authenticate once, and [[Kerberos]] — deeply integrated with AD — handles proving that identity to everything else.

## Structure

AD is organised hierarchically: **domain → tree → forest**. A domain is an area of the network organised around a single database and controlled by its DCs; organisations with many domains group them into trees, and organisations with many trees group those into forests. For the full detail on domains, trees, forests, Organizational Units, and Group Policy, see **[[Active Directory Forests, Trees and OUs]]**.

In principle, information stays confined to a single forest — forests are "units of delegation," and an Enterprise Admin for one forest cannot administer a separate forest without an explicit trust relationship. This is why most real Windows attacks assume the attacker has already obtained a registered domain account ("post-exploitation") rather than trying to breach a forest boundary directly.

Related pieces:
- **[[Active Directory Federation Services (ADFS)]]** — single sign-on across organisations.
- **[[Read-Only Domain Controller (RODC)]]** — a hardened, read-only copy of AD for less-trusted locations.
- **[[SAM (Security Account Manager)]]** — the *local*, non-AD account database present on every Windows machine regardless of domain membership.

## Finding Active Directory on a network

AD servers listen for [[LDAP]] on port 389. Since Domain Controllers publish themselves via DNS SRV records, they can be located with an ordinary DNS query — no credentials needed:

```
nslookup -type=srv _ldap._tcp.<domain-name>
```

## Attack surface (from lecture)

The lecture's own list of attack methods against AD, without further elaboration on each: [[PowerShell]] (extensive CLI/scripting access), malware injection (spear-phishing, web exploits), internal reconnaissance, credential theft, exploitation and privilege escalation, data access and exfiltration, and persistence. The concrete, step-by-step version of these — enumeration with PowerView/`Get-ADUser`, [[SPN (Service Principal Name)|SPN scanning]], dumping hashes with [[Mimikatz]], Kerberoasting, pass-the-hash, pass-the-ticket — and the low-privilege/high-privilege "kill chain" cycle that strings them together, is covered on **[[Windows Privilege Escalation]]**. For a fully worked, real-world instance, see **[[The Hafnium Exchange Attack (ProxyLogon)]]**.

## Security mental model (from lecture)

For any centralised system like AD, the lecture frames the right questions as: where are its servers, where are its config files, how is it monitored, what are the default policies, and what's lost if central support is lost? This is the same [[Zero Trust Architecture (Zero Trust Computing)|zero trust]] question applied at the identity-infrastructure level rather than the individual-request level.

## See also

- [[Active Directory Forests, Trees and OUs]] · [[Active Directory Federation Services (ADFS)]] · [[Read-Only Domain Controller (RODC)]]
- [[Kerberos]] · [[Windows Privilege Escalation]] · [[DAC, MAC and RBAC]]
- [[SID, RID and GUID (Windows Identifiers)]] · [[SPN (Service Principal Name)]] · [[SAM (Security Account Manager)]] · [[LSASS (Local Security Authority Subsystem Service)]]
- [[Zero Trust Architecture (Zero Trust Computing)]] · [[The Hafnium Exchange Attack (ProxyLogon)]]
- [[How to Harden Active Directory (Baseline Checklist)]] · [[BloodHound]] · [[Identity and Access Management (IAM)]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]] · [[Week 07 - Windows Inside]] · [[Week 08 - Identity and Access Management]]
