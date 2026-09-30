# Mimikatz

[Mimikatz](https://github.com/gentilkiwi/mimikatz) is Benjamin Delpy's tool for extracting plaintext passwords, hashes, PINs, and [[Kerberos]] tickets directly from Windows memory. Delpy originally built it to learn C and experiment with Windows security — it's since become the de facto standard tool for Windows credential theft.

## What it does

- **`sekurlsa::logonpasswords`** — dumps credentials for every active logon session out of [[LSASS (Local Security Authority Subsystem Service)|LSASS]] memory: usernames, domains, SIDs, and (where recoverable) NTLM hashes or plaintext passwords.
- **`privilege::debug`** — elevates Mimikatz's own privilege level so it can actually read LSASS memory.
- **Pass-the-hash / pass-the-ticket** — reuses a captured hash or ticket directly, without ever cracking it.
- **Golden ticket** — forges a domain-wide Kerberos Ticket Granting Ticket using a stolen `krbtgt` account hash, granting access to anything in the domain.

## Where it fits in an attack chain

Mimikatz almost never runs standalone — it's the tool that turns an LSASS memory dump (from [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)|Procdump]] or Task Manager) or a cracked Kerberos service ticket ([[Windows Privilege Escalation|Kerberoasting]]) into directly usable credentials. It's the credential-extraction step in the [[The Hafnium Exchange Attack (ProxyLogon)|Hafnium/Exchange case study]]'s post-exploitation chain, run against a Procdump'd LSASS dump.

## Defences

- Credential Guard isolates LSASS secrets so a straightforward memory dump doesn't yield usable plaintext.
- Restrict who can dump or debug `lsass.exe` (see [[LSASS (Local Security Authority Subsystem Service)]]).
- [[AppLocker and Group Policy (gpedit.msc)|PowerShell/script logging]] to catch the invocation itself.

## See also

- [[LSASS (Local Security Authority Subsystem Service)]] · [[Windows Privilege Escalation]] · [[Kerberos]]
- [[SAM (Security Account Manager)]] · [[The Hafnium Exchange Attack (ProxyLogon)]]
- Reading: [[Week 07 - Windows Inside]]
