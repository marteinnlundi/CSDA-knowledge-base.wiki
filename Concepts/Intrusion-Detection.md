# Intrusion Detection (and Prevention)

Detecting — and sometimes automatically blocking — malicious activity against a host or
network. This lab uses several complementary layers rather than one tool.

## Detection approaches
- **Signature-based:** match known-bad patterns (e.g. **[psad](Tools/psad)** scan signatures).
  Precise on known threats, blind to novel ones.
- **Behavioural / anomaly-based:** baseline "normal", then alert on deviation (odd cron
  entries, unexpected listeners, new accounts). Better against
  **[Living off the Land](Concepts/Living-off-the-Land)**, more false positives.

## Detection vs prevention
- **IDS (detect):** raises alerts — **[psad](Tools/psad)**, **[tcpdump](Tools/tcpdump)**
  analysis, log review.
- **IPS (prevent):** acts automatically — **[fail2ban](Tools/fail2ban)** bans offending IPs,
  **[ufw](Tools/ufw)** enforces the rules.

## The layers in this lab
| Layer | Tool | What it gives |
|-------|------|---------------|
| Firewall + logging | **[ufw](Tools/ufw)** | control + the log data others read |
| Scan detection | **[psad](Tools/psad)** | early warning of reconnaissance |
| Raw traffic | **[tcpdump](Tools/tcpdump)** | ground-truth packets/payloads |
| Auto-ban | **[fail2ban](Tools/fail2ban)** | blocks repeat offenders |
| Intent capture | **[Honeypot](Concepts/Honeypot)** | what attackers actually send |

## Key caveat
A detection is a lead, not a verdict. **A scan is not automatically an attack** — corroborate
a flagged IP (`whois`, reverse DNS, Shodan, google) before acting on it.

## See also
- **[Concepts/Attack-Surface](Concepts/Attack-Surface)** ·
  **[Concepts/APT](Concepts/APT)** · **[Labs/Lab-02-Monitoring-and-Honeypots](Labs/Lab-02-Monitoring-and-Honeypots)**
