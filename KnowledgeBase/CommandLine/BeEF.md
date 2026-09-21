# BeEF

**BeEF** (Browser Exploitation Framework) is a toolkit for exploiting browsers once you have a foothold inside one. Unlike a server-side exploit, BeEF's entry point is getting a "hook" — a small piece of JavaScript — to load in the victim's browser, typically delivered from a site they visit (for example via a successful [[Cross-Site Scripting (XSS)|XSS]] injection).

## What it provides once hooked

- A large collection of pre-built browser exploits and attacks.
- The ability to create persistent cookies against the hooked browser.
- Support for targeting a range of different browsers and operating systems.

## Where it fits in an attack chain

Lecture places BeEF as a **follow-up** step after initial reconnaissance with tools like [[nikto]] or OpenVAS — those find the vulnerable surface (e.g. an XSS hole), and BeEF is what you use once you can actually get JavaScript running in a victim's browser through it.

## See also

- [[Cross-Site Scripting (XSS)]]
- [[nikto]]
- Reading: [[Week 04 - The Wild Wide Web]]
