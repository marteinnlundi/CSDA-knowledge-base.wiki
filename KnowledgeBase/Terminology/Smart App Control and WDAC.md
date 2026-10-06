# Smart App Control and WDAC

> [!NOTE]
> **TLDR**
> [Smart App Control](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003) (Windows 11 and Server 2025) blocks applications and scripts from running unless Microsoft's cloud service judges them safe, or they are signed by a certificate authority in the Trusted Root Program. It is built on **WDAC** (Windows Defender Application Control) policy. Default is to block. There is no user override. And if you turn it off, you cannot turn it back on without reinstalling Windows.

## What it does

- Introduced with Windows 11 and Server 2025; the stated goal is blocking unsafe applications from running.
- Used to restrict applications and lock down Windows systems generally.
- Also claims to harden against kernel memory attacks and to provide memory integrity.
- Provides default protections and can be customised.
- Targeted specifically at malware — both binaries and PowerShell scripts.
- Notably: it **prevents toolz being downloaded to [[Windows Privilege Escalation|Kerberoast]] locally**, which is the lecture's practical reason for caring.

## How the decision is made

The evaluation is performed by Microsoft — an "intelligent cloud-powered security service." The enforcement chain runs `CI.dll` (eligible image → signature check and image hash → WDAC policy matching → external authorization) through the `Cryptcatsvc` service into Microsoft Defender Antivirus, which maps and scans the file in memory and talks to Microsoft's SpyNet cloud before a decision comes back.

## The catches

- **Requires an internet connection** — a real problem for air-gapped systems.
- **Signature-based**, with everything that implies: see [[Signature vs Anomaly Detection]]. Novel or AI-generated code has no signature to match — compare [[AI-Coded Malware - Vibe Coding Against Active Directory]].
- **No user control.** By default, anything unsigned and unknown is blocked.
- **One-way switch.** Turned off, it cannot be re-enabled; Windows has to be reinstalled.
- Does not appear to interfere with `git clone` itself — so source that is compiled locally is a gap in the model.

## See also

- [[Windows Defender and AMSI (Antimalware Scan Interface)]] · [[AppLocker and Group Policy (gpedit.msc)]] · [[Signature vs Anomaly Detection]]
- [[Windows Privilege Escalation]] · [[PowerShell]] · [[Login Screen Bypass (Sticky Keys and utilman.exe)]]
- [[Defence in Depth]]
- Reading: [[Week 08 - Identity and Access Management]]
