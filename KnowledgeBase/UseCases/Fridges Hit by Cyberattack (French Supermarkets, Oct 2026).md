# Fridges Hit by Cyberattack (French Supermarkets, Oct 2026)

> [!NOTE]
> **TLDR**
> Hundreds of French supermarkets had their refrigeration hacked — attackers took over Danish firm Danfoss's software that regulates fridge and freezer temperatures and forced some units to 50°C (120°F) overnight, spoiling millions of euros of food. The lecture's opening example of IoT/OT (operational technology) as a real, physical attack surface.

## What happened

Coopérative U (100+ stores), Intermarché and its Netto brand (180 stores), plus Carrefour, Monoprix and E.Leclerc were hit. Around 100 shops disconnected from the internet entirely to stop the attack spreading further. The slides pair this with a second, separate incident at Ahold Delhaize/Albert Heijn, a "cyber incident" that stalled distribution centres around the same time.

## Why it matters

This is operational technology (OT), not IT: the compromised software wasn't managing data, it was managing physical temperature in hundreds of buildings at once, and the damage (spoiled food, disconnected stores) was physical and immediate rather than a data breach to disclose later. It's the lecture's chosen entry point into a lecture about [[Fuzzing]] for a reason — the firmware and control software running devices like commercial refrigeration units rarely gets the testing rigour of general-purpose software, which is exactly the gap [[Embedded Fuzzing (Renode and Zephyr)|embedded fuzzing]] is aimed at closing.

## See also

- [[Embedded Fuzzing (Renode and Zephyr)]] · [[Fuzzing]] · [[SweynTooth (Bluetooth Low Energy Fuzzing Vulnerabilities)]]
- [[Attack Surface]]
- Reading: [[Week 09 - Fuzzing and Other Animals]]
- [BBC News](https://www.bbc.com/news/articles/crq5nzxv9q4yo)
