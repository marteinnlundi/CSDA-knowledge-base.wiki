# Fischer Consensus (FLP Impossibility)

> [!NOTE]
> **TLDR**
> A 1985 result (Fischer, Lynch, Paterson) proving that a set of asynchronously connected nodes **cannot be guaranteed** to agree on even a single bit of value if any one node can fail. See [Wikipedia: Consensus (computer science)](https://en.wikipedia.org/wiki/Consensus_(computer_science)) for the general topic.

## Why a distributed-systems result shows up in a security course

The course uses FLP as the theoretical grounding for a very practical point: **decentralised access-control verification is fundamentally harder to guarantee than centralised verification.** If you can't even guarantee agreement on one bit across a set of fallible nodes, you certainly can't guarantee that every node in a decentralised access-control scheme agrees on who should have access to what, all of the time.

A concrete instance given in lecture: **lost or forgotten access** (an account whose privileges nobody can quite agree on, or a permission nobody remembers granting) is treated as Fischer consensus playing out in the real world — a state the system has genuinely failed to reach agreement on.

## Where it connects

This is part of why the course frames hierarchical, centralised systems as trading flexibility for a *guarantee* of consensus (see the network-topology discussion in [[Attack Surface]] and [[Active Directory]]), while mesh-style, decentralised systems trade that guarantee away in exchange for resilience and scale.

## See also

- [[Broadcast Storm]]
- [[Reference Monitor]] · [[Quis Custodiet Ipsos Custodes]] · [[Zero Trust Architecture (Zero Trust Computing)]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]] · [[Week 07 - Windows Inside]]
