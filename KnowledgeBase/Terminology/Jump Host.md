# Jump Host

> [!NOTE]
> **TLDR**
> A [jump host](https://en.wikipedia.org/wiki/Jump_server) (or bastion host) is a machine that bridges two network segments, so users can't reach an inner, protected network directly — they log into the jump host first, then log into the inner network *from there*.

## What it does

The idea is straightforward network segmentation: subnetworks are set up so that a group of sensitive machines is only reachable via a single, more tightly controlled bridge machine. This is strongly recommended practice for privileged users specifically (e.g. IT administrators accessing sensitive infrastructure), because it concentrates access through one point that can be monitored and controlled much more easily than monitoring every possible direct path.

```bash
ssh <user>@<jump-host-ip>      # log in to the bastion first
ssh <user>@<target-ip>         # then hop to the inner target from there
```

Or in one step, using SSH's `ProxyJump`:

```bash
ssh <user>@<target-ip> -J <user>@<jump-host-ip>
```

See **[[How to Connect Through a Jump Host (ProxyJump)]]** for the full how-to, including a common gotcha with local SSH config overriding password authentication.

## Every lab in this course uses one

All five labs are built around this architecture — the target machines are never reachable directly, only through a jump host:

- [[Lab 01 - Linux Command Line and Living off the Land]]
- [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
- [[Lab 03 - Web App, SQL Injection and Reverse Shell]]
- [[Lab 04 - Automated Web Scanning and an AI-Generated Web App]]
- [[Lab 05 - Exposing the AI-Generated Site to the Internet]]

## Security implication

A jump host is only as strong as what it actually blocks. In Lab 01, the target's firewall permitting only inbound port 22 is exactly what defeats a naive [[Reverse Shell]] attempt on another port — a concrete illustration of why jump-host segmentation matters, and equally why egress filtering on the *inner* network matters just as much as the jump host itself.

## See also

- [[How to Connect Through a Jump Host (ProxyJump)]]
- [[Reverse Shell]] · [[ssh]] · [[Attack Surface]]
