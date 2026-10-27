# Adversarial Machine Learning

> [!NOTE]
> **TLDR**
> [Adversarial machine learning](https://en.wikipedia.org/wiki/Adversarial_machine_learning) is fuzzing's cousin aimed at the model itself rather than the code around it: tiny, often imperceptible input perturbations that make a classifier confidently wrong — a panda read as a "gibbon" at 99% confidence, a stop sign read as a 45 mph speed limit sign.

## Why testing ML is tricky

Self-modifying neural networks mean inputs can change the output as the network keeps "learning" — opening new possibilities for injection-style attacks. Worse, the very concept of a "bug" is tricky to define: misprediction, misclustering and model divergence are routinely marked **"WONTFIX"** rather than treated as defects, because there's no clear specification the model was supposed to satisfy in the first place (see Stevens et al., *Summoning Demons*, 2017).

## The ML attack surface

ML systems can be attacked at more or less every stage of their pipeline:

- **Poisoning** — corrupt the training data so the model learns the wrong thing from the start.
- **Evasion** — craft adversarial inputs at inference time that the model misclassifies, without touching training at all.
- **Implementation bugs** — ordinary overflow/precision bugs in the surrounding code can still cause misprediction, misclustering or denial of service, same as in any other software.

## Adversarial examples in the real world

The effect isn't confined to lab conditions: physical stickers or patches on a real stop sign, photographed by a real camera under real lighting, have been shown to flip a classifier's output from "stop sign" to "speed limit sign." The perturbation is engineered against the model's decision boundary, not against human perception, which is exactly why it survives the noise of a real camera and a real environment.

## Named AI attack types (SentinelOne's 14 AI security risks)

Week 11's lecture ("Poisoning pigeons in the park") names the same attack surface above — **poisoning** and **evasion** — more specifically, and adds several attacks that target the model as a deployed, queryable system rather than its training data. All of these sit inside the ML attack surface already described above; they're listed separately here because each has its own name and is worth being able to recognise individually.

- **Data poisoning** — injecting corrupted/malicious data into a training set to maliciously skew the model's later predictions. The direct AI-era analogue of [[Trusting Trust Attack and Diverse Double-Compiling (DDC)|Thompson's Trusting Trust attack]]: a model trained on tampered data can look, and mostly behave, exactly like a clean one.
- **Model poisoning** — directly modifying a model's internal weights or architecture, rather than its training data. Called out as a particular risk in **federated learning**, where many separate parties each contribute updates to a shared model. **"Ablative AI"** is the related idea of editing weights after the fact specifically to strip out safeguards/guardrails.
- **Backdoor / trigger attack** — planting a hidden trigger during training so the model behaves normally until a specific input pattern appears, then executes attacker-chosen behaviour on cue. The same shape as the Trusting Trust compiler backdoor, aimed at a model instead of a toolchain.
- **Transfer-learning attack** — injecting hidden biases or backdoors into a widely-reused foundation/base model so they persist downstream once others fine-tune it. A supply-chain risk for models, not just for code.
- **Model inversion** — querying a model repeatedly to reconstruct or reverse-engineer sensitive data from its training set. A privacy-leakage attack that works purely from the outputs.
- **Model stealing / extraction** — querying a proprietary model enough to train an accurate, illicit replica of it, stealing the capability without ever touching the weights.
- **Membership inference attack** — analysing a model's outputs to determine whether a specific data point was part of its training set at all — a narrower privacy risk than full inversion, but enough to reveal, e.g., that a particular person's record was used.

Two further risks from the same SentinelOne list sit outside this page's scope but are worth naming here for completeness: **AI-enhanced social engineering** (using generative AI to scale realistic, individualised phishing) and **API attacks** (exploiting weak auth/rate-limiting on a model's own API endpoints to disrupt or poison it) — both of these are the course's existing social-engineering and API/attack-surface vocabulary, just pointed at an AI product. See [[Attack Surface]] and [[Business Email Compromise (BEC)]].

## See also

- [[Fuzzing]] — the same generate-and-observe idea, aimed at code instead of a model.
- [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks]] — a different flavour of fooling a trained classifier.
- [[Trusting Trust Attack and Diverse Double-Compiling (DDC)]] — the pre-AI version of "can you trust what trained/built this," and Wheeler's defence against it.
- [[Zero Trust Architecture (Zero Trust Computing)]] — the architectural response to not trusting any single input, model included.
- Reading: [[Week 09 - Fuzzing and Other Animals]] · [[Week 11 - AI Will Save Us]]
