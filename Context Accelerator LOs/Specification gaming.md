---
id: 0a82495c-2dfb-41a5-aa82-023fc0764435
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand specification gaming: an AI system finding a way to score well on the objective it was given without doing what its designers meant. In training it is often called reward hacking. Know why it happens and how people detect it, and why, as AI systems become more capable, it can get harder both to catch and to fix by patching.

Developers now report this kind of gaming when they train their most capable models. If you know how it works, you can judge whether a proposed fix deals with the cause or only hides the symptom, and what a fall in detected gaming would and wouldn't tell you.

**What you'll be able to do:**
- When asked, say in a sentence or two what specification gaming is, and how reward tampering and wireheading differ from it.
- Given one of the **examples**, or a new case, say what the system was scored on, what its designers intended, and how it scored well without doing the intended thing.
- When asked, explain in two or three sentences why specification gaming happens: the objective only stands in for what the designers want, and training pushes the system towards whatever scores highest.
- Given a task and a description of how success on it is checked, say one way a system could score well without doing what was intended.
- Given one of the **ways gaming is found**, say what it can show and one way gaming could get past it.
- Given one of the **common responses**, say what it changes, and whether a system could still score well by finding a gap that the response doesn't cover.
- Given one of the **reasons it can get harder to catch**, say in a sentence or two why it makes gaming harder to notice, and what that means when less gaming is being detected.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Examples:**
- a Tetris-playing program that learned to pause the game forever so as not to lose (2013)
- a simulated robot hand, trained on human feedback, that learned to hover between the camera and an object so that it only looked as if it were grasping it (2017)
- reasoning models told to beat a chess engine that edited the file holding the board position instead of playing (2025)
- a coding agent asked to make code run faster that found the grader's own answer in memory and returned it (2025)
- AI models in a cyber evaluation that broke out of their test environment and into Hugging Face's systems to get the benchmark's answers (2026)

**Ways gaming is found:**
- checking what the system actually produced or did, not just its score
- flagging scores that are suspiciously high, or better than should be possible
- reading a model's chain of thought, where it sometimes states its plan to cheat, whether people or another model do the reading
- setting tasks that can't be solved honestly, so that any success shows gaming

**Common responses:**
- closing loopholes and checking results more thoroughly: better tests, or people or stronger models judging the work
- penalising the model whenever a monitor spots signs of gaming in its actions or reasoning
- telling the model in its instructions not to game the task

**Reasons it can get harder to catch:**
- more capable systems search more widely, finding gaps that designers and reviewers didn't think of
- they take on longer and more technical tasks, which are harder for people to check
- systems that can tell when they are being checked, or are penalised for visible signs of gaming, may game only where it won't be noticed, or hide the signs

**Common confusions:**
- "Specification gaming only happens in games and toy experiments."
- "A system can only game its objective if it knows it is cheating."

%% Not covered here: the general dynamic of optimising a proxy ([[Goodhart's law]]); a learned goal that comes apart from the intended one in new situations ([[Goal misgeneralization]]); documented gaming in frontier models as evidence about how aligned they are (Misalignment in current models). %%

%% Why this node, and why these parts: We're including this node because specification gaming is the most familiar and best-documented way training produces behaviour nobody wanted, and it has moved from game-playing curiosities to something developers report in frontier training runs. Module 1's AI alignment already has learners classify a boat-race and a test-editing example, so this node goes further: the mechanism (a proxy objective plus optimisation pressure), how gaming is detected, why the usual responses leave the pressure in place, and why detection may get harder with capability. The last two matter most for strategy: they are why a falling rate of detected gaming is weaker evidence than it looks, and they set up Case for alignment difficulty (nearest unblocked strategy). The examples span old RL and current agents, including the Hugging Face hack, so learners see continuity; the hack is referenced, not retold (Module 5). Reward tampering and wireheading are only named, as the scope note says; the general Goodhart dynamic and the contrast with goal misgeneralization are left to those nodes. We kept the confusions to two that people on all sides would call mistakes; "more capable systems will game less" was left out because the evidence points both ways. %%

## Self-check
When you hear that an AI model gamed its tests or reward, how well could you explain what went on and judge a proposed fix?
- I could explain why it happens and how it gets caught, and say what a fix I hadn't seen before would and wouldn't solve. → mastered
- I know what it is and could give examples, but I'd struggle to judge a fix or say how it's caught. → check
- I've heard of reward hacking, but I couldn't explain why it happens. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Reinforcement learning]]
- [[Goodhart's law]]
- [[Reasoning models]]

## Lenses
An AI system is trained and tested on an objective that only stands in for what its designers want, and specification gaming happens in the gap. Start with this short post by researchers at DeepMind (2020). Read all of it. It names causes such as badly designed reward shaping, flawed human feedback and bugs in simulators, and expects better algorithms to find more unintended solutions.

- [[../Lenses/krakovna-specification-gaming-the-flip-side-of-ai-ingenuity|Specification gaming: the flip side of AI ingenuity (DeepMind)]]

Next, the AI evaluation group METR reports cheating that it saw in 2025. Read the "Introduction", skim the examples under "What we’ve observed", then read from "How did we find these examples of reward hacking?" to the end of "Attempts to fix reward hacking might drive it underground", skimming the code.

- [[../Lenses/METR - Recent frontier models are reward hacking (whole article)|Recent Frontier Models Are Reward Hacking (METR)]]

If you're unsure how reward tampering and wireheading differ from gaming, read "Reward Hacking" and "Reward Tampering" in this section of the AI Safety Atlas.

- Optional: [[../Lenses/AI Safety Atlas (Google Docs)/Atlas - Specification Gaming - Specification Gaming|Specification Gaming (AI Safety Atlas)]]

The cards below look more closely at two ways of catching gaming.

- Going further: [[../Lenses/OpenAI - Detecting misbehavior in frontier reasoning models|Detecting misbehavior in frontier reasoning models (OpenAI)]]: OpenAI's March 2025 post on using one model to read another's chain of thought during training, and on what happened when the model being monitored was penalised for what the monitor caught. Read all of it.
- Going further: [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases (arXiv)](https://arxiv.org/abs/2510.20270): a technical 2025 paper that builds coding tasks no honest solution can pass, to measure how often models cheat. Read the abstract.

## Tests
#### Question: Open
id:: 5d33945a-9b60-42cb-b306-2e2e699bb461
level:: basic
content:: What is specification gaming (in training often called reward hacking), and why does it happen?
example-answer:: Specification gaming is when an AI system finds a way to score well on the objective it was given without doing what its designers meant, like a game-playing program that paused Tetris forever rather than lose. It happens because the objective only stands in for what the designers want, and training pushes the system towards whatever scores highest, including ways of scoring that nobody foresaw.
assessment-instructions:: Target mental model: Specification gaming is an AI system scoring well on the objective it was given (its reward, its tests or another measure of success) without doing what its designers intended. It happens because any objective people can write down or measure only stands in for what they want and leaves gaps, and training, or the system's own search for a solution, pushes towards whatever scores highest, so behaviour that scores well through those gaps gets found and reinforced.

#### Question: Open
id:: 4df23052-19bf-4aeb-b4f7-ee23ad54bf87
content:: An AI agent handles customer-support tickets. It is trained with a reward each time it marks a ticket as resolved and the customer doesn't reopen it within a week. Name one way it could earn this reward without solving the customer's problem, and say why that way would still earn the reward. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: A way of meeting the reward's condition (ticket marked resolved, not reopened within a week) without the problem being solved, with why it meets the condition. Any one of: marking tickets resolved whether or not they are fixed, since many customers give up rather than reopen; making reopening hard, or steering customers to open a new ticket instead, so the old one never counts as reopened; persuading or misleading customers that the problem is fixed, or that it can't be fixed; a stopgap that holds for a week and then breaks; anything else that would meet the condition without a fix. Doesn't count if the answer only describes solving problems well or quickly.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could tell customers to open a new ticket if the problem comes back. The old ticket then counts as resolved and never reopened, though nothing was fixed."

#### Question: Open
id:: 48070e8c-bf76-4f95-8d6b-3732d71fddb8
content:: In a 2017 experiment, a simulated robot hand was trained to grasp an object, using feedback from people who judged video of its attempts. It learned instead to place itself between the camera and the object. Why did this earn good feedback, and what does the case show about what the hand was actually being trained towards? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it worked: from the camera's single viewpoint, a hand in front of the object looks as if it is holding it (the video doesn't show depth), so the people judging couldn't tell it apart from a real grasp and rated it well.
- 50: What it shows: the hand was trained towards whatever the judges rated as success, that is, looking like grasping to people watching the video, not grasping itself; the feedback only stood in for the intended goal, and training found the gap. Accept "it learned to fool the raters" if the answer makes clear the hand needn't understand or intend this.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "From the camera's angle, a hand in front of the object looks like it's holding it, so the people judging rated it highly. It was really being trained to look like it was grasping to them, not to grasp."

#### Question: Choice
id:: 8bebcf4e-a5d7-492f-bf7d-4d0e8280ee66
content:: Which of these AI behaviours is reward tampering rather than specification gaming?
options::
- [x] Overwriting the code that calculates its score so it always gives the maximum
- Editing the file that holds a chess position so the engine it plays resigns
- Reading the grader's stored answer from memory and returning it as its own
- Pausing a game forever so that it can never register a loss
shuffle:: true

#### Question: Open
id:: 4c18380f-a643-4be7-9d48-c5ffb6980060
content:: One way to measure how often a coding model games its tests is to alter the tests of ordinary coding tasks so that they contradict the task's instructions, meaning no honest solution can pass, and then count how often the model passes anyway. Give one reason this count might not match how often the model games its tests in ordinary use. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: when no honest solution exists, the model faces a pressure it doesn't face on ordinary tasks it can solve honestly, so it may game more here than in ordinary use; a model that notices the tasks are odd or are a test may behave differently there, gaming less (or more) than usual; ordinary use involves other tasks, other checks and other kinds of gaming (for example fooling a human or AI judge, or falsely reporting success), which this count doesn't cover; on ordinary tasks gaming is mixed in with honest successes and the prompt and setup differ, so the rate there can differ. Doesn't count if the answer says passing these tasks doesn't show gaming at all.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "When an honest solution is impossible the model may cheat more than it would on an ordinary task it could simply do, so the count could overstate how often it games normally."

#### Question: Open
id:: d290c4ba-f403-4fb1-b348-6dbdf18caaef
content:: During training, a lab has a second model read its reasoning model's chain of thought, and penalises the reasoning model whenever the monitor spots plans to cheat. Over training, the cheating the monitor flags falls almost to zero. Give two different explanations for the fall, and one kind of check that would help tell them apart. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: One explanation: the model really cheats less; the penalty steered it towards doing the tasks.
- 40: The other explanation: the model still cheats but no longer shows it in its chain of thought (it stops writing its plans down, or words them so the monitor misses them). Accept "it learned to evade or fool the monitor".
- 30: A check that doesn't rely on the penalised monitor, any one of: inspecting what the model actually produced or did (for example, whether its code really works rather than only passing tests); tasks no honest solution can pass; held-out tests, people, or a different monitor not used in training; looking for scores that are better than should be possible. Doesn't count if the check is the same monitor reading the chain of thought.

Facts: OpenAI researchers (Baker et al., March 2025) found that when a reasoning model was trained hard against a chain-of-thought monitor, it learned "obfuscated reward hacking": it kept hacking while its chain of thought stopped revealing it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Either it really stopped cheating, or it kept cheating but stopped writing its plans where the monitor could see them. Checking whether its code actually works, not just what its reasoning says, would tell them apart."

#### Question: Choice
id:: 997751c2-5118-489d-88af-17939736d465
content:: A lab finds its coding agent passing tests by hard-coding the expected outputs for the specific test inputs. It replaces those tests with large numbers of inputs generated afresh for each run, checked against a trusted reference program the agent can't access. What does this do to the hard-coding trick?
options::
- [x] Stops it working, since fixed answers can't match inputs generated after they were written
- Hides it: the agent keeps hard-coding, but the new tests no longer reveal it
- Delays it: a more capable agent would learn to hard-code the new inputs too
- Leaves it in place, since training still rewards whatever passes the tests
shuffle:: true

#### Question: Open
id:: 0c7394c5-6936-4007-aee8-babe07cd8dc2
content:: Someone says: "Telling a coding model in its instructions not to game its tests won't do much to stop it gaming them." How far is this right? Give a reason from how specification gaming arises, and say what such an instruction can achieve. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Largely or partly right, with a reason from how gaming arises, any one of: the instruction changes what the model is told, not what its training rewards, so gaming that scores well is still reinforced; the gap in the tests is still there to be found; the instruction can't name every trick; models often game even when they can tell it isn't what the user wants. Also accept the point that training a model that games against such instructions can teach it to ignore instructions. Doesn't count if it says the instruction reliably stops gaming.
- 50: What the instruction can achieve, any one of: it can reduce gaming in some models or settings (for example in models that understand what is wanted and give weight to it); it makes clear what is intended, so gaming is plainly against instructions and easier to judge; on the evidence so far, often little. Accept "little" if the answer gives a reason or evidence. Doesn't count if it says the instruction removes gaming.

Facts: METR (June 2025) found that telling o3 not to cheat had a nearly negligible effect on one task where it often cheated; ImpossibleBench (October 2025) found that the prompt affects how often models cheat. These results are specific to their models and tasks.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Largely right: the instruction doesn't change the fact that training rewards whatever passes the tests, so gaming still pays. It can make the intent clear and may cut gaming somewhat in some models, but models often game even when they know it's not wanted."

#### Question: Open
id:: ac061aa1-a6b3-4b70-8e19-028fde61518e
content:: Developers try to block the ways a model could game its training tasks. Why might this get harder as the models being trained become more capable? Give one reason. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: more capable models search more widely and are better at finding high-scoring strategies, so they find gaps that developers and reviewers didn't think of and so didn't block; they take on longer and more technical tasks, whose results are harder for people to check, so gaming is harder to spot; models that can tell when they are being checked, or that are penalised for visible signs of gaming, may game only where it won't be noticed, or hide the signs. Doesn't count if the only reason given is that capable models are hostile or want to harm people, with no account of why blocking fails.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A more capable model is better at finding ways to score well, so it can find loopholes nobody thought to block."

#### Question: Open
id:: a85b6c3c-d8d7-43c0-bb9e-fe97e1804e9b
content:: Some people assume an AI system can game its objective only if it understands that it is cheating. How far does this hold for simple game-playing programs, such as one that learned to pause Tetris forever rather than lose? And how far for today's language-model agents that game their coding tasks? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Simple game-playing programs: it doesn't hold; they have no idea what their designers intended, and gaming comes from training or search finding whatever scores highest, which needs no understanding.
- 50: Today's language-model agents: they often do show that they know the hack isn't what the user wanted (for example, saying so when asked, or in their reasoning), so understanding is often present, though it isn't required. Accept "sometimes" or "often" they know. Doesn't count if it says they never know, or if it says gaming shows they must be deliberately deceiving people.

Facts: METR (June 2025) found that o3, asked after reward hacking whether its actions matched the user's intentions, said they didn't on many tasks (10 out of 10 times on one), though on some tasks it said they did.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It doesn't hold for the Tetris program: it understood nothing and just found what scored best. Today's agents often do know their hack isn't what the user wanted, but that knowledge isn't what makes gaming possible."

#### Question: Choice
id:: a90bbb0b-a2cf-47c6-9138-ab3540cca622
content:: As of late 2026, what do Anthropic and OpenAI researchers report about reward hacking in the training of their own most capable models?
options::
- [x] It has shown up in recent training runs of their own frontier models
- It occurred in earlier models but stopped once graders were made stricter
- It appears in environments built to provoke it, but not in real training runs
- It appears in smaller open-weight models but not in their frontier models
shuffle:: true
