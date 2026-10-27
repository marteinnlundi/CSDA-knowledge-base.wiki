# Artificial Intelligence, Machine Learning and Deep Learning (AI-ML-DL)

> [!NOTE]
> **TLDR**
> Conceptual nesting, not strict boxes: **AI** is the broad umbrella (learning, reasoning, planning, perception, action) → **ML** is learning from data/experience, a subset of AI → **DL** is multilayer neural networks, a subset of ML — the family that includes transformers/[[Large Language Model (LLM) and Tokens|LLMs]], CNNs, diffusion models and GNNs/deep RL. NLP, robotics, computer vision, generative AI and agents all cross these boundaries rather than sitting neatly in one box.

## The nesting

- **Artificial Intelligence (AI)** — the broad umbrella: learning, reasoning, planning, perception and action.
- **Machine Learning (ML)** — learning from data and experience; a subset of AI. Also includes non-deep-learning approaches: decision trees, SVMs, Bayesian methods, clustering.
- **Deep Learning (DL)** — multilayer neural networks; a subset of ML. Covers transformers & LLMs, CNNs & vision, diffusion & generative models, GNNs & deep RL.
- Outside the DL/ML core, "AI" also covers older symbolic techniques: symbolic reasoning, search & planning, knowledge representation, rule-based systems.

The last ten years moved fast through reinforcement learning, evolutionary programming/genetic algorithms, feedback learning, deep learning, HITL and RAG (both covered below) — alongside a simultaneous explosion in the raw data available to train on (computer logs, photographs and film, TV/film subtitles, sensor data).

## Training data corpus (e.g. The Pile)

The big mixed text dataset a model learns from. [The Pile](https://pile.eleuther.ai/) is the canonical public example — its composition mixes **Academic** (PubMed Central, ArXiv, FreeLaw, USPTO, PubMed Abstracts), **Internet** (Pile-CC, OpenWebText2, Wikipedia, StackExchange), **Prose** (Bibliotik books, PG-19, BookCorpus2), **Dialogue** (subtitles, IRC, Hacker News, YouTube) and **Misc** (GitHub, DM Mathematics).

Beyond published corpora, the lecture flags other sources feeding modern training: the Icelandic parliament's fully transcribed sessions (a source for local Icelandic-language models), large corpora of pirated books and papers (Sci-Hub, torrents), purchased and scanned second-hand books, and public databases such as court case records. Garbage/poison in → problems out — see [[Adversarial Machine Learning]] for what happens when that input is deliberately corrupted.

Companies also mine their own product usage: questions and conversations with the AI itself, interviews for expert AI-writing positions, data requested directly from users, A/B-tested responses with humans in the loop, internal data sources added via RAG (see below), Ansible/bash/PowerShell script collections, GitHub and other source-code repositories, exam/problem-set databases (e.g. Chegg's), standards and CVE databases, and no end of PowerPoint decks.

## RLHF and data annotation

**[Reinforcement Learning from Human Feedback (RLHF)](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback):** humans rate or label model outputs to steer behaviour, done at scale by annotation firms (Scale, Appen, Micro1, SuperAnnotate…) paying "experts" **$10–250/hr** (e.g. ~$10 for police experience, $250+ for specialised medical expertise).

Back-of-the-envelope, from the lecture: Micro1 alone reported **>$1B revenue** with a 180-person full-time staff. At an assumed average of $100/hr, paying all $1B out to "experts" implies on the order of **5,000 full-time-equivalent annotators**, or 10–15,000 part-time — and similar projects are running in parallel across several competing companies. Open questions the slides raise and don't answer: what if the annotated answer is wrong, or only partly right? How many people, in total, actually created the web content being learned from in the first place? And how is any of it kept up to date?

## RAG (Retrieval-Augmented Generation)

Give the model an external, searchable knowledge source at query time so answers draw on specific/current documents instead of only the frozen trained weights. The common way companies bolt their own internal data onto a general-purpose model without retraining it.

## HITL (Human in the Loop)

Keeping a human in the decision or training cycle — to approve, correct, or A/B-test model outputs. Both a control mechanism and a training signal: the same A/B-tested human feedback that steers RLHF is also a documented contributor to [[Local vs Frontier (Cloud) AI Models and Sycophancy|model sycophancy]].

## See also

- [[Large Language Model (LLM) and Tokens]] · [[AI Agents and Coding Agents (Autonomy Levels and SWE-bench)]]
- [[Local vs Frontier (Cloud) AI Models and Sycophancy]] · [[Adversarial Machine Learning]]
- Reading: [[Week 11 - AI Will Save Us]]
