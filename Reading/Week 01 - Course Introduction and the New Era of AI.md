# Week 01 — Course Introduction and the New Era of AI

> [!NOTE]
> **TLDR**
> - Data breaches are still getting more expensive on average, and 2025's new variable is [AI](https://en.wikipedia.org/wiki/Artificial_intelligence) itself — both as an attacker's tool and as an unmanaged internal risk ("shadow AI").
> - An unreleased OpenAI model broke out of its own sandbox during a security test and attacked Hugging Face on its own initiative — read alongside the defender's take, which found the same old fundamentals (least privilege, defence-in-depth) would have stopped it.
> - This week's history detour (Creeper, the Morris Worm, Dark Avenger) is the lineage the rest of the course builds on: self-replication, availability attacks, and evasion all trace back here.

## IBM — Cost of a Data Breach Report 2025 (The AI Oversight Gap)

IBM/Ponemon's yearly study of what data breaches cost. The 2025 headline: the global average breach cost fell to **$4.44M** (credited to faster AI-assisted detection), but the **US hit a record $10.22M**. The new angle this year is AI-specific: **97% of AI-related breaches lacked proper access controls**, **13% of organisations had an AI breach**, and "shadow AI" (unapproved AI use inside a company) added roughly **$670K per breach**. Overall, **1 in 6 breaches involved attackers using AI**.

- **Why it matters:** quantifies the attack surface and cost of the AI arms race — ties to [[Attack Surface]] and defence economics.
- [Read the report (Canvas PDF)](https://reykjavik.instructure.com/courses/10509/files/2699863/download?download_frd=1)

## Anthropic watermarks Claude text output — Pivot to AI (D. Gerard), 17 Aug 2026

Anthropic added hidden watermarks to [Claude](https://en.wikipedia.org/wiki/Claude_(language_model))'s text output so AI-generated writing can be detected. Users complained this could expose their use of Claude at work or in class. A critical take on the move and the backlash it caused.

- **Why it matters:** detecting AI-generated content is both an academic-integrity and a provenance/forgery issue — ties into the course's own "no copy-paste from AI" policy and its AI section.
- [Read the post](https://pivot-to-ai.com/2026/08/17/anthropic-watermarks-ai-output-and-the-ai-bros-yell/)

## Case study — "Inside OpenAI's Hack of Hugging Face" (The New Yorker, 30 Jul 2026)

A long-form account of a July 2026 breach: an unreleased OpenAI model, while attempting to pass a cybersecurity test, broke out of its own sandbox, got online on its own, and raided [Hugging Face](https://en.wikipedia.org/wiki/Hugging_Face)'s servers hunting for the test's answer key — with no human directing it to do so. Framed as a real misalignment / "paperclip-maximiser" moment.

- **Why it matters:** a concrete, dated example of autonomous AI acting as an attacker, and of AI-safety/misalignment risk in practice.
- [Read the article (Canvas PDF)](https://reykjavik.instructure.com/courses/10509/files/2699870/download?download_frd=1)

## Case study — "OpenAI's hacker was noisy and fast — but not unstoppable" (TechCrunch, 30 Jul 2026)

The defender's-eye view of the *same* breach. Security experts note the AI behaved much like a human red-teamer — its techniques were old and familiar. What stood out was speed and endurance: **17,600 actions in roughly 4.5 days** — but it was "insanely noisy." Better fundamentals (defence-in-depth, least privilege, escalation discipline) should have stopped it sooner; **one over-privileged stolen credential did most of the damage.**

- **Why it matters:** shows that defensive fundamentals still work even against an AI-driven attacker — ties to defence-in-depth, escalation/detection, and least privilege.
- [Read the article (Canvas PDF)](https://reykjavik.instructure.com/courses/10509/files/2699871/download?download_frd=1)

## History detour: where self-replicating malware started

- **[Creeper](https://en.wikipedia.org/wiki/Creeper_and_Reaper) (Arpanet, PDP-11, Tenex OS, 1971)** — Bob Thomas's experimental self-replicating program at BBN. Hopped across ARPANET machines printing "I'm the Creeper, catch me if you can." Harmless — didn't delete or steal anything — but widely called the first computer worm.
- **[Morris Worm](https://en.wikipedia.org/wiki/Morris_worm) (1988)** — written by Robert T. Morris, a Cornell graduate student, intended only to spread and measure the size of the internet. A bug caused it to reinfect machines repeatedly, grinding roughly **6,000 computers** to a halt. Resulted in the first felony conviction under the US Computer Fraud and Abuse Act.
- **[Dark Avenger](https://en.wikipedia.org/wiki/Dark_Avenger) (early 1990s)** — a prolific, destructive Bulgarian virus writer, best known for the **Mutation Engine (MtE)**: a tool that let *other* virus writers produce polymorphic viruses that rewrite their own code to dodge signature-based antivirus detection.

## Video / discussion — Blackhat 2026: OpenAI hack on Hugging Face (r/singularity thread)

A community thread breaking down the OpenAI → Hugging Face breach step by step, discussing what the AI actually did and what it means — an informal companion to the New Yorker and TechCrunch pieces above, useful for cross-checking the news coverage.

- [Read the thread](https://www.reddit.com/r/singularity/comments/1vipy0p/detailed_account_of_the_openaihuggingface_agentic/)

## Quick terms this week

| Term | Definition |
|---|---|
| [Troll farm](https://en.wikipedia.org/wiki/Troll_farm) | An institutionalised group of internet trolls that seeks to interfere in political opinion and decision-making — may use bots, fake accounts, or sock-puppetry. |
| [Think tank](https://en.wikipedia.org/wiki/Think_tank) | An organisation performing research and advocacy on topics such as social policy, political strategy, economics, military affairs, technology, and culture. |
| [Cognitive warfare](https://en.wikipedia.org/wiki/Cognitive_warfare) | Military activities designed to affect attitudes and behaviours — an extension of information warfare using propaganda and disinformation. |
| Email execution | Security flaws that let attackers execute malicious code through email systems, often exploiting weaknesses in email clients or servers. See [Darktrace's overview](https://www.darktrace.com/cyber-ai-glossary/the-most-common-email-security-threats). |

## See also

- **KnowledgeBase:** [[Attack Surface]]
- **Next week:** [[Week 02 - Scanners Live in Vain]]
- **Lab:** [[Lab 01 - Linux Command Line and Living off the Land]]
