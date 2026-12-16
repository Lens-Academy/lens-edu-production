---
id: 8881aefd-8569-46ba-b323-7f91492f8ab5
title: "Massive Easy-to-Verify SWE Tasks"
tldr: AIs can now often complete software tasks that would take humans months, as long as success is cheap to verify. Greenblatt explains why this shortened his timelines.
summary_for_tutor: "Covers Ryan Greenblatt's argument that AIs can now often complete massive, easy-and-cheap-to-verify software engineering tasks that do not require much novel ideation (ESNI tasks), driven by iterating against test suites until they pass. He explains why this superexponential capability jump shortened his timelines, how much it actually helps with AI R&D, and where taste and judgment remain bottlenecks. An optional Week 1 reading."
---

#### Text
content::
You likely arrived here from one learning outcome, but this reading helps with several: [Automated AI research](/courses/context-accelerator/module/c-acc-m1-lvl2/2-3-how-soon-and-how-fast#automated-ai-research) and [Current AI capabilities](/courses/context-accelerator/module/c-acc-m1-lvl2/2-2-what-drives-ai-progress#current-ai-capabilities). If you haven't worked on the others yet, we recommend reading all the open sections now. It will help you with all of them.

Optional reading. A capability jump that is easy to miss if you only watch headline benchmarks: AIs can now often do very large software tasks whenever success is cheap to verify. Read it for Greenblatt's account of why this shortened his timelines, and where it does and does not accelerate AI R&D.

#### Article
source:: [[../articles/greenblatt-ais-can-now-often-do-massive-easy-to-verify-swe-tasks]]
from:: ### I've updated towards substantially shorter timelines
to:: (A core question is how much it’s important to carefully understand the broader complex whole and think of a good way to do/structure things vs. you can just iterate on smaller components.)

#### Article
from:: ## Why does high performance on ESNI tasks shorten my timelines?
to:: some of the RL can involve the AI using resources that are many times more expensive than the RL rollouts themselves (matching a decent fraction of deployment resource usage scale).[^note-greenblatt-10]

#### Chat
instructions::
TLDR of what the user just read: Ryan Greenblatt reports that AIs can now often complete massive easy-and-cheap-to-verify software engineering tasks (ESNI tasks) that would take humans months, by iterating against test suites until they pass. He argues time-horizon progress on these tasks is superexponential, which shortened his timelines, though he notes AI R&D is only partly made of such tasks and that poor taste and judgment remain real bottlenecks.

Discussion topics to explore:
- Why does "easy and cheap to verify" help at two levels (training and runtime), and why is the gap between verifiable and hard-to-check tasks so large?
- Greenblatt thinks only a moderate fraction of AI R&D is genuinely ESNI. How much should extremely strong ESNI performance actually accelerate AI progress?
- What does he mean by "taste and judgment", and why might it improve more slowly than general agentic capability?
