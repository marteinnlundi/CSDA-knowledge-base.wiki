# SMB (Server Message Block)

> [!NOTE]
> **TLDR**
> [SMB](https://en.wikipedia.org/wiki/Server_Message_Block) is Windows' file- and printer-sharing protocol, normally on ports **139** and **445**. The Linux equivalent is NFS (now NFSv4), and both run on Windows/Linux/OSX. File-sharing endpoints are named in lecture as a core part of the modern [[Attack Surface|attack surface]], alongside cloud infrastructure, personal devices, IoT and [[Identity and Access Management (IAM)|IAM]].

## Why it is such a reliable target

- **Null sessions.** An unauthenticated SMB/IPC$ connection that, on weak configurations, still enumerates shares, users and groups — no credentials needed:
  ```bash
  smbclient --no-pass -L //192.168.56.22
  ```
- **Weak share permissions.** Shares opened to "Everyone" during a migration and never tightened.
- **Old versions.** SMBv1 is still found in the wild, and is the protocol EternalBlue exploits — the worming mechanism behind [[NotPetya (2017)]].
- It is on by default, it is on the inside of the network where people assume safety, and it holds exactly the data an attacker wants.

## Enumerating it

Covered in full on **[[SMB Enumeration Tools (enum4linux, netexec, smbclient and smbmap)]]**. On a Windows host itself, [[PowerShell]]'s `Get-SmbShare` and `net share` do the same job from the inside.

## Defences

- Disable SMBv1 outright; require SMB signing and encryption.
- Block 139/445 at the network boundary — see [[ufw]] and [[Demilitarized Zone (DMZ)]]; there is very rarely a reason for SMB to cross a perimeter.
- Audit share permissions as part of [[How to Harden Active Directory (Baseline Checklist)|the AD hardening pass]]; least privilege applies to shares as much as to accounts.
- Segment, so a compromised workstation cannot reach every file server — the [[Defence in Depth]] argument, and the specific lesson of NotPetya.

## See also

- [[SMB Enumeration Tools (enum4linux, netexec, smbclient and smbmap)]] · [[PowerShell]] · [[nmap]]
- [[Attack Surface]] · [[How to Identify an Attack Surface]] · [[NotPetya (2017)]]
- [[Active Directory]] · [[Defence in Depth]]
- Reading: [[Week 08 - Identity and Access Management]]
