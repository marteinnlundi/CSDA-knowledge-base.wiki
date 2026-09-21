# Lab 02 — Firewall Monitoring, IDS and Honeypots

> [!NOTE]
> **Goal**
> On an internet-exposed VM reached through a [[Jump Host]], install and configure defensive monitoring, then deliberately open a port to observe what real attackers send it. Covers firewall logging with [[ufw]], a port-scan detector ([[psad]]), intrusion prevention ([[fail2ban]]), packet capture ([[tcpdump]] + Wireshark), and a [[Honeypot]].

> [!WARNING]
> **Placeholders only**
> This page uses `<jump-host-ip>`, `<target-ip>`, `<user>`, `<port>`, `<attacker-ip>` in place of real infrastructure addresses and accounts.

May be done in groups of up to 2.

## Setup

The target machine only accepts SSH from the jump host initially. **Change the default account password immediately** — this host is fully exposed to the internet:

```bash
ssh <user>@<target-ip> -J <user>@<jump-host-ip>   # ProxyJump in one command, via the jump host
passwd                                             # change the default password now
```

Default compilers/interpreters are pre-installed on this VM *specifically for this lab*. On a real exposed host that would be a bad idea — see the note below.

## Why compilers on an exposed host are dangerous

Pre-installed dev tools hand an attacker capability they'd otherwise have to smuggle in themselves:

- **Compile exploits on-target** — a low-privilege foothold can build a local privilege-escalation exploit in place, instead of cross-compiling and transferring a matching binary.
- **[[Living off the Land]]** — interpreters can run malicious scripts, spawn reverse shells, and pull further payloads using "trusted" tooling, evading signature-based defences.
- **A bigger [[Attack Surface]]** — more software means more bugs and more reusable tools available to whoever gets in.

A hardened host ships minimal: no compilers or interpreters it doesn't strictly need.

## 1. Firewall baseline — ufw

Check the starting policy:

```bash
sudo ufw status
```

Turn on logging so [[psad]] has data to read:

```bash
sudo ufw logging on
sudo ufw logging medium
sudo ufw reload
```

> [!TIP]
> **Rule ordering matters**
> Firewall rules are evaluated top to bottom, first match wins. A *specific* allow rule must sit **above** a *general* deny rule — if a blanket deny for port 22 is listed first, it matches every SSH packet and a later, more specific allow rule for the jump host is never reached. **Specific before general**, always.

## 2. Port-scan detection — psad

```bash
sudo apt-get install psad
sudo nano /etc/psad.conf        # set HOSTNAME correctly
sudo systemctl status psad      # start it if it isn't running
sudo psad --sig-update          # update the signature database
```

Test it from a *different* machine — either the jump host or your own — with an nmap scan of your host. If it's configured correctly, `psad -Status` should show the scan, and logs will appear under `/var/log/psad/`.

```bash
psad -Status
```

It may take a few minutes for scans and probes to accumulate in `/var/log/psad/`. **A scan by itself is not necessarily an attack** — not every IP that shows up there is malicious.

## 3. Packet capture — tcpdump + Wireshark

To see all traffic reaching the host, excluding your own SSH session and noisy ARP chatter:

```bash
tcpdump -i any -nn -X 'not tcp port 22 and not arp'
```

Capture a few minutes of traffic to a file and inspect it with [Wireshark](https://www.wireshark.org/):

```bash
tcpdump -i any -nn -w capture.pcap 'not tcp port 22 and not arp'
```

## 4. Intrusion prevention — fail2ban

This is the tool that was banning people's IPs in Lab 01.

```bash
sudo apt-get install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local   # never edit jail.conf directly
sudo nano /etc/fail2ban/jail.local                         # increase bantime to 200 hours
fail2ban-client status
```

There's more configuration needed beyond the ban time — e.g. a jail that blocks repeated scans across *any* port, not just SSH.

## 5. Honeypot — capture what attackers actually send

For the rest of the lab, pick a single port on your machine — port 80 (HTTP) is the easiest — and find out exactly what attackers send to it. As time passes, `psad -Status` will show more and more detail about the traffic hitting it.

A minimal [[Honeypot]] approach: run a simple script or web page on the chosen port and log *everything* it receives (not just the request line — a plain `python3 -m http.server` only logs that much, which isn't enough to see what's actually being sent). Run [[tcpdump]] on the same port at the same time to catch anything the application-level logger doesn't parse.

Summarise what you find: which source IPs hit the port, and what paths/payloads they probe for (common finds: `/`, `/robots.txt`, `/.env`, `/wp-admin`, phpMyAdmin paths, shell-upload `POST` requests, odd `User-Agent` strings).

## Classifying a source IP — attacker or benign scanner?

For any IP that shows up in `/var/log/psad/`, investigate before labelling it:

```bash
whois <attacker-ip>                    # owner, network, abuse contact
nmap -sT -T3 -Pn -F <attacker-ip>      # -Pn: attacker hosts often block ping
dig -x <attacker-ip>                   # reverse DNS — often names research scanners
```

- **Likely attacker:** sweeps many ports, probes for exploits/admin panels, poor reputation, bulletproof/shady hosting.
- **Likely benign:** a single low-rate connection, or a known research scanner (Shodan, Censys, Shadowserver, a university) — reverse DNS or whois usually names them.

## Takeaways

- **Firewall rule order is security-critical** — first match wins, so a specific allow must come before a general deny.
- **Minimal software means a smaller [[Attack Surface]]** — compilers and interpreters on an exposed host help the attacker, not just you.
- **Detection layers each do something different:** psad reads firewall logs for scans, tcpdump/Wireshark give you the raw packets, fail2ban actively bans, and a honeypot reveals *intent* — what an attacker actually sends, not just that they knocked.
- **A scan is not automatically an attack** — always corroborate before treating a source IP as malicious.

## See also

- [[ufw]] · [[psad]] · [[fail2ban]] · [[tcpdump]] · [[Honeypot]]
- [[Jump Host]] · [[Attack Surface]] · [[Living off the Land]]
- Reading: [[Week 02 - Scanners Live in Vain]]
- Previous lab: [[Lab 01 - Linux Command Line and Living off the Land]] · Next lab: [[Lab 03 - Web App, SQL Injection and Reverse Shell]]
