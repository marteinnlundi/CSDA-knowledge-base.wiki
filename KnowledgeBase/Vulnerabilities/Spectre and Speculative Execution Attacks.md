# Spectre and Speculative Execution Attacks

> [!NOTE]
> **TLDR**
> [Spectre](https://en.wikipedia.org/wiki/Spectre_(security_vulnerability)) isn't a bug you patch away — it's argued to be a fundamental consequence of how modern CPUs get their speed. Untrusted code (JavaScript in a browser, for example) can read memory it should never be able to touch, just by measuring *how long things take*.

> [!NOTE]
> **Source note**
> This page draws entirely on the assigned reading (McIlroy et al., Google, 2019) — the lecture's own Spectre slide was image-only with no extractable text, so there's no lecture-specific framing to add beyond what's below.

## How it works, at a high level

CPUs speculate: to stay fast, they guess which branch a program will take and start executing it *before* they know for certain, rolling back if the guess was wrong. That rollback erases the architectural effects (registers, memory writes) — but not everything. It leaves microarchitectural traces, particularly in the CPU cache, which speculative execution touches even for a "wrong" guess that later gets discarded.

An attacker can build what the paper calls a **"universal read gadget"**: code that speculatively reads a byte of memory it shouldn't have access to, uses that byte's value to influence *which* cache line gets touched next, and then measures — via careful timing — which cache line was touched. The timing difference between a cached and uncached access leaks the byte, one bit at a time, even though the speculative read itself was architecturally "undone."

## Why it matters for browsers specifically

JavaScript running in a browser tab is, by design, untrusted code executing in a shared process/address space. Spectre-class attacks mean that even with a well-designed sandbox, timing side-channels can let that JavaScript read memory belonging to *other* origins sharing the same process — defeating the [[Same-Origin Policy]] at the hardware level, not the software level.

## Why patching isn't the fix

The paper's central argument: software mitigations (constant-time coding, fencing instructions, disabling high-resolution timers) are **incomplete and costly** — they slow the CPU down precisely by defeating the optimisation that Spectre exploits, and can't cover every gadget. Instead of trying to patch every possible speculative-execution leak, Chrome/V8 moved to **process (site) isolation**: put different origins in genuinely separate OS processes, so even a successful Spectre read only exposes memory belonging to the *same* site, not everything else open in the browser.

## See also

- [[Same-Origin Policy]] · [[Intel Management Engine (ME)]] · [[Hardware Backdoors and Firmware Implants]]
- Reading: [[Week 04 - The Wild Wide Web]]
