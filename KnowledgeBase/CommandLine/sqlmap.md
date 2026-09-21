# sqlmap

[sqlmap](https://sqlmap.org/) is an automated [[SQL Injection]] tool — lecture describes it plainly as attempting "brute force exploits on web site." It is thorough, but **very detectable**: any site that's actually monitoring traffic will notice and likely block it.

> [!WARNING]
> **Get permission first**
> Only run sqlmap against systems you own or have explicit written permission to test — see the course's Week 1 hazard warning.

## Quick reference

| Flag | Effect |
|---|---|
| `-u <url>` | Target URL |
| `--forms` | Auto-detect and test all HTML form fields on the page |
| `--crawl=<n>` | Follow links up to depth `n` to find more injectable pages |
| `--batch` | Accept all sqlmap's suggested defaults non-interactively |
| `--dbs` | List available databases |
| `-D <db> --tables` | List tables in a given database |
| `-D <db> -T <table> --dump` | Dump the contents of a table |

## Example (from the labs)

```bash
sqlmap -u "http://<target-ip>/login.php" --forms --crawl=4
```

sqlmap will identify the vulnerable parameter and the injection type — often **time-based blind** injection against MySQL, where each bit of extracted data costs a `SLEEP()` round-trip. Expect this to be slow: sqlmap serialises each test and multi-threading is auto-disabled for this injection type.

## Kali alternative for blind injection

**BBQSQL** — a dedicated blind SQL injection exploitation tool available on Kali, useful when sqlmap's automated detection doesn't cleanly identify the injection point.

## See also

- [[SQL Injection]] · [[How to Manually Test for SQL Injection]]
- [[nmap]] · [[nikto]]
- Labs: [[Lab 03 - Web App, SQL Injection and Reverse Shell]] · [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]] · [[Lab 05 - Exposing the AI-Generated Site to the Internet]]
