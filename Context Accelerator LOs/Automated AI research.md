---
id: 96484954-526b-4a10-bcf5-388e9e448d9c
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand that AI could take over the work of AI research, speeding up its own progress. Understand the arguments about how close that is to happening, and what could slow the feedback loop down. AI already does a lot of the coding in AI companies, and coding is part of AI research, but AI research also requires judgment about which approaches to try, and compute to experiment with them.

In November 2026, a report came out about Anthropic's research being sped up by AI. Many in the AI safety community now believe it's likely that we'll see highly advanced AI in a few years. If you understand the arguments around that claim, you'll be better able to evaluate whether timelines are short, what it would look like for companies to automate their research further, and what strategies might help. 

**What you'll be able to do:**
- When asked, explain in a few sentences the argument that AI could automate AI research and why that could make AI progress speed itself up.
- When asked, say in a sentence or two why AI's coding ability matters especially for automating AI research.
- Given one of the **possible bottlenecks**, say how it could slow down the feedback loop, and how someone who expects automation to come fast would reply.
- Given one of the **kinds of evidence**, or a reported figure of that kind, say what it does and doesn't show about how close AI research is to being automated.
- When asked, say roughly what METR found in its November 2026 assessment of Anthropic: how much faster Anthropic's research is moving, how much of that speedup METR put down to AI, and why the estimate is uncertain.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Possible bottlenecks:**
- limited compute for running experiments
- research taste: choosing which ideas and directions to pursue
- ideas getting harder to find as the easy gains are used up
- research tasks that are hard to specify or check
- the parts of research that still need humans, which set the pace

**Kinds of evidence:**
- the share of a company's code written by AI
- staff's own estimates of how much AI speeds them up
- controlled trials of developer productivity with and without AI
- benchmarks of AI on AI research tasks
- tests of AI on open-ended research projects
- independent assessments of research speed inside a company (METR's assessment of Anthropic)
- AI companies' stated targets for automating their own research

**Common confusions:**
- "AI writes most of the code at the lab, so research must be going many times faster."
- "Staff say AI makes them much faster, so it must."
- "AI can't yet do a whole research project on its own, so it isn't speeding up AI research."

%% Not covered here: the terms and the basic intelligence-explosion argument ([[Takeoff and intelligence explosion]]); how fast takeoff would be ([[Takeoff speed debate]]); using AI to do alignment research (AI-assisted alignment research). %%

%% Why this node, and why these parts: We're including this node because automated AI research is the hinge of most current short-timeline and fast-takeoff views, and as of late 2026 it is no longer hypothetical: companies say AI writes most of their code and an independent assessor has measured a speedup. The argument and the coding link are here so learners see why this milestone, rather than AGI in general, is what forecasters watch. The bottlenecks are here because the node is contested and they are where skeptics push back; the evidence kinds and confusions because the public figures (share of code, self-reported uplift) are easy to over-read, and judging them is the practical skill. We kept METR's assessment as the one named finding because it's the measurement the scope note asks for and the one people cite. We left the terms and general intelligence-explosion argument to Takeoff and intelligence explosion, the size of the speed-up after automation to Takeoff speed debate, and forecast dates to Timeline forecasts. %%

## Self-check
How well could you judge a claim that AI is starting to speed up AI research?
- Well. I could explain the feedback-loop argument, what might slow it, and what the evidence so far shows. → mastered
- I know the basic argument, but not the bottlenecks or the evidence. → check
- I've heard the idea, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires
- [[../_deprecated/Context Accelerator LOs/AI agents]]
- [[Takeoff and intelligence explosion]]

## Helpful first
- [[AI time horizons]]
- [[Current AI capabilities]]

## Lenses
AI companies now use AI to help build the next AI, speeding up progress. Start with METR's independent assessment at Anthropic. After weeks with Anthropic's internal data, METR estimates that capability progress is about twice as fast as in 2024–25, and puts about 80% of that down to AI, with AI mostly providing assistance rather than doing autonomous work. Read the Executive summary and Key findings.

- [[../Lenses/metr-independent-assessment-of-ai-rd-acceleration-at-anthropic-in-october-2026|METR's independent assessment of AI R&D acceleration at Anthropic]]

Could this speed-up feed on itself? In the next lens, Forethought argues that AI doing AI research could speed itself up on existing chips alone. It also names two limiting factors: experiments being bottlenecked on compute, and each training run taking months. If this feedback-loop argument, or why it might fizzle out, is new to you, read the Summary.

- Optional: [[../Lenses/forethought-will-ai-rd-automation-cause-a-software-intelligence-explosion|Will AI R&D Automation Cause a Software Intelligence Explosion?]]

In the next lens, Anthropic gives its own account: Claude writes over 80% of merged code, and staff report about 4x more output, which the authors think overstates the real gain. If you're unsure what can be concluded based on the percentage of code written by AI, read the section "Evidence from within Anthropic".

- Optional: [[../Lenses/anthropic-when-ai-builds-itself|When AI builds itself (Anthropic)]]

So AI already speeds up AI research, but how much, and whether the speed-up will feed on itself, is still open. If you're interested in diving deeper into the arguments around this, take a look at the rest of the lenses.

- Going further: [[../Lenses/AIF - The Case for Multi-Decade AI Timelines|The Case for Multi-Decade AI Timelines]]: the skeptic's side, from Epoch's Ege Erdil: why compute and data bottlenecks could make a software-only feedback loop fizzle. Read the section "A software singularity is unlikely".
- Going further: [[../Lenses/metr-measuring-the-impact-of-early-2025-ai-on-experienced-open-source-developer-productivity|Measuring the impact of early-2025 AI on experienced open-source developer productivity (METR)]]: experienced developers took 19% longer with AI tools while believing AI had sped them up by about 20%. Newer tools have overtaken these results, but the gap between felt and measured speed-up still matters.
- Going further: [[../Lenses/AIF - Massive Easy-to-Verify SWE Tasks|Massive Easy-to-Verify SWE Tasks]]: Ryan Greenblatt on why AI races ahead on coding tasks whose success is cheap to check, while much AI research is not like that. Read "What's going on with these easy-and-cheap-to-verify tasks?" and "How much does extremely high performance on ESNI tasks help with AI R&D?".
- Going further: [[../Lenses/jungco-openai-ai-research-intern-what-3-1-workdays-mean|OpenAI's AI research intern is here: what 3.1 workdays mean (eWeek)]]: OpenAI's targets for an AI research intern and an automated researcher, and what its "intern" does while humans set priorities and judge results.
- Going further: [[../Lenses/kirgis-can-ai-agents-conduct-open-ended-ai-research-early-evidence-from-two-case-studies|Can AI agents conduct open-ended AI research? (arXiv)]]: frontier agents did all the engineering on an open research question unaided, but made little progress on the research itself. Somewhat technical; read the abstract and introduction.
- Going further: [[../Lenses/davidson-how-quick-and-big-would-a-software-intelligence-explosion-be|Software Intelligence Explosion]] %% Noah's CG list 🟢 %%

## Tests
#### Question: Open
id:: 6cf5873b-452d-4f42-bbd1-ba3c63546fd2
level:: basic
content:: When AI automates most jobs—like accounting or manufacturing—it usually gives a fixed boost, such as making the work twice as fast from then on. If AI automated most AI research, would that work the same way, or differently? Explain why.
example-answer:: It would work differently because automating AI research creates a self-reinforcing feedback loop rather than a one-time speedup. When AI helps build the next, more capable generation of AI, those improved systems can do AI research even faster and better, accelerating the following generation further so AI progress keeps getting faster rather than settling at a steady new pace.
assessment-instructions:: Target mental model: When AI systems do AI research, they help build the next generation of more capable AI systems. Because those improved systems can then do AI research even better or faster, they speed up the development of the following generation even further. Rather than causing a one-time speedup that stays at a steady new pace, each gain in AI capability improves the AI researchers themselves, creating a self-reinforcing feedback loop in which AI progress keeps getting faster.

#### Question: Open
id:: 1e06e71e-b4a2-4df8-89f9-ac25034712f3
content:: Some argue that once AI can do much of the work of AI research, AI progress could speed itself up. In a few sentences: explain the feedback loop behind this argument; name the effect of ideas getting harder to find that pulls the other way; and say what decides which of the two wins.
assessment-instructions:: Score out of 100.
- 40: The loop: AI doing research adds research effort (more, faster or cheaper "researchers", e.g. many copies working in parallel), which produces better AI, which can then do research better or faster again, so progress feeds on itself and accelerates.
- 30: Ideas getting harder to find: as the easy gains are used up, each further improvement takes more research effort than the last, so the extra effort from AI might only keep progress steady (or let it slow) rather than speed it up.
- 30: What decides: whether each improvement in AI adds more research effort (or research speed) than the extra effort the next improvement needs; any one of: "the returns to research", "whether better AI boosts research faster than problems get harder", "whether each doubling of effort gives more than a doubling of capability" or equivalent. Compute limits as an extra brake are fine to mention but don't earn this element alone.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "AI that does AI research adds researchers, which makes better AI, which does research even faster, so the loop accelerates. But ideas get harder to find, so each improvement needs more effort than the last. It speeds up only if each gain in AI adds research effort faster than the difficulty rises."

#### Question: Choice
id:: d2db59de-b59d-40c5-ad7d-b086b5a413b9
content:: The feedback-loop argument says AI could speed up its own progress by doing AI research. What does AI have to be able to do for this loop to start?
options::
- [x] Make developing the next, better model go faster
- Do AI research better than the best human researchers can
- Run whole research projects with no human involvement
- Change its own weights directly while it is running
shuffle:: true

#### Question: Choice
id:: adc0118b-2c1f-4435-acbd-9633754da404
content:: Many forecasters treat AI that codes as well as top engineers as the first big step toward automating AI research. What is the main reason?
options::
- [x] A large share of the daily work of building new models is writing and debugging code
- An AI's abilities are written in its source code, so a good coder can rewrite itself
- An AI that codes well can copy itself onto more computers to run more research
- Coding is the hardest skill for AI, so mastering it means it can do the rest
shuffle:: true

#### Question: Open
id:: c9068889-480d-4ffb-ad00-37b3b5dc7756
content:: Suppose that in a few years a lab can run thousands of AI copies, each doing the work of a good AI researcher, but it has no more computer chips than before. Name the specific way limited compute could keep its research from speeding up much, and give one reply that someone who expects fast automation would make. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The mechanism: research progress depends on running experiments (training runs, tests), which need compute; with fixed compute, the extra AI researchers compete for the same limited number of experiments, so progress is held back by how many experiments can be run, not by how many researchers there are.
- 50: A reply, any one of: AI researchers could use compute more efficiently (smaller or cheaper experiments, extrapolating from small runs, choosing better which experiments to run, fewer bugs and wasted runs); research labour can partly substitute for compute; algorithmic improvements make each run cheaper, freeing compute; more chips keep arriving over time. A reply that only denies compute matters, with no reason, doesn't count.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Every idea has to be tested with experiments that need compute, so with the same chips the extra AI researchers just queue for the same experiments. Optimists reply that AI researchers would use compute far more efficiently, running smaller experiments and picking better which ones to run."

#### Question: Open
id:: 4b007d3c-93dd-4107-9ee1-7c627fe940fd
content:: AI agents now score well on benchmarks of AI research engineering tasks, which have clear goals that can be checked automatically. A researcher says: "That's real progress, but it doesn't yet show AI can take over AI research." How far is the researcher right? Name one specific part of AI research that is unlike these benchmark tasks, and say why that difference matters for how quickly AI can take it over. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Names a part of AI research unlike the benchmark tasks, any one of: choosing which ideas or directions to pursue (research taste); judging whether a result is meaningful or a method is worth scaling; open-ended problems where the goal isn't clearly specified; work whose success can only be checked slowly or expensively (e.g. only after large training runs).
- 50: Why it matters, any one of: AI improves fastest where success is cheap and reliable to check (it can be trained on it, and can check its own work); where checking is slow, costly or a matter of judgment, AI's mistakes are harder to catch and it is harder to train, so humans stay in the loop and set the pace.

The answer needn't fully agree with the researcher; an answer that names such a part and explains why it matters passes even if it also stresses that the benchmark progress is significant.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right. Choosing which research directions are worth pursuing has no quick automatic check, and AI gets good fastest at tasks where success is cheap to verify, so this part will lag and humans will keep setting the pace."

#### Question: Open
id:: c556fae2-22d2-4a9a-8a8d-fc511cafe762
content:: Suppose that at some point AI does most of the work of AI research almost instantly, but some parts of the work still need human researchers working at their old pace. What would limit how much faster research could go, and what would have to happen for it to go much faster than that? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The limit: the parts humans still do take as long as before, so they set the pace; however fast AI does the rest, research can't go faster than the human share allows (e.g. if humans still do a tenth of the work, at most about 10x). An answer that says research could speed up without limit while humans still do part of the work doesn't count.
- 50: What would have to happen, any one of: AI takes over the remaining human parts too (or most of them), so the human share shrinks; humans do their parts faster; the work is reorganised so less of it waits on humans.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The parts humans still do take as long as before, so they cap the speedup: if humans do a tenth of the work, research can go at most about ten times faster. To go much faster, AI would have to take over those parts too."

#### Question: Open
id:: cf8d5dbd-c488-4001-99bc-e1e0c83cc8d0
content:: An AI company says its models now write about 80% of the code its staff merge. A commentator concludes that the company's research must therefore be going about five times faster. How far does the code figure support that conclusion? Say what the figure leaves out that you would need to know. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: The share of code written by AI isn't the share of research work saved, with a reason, any one of: writing code is only part of research (deciding what to try, waiting for experiments and compute, analysing results, reviewing), so those parts still take as long; humans still spend time prompting, reviewing and fixing the AI's code; AI may write extra code that wouldn't otherwise have been written, so the share of code says little about work replaced; more code isn't the same as more research progress, so you'd need a measure of how fast results or capabilities are improving. An answer that accepts the fivefold figure doesn't pass.

Background for the marker: Anthropic said in 2026 that Claude writes about 80% of its merged code; METR's independent assessment (November 2026) estimated Anthropic's capability progress at about 2x its 2024–25 rate. The answer needn't cite either.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not much. Coding is only part of research; picking ideas, waiting on experiments and reviewing results still take as long, so you'd need to know how much of the total time AI saves, or a direct measure of how fast progress is going."

#### Question: Open
id:: 96670f33-e15c-4171-987e-77e1ce2f4161
content:: Staff at AI companies are often polled on how much AI speeds up their own work, and the average answers can be large, sometimes ten times or more. Give one reason such a poll could overstate how much faster the company's research is going, and name one kind of evidence that would measure the speedup more reliably. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason, any one of: people misjudge their own speedup (in a 2025 controlled trial, experienced developers believed AI made them about 20% faster when it made them about 19% slower); a speedup on a person's own tasks doesn't carry over to the whole research effort, which is held back by other parts (compute, experiments, other people's work); polls can be quick, low-effort or unrepresentative; people may count extra work that wouldn't have been done otherwise; enthusiasm or novelty.
- 50: Better evidence, any one of: controlled trials comparing the same tasks with and without AI; measuring how fast the company's results or capabilities are actually improving (e.g. benchmark trends over time) compared with before; an independent assessment using the company's internal data.

Background for the marker: in Anthropic's October 2026 Slack polls, staff reported about 12x uplift; METR, which called these polls very loose evidence, estimated overall capability progress at about 2x its 2024–25 rate.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "People are bad at judging their own speedup, and a faster individual doesn't make the whole pipeline faster if experiments are the bottleneck. A controlled trial, or measuring how fast capabilities improve compared with before, would be more reliable."

#### Question: Choice
id:: 5000b544-6464-4af4-828e-bb1861a8015c
content:: In November 2026, METR published an independent assessment of AI research at Anthropic, based on weeks with the company's internal data. By METR's estimate, how fast were Anthropic's AI capabilities improving compared with their 2024–25 rate?
options::
- [x] About twice as fast
- About twelve times as fast
- About five times as fast
- At about the same rate
shuffle:: true

#### Question: Open
id:: cfd5b428-8b70-4e4f-8f51-a2dfbfa3ea43
content:: In a 2026 test, frontier AI agents were given six days on the central question of an unpublished AI research paper. They did all the engineering unaided but made little progress on the research question itself. Given results like this, was AI speeding up AI research by late 2026? Answer yes or no, and explain the main way it was or wasn't, in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Yes (at least at some labs), because AI can speed up research without doing whole projects on its own: it assists human researchers with parts of the work (writing and debugging code, running experiments, analysis), while humans set directions and judge results, so the humans get through research faster. An answer of "no" doesn't pass, nor one that says AI can't speed up research until it can do research autonomously.

Background for the marker: METR's independent assessment (November 2026) estimated Anthropic's capability progress at about 2x its 2024–25 rate, attributing perhaps 80% of the acceleration to AI, mainly through assistance rather than autonomous work. The answer needn't cite it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes. AI doesn't need to do the whole project; by doing the coding and experiments for human researchers, it lets them move faster."

#### Question: Open
id:: 00835c32-9cb0-4c42-8bde-f90008968172
content:: In September 2026 OpenAI said it had met its target of an "AI research intern": agents that work on research tasks for long stretches while humans set priorities and judge the results. What does an announcement like this show about how close AI research is to being automated, and what doesn't it show? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it shows, any one of: AI agents can now carry out substantial, well-defined parts of research work (engineering, running experiments) for long periods with limited help; the company is making the progress it planned toward its stated goal of an automated researcher (by March 2028); a real share of research labour is being handed to AI.
- 50: What it doesn't show, any one of: the parts left to humans, choosing priorities and judging results, are the hard parts that full automation needs; the company defines and judges its own target, with no independent check; measures such as how many hours agents run count running time, not useful output; it doesn't measure how much faster research overall is going.

Background for the marker: OpenAI's stated targets were a research intern by September 2026 and an automated AI researcher by March 2028; it said on 6 September 2026 that it had met the first; reported figures such as 3.1 agent-workdays per human workday measure agent running time, and agents still often needed human help.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It shows agents can now do long stretches of well-defined research work. It doesn't show they can choose what to research or judge results, which humans still do, and it's the company's own measure, not a measure of how much faster research is going."
