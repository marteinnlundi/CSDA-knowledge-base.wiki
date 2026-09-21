# HTTP Strict Transport Security (HSTS)

> [!NOTE]
> **TLDR**
> [HSTS](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) is a response header — `Strict-Transport-Security` — that tells a browser to only ever use HTTPS for a site. It was built specifically as a response to [[SSL Stripping and HSTS Bypass|SSL stripping]].

## How it works

The site sends the header once, over an already-secure connection (HTTPS must already be working before HSTS can be turned on):

```text
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

- **`max-age`** — how long, in seconds, the browser should enforce HTTPS-only for this site after seeing the header.
- **`includeSubDomains`** — extends the policy to every subdomain, not just the exact host that sent it.

While the policy is active, the browser refuses to load the site over plain HTTP at all, and rejects self-signed or otherwise abnormally-signed certificates rather than just warning about them. Per [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797), a compliant browser gives the user **no way to click through and bypass this** — though Chrome has an undocumented typed bypass (`thisisunsafe`) on the warning page.

## How it gets defeated anyway

HSTS assumes the browser's clock can be trusted. It can't, if an attacker can spoof the machine's time sync: **[[SSL Stripping and HSTS Bypass]]** covers the "Delorean" technique, which MiTMs a victim's unauthenticated NTP sync to jump their clock forward past the `max-age` window, expiring the policy early — after which SSL stripping works again. See the **[[delorean]]** tool page for the practical side.

Two more practical gaps:
- HSTS is a *browser* policy — non-browser clients (scripts, apps making their own HTTP requests) don't have to honour it at all.
- A forgotten subdomain not covered by `includeSubDomains` can act as a way back in.

## See also

- [[SSL Stripping and HSTS Bypass]] · [[delorean]]
- [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
