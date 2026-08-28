# Honeypot

A deliberately exposed service or host whose purpose is to **be probed**, so defenders can
observe attacker behaviour. It has no legitimate users, so *any* traffic to it is suspicious
by definition — that makes it a high-signal, low-noise source of intelligence.

## Why it works
- No real users → no false positives to filter out.
- Reveals attacker **intent**, not just presence: the exact paths, payloads, and exploits they
  send, beyond what **[psad](Tools/psad)** (scan detection) or a bare port log shows.

## Low- vs high-interaction
- **Low-interaction:** simulates just enough of a service to capture the first request (e.g. a
  small HTTP listener that logs method/path/headers/body). Safe, easy, limited depth.
- **High-interaction:** a real (sandboxed) service attackers can partly exploit — richer data,
  higher risk. Overkill for this lab.

## Practical notes (Lab 02)
- Pick one port (80/HTTP is easiest), open it in **[ufw](Tools/ufw)**, and log the **full**
  request. `python3 -m http.server` logs only the request line — insufficient.
- Present a convincing banner (e.g. a fake `Server:` header) so automated attackers send their
  full payload instead of giving up.
- Run **[tcpdump](Tools/tcpdump)** on the same port to also capture non-HTTP / malformed bytes
  an HTTP parser rejects.
- Typical HTTP finds: probes for `/.env`, `/wp-admin`, phpMyAdmin, `/boaform`, shell-upload
  `POST`s, unusual User-Agents.

## Safety
Only expose a honeypot on a host you are authorised to test, and keep it isolated — an exposed
service is still a service. See **[Getting Started/Safety & Ethics](Getting-Started/Safety-and-Ethics)**.

## See also
- **[Concepts/Attack-Surface](Concepts/Attack-Surface)** ·
  **[Concepts/Intrusion-Detection](Concepts/Intrusion-Detection)** ·
  **[Tools/tcpdump](Tools/tcpdump)**
