# Embedded Fuzzing (Renode and Zephyr)

[[Fuzzing|Fuzzing]] embedded and IoT firmware, where you usually can't easily recompile with instrumentation or run thousands of iterations on the physical device itself.

## Renode

An open-source simulator that runs *unmodified* firmware binaries on virtual hardware. Renode reports each executed code block to a fuzzer over a shared coverage map, so a tool like [[AFL and AFL++ (American Fuzzy Lop)|AFL++]] knows which mutated inputs reached new code — a jump to address 0, or a bus fault, signals a bug. Because it's simulating real hardware rather than a stub, it exercises the whole system including drivers, catching bugs that only show up on realistic hardware.

## Zephyr

An open-source real-time operating system (RTOS) for embedded/IoT devices — the firmware target in Antmicro's demo, where a buggy `echo` sample running on a virtual EFR32 board crashes when fed the single character `"a"`.

## Why it matters

This is fuzzing applied to the same class of device behind the week's opening story — see [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)]] — and to the kind of Bluetooth/embedded protocol stack behind [[SweynTooth (Bluetooth Low Energy Fuzzing Vulnerabilities)]]. Safety-critical embedded code rarely gets the same testing rigour as general-purpose software, and this is the toolchain that closes that gap without needing a rack of physical boards.

## See also

- [[Fuzzing]] · [[AFL and AFL++ (American Fuzzy Lop)]]
- [[Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)]] · [[SweynTooth (Bluetooth Low Energy Fuzzing Vulnerabilities)]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
- [Antmicro — Fuzzing Zephyr with AFL and Renode](https://antmicro.com/blog/2023/10/fuzzing-zephyr-with-afl-renode/) · [renode.io](https://renode.io/) · [zephyrproject.org](https://www.zephyrproject.org/)
