# Hacking Slack via postMessage and WebSocket Reconnect

> [!NOTE]
> **TLDR**
> Slack's browser client trusted any `postMessage` regardless of where it came from. A security researcher chained that single missing check into a full account-takeover token theft — and Slack fixed it in about five hours.

## What happened

Researcher Fredrik Rosén (Detectify) found that Slack's browser client listened for cross-window [`postMessage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) events but **never validated the message's `origin`** — meaning any page, from any site, could send Slack's client a message and have it trusted as if it came from Slack itself.

Rosén chained this with two of Slack's own WebSocket-handling features: a `reconnect_url` and a `goodbye` event. By sending a forged message carrying a `reconnect_url` pointing at an attacker-controlled server, followed by a `goodbye` event to force the client to actually reconnect, he could **repoint Slack's live WebSocket connection to his own server**. When the victim's client reconnected there, it handed over the victim's `xoxs` token — a credential granting **full account access**.

Slack fixed the bug in roughly **five hours** and paid a **$3,000** bounty. The fix: validate `event.origin` against the expected hostname before trusting any `postMessage`.

## Why it matters

This is a clean, real example of what the course's [[Same-Origin Policy]] material warns about: `postMessage` is the *official* way to communicate across origins specifically because the [[Same-Origin Policy]] otherwise blocks it — which means the origin check on the receiving end is the *entire* security boundary. Skip that one check, and cross-origin communication becomes cross-origin trust.

It's also a good demonstration of chaining: no single step here was exotic (an unchecked origin; a documented reconnect feature), but combined they added up to full session token theft.

## See also

- [[Same-Origin Policy]] · [[Broken Authentication and Session Attacks]] · [[Cross-Site Request Forgery (CSRF)]]
- Reading: [[Week 04 - The Wild Wide Web]]
- [Read the writeup](https://labs.detectify.com/writeups/hacking-slack-using-postmessage-and-websocket-reconnect-to-steal-your-precious-token/)
