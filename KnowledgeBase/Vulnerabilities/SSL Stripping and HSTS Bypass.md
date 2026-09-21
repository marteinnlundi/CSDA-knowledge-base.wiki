# SSL Stripping and HSTS Bypass

> [!NOTE]
> **TLDR**
> Users reach HTTPS sites through HTTP links more often than they realise. [SSL stripping](https://en.wikipedia.org/wiki/SSL_stripping) exploits exactly that gap — and even [[HTTP Strict Transport Security (HSTS)|HSTS]], the defence built specifically to close it, has a documented bypass of its own.

## SSL stripping

Introduced by Moxie Marlinspike at Black Hat DC 2009. The core observation: a user rarely types `https://` themselves — they follow an `http://` link, a bookmark, or a `302` redirect, and only end up on HTTPS because the *server* upgrades them there. A man-in-the-middle sitting between the victim and that redirect can simply rewrite every `https://` link back to `http://` before it reaches the victim, while the attacker alone speaks real HTTPS to the actual server.

The result: the victim's browser never sees an HTTPS connection at all for that site, so **no certificate warning ever fires** — there's no invalid certificate to warn about, because the victim's side of the conversation was never encrypted in the first place. The attack also strips secure-cookie flags, sessions, and favicons along the way. Marlinspike's related techniques included abusing certificate-chain `basicConstraints` and homograph/IDN look-alike URLs to make forged certificates or domains look legitimate.

In a 24-hour live test, this captured hundreds of real logins, credit card numbers, and PayPal sessions — with no victims noticing anything was wrong.

## HSTS as the fix — and its limits

[[HTTP Strict Transport Security (HSTS)|HSTS]] closes the specific gap SSL stripping relies on: once a browser has seen the `Strict-Transport-Security` header for a domain, it will refuse to make an HTTP connection to that domain at all for the `max-age` window, rewriting every request to HTTPS *before* it leaves the browser — no MitM rewrite opportunity exists.

## Bypassing HSTS — the Delorean technique

> [!NOTE]
> **Source note**
> This bypass mechanism comes from the assigned reading (J. Selvi, Black Hat EU 2014), not from the lecture slides — the lecture only names the `delorean` tool alongside the HSTS topic without walking through the mechanics itself.

Selvi's insight: HSTS's `max-age` is measured against the *client's own clock* — and that clock is usually set via unauthenticated [NTP](https://en.wikipedia.org/wiki/Network_Time_Protocol). If an attacker can MitM the victim's NTP traffic, they can advance the victim's system clock far enough into the future that the HSTS policy's `max-age` window appears to have already expired. Once HSTS "expires," the browser will accept a plain HTTP connection to that domain again — and SSL stripping works as if HSTS was never there.

Because operating systems cap how far a single NTP correction can jump the clock, the [[delorean]] tool uses **"time skimming"** — many small forward jumps chained together — to get past those limits. Windows was found to be the hardest target (weekly sync interval, correction caps); Safari resisted the attack entirely because it ships a static, hardcoded HSTS preload list that doesn't depend on the client ever having seen the header — and therefore doesn't depend on the clock at all.

## Defences

- Serve HSTS with `IncludeSubdomains` and a long `max-age`, and get the domain onto browsers' static HSTS preload lists where possible — removing the clock dependency entirely.
- Authenticate time sync (NTS or equivalent) so a network attacker can't move the client's clock.
- Never issue HTTP links to a domain that should always be HTTPS — remove the initial redirect-from-HTTP step that SSL stripping needs to exist at all.

## See also

- [[HTTP Strict Transport Security (HSTS)]] · [[delorean]] · [[mitmproxy]]
- [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
