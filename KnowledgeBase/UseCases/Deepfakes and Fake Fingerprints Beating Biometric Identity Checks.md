# Deepfakes and Fake Fingerprints Beating Biometric Identity Checks

> [!NOTE]
> **TLDR**
> Two sides of the same failure. Group-IB documents deepfakes defeating bank KYC and biometric face checks at scale — one Indonesian bank saw **1,100+ deepfake loan-fraud attempts**, with estimated nationwide exposure around **$138.5M in three months**. Hacmon, Gorelik and Mirsky (WDC '25) go further down the stack: a leaked fingerprint *template* can be turned into a physical silicone replica for about **$0.07**, with roughly **75% success** against commercial scanners.

## Deepfake fraud against KYC (Group-IB)

How the face check gets beaten:

- **Virtual-camera apps** feed pre-recorded or AI-generated video into a cloned banking app, so the "live" camera feed never comes from a camera.
- **Face-swapping software** impersonates a victim in real time, defeating liveness prompts that assume a recording cannot respond.
- **AI-edited stolen IDs** pass document-verification checks.

Group-IB's defences are all indirect, because the biometric itself cannot be trusted:

- **Device fingerprinting** — spot cloned apps and emulated devices.
- **App and malware monitoring** on the client.
- **Multi-layered device + behavioural + geolocation checks** rather than a single identity assertion.
- **Physical-presence requirements** for high-value actions.
- **Shared ID blocklists** across institutions.

## Deepfake fingerprints (WDC '25, ACM)

The first demonstrated end-to-end pipeline from a stored template to a working physical spoof:

1. Preprocess the image and extract **minutiae** using NIST tools.
2. Feed the minutiae template through a **Pix2Pix** network to generate a realistic fingerprint image.
3. **3D-print a mold** from that image and cast a **silicone replica** — about $0.07 each.
4. Present it to a commercial scanner: **~75% success**.

The significance is the starting point. This does not need a latent print lifted from a glass; it needs the *template*, which is exactly what a biometric database stores — so a leaked template database is now a leaked set of usable fingerprints.

## Why it matters here

- **A biometric is not a secret and cannot be rotated.** A leaked password is replaced; a leaked minutiae template is permanent. See [[Biometric Authentication and Liveness Detection]].
- **Identity verification is not only a computer problem** — the lecture's point. The thing being fooled in the Group-IB cases is a lending process with a camera bolted on, and the supporting documentation is trivial to fake.
- **It argues for layers, not a better sensor** — device, behaviour and geolocation signals around a biometric, which is the [[Defence in Depth]] argument applied to identity, and why biometrics belong *inside* [[Multi-Factor Authentication (MFA)|MFA]] rather than replacing it.

## See also

- [[Biometric Authentication and Liveness Detection]] · [[Multi-Factor Authentication (MFA)]] · [[Identity and Access Management (IAM)]]
- [[Spoofing]] · [[Business Email Compromise (BEC)]] · [[Romance Scam]] · [[Defence in Depth]]
- Reading: [[Week 08 - Identity and Access Management]]
- [Group-IB](https://www.group-ib.com/blog/deepfake-fraud/) · [ACM DL](https://dl.acm.org/doi/10.1145/3709022.3736542) · [code](https://github.com/PenlessPan/Deepfake-Fingerprint-Generation-Pipeline)
