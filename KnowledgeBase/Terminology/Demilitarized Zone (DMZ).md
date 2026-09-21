# Demilitarized Zone (DMZ)

> [!NOTE]
> **TLDR**
> A [DMZ](https://en.wikipedia.org/wiki/DMZ_(computing)) is a subnet sitting between the internet and the internal LAN that hosts public-facing services, isolating them so a breach there doesn't automatically reach the internal network. The name comes from the [Korean DMZ](https://en.wikipedia.org/wiki/Korean_Demilitarized_Zone) — the border strip between North and South Korea.

## Definition

A subnet between the internet and the internal LAN that hosts public-facing services, isolating them so a breach there doesn't automatically reach the internal network.

## A subtlety from Week 4's lecture

It's tempting to assume a web server is safe because it "sits in the DMZ" — but the lecture pushes back on this: servers should be treated as vulnerable **regardless** of whether they're public- or internal-facing, because attacking them is "well organised and well tooled." Even *internal* servers arguably need their own internal DMZ, not just a single perimeter one. See [[Router and NAT Attacks]] for how the network boundary itself (not just what's behind it) becomes a target.

## See also

- [[Network Address Translation (NAT)]] · [[Router and NAT Attacks]] · [[Attack Surface]]
- Reading: [[Week 02 - Scanners Live in Vain]] · [[Week 04 - The Wild Wide Web]]
