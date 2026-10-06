# SOC (Security Operations Centre)

> [!NOTE]
> **TLDR**
> A [SOC](https://en.wikipedia.org/wiki/Information_security_operations_center) is the team (and room) that actually watches the monitoring output and responds to it. It is organised as an escalation hierarchy, because the economics of [[SIEM (Security Information and Event Management)|SIEM]] alerting demand it: most alerts are noise, and only the few that survive triage deserve expensive people.

## The hierarchy

| Tier | Role | Handles |
|---|---|---|
| **Tier 1** | Alert analyst | Day-to-day alerts: receive and investigate; escalate anything real |
| **Tier 2** | Incident responder | A real security incident, stepped up from Tier 1 |
| **Tier 3** | SME / threat hunter | Business-critical incidents; specialised by domain — threat intel, network, malware reverse engineering, endpoint |
| **SOC manager** | — | Pulled in for business-critical incidents when necessary |

Tier 1 analysts are the funnel's mouth, and the reason false-positive rate is not an academic concern: every bad alert costs analyst time, and an overloaded Tier 1 is how a real incident gets closed as noise.

## Why it is expensive

SIEM platforms "usually require significant staffing" — the tool is only half the cost. This is the practical reason the course's [[Defence in Depth|cost-benefit framing]] applies to monitoring as much as to anything else: a monitoring capability nobody has the staff to act on is a cost with no benefit attached.

## The questions a SOC exists to answer

The lecture's monitoring checklist, which is really a SOC design brief:

- What should be monitored?
- How often should it be monitored or checked?
- What actions to take if unexpected activity is detected?
- How likely is it to not be effective?
- Will it at least be useful for forensics?

That last one matters: even monitoring that fails to *prevent* anything can still be the thing that reconstructs what happened.

## See also

- [[SIEM (Security Information and Event Management)]] · [[Signature vs Anomaly Detection]] · [[Windows Event Log and Event Viewer]]
- [[Defence in Depth]] · [[Network IDS Tools (Snort, Suricata and Zeek)]]
- Reading: [[Week 08 - Identity and Access Management]]
