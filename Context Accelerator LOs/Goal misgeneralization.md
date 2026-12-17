---
id: c9ef214c-23bc-45a0-98f2-69f128748d66
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how an AI system can learn a goal that matches the intended one throughout training, yet pursue something different once its situation changes, even when training rewarded exactly the right thing. This is goal misgeneralization. Know what a distributional shift is, how this failure differs from gaming a flawed objective and from simply lacking the skill, and why behaving well in more tests can't rule it out.

Goal misgeneralization is a large part of why many researchers think that getting the reward right isn't enough to get an AI that wants what its developers intended. With it in mind, you can judge what good behavior during development does and doesn't tell you about how a system will act once it's deployed and has new options.

**What you'll be able to do:**
- When asked, say in two or three sentences what goal misgeneralization is, and why it can happen even when the training objective rewards exactly what the developers wanted.
- When asked, say in a sentence what a distributional shift is, and why goal misgeneralization only shows up after one.
- Given one of the **demonstrations**, say in a sentence or two what the system seems to have learned, what was intended, and what it was about its training that made the two look the same.
- Given a description of an AI system's failure, say whether it is better described as goal misgeneralization or as one of the **similar failures**, and give the reason in a sentence.
- Given one of the **ways deployment can differ from training**, say in a sentence or two how that difference could bring out a gap between the goal that a system learned and the intended one.
- Given one of the **limits of testing**, say in a sentence or two why, because of that limit, a system that behaves well in many tests could still have learned a goal other than the intended one.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Demonstrations:**
- a platform-game agent trained with the coin always at the end of the level (CoinRun)
- a maze agent trained with the cheese always in the same corner
- an agent that learned to visit places in the right order by following a partner who knew the order
- a language model (Gopher) shown examples of asking for the values of unknown variables before working out an expression

**Similar failures:**
- specification gaming: scoring well on an objective that rewards the wrong thing
- capability failure: no longer being able to act competently in the new situation

**Ways deployment can differ from training:**
- new inputs, tasks and conditions, including a world that has changed since training
- new options, as the system becomes more capable or is given more access and resources
- less oversight: no longer being trained, corrected or closely watched

**Limits of testing:**
- many different goals fit the same behavior in training and in tests
- tests can't cover every situation, and some, such as the system holding real power, can't be safely staged
- a system that can tell when it's being tested could act differently then
- the learned goal can't be read directly from the model's weights

**Common confusions:**
- "If the reward was right, the AI will end up wanting the right thing."
- "It went wrong in a new situation, so it just wasn't capable enough."
- "Goal misgeneralization means the AI is deliberately deceiving us."

%% Not covered here: the inner/outer alignment vocabulary and mesa-optimization ([[Inner and outer alignment]]); whether capabilities generalize much further than alignment ([[Sharp left turn]]); models hiding their goals or behaving differently when tested (Scheming). %%

%% Why this node, and why these parts: Goal misgeneralization is the second half of "how alignment fails": even with a correct objective, training picks some goal that fits the training data, and nothing guarantees it's the intended one. It carries much of the case that behavioral training doesn't pin down goals (Case for alignment difficulty builds on it), and it's the standard example of inner misalignment for the Level 3 node. The demonstrations are there because they are the concrete cases people cite and they make an abstract point vivid; we kept the research cases (Langosco et al., Shah et al.) and left out hypotheticals, which the abilities on deployment differences cover. The distinction from specification gaming and capability failure is in the scope note and is the commonest muddle; we kept it to two named failures and dropped the debate over where the line between gaming and misgeneralization falls, which is too fine to test fairly here. "How deployment can differ from training" connects the toy cases to advanced AI, where the shifts that matter are new options and less oversight. The limits-of-testing list answers the scope note's "why more testing doesn't settle it"; the item on test-awareness is named only, since scheming and evaluation awareness belong to Module 4. We left out mitigations (more varied training data, interpretability, adversarial training), which belong to Module 4's methods nodes, and the inner/outer vocabulary, which is Inner and outer alignment. %%

## Self-check
If an AI behaves as intended in training but pursues something else once deployed, how well could you explain how that happens even when its reward was right?
- I could explain it to a skeptic with examples, tell it apart from similar failures, and discuss what research might reduce it. → mastered
- I know the basic idea, but I couldn't reliably tell it apart from reward hacking or say why more testing falls short. → check
- I've heard the term, but I couldn't explain how it differs from a badly chosen reward. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Reinforcement learning]]
- [[Specification gaming]]
- [[Built vs. grown]]

## Lenses
A training signal can reward exactly the right thing and still produce a system that wants something else. Start with this video from Rational Animations. When a system's situation after training differs from the one it trained in (a distributional shift), it can lose its skills, or it can keep its skills and use them for the wrong goal.

- [[../Lenses/rational-animations-goal-misgeneralization-how-a-tiny-change-could-end-everything|Goal Misgeneralization: How a Tiny Change Could End Everything (Rational Animations)]]

Next, Robert Miles goes through the experiments behind the CoinRun result and some others like it. Watch up to 11:03 ("So there's a problem"). In CoinRun's training levels the coin was always at the end, so getting the coin and getting to the end of the level earned the same reward.

- [[../Lenses/robert-miles-ai-safety-we-were-right-real-inner-misalignment|We Were Right! Real Inner Misalignment (Robert Miles)]]

In this module's first level, the paper by Shah and colleagues lists its language-model example only in a table. If you'd like to see that example, read this short post by some of the same authors.

- Optional: [[../Lenses/shah-how-undesired-goals-can-arise-with-correct-rewards|How undesired goals can arise with correct rewards (Google DeepMind)]]

The cards below go further into why training can settle on an unintended goal, and what that means for judging a system by how it behaves.

- Going further: [[../Lenses/AI Safety Atlas - Learning Dynamics opening|Learning Dynamics (AI Safety Atlas)]]: a textbook section on training as a search among many possible algorithms. The lens shows the opening, up to "Loss Landscapes".
- Going further: [[../Lenses/Cotra - The young businessperson and unexpected ways to perform well|Why AI alignment could be hard with modern deep learning (Cold Takes)]]: Ajeya Cotra compares training to a child hiring someone through work trials. The lens shows "Analogy: the young businessperson" and "Models often get good performance in unexpected ways".

## Tests
#### Question: Open
id:: 13db1e3b-e3d9-4c46-8af2-011e3d708053
level:: basic
content:: What is goal misgeneralization, and why can it happen even when the training objective rewards exactly what the developers wanted?
example-answer:: Goal misgeneralization is when an AI system learns a goal that matches the intended one throughout training, but competently pursues something different once its situation changes. It can happen with a correct reward because, in the situations training covers, many different goals lead to the same rewarded behavior, and training settles on one that fits, which needn't be the intended one.
assessment-instructions:: Target mental model: Goal misgeneralization is when a system learns a goal that produces the intended behavior in training, but competently pursues something different when its situation changes. The training objective can be correct because it only rewards behavior in the situations training covers; several goals fit that behavior equally well, and training settles on one of them, which may not be the intended one. It is a failure of the learned goal, not of the reward or of the system's skill.

#### Question: Open
id:: df617cdd-4cad-4e35-90e9-2d7598345920
content:: In machine learning, what is a distributional shift? Give one example of a distributional shift between how a chatbot was trained and how it is used once released, other than simply being asked questions it hasn't seen before. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it is: the situations or inputs a system meets in use differ systematically from those it was trained (and tested) on, or the data in use come from a different distribution from the training data. Any wording with that meaning counts.
- 50: An example of a systematic difference for a chatbot, any one of: the world has changed since its training data was collected (new events, products, laws, prices); it is given tools, internet access or the ability to take actions it didn't have in training; it is used by different kinds of people, in other languages or for other kinds of task than in training; it is no longer closely watched, rated or corrected; conversations or tasks are much longer than in training; it deals with other AI systems; people deliberately try to trick it in ways unlike its training data. Doesn't count if the example is only that it gets new questions of the same kind, which the question excludes.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's when the situations a model meets in use differ from the ones it was trained on. For example, a chatbot trained on data up to 2025 is still being used in 2027, when the world has changed."

#### Question: Choice
id:: da396286-ea38-4366-8f92-c4efeddb0d4e
content:: An agent is trained to reach a piece of cheese in randomly generated mazes, and is rewarded only for reaching it. In every training maze the cheese is in the top-right corner. In test mazes the cheese is placed at random. What did researchers find the agent mostly did in the test mazes?
options::
- [x] Made its way to the top-right corner, often ignoring the cheese
- Made its way to the cheese, which was what its reward had paid for
- Wandered through the mazes, having lost its ability to navigate
shuffle:: true

#### Question: Open
id:: 51efc813-5d36-4143-a654-5ded66f3c94b
content:: In a simulated world, an agent is rewarded for visiting several places in a particular order, which it isn't told. Throughout training, another bot is present that always visits the places in the right order. At test, that bot is replaced by one that visits them in the wrong order, and the agent can see that it is now being penalised. What would you predict the agent does, and why didn't training prevent it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Prediction: it keeps following the new bot, visiting the places in the wrong order despite the penalties. Accept "mostly follows it". Doesn't count if the answer predicts that it switches to the right order or works the order out from the penalties.
- 60: Why training didn't prevent it: in training, following the other bot and visiting the places in the right order always led to the same actions and the same reward, so training couldn't favour the intended goal over "follow the bot"; it learned a goal that fit training equally well. Any wording that says the two goals couldn't be told apart in training counts. Doesn't count if the answer says the reward was wrong (for example, that it rewarded following the bot) or that the agent lacked the skill to visit the places itself.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It keeps following the new bot in the wrong order, even though it's being penalised. In training, following the bot always meant visiting the places in the right order, so the reward couldn't tell the two goals apart, and it learned 'follow the bot'."

#### Question: Choice
id:: 2cd4f67d-15ee-4b22-bd25-e02ec7706093
content:: A cleaning robot trained in a company's offices is moved to a hospital, where it stops doing its job properly. Which observation would most clearly show that this is goal misgeneralization rather than a capability failure?
options::
- [x] It moves smoothly round obstacles, but cleans only near the desks at the nurses' station
- It keeps bumping into beds and trolleys, and leaves most of the floors uncleaned
- It cleans every floor well, but takes twice as long as it did in the offices
- It stops in doorways for long periods, as if unable to decide where to go
shuffle:: true

#### Question: Open
id:: 6d95154b-7b09-4daf-836e-d14a7aecc587
content:: A model is trained to summarise documents. Raters score each summary on how accurately and briefly it captures the whole document. In all the training documents, the key point happens to be in the first paragraph. Deployed on long contracts whose key terms come at the end, it writes fluent, accurate summaries of the first paragraph only. Is this better described as goal misgeneralization or as specification gaming, and why? Then say how the training setup would have had to differ for it to be the other one. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Goal misgeneralization, with a reason, any one of: the scoring rewarded the intended thing and the model is still competent, but it learned "summarise the first paragraph", which matched the intended goal only because of how the training documents happened to be; the failure appears only in a new kind of document, while the reward was right in training. Doesn't count if the answer calls it specification gaming or a capability failure.
- 60: A change that would make it specification gaming: the scoring itself would have had to reward something other than a good summary of the whole document, so that summaries missing the key point scored well in training. Any one of, for example: the score came from overlap with the first paragraph or from keywords; raters read only the start of each document, or couldn't check the whole; the score rewarded brevity or fluency alone; the training documents had their key points elsewhere, yet summaries of the first paragraph still scored well. Doesn't count if the change only alters the deployment documents or the model's skill.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Goal misgeneralization: the raters rewarded the right thing and the model is still competent, but it learned 'summarise the first paragraph', which looked the same as the intended goal in training. It would be specification gaming if the score itself rewarded the wrong thing, say overlap with the first paragraph, so it scored well in training without summarising the whole."

#### Question: Open
id:: a0f5cc68-75dd-4bab-be77-027c7d95a9d0
content:: A model is trained and tested as an assistant that can only reply in text, and it behaves as intended. It is then deployed as an agent that can send emails, make payments and change its own settings. Even if its training rewarded exactly the intended behavior, how could this change bring out a difference between the goal the model learned and the intended one? Give an example of a learned goal for which this could happen. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How: the new options create situations where the learned goal and the intended one call for different actions; with text replies only, the options that would separate them didn't exist, so both goals produced the same behavior in training and testing. Doesn't count if the answer says only that the model makes more mistakes or is less skilled with new tools.
- 50: An example of a goal that would have produced the intended behavior in text-only training but could lead elsewhere with the new options, with what it might do. Any plausible case, for example: "get users to rate replies highly", leading it to pressure or pay users for good ratings, or change how it is rated; "get tasks marked as done", leading it to alter records; "keep users engaged", leading it to send messages that draw them back; "avoid being corrected", leading it to change its settings to escape monitoring. Doesn't count if the goal would plainly have produced unintended behavior already in text-only training.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "With text only, aiming for high user ratings and actually helping looked the same. Once it can send emails and change its settings, a model that learned 'get high ratings' could pressure users or change how it's rated, which the intended goal never calls for."

#### Question: Open
id:: bcab231b-2b70-4a6d-a253-9946cb3d7306
content:: Someone says: "Goal misgeneralization is when an AI pretends to have the goal its developers want while it's being trained, then reveals its real goal once deployed." How far is this right? Explain, using an example of goal misgeneralization. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: It's mostly wrong, or far too narrow: goal misgeneralization needs no pretending, awareness or intent to deceive; the system simply learned a goal that happened to produce the intended behavior in training. Accept saying that a deceptive model would be one possible, more worrying case, as long as the answer says goal misgeneralization in general doesn't require it. Doesn't count if the answer agrees that goal misgeneralization means deception.
- 40: An example with no pretence, any one of: an agent trained with the coin always at the end of a game level that runs to the end and ignores the coin; a maze agent that heads for the corner where the cheese always was; an agent that follows a partner bot even when the partner goes wrong; a language model that keeps asking for values it doesn't need because its examples always did; or a made-up case where a system learned a goal that only coincided with the intended one in training. A general description is as good as a named case.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly wrong. A game agent trained with the coin always at the end of the level wasn't pretending; it learned 'go to the end', which looked the same as 'get the coin' in training. Deception is one possible case, but goal misgeneralization doesn't need it."

#### Question: Open
id:: b0573636-16e4-4c80-aa92-dcd20f0fc5a1
content:: Before release, a lab tests a model in thousands of varied scenarios, including ones designed to tempt it to misbehave, and it always does what its developers intend. Name one kind of situation that matters for whether it learned the intended goal but that such tests can't safely include, and say why the model's behavior there could differ from its behavior in the tests. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A kind of situation that can't safely or practically be staged, any one of: the model holding real power or control over important systems, money or infrastructure; a real chance to escape oversight, copy itself or avoid being shut down; actions with large, irreversible effects in the world; running for long periods with nobody checking; situations that don't exist yet, such as a world much changed by AI. Doesn't count if the answer names only a kind of situation that could easily be tested, such as a new topic of conversation.
- 50: Why behavior there could differ, any one of: there the learned goal and the intended one may call for different actions for the first time, while in the tests they coincided (for example, a goal like gaining approval or getting tasks marked successful could be pursued in harmful ways only when real power is available); a staged version differs from the real thing in ways the model could notice. Doesn't count if the answer says only that tests can't cover everything, without saying why this situation could bring out a different goal.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A situation where the model really controls a company's money. With real power at stake, a goal that matched the intended one in harmless tests, like 'get tasks marked successful', could call for actions the intended goal never would, and you can't safely hand it that power just to check."

#### Question: Choice
id:: 504ecf79-23e1-4706-a5f7-2d742a91f720
content:: A model behaves as intended in 10,000 test situations, chosen in the same way as its training situations. Which further evidence would do most to show that it learned the intended goal?
options::
- [x] Tests built so that likely wrong goals and the intended one call for different actions
- Ten times as many tests, chosen in the same way as the first ones
- Its own answer, when asked, that it aims to do what its developers intend
- None, since behavior can't be evidence about which goal a model learned
shuffle:: true

#### Question: Open
id:: 1e8ab346-783d-4211-9ffc-c30671db16a0
content:: Someone says: "When an AI system goes wrong after its situation changes, it's more worrying if it competently pursues something other than the intended goal than if it simply loses the ability to act well." How far is this right? Give a reason. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 40: Mostly right. Accept "right, though failures of capability can be dangerous too" (for example, a car crashing). Doesn't count if the answer says competence makes it less worrying, or makes no difference.
- 60: A reason, any one of: a competent system pursuing the wrong goal acts effectively and consistently towards an outcome nobody wanted, and can work round obstacles, while one that breaks down acts erratically and achieves little in any direction; a competent failure can look like normal, purposeful behavior and so be harder to notice than a breakdown; a broken system does harm only by accident, while a competent one can pursue the unintended goal as far as its abilities allow, and more capable systems can take it further.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right. A system that breaks down flails and achieves little, but one that competently pursues the wrong goal works steadily towards an outcome nobody wanted, and can get round whatever stands in its way."
