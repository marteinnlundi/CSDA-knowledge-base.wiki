# Quis Custodiet Ipsos Custodes

> [!NOTE]
> **TLDR**
> Latin for ["who watches the watchmen?"](https://en.wikipedia.org/wiki/Quis_custodiet_ipsos_custodes%3F) — the course's shorthand for the central, unsolved problem of access control: whatever enforces access is itself a thing that must be trusted, and that can itself be compromised.

## The problem

Every access-control system needs a [[Reference Monitor]] — the component every request passes through to be checked. But that monitor is software (or a person), and software (and people) can be compromised, misconfigured, or coerced. There is no point at which the chain of trust terminates in something that cannot itself fail — it just terminates in something the designer has chosen to trust anyway.

This shows up concretely in the course's list of access-control problems: enforcement mechanisms like passwords and tokens can be spoofed or cracked given enough effort; a single point of failure in a centralised system is exactly this problem made literal; and even revoking access assumes the revocation mechanism itself hasn't been undermined.

This is also the unresolved catch in [[Zero Trust Architecture (Zero Trust Computing)|zero trust computing]]: "continuously verify" just relocates the trust problem to whatever does the verifying, rather than eliminating it.

## See also

- [[Reference Monitor]] · [[DAC, MAC and RBAC]] · [[Access Control List vs Capability]]
- [[Zero Trust Architecture (Zero Trust Computing)]] · [[Fischer Consensus (FLP Impossibility)]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]] · [[Week 07 - Windows Inside]]
