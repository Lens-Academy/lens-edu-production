---
id: a00dfa89-a67a-490c-8b05-8d294d7cbac2
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand one influential way of thinking about intelligence, from Eliezer Yudkowsky and the Machine Intelligence Research Institute: intelligence is the ability to steer the world toward outcomes that would be very unlikely by chance, across many different domains, using limited resources. Know how this differs from other common definitions. Understand what its proponents conclude from it: the whole span of human ability may be a small slice of what minds can do, so intuitions that come from comparing people may mislead us about AI.

People often picture a smarter-than-human AI as a very gifted person. With the optimization framing in mind, you can notice when an argument about AI rests on that picture, and when a disagreement about AI risk is partly about what "intelligence" means.

**What you'll be able to do:**
- When asked, say in a sentence or two what intelligence is on the optimization framing, covering each of the **parts of the framing**.
- Given one of the **other definitions of intelligence**, say in a sentence what it emphasizes and how it differs from the optimization framing.
- Given one of the **arguments about the human range**, or a remark that alludes to one, say in a sentence or two what it claims and what it would imply about AI if it were right.
- Given a claim about advanced AI that reasons from differences between people, say what picture of intelligence the claim assumes, and why, on the optimization framing, that picture may not carry over to AI.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of the framing:**
- hitting narrow targets: outcomes that would be very unlikely by chance
- across many domains, not just one
- efficiently: with limited time, resources and information

**Other definitions of intelligence:**
- general competence across many mental tasks, as IQ tests try to measure
- Legg and Hutter's definition: an agent's ability to achieve goals in a wide range of environments
- Chollet's definition: efficiency at acquiring new skills

**Arguments about the human range:**
- the gap from the least to the most able human may be small on the scale of possible minds ("village idiot to Einstein")
- modest differences between chimpanzee and human brains led to a vast difference in power over the world
- intelligence covers social, strategic and practical abilities, not only academic ones

**Common confusions:**
- "Intelligence just means book smarts, so 'superintelligent' can only mean very good at puzzles, not at persuading or planning."
- "Intelligence as optimization is the agreed definition of intelligence."

%% Not covered here: how far above human level intelligence can go, and how much it achieves alone ([[Limits to intelligence]]); what it means to treat a system as an agent with goals ([[Agents and goals]]); that intelligence and goals can vary independently (Orthogonality thesis). %%

%% Why this node, and why these parts: We're including this node because Module 3's misalignment argument leans on a picture of intelligence as the power to steer outcomes, and because many doubts about AI risk come from imagining a superintelligence as a clever human. We teach the three parts of the framing because they are what make it differ from "smart = good at tests". We name the main alternative definitions so it reads as one framing among several, not the course's definition, and keep them at one line each since the Level 1 lens surveys definitions. The human-range arguments carry the implication the scope note says to test; we left the "smartest humans don't rule the world" argument and limits on intelligence to Limits to intelligence, and the link between intelligence and goals to the orthogonality thesis in Module 3. %%

## Self-check
How well could you explain the idea of intelligence as optimization, and why its proponents think comparing humans may mislead us about AI?
- I could explain it, compare it with other definitions of intelligence, and give the strongest objections to its claims about the human range. → mastered
- I know roughly what it says, but I couldn't compare it with other definitions or say what follows for AI. → check
- I've heard intelligence described as optimization, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[AGI and superintelligence]]

## Lenses
Many arguments about AI risk rest on a particular picture of intelligence: not skill at tests, but a power to steer the world. Start with this short excerpt in which Eliezer Yudkowsky describes an optimization process. He explains in what sense a car is "improbable": of all the ways its parts could be arranged, very few make a working car.

- [[../Lenses/Optimization and the Singularity|Optimization and the Singularity]]

In the next post, Yudkowsky turns this idea into a definition of intelligence. He explains what Deep Blue, the beaver and evolution each lack, and why he divides by the resources used.

- [[../Lenses/Efficient Cross-Domain Optimization|Efficient Cross-Domain Optimization]]

The Level 1 reading on what we mean by intelligence set this definition beside others, such as Legg and Hutter's and Chollet's. Proponents of the optimization framing draw a conclusion about the human range: on the scale of possible minds, the village idiot and Einstein sit close together. In the next post, Scott Alexander lays out this argument, then weighs it against how chess programs actually improved. He sets out what each of his theories would imply for how quickly AI moves through the human range.

- [[../Lenses/alexander-where-the-falling-einstein-meets-the-rising-mouse|Where The Falling Einstein Meets The Rising Mouse (Slate Star Codex)]]

If "intelligence" still suggests book smarts to you, read this short answer on what Yudkowsky and Nate Soares mean by the word.

- Optional: [[../Lenses/IABIED - QA - Intelligence Overrated|Isn't intelligence overrated?]]

The cards below add the proponents' version of the chimpanzee argument, and a reply from two critics.

- Going further: [[../Lenses/IABIED - QA - AI Critical Thresholds|Will AI cross critical thresholds and take off?]]: Yudkowsky and Soares argue that human and chimpanzee brains are much alike inside and differ mainly in size, yet small steps between them opened a vast gap in what each can do. Read up to "We don't know how far AIs are from the thresholds".
- Going further: [[../Lenses/kapoor-ai-as-normal-technology|AI as Normal Technology (Narayanan and Kapoor)]]: two critics of AI safety arguments reject the mouse-to-Einstein scale. They argue that intelligence can't be measured on one scale, and that what matters is power over the environment, which humans gain mainly through technology. Outside areas like chess, they argue, AI will rarely far outdo humans. They predict AI won't meaningfully outdo trained humans at forecasting geopolitical events or at persuading people to act against their own interests. Read "Human ability is not constrained by biology" and "Games provide misleading intuitions about the possibility of superintelligence".

## Tests
#### Question: Open
id:: 43ebd5f3-7f28-49a3-9ec7-f62fd57ca92b
level:: basic
content:: What is intelligence on the optimization framing (from Eliezer Yudkowsky and the Machine Intelligence Research Institute)? Explain each part of the definition.
example-answer:: On this framing, intelligence is the ability to steer the world toward outcomes that would be very unlikely to happen by chance: to hit narrow targets. A system is more intelligent the more different domains it can do this in, rather than just one, and the less time, resources and information it needs to do it.
assessment-instructions:: Target mental model: On the optimization framing, intelligence is the ability to steer the world toward outcomes that would be very unlikely by chance (hitting narrow targets). The ability is general: it works across many different domains, not just one. And it is efficient: it is judged relative to the time, resources and information used, so reaching the same outcomes with less shows more intelligence.

#### Question: Open
id:: c3033c3c-2baa-4eb7-8702-42929fdaca6e
content:: Some argue that on the scale of all possible minds, the gap between the least and the most able humans (the "village idiot" and Einstein) is small. Give one reason someone might think this, and say what it would imply about how an AI whose abilities keep improving would move through the human range. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: A reason the human range might be small. Any one of: all human brains share nearly the same design, size and chemistry, so they differ only slightly; the differences between people are tiny next to those between humans and other animals (such as mice or chimpanzees), or between humans and possible AI designs; a mind could differ from ours far more than any two people differ, for example in speed, memory or size.
- 60: The implication: an improving AI could pass from below most people to beyond the best humans in a short time, compared with how long it took to reach human level, so it might look unimpressive ("only as smart as a child") shortly before it is far beyond us, leaving little warning. Any wording that says the passage through the human range could be quick or sudden counts. It doesn't count if the answer says only that AI will eventually surpass humans, without saying the passage could be quick.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Human brains are almost identical in design, so the differences between people are tiny compared with how different a mind could be. If so, an improving AI could go from seeming dim to far beyond Einstein in a short time, giving us little warning."

#### Question: Open
id:: 141c5da2-2c62-424f-973b-33b10726b9f1
content:: Over millions of years, evolution by natural selection has produced eyes, wings and brains: designs that would be astronomically unlikely to arise by chance, in many different domains. Yet on the optimization framing of intelligence, evolution counts as very unintelligent. Why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Evolution is extremely inefficient: each improvement takes enormous time, vast numbers of organisms and generations, and countless failed variants, and the framing judges intelligence relative to the resources used, so even a huge achievement scores low when it costs this much. Any answer that points to the vast time, trials or waste relative to what evolution achieves counts. An answer that says only that evolution has no foresight, no mind or no goals, without the cost in time or trials, gets 40.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Because it's hugely wasteful: it takes millions of years and countless generations of organisms dying to make each improvement, and the framing judges intelligence relative to the resources used."

#### Question: Open
id:: 9eff1da7-0065-4390-90ab-e0d852fba481
content:: Chess programs played at about the level of a human beginner in the late 1950s, and first beat the reigning world champion in a match about 40 years later. What does this suggest about the claim that an improving AI would pass quickly from the least to the most able humans? And what reply could the claim's proponents give? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: In chess, crossing the human range took decades, not a short time, so chess is a case against the claim, or at least a counterexample to it. Doesn't count if the answer reads 40 years as fast.
- 50: A reply, any one of: chess is one narrow skill, while the claim is about general intelligence; people differ a lot in practised, specialised skills like chess even if their general ability differs little; chess programs were built by hand and improved with slow hardware gains, unlike today's learning systems; later systems crossed the human range in games much faster (AlphaZero went from no knowledge of chess to beyond the best humans in a day of training). Accept any other reply that says why chess may not show how a general AI would move through the human range.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It cuts against the claim: chess programs took about 40 years to get from beginner to world champion. Proponents could reply that chess is one specialised skill, where people differ much more than in general intelligence."

#### Question: Choice
id:: ce871102-05dd-496b-ab5e-bdff203a5ada
content:: Two AI systems achieve their goals equally well across the same wide range of environments, but one needs a thousand times more computing power to do it. On Legg and Hutter's definition of intelligence (an agent's ability to achieve goals in a wide range of environments), how do the two compare?
options::
- [x] They are equally intelligent
- The frugal one is more intelligent
- The costly one is more intelligent
shuffle:: true

#### Question: Open
id:: 54551af6-728d-42eb-956e-9a0fb5627226
content:: Headlines sometimes say a future AI might have "an IQ of 1,000". Why does that phrase say little about how capable such an AI would be? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: IQ scores say where a person's test results fall among other people's (100 is the average for the population), so the scale is built from differences between people and means nothing far outside the human range; no test could measure a score of 1,000. Give 50 for an answer whose only point is that IQ tests cover a narrow set of test-taking abilities, so even a valid score wouldn't capture planning or persuasion. Doesn't count if it says only that the AI would be very smart.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "IQ ranks a person's test results against other people's, so it only makes sense within the human range. A score of 1,000 doesn't correspond to anything a test could measure."

#### Question: Open
id:: bfed05ba-3c23-40df-86ac-9b313afcb3ce
content:: A colleague says: "On the optimization framing, a large company such as a carmaker counts as an intelligent system, even though it isn't a single mind." How far is she right? Say whether the company fits the framing and why, and how the framing's "efficiently" part affects how intelligent it counts as. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: She is largely right: the framing judges a system by the outcomes it can steer the world toward, not by whether it is one mind or what it is made of, and a company hits narrow targets (designing, building and selling cars, which would never come about by chance) across many domains (any of: engineering, manufacturing, marketing, finance, lobbying, hiring). It doesn't count if the answer concludes that a company can't fit the framing because it isn't a single mind or isn't conscious.
- 40: Efficiency: the framing weighs what a system achieves against the resources it uses, and a company uses many thousands of people, large budgets and much time, so relative to its resources it may be no more intelligent than one person, even though it can steer far more of the world. Any answer saying its intelligence has to be judged against its large resources counts.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: the framing looks at what outcomes a system can steer toward, and a carmaker hits very unlikely targets across engineering, manufacturing and marketing. But it uses thousands of people and huge budgets, so relative to its resources it may not be smarter than one person."

#### Question: Open
id:: 9fff56b4-a953-44f4-ba75-f535fdee564d
content:: Many people picture a superintelligent AI as brilliant at math and science puzzles but weak at persuading people or making long-term plans. On the optimization framing, should we expect a superintelligent AI to be good at persuading and planning? Explain why, and name the picture of intelligence that the expectation of weakness rests on. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Yes: on this framing, intelligence is the ability to steer outcomes across many domains, and persuading people and making plans are among the main ways of steering outcomes (the social and strategic domains are domains too), so a mind far better than humans at steering the world would be strong at them. Also give full marks to answers that add that this follows from what superintelligence means on the framing, not from a forecast about any particular AI system, or that a real AI system could be uneven.
- 40: The picture: intelligence as academic or "book" smarts, such as what IQ tests or puzzles measure, or the stereotype of the socially awkward genius, as opposed to social, strategic or practical skill. Any wording that names this picture counts.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes: on this framing intelligence is the ability to steer the world across domains, and persuasion and planning are ways of steering it, so a superintelligence would be good at them. The expectation of weakness comes from picturing intelligence as book smarts, like a socially awkward professor."

#### Question: Open
id:: 26add583-5fef-420d-9976-5680ed08a518
content:: A columnist writes: "Even if AI becomes smarter than any person, we already live alongside brilliant people. The most gifted scientists and strategists are only somewhat more capable than the rest of us, and society copes. A superintelligent AI would be one more very gifted mind." What picture of a superintelligent AI does this assume, and how do proponents of the optimization framing think that picture could mislead? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The picture: a superintelligent AI as like a very gifted person, at or a little above the top of the human range, with intelligence measured on the scale of the differences between people.
- 50: How it could mislead, on the framing. Any one of: the differences between people may be a narrow band on the scale of possible minds, since all humans share nearly the same brain, so an AI could be as far above the most gifted people as they are above chimpanzees or mice; modest differences in minds can make vast differences in power over the world, as between chimpanzees and humans; an AI may differ from people in ways no person does (such as speed, memory or the number of copies), so the gap could be far larger than any gap between people.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It pictures a superintelligent AI as a very gifted person, a little above the brightest humans. But on the optimization framing the whole human range may be a small slice of possible minds, so an AI could be as far beyond Einstein as we are beyond chimpanzees."

#### Question: Open
id:: 7714b6ef-2a0e-4f9f-be49-41f218421357
content:: Some argue that human and chimpanzee brains are built in much the same way and that the human brain differs mainly in being larger, about three or four times the size. Yet humans have vastly more power over the world than chimpanzees. What lesson about AI do proponents of the optimization framing draw from this, and what is one reason someone might doubt the lesson? Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: The lesson: modest differences in a mind (here mostly of scale) can produce vast differences in the ability to steer the world, so an AI modestly beyond human level could gain a vast advantage over humans, possibly through small steps that cross a threshold. Any wording that says small gains past human level could yield a very large gap in power counts.
- 50: A reason to doubt it. Any one of: humans' power comes mainly from culture, language, cooperation and technology built up over many generations, not from individual brains, so the gap isn't a direct result of the brain difference; human and chimpanzee brains differ in more than size, so the comparison may not show what scaling alone does; the jump that happened between chimpanzees and humans doesn't show that further gains above human level would bring a similar jump, since there may be diminishing returns or limits.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Proponents conclude that small differences in a mind can make a huge difference in power, so an AI modestly beyond us could vastly outmatch us. But humans' power comes largely from culture and technology built up over generations, not from bigger brains alone."

#### Question: Open
id:: 66e1faa9-0f6e-4e68-92ab-68570b3108bc
content:: Two people argue about whether today's leading AI models are intelligent. One says no: they need far more data than a child does to learn a new skill. The other says yes: they write working code, pass professional exams and carry out tasks with many steps. Explain how both could be right, naming the kind of definition of intelligence each is using. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The first uses a definition like Chollet's: intelligence as efficiency at acquiring new skills from limited data or experience, on which skill the system already has counts for little. A description of this definition counts without the name.
- 50: The second uses a definition based on what a system can do across many tasks. Any one of: general competence across many mental tasks, as IQ tests try to measure; Legg and Hutter's ability to achieve goals in a wide range of environments; the optimization framing's steering of outcomes across many domains. A description counts without the name.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The first is using a definition like Chollet's, intelligence as efficiency at learning new skills, on which needing huge amounts of data counts against the models. The second is using something like Legg and Hutter's, the ability to achieve goals in many environments, on which what the models can already do counts. Each is right by their own definition."
