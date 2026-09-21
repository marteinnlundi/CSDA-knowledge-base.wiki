# Cross-Site Scripting (XSS)

> [!NOTE]
> **TLDR**
> [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting) injects attacker JavaScript into a vulnerable site so it runs inside *other users'* browsers, in their session, with their cookies. The majority of XSS attacks target session cookies specifically.

## How it works

The goal is to use a vulnerable third-party website as a delivery mechanism: inject scripting code into pages the web application generates, so it executes in the victim's browser under the victim's [[Same-Origin Policy|origin]]. Not usually a threat on purely static pages — it needs a point where user input becomes page output.

Two useful framings from the lecture:

- **By storage:** **Stored XSS** — hostile data is injected into a backend store (database, file, cookie, image) and then served to *any* visitor who loads that page. Common against CMSs and blogs. **Reflected XSS** and **DOM XSS** (attacker script introduced via the DOM) are the other two classic types, though the source material for this course only defines Stored XSS in detail.
- **By location:** **Server-XSS** (untrusted data lands in generated HTML/JS) vs. **Client-XSS** (untrusted data is added to the DOM or evaluated client-side).

## Filter evasion

A naive filter that strips the literal string `<script` from `<script src="...">` can be defeated by nesting the tag inside itself:

```html
<scr<script src="...">ipt src="...">
```

The inner removal reconstitutes the outer tag. The fix is to apply the filter to its own output repeatedly until no further match is found — a single pass is not enough. See [[How to Bypass a Naive XSS Filter]].

## Why XSS is architecturally hard to kill

- The browser–server relationship isn't strictly hierarchical — too much intelligence and local execution lives in the browser itself.
- Self-modifying code / recursion is strongly deprecated for critical systems, yet the DOM and JavaScript are effectively self-modifying by design.
- Client-side DOM attacks are extremely hard to detect from the server side.
- JavaScript library proliferation makes manual code review impractical: *"Manual code review is hell — have you seen JavaScript lately?"* — Ory Segal, IBM.

## Defences

- **Encode all output data** and **validate all inputs** — with the caveat that input validation assumes every input's shape is fully known and controllable (the lecture's own example: "how long should a surname be?").
- Specify character encoding explicitly for every page served.
- **`HttpOnly` cookie flag** — blocks client-side script from reading cookies at all, closing off the most common XSS payoff.
- **[[Content Security Policy (CSP)]]** — restricts which script origins a page will execute.
- General exploit-pattern protections: whitelisting, HTML escaping, and sanitisation are effective; blacklisting alone is "fragile and limited."
- Stored-XSS-specific mitigation: browsers and mail providers attempt to block known-dangerous sites and scan for embedded malicious links before delivery.

## Exploitation tooling

[[BeEF]] (Browser Exploitation Framework) is the standard follow-up tool once an XSS "hook" can be planted in a victim's browser — it turns a single XSS finding into a persistent foothold with a large library of further attacks.

## See also

- [[Same-Origin Policy]] · [[Content Security Policy (CSP)]]
- [[Cross-Site Request Forgery (CSRF)]] · [[Clickjacking]] · [[BeEF]]
- [[How to Bypass a Naive XSS Filter]]
- Reading: [[Week 04 - The Wild Wide Web]]
