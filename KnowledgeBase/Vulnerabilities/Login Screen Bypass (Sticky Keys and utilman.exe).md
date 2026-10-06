# Login Screen Bypass (Sticky Keys and utilman.exe)

> [!NOTE]
> **TLDR**
> With boot or disk access to a Windows machine, replace an accessibility binary with `cmd.exe` and the login screen will hand you a **SYSTEM** shell on request. The Windows equivalent of booting Linux into single-user mode: it gives full access to the local machine, but no domain-user privileges.

## The attack

Two interchangeable variants, differing only in which binary gets swapped:

| Trigger | Binary | How it is invoked |
|---|---|---|
| Press Shift five times | `sethc.exe` (Sticky Keys) | At the login screen |
| Windows key + U | `utilman.exe` (Accessibility options) | At the login screen |

Steps:

1. Boot into Windows Startup Repair Mode, or boot from a disk.
2. Open a command prompt from the recovery environment.
3. Copy `cmd.exe` over `sethc.exe` (or over `utilman.exe`).
4. Reboot normally, and trigger the accessibility shortcut at the login screen.

The shell that opens runs with **System privileges**, before any user has authenticated.

## What it gives you

Local machine access only — no privileged *user* access, and nothing in [[Active Directory]] by itself. But local SYSTEM is enough to manufacture the rest:

```
net user                                      :: list local users
net user John <new password>                  :: change a local user's password
net user newguy pass /add                     :: create an account
net localgroup Administrators newguy /add     :: make it a local administrator
```

And, per the lecture's "while you're there" slide, enough to establish persistence: install a copy of [[netcat|nc]] and run it on boot from the registry. The example given opens port 443 — at which point the only remaining defence is network monitoring, because the host-level controls have already been bypassed. See [[Advanced Persistent Threat (APT)]] for why that matters, and [[Reverse Shell]] for the mechanism.

## Defences (Windows 10 and later)

- **Windows firewall** prevents running `cmd.exe` without an account password.
- **BIOS password** — prevent booting from external media at all.
- **Encrypt the disk** — the real fix, since it defeats offline file replacement. May cause performance issues on low-power machines.
- **Disable the shortcuts in the registry.**
- **Remove the executables from the drive.**

All five are physical-access countermeasures, which is why [[Secure Administrative Hosts (Privileged Access Workstations)|Microsoft's AD guidance]] puts physical security for administrative hosts on the same footing as system and network security.

## Getting in, in context

The lecture pairs this with an "Aside: getting in" — it is *hard-ish* to get the initial foothold in a well set-up system, which is why dark markets specialise in selling footholds, or selling attacks priced by the level of entry already achieved. The ordinary routes remain approximately **70% successful email phishing**, and out-of-date software.

## See also

- [[Windows Privilege Escalation]] · [[Linux Privilege Escalation]] · [[Advanced Persistent Threat (APT)]] · [[Reverse Shell]]
- [[Secure Administrative Hosts (Privileged Access Workstations)]] · [[Smart App Control and WDAC]] · [[netcat]]
- [[The Burglar for Hire - Physical Penetration Testing]] · [[Defence in Depth]]
- Reading: [[Week 08 - Identity and Access Management]]
