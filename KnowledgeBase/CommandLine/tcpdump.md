# tcpdump

[tcpdump](https://en.wikipedia.org/wiki/Tcpdump) captures and displays raw network traffic from the command line. Used in the labs both to watch live traffic on a lab VM and to capture a file for later inspection in [Wireshark](https://www.wireshark.org/).

## Quick reference

| Flag | Effect |
|---|---|
| `-i any` | Capture on all interfaces |
| `-nn` | Don't resolve hostnames or port names (faster, avoids DNS noise) |
| `-X` | Show packet contents in hex and ASCII |
| `-w <file>` | Write captured packets to a file instead of printing them |
| `not tcp port 22 and not arp` | Filter expression — exclude your own SSH session and noisy ARP traffic |

## Example commands

Live view of everything hitting the host except your own SSH session and ARP chatter:

```bash
tcpdump -i any -nn -X 'not tcp port 22 and not arp'
```

Capture the same traffic to a file for offline analysis:

```bash
tcpdump -i any -nn -w capture.pcap 'not tcp port 22 and not arp'
```

Then pull the capture back to your own machine and open it in Wireshark, e.g. over `scp` through the [[Jump Host]].

## See also

- [[ufw]] · [[psad]]
- [[Honeypot]] — tcpdump is used alongside a honeypot to catch anything the application-level logger doesn't parse
- Reading: [[Week 02 - Scanners Live in Vain]]
- Lab: [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
