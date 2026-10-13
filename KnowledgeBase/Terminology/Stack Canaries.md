# Stack Canaries

> [!NOTE]
> **TLDR**
> A [stack canary](https://en.wikipedia.org/wiki/Buffer_overflow_protection#Canaries) is a secret value the compiler plants between a function's local buffers and its saved return address. A [[Buffer Overflow (Stack Smashing)|buffer overflow]] big enough to reach the return address overwrites the canary first; the function checks it before returning and aborts on a mismatch. It raises the bar for exploitation — it does not remove the bug.

## How it works

The compiler inserts the canary value on the stack right before the saved return address, and inserts a check right before the function returns. A buffer overflow that's walking toward the return address has to walk over the canary to get there, corrupting it. The mismatch is caught at the function epilogue, and the program aborts rather than returning into attacker-controlled state.

## Enabling it

- `gcc -fstack-protector` and `-fstack-protector-all` — two flags because there's a performance cost to the check, so a developer can choose to protect only functions with obviously risky local buffers rather than everything.
- Enabled by default in Visual Studio since 2005.

## Defeating it (HackTricks)

Canaries raise the bar; they are not absolute:

- **Leak the value first** — a format-string bug or other info leak reveals the canary, which the attacker then includes verbatim in the overflow so the check still passes.
- **Brute-force it** — especially effective against forking servers, where a child process inherits the *same* canary value as its parent across repeated connection attempts, turning a one-in-billions guess into a byte-by-byte search.
- **Go around it entirely** — overwrite some other pointer or piece of adjacent data instead of the return address, bypassing the check because the canary itself was never touched.

## See also

- [[Buffer Overflow (Stack Smashing)]] · [[Fuzzing]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
- [HackTricks — Stack Canaries](https://hacktricks.wiki/en/binary-exploitation/common-binary-protections-and-bypasses/stack-canaries/index.html)
