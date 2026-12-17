---
id: 3cfce38a-c59f-4eaa-99da-0c44ac02e0af
priority: low
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the model of a rational agent that many arguments about AI risk use: an agent that ranks outcomes and, when unsure where its actions lead, picks the action with the highest expected utility. Keep its two parts apart. A utility function gives each outcome a number, higher for outcomes the agent prefers. Expected utility weights the utility of each possible outcome by its probability. A utility function can rank outcomes by many things at once, not just one goal.

Classic arguments about AI risk often reason about what an ideal agent of this kind would do, and critics often reply that real AI systems aren't like that. If you know what the model itself says, you can tell when a conclusion follows from it and when it rests on extra assumptions, such as what the agent values.

**What you'll be able to do:**
- When asked, say in a sentence or two what a utility function is and what expected utility is, and how the two ideas differ.
- Given a simple choice between options with uncertain outcomes, along with the agent's utility for each outcome and how likely each outcome is, say which option an expected utility maximizer would pick, and why.
- When asked, say why choosing between outcomes that are certain needs only the order of their utilities, while choosing between gambles also depends on how far apart the utilities are. For example, if an agent is offered its second-best outcome for certain or a coin flip between its best and its worst, which it prefers depends on how much better the best is than the second-best, compared with how much worse the worst is.
- When asked, say how the model represents an agent's final goals (in its utility function) and its instrumental goals (as actions that it expects to raise its expected utility, given its beliefs). Also say why a change in what the agent believes can change what it pursues, without any change to its utility function.
- Given a claim about what a utility-maximizing AI would do, say what the claim depends on among the **questions the model leaves open**. For example, the claim that such an AI would turn the world into paperclips depends on what its utility function ranks, not on the model itself.
- Given one of the **uses in safety arguments**, say in a sentence or two what the argument claims and which feature of the model it relies on.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Questions the model leaves open:**
- what the agent values: which features of outcomes its utility function depends on, and how it trades them off against each other
- whether its utility keeps growing with more of what it values, or levels off
- what the agent believes about where its actions lead
- how well the agent can work out which action has the highest expected utility
- whether a real system behaves like the model at all

**Uses in safety arguments:**
- that an agent would pursue subgoals such as gaining resources, because they raise expected utility for almost any utility function
- that an agent would give up anything its utility function doesn't depend on, for even a small gain in what it does depend on
- that an agent whose utility keeps growing with more of something has no point at which it stops pursuing more
- that more capable agents will act more like expected utility maximizers, because an agent with inconsistent preferences can be exploited (coherence arguments)

**Common confusions:**
- "Utility means money, pleasure or usefulness, so maximizing utility means getting as much of that as possible."
- "A utility maximizer pursues a single goal, such as making paperclips."
- "Saying that a system maximizes some utility function tells you a lot about what it will do."

%% Not covered here: expected value as a decision tool for people (Expected value); whether today's AI systems behave like utility maximizers, and how far the classic arguments apply to them ([[Classic arguments and LLMs]]); why the convergent subgoals help with almost any goal ([[Instrumental convergence]]). %%

%% Why this node, and why these parts: Much of the classic case for AI risk (Omohundro, Bostrom, early MIRI) is stated in terms of an expected utility maximizer, and both sides of today's debate about whether it applies to LLMs assume learners know what that model is; without it, "it's a utility maximizer" either sounds like a technical proof of danger or like obvious nonsense. The scope note asks to keep utility functions and expected utility distinct, so the definitions, a simple worked choice and the order-vs-gaps point carry that; the gaps point is also why risk attitudes live inside the utility function, which clears up the money confusion. The final/instrumental ability ties the model to Terminal and instrumental goals, which is how the model shows up in the instrumental convergence argument. "Questions the model leaves open" is the core of the node's usefulness: it lets learners separate what follows from the model from what depends on the utility function, the agent's beliefs or whether a system fits the model, so the list is written as open questions rather than objections. "Uses in safety arguments" names the four places the model does work in risk arguments, each at the level of the claim; coherence arguments get one item, as the scope note allows, and objections to them are left to readings and Classic arguments and LLMs. The confusions are ones proponents and critics would both call mistakes; the third is the "any behaviour fits some utility function" point (Shah), stated as a confusion because it is a mathematical fact, not a contested view. We left out the von Neumann–Morgenstern axioms and theorem, ordinal vs. cardinal as named terms, bounded utility in detail, decision theories beyond expected utility, Goodhart-style proxy failure (Goodhart's law) and whether real systems are utility maximizers (Classic arguments and LLMs). %%

## Self-check
How well could you explain the expected utility model of a rational agent that many arguments about AI risk use?
- I could teach it, and say, for any risk argument that uses it, which steps follow from the model and which add assumptions. → mastered
- I know what utility functions and expected utility are, but not what the model leaves open or how risk arguments use it. → check
- I've heard of utility functions, but I couldn't say precisely what one is. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Agents and goals]]
- [[Terminal and instrumental goals]]

## Lenses
Many arguments about AI risk reason about an idealized agent that ranks outcomes with a utility function and chooses by expected utility. Start with Steve Omohundro's 2008 paper, a classic source of such arguments. The lens shows only section 2, "AIs will want to be rational": read it for how he defines the two ideas and why he expects advanced AI to fit the model.

- [[../Lenses/Omohundro - AIs will want to be rational (section 2)|The Basic AI Drives (Steve Omohundro)]]

Rob Miles, whose video on instrumental goals is in this module's first level, works through the numbers for a stamp-collecting AI. The lens shows the video up to 6:44, where it turns from maximizers to satisficers. Use it to practise the expected-utility sums and to see what changes when utility stops growing.

- [[../Lenses/Miles - Maximizers and Satisficers, up to 6.44 (video only)|AI That Doesn't Try Too Hard: Maximizers and Satisficers (Robert Miles)]]

Whether capable AI will act like this is disputed. Katja Grace sets out the coherence argument and Rohin Shah's objection to it in "The old argument for coherence implying (worrisome) goal-directedness" and "Rohin's counterargument". The lens shows her opening paragraph and those two sections. It leaves out her own reply to Shah, which follows them in the post.

- [[../Lenses/Grace - The coherence argument and Rohin's counterargument|The coherence argument and Rohin's counterargument (Katja Grace)]]

If you'd like to see where utility functions and expected utility come from, read Eliezer Yudkowsky's introduction. The lens shows it up to "Probabilities summing to 1".

- Optional: [[../Lenses/Yudkowsky - Coherent decisions, up to Probabilities summing to 1|Coherent decisions imply consistent utilities (Eliezer Yudkowsky)]]

The cards give the classic source of one of the uses listed above, and Shah's objection in his own words.

- Going further: [[../Lenses/The King Midas Problem|The King Midas Problem (Stuart Russell)]]: one paragraph from Russell's 2014 essay "Of Myths and Moonshine", much quoted in arguments about what an optimizer does with things that its objective leaves out.
- Going further: [[../Lenses/shah-coherence-arguments-do-not-entail-goal-directed-behavior|Coherence Arguments Do Not Entail Goal-Directed Behavior (Rohin Shah)]]: the 2018 post that Grace answers. Somewhat technical; the lens ends just before "There are no coherence arguments that say you must have preferences".

## Tests
#### Question: Open
id:: b7039586-a663-4a69-8813-194d74509d64
level:: basic
content:: In the model of a rational agent used in many arguments about AI risk, what is a utility function, and what is expected utility? How do the two ideas differ?
example-answer:: A utility function gives each possible outcome a number, higher for outcomes the agent prefers, so it captures how the agent ranks outcomes. Expected utility belongs to an action whose result is uncertain: it is the average of the utilities of the outcomes the action could lead to, each weighted by its probability, and the agent picks the action with the highest. So the utility function says what the agent values in outcomes, while expected utility combines those values with its beliefs to choose between actions.
assessment-instructions:: Target mental model: A utility function assigns a number to each possible outcome, higher for outcomes the agent prefers, so it represents the agent's ranking of outcomes. Expected utility is a property of an action (or gamble) whose outcome is uncertain: the probability-weighted average of the utilities of its possible outcomes; an expected utility maximizer chooses the action with the highest expected utility. The difference is that the utility function scores outcomes and says what the agent values, while expected utility scores actions by combining those values with the agent's beliefs about where each action leads.

#### Question: Choice
id:: ea83d7b9-274a-404e-998c-5b67d2d2371d
content:: An AI agent that maximizes expected utility must choose one of four plans. Each option below gives a plan's possible outcomes, as the agent's utility for each outcome and the agent's own estimate of its probability. Which plan does it choose?
options::
- [x] 50% chance of utility 90, 50% chance of utility 40
- 100% chance of utility 60
- 80% chance of utility 70, 20% chance of utility 0
- 10% chance of utility 300, 90% chance of utility 20
shuffle:: true

#### Question: Open
id:: 8473b0ee-1953-4a3b-9617-3d2569feeb0f
content:: An AI system that manages a charity's investments maximizes expected utility. Offered either $1 million for certain or a coin flip between $2.5 million and nothing, it takes the certain $1 million, though the coin flip is worth $1.25 million on average. Someone says this shows it isn't maximizing expected utility. How far is that right? In your answer, say how the system's utility could relate to money. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The claim is wrong: maximizing expected utility means maximizing the probability-weighted average of utility, not of money, so taking the certain $1 million is consistent with the model. Doesn't count if the answer agrees that the choice shows the system isn't an expected utility maximizer, or calls the choice irrational on the model.
- 50: How utility could relate to money, any one of: utility grows more slowly than money, so each extra million adds less (for example, because the first million already funds the charity's most valuable work), which makes the certain $1 million worth more in expected utility than the flip; caution about risk is built into the utility function rather than being a departure from the model; utility depends on things besides the amount of money, such as the charity not ending up with nothing.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It isn't right. Expected utility isn't expected money: if each extra dollar adds less utility, say because the first million already pays for the charity's most important work, the certain million can have higher expected utility than the flip. Caution about risk lives inside the utility function."

#### Question: Open
id:: c55c950b-2bd2-40b0-b5e5-72a6509b06ad
content:: A familiar story says that an AI maximizing a utility function would turn the whole world, people included, into paperclips. Suppose the AI really does maximize expected utility. Name two further things that would have to be true of it for the story to follow, and say briefly why each matters.
assessment-instructions:: Score out of 100.
- 50: A first condition, with why it matters, any one of: its utility function depends on paperclips and not (or far too little) on people or the other things destroyed, so it gains utility and loses nothing it cares about by converting them; it never has enough paperclips: its utility keeps growing with more of them rather than levelling off, or, if its utility is capped, more paperclips still raise its expected utility by making it surer of reaching the cap; it believes that converting the world is achievable and would raise its expected utility (for example, that it won't be stopped first); it is capable enough to work out and carry out such a plan.
- 50: A second, different condition from the same list, with why it matters.

Doesn't count as a condition: that the AI must hate people, be malicious or want to harm them. If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Its utility function would have to care about paperclips and not about people, so destroying them costs it nothing; and it would have to believe it could convert the world without being stopped first, or the attempt wouldn't raise its expected utility."

#### Question: Choice
id:: 505dc1ea-44ca-4883-ac24-dc4b97fc87f0
content:: Two AI agents both maximize expected utility. They rank every possible outcome in the same order, and they assign the same probability to every event. Which of their choices must be the same?
options::
- [x] Every choice between two outcomes that are each certain to happen
- Every choice they face, since rankings and probabilities settle each one
- Every choice between two coin flips, each between two outcomes
- None, since the same ranking can come from different utility numbers
shuffle:: true

#### Question: Open
id:: e06ba7df-9e1a-4d56-970d-040cd49e454d
content:: An AI system maximizes expected utility, and its utility function depends only on how many of a nature reserve's animal species survive the next century. For a year it builds fences against poachers. Then it learns that a disease, not poaching, is the main threat, and switches to vaccinating the animals. Describe how the expected utility model represents the species goal and the fence-building, and explain the switch in those terms. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: How the model represents them: the species goal is in the utility function (a final goal), while fence-building is not in it at all; it was an action the system chose because, given its beliefs, it raised expected utility (an instrumental goal).
- 60: The switch: what changed is the system's beliefs, its probabilities for how many species survive given each action, so vaccinating now has the higher expected utility; the utility function stayed the same. Doesn't count if the answer says the utility function changed, or that the system now values vaccination for its own sake.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Species survival is what its utility function scores; fences were only a means, chosen because it believed they raised its expected utility. Learning about the disease changed its beliefs about what each action leads to, so vaccinating now has higher expected utility, with the utility function unchanged."

#### Question: Choice
id:: d07754b9-2016-4eeb-8a68-97935cec17b0
content:: An AI agent maximizes expected utility, and its utility function depends only on how much electricity a regional grid delivers over the next year. It can raise this by 0.1% by draining a lake that a nearby city uses for drinking water. It is certain that this would make no other difference to the electricity delivered or to its own operation. On the expected utility model, what does it do?
options::
- [x] It takes the plan, since only the electricity counts towards its utility
- It takes the plan only if the gain is large, since draining a lake is drastic
- It declines, since a small gain isn't worth a city's water supply
- It declines, since it has no reason to change what it doesn't value
shuffle:: true

#### Question: Open
id:: b175f580-e980-4a7b-8e1c-1c074fbdc325
content:: A colleague says: "Any behaviour at all, even a program that prints the same word forever, can be described as maximizing some utility function. So saying only that an AI maximizes a utility function tells you almost nothing about what it will do." How far is she right? And what would you need to add to the claim for it to predict much about the AI's behaviour? Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: She is largely right: for any behaviour you can define a utility function that it maximizes (for example, one over the system's sequences of actions that gives the top score to exactly what it does), so the bare claim rules out no behaviour. Doesn't count if the answer says the bare claim already implies that the AI pursues goals in the world, seeks power or is dangerous.
- 50: What to add, any one of: what the utility function ranks, such as states of the world or long-run outcomes rather than the system's own actions; what it values, i.e. the content of the function; that the function is simple, or stays the same across situations.

This question tests the fact that any behaviour fits some utility function, not whether capable AI systems will have utility functions over world states; don't reward or penalize a view on that. If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: you can always pick a utility function that scores exactly what the system did highest, so the bare claim rules nothing out. It starts to predict once you say what the function is about, for example outcomes in the world, and what it values."

#### Question: Choice
id:: 06842153-8882-4a5c-9b9b-f69d611d382e
content:: An AI agent that runs a hospital's scheduling chooses by expected utility, using a single utility function that depends on two things: how many patients are treated and how short their waits are. It is certain that a new plan would treat more patients but make waits longer. On the expected utility model, what settles whether the agent prefers the new plan?
options::
- [x] How much its utility function counts more patients treated against longer waits
- Which of the two its function ranks first, since it would give up any amount of the other for that
- Nothing, since a single utility function can't depend on two things that pull against each other
- Whether the number of extra patients treated is larger than the number of extra minutes waited
shuffle:: true

#### Question: Open
id:: b5d5e492-3d54-4ec8-a0b5-6f4bfe78f3dd
content:: An AI trading agent prefers holding asset A to asset B, B to C, and C to A, and will always pay a small fee to swap an asset it holds for one it prefers. What could another trader do to it? And how do coherence arguments use cases like this to claim that more capable AI systems will act more like expected utility maximizers? Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 40: What another trader could do: offer swaps round the cycle (for example B for A, A for C, C for B), charging a fee each time, so the agent ends up holding what it started with but with less money, and this can be repeated indefinitely. Any description of exploiting the circular preferences to drain its money counts.
- 60: The argument: preferences that can be exploited like this cost an agent resources, so a more capable agent would notice and remove such inconsistencies (or training or competition would weed them out); and an agent whose choices have no such exploitable inconsistencies acts as if it maximizes expected utility, that is, its choices can be described by a utility function and probabilities. Both parts are needed for full marks on this element: pressure towards consistency, and consistent choices fitting the expected utility model. Answers may add the objections to this argument; don't penalize them, as long as the answer states what the argument claims.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could swap B for A, A for C and C for B, taking a fee each time, until the agent has lost its money without gaining anything. Coherence arguments say a capable agent would avoid being exploited like this by making its preferences consistent, and an agent with consistent preferences behaves as if it maximizes expected utility."
