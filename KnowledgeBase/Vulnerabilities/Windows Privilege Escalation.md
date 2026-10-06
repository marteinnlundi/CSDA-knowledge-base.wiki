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
| [BloodHound](https://github.com/BloodHoundAD/BloodHound) | Maps AD attack paths (who can reach Domain Admin, and how). See [[BloodHound]]. |
| WinPEAS | Automated Windows privilege-escalation enumeration |
| PowerUp | PowerShell privesc enumeration/exploitation |
| Seatbelt | Host-based situational-awareness enumeration |

## The Active Directory "kill chain"

Once inside a domain-joined environment, the lecture frames the path to Domain Admin as two repeating lateral-movement cycles:

- **Low-privilege cycle** (external recon → compromised machine → internal recon → local privilege escalation → domain admin creds), typically taking on the order of a **week**.
- **High-privilege cycle** (asset recon → local privilege escalation → domain dominance → asset access → exfiltration), typically taking on the order of **months**.

Concretely:

1. **Enumeration** — `net user`, PowerView, or the built-in AD [[PowerShell]] cmdlets (`Get-ADForest`, `Get-ADDomain`, `Get-ADUser`) for a fuller picture of users, groups, forests, and trusts. Most Windows attacks assume the attacker already has a registered domain account — this is **post-exploitation**, not initial access.
2. **[[SPN (Service Principal Name)|SPN scanning]]** — SPN lookups happen continuously in a normal AD environment, so enumerating them (`setspn -Q */*`) is low-noise reconnaissance that sets up Kerberoasting.
3. **Pick an authentication protocol to target** — [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)) vs NTLM behave differently under attack.
4. **Credential attacks:**
   - **[[Mimikatz]]** — dumps credentials/hashes/tickets straight from [[LSASS (Local Security Authority Subsystem Service)|LSASS]] memory (often after a Task Manager or Procdump dump of `lsass.exe`).
   - **[Kerberoasting](https://en.wikipedia.org/wiki/Kerberoasting)** ("post-infiltration") — with any compromised domain account, request a **Ticket Granting Service (TGS)** ticket for any account with an [[SPN (Service Principal Name)|SPN]]; the domain controller encrypts it with *that service's* password. Because service-account passwords are human-chosen (unlike the automatically-rotated 128-character passwords on host accounts), and legacy RC4 encryption has no salt, the ticket can be cracked entirely offline with **mimikatz**, **tgsrepcrack.py**, **hashcat**, or **John the Ripper** — no admin privilege needed at any point, and the user's actual access to the service is never checked.
   - **Pass-the-hash** — reuse a captured NTLM hash directly, no cracking needed.
   - **Overpass-the-hash** — use an NTLM hash to request a real Kerberos ticket, converting an NTLM-world credential into a Kerberos-world one.
   - **Pass-the-ticket (Golden/Silver tickets)** — a **Silver Ticket** forges a single Kerberos service ticket using a stolen service-account hash, without touching the domain controller; a **Golden Ticket** goes further, forging a domain-wide Ticket Granting Ticket using the `krbtgt` account's own hash.

## Defences

- **Least privilege** — accounts and services should hold only the rights they need.
- **MFA** and **[PAM](../Terminology/PAM%20(Pluggable%20Authentication%20Modules).md)** (Privileged Access Management, not to be confused with Linux's Pluggable Authentication Modules of the same acronym) for privileged accounts.
- **Patching** — kernel exploits like PrintNightmare only work until they're fixed.
- **Logging** — service changes, ticket requests, and credential dumps all leave signal if anyone's watching.
- **Kerberoasting-specific, 2026 guidance:** RC4 is now deprecated and disabled by default on current Windows Server and Windows 11 — attackers who moved on to AES-128/AES-256 are considerably harder to crack offline. Enforce very long, automatically-rotated service-account passwords (Group/Delegated Managed Service Accounts, 120+ characters); a 30-character minimum is the current baseline recommendation for any service account password chosen by a human. Don't over-permission service accounts. **Honey accounts** — decoy service accounts with believable names — turn any Kerberoasting attempt against them into a direct alert, since nothing legitimate should ever request a ticket for one.

## Real-world example

See **[[The Hafnium Exchange Attack (ProxyLogon)]]** for a fully worked, dated instance of this chain: initial access via an unauthenticated Exchange exploit, a web shell, Procdump against LSASS, Mimikatz-based credential extraction, and — instead of cracking a password at all — a forged access token built directly from a captured [[SID, RID and GUID (Windows Identifiers)|SID]].

## See also

- [[Active Directory]] · [[Active Directory Forests, Trees and OUs]] · [[Kerberos]] · [[SPN (Service Principal Name)]]
- [[Mimikatz]] · [[LSASS (Local Security Authority Subsystem Service)]] · [[SAM (Security Account Manager)]] · [[SID, RID and GUID (Windows Identifiers)]]
- [[The Hafnium Exchange Attack (ProxyLogon)]]
- [[Linux Privilege Escalation]] — the Unix-side equivalent problem
- Reading: [[Week 03 - Access Control and Privilege Escalation]] · [[Week 07 - Windows Inside]]
