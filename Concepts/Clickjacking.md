# Clickjacking (UI Redressing)

**Clickjacking** tricks a user into clicking on something different from what they think they are clicking. A malicious page loads a legitimate target site in a transparent `<iframe>` positioned over a decoy button — the user interacts with the legitimate site without knowing it.

Also called **UI redressing**. On mobile, the same attack is called **tap-jacking**.

---

## How it works

1. Attacker creates a page with a tempting button ("Click to play", "Claim prize").
2. A transparent `<iframe>` containing a legitimate site (e.g. Twitter, a bank) is layered **on top** using CSS `opacity: 0` and absolute positioning.
3. User clicks what looks like the game button.
4. The click actually hits the button on the **legitimate site** underneath (e.g. "Confirm follow", "Transfer funds", "Delete account").

```html
<!-- Simplified skeleton -->
<style>
  iframe {
    opacity: 0;
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    z-index: 999;
  }
</style>

<button>PLAY!</button>
<iframe src="https://twitter.com/account/confirm_email/..."></iframe>
```

---

## Classic example

**[rsnake '08]** — A user visits a gaming site. The game frames the Twitter "Is this goodbye?" confirmation page invisibly. Clicking "PLAY!" actually confirms account deletion on Twitter.

---

## Common uses by attackers

- Trick users into following social media accounts or sending messages.
- Force unauthorised "Like" or "Share" actions.
- Change privacy/security settings.
- Enable webcam/microphone access (browser permission dialogs can be overlaid).
- Force router configuration changes (combined with CSRF on home routers).

---

## Defence

**The correct defence is `Content-Security-Policy: frame-ancestors`.**

```http
Content-Security-Policy: frame-ancestors 'none';
```

This HTTP response header tells the browser to **refuse to render this page inside any iframe**. If an attacker tries to iframe it, the browser blocks the load and the attack fails.

| Directive | Meaning |
|-----------|---------|
| `frame-ancestors 'none'` | No site may frame this page |
| `frame-ancestors 'self'` | Only this same origin may frame the page |
| `frame-ancestors 'self' https://partner.com` | Only this origin and a named partner |

> The older `X-Frame-Options: DENY` header achieves the same goal but is superseded by CSP `frame-ancestors` in modern browsers.

---

## See also

- **[Concepts/Content-Security-Policy](Concepts/Content-Security-Policy)** — the defence mechanism
- **[Concepts/CSRF](Concepts/CSRF)** — related attack abusing browser trust
- **[Concepts/XSS](Concepts/XSS)**
