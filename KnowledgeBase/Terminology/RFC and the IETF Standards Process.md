# RFC and the IETF Standards Process

> [!NOTE]
> **TLDR**
> Internet standards aren't handed down — they're produced by a slow, social, consensus-driven process. An idea starts life as an **Internet-Draft**, gets fought over in an IETF **working group** until it reaches **rough consensus**, then clears IETF Last Call and **IESG** review before the **RFC Editor** publishes it as a numbered **RFC**. Only some RFCs are actual standards. See [[Cybersecurity Standards and Frameworks]] for how this compares to a committee-written standard like ISO 27001.

## The pipeline

1. **Internet-Draft** — a temporary document; anyone can submit one, and it expires after 6 months unless revised or adopted.
2. **Working group** — if there's interest, the IETF adopts the draft into a working group, where it's argued over on mailing lists and at meetings and revised repeatedly.
3. **Rough consensus** — the group has to reach it (see below) before the draft can move on.
4. **IETF Last Call** — a final, wider call for objections before it leaves the working group.
5. **IESG review** — the Internet Engineering Steering Group reviews and approves (or sends back) the draft.
6. **RFC Editor** — publishes the approved document as a numbered, permanent **RFC (Request for Comments)**.

Despite the name, most RFCs are never revised once published — a new idea gets a new number rather than overwriting the old one. Not every RFC is a standard: some are informational, experimental, or best-current-practice documents instead.

## Rough consensus

The IETF's decision rule is explicitly not a vote — it's "the sense of the room," with no serious unresolved objections. The IETF's own motto captures it: *"We reject kings, presidents and voting. We believe in rough consensus and running code."* It's a deliberately social, slow mechanism — the opposite of a protocol handed down by a single vendor or government body.

## The governing bodies

| Body | Role |
|---|---|
| **IESG** — Internet Engineering Steering Group | Reviews and approves drafts before publication |
| **IAB** — Internet Architecture Board | Long-term architectural oversight of the IETF as a whole |
| **IRTF** — Internet Research Task Force | Research, not standards — the IETF's research counterpart |
| **RFC Editor** | Publishes and maintains the RFC series itself |

## BCP and STD

Labels layered on top of an RFC number that say how authoritative it is:

- **BCP (Best Current Practice)** — a recommended operational practice, not a technical standard.
- **STD** — an RFC (or set of RFCs) that has reached full **Internet Standard** status, the highest maturity level.

These are what let you tell "this is an actual standard" apart from "this is just informational" when reading an RFC number.

## Why it matters for security

The protocols underneath nearly every security mechanism in this course — TCP, HTTP, TLS, [[IPsec]], [[LDAP]] (and its lightweight relationship to X.500) — are specified in RFCs produced by exactly this process. Understanding that the process is slow, consensus-based, and occasionally dominated by whoever shows up to the meetings explains a lot about why some protocols — and their security defaults — age badly long before anyone agrees to fix them.

## See also

- [[Cybersecurity Standards and Frameworks]] · [[GDPR (General Data Protection Regulation)]]
- [[IPsec]] · [[LDAP]]
- Reading: [[Week 10 - Law and Standards]]
