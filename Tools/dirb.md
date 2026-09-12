# dirb

A web content scanner that **brute-forces URLs** from a wordlist to discover hidden files, directories, and admin panels that are not linked from any visible page. Complements manual navigation and `nmap`'s `http-enum` script.

> Only use against systems you are authorised to test. See **[Safety & Ethics](Getting-Started/Safety-and-Ethics)**.

---

## Basic usage

```bash
dirb http://<target>/
dirb http://<target>/ -f            # fine-tune false-positive detection
dirb http://<target>/ <wordlist>    # use a custom wordlist
```

| Flag | What it does |
|------|-------------|
| `-f` | Fine-grained false-positive detection |
| `-o <file>` | Save results to a file |
| `-a <agent>` | Set a custom User-Agent string |
| `-z` | Add a millisecond delay between requests (stealth) |
| `-X <ext>` | Append file extensions (e.g. `.php,.html,.bak`) |

---

## Default wordlist location

```bash
/usr/share/dirb/wordlists/common.txt
```

This list contains thousands of common directory and file names found across web applications.

---

## Typical output

```
---- Scanning URL: http://<target>/ ----
+ http://<target>/admin.php     (CODE:200|SIZE:1234)
+ http://<target>/login.php     (CODE:200|SIZE:890)
+ http://<target>/robots.txt    (CODE:200|SIZE:45)
==> DIRECTORY: http://<target>/dir/
+ http://<target>/info.php      (CODE:200|SIZE:2048)
```

---

## What to do with the output

- Compare against `nmap --script http-enum` results — both should agree on interesting paths.
- Visit every 200-response path manually.
- Pay attention to backup files (`.bak`, `.old`, `.orig`) — they often contain credentials or source code.
- Directory listings (`==> DIRECTORY`) may expose file browsers if Apache `Options -Indexes` is not set.

---

## Security use

| Role | Use |
|------|-----|
| **Attacker** | Discover admin panels, upload forms, config files, hidden API endpoints, and database backups not linked from the main site |
| **Defender** | Run dirb against your own app to audit what is publicly reachable; remove or protect everything that should not be |

---

## See also

- **[Tools/nmap](Tools/nmap)** — `--script http-enum` does a similar scan via NSE scripts
- **[Labs/Lab-03-Web-SQLi-and-Reverse-Shell](Labs/Lab-03-Web-SQLi-and-Reverse-Shell)** — dirb used alongside nmap
- **[Concepts/Attack-Surface](Concepts/Attack-Surface)** — every discovered path is part of the surface
