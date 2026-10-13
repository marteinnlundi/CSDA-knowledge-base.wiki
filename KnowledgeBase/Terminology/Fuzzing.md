# Fuzzing

> [!NOTE]
> **TLDR**
> [Fuzzing](https://en.wikipedia.org/wiki/Fuzzing) feeds a program random or invalid inputs and watches for crashes. The idea is almost insultingly simple — generate input, run it, monitor for errors — and it's inefficient compared to understanding the code, but it is completely automatable, which is why an entire industry of tools (and now AI) has been built on top of it.

## Origins

Fuzzing traces back to 1988 (paper published 1990): Professor Barton Miller, University of Wisconsin, *"An Empirical Study of the Reliability of Unix Utilities."* It started as testing/vulnerability analysis and has stayed exactly that.

## Review: code testing concepts

- **White box** — source code is inspected manually; test suites and frameworks are built around it; increasingly pushed into AI-agent testing frameworks.
- **Black box** — done without source code; behaviour is tested, sometimes automated (mouse clickers and the like).
- **Support** — automatic code coverage measurement and input testing underpin both.

Fuzzing sits mostly on the black-box side, though [[Buffer Overflow (Stack Smashing)|coverage-guided]] tools blur the line by instrumenting the binary without needing full source.

## Sources of program failure

The lecture's list of where inputs — and therefore bugs — actually come from:

- Command Line Interface (CLI)
- Graphical User Interface (GUI)
- File input
- "Wire" — some form of network protocol input
- Input from sensors (cameras, microphones, temperature readings, etc.)
- Interaction with other programs/the operating system (memory protection)
- Interaction with network infrastructure (DNS, TCP/IP settings, etc.)
- Hardware failure (rare)
- CPU bugs (not rare enough — see [[Spectre and Speculative Execution Attacks]])

## Common types of input

- **Open** — names, numbers, free text.
- **Constrained** — times/dates, but with a lot of format variation.
- **Defined** — data communication protocols, which raises the question of whether they were *correctly* implemented.
- **Turing complete** — JavaScript, HTML; testing is limited by compute time rather than input space.
- **SQL** — defined, constrained, and potentially open all at once; SQL itself isn't Turing complete, but some of its derivatives are.

## Goals of fuzzing inputs

- **Find buffer overflows** — not necessarily the exploit itself. Fuzzing intelligently tries variants to find potential targets; the actual exploit still has to be hand-crafted. See [[Buffer Overflow (Stack Smashing)]].
- **Try alternative text/command inputs** — e.g. different variants of an HTML URL; [[Directory Brute-Forcing (dirb and gobuster)|dirb]] is a targeted example of exactly this idea.
- The whole approach assumes there is a well-understood, desired program behaviour to deviate from.

### Worked example: an HTML parser

```
Minimal:  <html></html>
Fuzzed:   <html>A</html>
          <html>AAAA</html>
          <html><></html>
          <html>AA/</>AA</html>
```

Which is really the same problem as sanitizing inputs against injection, just approached by brute force instead of by a grammar.

### Worked example: manually fuzzing a .doc viewer

1. Build a large corpus of `.doc` files (crawl the web, raid internal file servers).
2. Write a harness: pick a file, randomly change part of its contents, load it, see if the viewer crashes.
3. Inspecting a `.doc` file shows it has structured content — which is exactly what makes targeted mutation worthwhile over pure randomness.

## Developments over time (types of fuzzer)

| Type | Idea |
|---|---|
| **Dumb** | Completely random input. |
| **Replay** | Static, pre-defined input. |
| **Mutation-based** | Modify valid data samples to create test data; little structural knowledge needed, but checksummed inputs need pre-screening. |
| **Generation-based** | Build inputs from a model/grammar of the expected format, so inputs aren't instantly rejected — more setup effort, more efficient against structured/checksummed formats. |
| **Evolutionary / coverage-guided** | Use the program's own response (especially code coverage) as a fitness function to breed new inputs that reach new paths — the [[AFL and AFL++ (American Fuzzy Lop)|AFL]] model. |
| **A.I. fuzzing (deep learning)** | Neural fuzzing — use a neural network to learn where/how to mutate from past fuzzing runs. |

A fuzz target (harness) is the small wrapper that feeds the fuzzer's bytes into the code under test; the seed corpus is the starting set of valid inputs it mutates from. Coverage-guided fuzzers use **code coverage** — how much of the program the current input actually executes — as the signal that a mutation found something new.

## Risks of fuzzing

- Extremely I/O intensive, and can generate a lot of disk activity — this can shorten SSD lifespan, a real tradeoff against fuzzing speed. Run entirely in RAM where possible, and monitor disk activity on Linux with `iostat -d 3 -x -k`.
- Can corrupt other programs running on the same machine, since it's trying to randomly grab/overwrite memory. Best practice is a dedicated machine.

## AI and fuzzing

A 2019 survey (Saavedra et al., Sandia) frames fuzzing as a loop — generate inputs → select which to run → monitor → evaluate — and finds most ML work has gone into the *generation* step: genetic algorithms (as in AFL) mutate seeds guided by a fitness function, usually code coverage, while neural nets (LSTM, seq2seq) predict which bytes to mutate or learn an input's grammar outright. Very little ML work targets input *selection*; some targets symbolic execution and crash triage. Barriers are consistent across the field: training data is scarce, models don't transfer between programs, training is slow, and the results are hard to interpret.

Microsoft's 2017 neural fuzzing of its Edge browser is the concrete example: built on top of AFL, an LSTM-driven mutator improved code coverage by about 10% and found more crashes even in runs with *less* coverage than the baseline.

Google has since pushed this further with LLMs under its SAIF framework — auto-writing project-specific fuzz targets at scale, and eventually auto-generating candidate fixes. See [[OSS-Fuzz and ClusterFuzz]] for the numbers.

## See also

- [[Buffer Overflow (Stack Smashing)]] · [[Stack Canaries]]
- [[AFL and AFL++ (American Fuzzy Lop)]] · [[OSS-Fuzz and ClusterFuzz]] · [[Web Fuzzers (ffuf and wfuzz)]] · [[Protocol Fuzzers (Spike, Fuzzowski and Autodafe)]] · [[Embedded Fuzzing (Renode and Zephyr)]]
- [[Adversarial Machine Learning]] · [[Directory Brute-Forcing (dirb and gobuster)]] · [[Spectre and Speculative Execution Attacks]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
