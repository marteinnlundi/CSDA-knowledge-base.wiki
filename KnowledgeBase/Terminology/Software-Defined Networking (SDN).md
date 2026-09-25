# Software-Defined Networking (SDN)

> [!NOTE]
> **TLDR**
> [SDN](https://en.wikipedia.org/wiki/Software-defined_networking) splits a network's control plane (deciding where traffic goes) from its data plane (actually forwarding it), so a central controller can program network behaviour in software — flexible, but that controller becomes a single, high-value point of attack.

## Definition

- **Control plane** — the decision-making logic: routing tables, policy, topology awareness.
- **Data plane** — the actual packet forwarding hardware/switches.

SDN centralises the control plane into a programmable controller (commonly via [OpenFlow](https://en.wikipedia.org/wiki/OpenFlow)), instead of each switch/router making independent forwarding decisions.

## Who's building it

Per the lecture's network-equipment market overview: Cisco, VMware, and Facebook's [Open Compute Project](https://en.wikipedia.org/wiki/Open_Compute_Project) are named as the major players developing SDN.

## Security implication

Centralising control is a double-edged trade: it makes large networks far easier to reconfigure and reason about, but it also means the controller is a single point of failure — compromise it, and you don't just own one switch, you can potentially reprogram the entire network's behaviour at once.

## See also

- [[Network Address Translation (NAT)]] · [[Defence in Depth]]
- Reading: [[Week 06 - Defence in Depth]]
