# A Conspiracy to Kill IE6

> [!NOTE]
> **TLDR**
> In 2009, a handful of YouTube engineers used loosely-reviewed internal commit access to quietly ship a banner nudging Internet Explorer 6 users to upgrade — without official approval. It worked, and it spread.

## What happened

Chris Zacharias's 2019 first-hand account describes how, in 2009, a small group of YouTube web developers grew frustrated with the engineering cost of supporting the aging, insecure Internet Explorer 6. Using their "OldTuber" commit privilege — a loosely-reviewed internal access tier — they quietly shipped a banner nudging IE6 visitors to upgrade their browser, without going through YouTube's official approval channels.

The change worked, and it spread: Google Docs and other internal properties copied the same approach shortly after. Global IE6 usage share dropped measurably faster in the aftermath.

## Why it matters

This is a story about two things at once: the real cost of supporting insecure legacy software (IE6 by 2009 was a well-known source of unpatched vulnerabilities and a drag on modern web security features), and how **informal, under-reviewed internal access** can end up shaping what an organisation actually ships — for better here, but the same mechanism cuts both ways. It's a useful counterpoint to the course's access-control material: a loosely-governed commit tier is itself an access-control weak point, even when the people using it have good intentions.

## See also

- [[Access Control List vs Capability]] · [[Living off the Land]]
- Reading: [[Week 04 - The Wild Wide Web]]
- [Read the story](https://blog.chriszacharias.com/a-conspiracy-to-kill-ie6)
