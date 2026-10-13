# Web Fuzzers (ffuf and wfuzz)

General-purpose [[Fuzzing|fuzzing]] engines pointed at web apps and URLs — content and directory discovery, parameter fuzzing, vhost fuzzing. Same underlying idea as [[Directory Brute-Forcing (dirb and gobuster)|dirb and gobuster]], but driven by a flexible fuzzing engine rather than a fixed wordlist walk.

## The tools

| Tool | Notes |
|---|---|
| `ffuf` | "Fuzz Faster U Fool" — written in Go, fast, flexible keyword-substitution fuzzing of any part of a request (path, parameter, header, vhost). |
| `wfuzz` | Python, bundled in Kali; the older, more established option for the same job. |

## See also

- [[Directory Brute-Forcing (dirb and gobuster)]] · [[nmap]] · [[Fuzzing]]
- [[SQL Injection]] · [[Attack Surface]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
- [ffuf on GitHub](https://github.com/ffuf/ffuf)
