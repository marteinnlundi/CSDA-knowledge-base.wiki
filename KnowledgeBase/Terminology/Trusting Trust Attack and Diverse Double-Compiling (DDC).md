# Trusting Trust Attack and Diverse Double-Compiling (DDC)

> [!NOTE]
> **TLDR**
> Ken Thompson's **Trusting Trust attack**: a compiler binary rigged to (a) inject a backdoor whenever it compiles a specific target like `login.c`, and (b) re-inject that same rigging whenever it compiles a *new* compiler — so the backdoor survives and propagates even though nothing malicious is visible anywhere in source. You cannot catch it by reading source code. David Wheeler's **Diverse Double-Compiling (DDC)** is the defence: recompile the suspect compiler's source with a second, independent, trusted compiler, use *that* result to compile the source again, and check the final binary is bit-for-bit identical to the original. A match proves the binary faithfully matches its source; a mismatch flags tampering (or a compiler bug).

## The attack

From Thompson's *"[Reflections on Trusting Trust](https://dl.acm.org/doi/10.1145/358198.358210)"* (1984 Turing Award lecture), as the lecture diagrams it:

```
            Corrupted Compiler Binary
                       |
        +--------------+--------------+
        |                             |
  If compiling "login.c":      If compiling "compiler...":
  Inject Unix Backdoor          Inject Subversive Bug
  (Accept bypass password)      (Re-corrupt new binary)
```

The trick: the malicious logic lives only in the *compiler binary*, not its source. Recompiling the compiler from clean source, using the corrupted binary, silently re-inserts the same corruption into the freshly built binary — it propagates forward through every generation of the toolchain, indefinitely, with the source tree staying perfectly clean. Reading the source — any amount of code review — cannot catch it, because there is nothing to find there.

## The defence: Diverse Double-Compiling (DDC)

David A. Wheeler's **2010 [arXiv:1004.5548](https://arxiv.org/abs/1004.5548)** paper, *"Countering Trusting Trust through Diverse Double-Compiling."* The method:

1. Take the suspect compiler's **source code**.
2. Compile it using a **second, independent (trusted) compiler**.
3. Use *that* resulting binary to compile the suspect compiler's source **again**.
4. Compare the final binary, bit-for-bit, against the original suspect binary.

An exact match proves the original binary is a faithful compilation of its claimed source — the suspect compiler cannot have been secretly carrying extra logic that isn't in that source, because an independently-built compiler, given the same source, produced the identical result. A mismatch flags either tampering or a (non-malicious) compiler/build-reproducibility bug. Crucially, DDC needs no access to the corrupted compiler's internals and makes no assumption about how the backdoor is implemented — it only checks the end-to-end claim "this binary matches this source."

## Why it's in an AI lecture

The slides draw the connection directly: **what if the training data is poisoned the same way** — an LLM behaving normally on almost all inputs but re-inserting attacker-chosen behaviour (a backdoor, a bias) whenever a specific trigger appears, exactly as the corrupted compiler behaves normally except when it sees `login.c` or another compiler's source? You cannot catch that by reading the model's weights any more than you could catch Thompson's compiler by reading its source. The open, unresolved "meta training question" the lecture poses: is there a DDC-equivalent for models — some way to independently re-derive a model from data and confirm it matches, without already trusting the training pipeline that produced it?

## See also

- [[Adversarial Machine Learning]] — the ML-attack-surface vocabulary (poisoning, backdoors, evasion) this question feeds into.
- [[Artificial Intelligence, Machine Learning and Deep Learning (AI-ML-DL)]] — training data corpora, the thing that would need to be poisoned.
- Reading: [[Week 11 - AI Will Save Us]]
