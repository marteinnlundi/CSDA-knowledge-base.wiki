# How to Bypass a Naive XSS Filter

> [!NOTE]
> **Goal**
> Understand *why* a simple string-stripping filter fails to stop [[Cross-Site Scripting (XSS)]] — so you don't build one. This is defensive awareness: know the failure mode, then use the real defences instead.

## The failure: single-pass stripping

A filter that removes the literal string `<script` once — and stops — can be defeated by nesting the payload so that removing the *inner* occurrence reconstitutes a working tag:

```text
Input:   <scr<script src="evil.js">ipt src="evil.js">
Filter removes "<script" once, leaving:
Result:  <script src="evil.js">
```

The filter's own removal operation is what completes the attack payload. This works against any filter that scans and strips a pattern exactly once instead of checking whether more matches remain after each pass.

## The fix: reapply the filter to its own output

A filter must be applied **repeatedly to its own result** until a pass produces no further change — not just run once — or it must reject/escape rather than "clean" the input at all.

## Real defences (use these instead of ad-hoc stripping)

- **Encode all output data** rather than trying to sanitise input alone.
- **Validate all inputs** — with the caveat that this assumes you actually know the valid shape of every input (the lecture's own counter-example: "how long should a surname be?").
- **Specify character encoding explicitly** for every page served.
- **Set the `HttpOnly` cookie flag**, which blocks client-side script from reading cookies at all — even a successful XSS can't steal a cookie protected this way.
- **Use [[Content Security Policy (CSP)|Content Security Policy]]** to restrict which script origins the browser will even execute.

Most real-world XSS attacks target session cookies specifically — `HttpOnly` and CSP matter more in practice than trying to perfect an input filter.

## See also

- [[Cross-Site Scripting (XSS)]] — the vulnerability class this filter is meant to stop.
- [[Content Security Policy (CSP)]] · [[Same-Origin Policy]]
- Reading: [[Week 04 - The Wild Wide Web]]
