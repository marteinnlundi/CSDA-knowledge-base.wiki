# Windows Event Log and Event Viewer

> [!NOTE]
> **TLDR**
> The [Windows Event Log](https://learn.microsoft.com/en-us/shows/inside/event-viewer) is Windows' built-in logging subsystem — Application, Security and System logs, plus per-service logs — read through **Event Viewer**. It is the raw material for [[Active Directory]] monitoring, host forensics, and anything a [[SIEM (Security Information and Event Management)|SIEM]] collects from a Windows estate.

## What is in it

Event Viewer organises logs into:

- **Custom Views** — including the built-in "Administrative Events" view, which aggregates critical/error/warning events from all logs.
- **Windows Logs** — Application, Security, Setup, System, Forwarded Events.
- **Applications and Services Logs** — per-component logs (Hardware Events, Internet Explorer, Key Management Service, Media Center, Microsoft, Microsoft Office Alerts, Windows PowerShell).
- **Subscriptions** — pulling events from other machines.

Events are classified Critical / Error / Warning / Information / Verbose, and **Create Custom View…** is the practical entry point: filter by time, level, log, source, Event ID, task category, keyword, user and computer, then save the filter as a reusable view.

## Why it is the monitoring starting point

Microsoft's AD guidance recommends monitoring AD for signs of attack using legacy audit categories/subcategories or, preferably, **Advanced Audit Policy** — all of which surface here. [[AppLocker and Group Policy (gpedit.msc)|PowerShell and script-block logging]] also land in the Windows PowerShell operational log, which is how [[PowerShell]]-based tradecraft gets caught after the fact.

## The caveats

The lecture's logging warning applies directly: most of what is here is developer or informational output, not audit data, and turning on *everything* produces volume nobody reads. Deciding what to log, how often it is checked, and what action an unexpected event triggers is the actual work — see [[SOC (Security Operations Centre)]] and [[Signature vs Anomaly Detection]].

An attacker with local SYSTEM can also clear or tamper with these logs, which is why endpoint-sourced logging is only trustworthy once it has been forwarded off the host — the same "intruders can hide by altering local endpoints" limitation that applies to [[SIEM (Security Information and Event Management)|SIEM]] generally.

## See also

- [[SIEM (Security Information and Event Management)]] · [[SOC (Security Operations Centre)]] · [[Signature vs Anomaly Detection]]
- [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)]] · [[PowerShell]] · [[AppLocker and Group Policy (gpedit.msc)]]
- [[Active Directory]] · [[How to Harden Active Directory (Baseline Checklist)]]
- Reading: [[Week 08 - Identity and Access Management]]
