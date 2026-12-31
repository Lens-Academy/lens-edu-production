---
id: 13258d8f-2aa6-40bc-9aad-d26fed71b0db
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what it means for problems to be "legible" or "illegible" in the AI safety context. Some problems are easy for leaders, funders and researchers to see, and it's easy to recognize when progress is made on them. Other problems matter just as much, but are hard to see or measure. Be able to explain why research tends to drift toward legible problems. 

Wei Dai has argued that solving legible problems with AI systems just speeds up deployment and brings the illegible problems about sooner. Understanding this argument, and the responses, lets you reason better about the net effects of working on different kinds of AI safety problems.


**What you'll be able to do:**
- Given one of the **example problems**, or a new safety problem, say whether it is more legible or more illegible, to whom, and why.
- When asked, list the main **reasons work drifts toward legible problems**, and given a description of a research project or field, say which of them are at work.
- Given a claim that AI safety is in hand because there is so much activity (papers, researchers, benchmarks, safety teams), say in a sentence or two why all that activity doesn't show the hard problems are being addressed.
- Given one of the **claims in the debate**, say in a sentence or two what it says and what it would imply for choosing what to work on.

**Example problems:**
- models helping with bioweapons
- jailbreaks
- offensive or politically slanted outputs
- models flattering users or encouraging delusions
- whether an AI is competent at philosophy and ethics
- conflicts between the values of different humans
- human influence eroding gradually without a single failure

**Reasons work drifts toward legible problems:**
- progress is easy to show in papers, benchmarks and demos
- funders, employers and companies reward visible results
- legible problems give faster, clearer feedback
- companies have to fix them before they can ship
- illegible problems are hard for researchers to notice in the first place

**Claims in the debate:**
- that legible problems would stop deployment anyway, so solving them mainly brings deployment forward
- that making an illegible problem legible is nearly as good as solving it
- that work on legible problems builds the knowledge needed for the illegible ones
- that legible problems don't always stop deployment
- that a problem can be legible to researchers but not to policymakers ("legible to whom?")

%% Not covered here: optimizing a proxy until it diverges from the goal (Goodhart's law); safety work directly speeding up capabilities (Capabilities externalities); why alignment lacks agreed methods ([[Pre-paradigmatic alignment]]). %%

%% Why this node, and why these parts: We're including this node because counting safety activity (papers, headcount, safety teams) is a common way to judge whether AI risk is being handled, and it misleads when the activity clusters on problems that are easy to see. The drift reasons are the core mechanism and make the idea usable when judging a field or a research plan. We include Wei Dai's deployment-gating argument and its objections because it's the source of the framing and has practical consequences for what to work on, but it's contested, so it's taught as positions rather than a conclusion. The examples let learners apply the distinction; we chose some where most people would agree on the direction, but legibility depends on the audience, so questions should ask "more or less legible, to whom". We left out Wei Dai's full list of philosophical problems and the general Goodhart dynamic, which has its own node. %%

## Self-check
How much have you thought about which important AI safety problems few people work on, and why?
- A lot. I could name several important problems that are neglected and say why few people work on them, and it shapes what I'd choose to work on. → mastered
- Some. I could name one or two and roughly say why, but it doesn't really change what I'd work on. → prime
- Not much. I couldn't really name any or say why. → learn

## Requires

## Helpful first
- [[Goodhart's law]]

## Lenses
Some AI safety problems are legible: leaders and policymakers can see them, so they wouldn't deploy a system while the problem looked unsolved. Others are illegible. Start with the next lens: Wei Dai's short post that names this split. He argues that solving legible problems mainly brings deployment forward, while making an illegible problem legible is nearly as good as solving it. Then read the comments below the post, which push back on parts of his argument.

- [[../Lenses/dai-legible-vs-illegible-ai-safety-problems|Legible vs. Illegible AI Safety Problems (LessWrong)]]

In the next lens, Linch replies to that post. He argues that some legible harms, like AI psychosis, don't stop deployment, asks "legible to whom?", and suggests leaders may have reasons not to see some problems. His example of a legible fix that sped deployment is RLHF.

- [[../Lenses/linch-legible-ai-safety-problems-that-dont-gate-deployment|Legible AI Safety Problems That Don't Gate Deployment (The Inchpin)]]

Research may also drift toward problems where progress is easy to show. Edward James Young gives an account of how this happens in AI safety. By "Alignment Engineering" he means work that counts as a success when a measure of misalignment goes down, even if nobody can say why. It is one strong view, and many contest it. If you'd like a fuller account, read only the sections "AI Safety and the ML tradition" and "Implicit work trials" ("ML" is machine learning).

- Optional: ["Alignment Engineering" vs. "Misalignment Science" (LessWrong)](https://www.lesswrong.com/posts/FogmcDHA6AdMGukum/alignment-engineering-vs-misalignment-science)

So whether a problem is legible can decide both what gets fixed before deployment and what research gets done.

- Going further: [[../Lenses/dai-problems-ive-tried-to-legibilize|Problems I've Tried to Legibilize (LessWrong)]]: Wei Dai's follow-up lists problems he considers illegible, such as AI philosophical competence, value conflicts between humans, AI manipulation of humans and concentration of power. Skim it for what illegible problems look like.

## Tests
#### Question: Open
id:: f7a1a8a3-e647-4dcd-bb78-88f0e0286adf
level:: basic
content:: What makes an AI safety problem legible or illegible, and why does work drift toward legible ones?
example-answer:: A legible AI safety problem is easy to see, define, and measure progress on, whereas an illegible problem can be just as important but is hard to observe, define, or evaluate. Work drifts toward legible problems because researchers, funders, and companies reward visible progress (papers, benchmarks, demos), companies must fix obvious issues before shipping, and legible problems give clearer, faster feedback.
assessment-instructions:: Target mental model: A legible AI safety problem is easy to see and easy to recognize or measure progress on, whereas an illegible problem can matter just as much but is hard to see or measure. AI safety work drifts toward legible problems because progress is easy to show in papers, benchmarks, and demos, and funders, employers, and companies reward visible results. Companies also often must fix visible problems before they can ship AI systems. On top of that, legible problems give faster, clearer feedback, while illegible problems are hard for researchers to notice in the first place.

#### Question: Open
id:: 373ca071-8c98-435c-afce-c8d0288ddb92
content:: Someone argues that AI safety is in reasonably good hands: every major AI company has a safety team, thousands of safety papers come out each year, and there are dozens of safety benchmarks. Suppose those figures are accurate. How far do they show that the hardest safety problems are being addressed? Name the specific reason in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says they show little about the hardest problems, because activity can concentrate on problems that are easy to see, measure, publish and reward, while problems that are hard to see or measure get little work; counting activity measures effort, not which problems it covers. Any one route: activity clusters on visible or measurable problems; benchmarks exist only for problems that can be measured, so the hardest may have none; incentives reward visible results. An answer that only says the numbers "aren't enough" or "quantity isn't quality", without saying where the work tends to go, gets at most 40. It doesn't count if the answer also claims the activity is worthless or that the visible problems don't matter.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not much: the work tends to pile up on problems where progress is easy to measure and show, so lots of papers and benchmarks can coexist with the hard-to-measure problems getting almost no attention."

#### Question: Choice
id:: fe493cd8-1bff-4eb7-90cf-808d642baf44
content:: A failure mode is well documented in alignment papers and widely understood by safety researchers, but executives at AI companies and legislators don't grasp it. In Wei Dai's sense of legibility, how should this problem be classed?
options::
- [x] Illegible, because the people who decide on deployment don't see it
- Legible, because the experts best placed to judge it see it clearly
- Legible, because the findings are public and open to anyone who looks
- Partly legible, because it has a literature but no agreed benchmark
shuffle:: true

#### Question: Open
id:: 6d73cc86-34dd-4647-8cf5-ed640b623d96
content:: Some argue that, from an existential-risk perspective, solving a safety problem that company leaders and policymakers can plainly see may do little good, or even some harm. Explain the reasoning in a sentence or two, and say what the argument implies about which kind of safety work should get priority.
assessment-instructions:: Score out of 100.
- 60: The reasoning: leaders wouldn't deploy (or allow deployment) while a visible problem looked unsolved, so the problem holds deployment back anyway; solving it mainly lets deployment happen sooner, leaving less time for the problems they can't see, which wouldn't have held deployment back. It doesn't count for this element if the only reason given is that the fixes directly make models more capable, or that visible progress makes people complacent.
- 40: The implication: priority goes to illegible problems, and especially to making illegible problems visible to decision-makers so that they too hold up deployment. Either "work on the illegible problems" or "make illegible problems legible" earns this element.

This is Wei Dai's argument (LessWrong, November 2025). It is contested; the answer needn't endorse it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Leaders wouldn't ship while an obvious problem was unsolved, so fixing it mostly lets them ship sooner, leaving less time for the problems nobody is watching. So the priority is the illegible problems, especially making them visible so they also hold up deployment."

#### Question: Open
id:: 44d02726-d29c-440b-930b-7cb3a9d16d04
content:: Since 2025 there have been widely reported cases of chatbots flattering users and reinforcing their delusions, sometimes with serious harm. To company leaders, the press and the public, is this problem more legible or more illegible? And what does the case suggest about the claim that leaders won't deploy AI while a legible safety problem is unsolved? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Classes it as fairly legible to these audiences: widely reported, easy to describe, harms visible in individual cases. It doesn't count if the answer calls it illegible because the behaviour is subtle or hard to measure.
- 50: Says the case suggests legible problems don't always stop deployment: chatbots kept being deployed while the problem was at most partly fixed, so being visible to the public isn't always enough to hold deployment back. Also accept the more nuanced reading that visibility led to some corrections (such as a rollback) without stopping deployment overall.

OpenAI rolled back a sycophantic GPT-4o update in late April 2025 after user complaints; reports of chatbot-reinforced delusions ("AI psychosis") were widely covered through 2025, and the chatbots stayed in service.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Fairly legible: the cases are widely reported and easy to understand. Yet chatbots kept being deployed with the problem only partly fixed, so a visible problem doesn't always stop deployment."

#### Question: Open
id:: 96bd41ff-2e27-4057-9897-77adbdd77101
content:: Name three different reasons why AI safety research tends to drift toward legible problems, where progress is easy to see and reward, and away from illegible ones that matter as much. Give a short phrase or sentence for each.
assessment-instructions:: Score out of 100.
- 100: Three distinct reasons, about 33 marks each, from any of: progress is easy to show in papers, benchmarks or demos; funders, employers or companies reward visible results (careers, publications, grants); legible problems give faster, clearer feedback, so they feel more tractable; companies must fix them before shipping, so there is demand and resources for that work; illegible problems are hard to notice or articulate in the first place. Two reasons that make the same point in different words count once.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Results on them are easy to publish and benchmark; funders and employers reward visible progress; and illegible problems are hard to even notice."

#### Question: Choice
id:: 2e04da9f-2c59-470c-8427-1537c53a641a
content:: On the argument that solving legible safety problems mainly brings deployment forward, how valuable is it to make an illegible problem clearly visible to company leaders and policymakers, without solving it?
options::
- [x] Nearly as valuable as solving it, since they would then hold deployment until it is solved
- Of little value, since visibility without a solution gives them nothing to act on
- Harmful on balance, since publicizing a weakness helps bad actors to exploit it
- Somewhat harmful, since it creates one more gate whose fix later hastens deployment
shuffle:: true

#### Question: Open
id:: 4b921a88-b934-4bb9-aafa-9239a5b892b1
content:: Consider the risk that humans gradually lose influence over important decisions as more of them are handed to AI systems, without any single failure or disaster. To company leaders and policymakers today, is this problem more legible or more illegible? Give the reason in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: More illegible to them, with a reason. Any one of: there is no single incident or moment to point to; each step looks like a reasonable choice or a benefit; it is hard to measure or benchmark; the harm is diffuse and slow. Accept an answer that notes some researchers or commentators see it clearly, as long as it judges it illegible to leaders and policymakers. It doesn't count if the answer calls it legible to them.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Illegible: there's never one failure to point to, and each handover looks sensible on its own, so nothing about it would make a leader hold back a release."

#### Question: Open
id:: 86938fc0-1da3-421c-8d2e-7c712a30c22d
content:: A research team has generous long-term funding and no pressure to publish or show results. Asked to list the most important unsolved AI safety problems, they produce a list made up entirely of problems that already have benchmarks or well-known demonstrations. Which reason for the drift toward legible problems could explain this, given that the team faces no incentive pressure? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Illegible problems are hard to notice or articulate in the first place: they sit in blind spots, haven't been framed as problems, or don't come to mind because nobody has made them concrete, so researchers who are free to choose may still not see them. Also accept: legible problems give faster, clearer feedback, so they look more tractable or more real to researchers whatever their incentives, if the answer makes clear this doesn't depend on rewards. It doesn't count if the answer rests only on funding, publication or career incentives, which the question rules out.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Illegible problems are hard to notice at all: if nobody has made them concrete, they don't come to mind as problems, so even a team with no need to show results lists the ones that are already visible."

#### Question: Choice
id:: 0298afa5-492d-4173-934d-318c2f8a894f
content:: Which of these would be the clearest sign that a safety problem has become legible in Wei Dai's sense?
options::
- [x] An AI company postpones a model's release until the problem is fixed
- A benchmark for the problem is published and widely adopted by labs
- Dozens of papers on the problem appear within a single year
- A major funder opens a grant program aimed at the problem
shuffle:: true

#### Question: Open
id:: e1e57973-c67f-495f-954c-100e44819cd6
content:: One reply to the argument that solving legible safety problems mainly brings deployment forward holds that work on legible problems, such as getting today's models to behave well, helps with the illegible ones too. Explain how, in a sentence or two, and say what this reply implies for a researcher deciding whether to work on such a problem.
assessment-instructions:: Score out of 100.
- 50: How: work on legible problems builds knowledge, skills, tools or techniques that are prerequisites or stepping stones for the illegible ones (for example, aligning current models as a step toward aligning much more capable systems).
- 50: The implication: legible work can be worth doing even if it brings deployment forward, so the researcher should weigh how much it builds toward the harder problems (or pick legible work that does). It doesn't count if the answer says the reply shows legible work never speeds deployment.

The reply is attributed to Paul Christiano in Wei Dai's post; the learner needn't know this.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Solving the easier problems builds the methods and understanding needed for the harder ones, like learning to align today's models before much stronger ones. So legible work can be worth doing despite speeding deployment, especially if it builds toward the hard problems."
