# Active Directory Forests, Trees and OUs

> [!NOTE]
> **TLDR**
> [[Active Directory]]'s hierarchy, largest to smallest: **forest** → **tree** → **domain** → **Organizational Unit (OU)**. Each level is a container that scopes both management and trust.

## Forest

An **[AD forest](https://en.wikipedia.org/wiki/Active_Directory#Forests,_trees,_and_domains)** is the top-level container — a collection of domain trees that share a schema and a global catalog. A forest represents a **security boundary**; separate forests are only connected if an explicit trust links them (see [[Active Directory Federation Services (ADFS)|ADFS]] for trust across organisations entirely).

## Organizational Unit (OU) and Group Policy

An **[OU](https://en.wikipedia.org/wiki/Organizational_unit_(computing))** is a container inside a domain used to group users and computers and delegate administration over just that group — e.g. giving a department's IT staff control only over their own department's accounts.

**[Group Policy](https://en.wikipedia.org/wiki/Group_Policy)** is the mechanism for pushing rules down to users, groups, or OUs: startup scripts, desktop settings, auditing configuration, and so on. Group Policy is how a centrally-defined security posture actually reaches individual machines.

## Why this structure matters for security

- The forest boundary is where trust stops by default — a compromise in one forest doesn't automatically reach another, unless a trust relationship says otherwise.
- OUs let administration be delegated without handing out full Domain Admin rights — a smaller, correctly-scoped OU admin account is a much less valuable target than a Domain Admin account.
- Group Policy is a high-value target in its own right: an attacker who can modify Group Policy can push settings (or even scripts) to every machine in scope.

## See also

- [[Active Directory]] · [[Active Directory Federation Services (ADFS)]] · [[Read-Only Domain Controller (RODC)]]
- [[Windows Privilege Escalation]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
