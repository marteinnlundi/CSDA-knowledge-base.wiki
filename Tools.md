# Tools

Dedicated reference pages for common tools used across labs. Each page covers usage,
flags, and the security context — attacker or defender perspective.

## Pages in this section

- **[ssh](Tools/ssh)** — secure remote shell; standard way to reach lab machines, often via a jump host
- **[netcat (nc)](Tools/netcat)** — raw TCP/UDP utility; used for banners, reverse shells, and file transfer
- **[nmap](Tools/nmap)** — network and port scanner; host discovery and service fingerprinting
- **[dig / nslookup](Tools/dig-nslookup)** — DNS queries; domain enumeration and reconnaissance
- **[ufw](Tools/ufw)** — host firewall front-end; rule ordering and logging
- **[psad](Tools/psad)** — port-scan attack detector; reads firewall logs
- **[fail2ban](Tools/fail2ban)** — bans IPs on repeated failures/scans
- **[tcpdump](Tools/tcpdump)** — packet capture for live inspection or Wireshark
- **[honeypot.py](Tools/honeypot)** — minimal HTTP honeypot; logs full attacker requests (method, path, headers, body)

## See also

- **[Linux Command Reference](Linux)** — built-in Linux commands
- **[Concepts/Jump-Host](Concepts/Jump-Host)** — ssh jump host pattern
- **[Concepts/Reverse-Shell](Concepts/Reverse-Shell)** — how netcat is used in reverse shells
