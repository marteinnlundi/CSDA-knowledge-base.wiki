# SAM (Security Account Manager)

> [!NOTE]
> **TLDR**
> The [SAM](https://en.wikipedia.org/wiki/Security_Account_Manager) is Windows' local database of users and password hashes — present on **every** Windows computer, whether or not it's domain-joined. It's the Windows rough-equivalent of `/etc/passwd`.

## What it does

Windows accounts are always relative to an *issuing authority* — either [[Active Directory]] (for a domain account) or the local computer's own SAM (for a local account). A domain-joined machine can log in with either local *or* domain credentials, and the SAM is what makes local login possible independent of the domain controller being reachable.

The SAM lives inside the Windows registry, held in a hidden directory: `C:\Windows\System32\config`, alongside `SYSTEM`, `SECURITY`, and `SOFTWARE` — the other registry hive files.

## Extracting it

```
reg save hklm\sam c:\sam
reg save hklm\system c:\system
```

The `SYSTEM` hive is needed alongside `SAM` because it holds the boot key used to decrypt the password hashes stored in `SAM`. Once extracted, the hashes feed the same [[Windows Privilege Escalation|pass-the-hash]] techniques used against domain credentials.

## Why it matters for security

Because the SAM exists on *every* Windows box regardless of domain membership, a local admin foothold on a single machine is enough to harvest local credentials from it — useful directly if those credentials are reused elsewhere, and a stepping stone even if they aren't.

## See also

- [[Active Directory]] · [[LSASS (Local Security Authority Subsystem Service)]] · [[Windows Privilege Escalation]]
- [[Mimikatz]]
- Reading: [[Week 07 - Windows Inside]]
