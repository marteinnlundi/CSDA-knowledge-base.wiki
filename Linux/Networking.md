# Linux — Networking

Discovering the network, mapping neighbours, and inspecting connections. See also
**[Tools/nmap](Tools/nmap)** and **[Tools/netcat](Tools/netcat)**.

### ip addr
```text
ip addr
```
**What it does:** shows interfaces and their IP addresses.
**Security use:** know your own footprint on the network.

### ip neighbour
```text
ip neighbour
```
**What it does:** shows the neighbour/ARP table — machines recently seen on the local subnet.
**Security use:** quick host discovery on a subnet without active scanning.

### ss
```text
ss -tuln
```
**What it does:** lists listening TCP/UDP sockets (numeric).
**Security use:** find open/listening ports on a host — services exposed = attack surface. Also
used to pick an unused port before opening a listener.

### lsof -i
```text
lsof -i TCP
```
**What it does:** lists open network files (connections) and the processes behind them.
**Security use:** count active sessions (e.g. ssh), tie a connection to a process, spot backdoors.

### netstat
```text
netstat -antup
```
**What it does:** connections plus owning process/path (legacy tool; `ss` is the modern equivalent).
**Security use:** map every connection to a program.

### route
```text
route
```
**What it does:** shows the local routing table.
**Security use:** understand how traffic leaves the host; spot rogue routes.

### arp
```text
arp -v
```
**What it does:** shows the address-resolution cache.
**Security use:** detect ARP anomalies (a hint of ARP spoofing / MITM).

### whois
```text
whois <domain>
```
**What it does:** registry info for a domain.
**Security use:** recon/OSINT on a target's ownership and infrastructure.
