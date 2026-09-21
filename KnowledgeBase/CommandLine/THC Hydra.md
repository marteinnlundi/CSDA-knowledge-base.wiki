# THC Hydra

THC Hydra (Kali Linux) is an automated brute-force tool for attacking web login forms — trying large numbers of credential combinations against a live authentication endpoint.

> [!WARNING]
> **Get permission first**
> Only run brute-force attacks against systems you own or have explicit written permission to test.

## Brute-force strategy notes (from lecture)

- **Dictionary attack** — thousands of password guesses against a single account.
- **Reverse/spray approach** — pick one common password and test it against *many* usernames instead. This is more efficient in practice because it avoids triggering per-account lockouts from repeated failures on one account, and can be distributed slowly across a botnet (low-and-slow) to stay under detection thresholds.
- Small encryption keys can simply be brute-forced across every combination — the same underlying idea as password brute-forcing, applied to a keyspace instead of a wordlist.

## Defence

Web servers should detect and rate-limit multiple failed login attempts — see [[fail2ban]] for a concrete implementation used elsewhere in this course.

## See also

- [[Broken Authentication and Session Attacks]]
- [[fail2ban]]
- Reading: [[Week 05 - Man-in-the-Middle and Injection Attacks]]
