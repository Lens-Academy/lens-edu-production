---
id: b33e7f55-ea22-4cfd-b2df-613ef59a408f
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
When AI can do AI research, that may lead to extremely rapid AI progress. Understand the basic argument for this idea, what assumptions it relies on, and why it would make dangers from AI harder to address. Know relevant terms like takeoff, intelligence explosion, recursive self-improvement, and the singularity.

These concepts come up all the time in discussions of AI risk. Knowing them allows you to make sense of threat models and follow debates about whether our plans can rely on us having time to react to AI developments.

**What you'll be able to do:**
- Given one of the **terms**, or a remark that uses one, say in a sentence what it means.
- Given a use of "the singularity", say which of the **senses of "the singularity"** the speaker most likely means.
- When asked, set out the **steps of the basic argument** in order, in a sentence each.
- Given one of the **steps of the basic argument**, say what would have to be false for the argument to fail at that step.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Terms:**
- takeoff (the transition from roughly human-level AI to superintelligence)
- intelligence explosion
- recursive self-improvement
- "foom" (informal for a very fast takeoff)
- the singularity

**Senses of "the singularity":**
- a point beyond which the future can't be predicted (the event horizon sense)
- ever-faster technological change (the accelerating change sense)
- an intelligence explosion

**Steps of the basic argument:**
- AI reaches the point where it can do the work of AI research about as well as human researchers
- AI that does AI research speeds up the making of better AI
- better AI is in turn better at AI research, so the process feeds itself
- if each round of improvement makes the next one at least as easy, capability rises faster and faster, well past human level

**Common confusions:**
- "Recursive self-improvement means an AI rewriting its own code." (It includes AI speeding up the research that produces its successors.)
- "An intelligence explosion would make AI infinitely intelligent."
- "Takeoff is about when advanced AI arrives." (That's timelines; takeoff is about how fast it improves once it does.)
- "'The singularity' always means the same thing."

%% Not covered here: what AGI and superintelligence mean ([[AGI and superintelligence]]); how close AI is to automating AI research ([[Automated AI research]]); fast vs. slow takeoff and the objections to an intelligence explosion ([[Takeoff speed debate]]). %%

%% Why this node, and why these parts: "Intelligence explosion", "takeoff", "RSI" and "the singularity" come up constantly in AI safety conversations and forecasts, and people use them loosely, so learners need the shared vocabulary before the takeoff speed and automated research nodes make sense. The basic argument is here because it's the core reason many people think the step from human-level to superintelligent AI could be short, which drives how much time there is to notice and fix problems; we teach it as steps so learners can see where disagreements attach. The senses of "the singularity" are listed because the word causes real talking past each other. We left out the objections and the fast-vs-slow debate, which are the Takeoff speed debate node, and current evidence on AI speeding up research, which dates fast and belongs to Automated AI research. %%

## Self-check
Could you explain why some people expect AI to improve very fast once it can do AI research, and what might slow that down?
- Yes, and I have my own view on how fast it would go and why. → mastered
- I know the basic argument, but not the strongest objections. → check
- I've heard words like "the singularity" or "foom", but I couldn't explain the argument. → prime
- It's new to me. → learn

## Requires
- [[AGI and superintelligence]]

## Helpful first

## Lenses
Some people expect AI to improve itself very fast once it can do AI research. Several words for this get mixed up: the singularity, intelligence explosion, hard takeoff and FOOM. Start with the next lens, containing short definitions that keep them apart.

- [[../Lenses/What are the differences between a singularity, an intelligence explosion, and a hard takeoff|Singularity, Intelligence Explosion, Hard Takeoff]]

The next lens, from the AI Safety Atlas, sets out the basic argument. Once AI can automate research, machine advantages such as copying, speed and editability could drive a feedback loop. Read from "Automating Research Argument" to the end of the list of machine advantages. If you're unsure how takeoff differs from timelines, also read its opening, up to "Speed".

- [[../Lenses/AI Safety Atlas - Capabilities - Takeoff|Takeoff]]

The first lens named several senses of "the singularity". In the next lens, Eliezer Yudkowsky separates three of them, accelerating change, event horizon and intelligence explosion, and says who holds each. Read it if these senses blur together for you.

- Optional: [[../Lenses/yudkowsky-three-major-singularity-schools|Three Major Singularity Schools (MIRI)]]

So an intelligence explosion is a feedback loop: better AI makes better AI research, which makes better AI.

- Going further: [[../Lenses/cotra-ais-accelerating-ai-research|AIs accelerating AI research (Planned Obsolescence)]]: Ajeya Cotra describes the feedback loop as successive generations of AI each helping to build the next, with a bigger boost each round, rather than one AI suddenly taking over research.
- Going further: [[../Lenses/ahead-ii-from-agi-to-superintelligence-the-intelligence-explosion|From AGI to Superintelligence: the Intelligence Explosion]]: the case for a fast intelligence explosion, from a leading proponent: millions of copies of automated AI researchers compress a decade of algorithmic progress into a year. Read from the opening to the end of "Automating AI research", stopping before "Possible bottlenecks".
- Going further: [[../Lenses/davidson-how-quick-and-big-would-a-software-intelligence-explosion-be|Software Intelligence Explosion]] %% Noah's CG list 🟢 %%
- Going further: [[../Lenses/forethought-preparing-for-the-intelligence-explosion|Preparing for the Intelligence Explosion]] %% Noah's CG list %%

## Tests
#### Question: Open
id:: 470a9241-4d0f-425c-a7cc-5d10ffa15efb
level:: basic
content:: What is the basic argument for how an intelligence explosion could happen?
example-answer:: In the basic intelligence-explosion argument, AI first becomes capable of doing AI research roughly as well as human researchers. Once it can do that, it helps build better AI faster, and those more capable systems do AI research even better in turn—creating a self-reinforcing loop in which AI improves faster and faster and climbs well past human-level capability.
assessment-instructions:: Target mental model: In the basic argument for an intelligence explosion, AI must first become able to do AI research about as well as human researchers. Once it has that ability, it speeds up the creation of better AI, and that better AI is in turn even better at AI research, so the improvement process feeds itself. As a result, AI improves faster and faster, and its capabilities rise well past human level.

#### Question: Choice
id:: d1003997-fec1-42e4-8fbe-48b5497288a5
content:: A report says AI forecasters now expect "a faster takeoff" than they did a year ago. Which change in their forecasts does that phrase describe?
options::
- [x] A shorter gap between roughly human-level AI and superintelligence
- An earlier date for the arrival of roughly human-level AI
- Faster growth in the money and computing power spent on AI
- A higher chance that AI will ever come to improve itself
shuffle:: true

#### Question: Choice
id:: 83e136a1-2195-4a30-a7aa-00b93a2baade
content:: A writer plots the speed of computers, the cost of sequencing a genome and other technology trends on exponential curves, and from where the curves lead dates "the singularity" to 2045. Which sense of "the singularity" is the writer most likely using?
options::
- [x] Accelerating change: technological progress that keeps getting faster
- Event horizon: a point beyond which the future can't be predicted
- Intelligence explosion: AI improving AI until it far surpasses humans
shuffle:: true

#### Question: Choice
id:: a02ab8a1-8b3b-4b5b-a0dc-dc7606887d50
content:: An AI lab reports that its AI systems now do much of the coding and experimental work that produces its next, more capable models, and that this has sped up its research. How does this relate to recursive self-improvement, as the term is used in AI safety?
options::
- [x] It is one form of it, since AI is speeding up the making of better AI
- It is a different thing, since the term means an AI changing its own code
- It is not related, since the models doing the work aren't the ones improved
shuffle:: true

#### Question: Open
id:: 825fa973-d9ff-448d-912d-1f04984ae870
content:: A friend says: "An intelligence explosion can't happen, because nothing can become infinitely intelligent: physics puts limits on computation." Say what an intelligence explosion is, and whether limits like these would rule one out. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says what an intelligence explosion is: a rapid, self-reinforcing rise in AI capability, driven by AI improving AI (or improving the research that produces better AI), taking it far beyond human level. Any wording that has both the feedback loop and the rise far past human level counts.
- 50: Says such limits don't rule it out, because the idea needs capability to rise far beyond human level, not to infinity; limits would only block it if they lay close to human level. Mentioning that human brains are likely far from physical limits is welcome but not required. Doesn't count if the answer accepts that an intelligence explosion means infinite or unbounded intelligence.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's AI improving AI in a feedback loop, so capability rises quickly to far above human level. Limits don't rule it out: it only has to go far past humans, not to infinity."

#### Question: Open
id:: 0e3cae75-190a-4c1c-a9d1-fea1014ec0cb
content:: Set out the basic argument that AI could undergo an intelligence explosion, as about four steps in order, one sentence each, ending with where capability ends up.
assessment-instructions:: Score out of 100.
- 35: The starting point: AI becomes able to do the work of AI research about as well as human researchers, and so speeds up the making of better AI.
- 35: The feedback: the better AI is in turn better at AI research, so the process feeds itself.
- 30: The outcome: capability rises faster and faster, well past human level. Stating the condition for this (each round of improvement makes the next at least as easy; returns don't diminish too fast) is welcome but not required.

Steps may be merged or worded differently as long as the order is sensible.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "1. AI gets as good as human researchers at AI research. 2. So AI speeds up building better AI. 3. That better AI is even better at AI research, so the loop feeds itself. 4. If each improvement makes the next one no harder, capability accelerates far past human level."

#### Question: Open
id:: 6a19e18e-02d6-40ec-b7be-56a88eb18375
content:: Suppose AI becomes as good as human researchers at AI research, and each new generation of AI is somewhat better at AI research than the one before. What further condition decides whether AI capability then keeps rising faster and faster, and what happens if that condition fails? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: The condition: each further improvement must not get much harder to find than the last; the gain in research ability from each generation has to at least keep up with the rising difficulty of the next improvement. Any of: "each round makes the next at least as easy", "returns to research don't diminish too fast", "the feedback multiplier stays above one".
- 40: If it fails, progress slows down or levels off (the loop fizzles) instead of accelerating, even though AI may still speed research up for a while. Doesn't count if the answer says the loop accelerates regardless.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Each improvement has to make the next one at least as easy, so better researchers more than make up for harder problems. If improvements get harder faster than the AI gets better, progress levels off instead of exploding."

#### Question: Open
id:: 418566c7-497e-4423-9bf6-9d91c77303cc
content:: The first step of the intelligence-explosion argument is that AI reaches the point where it can do the work of AI research about as well as human researchers. What would have to be true for the argument to fail at this step? And which abilities must AI have to reach this step: would it need to match humans at physical work too? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The argument fails here if AI never becomes able (or not for a long time) to do the work of AI research at roughly human level, for example because some essential part of it, such as coming up with good ideas or judging which experiments matter, stays beyond AI. Accept "most of the work" as well as "all of it".
- 50: No: the step needs ability at AI research (much of which is coding, running experiments and analysing results on computers), not human-level ability at every task or at physical work. Doesn't count if the answer says the step needs AI that matches humans at everything, robotics included.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It fails if AI never gets good enough to do most AI research work as well as human researchers. It doesn't need AI that can do everything humans can, just AI research, which is mostly computer work."

#### Question: Open
id:: cf731a62-09e0-4744-9711-ea959abf71a3
content:: A common objection to the intelligence-explosion argument is that a mind can't design something smarter than itself, so AI could never build AI that is better than it is. Which step of the argument does this objection target, and how strong an objection is it? Give one reason. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 40: Targets the step where AI doing AI research produces better AI, or the step where better AI is in turn better at AI research. Either counts.
- 60: Judges it weak, with any one reason: people routinely build systems that outperform them (chess and Go programs, AI that beats its own developers at many tasks); better AI comes largely from training, search, experiments, data and computing power rather than from the designer understanding a smarter mind; the argument only needs each generation to make a somewhat better successor, not to understand it fully. Doesn't count if the answer treats the objection as strong or decisive.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It targets the step where AI builds better AI. It's weak: humans already build AI that beats them at chess and much else, because training and compute do the work, not the designer's own intelligence."

#### Question: Open
id:: efdac6d1-7a11-4e5b-9146-c22f2f64f43d
content:: Ana says: "The singularity is coming: once AI can do AI research, it will improve itself into superintelligence." Ben replies: "The singularity is a myth: the pace of technological change hasn't been speeding up for decades." Which sense of "the singularity" is each of them using, and would Ben's point, if true, count against Ana's claim? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Ana uses the intelligence explosion sense; Ben uses the accelerating change sense (ever-faster technological change). Both needed.
- 50: Ben's point doesn't count against Ana's claim, or counts only weakly: an intelligence explosion would start once AI can do AI research, and doesn't depend on past technological change having sped up. Accept "they're talking past each other" with this reason. Also accept an answer that says Ben's point bears on Ana's claim only indirectly, as a hint that progress gets harder over time (which matters for whether each round of AI improvement makes the next one at least as easy). Doesn't count if the answer says Ben's point refutes Ana's claim.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Ana means an intelligence explosion; Ben means accelerating change. Ben's point doesn't touch Ana's claim, since an intelligence explosion would come from AI doing AI research, not from past trends speeding up."

#### Question: Open
id:: 8555cc26-ef8b-4f0c-b677-9dbb6a133855
content:: Someone writes: "I don't expect foom, but I do expect takeoff to take only a few years." Say what "takeoff" refers to, and what the writer is ruling out by saying they don't expect "foom". Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Takeoff is the transition from roughly human-level AI to superintelligence (how fast AI goes from about human level to far beyond it). Doesn't count if the answer defines takeoff as when advanced AI arrives.
- 50: "Foom" is informal for a very fast takeoff (over hours, days, weeks or a few months), so the writer rules out that very sudden jump while still expecting a fairly quick transition.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Takeoff is the move from human-level AI to superintelligence. They rule out foom, a very fast takeoff over days or weeks, but still expect it to happen within a few years."
