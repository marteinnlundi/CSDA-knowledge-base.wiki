# Cross-Site Request Forgery (CSRF)

> [!NOTE]
> **TLDR**
> [CSRF](https://en.wikipedia.org/wiki/Cross-site_request_forgery) — also called a "one-click attack" or "session riding" — tricks a victim's browser into sending an unwanted, authenticated request to a site the victim is already logged into. The cookies ride along automatically; the victim never has to see or approve anything.

## How it works

CSRF exploits server-side trust in the browser/user's origin rather than in the user themselves. It requires two conditions:

1. The server doesn't verify (or the check can be forged/stripped) the `Referer` header.
2. The victim is already authenticated on the target site — the classic "keep me logged in" state.

The attacker lures the victim to an attacker-controlled page, which uses ordinary HTML (`<img src=...>`, an auto-submitting `<form>`, or similar) to make the victim's browser fire a request at the trusted application. The browser attaches the victim's session cookies automatically, so the request looks completely legitimate to the server.

**Home routers are frequently targeted** this way — see [[Router and NAT Attacks]] — since many still use the browser's authenticated session against their own admin interface with no CSRF protection at all.

## Defences

- **Validate the `Referer` header** — but with real caveats: it can leak privacy/intranet information, can be stripped by a firewall or the local machine, and disappears entirely if HTTPS gets downgraded to HTTP. Because of this, **re-authentication is recommended for sensitive actions** regardless of Referer checking.
- **Anti-CSRF token** — include a hard-to-guess secret value with every state-changing request, generated server-side and tied to the user's session, so a forged request from another origin can't produce a valid one.
- `SameSite` cookie attributes prevent the browser from attaching session cookies to cross-site requests in the first place.

## See also

- [[Router and NAT Attacks]] — a common real-world CSRF target.
- [[Same-Origin Policy]] · [[Cross-Site Scripting (XSS)]]
- Reading: [[Week 04 - The Wild Wide Web]]
