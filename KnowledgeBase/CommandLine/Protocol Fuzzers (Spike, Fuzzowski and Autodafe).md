# Protocol Fuzzers (Spike, Fuzzowski and Autodafe)

[[Fuzzing|Fuzzing]] kits aimed at network/TCP protocols, built from a template or description of the protocol — often reverse-engineered from a Wireshark capture — rather than mutating arbitrary bytes blind.

## Spike

A fuzzer-creation kit (API) targeting C/C++ network applications. Requires knowledge of the protocol being fuzzed. Tests are written as `.spk` scripts, and many pre-packaged protocol testers already exist. Included with Kali. Example primitives: `s_string_variable("POST")` to fuzz a POST request, `generic_send_tcp` to drive it over the wire. The [upstream project](https://github.com/guilhermeferreira/spikepp) hasn't been updated this decade.

## Fuzzowski

A newer (2018) tool covering similar ground to Spike, also included with Kali.

## Autodafe

*"An Act of Software Torture"* (Vuagnoux, 2005) — an evolutionary fuzzer for TCP-based protocol input. Comes with its own protocol-description scripting language, an ADC compiler and syntax checker, and `adbg`, which traces the target program via `gdb` to assess the impact of each fuzzed input.

## See also

- [[Fuzzing]] · [[Web Fuzzers (ffuf and wfuzz)]]
- [[Network IDS Tools (Snort, Suricata and Zeek)]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
- [boofuzz (Spike's spiritual successor)](https://github.com/jtpereyda/boofuzz)
