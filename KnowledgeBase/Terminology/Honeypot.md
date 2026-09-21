# Honeypot

> [!NOTE]
> **TLDR**
> A [honeypot](https://en.wikipedia.org/wiki/Honeypot_(computing)) is a decoy system set up to attract attackers so their behaviour can be observed and studied, without risking real assets.

## Definition

A decoy system set up to attract attackers so their behaviour can be detected and studied, without risking real assets.

## In this course

[[Lab 02 - Firewall Monitoring, IDS and Honeypots|Lab 02]] builds one directly: open a single port (80/HTTP is the easy case) and log the *full* request — method, path, headers, body — not just the request line a plain `python3 -m http.server` would give you. Run [[tcpdump]] alongside it to also catch non-HTTP or malformed traffic the application-level logger would otherwise miss or reject. Over time this reveals common attacker probes: `/robots.txt`, `/.env`, `/wp-admin`, phpMyAdmin paths, shell-upload `POST` requests, and unusual `User-Agent` strings.

## See also

- [[Lab 02 - Firewall Monitoring, IDS and Honeypots]] · [[tcpdump]] · [[psad]]
- [[Attack Surface]]
- Reading: [[Week 02 - Scanners Live in Vain]]
