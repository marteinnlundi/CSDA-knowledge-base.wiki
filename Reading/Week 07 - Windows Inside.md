# Week 07 — Windows Inside

> [!NOTE]
> **TLDR**
> - [[Zero Trust Architecture (Zero Trust Computing)|Zero trust]] replaces "firewall as perimeter" with "verify everything, always" — but that just relocates the [[Quis Custodiet Ipsos Custodes|who-watches-the-watchmen]] problem rather than solving it, and this week's tools section is really about answering "do you know what's running on your own computer?"
> - Deep dive into [[Active Directory]]: every object gets a [[SID, RID and GUID (Windows Identifiers)|SID/GUID]], forests are security boundaries, and the [[Windows Privilege Escalation|attack "kill chain"]] runs from external recon through local privilege escalation to Domain Admin.
> - [[Kerberos]], properly: a Key Distribution Centre (Authentication Server + Ticket Granting Server), symmetric keys throughout — and its headline weakness, **[[Windows Privilege Escalation|Kerberoasting]]**, which needs nothing more than any valid domain account.
> - The lecture's own case study, **[[The Hafnium Exchange Attack (ProxyLogon)]]**, chains four Exchange CVEs into full compromise — web shells, [[LSASS (Local Security Authority Subsystem Service)|LSASS]] dumping with [[Mimikatz]], and a forged admin token — a real, dated version of every technique covered this week.

## Lecture — Windows Inside (Jacky Mallett, 29 Sep 2026)

Six sections, roughly in this order:

1. **The story so far: defence** — [[Zero Trust Architecture (Zero Trust Computing)|zero trust computing]] ("never trust, always verify," NIST SP 800-207) as the modern replacement for perimeter-only defence, framed against real examples: an [[Advanced Persistent Threat (APT)|APT]] living inside GoDaddy for ~3 years, and [[Remote Access Trojan (RAT)|RATs]] masquerading as legitimate software.
2. **Tools — so many toolz** — a general warning about downloading Windows tooling, then a tour of [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)|Sysinternals]] (Task Manager, TCPview, PsTools), [[ILSpy (.NET Decompiler)|ILSpy]], and [[PowerShell]] (`Get-Acl`/`Set-Acl`, module installation), ending on host-level defences: [[AppLocker and Group Policy (gpedit.msc)|AppLocker and gpedit.msc]], and [[Windows Defender and AMSI (Antimalware Scan Interface)|Windows Defender and AMSI]].
3. **Windows Access Control** — from Windows NT's 16-right Access Control Entry model to Windows 2000's richer ACE (type, inheritance, access mask, object type) and the introduction of the [[SID, RID and GUID (Windows Identifiers)|GUID]].
4. **Windows Active Directory** — structure (domain → tree → forest), the [[SAM (Security Account Manager)|SAM]], [[Active Directory Federation Services (ADFS)|ADFS]], forests as security boundaries, finding AD servers via DNS (`nslookup -type=srv _ldap._tcp.<domain>`), [[SPN (Service Principal Name)|SPN scanning]], and the **AD "kill chain"** — see [[Windows Privilege Escalation]] for the full attacker-side walkthrough.
5. **Kerberos** — the KDC/AS/TGS architecture, then **Kerberoasting** step by step, its design weaknesses, and current defences (RC4 deprecated in 2026, long auto-rotated passwords, honey accounts).
6. **Case study: Microsoft Exchange, Hafnium Attack** — the full ProxyLogon chain from CVE to stolen mailboxes; see [[The Hafnium Exchange Attack (ProxyLogon)]] for the complete writeup.

## More than anybody should want to know about GUIDs vs UUIDs — Stack Overflow

Consensus from the thread: a GUID and a UUID are essentially the same 128-bit identifier. UUID is the vendor-neutral standard (RFC 4122); GUID is Microsoft's name and implementation. They're interchangeable in practice, with one historical wrinkle: some Microsoft GUIDs store parts of the value in different byte order. See [[SID, RID and GUID (Windows Identifiers)]] for how Windows/AD actually uses this.

- **Why it matters:** clarifies the identifier model behind every object [[Active Directory]] manages.
- [Read the thread](https://stackoverflow.com/questions/246930/is-there-any-difference-between-a-guid-and-a-uuid)

## NotPetya: A Columbia University Case Study — SIPA (Columbia)

The June 2017 NotPetya attack: Russian GRU malware disguised as ransomware but built purely to destroy data, spread via a poisoned M.E.Doc software update and wormed through networks with EternalBlue plus Mimikatz credential theft. Full writeup: [[NotPetya (2017)]].

- **Why it matters:** the worst-case version of a Windows worm using SMB exploitation plus credential theft — and the cost of skipping segmentation and real backups.
- [Read the case study (PDF)](https://www.sipa.columbia.edu/sites/default/files/2022-11/NotPetya%20Final.pdf)

## Microsoft's Guidance to Help Mitigate Kerberoasting — Microsoft Security Blog, Oct 2024

Kerberoasting explained: an attacker with any AD account requests Kerberos service tickets for accounts with a [[SPN (Service Principal Name)|Service Principal Name]], then cracks the ticket offline to recover the service account's password — especially easy against weak, unsalted RC4-protected passwords. Mitigations: Group/Delegated Managed Service Accounts with 120-character auto-rotated passwords, enforcing AES over RC4, 14+ character random passwords, and removing unneeded SPNs. See [[Windows Privilege Escalation]] for the full step-by-step attack.

- **Why it matters:** the headline Active Directory credential attack, and current defences against it.
- [Read the post](https://www.microsoft.com/en-us/security/blog/2024/10/11/microsofts-guidance-to-help-mitigate-kerberoasting/)

## 2021 Hafnium Attack on Microsoft Exchange — Picus Security

The lecture's own case study, in full: the March 2021 ProxyLogon chain (CVE-2021-26855, -26857, -26858, -27065) drops web shells, dumps [[LSASS (Local Security Authority Subsystem Service)|LSASS]] with Procdump, steals `NTDS.DIT`, exfiltrates via 7-Zip, and moves laterally with PsExec. Complete breakdown: [[The Hafnium Exchange Attack (ProxyLogon)]].

- **Why it matters:** a real, dated kill chain from an unauthenticated exploit to full domain compromise.
- [Read the writeup](https://www.picussecurity.com/resource/blog/ttps-hafnium-microsoft-exchange-servers)

## amsi.fail — AMSI bypass obfuscator generator (Tool)

Generates obfuscated PowerShell that tampers with the loaded `amsi.dll` in memory so malicious scripts evade Windows' signature-based script scanning. See [[Windows Defender and AMSI (Antimalware Scan Interface)]].

- **Why it matters:** shows exactly how endpoint script-scanning gets evaded in practice.
- [amsi.fail](https://amsi.fail/)

## How to enable gpedit.msc on Windows 10/11 — Microsoft Q&A (Tool)

How-to for enabling the Local Group Policy Editor, not installed by default on Home editions. See [[AppLocker and Group Policy (gpedit.msc)]] — and the lecture's own warning about following random "recipes" to enable it.

- **Why it matters:** the lever for setting Windows security policy locally.
- [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/3842434/how-to-enable-the-gpedit-msc-on-windows-10-and-11)

## This week in cyber security

- **[Microsoft Copilot in Excel confidently returns 15 for "1+2+3"](https://social.coop/@eb/115328355039744280)** — a reminder that LLMs wired into precision tools can produce confidently wrong output at scale, without verification.
- **[[South Korean Data Centre Fire (858TB Lost, No Backup)]]** — a lithium-battery fire destroys South Korea's NIRS data centre; 858TB of civil-servant files ("G-Drive") are lost for good because they were judged "too large to back up."

## Quick terms this week

| Term | Definition |
|---|---|
| [Sysinternals Suite](https://learn.microsoft.com/en-us/sysinternals/) | Microsoft's advanced Windows diagnostic tools (AccessChk, Handle, PsExec, TCPview, and more). See [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)]]. |
| [ILSpy](https://github.com/icsharpcode/ILSpy) | Open-source .NET decompiler. See [[ILSpy (.NET Decompiler)]]. |
| [Mimikatz](https://github.com/gentilkiwi/mimikatz) | Extracts plaintext credentials, hashes, and Kerberos tickets from Windows memory. See [[Mimikatz]]. |
| [AMSI](https://learn.microsoft.com/en-us/windows/win32/amsi/antimalware-scan-interface-portal) | Windows interface letting apps like PowerShell submit script content for malware scanning before execution. See [[Windows Defender and AMSI (Antimalware Scan Interface)]]. |
| [Golden/Silver ticket](https://en.wikipedia.org/wiki/Golden_ticket_(Kerberos)) | Forged Kerberos tickets — a Golden Ticket (using the `krbtgt` hash) grants domain-wide access; a Silver Ticket forges a single service ticket. See [[Windows Privilege Escalation]]. |
| [Web shell](https://en.wikipedia.org/wiki/Web_shell) | A malicious script planted on a compromised server giving persistent remote command access. See [[The Hafnium Exchange Attack (ProxyLogon)]]. |

## See also

- **KnowledgeBase:** [[Active Directory]] · [[Kerberos]] · [[Windows Privilege Escalation]] · [[Zero Trust Architecture (Zero Trust Computing)]] · [[SID, RID and GUID (Windows Identifiers)]] · [[SPN (Service Principal Name)]] · [[LSASS (Local Security Authority Subsystem Service)]] · [[SAM (Security Account Manager)]] · [[Mimikatz]] · [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)]] · [[PowerShell]] · [[Windows Defender and AMSI (Antimalware Scan Interface)]] · [[AppLocker and Group Policy (gpedit.msc)]]
- **Previous week:** [[Week 06 - Defence in Depth]]
- **Next week:** [[Week 08 - Identity and Access Management]]
