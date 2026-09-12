# Privilege Escalation

**Privilege escalation** is the act of exploiting a bug, misconfiguration, or design flaw to gain higher access rights than initially granted — usually from a normal user account to root (Linux) or SYSTEM/Domain Admin (Windows).

---

## Why it matters

A typical attack chain:
1. **Initial foothold** — low-privilege account (e.g. via SQLi → SSH).
2. **Privilege escalation** — gain root/admin.
3. **Persistence** — plant backdoors that survive reboot.
4. **Lateral movement** — use the newly privileged host to reach other systems.

Without escalation, an attacker is limited to what their initial account can do. With root, they own the machine.

---

## Linux — Enumeration First

Always enumerate before trying exploits. Many systems have easy wins:

```bash
sudo -l                                     # what can this user run as root?
id                                          # what groups am I in?
find / -perm -4000 -type f 2>/dev/null      # find all SUID binaries
getcap -r / 2>/dev/null                     # find files with elevated capabilities
cat /etc/crontab                            # cron jobs running as root?
systemctl list-timers --all                 # systemd timers
cat /etc/passwd                             # other accounts; world-readable?
```

---

## Linux — Common Escalation Paths

### 1. Misconfigured `sudo`

The fastest and most common win. Check what you can run as root:

```bash
sudo -l
```

If the output shows `(ALL : ALL) ALL` — the user can run **any command as root**:

```bash
sudo -i        # open a root login shell
whoami         # → root
```

This is equivalent to giving the account root from day one. The fix is **Principle of Least Privilege**: users should only be able to sudo the specific commands they need.

### 2. SUID Binaries

A binary with the **SUID bit set** and owned by root runs with root privileges when executed by any user. A misconfigured or vulnerable SUID binary can be exploited to get a root shell.

```bash
find / -perm -4000 -type f 2>/dev/null
```

Check found binaries against **GTFOBins** (`gtfobins.github.io`) for known exploitation techniques.

```bash
# setuid root backdoor check — something legitimate-looking but writable:
ls -l pythonscript.py
# -rwsr-xrwx 1 root root ... pythonscript.py   ← world-writable + SUID root = instant privesc
```

### 3. Linux Capabilities

Capabilities split root privileges into fine-grained units. Misassigned capabilities (e.g. `cap_setuid`, `cap_net_admin`) can be as dangerous as SUID:

```bash
getcap -r / 2>/dev/null
```

### 4. Writable Cron Jobs / Scripts

If a cron job runs as root and calls a script that the attacker can write to, replacing the script gets code execution as root.

```bash
cat /etc/crontab
ls -la /path/to/script/called/by/cron
```

### 5. Kernel / CVE Exploits

When no misconfiguration is found, try known kernel vulnerabilities:

- **PwnKit (CVE-2021-4034)** — a memory corruption vulnerability in `pkexec` (PolicyKit) present in all major Linux distributions since 2009. Patched versions are safe.
  ```bash
  # Check if vulnerable:
  dpkg -l policykit-1   # check installed version
  ```

> **A hardened box with "no vector found" is a valid, honest result** — do not fabricate success in a lab or pentest report.

---

## Windows — Common Escalation Paths

| Path | Description |
|------|-------------|
| **Misconfigured ACEs** | Write permission to a privileged object (service binary, registry key) |
| **Unquoted service paths** | Windows searches for executable in each path component — place a malicious binary in a writable directory |
| **Token impersonation** | `SeImpersonatePrivilege` → Potato attacks → SYSTEM |
| **DLL hijacking** | Privileged process loads a DLL from a writable directory |
| **Active Directory misconfig** | Excessive ACE on a user/group object allows writing to Domain Admin group |
| **Pass-the-hash / Kerberoasting** | Stolen credentials used directly without needing the plaintext |

---

## Defence

- Apply the **Principle of Least Privilege** everywhere: users, service accounts, sudo rules.
- Audit SUID binaries regularly; question any that are not standard system utilities.
- Patch promptly — most privilege-escalation CVEs are exploited after a patch is available.
- Use **immutable file systems** and **read-only mounts** for sensitive directories.
- Monitor for privilege changes with **[Logs & Auditing](Linux/Logs-and-Auditing)**.

---

## See also

- **[Concepts/Access-Control-Linux](Concepts/Access-Control-Linux)** — SUID, ACLs, EUIDs
- **[Concepts/Access-Control-Windows](Concepts/Access-Control-Windows)** — Windows ACEs, AD
- **[Concepts/Lateral-Movement](Concepts/Lateral-Movement)** — what comes after escalation
- **[Labs/Lab-01-Linux-and-LotL](Labs/Lab-01-Linux-and-LotL)** — escalation attempt walkthrough
- **[Labs/Lab-03-Web-SQLi-and-Reverse-Shell](Labs/Lab-03-Web-SQLi-and-Reverse-Shell)** — sudo misconfiguration
