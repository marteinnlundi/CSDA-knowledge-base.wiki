# BloodHound

[BloodHound](https://github.com/SpecterOps/BloodHound) maps [[Active Directory]] as a **graph** and answers the question that matters: who can reach Domain Admin, and by what path. Used by red and blue teams alike — the same graph that shows an attacker the shortest route shows a defender which edge to cut.

## What it does

A collector (SharpHound) enumerates the domain — users, groups, computers, sessions, ACLs, trusts, [[SPN (Service Principal Name)|SPNs]], OUs — and the results are loaded into a graph database. BloodHound then runs path queries over it: "shortest path to Domain Admins," "who has local admin where," "which users have sessions on which machines."

It turns the [[Windows Privilege Escalation|AD kill chain]] from a guessing exercise into a lookup. Permissions that look harmless individually — a help-desk group with `GenericWrite` on an OU, a service account that is a member of a nested group — become a highlighted edge on a path.

## How the data gets collected

Ordinary domain queries, from any authenticated account. The lecture's screenshot pairs it with `setspn -Q */*` run from a BloodHound working directory to find existing SPNs across the domain — enumeration that blends into normal traffic, as described on [[SPN (Service Principal Name)]].

## Defensive use

- Run it against your own domain **before** an attacker does, and remove the paths it finds.
- It makes nested-group sprawl and stale delegation visible in a way no permissions dialog does — directly supporting the least-privilege work in [[How to Harden Active Directory (Baseline Checklist)]].
- Detection is awkward precisely because the collection looks like normal AD traffic; monitoring for *excessive* enumeration rate is the usual approach — see [[Signature vs Anomaly Detection]].

## See also

- [[Active Directory]] · [[Windows Privilege Escalation]] · [[SPN (Service Principal Name)]] · [[Kerberos]]
- [[How to Harden Active Directory (Baseline Checklist)]] · [[PowerShell]] · [[Mimikatz]]
- [[AI-Coded Malware - Vibe Coding Against Active Directory]]
- Reading: [[Week 08 - Identity and Access Management]]
