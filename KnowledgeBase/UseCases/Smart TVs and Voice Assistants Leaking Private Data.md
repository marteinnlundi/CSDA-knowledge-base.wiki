# Smart TVs and Voice Assistants Leaking Private Data

> [!NOTE]
> **TLDR**
> Two separate pieces of research on consumer smart-home devices: smart TVs quietly report viewing habits to Netflix, Facebook, Google, Amazon, Spotify and Microsoft even when idle, and Alexa/Google Home's voice-only authentication is weak enough to let an attacker unlock a door or place an order — both are access-control failures, not sophisticated exploits.

## Smart TVs — Financial Times, Sep 2019

Reporting on two academic studies (Northeastern University + Imperial College London, 81 devices; Princeton + University of Chicago, on Roku/Fire TV channels) found smart TVs and IoT devices leaking IP address, location, ad IDs, and viewing habits — sometimes while idle, and even without an active Netflix account. **Automatic Content Recognition (ACR)** effectively takes continuous screenshots of what's on screen to identify what's being watched; internet-connected cameras and doorbells leaked the most data of all the device categories studied.

## Home voice assistants — Lei, Tu, Liu, Li & Xie, IEEE CNS 2018

A study of Amazon Alexa and Google Home identifying three access-control weaknesses:

- **Single-factor authentication** — voice alone, with no second factor.
- **No physical-presence check** — a command doesn't have to come from someone actually standing there; it can come from a recording, a nearby speaker, or through a wall.
- **Third-party "skills" don't enforce their own security** — the platform's access-control gaps propagate into every skill built on top of it.

The authors built two working proof-of-concept attacks: a **home burglary** (voice-command the device to unlock a smart door) and a **fake order** (place an Amazon/Google order without the owner's knowledge). Their proposed fix: a "**Virtual Security Button**" that only accepts voice commands when the device also senses nearby human motion — adding a physical-presence factor the voice channel alone can't provide.

## Why it matters

Both pieces are the same underlying lesson as the rest of the course applied to consumer IoT: **access control failures**, not novel exploits, are what actually gets exploited in practice. A [[Pi-hole|Pi-hole]]-style DNS sinkhole can blunt the passive data-exfiltration side (smart TVs phoning home); the voice-assistant access-control gap needs a design fix (a second factor), not a network-layer one.

## See also

- [[Pi-hole]] · [[Attack Surface]] · [[DAC, MAC and RBAC]]
- Reading: [[Week 06 - Defence in Depth]]
- [Financial Times coverage](https://www.techspot.com/news/81954-new-studies-find-smart-tvs-sending-sensitive-data.html) · [IEEE CNS 2018 paper (PDF)](https://www.cse.msu.edu/~ghtu/cns-Alexa.pdf)
