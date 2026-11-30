---
id: 'b70db51f-a981-4675-93c9-ac224ccfae3e'
title: "Read Plan A's Verification Plan"
tldr: "Read the mechanisms and implementation sequence before judging Plan A's verification regime."
summary_for_tutor: "Read the mechanisms and implementation sequence before judging Plan A's verification regime. Preserve the framing and respond to the learner's reasoning. The reading is three excerpts of the AI 2040 verification supplement: the summary of the plan, the concrete inference-only retrofit, and the 2029 to 2030 implementation sequence. The supplement's figures sit inside the article at their places: the treemap of where the world's AI compute sits on January 1, 2029; the deal implementation timeline; the January 2029 and mid 2029 chip declaration waffle charts; the 2029 and 2032 chip flow restriction scatter charts; the assurance curves for N_ver = 100, 10K and 10M; and the rogue internal deployment detection chart, which has a year slider and a packet size slider."
reading_minutes: 50
tutor_minutes: 0
tags: [wip]
add_to_ai_context:
  - "[[../articles/dean-ai-2040-verification-plan]]"
glossary_terms:
  - "[[../glossary/H100-equivalent]]"
  - "[[../glossary/SL5]]"
---
#### Text
content::
Below are three excerpts from AI 2040's verification supplement: the plan's summary, the concrete inference-only retrofit, and the 2029–2030 implementation sequence, including third-party participation.

- **Option A:** Read these sections closely before writing your essay.
- **Option B:** Skim these sections, then read the Plan S discussion and FAQ in Option B.

#### Article
source:: [[../articles/dean-ai-2040-verification-plan]]
from:: ## Summary of the Plan
to:: **Phase 3. Improve robustness.** Over time the US and China improve the stability and durability of the verification regime, especially through hardware security, verification robustness, and more.

#### Article
from:: <callout title="Concrete inference-only retrofitting proposal." tone="neutral" collapse="open">
to:: Removing major scale out interconnect and e.g., installing some simple sensors and other physical security mechanisms might also suffice for verifying inference-only for an initial phase of a deal (e.g., 1 year) until higher assurance measures are ready for larger amounts of compute and higher stakes workloads.
:::

#### Article
from:: ## 2029-2030: Deal Implementation
to:: Also by the end of 2030, the US and China have set up hardened cold storage facilities where they allow inspectors to verify each other’s stash of AI chips, sized to be bigger than any plausible covert projects (a 5M H100e US bank and a 500K H100e China bank, per our [deal decline supplement](https://ai-2040.com/supplements/deal-decline#preparing-stockpiles-to-align-incentives)), and of relative size to each other similar to pre-deal status quo. These are in places that either side can easily defend. These locations will also be home to verified model weights stashes, so that models that the US and China agree would be positive sum to approve for use in the case of deal dissolution (e.g., models that would be very helpful for safety research and have strong safety cases). Around 2033 there is a model around the automated coder capability milestone that gets approved for the weights stash, and then in 2037 there is a near-frontier (top expert AI) model approved for the cold weights storage.

#### Text
content::
Continue with [[../Lenses/XLab Verification - v-intuitions-a1|Option A: Stress-Test Plan A]] or [[../Lenses/XLab Verification - v-intuitions-b1|Option B: Compare Plan A and Plan S]] if you want to keep exploring Plan A.
