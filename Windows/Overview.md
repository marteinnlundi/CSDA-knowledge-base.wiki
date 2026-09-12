# Windows — Overview

Windows security is increasingly relevant as most enterprise environments run Windows with Active Directory. This section covers the Windows permission model, identity management, and attack methods relevant to the course.

---

## Key areas

### Access Control Model
Windows uses **Access Control Entries (ACEs)** combined into **Access Control Lists (ACLs)** attached to every securable object (files, registry keys, processes, AD objects).

See **[Concepts/Access-Control-Windows](Concepts/Access-Control-Windows)** for the full model including Windows NT ACEs, Windows 2000 property sets, and ACE types.

### Active Directory
The central identity and policy system in Windows enterprise environments. Manages users, computers, groups, and Group Policy Objects (GPOs) across domains and forests.

See **[Concepts/Access-Control-Windows](Concepts/Access-Control-Windows)** — covers AD structure, forests, federation trusts, and attack methods.

### Privilege Escalation
Common Windows escalation paths include misconfigured ACEs, unquoted service paths, DLL hijacking, token impersonation, and Active Directory misconfigurations.

See **[Concepts/Privilege-Escalation](Concepts/Privilege-Escalation)**.

---

## Commands to add

As the course covers Windows lab work, add pages here for:

| Topic | Commands to document |
|-------|---------------------|
| Enumeration | `whoami /all`, `net user`, `net localgroup administrators` |
| Processes & services | `Get-Process`, `Get-Service`, `sc query` |
| Networking | `ipconfig`, `netstat -ano`, `Get-NetTCPConnection` |
| Event logs | `Get-EventLog`, `wevtutil`, Event Viewer |
| PowerShell basics | Execution policy, remoting, common cmdlets |
| Active Directory | `Get-ADUser`, `Get-ADGroupMember`, BloodHound |

Follow the entry format in **[Conventions](Getting-Started/Conventions)**.

---

## See also

- **[Concepts/Access-Control-Windows](Concepts/Access-Control-Windows)**
- **[Concepts/Privilege-Escalation](Concepts/Privilege-Escalation)**
- **[Concepts/Lateral-Movement](Concepts/Lateral-Movement)**
