# The Raspberry Pi in the Network Closet

> [!NOTE]
> **TLDR**
> A company finds a rogue [Raspberry Pi](https://en.wikipedia.org/wiki/Raspberry_Pi) wired into its own network closet. Basic forensics — imaging the SD card, reading a config file, and one open-source WiFi database — trace it all the way back to a specific person's home.

## What happened

Someone at the company found a small unauthorised device — a Raspberry Pi fitted with a WiFi/Bluetooth/RFID dongle — physically plugged into their network closet. Security researcher C. Haschek was brought in to investigate.

Imaging the device's SD card revealed a [Balena](https://en.wikipedia.org/wiki/Balena_(company))/Resin IoT "logger" application phoning home over a VPN — the device was actively reporting back to someone. Its configuration file contained a username. Cross-referencing that username, along with the device's saved WiFi credentials, against [wigle.net](https://www.wigle.net/) (a crowdsourced database mapping WiFi network names to physical locations) pinned the device's original setup location to a specific address — the home of a part-owner of the company.

The company's own access logs closed the loop: an **ex-employee**, who had kept a physical key after leaving, had planted the device.

## Why it matters

This is a real, end-to-end case of an [[Attack Surface|attack surface]] category the course groups under "any form of input or control" — physical access to a facility, not a network or software vulnerability at all. It's also a clean demonstration of digital forensics done with ordinary tools: no exotic technique was needed, just imaging a disk, reading a config file, and one public dataset.

It's a reminder that **insider threat doesn't require current employment** — a kept physical key was enough.

## See also

- [[Attack Surface]] · [[Jump Host]]
- Reading: [[Week 02 - Scanners Live in Vain]]
- [Read the original writeup](https://blog.haschek.at/2019/the-curious-case-of-the-RasPi-in-our-network.html)
