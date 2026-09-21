# Access Control List vs Capability

> [!NOTE]
> **TLDR**
> Two different ways to enforce access: an [ACL](https://en.wikipedia.org/wiki/Access-control_list) checks *who you are* against a central list; a [capability](https://en.wikipedia.org/wiki/Capability-based_security) checks *what you're holding* — an unforgeable ticket that doesn't require re-proving identity.

## The two models

| | Access Control List (ACL) | Capability |
|---|---|---|
| **Checked against** | User/group identity | An unforgeable (typically cryptographic) ticket |
| **Requires** | Authentication (password, etc.) | Possession of the ticket |
| **Analogy** | A guest list at the door | Physical cash, or a cinema ticket |
| **Can be passed between processes?** | Not directly | Yes |
| **Admin access to resource without owner's involvement?** | Yes, typically | **No** — an admin can't automatically access a capability-protected resource; they'd need the capability itself |

## Why the capability model matters

The "admin can't automatically get in" property is the key distinguishing feature — it's a genuinely different security posture from a centrally-administered ACL, where a sufficiently privileged account can typically override any entry. This trade-off recurs throughout the course whenever centralised vs. decentralised control is discussed.

## See also

- [[Reference Monitor]] · [[DAC, MAC and RBAC]] · [[UID, GID and EUID]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
