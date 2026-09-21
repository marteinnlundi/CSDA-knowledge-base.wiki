# How to Manage Unix File Permissions and ACLs

> [!NOTE]
> **Goal**
> Go beyond the classic 9-bit Unix permission model when you need finer control, and know how to check which identity a running process is actually being checked against.

## Setting the setuid/setgid bit

```bash
chmod 4755 filename
# or, equivalently:
chmod u+s filename
```

> [!WARNING]
> **Use with real caution**
> `setuid root` on a file is strongly discouraged, especially for shell or Python scripts — since the underlying script file can potentially be edited, a setuid script is a much bigger risk than a setuid compiled binary. See [[How to Find Setuid Backdoors on Linux]] for how attackers hunt for exactly this.

## Working with extended ACLs (Linux kernel 2.6+)

The classic 9-bit model only supports one owner, one group, and "everyone else." Extended ACLs let you grant permissions to any number of named users or groups on a single file:

```bash
getfacl file      # view the current ACL state on a file
setfacl file      # add or modify an ACL entry
chacl file        # change the ACL on a file
```

> [!NOTE]
> **Filesystem must support it**
> Extended ACLs must be enabled at mount time via the `acl` option in `/etc/fstab`. They can also carry a real performance cost — ACL checks aren't as cheap as the fixed 9-bit check, so ACL caching matters on busy filesystems.

## Checking which UID a process is actually running as

Every Unix process carries at least three separate user IDs — Real (RUID), Effective (EUID — the one actually checked for access control), and Saved (SUID) — plus group equivalents. To inspect them directly:

```bash
ps -eo pid,euid,ruid,suid
```

This is the practical way to confirm whether a setuid binary is actually running with elevated effective privileges, rather than just assuming it from the file's permission bits.

## See also

- [[Setuid and Setgid]] · [[UID, GID and EUID]] · [[Sticky Bit]]
- [[How to Find Setuid Backdoors on Linux]] · [[Linux Privilege Escalation]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
