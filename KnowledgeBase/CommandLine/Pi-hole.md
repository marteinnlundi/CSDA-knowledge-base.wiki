# Pi-hole

[Pi-hole](https://pi-hole.net/) is a network-level DNS sinkhole — it acts as the DNS server for every device on a network and refuses to resolve domains on its ad/tracker blocklists, blocking unwanted content for the whole network at once rather than per-device or per-browser. Commonly run on a Raspberry Pi (hence the name), and named in lecture as the go-to **home** network defence solution.

## Why it's a defence, not just an ad blocker

- Blocking happens at DNS resolution time, before a connection to the tracker/ad server is even attempted — no per-app or per-browser extension needed.
- Covers every device on the network, including ones that can't run their own blocker (smart TVs, IoT devices) — directly relevant to the kind of silent data exfiltration described in [[Smart TVs and Voice Assistants Leaking Private Data]].
- Simple enough to be a realistic home/SOHO solution, unlike enterprise [[Deep Packet Inspection (DPI)|DPI]] appliances.

## See also

- [[Smart TVs and Voice Assistants Leaking Private Data]]
- [[Defence in Depth]] · [[Demilitarized Zone (DMZ)]]
- Reading: [[Week 06 - Defence in Depth]]
