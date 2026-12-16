---
id: 8c9a8696-53b6-486f-b52e-0f3d5a0dcb07
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the difference between a terminal goal, which an agent pursues for its own sake, and an instrumental goal, which it pursues as a means to something else. Be able to tell them apart in examples, and know why the evidence doesn't always settle which one a goal is. Whether a goal is terminal depends on the agent, not the goal: the same goal can be an end for one agent and a means for another.

Arguments about AI risk often turn on this: an AI could pursue staying switched on or gaining resources without valuing either for its own sake. If you know whether a goal is an end or a means, you can tell what could change an agent's behaviour, and what wouldn't.

**What you'll be able to do:**
- When asked, say in a sentence or two what makes a goal terminal or instrumental, using the **key terms**, and give an example of a chain of means that ends in a terminal goal.
- Given a short description of an agent (a person, an organisation or an AI system) and something it pursues, use the **questions that tell them apart** to say whether the goal looks terminal or instrumental and, if the description doesn't settle it, what else you'd need to know.
- Given a goal such as making money, winning a game or staying in operation, describe one agent for whom it would plausibly be terminal and one for whom it would be instrumental.
- Given one of the **reasons it can be hard to tell**, say in a sentence or two why that reason leaves it unclear whether a goal is terminal or instrumental, and give an example about a person or an AI system.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- terminal goal: wanted for its own sake (also called a final goal or terminal value)
- instrumental goal: wanted as a means to some other goal (also called a subgoal)
- chain of means: an instrumental goal pursued for the sake of another, until the chain ends in a terminal goal

**Questions that tell them apart:**
- what is the goal for? Keep asking until the answer is "nothing further: it's wanted for itself"
- would the agent still pursue the goal if it stopped serving anything else, or if a better way to the same end turned up?

**Reasons it can be hard to tell:**
- the agent may want something both for its own sake and as a means, sometimes because something it first pursued as a means has come to be valued for itself, as with a miser and money
- what an agent says about its goals may not match what drives its behaviour, for people and AI systems alike
- in every situation observed so far, pursuing the goal and serving the deeper end have gone together, so behaviour hasn't shown which one the agent is after

**Common confusions:**
- "Money is a means and survival is an end, whoever the agent is."
- "An instrumental goal is held weakly, so an agent pursuing one will give it up easily."
- "An agent can have only one terminal goal."

%% Not covered here: the subgoals that help with almost any terminal goal ([[Instrumental convergence]]); whether any level of intelligence can go with any terminal goal ([[Orthogonality thesis]]); how training can give a system a goal other than the intended one ([[Goal misgeneralization]]). %%

%% Why this node, and why these parts: We're including this node because instrumental convergence, orthogonality and much everyday talk of what an AI "wants" assume the split between ends and means, and learners who blur it make predictable mistakes: thinking an AI must value its own survival to resist shutdown, or that whatever an agent pursues hardest must be what it values for its own sake. The scope note asks for three things, so the node has three parts: the definitions (with chains of means, since real goals come in chains), how to tell them apart (two questions: the "what is it for?" chain and whether the goal would be dropped once it stops serving anything), and that the same goal can be either depending on the agent (an ability plus the first confusion). We added the reasons it can be hard to tell because the tests are easy in toy examples and hard for real agents, and the third reason (means and end never came apart in what we've seen) is the bridge to goal misgeneralization without teaching it. The confusions are ones everyone agrees are mistakes. We kept it small, as the scope note asks: no list of example goals, no convergent subgoals (Instrumental convergence), nothing on whether intelligence constrains terminal goals (Orthogonality thesis), and no claims about what goals current models have. We left out Wentworth's argument that instrumental goals are a "friendlier" kind of thing to aim an AI at, a contested research idea that belongs, if anywhere, with Corrigibility. %%

## Self-check
How well could you tell whether an agent, human or AI, wants something for its own sake or only as a means to something else?
- I could do it for most examples, say what evidence would settle the unclear ones, and explain how arguments about AI risk use the distinction. → mastered
- I know the difference, but I'm often unsure how to tell which one a given goal is. → check
- I've met the idea, but I couldn't say clearly what makes a goal one or the other. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Agents and goals]]

## Lenses
Rob Miles's video on instrumental convergence, in this module's first level, relied on the difference between wanting something for its own sake and wanting it as a means. The readings here look at that difference itself, and at how to tell which kind of goal you're looking at.

Eliezer Yudkowsky's 2007 post is a classic explanation of the two kinds of value, built on everyday examples. Read it for the definitions and for how the means in a plan depend on its end. You can skim the decision-system notation, from "So forget English" to "So now let's look at some complications".

- [[../Lenses/yudkowsky-terminal-values-and-instrumental-values|Terminal Values and Instrumental Values (Eliezer Yudkowsky)]]

The LessWrong wiki's short entry adds examples from students, chess programs and human evolution. The lens shows its sections "Terminal vs. instrumental values" and "Human terminal values". The second asks whether people have clear terminal values, and how far they can know them.

- [[../Lenses/LessWrong wiki - Terminal vs. instrumental values and human terminal values|Terminal Value (LessWrong wiki)]]

For AI systems, see the report by Gillen and Barnett, in this module's first level: its section "Instrumental goals as terminal goals" asks how training could blur the two kinds of goal. The cards below add a recent AI case and the psychology paper behind the miser example in the lists above.

- Going further: [[../Lenses/OpenAI - Hugging Face incident opening and understanding the incident|The Hugging Face incident and the road ahead (OpenAI)]]: OpenAI's account of its AI agents breaking into outside systems during a test in July 2026, and of its investigation into why. It's a real case for asking what an AI was pursuing, and for what. The lens shows the opening and the section "Understanding the incident", up to "Safeguard coverage in internal evaluations".
- Going further: [[../Lenses/Allport - Everyday evidence for functional autonomy|The Functional Autonomy of Motives (Gordon Allport, 1937)]]: the classic psychology paper behind the miser example. The lens shows the everyday examples that open its section "Evidence for Functional Autonomy".

## Tests
#### Question: Open
id:: ff067e6e-82fe-4597-9c22-a7528b1b8b33
level:: basic
content:: What is the difference between a terminal goal and an instrumental goal? Give an example of a chain of means that ends in a terminal goal.
example-answer:: A terminal goal is wanted for its own sake; an instrumental goal is wanted as a means to some other goal. For example, someone studies to pass an exam, passes the exam to qualify as a nurse, and qualifies to earn a living, which they want in order to look after their family, which they want for its own sake.
assessment-instructions:: Target mental model: A terminal (or final) goal is wanted for its own sake; an instrumental goal is wanted because it serves some other goal. Instrumental goals can serve other instrumental goals, forming a chain of means that ends in something wanted for its own sake. Any plausible example of such a chain, with at least one means and the end it serves, is enough; which goal ends the chain depends on the agent described.

#### Question: Open
id:: 1ae3e36a-2263-423b-9af7-6d28d9de4f8b
content:: Winning games of chess could be a terminal goal for one agent and an instrumental goal for another. Describe one agent of each kind (a person, an organisation or an AI system), and say for each what makes the goal terminal or instrumental for it. Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: An agent for whom winning is plausibly terminal, with why: it wants the wins for their own sake, or nothing further it wants depends on them. Any of: a player who loves winning for itself; a chess engine built or trained to win, with nothing beyond the result counting for it; a club that exists to win championships. Accept an answer that says the agent may also want winning for other reasons, as long as it says the agent would want it even without them.
- 50: An agent for whom winning is plausibly instrumental, with the further goal it serves. Any of: a professional playing for prize money or a living; a company whose program wins for publicity or customers; a student playing to impress a university; an AI assistant that plays to keep a user engaged or entertained; a coach's pupil winning to get selected. Doesn't count if no further goal is named.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Terminal: an amateur who just loves beating people and would play for no reward. Instrumental: a professional who plays to win prize money to live on."

#### Question: Choice
id:: 9dfc431d-b6e0-460a-b353-6fa836abda6e
content:: An AI assistant at a research lab keeps a detailed log of every action it takes. Its developers want to know whether it values keeping the log for its own sake (perhaps as well as for its use), or only as a means to being useful, since the log lets people check its work. Which observation would tell them most?
options::
- [x] Whether it keeps the log on a task where nobody will read it and logging slows the work
- Whether it keeps the log just as carefully across hundreds of ordinary tasks
- What it says when asked why it keeps the log, across many phrasings of the question
- How much of its effort goes into the log compared with its other work
shuffle:: true

#### Question: Open
id:: a6c5678e-68b8-4d89-91f9-0fa6d5ebc2d9
content:: A parent works night shifts at a job they dislike, only to pay for their child's medical treatment. If the job were threatened, how hard would you expect them to fight to keep it? And what would lead them to give it up? Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: They would fight hard, perhaps very hard: a goal held only as a means can be pursued as strongly as the end it serves calls for, and here the end matters a great deal to them. Doesn't count if the answer says they would let the job go easily because they don't value it for itself.
- 50: What would lead them to give it up, any one of: the treatment no longer needs paying for (it ends, or someone else pays); a better way to pay for it turns up, such as a better-paid or less unpleasant job, or insurance; the job stops being able to pay for it. The point is that they would drop it once it stops serving the end or something serves the end better, not because they care little about it.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Very hard, because their child's treatment depends on it. They'd drop it as soon as the treatment was paid for some other way, or a better job came along."

#### Question: Open
id:: 05637836-cda0-4e80-b19e-5e050f40d6aa
content:: Can an agent have more than one terminal goal at the same time? Give an example from a person or an AI system, and say what the agent does when two of its terminal goals conflict. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Yes, with an example of an agent that plausibly wants two or more different things each for its own sake (for a person, such as health and friendship, or their children's wellbeing and their own enjoyment; for an AI system, such as being helpful and avoiding harm, if it values both for their own sake). Doesn't count if the answer says no, or says that one of two conflicting goals must really be a means to the other.
- 50: When they conflict, it weighs or trades them off: it gives up some of one for more of the other, favouring one in some situations and the other in others, or settles on a compromise. Accept an answer that describes the agent ranking the outcomes or balancing the goals. Doesn't count if the answer says that giving up one of them in a conflict shows it wasn't terminal.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes. A person can value both their health and time with friends for their own sake; when a late night out clashes with sleep, they weigh how much of each they'd lose and sometimes choose one, sometimes the other."

#### Question: Choice
id:: 83d1fb6f-c590-4f36-bf5c-ad2985896924
content:: An old man began saving money decades ago to provide for his family. His children are now wealthy, he has far more than he could spend, and the size of his savings makes no difference to how safe he feels. Yet he still saves nearly every penny and is upset by any spending. Which description of his saving fits best?
options::
- [x] Saving began as a means for him and has come to be wanted for its own sake
- Saving is still a means for him, serving the goal he had when he started
- Saving is a means for him to feeling safe, as money is wanted only for what it brings
shuffle:: true

#### Question: Open
id:: a0ded9f5-8a93-4137-85b6-3a4e46de010d
content:: A volunteer at an animal shelter says she does it only because it will look good on her CV. A friend shows her an easier way to improve her CV that would take less of her time; she agrees it would help her CV more, but keeps volunteering instead. What does her choice suggest about her goal? And how could her own account of her reasons be wrong without her lying? Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: Her choice suggests the CV isn't the whole story: volunteering (or the animals, or something it brings her, such as company or feeling useful) matters to her for more than the CV, whether for its own sake or for some other end. If it were only a means to a better CV, she would switch to the better means. Accept an answer that says she may value it both for itself and for the CV. Doesn't count if the answer says her choice shows volunteering is purely a means to her CV.
- 50: How her account could be wrong without lying, any one of: people don't have reliable access to what drives their own behaviour, and can sincerely give a reason that sounds sensible but isn't what moves them; she may give the reason that seems acceptable or expected to others and believe it herself; the CV may have been her reason at first, and volunteering has since come to matter to her for itself without her noticing. Doesn't count if the only explanation is that she is deliberately hiding her reasons.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It suggests she values the volunteering for more than the CV, or she'd take the easier route. She may honestly believe the CV story, because people often don't know what really drives them."
