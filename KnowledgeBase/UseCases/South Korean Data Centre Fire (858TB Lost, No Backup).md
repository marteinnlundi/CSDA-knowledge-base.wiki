# South Korean Data Centre Fire (858TB Lost, No Backup)

> [!NOTE]
> **TLDR**
> A lithium-battery fire at South Korea's NIRS government data centre in Daejeon (26 Sep 2025) destroyed 96 systems — including "G-Drive," 858TB of civil servants' work files, gone for good because it had **no backup**: it was judged "too large to back up." The other 95 systems, which did have backups, recovered.

## What happened

The fire took out the entire facility. 95 of the 96 destroyed systems had backups and could be restored. G-Drive did not, on the reasoning that its size made backing it up impractical — a single-site, single-copy design for the largest store in the building. Civil service operations were largely at a standstill afterward (only around 18% of networks restored in the early aftermath), and arrests followed over the negligence.

## Why it matters here

- **A pure availability failure**, not an attack — the same [[Defence in Depth|cost-benefit framework]] this course applies to security spend applies here: the "cost" of backing up 858TB was judged too high, but the actual cost of not backing it up turned out to be the entire dataset, permanently.
- **Single site, no redundancy**: the inverse of the lesson in [[NotPetya (2017)]], where a single offline domain controller (saved only by an unrelated power outage) preserved an entire organisation's Active Directory. Here, nothing played that role.
- "Too large to back up" is a rationalisation, not a risk calculation — exactly the kind of decision the lecture's [[Defence in Depth|cost-benefit analysis]] section argues should be made explicitly, in dollars/won, rather than by default.

## See also

- [[Defence in Depth]] · [[NotPetya (2017)]]
- Reading: [[Week 07 - Windows Inside]]
- [Chosun](https://www.chosun.com/english/national-en/2025/10/02/FPWGFSXMLNCFPIEGWKZF3BOQ3M/) · [DatacenterDynamics](https://www.datacenterdynamics.com/en/news/858tb-of-government-data-may-be-lost-for-good-after-south-korea-data-center-fire/)
