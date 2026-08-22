# Attack Surface

> The sum of all potential vulnerabilities in a system where an attacker could try to subvert
> the intended purpose of the system and the organisation or person using it.

## What counts
Not just software: exposed network services, accounts and credentials, third-party
dependencies, physical access, **and the human in the loop** (social engineering, cognitive
warfare).

## How the commands here relate
Most enumeration in this wiki exists to **measure attack surface**:
- Open services — **[ss / lsof / nmap](Linux/Networking)**
- Accounts and privileges — **[Users & Permissions](Linux/Users-and-Permissions)**
- Persistence footholds — **[cron](Linux/Scheduling-Cron)**

## Defensive goal
Reduce and monitor the surface: close unused ports, remove stale accounts, patch, segment
(**[jump hosts](Concepts/Jump-Host)**), and log the rest.
