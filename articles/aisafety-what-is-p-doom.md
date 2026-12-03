---
title: "What is \"p(doom)\"?"
author:
  - "AISafety.info"
source_url: "https://aisafety.info/questions/NM24/What-is-pdoom"
published: 2026-11-30
created: 2026-12-01
accessed: 2026-12-01
llm-review:
  date: 2026-12-01
  model: "opus"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-01
    kind: "live"
description: "The term p(doom) is a shortening of \"probability of [AI] doom,\" i.e., how likely an AI-caused existential catastrophe is to happen."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

The term _[p(doom)](https://en.wikipedia.org/wiki/P\(doom\))_ is a shortening of "probability of \[AI\] doom," i.e., how likely an AI-caused [existential catastrophe](https://aisafety.info/questions/89LL/What%20are%20existential%20risks%20\(x-risks\)%3F) is to happen.[^note-other-definitions] In the AI risk discourse, people will often say that they "have a p(doom) of X%," which means they believe an AI-caused existential catastrophe is X% likely to occur.

In this context, “probability” is meant as [subjective probability](https://plato.stanford.edu/entries/probability-interpret/#SubPro). If someone gives a p(doom) of 20%, they don’t mean that doom has happened 20% of the time in some reference class,[^note-frequentist] or that they have a formal model that justifies that exact number. Rather, they’re expressing their own vague intuitive degree of uncertainty. Compare this situation to watching a sports game and thinking it’s 20% likely that team A will win. That means you might be willing to bet at 4 to 1 odds against team A — even if these teams have never played each other before, and you don’t have any past results to count.

Estimates of p(doom) [vary greatly](https://pauseai.info/pdoom), and people with a high p(doom) sometimes get called “[doomers](https://aisafety.info/questions/NM1Z/What%20is%20an%20%22AI%20doomer%22%3F).” Because different people might have different "doom" scenarios in mind when using the term, comparing two people's p(doom)s may not always make sense.

Although the word “doom” suggests inevitability, “p(doom)” is not meant to express the probability that a catastrophe is inevitable, but simply the probability that a catastrophe happens.

### Why use p(doom)? ^why-use-p-doom

Some people share their beliefs in the form of probabilities to avoid ambiguities in ordinary language. “I’m optimistic”[^note-lina-khan] may mean “p(doom) is below 1%” to one person, and “p(doom) is below 20%” to another. Using non-quantitative terms would hide this large disagreement.

### Criticisms of the term ^criticisms-of-the-term

Michael Nielsen [claims](https://michaelnotebook.com/xrisk/) that people in the AI industry use the concept fatalistically, taking the probability of doom as set in stone regardless of their own choices.

[Isaac King notes](https://www.lesswrong.com/posts/EwyviSHWrQcvicsry/stop-talking-about-p-doom) people mean different things by “p(doom)”:

-   Some include dystopian futures, others only include human extinction.
-   Some only include disasters that happen by, say, 2040.
-   Some use doom to mean x-risks due to misaligned AI, others use it to mean all x-risks arising from powerful AI, including through misuse.

p(doom) includes the probability of AI _causing_ doom, but not the probability of AI _preventing_ doom, such as by preventing a nuclear war that would have ruined human civilization. If we’re deciding whether to build AI, we should be thinking about AI’s _net_ effect on the probability of doom, and how that depends on our strategies. But “net p(doom)” isn’t the full story, either: if both the risks and the benefits are high, there’s a lot of room for good safety strategies to increase the net value, but if both are low, then there’s not.

[^note-other-definitions]: Other definitions of doom exist — see the “Criticisms of the term” section.
[^note-frequentist]: To a [frequentist](https://en.wikipedia.org/wiki/Frequentist_probability), this is what it means to say that something has a "probability". This approach cannot be used here since the number of times humanity has become extinct in the past is zero. If we [widen](https://www.lesswrong.com/posts/SgYz4YPKridWXJSE6/analyzing-the-historical-rate-of-catastrophes) the reference class to include either species extinctions or causes of mass human deaths, we can derive base rates, but there are good reasons to take these with a grain of salt.
[^note-lina-khan]: For instance, [Lina Khan](https://en.wikipedia.org/wiki/Lina_Khan), chair of the FTC, says when asked about her p(doom) that she’s an optimist. The interviewer asks if this means her p(doom) is 0%, and she answers, “[no, no, more like 15%](https://www.youtube.com/shorts/RZRFTNZoBWE?app=desktop)”!
