# LSASS (Local Security Authority Subsystem Service)

> [!NOTE]
> **TLDR**
> [LSASS](https://en.wikipedia.org/wiki/Local_Security_Authority_Subsystem_Service) is the Windows process that holds credentials, hashes, and Kerberos tickets **in memory** for the current logon sessions. It exists so a user doesn't have to re-authenticate for every action — and that same convenience is exactly what makes it the single highest-value target on a compromised Windows host.

## What it does

Every process that needs to check "is this action allowed for this user" ultimately routes through LSASS's in-memory record of who's logged in and what they authenticated with — plaintext passwords (in some configurations), NTLM hashes, PINs, and cached Kerberos tickets, per logon session.

## Why it's attacked

Dumping LSASS's memory hands an attacker every credential material currently active on the box, without needing to crack anything — a direct shortcut to [[Windows Privilege Escalation|pass-the-hash, pass-the-ticket, and Kerberoasting]] follow-on attacks. Two dumping approaches seen in this course's material:

- **Task Manager** — right-click the `lsass.exe` process under Details → *Create dump file*. No special tooling needed; just admin rights on the box.
- **Procdump** (Sysinternals) — the command used in the [[The Hafnium Exchange Attack (ProxyLogon)|Hafnium/Exchange case study]]: `procdump64 -accepteula -ma lsass.exe C:\windows\temp\lsass`.

Either way, the resulting dump is then fed to [[Mimikatz]] to extract usable credentials.

## Defences

- Credential Guard (virtualization-based isolation of LSASS secrets, visible as a separate process in the Task Manager screenshots used in lecture).
- Restrict who can attach a debugger to or dump `lsass.exe` (a protected-process / admin-rights boundary).
- Monitor for `procdump`-style access to LSASS and for the specific dump-creation action in Task Manager.
- General [[Windows Privilege Escalation|least-privilege]] practice: the fewer accounts with local admin rights, the fewer accounts that can touch LSASS at all.

## See also

- [[Mimikatz]] · [[Windows Privilege Escalation]] · [[SAM (Security Account Manager)]]
- [[The Hafnium Exchange Attack (ProxyLogon)]]
- Reading: [[Week 07 - Windows Inside]]
