# Simple Network Management Protocol (SNMP)

> [!NOTE]
> **TLDR**
> [SNMP](https://en.wikipedia.org/wiki/Simple_Network_Management_Protocol) is the industry-standard protocol for centralised network device monitoring and control — and, per the lecture, has itself been a recurring source of security issues since at least the "Ten Security Threats" report in 2000.

## Definition

The standard protocol required for centralised network management — polling and configuring switches, routers, and other network equipment from a single management station. Supports automatic device discovery.

## Versions

Now at **version 3**, which added security, encryption, and remote configuration that earlier versions lacked — SNMPv1/v2c sent community strings (effectively passwords) in plaintext, which is why the protocol has a long history as an attack vector in its own right.

## Why it matters here

Used by network monitoring platforms — see [[Network Monitoring Tools (Nagios, Zabbix and rrdtool)]] — but the same query/control interface that makes centralised management possible is also attack surface if left on default community strings or an older protocol version.

## See also

- [[Network Monitoring Tools (Nagios, Zabbix and rrdtool)]]
- [[Attack Surface]]
- Reading: [[Week 06 - Defence in Depth]]
