# Reference Monitor

> [!NOTE]
> **TLDR**
> The [reference monitor](https://en.wikipedia.org/wiki/Reference_monitor) is the component every access request must pass through to be checked against policy. It must be tamper-proof and impossible to bypass — if it can be skipped, the access control built on top of it means nothing.

## Definition

The component every access request must pass through to be checked against policy. Must be tamper-proof and non-bypassable.

## Why this matters more than the policy itself

A perfectly designed access-control policy is worthless if the enforcement point can be routed around. This is the mechanical heart of every model built on top of it — [[DAC, MAC and RBAC]], [[Access Control List vs Capability]] — and it's also exactly where the classic problem of access control bites:

> **Quis custodiet ipsos custodes**
> "Who watches the watchmen?" Whoever/whatever enforces access control is itself a thing that must be trusted, and can itself be compromised. See [[Quis Custodiet Ipsos Custodes]].

## See also

- [[Quis Custodiet Ipsos Custodes]] · [[DAC, MAC and RBAC]] · [[Access Control List vs Capability]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
