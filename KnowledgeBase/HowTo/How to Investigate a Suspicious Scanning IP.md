# How to Investigate a Suspicious Scanning IP

> [!NOTE]
> **Goal**
> Decide whether a source IP showing up in your logs (e.g. in [[psad]] output) is a real attacker or a benign scanner — a scan by itself is **not** automatically an attack.

## Steps

1. **Look up ownership and abuse contact:**
   ```bash
   whois <attacker-ip>
   ```

2. **Fingerprint the host itself** — many scanning/research hosts don't respond to ICMP, so disable ping and keep it fast:
   ```bash
   nmap -sT -T3 -Pn -F <attacker-ip>
   ```

3. **Check reverse DNS** — this alone often names known research scanners outright:
   ```bash
   dig -x <attacker-ip>
   ```

4. **Cross-check against reputation sources** — Shodan, AbuseIPDB, and a plain search-engine query on the IP.

## Interpreting what you find

| Signal | Likely attacker | Likely benign scanner |
|---|---|---|
| Scan breadth | Sweeps many ports | Single/low-rate connection |
| Targets probed | Exploits, admin panels | Nothing specific |
| Reputation | Poor / listed on abuse databases | Clean |
| Hosting | Bulletproof / shady hosting | Known research org (Shodan, Censys, Shadowserver, university) |
| Reverse DNS | Generic/none | Often explicitly names the scanning service |

## See also

- [[psad]] · [[nmap]] · [[Honeypot]]
- Lab: [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
