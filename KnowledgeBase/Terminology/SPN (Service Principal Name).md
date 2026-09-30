# SPN (Service Principal Name)

> [!NOTE]
> **TLDR**
> A [Service Principal Name](https://learn.microsoft.com/en-us/windows/win32/ad/service-principal-names) is the name a [[Kerberos]] client uses to identify a specific instance of a service (e.g. a SQL Server, an HTTP service on a particular host). SPN lookups happen constantly and quietly in a normal Windows network — which makes enumerating them a low-noise reconnaissance step, and the setup move for [[Windows Privilege Escalation|Kerberoasting]].

## Why SPN scanning is stealthy

SPN queries by clients occur continuously in any Windows environment and are usually cached locally, so an attacker running the same kind of query blends into normal traffic — there's no obvious spike to alert on. Current guidance is to specifically monitor for an *excessive* rate of SPN requests, since the requests themselves are otherwise unremarkable.

## Checking SPN registrations

From a command prompt or PowerShell:

```powershell
setspn -L hostname       # SPNs registered to a specific computer/account
setspn -L localhost      # SPNs registered to the local computer's account
setspn -Q */*             # every SPN registered in the domain
```

## Why it matters for security

Services authenticate with their own passwords, and — unlike computer accounts, whose 128-character passwords rotate automatically every 30 days — a service account's password is chosen and set by a human, and is frequently weak or unchanged for years. Current recommendation is a **minimum 30-character** service account password specifically because of this. That gap between automatically-rotated machine passwords and manually-set service passwords is what makes [[Windows Privilege Escalation|Kerberoasting]] work: request a service ticket for any SPN, and you get back data encrypted with that (potentially weak) service password, crackable entirely offline.

## See also

- [[Kerberos]] · [[Windows Privilege Escalation]] · [[SID, RID and GUID (Windows Identifiers)]]
- [[Mimikatz]]
- Reading: [[Week 07 - Windows Inside]]
