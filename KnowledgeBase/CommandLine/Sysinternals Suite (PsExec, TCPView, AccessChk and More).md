# Sysinternals Suite (PsExec, TCPView, AccessChk and More)

The [Sysinternals Suite](https://learn.microsoft.com/en-us/sysinternals/) is Mark Russinovich's collection of free, deeply-trusted Windows diagnostic and administration tools, hosted by Microsoft since it acquired his site in 2006. It's the toolbox for actually answering the [[Zero Trust Architecture (Zero Trust Computing)|"do you know what's running on your own computer?"]] question — used by admins and attackers alike, since the same visibility into a system serves both.

## Included tools relevant to this course

| Tool | Role | Linux rough-equivalent |
|---|---|---|
| **AccessChk** | Checks access permissions on a file/object | `getfacl` |
| **Handle** | Shows which process has a given file locked open | `lsof` |
| **Procdump** | Creates a memory dump of a running process (e.g. `lsass.exe`) | `gcore` |
| **PsExec** | Remotely executes a process on another machine | `ssh <host> <command>` |
| **PsFile** | Shows files opened remotely | — |
| **PsGetSid** | Displays a computer's or account's SID (see [[SID, RID and GUID (Windows Identifiers)]]) | — |
| **PsLogList** | Dumps event log records | `journalctl` |
| **PsInfo** | Basic system information | `uname -a` |
| **TCPview** | Real-time view of TCP/UDP endpoints and the process each belongs to | `ss` / `netstat` |

## Where it shows up in this course

`Procdump` is the specific tool used to dump [[LSASS (Local Security Authority Subsystem Service)|LSASS]] memory in the [[The Hafnium Exchange Attack (ProxyLogon)|Hafnium/Exchange case study]] (`procdump64 -accepteula -ma lsass.exe C:\windows\temp\lsass`), feeding the resulting dump to [[Mimikatz]].

## General warning (from lecture)

Be particularly careful downloading any Windows tooling, Sysinternals included:

- Don't auto-execute downloaded batch/script files — open them in an editor first and read the commands.
- GitHub repos are fairly safe if actively updated and have a large "used by" count, but still give the contents a quick check, and be wary of forked/unofficial copies.

## See also

- [[LSASS (Local Security Authority Subsystem Service)]] · [[Mimikatz]] · [[SID, RID and GUID (Windows Identifiers)]]
- [[PowerShell]] · [[ILSpy (.NET Decompiler)]]
- Reading: [[Week 07 - Windows Inside]]
