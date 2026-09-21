# Week 04 — The Wild Wide Web

> [!NOTE]
> **TLDR**
> - The classic web attack-surface toolkit: [Google dorking](https://en.wikipedia.org/wiki/Google_hacking) for accidentally-indexed secrets, the [OWASP Top Ten](https://en.wikipedia.org/wiki/OWASP) taxonomy, and a deep dive into how [JWTs](https://en.wikipedia.org/wiki/JSON_Web_Token) actually break.
> - [Spectre](https://en.wikipedia.org/wiki/Spectre_(security_vulnerability)) shows browser sandboxing can be undermined *below* the software layer — patching isn't enough, so Chrome moved to process isolation instead.
> - Two case studies at very different scales: a $3,000 Slack bug-bounty fix in five hours, and a 2009 internal Google hack that helped kill IE6 globally.

## Google Dorks Cheat Sheet (2026 Guide) — CybelAngel (O. Traynor), Feb 2026

A reference on "Google dorking" — using advanced search operators (`site:`, `filetype:`, `inurl:`, `intext:`, etc.) to find things search engines have accidentally indexed: login portals, open directories, exposed SQL dumps, `.env` files with credentials, API keys. The same queries work defensively (find your own exposure first) or offensively (recon). Notes for 2026: more automated tooling, active OSINT communities, and that `robots.txt` is a request, not a barrier.

- **Why it matters:** passive web reconnaissance, and how sensitive data leaks via indexing.
- [Read the cheat sheet](https://cybelangel.com/blog/google-dorks-cheat-sheet-2026/)

## OWASP Top Ten — Related Cheat Sheets Index

An index mapping the [OWASP Top Ten 2021](https://owasp.org/www-project-top-ten/) web-app risk categories — A01 Broken Access Control, A02 Cryptographic Failures, A03 Injection, A04 Insecure Design, A05 Security Misconfiguration, A06 Vulnerable/Outdated Components, A07 Identification & Authentication Failures, A08 Software/Data Integrity Failures, A09 Security Logging/Monitoring Failures, A10 Server-Side Request Forgery (SSRF) — to detailed defensive cheat sheets for each. The standard consensus list of the most critical web-app security risks.

- **Why it matters:** the canonical taxonomy of web-app vulnerabilities and how to defend each.
- [Browse the index](https://cheatsheetseries.owasp.org/IndexTopTen.html)

## The Ultimate Guide to JWT Vulnerabilities and Attacks — PentesterLab (L. Nyffenegger), May 2025

A deep guide to attacking [JSON Web Tokens](https://en.wikipedia.org/wiki/JSON_Web_Token) (the `header.payload.signature` tokens used for auth/sessions). Walks through the classic flaws: signature not verified, the `alg: none` trick, brute-forcing weak HMAC secrets, algorithm confusion (RS256→HS256 using the public key as the HMAC secret), `kid` injection (path traversal / SQLi), embedded `jwk`/`jku`/`x5u` key abuse, and the CVE-2022-21449 "psychic signature" (r=0, s=0) bug. Core lesson: never trust attacker-controlled header fields; enforce the algorithm server-side.

- **Why it matters:** how stateless web auth breaks in practice.
- [Read the guide](https://pentesterlab.com/blog/jwt-vulnerabilities-attacks-guide)

## Spectre is here to stay: An analysis of side-channels and speculative execution — McIlroy et al. (Google), Feb 2019

A research paper arguing [Spectre](https://en.wikipedia.org/wiki/Spectre_(security_vulnerability))-class attacks aren't mere bugs but a fundamental consequence of CPU speculation and optimisation. Untrusted code (e.g. JavaScript in a browser) can build a "universal read gadget" to read all memory in its address space via microarchitectural timing side-channels, defeating language-level confidentiality. Software mitigations are incomplete and costly, so Chrome/V8 shifted to process (site) isolation instead.

- **Why it matters:** shows web sandboxing can be undermined below the software layer, and why isolation beats patching here.
- [Read the paper (arXiv 1902.05178, PDF)](https://arxiv.org/pdf/1902.05178)

## Hacking Slack using postMessage and WebSocket-reconnect — Detectify (F. Rosén), Feb 2017

A bug-bounty writeup. Slack's browser client listened for cross-window `postMessage` events but never checked the message `origin`. The author chained that with a `reconnect_url` + `goodbye` event to repoint Slack's WebSocket to an attacker server and capture the victim's `xoxs` token (full account access). Slack fixed it in about five hours and paid a $3,000 bounty. The fix: validate `event.origin` against the real hostname.

- **Why it matters:** a concrete cross-origin / token-theft web attack, and a fast responsible-disclosure example.
- [Read the writeup](https://labs.detectify.com/writeups/hacking-slack-using-postmessage-and-websocket-reconnect-to-steal-your-precious-token/)

## A Conspiracy to Kill IE6 — C. Zacharias, May 2019

A first-hand story of how, in 2009, a few YouTube web developers quietly shipped a banner nudging IE6 users to upgrade — using their loosely-reviewed "OldTuber" commit privilege to slip it past approvals. Google Docs and others copied it, and global IE6 share dropped fast. A tale about legacy-browser pain, insider commit power, and unofficial change.

- **Why it matters:** the cost of supporting insecure legacy browsers, and how internal access controls (or the lack of them) shape what actually ships.
- [Read the story](https://blog.chriszacharias.com/a-conspiracy-to-kill-ie6)

## Quick terms this week

| Term | Definition |
|---|---|
| XSS (Cross-Site Scripting) | Injecting malicious JavaScript into a page so it runs in other users' browsers — used to steal session tokens/cookies, act as the victim, or deface. Types: stored, reflected, DOM-based. See [[Cross-Site Scripting (XSS)]]. |
| CSRF (Cross-Site Request Forgery) | Tricks a logged-in user's browser into sending an unwanted authenticated request. Defended with anti-CSRF tokens and `SameSite` cookies. See [[Cross-Site Request Forgery (CSRF)]]. |
| XXE (XML External Entity) | Abusing an XML parser that resolves external entity references to read local files, trigger SSRF, or cause denial of service. See [[XML External Entity (XXE) Injection]]. |
| [Clickjacking](https://en.wikipedia.org/wiki/Clickjacking) | Tricking a user into clicking something other than what they see — usually a transparent/overlaid iframe. Defended with `X-Frame-Options` or CSP `frame-ancestors`. See [[Clickjacking]]. |

## See also

- **KnowledgeBase:** [[Cross-Site Scripting (XSS)]] · [[Cross-Site Request Forgery (CSRF)]] · [[XML External Entity (XXE) Injection]] · [[JWT Vulnerabilities and Attacks]] · [[Spectre and Speculative Execution Attacks]]
- **Previous week:** [[Week 03 - Access Control and Privilege Escalation]] · **Next week:** [[Week 05 - Man-in-the-Middle and Injection Attacks]]
- **Lab:** [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
