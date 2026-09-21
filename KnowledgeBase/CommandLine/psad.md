# psad

[psad](https://github.com/mrash/psad) ("Port Scan Attack Detector") reads Linux firewall logs to detect port scans and other suspicious traffic, without needing a full network IDS stack. Used directly in this course's labs on top of [[ufw]].

## Setup

```bash
apt-get install psad
```

Then edit `/etc/psad.conf` and set the correct `HOSTNAME` for the VM, make sure [[ufw]] logging is on (`ufw logging on`, `ufw logging medium`, `ufw reload`), and update the signature database:

```bash
psad --sig-update
systemctl status psad          # start it if it isn't already running
```

## Quick reference

| Command | Effect |
|---|---|
| `psad --sig-update` | Update the attack-signature database |
| `psad -Status` | Show current detection status |
| `systemctl status psad` | Check whether the psad service is running |

## Testing it

Scan the host from a **different** machine (e.g. the [[Jump Host]] or your own laptop):

```bash
# elsewhere:
nmap -sS -p- <target-ip>
# on the target:
psad -Status
```

Detected scans and their source IPs accumulate under `/var/log/psad/` — each source IP that trips a signature gets its own subdirectory.

> [!NOTE]
> **A scan is not automatically an attack**
> Real internet scans accumulate on their own within minutes of exposure. Not every IP that shows up in `/var/log/psad/` is malicious — corroborate with `whois`, reverse DNS, and reputation lookups before labelling a source an attacker. See "How to Investigate a Suspicious Scanning IP".

## See also

- [[ufw]] · [[nmap]] · [[Network IDS Tools (Snort, Suricata and Zeek)]]
- [[Attack Surface]]
- How to Investigate a Suspicious Scanning IP
- Reading: [[Week 02 - Scanners Live in Vain]]
- Lab: [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
