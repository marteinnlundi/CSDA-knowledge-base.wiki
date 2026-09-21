# Hardware Backdoors and Firmware Implants

> [!NOTE]
> **TLDR**
> Two related but distinct threats sit below the operating system entirely: a **hardware backdoor** built into the silicon itself, and a **firmware implant** that uses always-on management hardware to persist through reinstalls. Neither is stopped by anything running inside the OS, because neither runs inside the OS.

## Hardware backdoors

A hardware backdoor is an undocumented capability built directly into a chip — not a software bug, a deliberate (or at least undocumented) design feature. See [[God Mode Unlocked - A Hardware Backdoor in the VIA C3]] for a demonstrated, real example: an undocumented second processor core in a specific x86 line that, once unlocked, jumps straight to ring-0 (kernel) privilege for any user. This matters because it sits below every privilege-ring protection the OS relies on — [[DAC, MAC and RBAC|access control models]], [[Reference Monitor|reference monitors]], everything — none of it can defend against a backdoor in the CPU itself.

## Firmware implants

The [[Intel Management Engine (ME)]] is a coprocessor and mini-OS baked into most Intel chipsets, running independently of the main CPU/OS for out-of-band management — deep, privileged access the machine's actual owner doesn't control. See [[Conti Ransomware and Intel ME Firmware Implants]] for a real, criminal (not just nation-state) use of this: a proof-of-concept that attacks the ME to rewrite UEFI firmware and execute code in System Management Mode.

What makes firmware implants especially dangerous:

- They **survive OS reinstalls and full disk wipes** — the implant lives in firmware, not on the drive.
- They **dodge endpoint security** — antivirus and EDR tools run inside the OS; firmware implants run below it.
- **Most machines remain unpatched** for known ME CVEs, since firmware updates are far less routine than OS patches.

## Why this class of attack matters

Firmware and hardware attacks were, until recently, considered nation-state-only — too expensive and specialised for ordinary criminal groups. The Conti case shows that assumption breaking down: this class of persistence is moving into the criminal ecosystem.

## Defences

- Keep firmware/BIOS and ME updates current — treat them as part of the patch cycle, not a one-time setup step.
- Where feasible, disable or restrict ME network access (some vendors expose ME configuration options).
- Assume a sufficiently resourced attacker can persist below the OS — design incident response to include firmware verification, not just OS reimaging.

## See also

- [[Intel Management Engine (ME)]] · [[Reference Monitor]] · [[Quis Custodiet Ipsos Custodes]]
- Case studies: [[God Mode Unlocked - A Hardware Backdoor in the VIA C3]] · [[Conti Ransomware and Intel ME Firmware Implants]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
