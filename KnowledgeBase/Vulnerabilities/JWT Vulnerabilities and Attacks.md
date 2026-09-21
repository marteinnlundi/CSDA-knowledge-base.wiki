# JWT Vulnerabilities and Attacks

> [!NOTE]
> **TLDR**
> A [JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token) (`header.payload.signature`) is only as trustworthy as the server-side code that verifies it. Almost every real-world JWT vulnerability comes down to one root cause: **trusting a field the attacker controls.**

## The classic flaws

- **Signature not verified** — some libraries/implementations will happily decode and use a JWT's payload without ever checking the signature is valid.
- **`alg: none`** — the JWT spec allows an "unsigned" algorithm. If the server doesn't reject it, an attacker can submit a token with `alg: none` and any payload they like.
- **Weak HMAC secret** — if the signing secret is guessable or short, it can be brute-forced offline, after which the attacker can sign arbitrary tokens.
- **Algorithm confusion (RS256 → HS256)** — a server expecting an asymmetric RS256-signed token (verified with a *public* key) is tricked into verifying an HS256 (symmetric, shared-secret) token instead — using that same public key as the HMAC secret. Since the public key is, by design, public, the attacker can now sign tokens the server will accept as valid.
- **`kid` header injection** — the `kid` (key ID) header tells the server which key to use for verification. If that value is used unsafely (e.g. as a file path or in a SQL query), it opens the door to path traversal or SQL injection.
- **Embedded `jwk`/`jku`/`x5u` abuse** — these header fields can point the verifier at a key the *attacker* supplies, or a URL the attacker controls, letting them sign tokens with their own key that the server then trusts.
- **CVE-2022-21449 — "psychic signature"** — a Java ECDSA implementation bug that accepted a signature of `r=0, s=0` as valid for *any* message, effectively bypassing signature verification entirely.

## The core lesson

> [!TIP]
> Never trust attacker-controlled header fields. The algorithm, key, and key location should be fixed server-side configuration — not something derived from the token itself.

## See also

- [[Same-Origin Policy]] · [[Broken Authentication and Session Attacks]]
- Reading: [[Week 04 - The Wild Wide Web]]
