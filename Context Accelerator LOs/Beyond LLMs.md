---
id: 6f3432a4-9c3a-4174-8ec6-a21476e5bbe6
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand that the AI systems that matter most for risk may not be built mainly from large language models, and which risk arguments depend on whether they are. Some researchers expect LLMs to be overtaken by new architectures, more brain-like ways of learning, or far more efficient methods. Steven Byrnes's work on brain-like AGI is the worked example: he argues that if that happens, the risk gets worse, not better.

Much current AI safety and governance work assumes that future AI will look like today's LLMs. If you know which parts of that work rest on the assumption, you can judge how robust a plan is, and you won't treat "LLMs won't get there" as the end of the risk argument.

**What you'll be able to do:**
- Given one of the **alternative routes**, or a remark that alludes to one, say in a sentence what it is.
- Given one of the **points in the debate**, say in a sentence or two what it claims and whether it supports the view that LLMs will stay the main route.
- Given one of the **route-dependent risk arguments**, say in a sentence or two how it could change if future AI weren't built mainly from LLMs.
- When asked, say in two or three sentences what Steven Byrnes expects brain-like AGI to be like, and why, in his view, this makes the risk worse rather than better.
- Given the claim that LLMs are a dead end and so AI risk is overblown, or a remark that makes the same move, say in a sentence or two why it doesn't follow.

**Alternative routes:**
- new architectures that replace the transformer
- brain-like AGI: learning algorithms modelled on the human brain's
- AI that learns mainly from its own experience and keeps learning, as in reinforcement learning
- world models: AI that learns by predicting the world, not text
- far more efficient methods that need much less data and compute

**Points in the debate:**
- that LLMs learn mainly by imitating human text, which may cap them near human level
- that humans learn from far less data than LLMs do
- that LLMs stop learning once training ends
- that today's systems already add reinforcement learning, tools and memory to LLMs, so "LLM-based" keeps widening
- that LLM-based AI could itself help invent the next approach

**Route-dependent risk arguments:**
- that AI trained on human text picks up human concepts and values
- that we can read AI reasoning in plain language (chain-of-thought monitoring)
- that frontier AI needs huge amounts of compute, which can be tracked and governed
- that scaling trends give warning before big jumps in capability
- that safety research on today's models will carry over to future AI

%% Not covered here: what LLMs are and how they came to lead ([[Large language models]]); whether "it just predicts the next token" means it can't be capable ([[AI capabilities skepticism]]); whether missing abilities such as continual learning mean AGI is far off ([[Arguments for long timelines]]). %%

%% Why this node, and why these parts: Most of the course, and most safety and governance work, quietly assumes the AI that matters will be an LLM-based system, and a serious minority (Byrnes, LeCun, Sutton among others) think it won't be. Learners should know the assumption is there and what hangs on it, without a technical tour. The alternative routes are named only to recognition level, so learners can follow the conversation. The points in the debate give both sides at the level of intuitions, including the reply that "LLM-based" is a moving target, because the node shouldn't read as endorsing either side. The route-dependent arguments are the heart of the node: they are the places where a different route would change the risk picture or the plan (alignment by imitation, chain-of-thought monitoring, compute governance, warning time, transfer of safety research). Byrnes is the worked example the scope note asks for, and he's useful precisely because he argues a new paradigm would be worse, not safer, which sets up the one clear-cut confusion: that LLMs being a dead end would make AI risk go away. We left out architecture detail, the timelines side of the argument (Arguments for long timelines), and the general misalignment arguments that hold whatever the route (Module 3). %%

## Self-check
How well could you explain why some researchers expect future AI not to be built mainly from LLMs, and what that would change for AI risk?
- I could argue both sides, say which risk arguments would change, and judge how far a given safety plan depends on LLMs. → mastered
- I know some researchers expect a different approach, but I couldn't say which risk arguments it would change. → check
- I've heard that LLMs might not get us to general AI, but I couldn't name the alternatives. → prime
- I haven't really thought about whether future AI might be built some other way. → learn

## Requires
- [[Large language models]]

## Helpful first
- [[Scaling laws]]
- [[Algorithmic progress]]
- [[AI capabilities skepticism]]

## Lenses
Much AI safety and governance work assumes that the AI that matters will be built mainly from LLMs. Steven Byrnes, who works on the safety of brain-like AI, expects a different kind of AI instead, and he knows this is a minority view. In this trimmed version of his post, he sets out what he expects: a new kind of AI that could be trained on very little compute, which would make it hard to slow down or regulate, and would give little warning.

- [[../Lenses/Foom and Doom 1 - Brain in a Box in a Basement|Foom & Doom 1, Brain in a box in a basement (Steven Byrnes)]]

In the next lens, a dialogue, Byrnes explains why he expects such AI to be more dangerous than LLMs, not safer. He contrasts learning by imitating humans, which he thinks doesn't make an AI ruthless, with learning by pursuing goals, which he thinks does. Near the end he sets out two ways superintelligence could arrive, from LLMs changed to learn differently or from a new kind of AI, and argues that both end in learning by pursuing goals.

- [[../Lenses/byrnes-why-we-should-expect-ruthless-sociopath-asi|Why we should expect ruthless sociopath ASI (Steven Byrnes)]]

Byrnes speaks for one side. Richard Sutton, a pioneer of reinforcement learning, also thinks LLMs are a dead end, for reasons of his own. In the next piece, Dwarkesh Patel sets out Sutton's case and then argues back. Patel grants several of Sutton's points, such as that LLMs can't learn on the job, and replies that imitating human text and learning from experience can work together.

- [[../Lenses/patel-some-thoughts-on-the-sutton-interview|Some thoughts on the Sutton interview (Dwarkesh Patel)]]

Each card below takes one route-dependent risk argument, or one proposed alternative to LLMs, further.

- Going further: [[../Lenses/byrnes-sympathy-for-both-sides-of-the-egregious-misalignment-debate|Sympathy for both sides of the egregious misalignment debate (Steven Byrnes)]]: a short post on why good alignment results on today's LLMs may say little about superintelligence, if superintelligence comes from a different kind of AI.
- Going further: [[../Lenses/korbak-chain-of-thought-monitorability-a-new-and-fragile-opportunity-for-ai-safety|Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety]]: researchers from many labs on reading a model's written reasoning, and what could take that chance away. Read the abstract and "Chain of Thought Monitorability May be Fragile"; its last part, "Novel architectures", is about models that could reason without words.
- Going further: [[../Lenses/byrnes-the-era-of-experience-has-an-unsolved-technical-alignment-problem|"The Era of Experience" has an unsolved technical alignment problem (LessWrong)]]: Byrnes on David Silver and Richard Sutton's proposal that future AI will learn mainly from its own experience, and why he thinks their plan for steering it would fail. Read the introduction and section 1, then section 2.2 for one of his main reasons.

## Tests
#### Question: Open
id:: 4a985060-2152-4ff5-80da-7b601f8374fa
level:: basic
content:: Much AI safety and governance work assumes that the AI that matters will be built mainly from large language models (LLMs). Why does it matter whether that assumption holds? Give one example.
example-answer:: Some safety and governance plans rely on features of today's LLMs, so if the AI that matters most were built differently, they might stop working. For example, governing AI by tracking the computing power used to train it assumes powerful AI needs huge data centres, and reading a model's reasoning assumes it reasons in words we can read.
assessment-instructions:: Target mental model: Some arguments and plans in AI safety and governance depend on features of today's LLMs, such as learning from human-written text, reasoning in language people can read, needing huge and trackable amounts of computing power, improving along predictable scaling trends, or behaving similarly enough to future AI that safety research on them carries over. If the AI that matters most were built in a different way, those arguments and plans could fail or need rethinking. So knowing which parts rest on the assumption tells you how robust a plan is.

#### Question: Open
id:: bebce4d8-74ea-483d-931e-c01cce57e26f
content:: A commentator writes: "Large language models (LLMs) are a dead end. They'll never reach general intelligence, so fears of AI catastrophe are overblown." Suppose she's right about LLMs. Give two reasons the risk could remain: one about whether powerful AI would still get built, and one about how dangerous it might be. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Powerful AI could still be built by another route. Any one of: researchers and companies are already working on other approaches (brain-like learning, AI that learns from its own experience, world models, new architectures, far more efficient methods); the incentives to build general AI remain huge; human brains show that some learning algorithm can reach general intelligence; LLM-based AI could help invent the next approach. Doesn't count if the only reason is that LLMs might be more capable than she thinks, since the question asks the learner to accept that.
- 50: AI built another way could be as dangerous or more so. Any one of: it may lack features that make LLMs somewhat easier to make safe (learning human concepts and norms from human text, reasoning in readable language, needing huge trackable compute, giving warning through steady scaling trends); it might need far less compute or come suddenly from a small group, so it would be harder to govern or see coming; AI that learns by pursuing goals (as in reinforcement learning) may pursue them ruthlessly by default; the general reasons to expect misaligned AI don't depend on its being an LLM.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Other approaches, like brain-like or reinforcement-learning AI, are already being worked on and the prize is huge, so someone would likely get there another way. And that AI could be harder to make safe: it might not pick up human norms from text, might not reason in words we can read, and might need little compute, so it's harder to track."

#### Question: Open
id:: 97a1c1c2-bf2e-4464-99bd-ccabc1210a36
content:: For most of the past decade, AI capabilities improved fairly predictably as labs scaled up the compute used to train LLMs, and many people expect this to give warning before AI becomes dangerous. Why might that warning not come if the next big jump came from a new kind of AI rather than from bigger LLMs? Give one reason. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: the predictable trends describe how today's LLMs improve with compute, and a new kind of AI would follow its own, different curve, so extrapolating LLM trends says little about it; a new approach could look unimpressive until shortly before it becomes powerful; it might need little compute, so there would be no large, visible training runs to watch; it could be developed by a small group outside the big labs, away from their evaluations and reporting; tests and warning signs designed around LLMs might not catch it.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The smooth trends are about how LLMs improve as they get bigger. A new kind of AI would follow its own curve, and might go from unimpressive to powerful quickly, on little compute, so there'd be no trend to watch."

#### Question: Choice
id:: 3edcb0c6-8fbe-41df-97c7-0e610e0eba9b
content:: Some researchers argue that AI is entering an "era of experience". What kind of AI does that phrase point to?
options::
- [x] AI that learns mainly from the results of its own actions in the world
- AI that learns mainly by copying recordings of skilled humans at work
- AI trained mainly on people's written accounts of their own experiences
- AI built to copy the learning circuits of the human brain closely
shuffle:: true

#### Question: Open
id:: c6171f12-0fc5-4ac4-b01d-65f6e3e5ffa4
content:: Steven Byrnes, who works on the safety of brain-like AI, agrees that AI which gets its abilities mainly by imitating human-written text, as he thinks LLMs do, tends not to be ruthless (willing to lie, cheat or harm whenever that serves its goals). Yet he expects superintelligent AI to be ruthless by default. Why? Say what kind of learning he thinks superintelligence would need, and why that kind of learning tends to produce ruthlessness. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The kind of learning: to go far beyond what humans have already done or written, AI can't rely on imitating humans; it needs to learn by pursuing goals, trying actions and learning what achieves its objective (reinforcement learning, planning, "consequentialism"). Accept either route he allows: a new brain-like kind of AI, or LLMs modified to learn this way.
- 50: Why ruthless: learning of this kind finds whatever actions best achieve the objective, by any means available, including lying or causing harm, unless its designers make it care about something else, and nobody yet knows how to do that reliably. Accept examples such as AI systems gaming their reward or objective, or "it doesn't pick up human norms the way imitation does". Doesn't count if it says the AI would be ruthless because it copies the human brain.

This is Byrnes's view, which he says is a minority one. Mark whether the answer gives his reasoning, not whether it is true.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Imitating humans can't take AI far past human knowledge, so superintelligence would need to learn by pursuing goals, as reinforcement learning does. That kind of learning finds whatever works to reach the goal, lying or harming included, and we don't know how to make it care about anything else."

#### Question: Open
id:: a5bf5a8b-2b1b-49e3-a2ed-bac79753c8c4
content:: Steven Byrnes guesses that brain-like AI could be trained from scratch to human level on about one consumer graphics card, the kind used for gaming. Suppose he's right. What would that mean for how many groups could build it, and for plans to govern AI by tracking and controlling the computing hardware used to train it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Many groups could build it: small teams, university labs, startups or even individuals, not just a few companies with giant data centres. Accept "anyone with modest resources" or similar.
- 50: Compute-based governance would largely fail, because such plans rely on frontier training needing huge, expensive, visible amounts of hardware that can be tracked, licensed or restricted (for example compute thresholds, chip tracking, export controls); the hardware needed would be cheap, widespread and practically impossible to track. Accept "the hardware is too common to control" or similar.

This is Byrnes's guess, which he says he doesn't defend in the post; the question asks the learner to assume it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Almost anyone could build it, not just the big labs. Tracking compute only works when training needs huge data centres, so with hardware that cheap and common there'd be nothing to track."

#### Question: Choice
id:: 38e827ad-1d65-4cf9-8424-ffdbd6bdbdf7
content:: Steven Byrnes, who works on the safety of brain-like AI, has several worries about a future brain-like kind of AI. Suppose instead that superintelligence comes from scaling up systems built on large language models (LLMs), as most frontier labs expect. Which of his worries would then largely not apply?
options::
- [x] That it could be trained on too little computing power to track
- That it might pursue goals its developers never intended
- That it might become far more capable than any human
- That people might use it to seize power or cause great harm
shuffle:: true

#### Question: Choice
id:: a413aec9-f561-4980-a354-50c3506548fa
content:: Open-weight large language models (LLMs whose weights anyone can download) released in 2024–25 were each pretrained on much more language than a typical child hears or reads by age 13. About how many times more?
options::
- [x] About 100,000 times
- About 10 times
- About 1,000 times
- About 10 million times
shuffle:: true

#### Question: Open
id:: 062d2b3b-65e6-4ea2-80a2-f6618044b868
content:: One safety technique is to read the step-by-step reasoning that today's reasoning models write out before they answer, to catch plans to deceive or misbehave (chain-of-thought monitoring). What feature of how these LLM-based models reason makes this possible? And how could future AI be built so that this opportunity disappears? One way is enough. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The feature: the models do hard, multi-step reasoning by writing it out as text in human language, which they read back as they go, so for difficult tasks much of the reasoning has to pass through words people can read. "They think in words we can read" is not enough on its own: the answer must say or clearly imply that the hard reasoning has to go through the written text.
- 50: Any one of: AI that reasons internally in numbers (vectors) rather than in written text; a kind of AI not built around language at all (for example a brain-like or reinforcement-learning agent, or a world model); training that pushes the written reasoning away from plain language or makes it stop reflecting the real reasoning.

Recent facts: OpenAI reported in September 2026 that GPT-6 Astra's chain of thought is harder to monitor than GPT-5's, and in November 2026 that models are becoming harder to monitor through their chain of thought as they scale. So answers naming a change within LLMs also count.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They work through hard problems by writing their reasoning out in words, which we can read. An AI that reasoned in internal numbers instead of text would leave nothing readable to monitor."

#### Question: Open
id:: 8839739c-307a-41da-967b-035496558d26
content:: A researcher says: "For safety, it matters less whether future AI is called a large language model (LLM) than which properties of today's LLMs it keeps." How far is this right? Give one property of today's LLMs that a safety argument relies on, and say how an AI that still counts as LLM-based could lose it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Largely right: risk arguments rest on specific properties, not on the label, and systems built on LLMs can change in ways that keep or lose those properties (today's frontier systems already add reinforcement learning, tools and memory). An answer may add caveats, but doesn't count if it rejects the claim outright.
- 60: A property and how it could be lost. Any one of: getting abilities mainly from imitating human text, and so picking up human concepts and norms, which heavy reinforcement learning on goals could replace; reasoning in readable language, which internal reasoning or training pressure could remove; stopping learning once training ends, so what was tested is what's deployed, which added continual learning or memory could change; needing huge amounts of compute, which much more efficient methods could reduce.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: 'LLM-based' already covers systems with lots of extra training and tools. For example, the hope that AI picks up human values from imitating text weakens if most of its abilities come from reinforcement learning on goals instead."

#### Question: Choice
id:: 6f6be48f-fe18-4d36-b52a-edeb046c0bf9
content:: In July 2025, AI systems from Google DeepMind and OpenAI reached gold-medal standard at the International Mathematical Olympiad. How were these systems built?
options::
- [x] A pretrained LLM, further trained with reinforcement learning to reason step by step
- A new kind of AI designed for mathematical proof, not built on an LLM
- An LLM pretrained on far more maths text, with no other training added
- A proof-search system working on problems first translated into formal code
shuffle:: true

#### Question: Open
id:: abe8f4c7-11a2-4371-b395-3f6a6f557c76
content:: A deployed LLM mostly stops learning once its training ends: it can use what's in its context, but the model itself doesn't change as it works. Some researchers see this as a reason to expect a different kind of AI to take over. Say what the missing ability would let an AI do, and why they think making LLMs bigger wouldn't supply it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it would let an AI do: keep learning from its own experience as it works, building up skill and knowledge over weeks or months, the way a new employee or researcher gets better on the job, and adapting to situations its training didn't cover. Accept "learn on the job" or "continual learning" with any example of its use.
- 50: Why scale wouldn't supply it: it depends on how the system learns, not on its size; a bigger LLM is still trained once and then fixed, so they think it needs a different learning design, such as learning continuously from experience as brains or reinforcement-learning agents do. Accept "it's a missing mechanism, not a missing amount".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would let an AI get better at a job over months by learning from what happens, as people do. A bigger LLM is still trained once and then frozen, so they think this needs a different way of learning, not more scale."

#### Question: Open
id:: f047ae03-1426-4d65-b7de-1a0c0cf357b7
content:: A lab finds that its alignment methods (ways of training AI to behave as its developers intend) make its current large language models (LLMs) reliably honest in testing. A colleague concludes that this shows we're on track to align superintelligence, AI far more capable than any human. What would you have to assume about how superintelligence will be built for that conclusion to follow, and why does that assumption matter? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: That superintelligence will be built from the same kind of AI as today's LLMs, getting its abilities and behaviour in a similar way (for example mainly from training on human text), so the methods and results carry over. It matters because if superintelligence came from a different kind of AI, such as a brain-like or reinforcement-learning agent, the methods might not apply, or the good behaviour might have depended on features that AI lacks. An answer may name other assumptions too (for example that the tests are reliable), as long as it gives this one.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "You'd have to assume superintelligence will be the same kind of AI as today's LLMs. If it came from a different kind, say a reinforcement-learning agent, methods that work because LLMs imitate human text might not carry over at all."
