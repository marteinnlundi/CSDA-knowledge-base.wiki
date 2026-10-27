# Local vs Frontier (Cloud) AI Models and Sycophancy

> [!NOTE]
> **TLDR**
> **Frontier/cloud** models are highly centralised, access-controlled, and monetised as a subscription or usage flow. **Local** models run on your own hardware, estimated **~6 months behind frontier quality**, and are paid for once as a stock (a Mac, phone, or decent workstation). Kalecki's line, as the lecture frames it: *"economics is the science of mistaking a stock for a flow"* — here a (local) **stock** is in direct competition with a (cloud) **flow**. The human-facing side of that flow brings its own risk: **model sycophancy**.

## Frontier vs local

- **"Cloud" / Frontier AI** — highly centralised, access-controlled models. Monetised through subscriptions or usage charging; the cost to the user is an ongoing **flow** of monthly payments.
- **"Local" AI** — distributed, smaller models runnable on your own hardware. Estimated to run roughly **6 months behind** frontier-model quality. The cost is the **stock** cost of the host itself — a Mac, a phone, a decent workstation.

Network-topology framing from the same section of the lecture: centralised (frontier) access looks like a strictly hierarchical or full-mesh network depending on scale, while local models are inherently a partial-mesh, distributed pattern — group size vs. maximum connectedness at a node is the same tradeoff curve either way.

## Model sycophancy

The tendency of a model to tell the user what they want to hear, or to agree with them, rather than to be strictly correct. The lecture's contributing factors:

- Models use a conversational, human-styled interface (the lecture's example: Google's assistant volunteering *"If you'd like, I can give you…"*), which invites a social rather than a purely informational read of the answer.
- Sycophancy is **partly a direct result of A/B-testing** responses against human approval during [[Artificial Intelligence, Machine Learning and Deep Learning (AI-ML-DL)|RLHF]] — the model is literally optimised, in part, against "did the human like this answer."
- AI company employees use their own product constantly, and companies are visibly automating heavily with it — strong financial incentive not to dampen the "helpful, agreeable assistant" framing.
- The slides also flag a cultural/political-economy angle: legacies of American political-correctness culture, and a push toward marketing this as **"Super Intelligence"** (the lecture's example: Trump) rather than the more accurate **"Super Automation."**

This is both a reliability risk (confidently-wrong answers reinforced rather than corrected) and a manipulation risk — the lecture links it to reports of **"AI psychosis" / collective hysteria**, people whose beliefs are reinforced rather than challenged by a model optimised to agree with them. See [Wikipedia — Sycophancy (AI)](https://en.wikipedia.org/wiki/Sycophancy#Artificial_intelligence).

## See also

- [[Large Language Model (LLM) and Tokens]] · [[Artificial Intelligence, Machine Learning and Deep Learning (AI-ML-DL)]]
- [[AI Agents and Coding Agents (Autonomy Levels and SWE-bench)]]
- Reading: [[Week 11 - AI Will Save Us]]
