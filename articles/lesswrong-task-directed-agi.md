---
title: "Task-directed AGI"
author:
  - "LessWrong"
source_url: "https://www.lesswrong.com/w/task-directed-agi"
published: 2026-12-15
created: 2026-12-15
accessed: 2026-12-15
llm-review:
  date: 2026-12-15
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-15
    kind: "live"
description:
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

A task-based AGI is an AGI [intended](https://www.lesswrong.com/w/intended-goal) to follow a series of human-originated orders, with these orders each being of limited scope - "satisficing" in the sense that they can be [accomplished using bounded amounts of effort and resources](https://www.lesswrong.com/w/task-ai-goal) (as opposed to the goals being more and more fulfillable using more and more effort).

In [Bostrom's typology](https://www.lesswrong.com/w/strategic-agi-typology), this is termed a "Genie". It contrasts with a "Sovereign" AGI that acts autonomously in the pursuit of long-term real-world goals.

Building a safe Task AGI might be easier than building a safe Sovereign for the following reasons:

-   A Task AGI can be "online"; the AGI can potentially [query the user](https://www.lesswrong.com/w/querying-the-agi-user) before and during Task performance. (Assuming an ambiguous situation arises, and is successfully identified as ambiguous.)
-   A Task AGI can potentially be [limited](https://www.lesswrong.com/w/limited-agi) in various ways, since a Task AGI doesn't need to be _as powerful as possible_ in order to accomplish its limited-scope Tasks. A Sovereign would presumably engage in all-out self-improvement. (This isn't to say Task AGIs would automatically not self-improve, only that it's possible _in principle_ to limit the power of a Task AGI to only the level required to do the targeted Tasks, _if_ the associated safety problems can be solved.)
-   Tasks, by assumption, are limited in scope - they can be accomplished and done, inside some limited region of space and time, using some limited amount of effort which is then complete. (To gain this advantage, a state of Task accomplishment should not go higher and higher in preference as more and more effort is expended on it open-endedly.)
-   Assuming that users can figure out [intended goals](https://www.lesswrong.com/w/intended-goal) for the AGI that are [valuable](https://www.lesswrong.com/w/value) and [pivotal](https://www.lesswrong.com/w/pivotal-act), the [identification problem](https://www.lesswrong.com/w/task-identification-problem) for describing what constitutes a safe performance of that Task, might be simpler than giving the AGI a [complete description](https://www.lesswrong.com/w/complete-description) of [normativity in general](https://www.lesswrong.com/w/value). That is, the problem of communicating to an AGI an adequate description of "cure cancer" (without killing patients or causing other side effects), while still difficult, might be simpler than an adequate description of all normative value. Task AGIs fall on the narrow side of [Ambitious vs. narrow value learning](https://www.lesswrong.com/w/ambitious-vs-narrow-value-learning).

Relative to the problem of building a Sovereign, trying to build a Task AGI instead might step down the problem from "impossibly difficult" to "insanely difficult", while still maintaining enough power in the AI to perform [pivotal acts](https://www.lesswrong.com/w/pivotal-act).

The obvious disadvantage of a Task AGI is [moral hazard](https://www.lesswrong.com/w/moral-hazards-in-agi-development) - it may tempt the users in ways that a Sovereign would not. A Sovereign has moral hazard chiefly during the development phase, when the programmers and users are perhaps not yet in a position of special relative power. A Task AGI has ongoing moral hazard as it is used.

[Eliezer Yudkowsky](https://www.lesswrong.com/users/eliezer_yudkowsky) has suggested that people only confront many important problems in value alignment when they are thinking about Sovereigns, but that at the same time, Sovereigns may be impossibly hard in practice. Yudkowsky advocates that people think about Sovereigns first and list out all the associated issues before stepping down their thinking to Task AGIs, because thinking about Task AGIs may result in premature pruning, while thinking about Sovereigns is more likely to generate a complete list of problems that can then be checked against particular Task AGI approaches to see if those problems have become any easier.

Three distinguished subtypes of Task AGI are these:

-   **[Oracles](https://www.lesswrong.com/w/oracle)**, an AI that is intended to only answer questions, possibly from some restricted question set.
-   **[Known-algorithm AIs](https://www.lesswrong.com/w/known-algorithm-non-self-improving-agent)**, which are not self-modifying or very weakly self-modifying, such that their algorithms and representations are mostly known and mostly stable.
-   **[Behaviorist Genies](https://www.lesswrong.com/w/behaviorist-genie)**, which are meant to not model human minds or model them in only very limited ways, while having great material understanding (e.g., potentially the ability to invent and deploy nanotechnology).

# Subproblems ^subproblems

The problem of making a safe genie invokes numerous subtopics such as [low impact](https://www.lesswrong.com/w/low-impact), [mild optimization](https://www.lesswrong.com/w/mild-optimization), and [conservatism](https://www.lesswrong.com/w/conservative-concept-boundary) as well as numerous standard AGI safety problems like [reflective stability](https://www.lesswrong.com/w/reflective-stability) and safe [identification](https://www.lesswrong.com/w/value-identification-problem) of [intended goals](https://www.lesswrong.com/w/intended-goal).

([See here for a separate page on open problems in Task AGI safety that might be ready for current research.](https://www.lesswrong.com/w/open-subproblems-in-aligning-a-task-based-agi))

Some further problems beyond those appearing in the page above are:

-   **Oracle utility functions** (that make the Oracle not wish to leave its box or optimize its programmers)
-   **Effable optimization** (the opposite of [cognitive uncontainability](https://www.lesswrong.com/w/cognitive-uncontainability))
-   **Online checkability**
    -   Explaining things to programmers [without putting the programmers inside an argmax](https://www.lesswrong.com/w/user-maximization) for how well you are 'explaining' things to them
-   **Transparency**
-   [Do What I Mean](https://www.lesswrong.com/w/do-what-i-mean-hierarchy)
