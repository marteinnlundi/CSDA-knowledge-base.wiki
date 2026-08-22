# Lateral Movement (Pivoting)

Once an attacker lands on a host, they look for **other machines to move to**. The compromised
host already keeps a map of its neighbourhood — pivoting is mostly *reading that map* with
native tools (**[Living off the Land](Concepts/Living-off-the-Land)**), so nothing looks out of place.

## Step 1 — read the local network state
- `ip neighbour` — ARP/neighbour table: other subnet hosts recently contacted (by IP + MAC).
- `ss -tn` / `lsof -i` — established TCP connections and the remote hosts/ports in active use
  (often reveals a chokepoint like the **[jump host](Concepts/Jump-Host)**).
- `w` / `who` — logged-in users and **where they connected from** → other reachable machines.
- `~/.ssh/known_hosts`, `~/.ssh/config`, `history` / `~/.bash_history` — frequently name hosts,
  users, ports, and key paths the user routinely logs into. Often the richest source.

## Step 2 — find stored credentials & trust relationships
- Private keys in `~/.ssh/` (or a forwarded agent) can unlock other hosts with no re-auth.
- Config files, scripts, cron jobs, `/etc/hosts` often hard-code internal names / service accounts.
- `/var/log/auth.log` shows which accounts and source IPs log in successfully — valid usernames
  and the machines they come from.

## Defensive takeaways
- Segment networks and monitor the chokepoints (**[jump hosts](Concepts/Jump-Host)**).
- Don't leave reusable keys/agents lying around; scope and rotate credentials.
- Alert on native-tool recon patterns and on SSH trust being walked outward.
