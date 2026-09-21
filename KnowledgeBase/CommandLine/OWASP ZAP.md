# OWASP ZAP

[OWASP ZAP](https://en.wikipedia.org/wiki/OWASP_ZAP) (Zed Attack Proxy) is a web-application security testing tool aimed at developers — lecture frames it as a simpler, free alternative to expensive commercial intercepting proxies like Burp Suite or Telerik Fiddler.

## Running it through a jump-host tunnel

Where a target is only reachable through a [[Jump Host]], route ZAP's traffic there via a SOCKS tunnel rather than running it directly on the jump host:

```bash
ssh -D 1080 <jump-host-user>@<jump-host-ip>
```

ZAP should then pick this up automatically (check Settings → Network → Local Servers/Proxies). Run it against the target using the default **Scan Policy**.

## Example exercise (from the labs)

Used to fetch a file (e.g. `/etc/passwd`) via a **file inclusion** vulnerability — an unsanitised `?file=` parameter — and to enumerate which accounts in the recovered password file actually have login access to the target.

## See also

- [[nmap]] · [[nikto]] · [[sqlmap]]
- [[Jump Host]] · [[SQL Injection]]
- Lab: [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
