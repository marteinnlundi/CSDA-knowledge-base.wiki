# Host IDS Tools (OSSEC and Samhain)

**Host-based** Intrusion Detection Systems (HIDS) — they monitor activity on a single machine (file integrity, log events, running processes) and report back to a central server, as distinct from [[Network IDS Tools (Snort, Suricata and Zeek)|network IDS tools]], which watch traffic crossing the wire.

## Tools

| Tool | Notes |
|---|---|
| [OSSEC](https://en.wikipedia.org/wiki/OSSEC) | Host IDS — monitors host activity, reports to a central server. |
| [Samhain](https://en.wikipedia.org/wiki/Samhain_(software)) | Host IDS, with a focus on file integrity checking. |

> [!WARNING]
> **Shared limitation**
> Like the network IDS tools, HIDS products suffer from "too many logs, and too many alarms" — deploying one is only the first step; tuning it down to signal is the real work.

## See also

- [[Network IDS Tools (Snort, Suricata and Zeek)]]
- [[fail2ban]] — a lighter-weight, action-taking alternative used directly in the labs
- [[Attack Surface]]
- Reading: [[Week 02 - Scanners Live in Vain]]
- Lab: [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
