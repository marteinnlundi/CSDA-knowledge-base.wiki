# mitmproxy

[mitmproxy](https://mitmproxy.org/) is an open-source, scriptable [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)|man-in-the-middle]] proxy — the tool recommended in lecture for WWW traffic monitoring. Older equivalents mentioned alongside it: `sslsniff`/`sslstrip`, the MITMf framework, and the commercial Burp Suite / Telerik Fiddler.

> [!WARNING]
> **Everything is intercepted while it's running**
> While mitmproxy is active, **all** normal web traffic through the configured proxy is intercepted — not just traffic to a chosen target. Turn it off when you're done.

## Setup workflow (from the lecture slides)

1. Check online for any setup changes since these slides were written — proxy/cert tooling changes over time.
2. Set a default proxy for your browser (e.g. via the Linux Network Settings → Proxy panel for Chrome).
3. Recommended browsers: Google Chrome or Firefox.
4. Start the tool:
   ```bash
   mitmproxy
   ```
5. In the browser, visit `http://mitm.it` — this shows the mitmproxy CA certificate list. Download and install the certificate for your platform/browser. (Chrome may flag the download as "insecure" — unblock it from the downloads menu.)

## macOS: launch Chrome through the proxy

```bash
open -a "Google Chrome" --args --proxy-server="http://localhost:8080"
```

## See also

- [[How to Set Up mitmproxy]]
- [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]] · [[SSL Stripping and HSTS Bypass]]
- [[delorean]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
