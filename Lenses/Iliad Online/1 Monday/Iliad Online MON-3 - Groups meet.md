---
id: 'b341768b-f428-4376-b9ab-f5840516aeeb'
title: "Groups meet"
duration_minutes: 30
upstream_key: "iliad-online#MON-3"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/alignment/ai-alignment-intro/"
authors:
  - "Leon Lang (Iliad)"
  - "Margot Stakenborg"
source_url: "https://iliad-intensive.org/alignment/ai-alignment-intro/"
---

#### Text
content::
*With your group, 30 minutes.*

Meet your group in your breakout room on the Zoom call. Each person: who you are, what you work on, why you signed up. Then pick one prompt below and discuss it.

Post your questions in **#online-questions** on Iliad's Discord, in the post **Alignment**.

#### Text
content::
**Discuss:** Introductions: who you are, what you work on, why you signed up (15 minutes).

#### Text
content::
\## Session 2: Alignment problem decompositions

*15 minutes. Pick one prompt.*

**11\:35–12\:30.** 5 min introduction, 25 min reading, 15 min discussion, 10 min debrief.

Spend **25 minutes** reading the following texts, concentrating on the one most interesting to you.

* [Training stories](https://www.alignmentforum.org/posts/FDJnZt8Ks2djouQTZ/how-do-we-become-confident-in-the-safety-of-a-machine) 
  * Read everything before the section "How mechanistic does \[...\]"  
* [Reward misspecification](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/)  
* [Goal misgeneralization](https://deepmind.google/blog/how-undesired-goals-can-arise-with-correct-rewards/)  
* [On soft inductive biases](https://arxiv.org/abs/2503.02113)
	* [Emergent misalignment](https://arxiv.org/abs/2502.17424)

Discuss in groups of 3–5 for **15 minutes**. Possible prompts:

- Think of well-known or imagined misalignment scenarios: Can you think of some that clearly fall into the reward misspecification or goal misgeneralization category? Are some not clearly in either of them?
- What problem with "outer" and "inner" misalignment is the terminology of "training stories" trying to solve? Construct examples where training stories seem more appropriate than inner/outer alignment as a framework.
- Think of concrete ways in which modern deep learning systems generalize beyond their explicit training examples. What inductive biases may underlie these examples? Is it always possible to come up with a "clean description" of those biases? Is the inductive bias you come up with enforced in the architecture, or more implicit?
    - Perhaps: Discuss this explicitly for the case of "emergent misalignment".
