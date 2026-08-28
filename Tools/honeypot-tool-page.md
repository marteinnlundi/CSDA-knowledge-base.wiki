# honeypot.py

A minimal HTTP **[honeypot](Concepts/Honeypot)**: listens on a chosen port and logs the
**full** request an attacker sends — source IP/port, method, path, all headers, and body.
Unlike `python3 -m http.server` (which logs only the request line), this captures the parts
that reveal intent. Written for **[Lab 02](Labs/Lab-02-Monitoring-and-Honeypots)**, step 6.

> Only run on a host you are authorised to test. See
> **[Getting Started/Safety & Ethics](Getting-Started/Safety-and-Ethics)**.

## What it does
- Answers every request with a fake `Apache/2.4.41 (Ubuntu)` banner so automated attackers
  send their full payload instead of giving up.
- Writes each request to the console **and** two files:
  - `honeypot.log` — human-readable blocks (good for report screenshots).
  - `honeypot.jsonl` — one JSON object per request (good for grep/`jq`).
- Handles all common HTTP methods and won't crash on malformed bodies.

## Usage
```bash
sudo ufw allow <port>/tcp && sudo ufw reload   # open the port first — see Tools/ufw
sudo python3 honeypot.py                        # defaults to port 80
sudo python3 honeypot.py <port>                 # or any port
```
`sudo` is required for privileged ports (< 1024). Run detached so it survives disconnect:
```bash
sudo nohup python3 honeypot.py <port> > honeypot.stdout 2>&1 &
```
Run **[tcpdump](Tools/tcpdump)** on the same port alongside it to also capture non-HTTP /
malformed bytes the HTTP parser rejects:
```bash
sudo tcpdump -i any -nn -X 'tcp port <port>'
```

## Analysing captures
```bash
tail -f honeypot.log                                 # live readable feed
jq -r .src_ip honeypot.jsonl | sort | uniq -c | sort -rn   # hits per source IP
jq -r .path   honeypot.jsonl | sort | uniq -c | sort -rn   # what paths are probed
jq -r '.headers["User-Agent"] // empty' honeypot.jsonl | sort | uniq -c | sort -rn
```
Common finds: probes for `/`, `/robots.txt`, `/.env`, `/wp-admin`, phpMyAdmin, `/boaform`,
shell-upload `POST`s, and unusual User-Agents.

## The script
```python
#!/usr/bin/env python3
"""
Simple HTTP honeypot (CSDA Lab 02, step 8).

Logs EVERYTHING an attacker sends to the chosen port:
  - source IP and port
  - request method, path, HTTP version
  - all request headers
  - request body (e.g. POST data, uploaded shell payloads)

Output: console + honeypot.log (readable) + honeypot.jsonl (one JSON object per request).
Answers with a fake Apache banner so scanners send their full payload.

Usage:
    sudo python3 honeypot.py            # port 80
    sudo python3 honeypot.py 8080       # any port
Stop with Ctrl+C.
"""

import sys
import json
import datetime
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

LOG_TXT = "honeypot.log"
LOG_JSONL = "honeypot.jsonl"
FAKE_SERVER_BANNER = "Apache/2.4.41 (Ubuntu)"


def timestamp():
    return datetime.datetime.now().isoformat(timespec="seconds")


def record(entry: dict):
    """Write one captured request to console + both log files."""
    block = ["=" * 70,
             f"[{entry['time']}] {entry['src_ip']}:{entry['src_port']}",
             f"{entry['method']} {entry['path']} {entry['version']}"]
    if entry["headers"]:
        block.append("--- headers ---")
        block += [f"{k}: {v}" for k, v in entry["headers"].items()]
    if entry["body"]:
        block.append("--- body ---")
        block.append(entry["body"])
    block.append("")
    text = "\n".join(block)

    print(text, flush=True)
    with open(LOG_TXT, "a") as f:
        f.write(text + "\n")
    with open(LOG_JSONL, "a") as f:
        f.write(json.dumps(entry) + "\n")


class HoneypotHandler(BaseHTTPRequestHandler):
    server_version = FAKE_SERVER_BANNER
    sys_version = ""

    def _capture(self):
        body = ""
        length = self.headers.get("Content-Length")
        if length:
            try:
                body = self.rfile.read(int(length)).decode("utf-8", errors="replace")
            except Exception:
                body = "<unreadable body>"

        entry = {
            "time": timestamp(),
            "src_ip": self.client_address[0],
            "src_port": self.client_address[1],
            "method": self.command,
            "path": self.path,
            "version": self.request_version,
            "headers": {k: v for k, v in self.headers.items()},
            "body": body,
        }
        record(entry)

        message = b"OK\n"
        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(message)))
        self.end_headers()
        self.wfile.write(message)

    def do_GET(self):     self._capture()
    def do_POST(self):    self._capture()
    def do_PUT(self):     self._capture()
    def do_DELETE(self):  self._capture()
    def do_HEAD(self):    self._capture()
    def do_OPTIONS(self): self._capture()
    def do_PATCH(self):   self._capture()

    def log_message(self, fmt, *args):   # silence default logging; we do our own
        return


def main():
    port = int(sys.argv[1]) if len(sys.argv) > 1 else 80
    server = ThreadingHTTPServer(("0.0.0.0", port), HoneypotHandler)
    print(f"[{timestamp()}] Honeypot listening on 0.0.0.0:{port}")
    print(f"Logging to {LOG_TXT} and {LOG_JSONL}. Ctrl+C to stop.\n")
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print(f"\n[{timestamp()}] Stopped.")
        server.server_close()


if __name__ == "__main__":
    main()
```

## Limitations
- Captures **valid-enough HTTP**. Truly malformed / non-HTTP bytes are rejected by the parser
  before logging — pair with **[tcpdump](Tools/tcpdump)** for full coverage.
- Low-interaction: it records the first request but does not emulate a real app, so it won't
  draw out multi-step exploits. Fine for this lab.

## See also
- **[Concepts/Honeypot](Concepts/Honeypot)** · **[Tools/tcpdump](Tools/tcpdump)** ·
  **[Tools/ufw](Tools/ufw)** · **[Labs/Lab-02-Monitoring-and-Honeypots](Labs/Lab-02-Monitoring-and-Honeypots)**
