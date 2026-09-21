# Windows Privilege Escalation

> [!NOTE]
> **TLDR**
> Turning a low-privilege foothold into Administrator/`NT AUTHORITY\SYSTEM` (**vertical** escalation) or into a different, more useful account (**horizontal** escalation). On a domain, the ultimate goal is Domain Admin — and Active Directory gives an attacker a rich, well-documented attack chain to get there.

## Vertical escalation on a single host

- **Insecure service permissions** — if a low-privilege user can reconfigure a service that runs as SYSTEM, they can point it at their own binary.
- **Unquoted service paths** — a service path like `C:\Program Files\My App\service.exe` without quotes lets Windows try `C:\Program.exe` first; drop a malicious `Program.exe` at the right spot and it runs as whatever the service runs as.
- **Weak registry permissions** on service configuration keys — same effect as insecure service permissions, via the registry instead of the filesystem.
- **Stored passwords** — plaintext or reversibly-encrypted credentials left in scripts, config files, or Group Policy Preferences.
- **Over-privileged users** — accounts with more rights than their job requires.
- **SAM hash dumping** and **[pass-the-hash](https://en.wikipedia.org/wiki/Pass_the_hash)** — extract password hashes from the Security Account Manager and reuse them directly for [NTLM](https://en.wikipedia.org/wiki/NT_LAN_Manager) authentication without ever cracking the password.
- **Kernel exploits** — e.g. [PrintNightmare](https://en.wikipedia.org/wiki/PrintNightmare), a Print Spooler vulnerability that gave attackers SYSTEM-level code execution.

### Automation tools

| Tool | Role |
|---|---|
| [BloodHound](https://github.com/BloodHoundAD/BloodHound) | Maps AD attack paths (who can reach Domain Admin, and how) |
| WinPEAS | Automated Windows privilege-escalation enumeration |
| PowerUp | PowerShell privesc enumeration/exploitation |
| Seatbelt | Host-based situational-awareness enumeration |

## The Active Directory attack chain

Once inside a domain-joined environment, the path to Domain Admin typically runs:

1. **Enumeration** — `net user`, or PowerView for a fuller picture of users, groups, and trusts.
2. **Pick an authentication protocol to target** — [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)) vs NTLM behave differently under attack.
3. **Credential attacks:**
   - **Mimikatz** — dumps credentials/hashes/tickets straight from memory.
   - **[Kerberoasting](https://en.wikipedia.org/wiki/Kerberoasting)** — request a service ticket for any account with a Service Principal Name, then crack its encrypted portion offline to recover that account's password.
   - **Pass-the-hash** — reuse a captured NTLM hash directly, no cracking needed.
   - **Overpass-the-hash** — use an NTLM hash to request a real Kerberos ticket, converting an NTLM-world credential into a Kerberos-world one.
   - **Pass-the-ticket (silver tickets)** — forge a Kerberos service ticket using a stolen service-account hash, without touching the domain controller.

## Defences

- **Least privilege** — accounts and services should hold only the rights they need.
- **MFA** and **[PAM](../Terminology/PAM%20(Pluggable%20Authentication%20Modules).md)** (Privileged Access Management, not to be confused with Linux's Pluggable Authentication Modules of the same acronym) for privileged accounts.
- **Patching** — kernel exploits like PrintNightmare only work until they're fixed.
- **Logging** — service changes, ticket requests, and credential dumps all leave signal if anyone's watching.

## See also

- [[Active Directory]] · [[Active Directory Forests, Trees and OUs]] · [[Kerberos]]
- [[Linux Privilege Escalation]] — the Unix-side equivalent problem
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
