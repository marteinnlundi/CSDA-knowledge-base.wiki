# Cross-Site Request Forgery (CSRF)

Also known as **one-click attack** or **session riding**. CSRF tricks an authenticated user's browser into sending an unwanted request to a trusted site — exploiting the server's trust in the user's browser, not the other way around.

> XSS exploits the user's trust in a site. CSRF exploits the site's trust in the user's browser.

---

## How it works

1. Victim is **already logged in** to a legitimate site (e.g. their bank, router admin panel).
2. Attacker lures victim to a malicious page (email, phishing link).
3. Malicious page contains a hidden request to the legitimate site:
   ```html
   <html><body>
   <h1>Hello</h1>
   <img src="http://vulnerablesite.com/MyAccount?EmailAddress=attacker@evil.com"
        width="1" height="1" />
   </body></html>
   ```
4. The victim's browser **automatically sends cookies** for the legitimate site with the request.
5. The server processes the request as if the user intended it.

The server receives a valid authenticated request — it cannot tell it was forged, because it does not verify the `Referer` header and has no per-request secret.

---

## Requirements for a successful CSRF attack

- The user must be **actively logged in** ("Keep me logged in" cookies are especially dangerous).
- The server must rely **only on cookies** for authentication (no per-request token).
- The forged request must be **predictable** (no secret in the request body).
- The `Referer` header is either absent or not verified.

---

## Common targets

- **Home routers** — admin interfaces rarely implement CSRF protection. Attackers can change DNS, open ports, or create admin accounts.
- **Banking and e-commerce** — transfer funds, change email/password.
- **CMS platforms** — create admin accounts, publish content.

The **Netgear 2017** vulnerability is a real-world example: CSRF + XSS allowed attackers to change router settings as if they were the administrator.

---

## Defences

| Defence | How it works | Limitation |
|---------|-------------|-----------|
| **Anti-CSRF token (Synchroniser Token Pattern)** | Server embeds a hard-to-guess secret in every form; checks it on submission | Attacker cannot read the token from another origin (blocked by SOP) |
| **SameSite cookie attribute** | Tells browsers not to send cookies on cross-site requests | Browser support varies; older browsers ignore it |
| **Validate the `Referer` header** | Reject requests whose `Referer` does not match your own origin | Referer can be stripped by firewalls, VPNs, or HTTPS→HTTP downgrade |
| **Re-authentication for sensitive actions** | Prompt for password before state-changing operations | UX trade-off |
| **Custom request headers** | AJAX calls with custom headers trigger a CORS preflight that cross-origin pages cannot bypass | Only works for AJAX, not form submissions |

---

## See also

- **[Concepts/Same-Origin-Policy](Concepts/Same-Origin-Policy)** — the browser policy CSRF works around
- **[Concepts/XSS](Concepts/XSS)** — often chained with CSRF
- **[Concepts/Content-Security-Policy](Concepts/Content-Security-Policy)**
