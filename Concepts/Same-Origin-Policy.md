# Same-Origin Policy (SOP)

The **Same-Origin Policy** is a browser security mechanism that restricts how scripts from one origin can interact with resources from a different origin. It is the primary boundary that **XSS**, **CSRF**, and **Clickjacking** attacks try to cross or circumvent.

> A script from page A can only access data from page B **if they share the same origin**.

---

## Defining "origin"

An **origin** is the combination of three components (defined in RFC 6454):

```
[scheme] + [host] + [port]
```

All three must match exactly for two pages to be considered the same origin.

### Examples

| URL compared against `http://www.example.com/dir/page.html` | Result | Reason |
|------|--------|--------|
| `http://www.example.com/dir2/other.html` | **Same origin** | Same scheme, host, and port |
| `http://username:password@www.example.com/dir2/other.html` | **Same origin** | Credentials do not change origin |
| `http://www.example.com:81/dir/other.html` | **Different origin** | Different port |
| `https://www.example.com/dir/other.html` | **Different origin** | Different scheme (https vs http) |
| `http://en.example.com/dir/other.html` | **Different origin** | Different host |
| `http://example.com/dir/other.html` | **Different origin** | Different host (no `www`) |
| `http://v2.www.example.com/dir/other.html` | **Different origin** | Different host |
| `http://www.example.com:80/dir/other.html` | **Port-dependent** | Port explicit; browser implementation varies |

> **Internet Explorer exception:** IE uses protocol + host + Security Zone (not port). Trust Zones can override SOP. Port is not included in IE's origin definition.

---

## What SOP allows and blocks

**Allowed across origins:**
- Loading images, scripts, CSS, iframes (embedding is allowed; reading content is not).
- Form submissions (which is why CSRF works).

**Blocked across origins:**
- Reading the DOM of a cross-origin iframe.
- Reading the response from a cross-origin `fetch()` or `XMLHttpRequest`.
- Accessing cookies or localStorage of another origin.

---

## Cross-origin communication

The official mechanism for controlled cross-origin messaging is `window.postMessage()`. It allows two windows to send structured data to each other, even across origins, **as long as both sides verify the origin in the message handler**.

### Real-world risk — Slack (2017)

A bug in Slack's `postMessage` handler did not validate the `origin` of incoming messages. An attacker created a malicious page that reconnected the victim's Slack WebSocket to the attacker's server, stealing the private session token. Slack fixed the bug in 5 hours (on a Friday) and paid $3,000.

---

## Why SOP is hard to get right

> "The Web is a hodgepodge of technologies, often with conflicting security policies." — Dan Boneh

- The web mixes technologies designed at different times with different threat models.
- Too much intelligence runs locally in the browser.
- Self-modifying code (JavaScript/DOM) is effectively impossible to statically audit.
- Proliferation of JavaScript libraries increases the surface for bypass.

---

## See also

- **[Concepts/XSS](Concepts/XSS)** — exploits SOP by injecting script into the trusted origin
- **[Concepts/CSRF](Concepts/CSRF)** — abuses what SOP *allows* (form submissions)
- **[Concepts/Clickjacking](Concepts/Clickjacking)** — abuses iframe embedding
- **[Concepts/Content-Security-Policy](Concepts/Content-Security-Policy)** — extends SOP with finer-grained controls
