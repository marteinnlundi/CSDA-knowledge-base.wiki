# SIEM (Security Information and Event Management)

> [!NOTE]
> **TLDR**
> [SIEM](https://en.wikipedia.org/wiki/Security_information_and_event_management) is centralised log collection plus rules and statistical analysis across an entire network — the enterprise answer to "what is going on everywhere at once?" It gives a whole-network view, and it has a high false-positive rate, which is the problem. Expensive, and usually requires significant staffing (see [[SOC (Security Operations Centre)]]).

## Generations

| Generation | What it was | Characteristics |
|---|---|---|
| **2005 — Gen I, early SIEM** | Combined security information management (SIM) with security event management (SEM) | Very limited; scaled vertically, partial historic data, slow manual ingestion, manual analysis and alerting |
| **2010 — Gen II, big data SIEM** | Built on big-data infrastructure | Scales horizontally, full historic retention, real-time events and threat intelligence in one place, dashboards |
| **2017 — Gen III, automation and ML** | Adds UEBA and SOAR | Unlimited retention, automated ingestion from any source, machine-learning/behavioural threat detection, automated incident response |

## The log flow funnel

A SIEM captures ~100% of log data across the organisation, then whittles hundreds of millions of entries down to a handful of actionable alerts: **gather** (100% of events: capture → filter) → **profile** (~30%: index → analyze) → **focus** (<1%: correlate → threshold). The deck's worked figures: 55,661,310 logs received → 286,119 logs of interest → 8,187 events → 732 alerts → 7 client-notified tickets.

That final ratio is the whole argument for and against SIEM at once.

## Pros and cons (from lecture)

**Pros**
- Gathers data from the entire network and all systems.
- Provides a centralised overview.
- Can be queried to explore behaviour after the fact — useful for forensics even when it fails at detection.

**Cons**
- **High false-positive rates** — which leads to real issues being overlooked.
- **Intruders can hide from them by altering local endpoints** — the SIEM only sees what the endpoint chooses to report.
- Expensive, and plain log-management systems are much cheaper if a central overview is all you need.

## Compliance

SIEM is also pitched as a compliance tool ([[GDPR (General Data Protection Regulation)|GDPR]], [[NIS1, NIS2 and DORA (EU Network and Information Security Law)|NIS2]], PCI): data protection by design (see [[Privacy by Design (GDPR)]]), visibility into log data, logging and auditing, breach notification, and a record of data processing. With a warning attached — the SIEM itself holds personally identifiable information, so it can be a GDPR risk in its own right, and retention of logs for security purposes needs a legal basis (see [[Six Principles of Data Collection (GDPR)]]).

## What it does not fix

Monitoring only helps if you know what you are looking for — see [[Signature vs Anomaly Detection]] for why "what is an anomaly?" is the unsolved half, and [[Windows Event Log and Event Viewer]] for what the raw material actually looks like on a Windows host.

## See also

- [[SOC (Security Operations Centre)]] · [[Signature vs Anomaly Detection]] · [[Windows Event Log and Event Viewer]]
- [[Network IDS Tools (Snort, Suricata and Zeek)]] · [[Host IDS Tools (OSSEC and Samhain)]] · [[Network Monitoring Tools (Nagios, Zabbix and rrdtool)]]
- [[Defence in Depth]] · [[Zero Trust Architecture (Zero Trust Computing)]]
- [[GDPR (General Data Protection Regulation)]] · [[NIS1, NIS2 and DORA (EU Network and Information Security Law)]]
- Reading: [[Week 08 - Identity and Access Management]] · [[Week 10 - Law and Standards]]
