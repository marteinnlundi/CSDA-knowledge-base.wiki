# Buffer Overflow (Stack Smashing)

> [!NOTE]
> **TLDR**
> A [buffer overflow](https://en.wikipedia.org/wiki/Buffer_overflow) writes past the bounds of a buffer and overwrites whatever memory sits next to it — classically the saved return address on the stack ("stack smashing") — redirecting execution to attacker-controlled code. It's the canonical target [[Fuzzing|fuzzing]] hunts for.

## How it happens

A function copies attacker-controlled data into a fixed-size local buffer without checking the length first. On the stack, that buffer sits in front of other frame data and, ultimately, the saved return address — so an overflow long enough doesn't just corrupt a variable, it can overwrite the address the function jumps back to when it returns, handing control to wherever the attacker pointed it.

## Why fuzzing finds these

Fuzzing isn't trying to craft the exploit itself. The goal is to intelligently try input variants — oversized strings, malformed structure, unexpected characters — and watch for a crash. A crash marks a *potential* target; turning that crash into an actual working exploit is a separate, manual step. [[Fuzzing]] walks through this with a fuzzed HTML parser and a manually-fuzzed `.doc` viewer, both hunting for exactly this kind of crash.

## Mitigations

- **[[Stack Canaries]]** — a compiler-inserted secret value that detects the overflow before the corrupted return address is ever used. Raises the bar; doesn't remove the bug.
- **Sanitizers** (AddressSanitizer, etc.) — compiler instrumentation that makes the overflow crash loudly and immediately during testing, rather than silently corrupting memory that might not misbehave until much later. See [[OSS-Fuzz and ClusterFuzz]].
- Memory-safe languages remove the class of bug entirely by construction, rather than detecting it after the fact.

## See also

- [[Stack Canaries]] · [[Fuzzing]] · [[AFL and AFL++ (American Fuzzy Lop)]] · [[OSS-Fuzz and ClusterFuzz]]
- [[Spectre and Speculative Execution Attacks]] · [[Windows Privilege Escalation]] · [[Linux Privilege Escalation]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
