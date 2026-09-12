# Tools

Dedicated reference pages for tools used across labs. Each page covers what the tool does, key flags and usage patterns, and the security context — attacker or defender perspective.

---

## Remote access & network exploration

| Tool | What it does |
|------|-------------|
| **[ssh](Tools/ssh)** | Secure remote shell — standard way to reach lab machines, often through a jump host |
| **[netcat (nc / ncat)](Tools/netcat)** | Raw TCP/UDP utility — banner grabbing, file transfer, reverse/bind shells |
| **[nmap](Tools/nmap)** | Network and port scanner — host discovery, service fingerprinting, NSE scripts |
| **[dig / nslookup](Tools/dig-nslookup)** | DNS queries — domain enumeration, infrastructure reconnaissance |

---

## Defensive monitoring

| Tool | What it does |
|------|-------------|
| **[ufw](Tools/ufw)** | Host firewall front-end — rule ordering, logging, feeding data to psad |
| **[psad](Tools/psad)** | Port-scan attack detector — reads firewall logs, scores and alerts on scans |
| **[fail2ban](Tools/fail2ban)** | Intrusion prevention — bans IPs that repeatedly fail auth or scan |
| **[tcpdump](Tools/tcpdump)** | Packet capture — raw traffic for live inspection or Wireshark analysis |
| **[honeypot.py](Tools/honeypot-tool-page)** | Minimal HTTP honeypot — logs full attacker requests (method, path, headers, body) |

---

## Web application testing

| Tool | What it does |
|------|-------------|
| **[sqlmap](Tools/sqlmap)** | Automated SQL injection detection and data extraction |
| **[dirb](Tools/dirb)** | Web content brute-forcer — discovers hidden files and directories from a wordlist |
| **[searchsploit](Tools/searchsploit)** | Local offline search of the Exploit-DB database for known exploits |

---

## See also

- **[Linux Command Reference](Linux)** — built-in Linux commands
- **[Concepts](Concepts)** — the techniques these tools implement
- **[Labs](Labs)** — full worked examples using these tools
