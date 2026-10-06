# Secure Administrative Hosts (Privileged Access Workstations)

> [!NOTE]
> **TLDR**
> A [secure administrative host](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/implementing-secure-administrative-hosts) is a machine configured *only* for administering [[Active Directory]] and other connected systems — no email, no web browsing, no Microsoft Office. Also called a Privileged Access Workstation (PAW). The point is that privileged credentials are never typed on a general-purpose, higher-risk machine.

## The three principles

Microsoft's guidance, as the lecture quotes it:

1. **Never administer a trusted system from a less-trusted host.**
2. **Require multi-factor authentication** when using privileged accounts or performing administrative tasks — see [[Multi-Factor Authentication (MFA)]].
3. **Physical security for administrative hosts is as important as system and network security** — compare [[Login Screen Bypass (Sticky Keys and utilman.exe)]], which needs nothing more than boot access, and [[The Burglar for Hire - Physical Penetration Testing]] for how that access gets obtained.

## Why principle 1 is the whole idea

Credential theft attacks ([[Mimikatz]] against [[LSASS (Local Security Authority Subsystem Service)|LSASS]], pass-the-hash, pass-the-ticket) work on whatever machine the credential was used on. If a Domain Admin logs into an ordinary laptop that also reads email, that laptop's compromise is a domain compromise. Removing email, browsing and Office from the admin host removes the three vectors that deliver ~70% of initial footholds in the first place.

It is the workstation-level expression of [[Three Pillars of Identity (AM, IGA and PAM)|privileged access management]], and of [[Zero Trust Architecture (Zero Trust Computing)|zero trust]]'s refusal to treat "inside the network" as a trust signal.

## See also

- [[How to Harden Active Directory (Baseline Checklist)]] · [[Three Pillars of Identity (AM, IGA and PAM)]] · [[Multi-Factor Authentication (MFA)]]
- [[Active Directory]] · [[Windows Privilege Escalation]] · [[Mimikatz]] · [[Jump Host]]
- [[Zero Trust Architecture (Zero Trust Computing)]] · [[Defence in Depth]]
- Reading: [[Week 08 - Identity and Access Management]]
