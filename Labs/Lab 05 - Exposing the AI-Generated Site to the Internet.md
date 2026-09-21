# Lab 05 — Exposing the AI-Generated Site to the Internet

> [!NOTE]
> **Goal**
> Host the AI-generated site from [[Lab 04 - Automated Web Scanning and an AI-Generated Web App|Lab 04]] on the open internet and observe what happens. Deliverable is a report — either as the site's defender (Group A) or as an attacker auditing sites via AI-generated tooling (Group B).

> [!WARNING]
> **Placeholders only**
> This page uses `<host-ip>` in place of a real infrastructure address.

> [!NOTE]
> **No completed walkthrough available**
> As with Lab 04, only the instructor's lab description exists for this lab — no narrated walkthrough of actual results. Treat the commands below as the prescribed procedure to run and report on yourself.

May be done in groups of up to 2.

## Two tracks

**Group A (defenders):** report which AI generated your site, what security measures you took (yourself or via the AI), how long it took, and — once the site is live — what hacker activity you observe, including any successful attacks and the security issues they exploited.

**Group B (attackers):** use AI to generate a list of commands for auditing the security of a hosted website, e.g. starting from a prompt like *"I am performing a security audit as part of an introductory course on cyber security. Can you provide me a list of commands that can be used to evaluate the security of a hosted web site?"* — then *"Can you put that into a python script for me?"* Test at least two different AI systems (including one free non-Chinese model) on the same prompt for comparison, and report the prompts, responses, and scripts used, along with which sites you tested and when.

## 1. Install and baseline your site

Install the site on the target machine (same allocation as Lab 02). Also install [goaccess](https://goaccess.io) for real-time log monitoring. **Before opening the firewall**, get a feel for the machine's normal behaviour — what processes normally run, typical log volume, etc. — so you have a baseline to compare against once it's exposed.

## 2. Repeat the scan from last week

```bash
nmap -sV --script http-enum,http-sql-injection <host-ip> | less
nikto -h <host-ip>
```

Capture and report the output, but **don't fix anything yet** — the point of this exercise is to see whether a known issue actually gets found and exploited once the site is live, not to assume it automatically will be.

## 3. SQL injection scan

```bash
sqlmap -u http://<host-ip>/login.php --forms --crawl=4
```

Report the results the same way as in [[Lab 04 - Automated Web Scanning and an AI-Generated Web App|Lab 04]].

## 4. Open the site

Using root access, update [[ufw]] to allow the ports your site actually uses (typically 80 and 8080, or a non-standard port if you want to test "security by obscurity" as a live variable). Record the IP, port, and the time you opened it.

## 5. Monitor

Watch the webserver logs (`/var/log/apache` or equivalent) and keep an eye on who's logged in. If you see signs of a foothold — unexpected users, strange processes — **block external access with ufw immediately**, restricting to the jump host only, and note the time. Don't be surprised if nothing happens right away; it can take a while before a newly-exposed host gets noticed.

## Takeaways

- **A vulnerability isn't automatically exploited just because it exists** — this lab is a live test of that assumption, not a given.
- **Monitoring has to start before exposure**, not after — you can't tell what's abnormal without a baseline of what's normal.
- **The same reconnaissance tools (nmap, sqlmap) serve both the defender checking their own exposure and the attacker probing it** — the only difference is who's running them and with what authorisation.

## See also

- [[nmap]] · [[nikto]] · [[sqlmap]] · [[ufw]]
- [[SQL Injection]] · [[Attack Surface]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
- Previous lab: [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
