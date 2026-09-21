# getfacl, setfacl and chacl

Linux's classic 9-bit permission model (owner/group/other × read/write/execute) can't express "grant this one extra user access" without changing group membership. **Extended ACLs**, added in Linux Kernel 2.6, fix that by allowing any number of named users or groups on a single file. See [[Access Control List vs Capability]] for the concept; this page covers the commands.

## Quick reference

| Command | Effect |
|---|---|
| `getfacl <file>` | Show the current ACL state on a file |
| `setfacl <file>` | Modify or add an ACL entry on a file |
| `chacl <file>` | Change the ACL on a file |

> [!WARNING]
> **Must be enabled first**
> Extended ACLs must be enabled for the filesystem via the `acl` mount option in `/etc/fstab` before `setfacl` entries take effect. ACL checks are also a noted performance consideration — ACL caching matters on busy filesystems.

## See also

- [[Access Control List vs Capability]]
- [[DAC, MAC and RBAC]]
- [[UID, GID and EUID]]
- [[chmod, setuid and setgid]]
- How to Manage Unix File Permissions and ACLs
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
