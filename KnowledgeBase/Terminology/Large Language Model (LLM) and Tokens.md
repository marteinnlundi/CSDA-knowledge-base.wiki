# Large Language Model (LLM) and Tokens

> [!NOTE]
> **TLDR**
> An [LLM](https://en.wikipedia.org/wiki/Large_language_model) is a deep-learning model — almost always a transformer — trained on huge text corpora to predict/generate text. It produces answers by statistical prediction, not lookup: **"a lookup table isn't intelligent; neither is a natural-language UI"** — but the natural-language interface is what makes programming and using computers easier. Everything it reads or writes is chopped into **tokens** first.

## What an LLM actually is

The engine behind ChatGPT, Claude, and similar products. It sits at the bottom of the [[Artificial Intelligence, Machine Learning and Deep Learning (AI-ML-DL)|AI → ML → DL]] nesting — a Deep Learning model, specifically the transformer family. Closing line of the lecture: a lookup table isn't intelligent, and neither is a natural-language interface on top of one — intelligence isn't the point, usability is.

## Tokens

When text is sent to a model:

1. The text is divided into **tokens**.
2. The model processes those tokens.
3. The model generates output tokens — which can include hidden **"thinking"/reasoning tokens** that are never shown as answer text, but still count.

Rough estimates for English text:

- 1 token ≈ 4 characters.
- 1 token ≈ ¾ of a word.
- 100 tokens ≈ 75 words.

These are estimates, not exact counts — sentence/paragraph length varies, and other languages tokenize differently.

## Why tokens matter (billing and control)

- **Input side (customer):** a crude but workable way to charge for usage — pay per token.
- **AI company side:** tokens link input load to output load (e.g. ~7–9 tokens for a short line of text vs. the compute cost to service the request), let a provider detect looping, monitor cost/GPU load, and decide whether to raise prices — including charging for the hidden "thinking" tokens a reasoning model spends before answering.
- **Implication:** individual users generate very different loads, so a provider can identify and specifically target (throttle, rate-limit, or reset the usage counter for) its highest-load users.

## See also

- [[Artificial Intelligence, Machine Learning and Deep Learning (AI-ML-DL)]] · [[AI Agents and Coding Agents (Autonomy Levels and SWE-bench)]]
- [[Local vs Frontier (Cloud) AI Models and Sycophancy]]
- Reading: [[Week 11 - AI Will Save Us]]
