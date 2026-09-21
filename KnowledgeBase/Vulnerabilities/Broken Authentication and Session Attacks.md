# Broken Authentication and Session Attacks

> [!NOTE]
> **TLDR**
> Two separate weak points: **getting in** (guessing or brute-forcing credentials) and **staying recognised** (the session/cookie mechanism HTTP needs because it has no memory of its own).

## Brute force — and its smarter reverse

The obvious attack is a dictionary/brute-force run: thousands of password guesses against one account. [[THC Hydra]] automates exactly this against web login forms.

A subtler variant flips the axis: pick **one common password** and test it against **many usernames**. This is more efficient in practice, because it avoids triggering the per-account lockout that a normal brute-force run walks straight into — and it can be distributed across a botnet as a slow, low-and-slow attack that never looks like a burst from any single source.

Small encryption keys have the same underlying weakness: if the keyspace is small enough, an attacker can simply try every combination.

**Defence:** detect and rate-limit repeated failed attempts — per account *and* per source, to catch both the normal and the reversed attack.

## Session management

HTTP is stateless — it has no built-in memory of who made the last request. Applications layer session tracking on top, several ways:

- **URL arguments** on GET requests (e.g. `?sessid=22389xas`) — visible and loggable anywhere the URL is logged, a real weakness.
- **URL rewriting**
- **Proprietary HTTP headers**
- **Cookies** — the most common mechanism by far.

Reaching a session that isn't yours — someone else's shopping cart, or worse, someone else's bank account — is the serious failure mode this layer exists to prevent.

## Cookie theft

Cookies may be stored in plain text, weakly encrypted, or merely encoded (e.g. Base64) — not the same as encrypted. The most common way to steal one is [[Cross-Site Scripting (XSS)|XSS]]: inject script that reads `document.cookie` and exfiltrates it. See [[Hacking Slack via postMessage and WebSocket Reconnect]] for a real case of full-session token theft via a different mechanism (an unvalidated `postMessage` origin plus a WebSocket reconnect hijack).

A quieter risk: a cookie set on HTTPS can still be sent **unencrypted** if the same page is ever loaded over plain HTTP — sniffable on the wire, especially on public WiFi. The `HttpOnly` flag (blocking client-side script access) and the `Secure` flag (restricting a cookie to HTTPS-only transmission) both defend against different halves of this problem.

## Defences

- Rate-limit and lock out failed logins, watching for the reverse-brute-force pattern as well as the obvious one.
- Never put session identifiers in a URL.
- `HttpOnly` and `Secure` cookie flags as a baseline; short session lifetimes and re-authentication for sensitive actions.

## See also

- [[THC Hydra]] · [[sqlite3 for Browser Cookies]] · [[How to Read Browser Cookies from the Command Line]]
- [[Cross-Site Scripting (XSS)]] · [[Hacking Slack via postMessage and WebSocket Reconnect]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
