# tcpdump

Command-line packet capture. Displays or saves raw network traffic for live inspection or
later analysis in Wireshark. The go-to tool for *seeing exactly what is on the wire*.

## Common usage
```bash
# Live view, all interfaces, no name resolution, with hex+ASCII payload:
sudo tcpdump -i any -nn -X 'not tcp port 22 and not arp'
```
- `-i any` — all interfaces · `-nn` — don't resolve hosts/ports · `-X` — hex + ASCII payload.
- The filter excludes your own SSH session (`tcp port 22`) and chatty `arp`, so you see only
  the interesting inbound traffic.

## Capture to a file for Wireshark
```bash
sudo tcpdump -i any -nn -w capture.pcap 'not tcp port 22 and not arp'   # Ctrl+C to stop
scp -J <user>@<jump-host-ip> <user>@<target-ip>:~/capture.pcap .        # pull to laptop
```
Open `capture.pcap` in Wireshark. Useful display filters: `http`,
`tcp.flags.syn==1 && tcp.flags.ack==0` (bare SYN scans), `ip.addr == <attacker-ip>`.

## Scope to a honeypot port
```bash
sudo tcpdump -i any -nn -X 'tcp port <port>'
```
Runs alongside a **[honeypot](Concepts/Honeypot)** to catch non-HTTP / malformed bytes an HTTP
parser would reject.

## Security angle
- **Defender:** ground-truth evidence of what a host actually received — headers, payloads,
  scan patterns.
- **Note:** `-w` writes raw packets (for Wireshark); `-X` prints readable hex/ASCII to the
  terminal. Capturing needs root/`CAP_NET_RAW`.

## See also
- **[Tools/psad](Tools/psad)** — log-based detection vs raw packets here
- **[Concepts/Honeypot](Concepts/Honeypot)**
