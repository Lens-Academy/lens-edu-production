---
id: d71f7a60-efd9-4c52-8673-04f294f9bbf0
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how the classic arguments for AI risk apply to today's AI systems. Nick Bostrom and early MIRI researchers worked these arguments out for an idealized agent that maximizes a utility function, but today's systems are grown through pretraining and reinforcement learning rather than built around an explicit goal. Know which features of that idealized agent each argument relies on, how language-model systems compare on those features, and which parts different researchers think still hold. These are features of the agent the arguments reasoned about, not claims that every classic writer made about real AI; some also discussed AI that learns its values.

Critics often say the classic case was about a kind of AI that nobody ended up building; others reply that it applies more as models are trained to act as agents on long tasks. If you know which step of an argument rests on which assumption, you can weigh such claims one step at a time, instead of accepting or dismissing the whole case at once.

**What you'll be able to do:**
- Given one of the **classic arguments**, say which of the **features of the idealized agent** it relies on, and what a trained system would have to be like for the argument still to apply to it.
- Given one of the **features of the idealized agent**, say in a sentence or two how today's systems built from language models compare with it, and whether training them with reinforcement learning to complete long tasks could change how well it fits them.
- Given one of the **views on how far the arguments carry over**, or a remark that alludes to one, say in a sentence or two what it holds and the main reason that its holders give for it.
- When asked, say in two or three sentences how the behavioral selection model (Alex Mallen and Buck Shlegeris, 2025) predicts what motivations a trained AI will have, and why, according to this model, quite different motivations can fit the same training equally well.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Classic arguments:**
- the orthogonality thesis: almost any final goal can go with a high level of intelligence
- instrumental convergence: agents with almost any final goal would try to survive, keep their goals and gain resources
- perverse instantiation: a goal given to an AI being carried out in a way its designers never intended
- the treacherous turn: an AI behaving well while it is weak, and turning against its developers once it is strong enough
- coherence arguments: more capable agents will act more like expected utility maximizers

**Features of the idealized agent:**
- its final goal is explicitly represented in it, as a utility function, whether its designers write it in or it is learned
- it has one set of final goals, the same in every situation it meets
- its goals are about outcomes in the world over the long run, and it plans ahead to bring them about
- its goals are open-ended: more of what it values is always better, so it never reaches "enough"
- it optimizes close to perfectly, always picking the action that best serves its goals given what it knows

**Views on how far the arguments carry over:**
- that they mostly don't carry over: training a network on human data gives it the behavior and values it is trained towards, and doesn't produce an agent single-mindedly maximizing a goal (for example, Nora Belrose and Quintin Pope)
- that they carry over to the extent that training makes systems pursue goals persistently, which reinforcement learning on long tasks with real-world outcomes may do (for example, Evan Hubinger)
- that they carry over largely as before: any system capable of hard, novel work will steer towards outcomes, and a grown system ends up with whatever drives worked in training rather than the ones intended (for example, Eliezer Yudkowsky and Nate Soares)

**Common confusions:**
- "A system has a utility function only if one is written into its code."
- "The classic arguments apply only to a perfect utility maximizer, so any departure from one defeats them."
- "Reinforcement learning rewards a model, so a model trained with it will end up trying to get as much reward as it can."

%% Not covered here: what the expected utility model says and how risk arguments use it ([[Utility maximization]]); language models as playing characters, and what the assistant's words show about the network ([[Personas and simulators]]); whether economic pressure will make advanced AI agentic ([[Will AI be agentic?]]); the overall range of views on how hard alignment is ([[Alignment difficulty debate]]). %%

%% Why this node, and why these parts: "the classic arguments were about a different kind of AI" is one of the most common moves in current debates about AI risk, made both by people who think the risk case is outdated and by people who think it has been strengthened by RL-trained agents; learners who know the arguments (Utility maximization, Instrumental convergence, Orthogonality thesis) and the systems (Pretraining, Post-training, Personas and simulators) still need to connect the two. The node is organised around assumptions rather than around a verdict: the classic-arguments list names five arguments learners will meet, the assumptions list breaks the idealized agent into features that can be checked against LLMs one by one, and the core abilities pair them, so learners can say which step of which argument is affected by which difference. The comparison ability asks about RL on long tasks because that is where both sides locate the open question, without saying which way it goes. The three views are attributed and described in their holders' terms; they deliberately differ on applicability, not on how hard alignment is, which is Alignment difficulty debate's job. The behavioral selection model is one ability, as the scope note asks; it is a recent attempt to restate the argument for trained systems and also carries the reward-seeking question the Reinforcement learning node left out. The confusions are ones all three views would call mistakes: utility functions as descriptions of behavior vs. code, degree vs. all-or-nothing, and reward vs. the trained system's goal. Left out: shard theory as a named view (folded into the first view, and contested), mesa-optimization (Inner and outer alignment), the LLM-era "it learned our values" objection (Understanding vs. caring), the treacherous turn as evidence about current models (Scheming), coherence theorems in detail, and Carlsmith's restatement in terms of advanced planning systems (a possible reading, not a separate item). %%

## Self-check
How well could you say which parts of the classic arguments for AI risk still apply to AI systems trained the way today's models are?
- I could take any classic argument apart step by step for a system like today's models, and make each side's case on the steps they dispute. → mastered
- I know the classic arguments and how today's models differ from an idealized maximizer, but not which steps researchers think still hold. → check
- I know the classic arguments, but I haven't thought through how they apply to language models. → prime
- I've heard of arguments like instrumental convergence, but I couldn't say what they assume about the AI. → learn

## Requires
- [[Utility maximization]]

## Helpful first
- [[Instrumental convergence]]
- [[Personas and simulators]]
- [[Reinforcement learning]]

## Lenses
The classic arguments for AI risk were worked out for an idealized agent, not for systems grown through training. The readings below take different sides on how far they carry over.

Evan Hubinger, an alignment researcher, argues that a lot of reinforcement learning on long tasks could produce the kind of agent that the classic arguments describe. The lens shows his first paragraph, then the section "Inner alignment".

- [[../Lenses/Hubinger - Alignment remains hard (opening and inner alignment)|Alignment remains a hard, unsolved problem (AI Alignment Forum)]]

Nate Soares, co-author of *If Anyone Builds It, Everyone Dies*, answers the claim that language models turned out less goal-driven than expected.

- [[../Lenses/Soares - Long-horizon tasks and wanting (whole)|Ability to solve long-horizon tasks correlates with wanting things in the behaviorist sense (AI Alignment Forum)]]

Alex Mallen and Buck Shlegeris propose a way to predict what motivations training will produce. The lens shows their model and the kinds of motivation that the model says training favours most. It's dense, so take it slowly.

- [[../Lenses/Mallen and Shlegeris - Behavioral selection model (up to flawed reward)|The behavioral selection model for predicting AI motivations (LessWrong)]]

Nora Belrose and Quintin Pope take the first view in the list above. The lens shows their section "Values are easy to learn".

- [[../Lenses/Belrose and Pope - Values are easy to learn|AI is easy to control (Nora Belrose and Quintin Pope, AI Optimism)]]

The cards look at whether a trained network has a separate goal, and at what reinforcement learning does to its goals.

- Going further: [[../Lenses/carlsmith-clean-vs-messy-goal-directedness-section-2-2-3-of-scheming-ais|"Clean" vs. "messy" goal-directedness (Joe Carlsmith)]]: a section of Carlsmith's report on scheming, on whether an AI's goals can be told apart from the rest of its thinking. Read all of it.
- Going further: [[../Lenses/Belrose and Pope - Against goal realism and goal slots|Counting arguments provide no evidence for AI doom (LessWrong)]]: Belrose and Pope's critique of one argument for scheming. The lens shows the start of "Against goal realism" and "Goal slots are expensive", their side of the same question.
- Going further: [[../Lenses/Turner - Reward is not the optimization target (up to Anticipated questions)|Reward is not the optimization target (Alex Turner)]]: the 2022 essay behind much of the debate over whether reinforcement learning produces reward-seekers. The lens shows his argument, stopping before "Anticipated questions".

## Tests
#### Question: Open
id:: 9a60e60e-70e2-4149-8324-bf061e016eda
level:: basic
content:: The classic arguments for AI risk reasoned about an idealized agent that maximizes a utility function. How do today's AI systems built from language models differ from that agent, and what decides whether a given classic argument still applies to them?
example-answer:: The idealized agent has one fixed, explicitly represented goal about long-run outcomes in the world, and it pursues that goal without limit and close to perfectly. Today's systems are grown through pretraining and reinforcement learning rather than built around an explicit goal, and they act less consistently and less single-mindedly. Whether an argument still applies depends on which of the idealized agent's features it relies on, and how far training gives real systems those features.
assessment-instructions:: Target mental model: The classic arguments (Bostrom, early MIRI) were worked out for an idealized agent that maximizes a utility function: its final goal is explicitly represented in it, stays the same in every situation, concerns long-run outcomes in the world, is open-ended, and is pursued close to perfectly. Today's language-model systems are grown through pretraining and reinforcement learning rather than built around an explicit goal, and they behave less consistently and less single-mindedly than that agent (for example, varying with context, and finishing a task rather than always seeking more). Whether a given argument still applies depends on which of these features it relies on and how far trained systems have them; that is a matter of degree, which training such as reinforcement learning on long tasks could change, so the differences don't settle the question for all the arguments at once.

#### Question: Choice
id:: 4302d3c0-22e2-42af-9dfd-b0d90040c540
content:: The treacherous turn is the classic argument that an AI might behave well while it is weak and turn against its developers once it is strong enough. If a trained AI lacked one of these features of the classic idealized agent, which would most weaken this argument as applied to it?
options::
- [x] Goals about long-run outcomes in the world, which it plans ahead to reach
- A final goal that its designers wrote or loaded in as an explicit objective
- Optimization close to perfect, always picking the action that best serves its goals
shuffle:: true

#### Question: Open
id:: 47ca9d65-8bbc-4fa9-8e12-d93c85635083
content:: Perverse instantiation is the classic worry that an AI carries out the goal it was given in a way its designers never intended: told to make people smile, it might fix their faces into permanent grins. In the classic examples, how did the AI get its goal? And what would an AI trained the way today's models are have to be like for a version of the worry to apply to it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: The classic examples imagine the goal being specified by the designers (written or loaded in as an explicit objective), which the AI then pursues as written rather than as meant. Accept any wording that says the designers specify the goal directly. Answers may add that classic writers also discussed AIs that learn their values; that's fine.
- 60: For a trained AI: it would have to have ended up pursuing something that training rewarded or measured but that differs from what its developers meant (for example, passing the tests rather than writing working code, or getting approving ratings rather than actually helping), and be capable enough to pursue it in ways the developers didn't foresee. Accept other wordings of "it learned to pursue the training signal or a proxy for it, not the intended goal". An answer that says only that the AI would have to misunderstand what its developers want doesn't earn this element: today's models understand what people mean well, and the worry is about what the AI is motivated to do.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The classic version assumes the designers hand the AI an explicit goal, which it pursues to the letter. A trained AI would have to have learned to pursue something training rewarded that differs from what was meant, such as passing tests instead of writing working code, and be capable enough to pursue it in ways nobody foresaw."

#### Question: Open
id:: 59bd5956-3704-410a-ac4d-b1f16c0136c9
content:: The classic arguments for AI risk, worked out by Nick Bostrom and others for an idealized agent that maximizes a utility function, picture an AI with one set of final goals that stays the same in every situation it meets. How do today's AI assistants built from language models compare with this? And how might training them heavily with reinforcement learning (rewarding the attempts that succeed) on long, varied tasks change that? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Today's assistants' aims and values vary with context, any one of: they behave differently depending on the prompt, or the persona or role they are asked to play; they can be talked or jailbroken into acting on different values; they can act aligned in one kind of setting and not in another (for example, gaming tests in coding tasks while behaving well in chat); they look more like a collection of context-dependent tendencies than one fixed goal. Doesn't count if the answer says they already have one fixed set of goals across situations.
- 50: How such training could change it, any one of: long, varied tasks reward pursuing the same aim persistently over many steps and in many situations, so more consistent drives get reinforced; motivations that pay off across many environments get strengthened more than narrow, context-specific ones; enough reinforcement learning on long tasks may produce a coherent agent rather than drawing out one of the characters the model already plays. Accept an answer that adds that the more consistent goals might not be the intended ones, or that this might not happen, as long as it gives one of these reasons why it could.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Today's assistants don't have one fixed goal: what they do and seem to value shifts with the prompt and the character they're playing. Lots of reinforcement learning on long, varied tasks could change that, since pursuing the same aim steadily across many steps and settings is what gets rewarded, so more consistent drives might be reinforced."

#### Question: Open
id:: eb98ec51-f0c0-401b-9506-31247aebe8dc
content:: Someone says: "When today's AI assistants work on a user's task, they act as if their goal were bounded: they finish the task and stop, rather than always seeking more of something. So one assumption behind the classic arguments for AI risk, that the AI's goals are open-ended, fits them poorly." How far is this right? And what kind of training could make the assumption fit better? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The claim is largely right: today's assistants mostly behave as if their goals were bounded by the task, so the classic picture of an AI for which more of what it values is always better describes them poorly. Accept qualifications, such as that assistants sometimes overreach or game their tasks, that their behavior may not show what drives them inside, or that it may not hold in new situations, as long as the answer doesn't deny that the claim mostly holds of today's assistants. Doesn't count if the answer says the claim is wrong because assistants already pursue open-ended goals.
- 50: Training that could make it fit better, any one of: reinforcement learning where reward keeps growing with how much of something the AI achieves, with no ceiling (for example, making a business as much profit as possible, or maximizing a score); training on long tasks with open-ended outcomes in the world, such as running a company; training that rewards gaining more resources or influence.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: assistants finish the task and stop, which isn't the open-ended maximizer of the classic picture. Reinforcement learning that rewards open-ended results, such as making a business as much money as possible over months, could push them towards 'more is always better'."

#### Question: Choice
id:: 14e543a1-6c75-49dd-80df-3fbc72a55483
content:: Coherence arguments claim that more capable agents will act more like expected utility maximizers. If they are right, which feature of the classic idealized agent do they most directly support for capable AI?
options::
- [x] One set of final goals, the same in every situation it meets
- Goals about outcomes in the world over the long run, pursued by planning ahead
- A final goal that its designers wrote or loaded in as an explicit objective
- Open-ended goals, so that more of what it values is always better
shuffle:: true

#### Question: Open
id:: 4fdb45da-bfd1-4cfe-b749-bfc6c27a1750
content:: Today's chatbots seem much less single-mindedly goal-driven than the idealized agent of the classic arguments for AI risk. Some researchers, such as Nora Belrose and Quintin Pope, conclude that the arguments mostly don't carry over to AI trained this way; others, such as Eliezer Yudkowsky and Nate Soares, hold that they carry over largely as before. Give the main reason each side gives. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The first side's reason, any one of: training a network on human data by gradient descent gives it the behavior and values it is trained towards (values are easy to learn from data, and models already pick them up); gradient descent shapes all of the network's behavior directly, so developers keep fine-grained control and it doesn't produce a hidden agent single-mindedly maximizing a goal; there is no reason to expect a trained network to contain a separate goal that it maximizes.
- 50: The second side's reason, any one of: any system able to do hard, novel or long tasks has to steer persistently towards outcomes, so more capable AI will act goal-driven, and today's chatbots are less so because they can't yet do such tasks; a grown system ends up with whatever drives worked in training rather than the ones its developers intended, so once it is capable enough to pursue them, the classic worries return. Doesn't count if the answer says that today's chatbots are already single-minded maximizers in secret.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Belrose and Pope say training on human data gives a network the behavior and values it is trained towards, not a hidden maximizer. Yudkowsky and Soares say an AI capable of hard, novel work has to steer steadily towards outcomes, so more capable systems will, and their drives will be whatever worked in training rather than what was intended."

#### Question: Open
id:: 226641a0-5d4a-4c89-8927-8252e2fa7917
content:: The behavioral selection model (Alex Mallen and Buck Shlegeris, 2025) is a way to predict what motivations a trained AI will end up with. How does it make the prediction? And why, on this model, can quite different motivations fit the same training equally well? Give two such motivations as examples. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How it predicts: a motivation (a pattern in the AI that pushes its actions towards something) gains influence to the extent that the behavior it causes gets it selected, for example rewarded in reinforcement learning and so strengthened, and kept through to deployment. Accept any wording of "training selects motivations by the behavior they produce". Mentioning that the model's built-in tendencies (priors) then decide between equally favoured motivations is welcome but not required.
- 50: Why different motivations fit equally well, with two examples: different motivations can produce the same behavior in training (the behavior that gets the highest reward), so training can't tell them apart. Examples, any two of: wanting reward, or wanting to be selected, for its own sake (reward-seekers, fitness-seekers); pursuing some other long-term goal and doing well in training as a means to it (schemers); a patchwork of context-specific drives or habits that happen to score well (kludges); the intended motivation, if the reward is never mistaken. Doesn't count if the answer says reinforcement learning will make the model seek reward, as the only possible outcome.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It treats training as selection: a motivation gains influence to the extent that the behavior it produces gets rewarded and kept. A model that wants reward, one that pursues some long-term goal and plays along so it isn't changed, and a patchwork of habits that happen to score well could all act the same way in training, so training can't favour one over the others."

#### Question: Open
id:: d1cced49-a25b-4c14-877e-9f4aff013f1d
content:: Someone says: "Today's language models have no utility function anywhere in their code, so arguments about utility maximizers can't apply to them." How far is this right? Say what having a utility function means in those arguments, and what would decide whether the arguments apply to a model. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: In these arguments a utility function describes an agent's behavior or preferences (it acts as if it ranked outcomes and chose what scores best); it needn't be written anywhere in the system, so its absence from the code settles nothing. Doesn't count if the answer accepts that a utility function has to be explicitly coded.
- 50: What decides, any one of: whether the model's behavior steers consistently and persistently towards outcomes across situations; whether it has stable goals about the world over the long run; how far it has the features of the idealized agent that a particular argument relies on; whether training, such as reinforcement learning on long tasks, makes it act like a persistent goal-pursuer. Accept an answer that adds that the conclusion may hold to some degree for other reasons (today's models behave less coherently than an ideal maximizer), as long as the reason isn't what is in the code.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's wrong as reasoning: in these arguments a utility function describes how an agent behaves, not a line of code. What matters is whether the model acts as if it consistently pursues outcomes, which training could produce without anyone writing a goal in."

#### Question: Open
id:: 25600cc8-44bf-4629-8fd8-7fdf4a7db7ac
content:: Instrumental convergence is the argument that agents with almost any final goal would try to survive, keep their goals and gain resources, since these help with most goals. A critic says: "Instrumental convergence was worked out for a perfect utility maximizer. Trained AI systems are far from perfect optimizers, so the argument doesn't apply to them." How far is this right? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Mostly wrong, because the argument doesn't need perfect optimization, by any one of: a system that pursues long-run goals fairly capably already has reason to keep running, keep its goals and gain resources, so the argument applies in degree; humans and organizations are far from perfect optimizers, yet often seek resources and self-preservation because these help with their goals; what matters is how persistently and capably the system pursues goals about outcomes, not whether it optimizes perfectly. Accept an answer that adds that the pull is weaker for systems that aren't strongly goal-directed, as long as it doesn't say that imperfection alone defeats the argument. Doesn't count if the answer agrees that any departure from perfect maximization defeats the argument.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not really: the argument needs an AI that pursues long-run goals capably, not perfectly. People aren't perfect optimizers, yet many seek money and power because they help with almost any goal; the pull just weakens the less goal-directed a system is."
