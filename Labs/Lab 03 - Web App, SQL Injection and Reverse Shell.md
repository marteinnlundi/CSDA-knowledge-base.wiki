# Lab 03 — Web App, SQL Injection and Reverse Shell

> [!NOTE]
> **Goal**
> Walk through scanning a deliberately vulnerable web host ("Wilbur") and getting in: web reconnaissance → SQL injection → credential reuse → privilege escalation → [[Reverse Shell]]. Goal for the lab: obtain root access.

> [!WARNING]
> **Placeholders only**
> This page uses `<target-ip>`, `<jump-host-ip>`, `<user>`, `<db-user>`, `<db-pass>` in place of real infrastructure addresses and accounts.

## Setup

The target ("Wilbur") sits on an internal network reachable only through the [[Jump Host]]. `dirb`, [[sqlmap]], and a `mysql` client are already available on the jump host.

```bash
ssh <user>@<jump-host-ip>
```

## 1. Scan for open ports and known vulnerabilities — nmap

```bash
nmap --script vuln -A -T4 -sS <target-ip>
```

This runs an aggressive, fast scan across a common port range and reports known vulnerabilities against whatever it fingerprints. See [[nmap]].

## 2. Search for public exploits — searchsploit

[[searchsploit]] searches a consolidated local copy of the Exploit-DB database. Try it against the OpenSSH version the scan found:

```bash
searchsploit <search-term>
```

## 3. Brute-force the web directory structure — dirb

```bash
dirb http://<target-ip>/ -f
```

You'll need a reasonable wordlist. This can also be run from your own machine if you set up a jump-host tunnel, using `dirb`, [[Directory Brute-Forcing (dirb and gobuster)|gobuster]], or similar.

## 4. Check robots.txt

```bash
curl http://<target-ip>/robots.txt
```

`robots.txt` tells crawlers what *not* to index — which is exactly the kind of hint an attacker wants. A `Disallow:` entry for a path is effectively an announcement that something's there.

## 5. Enumerate whatever dirb turned up

Using `dirb`, you should find a hidden part of the site containing a PHP login page — a surprisingly common setup. We already know from the nmap scan that there's a MySQL database behind it.

## 6. SQL injection — sqlmap

There are many ways to do [[SQL Injection]] manually, but the fast, brute-force route — and one that **will** get you detected and blocked on any site that's actually monitoring — is [[sqlmap]]:

```bash
sqlmap -u "http://<target-ip>/login.php" --forms --crawl=4
```

`--forms` auto-detects and tests form fields; `--crawl=4` follows links to find more injectable pages. Use this to recover the site's users and passwords.

## 7. Direct database access (optional)

If you want to inspect the database directly rather than going purely through sqlmap:

```bash
mysql -h <target-ip> -u <db-user> -p<db-pass>
```

## 8. Get root

The final goal is `sudo`/root access on the target. There are several routes in — a reverse PHP shell, or leveraging the SQL injection further. Common patterns worth checking:

- **Credential reuse:** web-app passwords stored in plaintext and reused for OS-level accounts — a classic [[Lateral Movement]] technique. Try any account whose name matches the target hostname first.
- **Sudo misconfiguration:** `sudo -l` — if it comes back with something like `(ALL : ALL) ALL`, no exploit is needed at all, that account already has root.

```bash
sudo -l
sudo -i          # if permitted, open a root shell directly
whoami           # confirm: root
```

If a direct path isn't obvious, set up a [[Reverse Shell]] via [[netcat]] once you have any form of command execution on the target.

**Optional:** run [[OWASP ZAP]] against the site for an automated pass alongside the manual work above.

## Takeaways

- **Directory listing and hidden paths are trivially discoverable** once you know to look — `robots.txt` and directory brute-forcing both point straight at them.
- **SQL injection doesn't require visible output to be exploitable** — even blind/time-based injection can be automated with [[sqlmap]].
- **Plaintext password storage turns one database dump into a full compromise** if those same passwords are reused for OS accounts.
- **Over-permissive `sudo` configuration is equivalent to giving an account root from the start** — the Principle of Least Privilege means accounts should only be able to run the specific commands they actually need.

## See also

- [[nmap]] · [[searchsploit]] · [[Directory Brute-Forcing (dirb and gobuster)|dirb / gobuster]] · [[sqlmap]] · [[netcat]] · [[OWASP ZAP]]
- [[SQL Injection]] · [[Reverse Shell]] · [[Lateral Movement]] · [[Jump Host]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
- Previous lab: [[Lab 02 - Firewall Monitoring, IDS and Honeypots]] · Next lab: [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
