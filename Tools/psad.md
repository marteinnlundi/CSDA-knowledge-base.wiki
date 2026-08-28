# psad (Port Scan Attack Detector)

Reads firewall logs (from **[ufw](Tools/ufw)**/iptables) to detect port scans and suspicious
traffic, then scores and optionally alerts on them. A log-based **intrusion detection** tool.
Source: <https://github.com/mrash/psad>

## Setup
```bash
sudo apt-get install -y psad
sudo nano /etc/psad.conf        # set HOSTNAME to this host (check with: hostname)
sudo psad --sig-update          # update the signature database
sudo systemctl status psad      # start if needed: systemctl start psad
```
Requires firewall logging to be on — see **[ufw](Tools/ufw)** (`ufw logging medium`).

## Reading detections
```bash
sudo psad -Status               # summary: top talkers, scan types, danger levels
ls -l /var/log/psad/            # each detected source IP gets its own subdirectory
```
The `-Status` header shows accumulating traffic detail over time — scan types, packet counts,
and assigned danger levels per source.

## Testing
Scan from a **different** machine, never the host itself:
```bash
nmap -sS -p- <target-ip>        # from jump host or laptop
```
Within minutes real internet scans appear too.

> **Scanning is not automatically an attack.** psad flags scan-like traffic; research
> scanners (Shodan, Censys, Shadowserver) trip it without malicious intent. Corroborate an IP
> (`whois`, reverse DNS, Shodan, google) before labelling it — see the Lab 02 classification
> section.

## Security angle
- **Defender:** early warning of reconnaissance — the recon phase precedes most attacks.
- **Attacker:** stealth/slow scans and decoys aim to stay under psad's thresholds.

## See also
- **[Tools/ufw](Tools/ufw)** — log source · **[Tools/nmap](Tools/nmap)** — what generates the
  scans psad sees · **[Concepts/Intrusion-Detection](Concepts/Intrusion-Detection)**
