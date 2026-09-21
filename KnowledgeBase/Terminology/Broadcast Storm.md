# Broadcast Storm

> [!NOTE]
> **TLDR**
> A [broadcast storm](https://en.wikipedia.org/wiki/Broadcast_radiation) is a traffic flood caused by broadcast/multicast messages that keep getting forwarded and multiplying, swamping a network. Mesh-style network topologies get more vulnerable to this as the number of nodes grows.

## Where it happens

Broadcast storms aren't always malicious — the course notes they're often observed around midnight on local networks (a "witching hour") simply because many devices reset, update, or back up on a schedule at the same time, all generating broadcast traffic simultaneously.

## Topology and vulnerability

From the Week 3 network-topology discussion: a strictly hierarchical topology is comparatively robust to broadcast storms as node count (N) grows, precisely because traffic doesn't fan out to every peer. Full-mesh and partial-mesh topologies are far more exposed — the more directly-connected peers a network has, the faster a storm can multiply.

## Why it matters for security

A broadcast storm is a form of denial-of-service — whether accidental (a misconfigured device or a scheduling coincidence) or deliberate. The course also connects this to information warfare: one stated objective of information/cognitive warfare online is to deliberately trigger the social equivalent of a broadcast storm — playing on emotional topics to trigger a flood of low-quality reactions and drive out more thoughtful participants, drawing an explicit parallel to the [[Fischer Consensus (FLP Impossibility)|Dunbar-limited]] scale at which human discussion actually functions well.

## See also

- [[Fischer Consensus (FLP Impossibility)]]
- Reading: [[Week 02 - Scanners Live in Vain]] · [[Week 03 - Access Control and Privilege Escalation]]
