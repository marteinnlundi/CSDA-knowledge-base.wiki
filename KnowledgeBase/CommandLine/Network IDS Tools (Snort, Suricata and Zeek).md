# Network IDS Tools (Snort, Suricata and Zeek)

Open-source **network** [Intrusion Detection Systems](https://en.wikipedia.org/wiki/Intrusion_detection_system) — they monitor traffic crossing the network for scans, TLS/SSL certificate anomalies, and suspicious HTTP/DNS requests, as distinct from [[Host IDS Tools (OSSEC and Samhain)|host-based IDS tools]], which watch activity on a single machine.

## Tools

| Tool | Notes |
|---|---|
| [Snort](https://en.wikipedia.org/wiki/Snort_(software)) | Signature-based network IDS. |
| [Suricata](https://en.wikipedia.org/wiki/Suricata_(software)) | Signature-based network IDS, multi-threaded. |
| [Zeek](https://en.wikipedia.org/wiki/Zeek) (formerly Bro) | Network traffic analysis framework. |
| Solarwinds | Commercial alternative — noted in lecture as **deprecated**. |

Commercial network IDS products are also available from vendors such as Cisco, Juniper, and McAfee.

> [!WARNING]
> **Every IDS shares the same problem**
> "Too many logs, and too many alarms." Detection coverage is only half the job — triage and tuning are what make an IDS actually useful, rather than just noisy.

## See also

- [[Host IDS Tools (OSSEC and Samhain)]]
- [[psad]] — a lighter-weight port-scan detector layered on firewall logs, used directly in the labs
- [[Attack Surface]]
- Reading: [[Week 02 - Scanners Live in Vain]]
- Lab: [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
