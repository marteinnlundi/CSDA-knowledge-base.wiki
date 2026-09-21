# How to Set Up mitmproxy

> [!NOTE]
> **Goal**
> Get [[mitmproxy]] intercepting your own browser traffic so you can inspect (or modify) HTTPS requests in transit. This is the setup procedure; see the [[mitmproxy]] CommandLine page for scripting/filtering flags.

## Steps

1. **Check for setup changes.** Proxy/certificate installation flows shift between browser and OS versions — check current docs before assuming these exact steps still match.

2. **Pick a supported browser.** Google Chrome or Firefox are recommended.

3. **Set your browser's proxy.** On Linux/Chrome, this is done via the system Network Settings proxy panel, pointed at the port mitmproxy will listen on. On macOS, you can instead launch Chrome directly with a proxy flag:
   ```bash
   open -a "Google Chrome" --args --proxy-server="http://localhost:8080"
   ```

4. **Start mitmproxy:**
   ```bash
   mitmproxy
   ```

5. **Install the mitmproxy CA certificate.** With the proxy active, visit:
   ```text
   http://mitm.it
   ```
   in the proxied browser. This serves the mitmproxy CA certificate list — download and install the one matching your OS/browser. Chrome may flag the download itself as "insecure" (since it's an unrecognised, locally-generated cert authority) — unblock it from the browser's downloads menu to proceed.

> [!WARNING]
> **All traffic is intercepted**
> Once mitmproxy is running and the proxy is set, **every** normal web request from that browser passes through it — not just the site you're actually interested in. Turn the proxy off when you're done.

## See also

- [[mitmproxy]] — flag reference and scripting.
- [[Man-in-the-Middle Attacks (ARP, DNS and DHCP Spoofing)]] · [[SSL Stripping and HSTS Bypass]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
