# Linux — Processes & Jobs

What is running, who owns it, and how to control it. Malicious activity is a process too.

### ps
```text
ps -axu
```
**What it does:** lists all running processes with owner and command line.
**Security use:** spot suspicious processes, reverse shells, or crypto-miners; see how many
processes your user owns.

### top
```text
top
```
**What it does:** live view of CPU/memory per process.
**Security use:** an unexplained CPU spike is a common miner/malware tell.

### jobs / bg / fg
```text
jobs
bg %<n>
fg %<n>
```
**What it does:** manage processes started from the current shell (background/foreground).
**Security use:** juggle a listener and other tasks in one terminal.

### Ctrl-Z
```text
Ctrl-Z
```
**What it does:** suspends the foreground process.
**Security use:** an I/O-bound process can sometimes be stopped this way, then killed cleanly.

### kill
```text
kill <pid>
kill -9 <pid>
```
**What it does:** sends a signal to a process; `-9` forces termination.
**Security use:** stop a malicious or runaway process (or, for attackers, kill defensive tooling).

### strace
```text
strace <executable>
```
**What it does:** traces system calls and signals a program makes.
**Security use:** understand what an unknown binary actually does — files opened, network calls, etc.
