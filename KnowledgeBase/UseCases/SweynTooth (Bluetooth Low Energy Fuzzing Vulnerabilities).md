# SweynTooth (Bluetooth Low Energy Fuzzing Vulnerabilities)

> [!NOTE]
> **TLDR**
> [SweynTooth](https://asset-group.github.io/disclosures/sweyntooth/) is a family of Bluetooth Low Energy (BLE) vulnerabilities found by fuzzing the BLE protocol stack itself — field mutation, out-of-order and redundant packets, missing validation — that caused deadlocks and crashes across many system-on-chip BLE implementations, including **CVE-2019-17060** on NXP chips.

## How it was found

Rather than fuzzing a file format or a CLI, this is [[Fuzzing|fuzzing]] aimed at a wireless protocol's state machine: mutating individual packet fields, reordering packets, and replaying redundant ones, then watching whether the BLE stack handles the deviation gracefully or locks up. It's the same generate-and-observe loop as any other fuzzing target, just applied to a radio protocol instead of a parser.

## Why it matters

BLE chips from a small number of silicon vendors sit inside an enormous range of IoT, medical and wearable devices across many different brands. A single fuzzing-found class of bug in one shared BLE stack therefore propagates across every product built on it — the same "shared stack, many brands" pattern behind the week's opening [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)|IoT/OT story]], just at the firmware level instead of the cloud-control-software level.

## See also

- [[Fuzzing]] · [[Protocol Fuzzers (Spike, Fuzzowski and Autodafe)]] · [[Embedded Fuzzing (Renode and Zephyr)]]
- [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)]] · [[Attack Surface]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
- [SweynTooth disclosure](https://asset-group.github.io/disclosures/sweyntooth/)
