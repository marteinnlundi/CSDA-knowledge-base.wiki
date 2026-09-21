# Content Security Policy (CSP)

> [!NOTE]
> **TLDR**
> [Content Security Policy](https://en.wikipedia.org/wiki/Content_Security_Policy) (introduced around 2012) is a mechanism for a website to declare, via an HTTP header, what content sources it actually trusts — e.g. disabling inline JavaScript entirely, or requiring it be cryptographically signed with a nonce.

## What it does

CSP lets a site tell the browser: only run scripts from these sources, only load images from these sources, and so on. Anything outside the declared policy simply doesn't execute or load, regardless of how it got into the page. This makes CSP one of the strongest available defences against [[Cross-Site Scripting (XSS)]] — even if an attacker manages to inject a `<script>` tag, a policy that disallows inline scripts stops it from running.

CSP has a **Report-Only** mode, which logs what *would* have been blocked without actually blocking it — useful for testing a policy against real traffic before turning on enforcement.

## Related browser protections

- Browser-level XSS filters (the `X-XSS-Protection` header in older Explorer/Chrome/Safari) and output-encoding functions (PHP's `htmlentities()` / `htmlspecialchars()`) work alongside CSP, not instead of it.
- **`frame-ancestors`** is the specific CSP directive used to prevent [[Clickjacking]] — replacing the older `X-Frame-Options` header.

## See also

- [[Cross-Site Scripting (XSS)]] · [[Clickjacking]] · [[Same-Origin Policy]]
- [[How to Bypass a Naive XSS Filter]]
- Reading: [[Week 04 - The Wild Wide Web]]
