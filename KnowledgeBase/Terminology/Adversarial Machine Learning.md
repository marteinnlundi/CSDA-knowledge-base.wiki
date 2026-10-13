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

## See also

- [[Fuzzing]] — the same generate-and-observe idea, aimed at code instead of a model.
- [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks]] — a different flavour of fooling a trained classifier.
- Reading: [[Week 09 - Fuzzing and Other Animals]]
