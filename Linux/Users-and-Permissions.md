# Linux — Users & Permissions

Who you are, who else exists, and what everyone can touch. Privilege is the whole game.

### whoami
```text
whoami
```
**What it does:** prints the current effective user.
**Security use:** confirm your privilege level after a login or an exploit.

### id
```text
id
```
**What it does:** shows user and group IDs, including effective/real.
**Security use:** reveals group memberships (e.g. `sudo`, `docker`) that lead to privilege escalation.

### groups
```text
groups <user>
```
**What it does:** lists the groups a user belongs to.
**Security use:** map who can reach privileged resources.

### adduser / useradd
```text
adduser <user>
```
**What it does:** creates a new account (interactive on Debian-based systems).
**Security use:** attackers create accounts for **persistence**; defenders audit for unexpected users.

### su
```text
su <user>
```
**What it does:** switches to another user account.
**Security use:** lateral movement between accounts once you have credentials.

### sudo
```text
sudo <command>
sudo -l
```
**What it does:** runs a command as another user (default root); `-l` lists what you may run.
**Security use:** `sudo -l` is a first-stop privilege-escalation check. Misconfigured sudo rules are a classic escalation path.

### chmod / chown
```text
chmod <mode> <file>
chown <user>:<group> <file>
```
**What it does:** changes permissions / ownership.
**Security use:** over-permissive files (world-writable, unexpected SUID) are vulnerabilities; use these to spot or fix them.
**⚠ Destructive:** wrong modes can lock you out or open holes — change deliberately.
