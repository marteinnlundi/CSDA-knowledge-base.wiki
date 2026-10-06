# SMB Enumeration Tools (enum4linux, netexec, smbclient and smbmap)

The standard toolkit for enumerating [[SMB (Server Message Block)|SMB]] shares, users and permissions — usually the first thing pointed at ports 139/445 once a Windows host shows up in an [[nmap]] scan. All of them are powerful commands with a lot of options; the lecture's own warning.

## The tools

| Tool | Role |
|---|---|
| [`enum4linux`](https://github.com/CiscoCXSecurity/enum4linux) | Wraps the Samba client tools to enumerate users, groups, shares, password policy and OS info from a Windows/Samba host |
| [`netexec`](https://www.netexec.wiki/) | Formerly **crackmapexec** (aka `cme`) — sweeps SMB across a whole subnet, checks credentials, lists shares, executes commands |
| `smbclient` | CLI access to SMB shares, FTP-style |
| `smbmap` | Enumerates shares and, importantly, the *permissions* the current identity has on each |

## The no-password check

The single most useful command on the list — list a host's shares with no credentials at all:

```bash
smbclient --no-pass -L //192.168.56.22
```

If that returns a share list, the host permits [[SMB (Server Message Block)|null sessions]], and anonymous enumeration of users and groups is usually possible too. Sweeping the same check across a range:

```bash
netexec smb 192.168.56.0/24 --shares
enum4linux -a 192.168.56.22
smbmap -H 192.168.56.22
```

## From the Windows side

Running on the host itself, [[PowerShell]] answers the same questions:

```powershell
Get-SmbShare
net share
```

Worth doing as a defender: the list of shares a machine is actually exporting is rarely the list anyone expects.

## See also

- [[SMB (Server Message Block)]] · [[nmap]] · [[PowerShell]] · [[netcat]]
- [[How to Identify an Attack Surface]] · [[Attack Surface]]
- [[Windows Privilege Escalation]] · [[NotPetya (2017)]]
- Reading: [[Week 08 - Identity and Access Management]]
