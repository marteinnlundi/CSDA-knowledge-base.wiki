# Linux — System & Environment

Situational awareness about the host and who is on it.

### uname
```text
uname -a
```
**What it does:** prints kernel and architecture info.
**Security use:** kernel version drives which local exploits might apply.

### uptime
```text
uptime
```
**What it does:** time since boot and load averages.
**Security use:** recent reboots or odd load can indicate tampering or DoS.

### who / w
```text
who
w
```
**What it does:** who is logged in (`who`) and what they are running and from where (`w`).
**Security use:** detect other sessions on a shared box; spot an intruder's live session.

### last
```text
last
```
**What it does:** shows recent login history.
**Security use:** review the last logins for unexpected users, times, or source hosts.

### history
```text
history
```
**What it does:** shows the current user's shell command history.
**Security use:** reconstruct what a user (or attacker) did. Bash stores it in `.bash_history`.
Attackers often clear or disable it — an empty history is itself a signal.

### printenv
```text
printenv
```
**What it does:** prints environment variables.
**Security use:** `PATH` order affects which binary runs (PATH hijacking); env vars sometimes leak secrets.

### free / du / dmesg
```text
free -mh
du -sH <dir>
dmesg
```
**What it does:** memory usage / disk usage / kernel ring-buffer messages.
**Security use:** resource exhaustion, full disks, and hardware/driver events all surface here.

### PATH lookup
**Question this answers:** *where does the OS look for programs you type?*
`PATH` is a colon-separated list in the environment. Inspect it with:
```text
echo $PATH
```
Directories are searched left to right — a writable directory early in `PATH` is an escalation risk.
