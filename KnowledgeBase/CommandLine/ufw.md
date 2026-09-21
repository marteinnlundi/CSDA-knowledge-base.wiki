# ufw

[UFW](https://en.wikipedia.org/wiki/Uncomplicated_Firewall) ("Uncomplicated Firewall") is a simplified frontend to Linux's `iptables`/`nftables` firewall, used throughout this course's labs to control access to lab VMs.

## Quick reference

| Command | Effect |
|---|---|
| `ufw status` / `ufw status numbered` | Show current rules (numbered form makes rules easier to reference/delete) |
| `ufw logging on` | Turn on firewall logging |
| `ufw logging medium` | Set logging verbosity |
| `ufw reload` | Apply rule/logging changes |
| `ufw allow <port>/tcp` | Open a port |

## Example commands

Check the baseline firewall policy on a fresh lab VM:

```bash
ufw status numbered
```

Turn on logging so [[psad]] has data to read:

```bash
ufw logging on
ufw logging medium
ufw reload
```

Open a port to expose a service to the internet:

```bash
ufw allow <port>/tcp
ufw reload
```

> [!WARNING]
> **Rule ordering is first-match-wins**
> `ufw` evaluates rules top to bottom and stops at the **first match**. A *specific* ALLOW rule must sit **above** a *general* DENY rule. If a blanket `DENY 22 from Anywhere` is placed first, it matches every SSH packet and a later, more specific ALLOW for the [[Jump Host]] is never reached — you lock yourself out. **Specific rules before general rules, always.** This is exactly the mistake [[Lab 02 - Firewall Monitoring, IDS and Honeypots]] is designed to make you hit once.

## See also

- [[psad]] · [[fail2ban]] · [[tcpdump]]
- [[Jump Host]] · [[Attack Surface]]
- Reading: [[Week 02 - Scanners Live in Vain]]
- Labs: [[Lab 02 - Firewall Monitoring, IDS and Honeypots]] · [[Lab 05 - Exposing the AI-Generated Site to the Internet]]
