# LAMP Stack

> [!NOTE]
> **TLDR**
> [LAMP](https://en.wikipedia.org/wiki/LAMP_(software_bundle)) is shorthand for the classic software stack behind a "modern" website: **L**inux (OS), **A**pache (web server), **M**ySQL (database), **P**HP (page language) — often with JavaScript for the client side.

## Why it's the default assumption

This course's web-attack material (SQL injection, shell injection, session/cookie attacks) is framed against a LAMP-style site by default: a Linux-hosted [Apache web server](https://en.wikipedia.org/wiki/Apache_HTTP_Server) talking to a MySQL database via PHP. Knowing the stack tells you where to look — SQL injection targets the M, shell injection targets whatever the web server can execute, and both usually arrive through form input the P layer didn't sanitise.

## See also

- [[SQL Injection]] · [[Shell Command Injection]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
