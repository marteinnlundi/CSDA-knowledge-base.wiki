# OSS-Fuzz and ClusterFuzz

Google's free, continuous [[Fuzzing|fuzzing]] service for open-source projects. Registered projects get run against engines like [[AFL and AFL++ (American Fuzzy Lop)|AFL]], libFuzzer and honggfuzz, paired with sanitizers (AddressSanitizer, UndefinedBehaviorSanitizer, MemorySanitizer) so memory and undefined-behaviour bugs crash loudly during fuzzing instead of corrupting memory silently. **ClusterFuzz** is the distributed execution backend; **Sheriffbot** triages and files the bugs it finds automatically.

## Scale

- **2021** — 30,000 bugs found across 500 open-source projects.
- **2025** — 50,000 bugs found across 1,000+ projects, 13,000 vulnerabilities fixed.
- Projects pay a small fee to be integrated into the environment.

## LLMs on top of OSS-Fuzz

Google has layered LLMs onto the pipeline under its SAIF framework:

- **Detection (Jan 2024)** — LLMs auto-write project-specific fuzz targets, expanded to 300+ C/C++ projects, lifting line coverage by up to 29% and finding new bugs in projects that had already been fuzzed for years (cJSON, libplist).
- **Finding more (Nov 2024)** — LLMs now draft the fuzz target themselves, fix their own compile and runtime errors, run it, and triage the resulting crashes. Improved coverage across 272 projects (+370,000 lines) and reported 26 new vulnerabilities, including **CVE-2024-9143** in OpenSSL — a bug likely present for around 20 years and unlikely to be found by a human-written target. It works because new code indexing gives the LLM project context (definitions, cross-references, existing tests), cutting hallucination, and the LLM iterates on compiler/runtime feedback the way a developer would.
- **Solution** — an experimental pipeline prompts an LLM to generate fixes for found bugs, tests them, and shortlists candidates for human review, resolving roughly 15% of targeted bugs. Released as open source: `oss-fuzz-gen`.

## See also

- [[Fuzzing]] · [[AFL and AFL++ (American Fuzzy Lop)]] · [[Buffer Overflow (Stack Smashing)]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
- [OSS-Fuzz on GitHub](https://github.com/google/oss-fuzz) · [Google Security Blog, Jan 2024](https://security.googleblog.com/2024/01/) · [Google Security Blog, Nov 2024](https://security.googleblog.com/2024/11/leveling-up-fuzzing-finding-more.html)
