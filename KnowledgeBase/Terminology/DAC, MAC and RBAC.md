# DAC, MAC and RBAC

> [!NOTE]
> **TLDR**
> Three access-control models, each associated with a different real system in this course: DAC (Unix), MAC (SELinux), and RBAC (predominantly Windows/[[Active Directory]]).

## The three models

| Model | Full name | Who sets the rules | Example system |
|---|---|---|---|
| **DAC** | [Discretionary Access Control](https://en.wikipedia.org/wiki/Discretionary_access_control) | The resource's **owner** decides who else can access it | Unix (standard file permissions) |
| **MAC** | [Mandatory Access Control](https://en.wikipedia.org/wiki/Mandatory_access_control) | The **system** enforces labels the user can't override | SELinux |
| **RBAC** | [Role-Based Access Control](https://en.wikipedia.org/wiki/Role-based_access_control) | Rights are attached to **roles** (Administrator, Developer, User, Guest) rather than individuals | Windows / [[Active Directory]] |

RBAC roles map to real-world permission bundles — e.g. "can use printer," "can use scanner," "can use cashpoint" — rather than being granted one resource at a time.

## Shared scaling problem

All three still rely on some form of access control list that has to be *maintained*: someone has to add/remove entries as people join, leave, or change roles. Monitoring who has access is a separate problem from controlling who has access — see [[Reference Monitor]].

## See also

- [[Reference Monitor]] · [[Access Control List vs Capability]] · [[Active Directory]]
- Reading: [[Week 03 - Access Control and Privilege Escalation]]
