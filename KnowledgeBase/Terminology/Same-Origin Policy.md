# Same-Origin Policy

> [!NOTE]
> **TLDR**
> The [Same-Origin Policy](https://en.wikipedia.org/wiki/Same-origin_policy) (SOP) is the core browser rule that a script from page A can only access data from page B if the two share the same **origin**. Most cross-origin web attacks are, at root, a way of getting around this rule.

## Definition of "origin"

Per [RFC 6454](https://www.rfc-editor.org/rfc/rfc6454), an origin for an absolute URI is the triple **(scheme, domain, port)** — though the port is sometimes omitted in practice. Internet Explorer historically used a different model entirely: **(protocol, host, Security Zone)** with no port component, and its Trust Zones could override the policy outright — a good example of how a security boundary that isn't uniformly implemented across browsers is a weaker boundary.

## The one official way around it

`window.postMessage` is the **official** cross-origin communication channel — the sanctioned way for one origin to talk to another when it genuinely needs to. The catch is that `postMessage` requires the receiving page to check the message's `origin` itself; nothing stops that page from accepting messages from anywhere. **[[Hacking Slack via postMessage and WebSocket Reconnect]]** is a direct case study of what happens when that check is skipped.

## Where SOP shows up as an attack surface

- [[Cross-Site Scripting (XSS)]] — the entire danger of XSS is that injected script runs *as if it were* same-origin with the victim's session.
- [[Cross-Site Request Forgery (CSRF)]] — exploits the fact that a browser will still send cookies for the target origin, even from a request initiated by a different, malicious origin.
- [[Clickjacking]] — a related but distinct problem: even same-origin display embedding (an iframe) can be abused to trick a user into acting against their own origin's UI.

## See also

- [[Cross-Site Scripting (XSS)]] · [[Cross-Site Request Forgery (CSRF)]] · [[Clickjacking]]
- [[Hacking Slack via postMessage and WebSocket Reconnect]]
- [[Content Security Policy (CSP)]]
- Reading: [[Week 04 - The Wild Wide Web]]
