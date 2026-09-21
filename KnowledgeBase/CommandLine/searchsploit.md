# searchsploit

`searchsploit` searches a consolidated, local copy of the [Exploit Database](https://www.exploit-db.com/) (Exploit-DB) for known, ready-made exploits matching a search term — most commonly a software name and version fingerprinted by an earlier scan.

- Source: [gitlab.com/exploit-database/exploitdb](https://gitlab.com/exploit-database/exploitdb)

## Quick reference

```bash
searchsploit <search-term>
```

For example, after an [[nmap]] scan fingerprints a service version, search for exploits against that exact version:

```bash
searchsploit OpenSSH <version>
```

A "No Results" response is itself informative — it tells you that particular service isn't the likely entry point, and to look elsewhere (e.g. the web application layer instead of SSH).

## See also

- [[nmap]]
- [[SQL Injection]] · [[Windows Privilege Escalation]] · [[Linux Privilege Escalation]]
- Lab: [[Lab 03 - Web App, SQL Injection and Reverse Shell]]
