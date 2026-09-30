# PowerShell

Windows' scripting shell and command-line environment — the rough equivalent of `bash`, but object-oriented (cmdlets pass structured .NET objects down a pipeline, not text) and with direct, deep access to the OS and [[Active Directory]]. Hugely powerful for administration, and just as powerful for an attacker who's landed on a Windows box.

## Everyday cmdlets

```powershell
Get-Command                          # list available cmdlets
Get-Acl -Path "C:\Pets\Dog.txt"       # read an ACL (Linux: cat via getfacl)
Set-Acl -Path "C:\Pets\Dog.txt" -AclObject $NewAcl   # write an ACL (Linux: chown/setfacl)
Find-Module -Name PowerShellGet | Install-Module     # find + install a module (PowerShellGet)
Install-Module -Name PowerShellGet                   # install a module directly
```

## Active Directory reconnaissance cmdlets

Once a machine is domain-joined, these are the everyday recon commands for mapping the domain — the enumeration step in [[Windows Privilege Escalation]]'s attack chain:

```powershell
Get-Host        # PowerShell version
Get-ADForest    # forest details
Get-ADDomain    # domain details
Get-ADUser      # local Active Directory user details
```

## Offensive PowerShell frameworks

PowerShell's scripting power made it the backbone of an entire post-exploitation tooling ecosystem:

| Framework | Role |
|---|---|
| [Empire](https://github.com/BC-SECURITY/Empire) | Post-exploitation C2 framework built on PowerShell and Python 3 |
| Starkiller | GUI front-end for Empire |
| Nishang | Offensive PowerShell scripts, including reverse shells |
| PowerCat | Netcat re-implemented in PowerShell (see [[netcat]]) |

The [[The Hafnium Exchange Attack (ProxyLogon)|Hafnium/Exchange case study]] uses exactly this combination: a Nishang `Invoke-PowerShellTcpOneLine` reverse shell, and PowerCat downloaded live from GitHub via `IEX (New-Object Net.Webclient).DownloadString(...)`.

## Logging and defence

By default, none of this is logged — which is why [[AppLocker and Group Policy (gpedit.msc)|Group Policy's PowerShell logging settings]] (Module Logging, Script Block Logging, Transcription) exist specifically to make PowerShell activity visible after the fact.

## See also

- [[AppLocker and Group Policy (gpedit.msc)]] · [[Windows Defender and AMSI (Antimalware Scan Interface)]]
- [[Active Directory]] · [[Windows Privilege Escalation]] · [[netcat]]
- Reading: [[Week 07 - Windows Inside]]
