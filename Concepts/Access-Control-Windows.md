# Access Control — Windows & Active Directory

Windows access control evolved from Windows NT's Access Control Entries (ACEs) through to the modern Active Directory model. Understanding it is essential for understanding privilege escalation and lateral movement in Windows environments.

---

## Windows Access Control Entries (ACE)

### Windows NT — Early Model

Windows NT introduced ACEs when it moved into networked company environments:

- **16 different access rights** per ACE.
- **Propagation conflicts** between locally added ACEs and centrally defined ones.
- Limited mechanism for restricting process rights.

### Windows 2000 ACE — Current Model

Each ACE has four components:

| Component | Description |
|-----------|-------------|
| **Type** | Allow or Deny |
| **Inheritance Flag** | Whether the ACE is inherited by child objects |
| **Access Mask** | Read, write, execute, create — specific permission bits |
| **Object type** | The type or property the ACE applies to |
| **Inherited Object Type** | The object type that can inherit this ACE |

### Viewing ACEs in Windows

In Windows Explorer: right-click a file → Properties → Security → Advanced Security Settings. You will see entries like:

| Type | Principal | Access | Inherited from |
|------|-----------|--------|---------------|
| Allow | TrustedInstaller | Full control | None |
| Allow | SYSTEM | Read & execute | None |
| Allow | Administrators | Read & execute | None |
| Allow | Users | Read & execute | None |

---

## Windows 2000 Property Sets

Beyond simple files, Windows 2000 extended access control to **objects with properties**:

- **Property** — an attribute of an object: name, personal info, license server.
- **Global Unique Identifier (GUID)** — assigned to each access control target. GUIDs implement UUIDs (Universally Unique Identifiers) to uniquely identify object classes and properties.
- **Active Directory** defines and manages these GUIDs.
- **Kerberos** provides the authentication protocol (based on MIT's Athena project Key Distribution Center).
- **RODC** (Read-Only Domain Controllers) — introduced in Windows Server 2008 for branch offices; hold read-only copies of AD data.

**Attacker goal in a Windows domain: Get Domain Admin Rights.**

---

## Active Directory (AD)

Active Directory is Microsoft's centralized **network directory service** that manages users, computers, groups, and policies across a Windows domain.

### Basic Structure

```
Domain
├── Organizational Unit (OU)
│   ├── Users
│   ├── Groups
│   ├── Computers (Workstations)
│   └── Printers, Shares
```

- **Administrative tasks can be delegated** per OU — a departmental admin can manage their OU without being a Domain Admin.
- **Group Policies (GPOs)** are applied to Users, Groups, or OUs — configure startup scripts, user settings, desktop configuration, audit quotas.

### Forests and Domains

- A **domain** is the basic AD security boundary.
- Multiple domains form a **tree**; multiple trees form a **forest**.
- **Being a local administrator does NOT grant access to another AD forest.** These are separate permissions:
  - **Local Administrator** — admin rights on one machine only.
  - **Forest/Domain account** — determines authentication rights within that forest.
  - **Trust relationship** — Forest A and Forest B can have one-way or two-way trusts, allowing controlled cross-forest access.

### Federation Trust

Federation allows users from one organisation (corporate network) to access resources in another organisation (partner network) without sharing passwords:

```
Corporate Network  →  Perimeter Network  →  Internet  →  Partner Perimeter Network
(Client + DC +        (Account Federation    (Remote       (ADFS Web Server +
 Account Fed Server)   Server Proxy)          Employee)      Resource Fed Server)
```

---

## Attack Methods on Active Directory

Active Directory is a primary target in enterprise breaches. Common attack methods:

| Method | Description |
|--------|-------------|
| **PowerShell** | Extensive command-line scripting available by default in all Windows installs |
| **Malware Injection** | Spear-phishing, web exploits, macro-enabled documents delivering payloads |
| **Internal Reconnaissance** | Network scanning, LDAP enumeration, BloodHound |
| **Credential Theft** | Mimikatz, pass-the-hash, pass-the-ticket, Kerberoasting |
| **Exploitation & Privilege Escalation** | Domain privilege escalation CVEs, misconfigured ACEs |
| **Data Access and Exfiltration** | Read domain-accessible shares, export NTDS.dit |
| **Persistence** | Golden tickets, skeleton keys, scheduled tasks, AD object modifications |

### PowerSploit

A collection of Microsoft PowerShell modules for penetration testing (github.com/PowerShellMafia/PowerSploit):

```powershell
# Code execution
Invoke-DllInjection           # Inject DLL into a target process
Invoke-ReflectivePEInjection  # Load a DLL/EXE reflectively into PowerShell
Invoke-Shellcode              # Inject shellcode into a process ID
```

---

## Security Mental Model

When thinking about Windows access control security:

### Centralised System
- Where are the servers?
- Where are the configuration files?
- How is it being monitored?
- What are the default policies? (Losing central support is a major risk.)

### Decentralised System
- Where is the **weakest point**?
- Does Local Access imply General Access?
- Where are the config files?
- Hijacking/Unwitting access — can a user be trapped into granting policies?

### Cross-cutting concerns
- **Impersonation / Spoofing** — misrepresenting identity.
- **Local Access → General Access** — how far does a local compromise reach?
- **Race Conditions** — "I need access now" — timing-based privilege escalation.

---

## References

- Active Directory (in)Security: `https://adsecurity.org/`
- Chapter 4: Operating Systems Security, Jaeger: `https://cs155.stanford.edu/papers/ossecurity.pdf`
- MSDN Windows 2000 Property Sets: `https://msdn.microsoft.com/en-us/library/ms683990(v=vs.85).aspx`

---

## See also

- **[Concepts/Access-Control-Linux](Concepts/Access-Control-Linux)** — the Unix equivalent
- **[Concepts/Privilege-Escalation](Concepts/Privilege-Escalation)**
- **[Concepts/Lateral-Movement](Concepts/Lateral-Movement)**
- **[Windows/Overview](Windows/Overview)**
