# Clickjacking

> [!NOTE]
> **TLDR**
> [Clickjacking](https://en.wikipedia.org/wiki/Clickjacking) tricks a user into clicking something other than what they think they're clicking — usually a transparent `<iframe>` loading the real target, stacked invisibly over a decoy page the user believes they're interacting with.

## How it works

The attacker positions a transparent or near-transparent `<iframe>` (loading the legitimate site) directly over a decoy button or control, styled with CSS so the fake page underneath looks convincing. The user believes they're clicking the decoy, but the click actually lands on the hidden iframe — triggering a real action on the legitimate site, using the victim's own authenticated session. Commonly used by adware to generate fraudulent ad clicks.

On mobile, the same technique is called **"tap-jacking."**

## Defences

- **`X-Frame-Options` header** — tells the browser whether the page may be framed at all.
- **`Content-Security-Policy: frame-ancestors 'none'`** (or a specific allow-list) — the modern replacement/complement for `X-Frame-Options`, controlling exactly which origins may embed the page in a frame.

## See also

- [[Content Security Policy (CSP)]]
- [[Cross-Site Request Forgery (CSRF)]] — another attack that abuses the browser's normal behaviour against the user's own authenticated session.
- Reading: [[Week 04 - The Wild Wide Web]]
