# Access Control — Linux & Unix

Linux access control governs which users and processes can read, write, or execute files and system resources. Understanding the model is essential for both hardening systems and finding privilege-escalation paths.

---

## Discretionary Access Control (DAC)

The traditional Unix model. **Owners** decide permissions on their files. Three permission classes, three permission bits each:

```
-rwxr-xr--  1 alice  devs  4096 Jan 1 12:00 script.sh
```

| Class | Who |
|-------|-----|
| Owner (`u`) | The file's owner user |
| Group (`g`) | Members of the file's group |
| Other (`o`) | Everyone else |

| Bit | File | Directory |
|-----|------|-----------|
| `r` (4) | Read file contents | List directory entries |
| `w` (2) | Modify file | Create/delete files in directory |
| `x` (1) | Execute file | Enter (`cd`) directory |

---

## Special Permission Bits

### setuid (SUID) — `s` in owner execute bit

```bash
ls -l pythonscript.py
# -rwsr-xrwx 1 warlock warlock 6 Jan 24 02:01 pythonscript.py
```

When a file with **SUID set** is executed, the process runs with the **file owner's privileges**, not the caller's. If the owner is root, the process gets root privileges.

**Security implications:**
- Legitimate use: `passwd`, `sudo`, `ping` — need temporary elevated access.
- **Attacker use:** SUID binaries set to root are a classic privilege-escalation target. A misconfigured or vulnerable SUID binary = instant root.
- Finding all SUID binaries on a system:
  ```bash
  find / -user root -perm -4000 -exec ls -ldb {} \;
  # Shorter form:
  find / -perm -4000 -type f 2>/dev/null
  ```
- Often used as a **hidden backdoor** in CTF and real-world intrusions.

### setgid (SGID) — `s` in group execute bit

Same idea, but the process inherits the **file's group** rather than the caller's group.

### Sticky bit — `t` in other execute bit

On directories (e.g. `/tmp`): only the owner of a file can delete it, even if others have write permission on the directory.

---

## Process User IDs — RUID, EUID, SUID

Every process has **at least three user IDs**:

| ID | Name | Meaning |
|----|------|---------|
| **RUID** | Real User ID | Who actually owns the process (the logged-in user) |
| **EUID** | Effective User ID | The privilege level used for permission checks — what matters to the OS |
| **SUID** | Saved User ID | Stored UID for privilege switching (used by setuid programs) |

Similarly, there are **real group ID** and **effective group ID**.

```bash
ps -eo pid,euid,ruid,suid    # view all three IDs for running processes
```

Numeric UIDs and GIDs are mapped in `/etc/passwd` and `/etc/group`.

**Why it matters for attacks:** after a SUID binary executes, the EUID becomes root while the RUID stays the attacker's UID. An exploit can then call `setuid(0)` to make the RUID root too — full root access.

---

## Access Control Lists (ACLs)

Standard Unix permissions only support three classes (owner/group/other). **ACLs** allow **any number of named users and groups** to have independent permissions on the same file — more fine-grained than the basic model.

```bash
getfacl <file>     # get current ACL state on file
setfacl <file>     # modify or add ACL entries
chacl <file>       # change the ACL on a file (older interface)
```

- ACLs must be enabled in `/etc/fstab` (mount option `acl`).
- Can be a **performance hit** — ACL caching matters on high-throughput file systems.

---

## Networked Access Control

### Kerberos

A network authentication protocol developed at MIT (Athena project).

- Authenticates using **cached tickets** — credentials exchanged once, then a ticket is used.
- Uses **PAM** (Pluggable Authentication Modules) for remote authentication on Linux.
- Based on **Key Distribution Center (KDC)** — tickets are time-limited to limit replay attacks.

### RADIUS

- Authenticates against a **remote authentication server**.
- Can be used against **Active Directory** (Windows) as a backend.
- Common in VPN gateways, Wi-Fi authentication (802.1X), and network devices.

### LDAP (Lightweight Directory Access Protocol)

- A **network directory system** — stores and retrieves user/group/resource records.
- Typically used with **Active Directory** and **Kerberos** in mixed environments.
- On Linux, often integrated via **SSSD** (System Security Services Daemon).

### FreeIPA

An open-source identity management solution for Linux (Fedora/RHEL):
- Combines **389 Directory Server**, **MIT Kerberos**, **NTP**, **DNS**, and **Dogtag certificate system**.
- Provides centralised user management, SSO, and group policy.
- Supports trusts with **Microsoft Active Directory**.

---

## Common Attack Vectors (Linux)

- **Programs that support macros** (Word, Excel via LibreOffice): macros can call `system()`, escape to shell, inherit process privileges, and further exploit known bugs.
- **Shared libraries** (`.so` on Linux, `.dll` on Windows): a writable library loaded by a privileged process is a privilege-escalation vector.
- **Network access and interactions** (torrents, crypto miners, etc.) — processes with network access can beacon out, download payloads, or pivot.

---

## See also

- **[Concepts/Privilege-Escalation](Concepts/Privilege-Escalation)** — exploiting the above for root
- **[Concepts/Access-Control-Windows](Concepts/Access-Control-Windows)** — the Windows equivalent
- **[Linux/Users-and-Permissions](Linux/Users-and-Permissions)** — commands for user/permission management
- **[Linux/File-and-Directory](Linux/File-and-Directory)** — file permission commands
