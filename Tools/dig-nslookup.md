# dig / nslookup

DNS lookup tools for recon and troubleshooting.

### dig
```text
dig <domain>
dig <domain> <record-type>
```
**What it does:** queries DNS and returns full records; specify a type (A, MX, TXT, NS, ...).
**Security use:** map a target's DNS footprint — mail servers, subdomains, infrastructure.

### nslookup
```text
nslookup
> set type=A
> server <resolver-ip>
> <domain>
```
**What it does:** interactive DNS queries; switch record type and resolver on the fly.
**Security use:** compare answers across resolvers; quick manual DNS checks.

### Detection / defence
Unusual or high-volume DNS (especially long/encoded subdomains) can indicate DNS tunnelling or
exfiltration — worth monitoring.
