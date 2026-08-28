# Lab 02 — Firewall Monitoring, IDS & Honeypots

**Goal:** on an internet-exposed VM reached through a **[jump host](Concepts/Jump-Host)**,
install and configure defensive monitoring, then *deliberately* open a port to observe what
real attackers send. Covers firewall logging (**[ufw](Tools/ufw)**), a port-scan detector
(**[psad](Tools/psad)**), intrusion prevention (**[fail2ban](Tools/fail2ban)**), packet
capture (**[tcpdump](Tools/tcpdump)** + Wireshark), and a **[honeypot](Concepts/Honeypot)**.

> Placeholders only — no real IPs, accounts, or credentials on this page. Use
> `<jump-host-ip>`, `<target-ip>`, `<attacker-ip>`, `<user>`, `<port>`.

> The course encourages using AI as a tutor for parts of this lab (ufw tuning, psad
> debugging, fail2ban rules, building the honeypot). Verify its output — treat it as a
> guide, not gospel.

## Access model
Target is reachable only *through* the bastion. Change the default password immediately —
the host is fully exposed.
```bash
ssh <user>@<target-ip> -J <user>@<jump-host-ip>   # ProxyJump in one command
passwd                                             # change the default password NOW
```
See **[Tools/ssh](Tools/ssh)** and **[Concepts/Jump-Host](Concepts/Jump-Host)**.

---

## 1. Firewall baseline & rule ordering — [ufw](Tools/ufw)
Confirm the starting policy:
```bash
sudo ufw status numbered
```
Typical exposed-VM baseline: allow `22/tcp` from the jump host, deny `22/tcp` from
everywhere else.

> **Rule ordering is first-match-wins.** ufw evaluates top → down and stops at the first
> match. A *specific* ALLOW must sit **above** a *general* DENY. If a blanket
> `DENY 22 from Anywhere` is placed first, it matches every SSH packet and the later
> jump-host ALLOW is never reached — you lock yourself out. **Specific before general.**

Turn on logging so **[psad](Tools/psad)** has data to read:
```bash
sudo ufw logging on
sudo ufw logging medium
sudo ufw reload
```

---

## 2. Attack surface note — why compilers on an exposed host are dangerous
The VM ships with `g++`/`python` for this lab only; on a real exposed host that is bad
practice. Pre-installed dev tools **hand the attacker capability they'd otherwise smuggle in**:
- **Compile exploits on-target** — a low-priv foothold can build a local privilege-escalation
  exploit in place instead of cross-compiling and transferring a matching binary.
- **[Living off the Land](Concepts/Living-off-the-Land)** — interpreters run malicious
  scripts, spawn reverse shells, and pull further payloads using "trusted" tooling, evading
  signature-based defences.
- **Bigger [attack surface](Concepts/Attack-Surface)** — more software = more bugs and more
  reusable tools for the attacker.

Hardened hosts ship minimal: no compilers/interpreters they don't strictly need.

---

## 3. Port-scan detection — [psad](Tools/psad)
```bash
sudo apt-get update && sudo apt-get install -y psad
sudo nano /etc/psad.conf         # set HOSTNAME to this VM (see: hostname)
sudo psad --sig-update           # update signature database
sudo systemctl status psad       # start if not running: systemctl start psad
```
Test it — scan from a **different** machine (jump host or your laptop), then confirm on the VM:
```bash
# elsewhere:
nmap -sS -p- <target-ip>
# on the VM:
sudo psad -Status
ls -l /var/log/psad/             # each detected source IP gets a subdirectory
```
Real internet scans accumulate on their own within minutes. **Scanning is not automatically
an attack** — not every IP here is malicious.

---

## 4. Packet capture — [tcpdump](Tools/tcpdump) + Wireshark
Live view, excluding your own SSH session and noisy ARP:
```bash
sudo tcpdump -i any -nn -X 'not tcp port 22 and not arp'
```
Capture to a file, then inspect in Wireshark on your laptop:
```bash
# on VM (Ctrl+C to stop):
sudo tcpdump -i any -nn -w capture.pcap 'not tcp port 22 and not arp'
# on laptop:
scp -J <user>@<jump-host-ip> <user>@<target-ip>:~/capture.pcap .
```
Wireshark filters worth knowing: `http`, `tcp.flags.syn==1 && tcp.flags.ack==0` (bare SYN
scans), `ip.addr == <attacker-ip>`.

---

## 5. Intrusion prevention — [fail2ban](Tools/fail2ban)
Bans IPs that repeatedly misbehave (was the tool locking people out in Lab 01).
```bash
sudo apt-get install -y fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local   # never edit jail.conf directly
sudo nano /etc/fail2ban/jail.local                         # set bantime = 200h
sudo systemctl restart fail2ban
sudo fail2ban-client status
```
Extra config (use AI as a tutor here): enable/define a jail that bans repeated scans across
any port. Verify with `fail2ban-client status <jail>`.

---

## 6. Honeypot — capture what attackers send — [Concept](Concepts/Honeypot)
Pick one port (80/HTTP is easiest), open it, and log the **full** request — method, path,
headers, and body. `python3 -m http.server` only logs the request line, which is not enough.
```bash
sudo ufw allow <port>/tcp && sudo ufw reload
sudo python3 honeypot.py <port>        # logs to honeypot.log + honeypot.jsonl
```
Run tcpdump on the same port alongside it to also catch non-HTTP / malformed junk the HTTP
parser rejects:
```bash
sudo tcpdump -i any -nn -X "tcp port <port>"
```
Summarise findings fast:
```bash
jq -r .src_ip honeypot.jsonl | sort | uniq -c | sort -rn   # hits per source IP
jq -r .path   honeypot.jsonl | sort | uniq -c | sort -rn   # what paths they probe
```
Common HTTP finds: probes for `/`, `/robots.txt`, `/.env`, `/wp-admin`, phpMyAdmin,
`/boaform`, shell-upload `POST`s, and odd User-Agents.

---

## 7. Classifying a source IP — attacker vs benign scanner
For any IP in `/var/log/psad/`, investigate beyond psad before judging:
```bash
whois <attacker-ip>                    # owner, network, abuse contact
nmap -sT -T3 -Pn -F <attacker-ip>      # -Pn: attacker hosts often block ping
dig -x <attacker-ip>                   # reverse DNS — often names research scanners
```
Then cross-check Shodan / AbuseIPDB, and google the IP.
- **Likely attacker:** sweeps many ports, probes for exploits/admin panels, bad reputation,
  bulletproof/shady hosting.
- **Likely benign:** single/low-rate connection, or a known research scanner
  (Shodan, Censys, Shadowserver, university scanners) — reverse DNS/whois usually names them.

---

## Takeaways
- **Firewall rule order is security-critical:** first-match-wins → specific ALLOW before
  general DENY.
- **Minimal software = smaller [attack surface](Concepts/Attack-Surface):** compilers and
  interpreters on an exposed host aid the attacker.
- **Detection layers differ:** psad reads firewall logs for scans; tcpdump/Wireshark give raw
  packets; fail2ban actively bans; a honeypot reveals *intent* (what they actually send).
- **A scan is not an attack** — always corroborate an IP before labelling it malicious.

## See also
- **[Tools/ufw](Tools/ufw)** · **[Tools/psad](Tools/psad)** ·
  **[Tools/fail2ban](Tools/fail2ban)** · **[Tools/tcpdump](Tools/tcpdump)**
- **[Concepts/Honeypot](Concepts/Honeypot)** ·
  **[Concepts/Intrusion-Detection](Concepts/Intrusion-Detection)**
- **[Getting Started/Safety & Ethics](Getting-Started/Safety-and-Ethics)** — only test hosts
  you are authorised to test.
