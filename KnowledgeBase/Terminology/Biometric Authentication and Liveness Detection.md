# Biometric Authentication and Liveness Detection

> [!NOTE]
> **TLDR**
> Biometrics — fingerprints, faces, voice — are the "something you are" factor in [[Multi-Factor Authentication (MFA)|MFA]]. **Liveness detection** is the attempt to prove a real person is physically present rather than a recording, a mask, or a generated image. Both are now routinely defeated, and the lecture's framing is that identity "isn't just a computer problem" — the attack happens at whatever level of abstraction is weakest.

## "Parasitical" identity management

Before the attacks, the lecture's observation about where identity actually comes from in practice. Most systems do not establish identity themselves; they borrow someone else's:

- **Mobile network operators** usually know who you are — the SIM is literally a *Subscriber Identity Manager*. Spoofable and circumventable (burners), but not trivially.
- **Microsoft / Google / Amazon / Apple accounts**, used as common sign-on for everything else.
- **Biometrics** — fingerprints, pictures, and so on.
- **Bureaucracy** — financial and utility accounts routinely used as ID verification.

Every one of those is an identity assertion inherited from an organisation with its own, different, threat model.

## Biometric hacking, at all levels of abstraction

- **Deepfakes to duplicate images and video.** Silicone masks are expensive but work; virtual camera software is cheaper; AI face-swapping software is cheaper still.
- **Attacking the database itself** — inserting false information, so the stored template matches the attacker rather than the victim.
- **Creating supporting information** — financial accounts and documentation, both trivial to fake.

The worked cases are on [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks]]: virtual cameras and face-swaps against bank KYC onboarding, and a research pipeline that turns a leaked minutiae **template** into a physical silicone fingerprint at about $0.07 a cast.

## The structural problem

A biometric is not a secret and cannot be rotated. A password that leaks is replaced; a fingerprint template that leaks is permanent, and — per the deepfake-fingerprint work — is now sufficient to manufacture the physical artefact. That makes biometrics a reasonable *convenience* factor and a poor *sole* factor, which is why every guide pairs them with [[Multi-Factor Authentication (MFA)|a second factor]] rather than replacing one with the other.

Identity verification also extends well past computers: the lecture's example is loan approvals by financial institutions, where the thing being fooled is a human process with a camera attached.

## See also

- [[Deepfakes and Fake Fingerprints Beating Biometric Identity Checks]] · [[Multi-Factor Authentication (MFA)]] · [[AAA (Authentication, Authorisation and Accountability)]]
- [[Identity and Access Management (IAM)]] · [[Spoofing]] · [[Business Email Compromise (BEC)]]
- Reading: [[Week 08 - Identity and Access Management]]
