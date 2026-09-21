# God Mode Unlocked - A Hardware Backdoor in the VIA C3

> [!NOTE]
> **TLDR**
> Christopher Domas's Black Hat / DEF CON 2018 talk demonstrated a **real, undocumented hardware backdoor** in a shipping x86 CPU line — not a theoretical risk, a working one.

## What happened

Domas found an undocumented second processor core hidden inside chips in the **VIA C3** x86 line. Once "unlocked" through an undocumented sequence, that hidden core allows any ordinary user-level process to **jump straight to ring-0 (kernel) privilege** — bypassing every privilege-ring protection the operating system relies on, instantly and completely.

The talk deliberately frames this against the standard CPU privilege-ring model, and against other deep, low-level execution modes like [System Management Mode](https://en.wikipedia.org/wiki/System_Management_Mode) — the same territory firmware implants like the ones in [[Conti Ransomware and Intel ME Firmware Implants]] try to reach through software/firmware means. Domas's demonstration shows the same destination (privileged execution below the OS) reached directly through silicon.

## Why it matters

This talk is used in the course as **proof of concept, not speculation**: manufacturer-level hardware backdoors are not a hypothetical threat model, they've been found and demonstrated. It's the clearest illustration of a point the course returns to repeatedly — every access-control model, every [[Reference Monitor|reference monitor]], every layer of OS-level defence assumes the hardware underneath it is trustworthy. When that assumption breaks, nothing built on top of it can be trusted either.

## See also

- [[Hardware Backdoors and Firmware Implants]] · [[Intel Management Engine (ME)]] · [[Quis Custodiet Ipsos Custodes]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
- [Watch on YouTube](https://www.youtube.com/watch?v=GQE3a8WLeds) · [Slides (Black Hat, PDF)](https://i.blackhat.com/us-18/Thu-August-9/us-18-Domas-God-Mode-Unlocked-Hardware-Backdoors-In-x86-CPUs.pdf)
