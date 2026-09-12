# searchsploit

A command-line search tool for the **Exploit-DB** database — a local, offline copy of publicly known exploits. Lets you quickly check whether a discovered service version has a published exploit without needing internet access.

> Only use found exploits against systems you are authorised to test. See **[Safety & Ethics](Getting-Started/Safety-and-Ethics)**.

---

## Basic usage

```bash
searchsploit <software> <version>
searchsploit OpenSSH 7.4
searchsploit apache 2.4
searchsploit wordpress 5.8
```

---

## Common flags

| Flag | What it does |
|------|-------------|
| `-t` | Search title only (fewer false positives) |
| `-w` | Show the URL on exploit-db.com instead of local path |
| `-x <path>` | Examine (read) an exploit file |
| `-m <path>` | Mirror (copy) an exploit to current directory |
| `--update` | Update the local exploit-db copy |

---

## Typical workflow (Lab 03)

1. **Discover the service version** with nmap:
   ```bash
   nmap -A -T4 -sT <target>
   # → 22/tcp open  ssh  OpenSSH 7.4
   ```

2. **Search for exploits** against that version:
   ```bash
   searchsploit OpenSSH 7.4
   ```

3. **Interpret results:**
   - "No Results" → this service is not the entry point; look elsewhere (e.g. the web app).
   - Results found → read the exploit with `-x`, understand its requirements, decide if applicable.

4. **Copy a relevant exploit to examine it:**
   ```bash
   searchsploit -m exploits/linux/remote/45233.py
   ```

---

## Database location

The local exploit database lives at:

```
/usr/share/exploitdb/
```

Exploit files themselves are under `/usr/share/exploitdb/exploits/`.

---

## Security use

| Role | Use |
|------|-----|
| **Attacker / Pentester** | Rapidly check whether a discovered software version has a known exploit — saves manual CVE research |
| **Defender** | Audit all software versions in your environment against searchsploit; any hit is a patching priority |

---

## See also

- **[Tools/nmap](Tools/nmap)** — discovers the version numbers that searchsploit checks
- **[Labs/Lab-03-Web-SQLi-and-Reverse-Shell](Labs/Lab-03-Web-SQLi-and-Reverse-Shell)** — searchsploit used for SSH version check
- **[References/Information-Sources](References/Information-Sources)** — CVE/NVD databases for further research
