# Lab 04 — Automated Web Scanning and an AI-Generated Web App

> [!NOTE]
> **Goal**
> Part 1: test the "Wilbur" site from [[Lab 03 - Web App, SQL Injection and Reverse Shell|Lab 03]] with automated tools, to compare several scanners against each other. Part 2: use AI to generate a small web forum application, and assess its security before hosting it — it goes on the open internet next week.

> [!WARNING]
> **Placeholders only**
> This page uses `<target-ip>` and `<jump-host-user>` in place of real infrastructure addresses and accounts.

> [!NOTE]
> **No completed walkthrough available**
> Unlike Labs 01–03, no worked walkthrough for this lab exists in the source material — only the instructor's lab description. The commands below are the **prescribed procedure**, not a narrated "here's what we found." Run them yourself and record your own results.

May be done in groups of up to 2. Install and run the scanning tools from your **own machine**, tunnelling to the jump host over SSH, to keep load off the jump host itself.

## Part 1 — Scanning Wilbur with multiple tools

The idea: scanning a machine means extracting information about its [[Attack Surface]] — what programs are listening, on which ports, which OS-level files/directories exist, which user accounts can reach the machine — and then leveraging what you find. This section runs several different tools that do roughly the same reconnaissance job, so you get a feel for how they differ.

### nmap and nikto

```bash
nmap -sV --script http-enum,http-sql-injection <target-ip> | less
nikto -h <target-ip>
```

Compare the two tools' output. `nmap`'s NSE script engine has 600+ scripts for detailed probing — see the [full list](https://nmap.org/nsedoc/scripts/). See [[nmap]] and [[nikto]].

### OWASP ZAP over a SOCKS tunnel

Set up a SOCKS proxy to the jump host from your own machine:

```bash
ssh -D 1080 <jump-host-user>@<jump-host-ip>
```

Point [[OWASP ZAP]] at that SOCKS proxy (Settings → Network → Local Servers/Proxies should pick it up automatically), then run it against the target using the default Scan Policy. Note what command ZAP used to fetch the password file, and which accounts in it have login access.

### SQL injection — sqlmap

Fetching `/etc/passwd` through a `?file=` parameter is a **file inclusion** attack — the same class of "unsanitised input" problem as SQL injection, just against the filesystem instead of a database. Then try the real thing:

```bash
sqlmap -u http://<target-ip>/login.php --forms --crawl=4
```

Accept sqlmap's suggestions. Note what command it recommends to actually exploit the vulnerable form, and what happens when you run it. See [[SQL Injection]] and [[sqlmap]].

### Reverse shell via an open directory

The nmap scan should indicate a directory that can be listed over HTTP. Browse it with the old-school but still useful `lynx` text browser from the jump host:

```bash
lynx http://<target-ip>/<listed-dir>
```

If a page on the site accepts `POST` requests (file creation/upload) into a directory the web server can also read back, that's a path to planting and triggering a [[Reverse Shell]].

## Part 2 — Build (and defend) an AI-generated site

Using any AI system of your choice, generate a small web application with:

- Account creation, to gain access to a forum
- Password-protected login
- Ability to upload pictures
- Ability to create text postings
- A setup script that copies, installs, and configures the site automatically

Test it on your own laptop, or on the server from [[Lab 02 - Firewall Monitoring, IDS and Honeypots|Lab 02]]. Whichever you use: **make sure the server only accepts connections from the jump host for now** — it goes fully open to the internet in [[Lab 05 - Exposing the AI-Generated Site to the Internet|Lab 05]], so you need a working install script since the deployment target will change.

Write a short report: which AI you used, the prompts you gave it, and a description of the security testing you did against your own site (what you checked, what you found).

## Takeaways

- Running the same reconnaissance job through several tools (nmap, nikto, ZAP) surfaces different things — no single scanner is complete on its own.
- A file-inclusion vulnerability (`?file=` reading `/etc/passwd`) is unsanitised input, structurally the same problem as [[SQL Injection]] — just a different backend being trusted with attacker-controlled data.
- Building something with AI doesn't make it secure by default — the point of Part 2 is to test your own creation the same way you just tested Wilbur.

## See also

- [[nmap]] · [[nikto]] · [[OWASP ZAP]] · [[sqlmap]]
- [[SQL Injection]] · [[Reverse Shell]] · [[Attack Surface]]
- Reading: [[Week 04 - The Wild Wide Web]]
- Previous lab: [[Lab 03 - Web App, SQL Injection and Reverse Shell]] · Next lab: [[Lab 05 - Exposing the AI-Generated Site to the Internet]]
