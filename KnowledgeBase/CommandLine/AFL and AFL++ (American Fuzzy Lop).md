# AFL and AFL++ (American Fuzzy Lop)

The benchmark coverage-guided [[Fuzzing|fuzzer]], and the base most later mutation-based tools build on top of. Named, deliberately, after the rabbit breed — the lecture's own references section closes on a picture of the actual animal.

## How it works

AFL provides a GCC/Clang wrapper that injects instrumentation into the target during compilation, so it can see which code paths each input reaches and use that coverage as a fitness function to breed new, more interesting inputs — the evolutionary fuzzing model. Where source isn't available, it falls back to a black-box QEMU mode. Core dumps add further detail on program state at the point of a crash:

```bash
echo core > /proc/sys/kernel/core_pattern
```

**AFL++** is the faster, actively-maintained community fork, and the default choice for new projects.

## What's built on it

- **Microsoft's 2017 neural fuzzing of Edge** — an LSTM-driven mutator layered on top of AFL, giving roughly 10% more code coverage and finding more crashes even in runs with less coverage than plain AFL.
- **[[OSS-Fuzz and ClusterFuzz]]** — Google's continuous fuzzing service runs AFL (alongside libFuzzer and honggfuzz) against thousands of open-source projects.
- **[[Embedded Fuzzing (Renode and Zephyr)|Renode]]** — feeds AFL++ a coverage map from simulated embedded hardware, so firmware can be fuzzed without a physical device.
- **LibAFL** — a modular, Rust-based reimplementation of the AFL approach for building custom fuzzers.

## See also

- [[Fuzzing]] · [[Buffer Overflow (Stack Smashing)]] · [[Stack Canaries]]
- [[OSS-Fuzz and ClusterFuzz]] · [[Embedded Fuzzing (Renode and Zephyr)]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
- [AFL++ on GitHub](https://github.com/AFLplusplus/AFLplusplus)
