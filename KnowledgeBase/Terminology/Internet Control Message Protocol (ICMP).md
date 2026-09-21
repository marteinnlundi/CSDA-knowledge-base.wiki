# Internet Control Message Protocol (ICMP)

> [!NOTE]
> **TLDR**
> [ICMP](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol) (RFC 792) is the diagnostic/control companion to IP — it's what powers `ping` and `traceroute`. Increasingly blocked at the network edge for (debatable) security reasons.

## Definition

An integral part of IP messaging, used for diagnostic or control purposes alongside IP messages — e.g. reporting that packet reassembly timed out, or that the TTL expired in transit. Used by `ping` and `traceroute`.

## Why it's often blocked

ICMP is increasingly filtered at network boundaries, which directly impacts tools that depend on it (`ping`, `traceroute`). Per the lecture, this is done for "debatable security reasons" — ICMP itself isn't inherently dangerous, but suppressing it is sometimes treated as a cheap way to reduce visibility to scanners.

## ICMP and fragmentation

When a packet is too large and carries the **DF (Do Not Fragment)** flag, the device that can't forward it should return an ICMP "destination unreachable" message — but since ICMP is often dropped, that signal frequently never arrives, which can silently break path-MTU discovery. See [[MTU and Packet Fragmentation]] for the full picture.

## See also

- [[MTU and Packet Fragmentation]] · [[nmap]]
- Reading: [[Week 02 - Scanners Live in Vain]]
