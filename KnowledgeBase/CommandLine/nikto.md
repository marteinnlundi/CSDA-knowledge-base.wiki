# nikto

[Nikto](https://en.wikipedia.org/wiki/Nikto_(vulnerability_scanner)) is a web-server vulnerability scanner, typically run alongside [[nmap]] to cross-check findings — the two tools do overlapping reconnaissance work but surface different results, which is why the labs in this course run both against the same target.

## Quick reference

```bash
nikto -h <target-ip>
```

## Where it's used in this course

Paired directly with an nmap scan against the same host, e.g.:

```bash
nmap -sV --script http-enum,http-sql-injection <target-ip> | less
nikto -h <target-ip>
```

Nikto is also listed as one of the initial-scouting tools (alongside OpenVAS) that a follow-up tool like [[BeEF]] builds on once a vulnerable surface (e.g. an [[Cross-Site Scripting (XSS)|XSS]] hole) has been identified.

## See also

- [[nmap]] · [[OWASP ZAP]] · [[BeEF]]
- [[Attack Surface]]
- Labs: [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]] · [[Lab 05 - Exposing the AI-Generated Site to the Internet]]
