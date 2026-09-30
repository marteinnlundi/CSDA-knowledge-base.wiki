# AppLocker and Group Policy (gpedit.msc)

> [!NOTE]
> **TLDR**
> **AppLocker** is Windows' allow/deny policy engine for which applications and scripts may run — configured through **Group Policy**, edited locally via `gpedit.msc`. Both are enterprise-edition features: a small organisation running Windows Home or a non-enterprise license may not have access to either without paying for it.

## AppLocker

AppLocker lets an administrator define which applications, scripts, and installers are permitted to execute on a machine — a practical, centrally-managed version of the [[Zero Trust Architecture (Zero Trust Computing)|whitelist-over-blacklist]] principle applied to "what's allowed to run here." It ships only with **enterprise-level editions** of Windows.

## Group Policy / gpedit.msc

[Group Policy](https://en.wikipedia.org/wiki/Group_Policy) is how AppLocker rules (and much else — see [[Active Directory Forests, Trees and OUs]]) actually reach a machine. Locally, it's edited through the **Local Group Policy Editor** (`gpedit.msc`). Relevant settings for this course's material live under *Windows Components → Windows PowerShell*:

- Turn on Module Logging
- Turn on PowerShell Script Block Logging
- Turn on Script Execution
- Turn on PowerShell Transcription

`gpedit.msc` is **not installed on Windows 10/11 Home** by default. Lecture's explicit warning: be careful following random "recipes" found online to add it to a Home edition — that's exactly the kind of unverified script execution the rest of this section is trying to prevent.

## Why it matters

This is the practical, host-level lever behind most of the course's Windows defences: PowerShell logging (which is what would actually catch a [[Mimikatz]] or [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)|Sysinternals]] run in a log), and application allow-listing (which is what would block an unapproved tool from running at all).

## See also

- [[Windows Defender and AMSI (Antimalware Scan Interface)]] · [[Active Directory Forests, Trees and OUs]]
- [[PowerShell]]
- Reading: [[Week 07 - Windows Inside]]
