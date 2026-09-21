# delorean

`delorean` is a time-manipulation tool built to spoof [NTP](https://en.wikipedia.org/wiki/Network_Time_Protocol) responses — it is listed in lecture among the "Proxy Based Toolz" alongside [[mitmproxy]] and paired directly with the [[HTTP Strict Transport Security (HSTS)|HSTS]] defence slide.

## What it's for

[[HTTP Strict Transport Security (HSTS)|HSTS]] stops [[SSL Stripping and HSTS Bypass|SSL stripping]] by forcing HTTPS-only for a `max-age` window. Because that window is enforced by the victim's own local clock, an attacker who can man-in-the-middle the victim's **unauthenticated** NTP time sync can jump their clock forward past `max-age`, expiring the HSTS policy early — after which SSL stripping works again.

The technique is called **"time skimming"**: many small forward jumps chained together, to get past OS-level limits on how far a single NTP correction is allowed to move the clock. Per the assigned reading (Selvi, Black Hat EU 2014): Windows was the hardest target (weekly sync interval, correction caps), while Safari resisted entirely because it uses a static, preloaded HSTS list rather than trusting `max-age` alone.

> [!NOTE]
> **Source note**
> The lecture slides only name `delorean` and juxtapose it with HSTS — the detailed mechanics above (time skimming, per-jump OS limits, Windows vs. Safari behaviour) come from the assigned reading, not the lecture itself.

## See also

- [[HTTP Strict Transport Security (HSTS)]] · [[SSL Stripping and HSTS Bypass]]
- [[mitmproxy]] · [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
- Use case: [[Defeating SSL in Practice - The Original sslstrip Test]]
