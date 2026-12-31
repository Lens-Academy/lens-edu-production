---
id: 8131f27c-91eb-433a-b834-7fa142f4950a
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what it means for a field to be "pre-paradigmatic", and the argument that AI alignment is a pre-paradigmatic field. On this view, AI alignment has not yet settled on its core concepts, problems and methods. Researchers disagree not only about the answers, but about what would even count as progress.

Thinking about where and whether this concept applies helps you make sense of the field, and decide which alignment approaches are valuable to support or work on. 

**What you'll be able to do:**
- When asked, say in a sentence or two what it means for a field to be pre-paradigmatic, and how that differs from a field with a paradigm.
- Given one of the **signs of a pre-paradigmatic field**, say how it shows up in alignment research.
- Given one of the **arguments about the description**, or a remark that alludes to one, say what it claims and whether it supports or challenges calling alignment pre-paradigmatic.
- Given one of the **implications for working on alignment**, say in a sentence or two why it would follow if the field is pre-paradigmatic.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Signs of a pre-paradigmatic field:**
- disagreement about which problems are central
- no agreed way to tell whether a result is progress
- key terms (such as "goal", "agent" and "alignment" itself) without agreed definitions
- many rival research agendas rather than one shared approach

**Arguments about the description:**
- that the systems that matter most don't exist yet, so there's no feedback loop to settle disputes
- that the field's core concepts, such as agency and values, are still confused, so much work is "deconfusion"
- that researchers don't agree on what a solution would look like
- that empirical work on current models now has shared methods and results, so parts of the field (such as interpretability) have a paradigm
- that the label can be used to excuse work that never produces checkable results

**Implications for working on alignment:**
- the value of conceptual work that makes fuzzy ideas precise
- the importance of research taste: choosing problems, not only solving them
- the case for pursuing many agendas rather than converging early
- the difficulty of judging, funding and training people for work without agreed measures of success

**Common confusions:**
- "Pre-paradigmatic means no progress has been made."
- "Pre-paradigmatic means the work isn't serious or scientific."
- "So many papers are published that the field must have a paradigm."

%% Not covered here: why work drifts toward problems whose progress is easy to measure ([[Legible vs. illegible problems]]); research on the mathematical foundations of agency (Agent foundations); whether AI can do alignment research where success is hard to check (AI-assisted alignment research). %%

%% Why this node, and why these parts: We're including this node because "alignment is pre-paradigmatic" is a claim people in the field make often, and it explains a lot that otherwise looks strange to newcomers: why researchers talk past each other, why agendas multiply, and why it's hard to say who is making progress. The signs make the abstract idea recognisable in alignment specifically; the arguments for and against are there because the description is contested, especially now that empirical work on current models has shared methods; the implications are the reason the node is useful at all, since they bear on what work to do, fund and trust. The confusions are the ways the label gets misread in conversation. We left out Kuhn's wider philosophy of science beyond the basic idea, the drift toward measurable problems (its own node), and agent foundations as a research programme. %%

## Self-check
How well could you explain what it means that alignment research is "pre-paradigmatic", and why some people disagree?
- Well, and I can see it in how researchers choose and judge their work. → mastered
- I know roughly what it means, but not what follows from it or the objections. → check
- I've heard the word, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires
- [[AI alignment]]

## Helpful first
%% Steven's prerequisite (no page yet): Case for alignment difficulty %%
%% Steven's prerequisite (no page yet): Definitions of AI alignment %%

## Lenses
People often call AI alignment pre-paradigmatic. Start with the next lens: Ajeya Cotra on why she uses the word. Researchers disagree on what alignment is, how serious the problem is, which work matters and whether progress has been made, so there is little shared foundation to build on.

- [[../Lenses/cotra-alignment-researchers-disagree-a-lot|Alignment Researchers Disagree a Lot (Planned Obsolescence)]]

The word comes from Kuhn's idea of a paradigm. In the next lens, Adam Shimi explains paradigms and "normal science", and compares alignment with a paradigmatic field, complexity theory. Read its introduction, which explains what a paradigm is; skip it if you already know Kuhn's idea.

- [[../Lenses/shimi-epistemological-framing-for-ai-alignment-research|Epistemological Framing for AI Alignment Research (Alignment Forum)]]

MIRI's answer to a field without clear foundations is what it calls deconfusion. In the next lens, Nate Soares explains what MIRI means by it, and why MIRI thinks AI can be built without clear concepts of "optimization" and "aiming" but not safely aimed without them. Read it if deconfusion is new to you, and read only the subsections "What we mean by deconfusion" and "Why deconfusion is highly relevant to AI accident risk" in section 2.

- Optional: [[../Lenses/AFSRA - 2018 Update, Our New Research Directions|Why Deconfusion Matters]]

Not everyone thinks the label fits every part of the field. In the next lens, Lee Sharkey argues that interpretability already has a paradigm: it inherited its concepts, methods and standards from computational neuroscience. Read the "Preamble" and "Claim" sections if you want that argument.

- Optional: [[../Lenses/sharkey-mech-interp-is-not-pre-paradigmatic|Mech Interp Is Not Pre-paradigmatic (Alignment Forum)]]

So researchers widely see alignment as a field without a shared foundation, though some argue that parts of it already have one.

- Going further: [What just happened? A retrospective of AI alignment (LessWrong)](https://www.lesswrong.com/posts/9RL9MuGZjzm4q3gKG/what-just-happened-a-retrospective-of-ai-alignment): Richard Ngo, now an agent foundations researcher, argues in 2026 that most alignment research no longer aims at a new scientific paradigm, and that this is a mistake. In the section "Conceptual Clarity and Scientific Progress", read the three paragraphs that start at "More generally, one touchstone I'll be referring to". One side of a live debate.

## Tests
#### Question: Open
id:: 17547bcc-551d-494e-9c5f-d6fe04c2372b
level:: basic
content:: What does it mean for a research field to be pre-paradigmatic?
example-answer:: A pre-paradigmatic field has not yet settled on shared core concepts, central problems, methods, or standards for what counts as progress. Instead of building cumulatively within one agreed framework, researchers pursue rival approaches from different starting assumptions and disagree over the foundations themselves.
assessment-instructions:: Target mental model: A pre-paradigmatic field is a research field that has not yet settled on shared core concepts, central problems, methods, or standards for what counts as progress. In a field with an established paradigm, researchers work within one shared framework, so they can build on each other's work and debate answers using agreed questions and standards. In a pre-paradigmatic field, researchers instead pursue many rival approaches from different starting assumptions, disagreeing over the foundations themselves rather than only over the answers.

#### Question: Choice
id:: a362d545-b2cd-47a8-ba87-db29d2d232d5
content:: Which of these developments in alignment research would be the clearest sign that the field had acquired a paradigm?
options::
- [x] Most researchers coming to agree on what counts as progress
- The number of alignment papers each year doubling
- Every major AI company running its own alignment team
- One researcher's theory of alignment becoming the most cited
shuffle:: true

#### Question: Open
id:: 33348167-679d-4ef5-be29-2100537d06dd
content:: Two alignment researchers agree on every result of an experiment with a new training method, but one says it "improved alignment" and the other says it didn't. Explain how that can happen when "alignment" has no agreed definition, and give two different senses of the term they could be using. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Explains that each judges the same results against a different idea of what alignment is, so the results count as progress in one sense and not the other (or that there is no shared standard for what counts as progress).
- 50: Gives two genuinely distinct senses, any of: doing what the developer intends vs having good values; behaving well in tests vs having the intended goals internally; following instructions vs serving what people really want; outer vs inner alignment; or another real, distinct pair.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "One means the model now does what its developers intend in tests; the other means its internal goals match ours, which the experiment didn't check, so the same data is progress for one and not the other."

#### Question: Open
id:: 9fed313e-0f6e-481b-868c-7d3c9e60f7a7
content:: A newcomer says: "Alignment researchers disagree a lot, but so do physicists. Disagreement is normal science." How far is the comparison fair? Say what is different about the disagreement people point to when they call alignment pre-paradigmatic. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says that in a field with a paradigm disagreement is mostly about answers within shared problems, concepts and standards, while in alignment it extends to any of: which problems are central, what key terms mean, what a solution would look like, or what counts as progress. Granting that disagreement as such is normal is fine. It doesn't count if the only difference given is the amount of disagreement.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Fair that disagreement is normal, but physicists argue about answers while agreeing on the questions and how to test them; alignment researchers disagree about what the problems are and what would count as progress."

#### Question: Choice
id:: 128fd809-b1af-4c4d-b8e3-01205a04893e
content:: Many alignment researchers expect the risks that matter most to come from AI systems far more capable than any that exist today. Which of these does that expectation make hardest?
options::
- [x] Settling disputes between rival agendas by experiment
- Publishing alignment results in peer-reviewed venues
- Recruiting researchers with machine learning experience
- Getting funding for alignment work at major labs
shuffle:: true

#### Question: Open
id:: dc8c77ce-4786-4769-8f45-0dad4eb16a6f
content:: A researcher says: "Before we can reliably check whether an advanced AI is aligned, we need clearer concepts of what it means for an AI to have a goal." Many who call alignment pre-paradigmatic agree. Give their reason, and name the kind of research this points to. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: Reason, any of: with vague or confused concepts we can't say precisely what we are checking for, so tests or methods may measure the wrong thing; we can't tell whether a safety method works; results can't settle disputes.
- 40: Names conceptual work that makes fuzzy ideas precise, such as deconfusion, conceptual or theoretical research, agent foundations, or formalising agency and goals.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Without a precise idea of what a goal is, we don't know what to look for, so a test could miss what matters; that points to deconfusion work that makes such concepts precise."

#### Question: Open
id:: 514fbc86-c611-46cd-bca6-84d53bbde427
content:: A funder believes alignment is pre-paradigmatic. It must choose between putting nearly all its money into the one agenda it rates most promising and spreading it across several rival agendas. Which choice does that belief favour, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 40: Spreading across several agendas (keeping a tilt toward the favourite while funding several also counts).
- 60: Why, any of: with no agreed way to tell which agenda is making progress, the funder's own rating is unreliable; the leading agenda may frame the problem wrongly; converging early could lock in a wrong framing; funding several keeps options open until evidence can settle disputes.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Spreading it: if no one can yet tell which framing is right or what counts as progress, its top pick may be aimed at the wrong problem."

#### Question: Choice
id:: 221989c6-3f48-4518-9737-aa2a7532e9d0
content:: Some researchers argue that one part of alignment research already has a paradigm, even if the field as a whole doesn't. Which part is the usual example, and on what grounds?
options::
- [x] Interpretability, since experiments on current models give it shared methods and results
- Agent foundations, since its mathematical proofs give it shared and checkable results
- Scalable oversight, since major AI companies now fund and staff work on it
- Value learning, since its researchers agree on how human values should be defined
shuffle:: true

#### Question: Open
id:: a1789326-54c8-4aef-9436-49887557a959
content:: Some critics say that calling alignment "pre-paradigmatic" can be used to shield weak research from criticism. How could the label do that? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Since the label says there are no agreed standards of progress, it can be used to excuse work that never produces checkable results, predictions or tests (for example, "we're still deconfusing"), so slow progress and no progress look the same.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If everyone accepts there's no agreed measure of progress, a researcher can keep producing work that never makes a testable claim and say that's normal for the field's stage."

#### Question: Open
id:: e8cd1373-3b6a-48d8-9387-473b7d5e51e2
content:: Some argue that "research taste", the skill of choosing which problems to work on, matters more in a pre-paradigmatic field than in one with a paradigm. If alignment is pre-paradigmatic, why would that skill matter more there? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: The reason is the lack of agreement on which problems matter: in a field with a paradigm, the field supplies well-posed problems and standards, while in alignment each researcher must decide which problems are central, and a poor choice can give competent work that doesn't help with the real problem. Either half is enough if it rests on that reason.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "With no agreed list of central problems, each researcher has to decide what's worth solving, and a poor choice means solid work on something that doesn't help."

#### Question: Open
id:: 9d7721d9-e043-494f-a7d3-321eb6c6d2ba
content:: A friend says: "If alignment is still pre-paradigmatic after twenty years of work, the field has achieved nothing." How far does that follow? Give one kind of progress a field can make before it has a paradigm. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: It doesn't follow: the label is about lacking agreement on problems, concepts and standards, not about lacking results. It doesn't count if the answer also agrees there has been no progress.
- 50: A kind of progress, any of: clarifying concepts; identifying and naming problems (such as reward hacking or goal misgeneralisation); demonstrating problems in current models; ruling out approaches; building methods such as interpretability tools or evaluations.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It doesn't follow: the label means there's no agreed framing, not no results. The field has, for example, named and demonstrated problems like reward hacking."

#### Question: Open
id:: 65980257-5264-40b2-bb84-a187afbd32ce
content:: A skeptic hears that alignment is "pre-paradigmatic" and concludes it isn't serious science. What does the label say about a field, and does it imply that the field's work isn't serious? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The label describes a stage: the field hasn't settled its core concepts, problems or methods (or what counts as progress).
- 50: It doesn't imply the work isn't serious: careful, rigorous work happens before a paradigm forms, and established sciences went through such a stage (for example, early research on electricity or optics). Naming a historical case isn't required.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It means the field hasn't yet agreed on its core problems and methods, which says how settled it is, not how rigorous; many sciences began that way."
