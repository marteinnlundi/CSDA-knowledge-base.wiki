# Network Monitoring Tools (Nagios, Zabbix and rrdtool)

General network/server health monitoring platforms — as distinct from [[Network IDS Tools (Snort, Suricata and Zeek)|IDS tools]], which look specifically for intrusions, these watch uptime, load, and performance and raise alarms on abnormal behaviour. Uses [[Simple Network Management Protocol (SNMP)|SNMP]] heavily for polling devices.

## Tools

| Tool | Notes |
|---|---|
| [Nagios](https://en.wikipedia.org/wiki/Nagios) | Core (open source) and XI (commercial). Highly configurable; CLI core plus extensible visualisation add-ons. Good for monitoring servers and raising alarms. |
| [Zabbix](https://en.wikipedia.org/wiki/Zabbix) | Open-source alternative to Nagios. |
| [Prometheus](https://en.wikipedia.org/wiki/Prometheus_(software))/[Grafana](https://en.wikipedia.org/wiki/Grafana) | Open-source metrics collection + visualisation pairing. |
| [Netdata](https://www.netdata.cloud/) | Open-source, real-time performance monitoring. |
| [rrdtool](https://en.wikipedia.org/wiki/RRDtool) | Lightweight round-robin-database tool for graph plotting. |
| Velociraptor | Endpoint monitoring/forensics tool. |
| Paessler PRTG / SolarWinds | Commercial alternatives. |

> [!WARNING]
> **Scaling limitation**
> All of these solutions scale badly with network size — as does the underlying monitoring problem itself. More devices means more noise, not just more coverage.

## See also

- [[Simple Network Management Protocol (SNMP)]]
- [[Network IDS Tools (Snort, Suricata and Zeek)]] · [[Host IDS Tools (OSSEC and Samhain)]] · [[psad]]
- [[Defence in Depth]]
- Reading: [[Week 06 - Defence in Depth]]
