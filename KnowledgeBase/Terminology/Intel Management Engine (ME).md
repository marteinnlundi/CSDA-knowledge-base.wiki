# Intel Management Engine (ME)

> [!NOTE]
> **TLDR**
> The [Intel Management Engine](https://en.wikipedia.org/wiki/Intel_Management_Engine) is a coprocessor and mini-OS built into most Intel chipsets for out-of-band remote management. It runs **independently of the main CPU and OS**, with deep, persistent access — in short, "a computer inside your computer" that you don't control. Variants: CSME, Intel TXE.

## Why it's a security concern

Because the ME runs below and independently of the operating system, it's a form of [[Attack Surface|attack surface]] that ordinary OS-level defences can't see or patch. If it's compromised, the compromise survives things that would normally clear an infection — reinstalling the OS, wiping the disk — because none of that touches the ME's own firmware.

## Real-world use

- **[[God Mode Unlocked - A Hardware Backdoor in the VIA C3]]** demonstrated that a hidden, undocumented hardware privilege-escalation path is not just theoretical — a real one existed in a shipping x86 CPU line, jumping straight to ring-0 once unlocked.
- **[[Conti Ransomware and Intel ME Firmware Implants]]** — leaked chat logs from the Conti ransomware gang show a real proof-of-concept for attacking Intel ME specifically to rewrite UEFI firmware and run code in [System Management Mode](https://en.wikipedia.org/wiki/System_Management_Mode), for the same reason: persistence that survives a wipe. Most machines remain unpatched for known ME CVEs, and this class of attack — once assumed to be nation-state-only — is moving into criminal use.

## See also

- [[Hardware Backdoors and Firmware Implants]]
- [[Windows Privilege Escalation]] · [[Linux Privilege Escalation]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
