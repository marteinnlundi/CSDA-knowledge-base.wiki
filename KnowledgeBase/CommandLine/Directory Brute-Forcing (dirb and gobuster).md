# Directory Brute-Forcing (dirb and gobuster)

`dirb` and `gobuster` both brute-force a web server's directory/file structure by requesting paths from a wordlist and checking which ones respond — turning up pages and directories that aren't linked from anywhere on the visible site.

## Quick reference

| Tool | Example | Notes |
|---|---|---|
| `dirb` | `dirb http://<target-ip>/ -f` | `-f` fine-tunes false-positive detection |
| `gobuster` | (mentioned as an alternative to dirb) | Faster, more modern alternative; same underlying idea |

You'll need a reasonably comprehensive wordlist for either tool to be effective — a short or generic list will miss real hidden paths.

## Why this matters

A directory-brute-force pass and an [[nmap]] `http-enum` script scan should generally agree on the interesting paths they find — running both is a useful cross-check. Once a hidden directory turns up, check whether **directory listing** is enabled (an Apache default when there's no `index.*` file and `Options -Indexes` hasn't been disabled) — if it is, the server will render a full file browser for that path.

Always check `robots.txt` too: a `Disallow:` entry is effectively the developer telling you where they hid something.

## See also

- [[nmap]] · [[searchsploit]]
- [[SQL Injection]] · [[Attack Surface]]
- Labs: [[Lab 03 - Web App, SQL Injection and Reverse Shell]] · [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
