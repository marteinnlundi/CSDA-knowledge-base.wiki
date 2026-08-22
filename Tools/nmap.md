# nmap

Network mapper: host discovery, port scanning, service/OS fingerprinting.

### Aggressive scan
```text
nmap -A -T4 <target-ip>
```
**What it does:** `-A` enables OS detection, version detection, script scanning, and traceroute;
`-T4` sets a faster timing template.
**Security use:** enumerate a target's exposed services and versions — the core of recon and of
defensive attack-surface review.

### Notes
- Only scan hosts you are authorised to scan (**[Safety & Ethics](Getting-Started/Safety-and-Ethics)**).
- Some setups grant nmap elevated capabilities via `setcap` instead of running it as root; check
  local docs for the correct privileged-scan invocation.
- **Detection / defence:** scans are noisy and detectable (IDS/IPS, connection logs). Rate and
  timing options change how loud a scan is.
