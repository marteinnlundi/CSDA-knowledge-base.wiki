# Week 09 — Fuzzing and Other Animals

> [!NOTE]
> **TLDR**
> - The week opens on production, not fuzzing: software supply-chain risk (pip/npm/docker-style "sharing" with nobody checking the code — see [[NotPetya (2017)]]), staged deployment with canary groups, and the economics of testing (a good pen tester costs ~$100k, bug bounties are cheap-labour schemes with huge reported-issue backlogs). Then the lecture's own cold open: [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)|hundreds of French supermarket fridges hacked to 50°C overnight]].
> - [[Fuzzing]] itself: generate random inputs, feed them in, watch for crashes — a 1988 idea (Barton Miller) that's "simple, relatively inefficient, but more importantly, automatable." Goal isn't the exploit, it's finding the candidate [[Buffer Overflow (Stack Smashing)|buffer overflow]] worth hand-crafting into one.
> - Aside: [[Stack Canaries]] — a compiler-inserted tripwire for stack smashing, defeated by leaking or brute-forcing the value rather than ever being unbreakable.
> - Fuzzing's own evolution — dumb → replay → mutation → generation → evolutionary → neural/AI — plus the actual tools at each stage: [[AFL and AFL++ (American Fuzzy Lop)]], [[OSS-Fuzz and ClusterFuzz|OSS-Fuzz]], [[Web Fuzzers (ffuf and wfuzz)|ffuf]], [[Protocol Fuzzers (Spike, Fuzzowski and Autodafe)|Spike]], and now LLMs writing and fixing fuzz targets themselves.
> - [[Adversarial Machine Learning|Machine learning has its own attack surface]] (poisoning, evasion, a "bug" concept that routinely gets marked WONTFIX), and the lecture closes on [[SweynTooth (Bluetooth Low Energy Fuzzing Vulnerabilities)|fuzzing a wireless protocol stack]] — BLE — rather than a file format or a CLI.

## Lecture — Fuzzing and other Animals (Jacky Mallett, 13 Oct 2026)

Nine sections, roughly in this order:

1. **Where do we defend?** — a defence checklist running from design (GDPR: document from the start) through development (defensive/safe coding, memory-safe languages), the development environment ([[NotPetya (2017)|supply-chain checks]], care with external libraries), testing and verification, a support feedback loop, and finally the real world — the [[SOC (Security Operations Centre)|SOC]].
2. **Software Supply Chain** — `pip install`, `npm`, `docker`, `.NET`: convenient, vulnerable, and evolved organically once high-speed networks made a "sharing" model possible with no one checking the code. Three attack vectors: compromise the open-source repository itself, attack code signing, or attack the update process. This week's opener: [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)]].
3. **The Elephant in the Room: Production Environments** — updates should always be tested before production, staged deployment with a canary group going first, careful change records, and reducing system complexity wherever possible.
4. **The Mammoth in the Room: Testing** — a good penetration tester costs ~$100k in the US (perhaps a quarter of that in India, Vietnam, the Philippines), run at best quarterly; bug bounty programs are cheap labour dressed up as goodwill, with massive backlogs of outstanding reports; automated and AI-driven testing is used by larger companies but is yet to really reach small or medium ones — though it's starting to show promise.
5. **Fuzzing** — review of white-box vs black-box testing, [[Fuzzing|fuzzing's origin and basic idea]], review of buffer overflows, and the goals of fuzzing inputs. See [[Buffer Overflow (Stack Smashing)]].
6. **Aside: Stack Canaries** — see [[Stack Canaries]].
7. **Back to Fuzzing** — the fuzzed-HTML-parser example, sources of program failure, **[[Spectre and Speculative Execution Attacks]]** raised again as a CPU-bug example, common types of input, fuzzing's developments over time, the risks of fuzzing (I/O load, SSD lifespan, corrupting other programs), and a worked example of manually fuzzing a `.doc` viewer.
8. **Types and Tools** — mutation-based ([[Web Fuzzers (ffuf and wfuzz)|wfuzz]], [[AFL and AFL++ (American Fuzzy Lop)|AFL]], LibAFL), generation-based, evolutionary (Autodafe — see [[Protocol Fuzzers (Spike, Fuzzowski and Autodafe)]]), [[AFL and AFL++ (American Fuzzy Lop)|American Fuzzy Lop]] in depth, Microsoft's 2017 neural fuzzing of Edge, [[OSS-Fuzz and ClusterFuzz|Google's OSS-Fuzz]], and web fuzzing with [[Web Fuzzers (ffuf and wfuzz)|ffuf]].
9. **Machine Learning** — the ML attack surface, why testing a self-modifying model is hard, and adversarial images in the lab and in the real world. See [[Adversarial Machine Learning]].
10. **Network Attacks** — [[Protocol Fuzzers (Spike, Fuzzowski and Autodafe)|Spike]], the fuzzer-creation kit for C/C++ network applications, included with Kali.
11. **Bluetooth** — see [[SweynTooth (Bluetooth Low Energy Fuzzing Vulnerabilities)]].
12. **References** — closes, fittingly, on a picture of the actual American Fuzzy Lop rabbit.

## Fridges hit by Cyberattack — BBC News, 12–13 Oct 2026

The lecture's own cold open. Full writeup: [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)]].

- **Why it matters:** IoT/OT as a real, physical attack surface, and the week's bridge into why embedded firmware needs fuzzing too.
- [Read the article](https://www.bbc.com/news/articles/crq5nzxv9q4yo)

## A Review of Machine Learning Applications in Fuzzing — Saavedra et al., 2019 (Sandia)

Survey of where ML has actually been bolted onto fuzzing, framed as a loop: generate inputs → select which to run → monitor → evaluate. Most ML work sits in input generation/mutation — genetic algorithms (as in [[AFL and AFL++ (American Fuzzy Lop)|AFL]]) mutate seeds guided by a fitness function, usually code coverage, while neural nets (LSTM, seq2seq) predict which bytes to mutate or learn an input's grammar. Little ML work targets input selection; some targets symbolic execution and crash triage. Consistent barriers: scarce training data, no transfer between programs, long training times, poor interpretability. See [[Fuzzing]].

- **Why it matters:** maps how AI is — and isn't — actually improving automated vulnerability-finding.
- [Read the paper (PDF)](https://wcventure.github.io/FuzzingPaper/Paper/Arxiv19_Machine.pdf)

## Scaling Security with AI: from Detection to Solution — Google Security Blog, Jan 2024

Google's write-up of using LLMs across the security lifecycle under its SAIF framework. Detection: LLMs auto-write project-specific fuzz targets, expanded to 300+ OSS-Fuzz C/C++ projects, lifting line coverage up to 29% and finding new bugs in long-fuzzed projects (cJSON, libplist). Solution: an experimental pipeline prompts an LLM to generate fixes, tests them, and shortlists candidates for human review — resolving around 15% of targeted bugs. Released as open source (`oss-fuzz-gen`). See [[OSS-Fuzz and ClusterFuzz]].

- **Why it matters:** AI moving from finding bugs to fixing them.
- [Read the post](https://security.googleblog.com/2024/01/)

## Leveling Up Fuzzing: Finding More Vulnerabilities with AI — Google Security Blog, Nov 2024

Follow-up: LLMs now draft a fuzz target, fix their own compile and runtime errors, run it, and triage crashes (auto-patching still in progress). Improved coverage in 272 projects (+370,000 lines) and reported 26 new vulnerabilities — including **CVE-2024-9143** in OpenSSL, likely present for around 20 years and unlikely to be found by a human-written target. Works because new code indexing gives the LLM project context (definitions, cross-references, existing tests), reducing hallucination, and it iterates like a developer using compiler/runtime feedback. See [[OSS-Fuzz and ClusterFuzz]].

- **Why it matters:** concrete results of LLM-driven fuzzing at scale, not just a demo.
- [Read the post](https://security.googleblog.com/2024/11/leveling-up-fuzzing-finding-more.html)

## Getting Around Stack Canaries — HackTricks

How attackers defeat [[Stack Canaries|stack canaries]]: leak the value via a format-string or other info leak and include it in the overflow, brute-force it (especially effective against forking servers that keep the same canary across children), or overwrite some other pointer entirely to bypass the check without ever touching the canary.

- **Why it matters:** a core memory-corruption mitigation, and a clear look at its actual limits.
- [Read the reference](https://hacktricks.wiki/en/binary-exploitation/common-binary-protections-and-bypasses/stack-canaries/index.html)

## Fuzzing Zephyr with AFL and Renode — Antmicro, 2023

How to fuzz embedded/IoT firmware: [[AFL and AFL++ (American Fuzzy Lop)|AFL++]] is the coverage-guided fuzzer, [[Embedded Fuzzing (Renode and Zephyr)|Renode]] simulates *unmodified* firmware on virtual hardware and reports executed code blocks back to AFL++ so it knows which mutated inputs reached new code. Demo: a buggy [[Embedded Fuzzing (Renode and Zephyr)|Zephyr]] RTOS `echo` sample on a virtual EFR32 board crashes when fed `"a"`. Tests the whole system including drivers, finding bugs that only appear on realistic hardware.

- **Why it matters:** fuzzing beyond PCs — into the IoT/embedded devices behind this week's opening story.
- [Read the post](https://antmicro.com/blog/2023/10/fuzzing-zephyr-with-afl-renode/)

## Quick terms this week

| Term | Definition |
|---|---|
| [White-box vs black-box testing](https://en.wikipedia.org/wiki/White-box_testing) | White box tests with source visible (unit tests, frameworks); black box tests behaviour only; grey box (e.g. AFL) instruments the binary without full source. See [[Fuzzing]]. |
| [Mutation-based fuzzing](https://en.wikipedia.org/wiki/Fuzzing#Types) | Randomly mutate valid sample inputs; little structural knowledge needed, but checksummed inputs need pre-screening. See [[Fuzzing]]. |
| [Generation-based fuzzing](https://en.wikipedia.org/wiki/Fuzzing#Types) | Build inputs from a model/grammar of the expected format so they aren't instantly rejected. See [[Fuzzing]]. |
| Code coverage | How much of a program's code a given input actually executes — the signal coverage-guided fuzzers use to spot a mutation that reached something new. See [[Fuzzing]]. |
| Fuzz target (harness) & seed corpus | The wrapper that feeds fuzzer bytes into code under test, and the starting set of valid inputs it mutates from. See [[Fuzzing]]. |
| [Sanitizers (ASan/UBSan/MSan)](https://github.com/google/sanitizers) | Compiler instrumentation making memory/undefined-behaviour bugs crash loudly during fuzzing instead of corrupting silently. See [[OSS-Fuzz and ClusterFuzz]]. |
| [libFuzzer](https://llvm.org/docs/LibFuzzer.html) / honggfuzz | Other coverage-guided engines that run alongside AFL in OSS-Fuzz. See [[OSS-Fuzz and ClusterFuzz]]. |
| [No Code](https://github.com/kelseyhightower/nocode) | Tongue-in-cheek repo: "the best way to write secure and reliable applications. Write nothing; deploy nowhere." The only code with no bugs is code you don't write. |

## See also

- **KnowledgeBase:** [[Fuzzing]] · [[Buffer Overflow (Stack Smashing)]] · [[Stack Canaries]] · [[Adversarial Machine Learning]] · [[AFL and AFL++ (American Fuzzy Lop)]] · [[OSS-Fuzz and ClusterFuzz]] · [[Web Fuzzers (ffuf and wfuzz)]] · [[Protocol Fuzzers (Spike, Fuzzowski and Autodafe)]] · [[Embedded Fuzzing (Renode and Zephyr)]] · [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)]] · [[SweynTooth (Bluetooth Low Energy Fuzzing Vulnerabilities)]]
- **Previous week:** [[Week 08 - Identity and Access Management]]
- **Next week:** [[Week 10 - Law and Standards]]
