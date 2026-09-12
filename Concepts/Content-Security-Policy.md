# Content Security Policy (CSP)

**CSP** is an HTTP response header that lets a server declare exactly which sources of content (scripts, styles, images, frames) the browser is allowed to load and execute. It is one of the most effective mitigations against **XSS** and **Clickjacking**.

---

## How it works

The server sends a header like:

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.example.com
```

The browser enforces this as policy — any script, stylesheet, or frame that does not match the allowlist is **blocked before execution**, even if it was injected by an attacker.

---

## Key directives

| Directive | What it controls |
|-----------|----------------|
| `default-src` | Fallback for all resource types not otherwise specified |
| `script-src` | JavaScript sources allowed to execute |
| `style-src` | CSS sources |
| `img-src` | Image sources |
| `frame-ancestors` | Which origins may embed this page in an iframe (blocks Clickjacking) |
| `connect-src` | `fetch()`, `XHR`, WebSocket destinations |

### Source values

| Value | Meaning |
|-------|---------|
| `'self'` | Same origin as the document |
| `'none'` | Nothing allowed |
| `https://example.com` | Specific origin |
| `'nonce-<base64>'` | Only scripts with this one-time nonce attribute |
| `'unsafe-inline'` | Allow inline scripts (weakens CSP significantly) |

---

## CSP against Clickjacking

```http
Content-Security-Policy: frame-ancestors 'none';
```

Prevents any site from loading this page in an `<iframe>`. The browser refuses to render the framed content, breaking the clickjacking overlay.

---

## CSP against XSS

By disabling inline scripts (`'unsafe-inline'` absent) and restricting script sources to known CDNs:

```http
Content-Security-Policy: script-src 'self' 'nonce-r4nd0m';
```

An injected `<script>alert(1)</script>` is blocked because it has no matching `nonce` attribute and `'unsafe-inline'` is not in the policy.

---

## Report-Only mode

```http
Content-Security-Policy-Report-Only: default-src 'self'; report-uri /csp-violations
```

Logs violations without blocking — useful for auditing a policy before enforcement.

---

## Filters can be tricky

A naive filter that removes `<script>` from input:

```
Input:   <scr<script>ipt src="...">
After:   <script src="...">
```

The filter produces a valid `<script>` tag by removing the inner `<script>`. Filters must **re-apply until the output is clean**. CSP is a defence-in-depth layer that acts even if an input filter fails.

---

## Other XSS mitigations (defence in depth)

- **Encode all output** — HTML-encode `<`, `>`, `"`, `'`, `&` on render.
- **Validate all inputs** — reject unexpected characters at the boundary.
- **Specify character encoding** — prevents some multi-byte encoding bypasses.
- **HTTPOnly cookie flag** — prevents JavaScript from reading session cookies; the majority of XSS attacks target these.

---

## See also

- **[Concepts/XSS](Concepts/XSS)** — the primary threat CSP mitigates
- **[Concepts/Clickjacking](Concepts/Clickjacking)** — blocked by `frame-ancestors`
- **[Concepts/Same-Origin-Policy](Concepts/Same-Origin-Policy)** — CSP extends SOP
