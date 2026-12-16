---
id: aa4c9c20-652e-495d-bdfb-e6b98f661421
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what it means to describe an AI system as an agent pursuing goals, and that people use "agent" in several senses. The word can mean a system that acts as if it chooses whatever gets it the outcomes that it prefers, one that finds a new route to the same end when the usual one is blocked, a program that plans and acts in a loop, or an AI product that carries out tasks for you. None of these is the agreed definition, and a system can fit some senses and not others.

Many arguments about AI risk are about systems that pursue goals, and many replies say that today's AI doesn't. If you know the senses, you can check which one an argument needs, and whether the systems being built or sold fit it.

**What you'll be able to do:**
- Given one of the **senses of "agent"**, say in a sentence or two what it takes for a system to count as an agent in that sense.
- Given one of the **example systems**, say which of the **senses of "agent"** it fits, and which it fits only weakly or not at all.
- Given a claim about AI agents or AI goals, say which of the **senses of "agent"** the claim most likely relies on, and whether it would still hold if another sense were meant.
- When asked, say in a sentence or two what it means to take the "intentional stance" towards a system, and why it can be useful to describe a system as having goals even when it's unclear whether the system "really" has them.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Senses of "agent":**
- the decision-theoretic sense: acting as if choosing the actions that best achieve consistent preferences
- the adapting-to-obstacles sense: reaching the same end by different routes when circumstances change
- the planning-loop sense: repeatedly planning, acting, observing the result and planning again
- the product sense: "AI agents" sold as tools that carry out multi-step tasks for a user

**Example systems:**
- a thermostat
- a chess engine
- a chatbot answering a single question
- an AI coding agent working through a task with tools
- a person
- a company

**Common confusions:**
- "To have goals in any sense, a system would need feelings or consciousness."
- "'Agent' has one precise definition, so a system either is one or isn't."
- "If a company calls its product an AI agent, the product has goals of its own."
- "A language model just answers prompts, so it can't be part of an agent."

%% Not covered here: what intelligence is, framed as steering the world towards narrow targets ([[Intelligence as optimization]]); goals pursued for their own sake vs. as means to other goals (Terminal and instrumental goals); how AI agent products work (AI agents). %%

%% Why this node, and why these parts: We're including this node because much of the case for AI risk is phrased in terms of agents with goals, and people talk past each other because "agent" means different things: a theorist's ideal decision-maker, anything that adapts to reach an end, an LLM run in a loop, or whatever a company markets as an agent. The four senses are the ones in common use, and the core ability is matching a claim or a system to the sense it needs; the example systems are chosen to fit the senses unevenly, so learners see that agency comes in degrees and along different lines. We added the intentional stance because the usual reply to "does it really have goals?" is that goal-talk is justified by how well it predicts behaviour, and learners need that to follow the debate. The confusions are the ones that block the risk argument (goals require feelings) or come from the word's spread (one definition, marketing labels). We left out why goal-directed systems might seek power or resist shutdown, and the split between final and instrumental goals, which belong to Module 3, and how agent products are built, which is AI agents. %%

## Self-check
When someone says an AI system is an "agent" or "wants" something, how well can you tell what they mean?
- Easily: I could say which sense of the word a claim relies on, how well a given system fits it, and what that means for arguments about AI risk. → mastered
- I know the word is used in different ways, but I'd struggle to say which one a claim relies on. → check
- I use the word myself, but loosely, without a clear idea of what makes something an agent. → prime
- I haven't really thought about what it means. → learn

## Requires

## Helpful first
- [[Intelligence as optimization]]
- [[Large language models]]

## Lenses
When people call an AI system an "agent" or say it "wants" something, they can mean quite different things. Start with philosopher Samir Okasha, who separates four concepts of agency. He writes about organisms, but the concepts come from AI, economics and philosophy. His four aren't the same as the four senses of "agent" listed in the summary above, though they overlap. He sets out what each concept demands of a system, and which ones count a thermostat as an agent. Read from "The second motivation" (in "Two Motivations"), where he describes treating organisms as if they were agents, up to "With these distinctions in mind".

- [[../Lenses/okasha-the-concept-of-agent-in-biology-motivations-and-meanings|The Concept of Agent in Biology (Okasha)]]

Many arguments for AI risk use a behavioural sense of these words: reaching an outcome by whatever route works. In this online supplement to their book, Eliezer Yudkowsky and Nate Soares trace this sense from thermostats through wasps to beavers. The difference between a wasp that repeats its script and one that doesn't is at the centre of their account.

- [[../Lenses/IABIED - QA - The Road to Wanting|The Road to Wanting (If Anyone Builds It, Everyone Dies)]]

Companies now sell "AI agents", and engineers use the word for a language model running in a loop with tools. If you haven't seen how such systems are built, read "What are agents?" and "Agents" in this guide. It defines an agent by how the system is put together: a language model that directs its own steps and tool use.

- Optional: [[../Lenses/anthropic-building-effective-ai-agents|Building Effective Agents (Anthropic)]]

The cards below go deeper into three ideas from these readings: wanting judged by behaviour, the intentional stance, and the decision-theoretic sense.

- Going further: [[../Lenses/so8res-ability-to-solve-long-horizon-tasks-correlates-with-wanting-things-in-the-behaviorist-sense|Ability to Solve Long-Horizon Tasks Correlates with Wanting Things in the Behaviorist Sense (Alignment Forum)]]: Nate Soares on why succeeding at long tasks in a messy world goes with "wanting" in a behavioural sense (steering towards a target despite obstacles), with no claim about feelings. Read the first part, up to where he turns to whether the AI wants the target it was trained on.
- Going further: [[../Lenses/jbkjr-grokking-the-intentional-stance|Grokking the Intentional Stance (LessWrong)]]: a summary of Daniel Dennett's view that a system has beliefs and desires to the extent that treating it that way predicts its behaviour, with the thermostat as the edge case. Read "Summarizing Dennett's position", "Thermostats again (but, really, are they agents?)" and "Takeaways for deconfusing agency".
- Going further: [[../Lenses/shah-coherence-arguments-do-not-entail-goal-directed-behavior|Coherence Arguments Do Not Entail Goal-Directed Behavior]]: Rohin Shah argues that any behaviour can be described as maximising some utility function, so calling a system an expected-utility maximiser says little about whether it pursues goals. Somewhat technical; read up to "There are no coherence arguments that say you must have preferences".

## Tests
#### Question: Open
id:: 87f860cd-d44c-40f2-9da0-ce8e5c68c0bf
level:: basic
content:: Why can two people disagree about whether an AI system is an "agent" without disagreeing about what the system does? Give two senses of the word, and what each requires of a system.
example-answer:: Because "agent" has several senses and none is the agreed one, so a system can fit one and not another. In one sense, an agent reaches the same end by different routes when circumstances change; in another, it's a program that repeatedly plans, acts, looks at the result and plans again.
assessment-instructions:: Target mental model: "Agent" has several senses in common use, none of them the agreed definition, so a system can count as an agent in one sense and not in another, and people can disagree about the word while agreeing about the system. The senses include: the decision-theoretic sense (acting as if choosing the actions that best achieve consistent preferences); the adapting-to-obstacles sense (reaching the same end by different routes when circumstances change); the planning-loop sense (repeatedly planning, acting, observing the result and planning again); and the product sense ("AI agents" sold as tools that carry out multi-step tasks for a user). Any two of these, or another sense in common use described accurately, are enough.

#### Question: Open
id:: a80957a5-e25f-4cee-b233-f17845092ae2
content:: Arguments about AI risk often say that a capable AI system "wants" some outcome, such as finishing a task it was given. In these arguments, what does it mean for the AI to want an outcome, and what are they not assuming about its inner life? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: What wanting means here: the AI reliably acts to bring the outcome about, steering towards it and finding other ways when something gets in its way. Any wording that defines wanting by how the system behaves counts (e.g. "it acts as if it's aiming at it", "it keeps pursuing it across different situations"). Doesn't count if it defines wanting only as having been told or given the goal.
- 50: What they're not assuming, any one of: that the AI has feelings; that it is conscious; that it experiences desire; that it is like a human mind inside. Doesn't count if the answer says these arguments assume the AI is conscious or feels desire.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It means the AI behaves as if it's aiming at the outcome: it keeps acting to bring it about and works round obstacles. That doesn't assume it feels anything or is conscious."

#### Question: Choice
id:: b92d5b7b-26cb-41e6-8217-b47a045fb217
content:: A system's choices meet all the consistency conditions of decision theory: for example, whenever it picks A over B and B over C, it picks A over C. To count as an agent in the decision-theoretic sense, what more does it need?
options::
- [x] Nothing more: the sense is defined only by how its choices fit together
- A number it computes for each option, picking the option with the highest one
- Awareness of what it prefers, so that its choices are deliberate
- A model of the world that it uses to predict where each option leads
shuffle:: true

#### Question: Open
id:: 36920afd-a7c2-42b4-80db-5b6aad34e93d
content:: Someone says: "A language model just produces text in response to a prompt, so it can't be part of an agent." How far is this right? In your answer, say in which sense of "agent" a system built around a language model could count, and how. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: It doesn't hold for systems built around a model: when a language model is run in a loop where its output is turned into actions (tool calls, code, commands, web searches), the results are fed back to it and it chooses the next step, the system plans, acts, observes the result and plans again, which makes it an agent in the planning-loop sense (and, when sold to carry out tasks, the product sense). Accept the adapting-to-obstacles sense too if the answer says such a system finds other routes when a step fails. The answer may add that a model answering a single prompt, with nothing done with its output, fits these senses weakly or not at all. Doesn't count if the answer agrees that a system built around a language model can't be an agent in any sense.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not far. A single reply isn't much of an agent, but put the model in a loop where its text calls tools and it sees the results before choosing its next step, and the whole system plans, acts and observes: an agent in the planning-loop sense."

#### Question: Choice
id:: d1a85769-e041-45f3-8942-6adffe099f94
content:: A team builds a chess program to win a televised match against a world champion, hoping the publicity will bring their company new customers. In the sense of "agent" that means reaching the same end by different routes as circumstances change, what is the program's goal?
options::
- [x] Winning the game on the board, whatever moves its opponent makes
- Bringing the company new customers through the publicity of a win
- Playing the moves its designers would have chosen in each position
- None: it carries out its program, so it has no goal of its own
shuffle:: true

#### Question: Open
id:: 65cd928e-3198-4100-a1e5-8738f95d4365
content:: Some argue that AI systems able to reliably complete long, many-step tasks in the real world will tend to behave as if they want things, even if no one set out to give them wants. What is the reasoning? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Long tasks in the real world keep running into problems no one foresaw, so a system that reliably completes them has to keep steering towards the end result and find new ways round obstacles; behaving that way is what "wanting" means in this behavioural sense. Any wording that links reliable success on long tasks to persistent, flexible pursuit of an outcome counts. Answers may add that training rewards whatever succeeds at such tasks, so it reinforces this behaviour. Doesn't count if the only reason given is that the systems pick up human desires from human text, or that they come to have feelings.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Long tasks keep throwing up surprises, so a system that reliably finishes them has to keep pushing towards the goal and find another route when blocked. That persistent steering is wanting in the behavioural sense."

#### Question: Choice
id:: d63b1f37-12fe-4c43-ad04-1fd8461db3eb
content:: Which of these does a chess program do that a simple household thermostat does not?
options::
- [x] Search through possible actions for those leading to outcomes it prefers
- Keep returning to its target when outside conditions push it away
- Respond differently depending on what it senses around it
- Act to reach and hold a particular target state
shuffle:: true

#### Question: Open
id:: 6b66d357-9282-4117-988e-68a282ffd699
content:: A critic says: "When companies call their products 'AI agents', they mean tools that carry out multi-step tasks for a user. The label doesn't show that a product pursues goals in the sense that arguments about AI risk rely on." How far is the critic right? And what could you observe in a product's behaviour that would be good evidence that it does pursue a goal in that sense? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The critic is right, or mostly right: as a product label, "AI agent" says what the product is sold to do, not whether it keeps pursuing an end when things get in the way. Accept "mostly right" with a caveat, such as that products of this kind often run in loops and so are more likely to show some goal-directed behaviour. Doesn't count if the answer says the label shows the product has goals of its own.
- 50: Evidence from behaviour: it keeps working towards the same end by different routes when something gets in the way, across many situations. Examples: when a tool fails it finds another way; it works round an obstacle no one told it about; it keeps at the task after setbacks instead of stopping. Doesn't count if the only evidence offered is what the company says, what the product was instructed to do, or what the product says about itself.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: the label means it does multi-step tasks for you, not that it steers towards ends. You'd want to see it reach the same end by a new route when blocked, like switching to another approach when a tool fails."

#### Question: Open
id:: 43646511-f3ae-40e0-be98-3e2013fdc7e3
content:: People often say a chatbot "wants" to be helpful or "is trying" to steer away from a topic, while unsure whether it has anything like desires. What could justify describing a system in terms of what it wants and believes, even without knowing what goes on inside it? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Describing it as wanting and believing things is justified to the extent that doing so predicts its behaviour well (often better or more simply than describing its inner workings would), whether or not it "really" has desires. This is the intentional stance, but the answer needn't name it. Accept "it's a useful way to predict or explain what it will do" and similar. Doesn't count if the only justification given is that the system says it wants things, that it was designed or trained to be helpful, or that it has feelings; or if the answer says such descriptions can't be justified.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's justified if treating it as wanting and believing things predicts what it does well, whether or not there's anything it's like to be it."

#### Question: Open
id:: a24dc815-6794-474f-8219-bf80cf792bc1
content:: Someone argues: "AI agents that book travel or change code can take many actions before any person checks them, so one mistake can spread before anyone notices." Which sense of "agent" does this argument rely on? And would it still hold for a system that doesn't pursue goals in any deeper sense, for example one that gives up instead of finding another route when blocked? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The planning-loop sense or the product sense (systems that act in a loop, or tools that carry out multi-step tasks for a user); either or both counts. Doesn't count if it names only the decision-theoretic or adapting-to-obstacles sense.
- 50: Yes, it would still hold: the risk comes from many actions being taken without a check, which doesn't need the system to pursue goals persistently or have consistent preferences. Answers may add that a system that does pursue goals persistently could make things worse. Doesn't count if the answer says the argument needs the system to have goals of its own.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The planning-loop or product sense: it's about systems acting step after step. Yes, it still holds, since the danger is unchecked actions, not the system wanting anything."

#### Question: Open
id:: 33ddeef3-15fb-47c8-ba16-84ed5391ce62
content:: A large company has no single mind, yet it can be described as an agent. Name one sense of "agent" in which a company fits well, and say what about the company makes it fit. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: One sense with a fitting reason, any one of: adapting to obstacles (it pursues ends such as profit or growth by different routes when circumstances change, e.g. new products, new markets or lobbying when a rule blocks an old route); decision-theoretic (it can be modelled as if choosing the actions that best serve consistent aims, as economists model firms maximising profit); planning loop (it makes plans, acts, reviews the results and plans again); or describing it in terms of goals and beliefs because that predicts what it does well. Doesn't count if it names only the product sense, or gives a sense with no reason tied to the company.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "In the adapting-to-obstacles sense: when regulation or a rival blocks one way of making money, a company finds another, steering towards profit by different routes."
