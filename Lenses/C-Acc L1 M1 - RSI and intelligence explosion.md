---
id: 'bb4ab50c-e41f-4483-bd01-49707efb4fbf'
title: "RSI and intelligence explosion"
tldr: "Recursive self-improvement means AI doing the work of building better AI. Leading AI companies are working towards it, and researchers disagree about how quickly it could develop, whether it would lead to explosive growth and what risks it would create."
reading_minutes: 14
tutor_minutes: 0
tags:
  - wip
---
#### Text
content::
> We focus OpenAI research towards RSI as we believe it is the only way to remain at the frontier of AI research moving forward.

Jakub Pachocki, Chief Scientist at OpenAI, September 2026[^cite-pachocki-2026]

> We are focused on all of the parts that are going to be necessary for self-improvement.

Mark Zuckerberg, CEO of Meta, April 2026[^cite-meta-q1-2026]

> […] since roughly this summer, AI has been advancing drastically faster, driven primarily by AI’s growing ability to build the next generation of AI. This dynamic is called recursive self-improvement, and it is starting to happen [across the industry](https://openai.com/index/an-alien-mind/), including at [Anthropic](https://www.anthropic.com/institute/recursive-self-improvement).

Dario Amodei, CEO of Anthropic, September 2026[^cite-amodei-2026]

> Recursive self-improvement, or RSI, is AI doing the work of building better AI. Whoever gets that loop running first sets the pace for the rest of the field, which is why it is worth tracking closely. Nobody has closed the loop yet. Plenty of teams say they are close.
>
> This directory lists the companies working toward it, from whichever angle they take: models that train their successors, harnesses that run research without a human in the loop, and the infrastructure and data underneath. It stopped being a frontier-lab story some time ago.

RSI List, *The recursive self-improvement landscape*[^cite-rsi-list]

The idea of *recursive self-improvement* (RSI) is no longer confined to theoretical discussions about the distant future of AI. Leading AI companies are already working towards automating increasingly large parts of AI research itself.

[^cite-pachocki-2026]: Jakub Pachocki (2026), *An Alien Mind*. [OpenAI](https://openai.com/index/an-alien-mind/)
[^cite-meta-q1-2026]: Meta (2026), *Q1 2026 Earnings Call Transcript*, p. 16. [Meta](https://s21.q4cdn.com/399680738/files/doc_financials/2026/q1/META-Q1-2026-Earnings-Call-Transcript.pdf)
[^cite-amodei-2026]: Dario Amodei (2026), *We Must Pace the Frontier*. [darioamodei.com](https://darioamodei.com/post/we-must-pace-the-frontier)
[^cite-rsi-list]: RSI List, *The recursive self-improvement landscape*. [rsi-list.com](https://rsi-list.com/)

<callout title="More on RSI plans and prospects" collapse="closed">
#### Text
content::
OpenAI even has a dedicated [Recursive Self-Improvement team](https://openai.com/careers/research-engineer-research-scientist-ai-systems-engineer-rsi-san-francisco/), tasked with building systems capable of conducting AI research. Yet researchers differ in how optimistic they are about RSI and how seriously they view its risks.

- **Jakub Pachocki, Chief Scientist at OpenAI**, in [An Alien Mind](https://openai.com/index/an-alien-mind/), warns that RSI could advance faster than our ability to align and monitor AI systems, and argues for extreme caution.
- **Mark Chen, Chief Research Officer at OpenAI, and John Schulman, co-founder of OpenAI**, in [Can AI Learn to Improve Itself?](https://www.youtube.com/watch?v=h_aA1-R70E8) (~18 min), take a more optimistic view. Chen expresses greater confidence in solving alignment problems, while Schulman emphasises the technical difficulties that may slow progress towards fully autonomous RSI.

Anthropic describes a similar direction in [When AI Builds Itself](https://www.anthropic.com/institute/recursive-self-improvement):

Google DeepMind has already demonstrated narrower examples of AI improving the processes used to develop AI, such as [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/), a system that discovers and optimises algorithms, including algorithms used in AI development.

These are not yet examples of fully autonomous recursive self-improvement. But they suggest that AI-assisted AI development is becoming an important part of how frontier AI research is conducted.
</callout>

#### Text
content::
This prospect is also a source of concern.

#### Article
source:: [[../articles/ahead-iiic-superalignment]]
from:: "By this point, you have probably heard of the AI doomers."
to:: "like first graders trying to supervise people with multiple doctorates."

#### Article
from:: "Simply put, without a very concerted effort"
to:: "hoping for the best simply isn’t a good enough answer on alignment."

#### Text
content::
The next article is by the AI Futures Project, the team of forecasters behind the [AI 2027](https://ai-2027.com/) scenario. Forecasting AI progress is what they do: one of them, Eli Lifland, ranks second on the all-time leaderboard of the RAND Forecasting Initiative.[^cite-aifp-team] They publish their timelines and update them as new evidence comes in.[^cite-aifp-q1-2026] In this post they explain why they now expect AI to automate AI research itself, most likely in 2027.

[^cite-aifp-team]: AI Futures Project (2026), *About*, [AI Futures Project](https://www.aifutures.org/about)
[^cite-aifp-q1-2026]: Daniel Kokotajlo, Eli Lifland, Brendan Halstead (2026), *Q1 2026 Timelines Update*, [AI Futures Project blog](https://blog.aifutures.org/p/q1-2026-timelines-update)

#### Article
source:: [[../articles/larsen-q3-5-timelines-update-looks-like-the-intelligence-explosion-will-happen-in-2027-after-all]]
from:: "_We want to get this post out quickly given the urgency of the topic."
to:: "[**AI 2027 scenario**](https://ai-2027.com/)."

#### Article
from:: "**Now,** [**all of us forecast**]"
to:: "will put us in an extremely bad position."

#### Text
content::
These concerns are not universally shared, and researchers disagree about how quickly recursive self-improvement could develop, whether it would lead to explosive growth, and what risks it would create.

To understand these disagreements, we need to deconstruct the idea of **intelligence explosion**, and how different researchers think about its possibility.

#### Text
content::
Let's get acquainted with some of the terminology used for things going very fast very quickly.

#### Article
source:: [[../articles/aisafety-info-singularity-intelligence-explosion-hard-takeoff]]
from:: "* A **(technological) singularity**"
to:: "that results in hyperbolic growth."

#### Article
from:: "* **"FOOM"**"

#### Article
source:: [[../articles/aisafety-what-is-recursive-self-improvement]]

#### Article
source:: [[../articles/ahead-ii-from-agi-to-superintelligence-the-intelligence-explosion]]
from:: "_AI progress won’t stop at human-level._"
to:: "~0.5 OOMs/year)._"
