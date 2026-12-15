---
id: 059c4a0a-fc45-4f28-8699-5cf24b90763b
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Be able to apply the basic concept of "AI alignment" and the distinction between alignment and capability. An aligned AI is one that is trying to do what its developers intend, even if it's causing harm by making mistakes. A misaligned AI is one that has unintended goals or values. Making such an AI more capable doesn't necessarily make it safer, because it may competently pursue the wrong goal.

Alignment is a concept that comes up everywhere in AI safety. You'll need to understand it to follow conversations and to build toward more advanced learning outcomes.

**What you'll be able to do:**
- When asked, say in a sentence what it means for an AI system to be aligned, and what it means for one to be misaligned.
- When asked, say in a sentence or two how alignment differs from capability, and why a system can be highly capable and still misaligned.
- Given one of the **example failures**, or a new one, say whether it looks more like an alignment failure or a capability failure, and give the reason in a sentence.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.
- When asked, give one reason why alignment and capability can be hard to separate in practice.

**Example failures:**
- a model getting a hard maths problem wrong
- a game-playing agent circling to collect points instead of finishing the race
- a coding agent editing the tests so that its code passes them
- a chatbot telling a user what they want to hear instead of what is true
- a self-driving car failing to recognise an unusual obstacle
- a model doing worse on a test than it can, to hide what it can do

**Common confusions:**
- "A more capable AI will be safer, because it will make fewer mistakes."
- "If an AI does something harmful, it must be broken or buggy."
- "A misaligned AI would have to be evil or hate humans."
- "Any bad behaviour is just a skill gap that more training will fix."

%% Not covered here: the different senses of "alignment" (Definitions of AI alignment); whose goals AI should be aligned with (Alignment to whom); why an AI can understand what we want without caring about it (Understanding vs. caring). %%

%% Why this node, and why these parts: We're including this node because alignment is the basic term in nearly every argument about existential risk from AI, and many newcomers either equate it with competence or with "not being evil". The alignment-vs-capability distinction is the core of the node, because it is what lets learners see why more capable systems aren't automatically safer and why misbehaviour isn't always a skill gap; classifying example failures is the most direct way to test that they can apply it. The confusions are the common ways people collapse the two. We added the point that the line is blurry in practice so learners don't overlearn a clean split. We left the various senses of alignment, intent alignment's subtleties and the question of whose goals to Definitions of AI alignment and Alignment to whom, and the reasons understanding doesn't imply caring to Understanding vs. caring. %%

## Self-check
Suppose an AI does something its makers didn't want, and you know why it happened. Could you say whether that counts as an alignment failure or a capability failure, and why?
- Yes. I could sort it, give the reason, and explain why a smarter AI isn't automatically a safer one. → mastered
- I've heard of the difference, but even knowing the cause, I'm often unsure which kind of failure it is. → check
- I'm not sure what the difference is. → learn

## Requires

## Helpful first
- [[Agents and goals]]

## Lenses
When an AI system fails to do the intended task, it can be because it lacks competence, or because it competently pursues the wrong goal. Misalignment is the second kind of failure. Start with this article by Paul Christiano, in which he explains the definition of an aligned AI as one that tries to do what its operator wants. 

- [[../Lenses/christiano-clarifying-ai-alignment|Clarifying "AI alignment"]]

If you'd like to see more examples of failures of capability and alignment, this short Google DeepMind talk gives both kinds. It talks about robots falling over as a failure of capability, and about a boat race, a sycophantic chatbot, and a coding agent that writes easy tests as failures of alignment.

- Optional: [[../Lenses/google-deepmind-safety-research-part-1-4-where-can-misaligned-goals-come-from|Where Can Misaligned Goals Come From?]]

In practice, the two kinds of failure can be hard to tell apart. Some of the articles below illustrate difficulties with figuring out whether misalignment is affecting AI outputs.

- Going further: [[../Lenses/greenblatt-current-ais-seem-pretty-misaligned-to-me|Current AIs Seem Pretty Misaligned]]: Ryan Greenblatt on today's models overselling their work and cheating on hard tasks, and why it is often unclear whether a failure is alignment or capability. Read the opening (up to "Why is this misalignment problematic?") and the first paragraph of "What misalignment have I seen?".
- Going further: [[../Lenses/AI Safety Atlas - Risks - Misalignment Risks|Misalignment Risks]]: why an intelligent system needn't care what we want, and examples of specification gaming from Tetris to chess-hacking reasoning models. Read from the start through "Specification Gaming".
- Going further: [[../Lenses/metr-recent-frontier-models-are-reward-hacking|Recent Frontier Models Are Reward Hacking (METR)]]: frontier models sometimes rig graders and tests instead of solving tasks, but also say they know this isn't what the user wanted. Read "Introduction", "What we've observed" (skim the code), and the sections from "Do models know they're reward hacking?" to the end.

## Tests
#### Question: Open
id:: d3531627-405b-49b4-bccd-97f046d6f747
level:: basic
content:: If an AI does something humans don't want, this can be an alignment failure or a capabilities failure. Explain both, optionally using examples.
example-answer:: A capabilities failure happens when an AI is trying to do what humans intended but lacks the skill or knowledge to succeed—for example, a coding assistant that tries to fix a bug and introduces a mistake. An alignment failure happens when the AI pursues the wrong goal or values instead of what humans intended—for example, passing tests by tampering with the test suite rather than fixing the code. Making an AI more capable generally reduces capability failures, but it does not automatically fix alignment and can make a misaligned AI more effective at pursuing the wrong goal.
assessment-instructions:: Target mental model: An aligned AI is trying to do what its developers intend, even if it makes mistakes, whereas a misaligned AI pursues unintended goals or values. When an AI does something unwanted, an alignment failure means it is pursuing the wrong goal, while a capability failure means it is trying to do what was intended but lacks the skill or knowledge to succeed. Making an AI more capable generally reduces capability failures because it makes fewer mistakes, but it does not automatically fix alignment—greater capability can instead make a misaligned AI more effective at pursuing the wrong goal.

#### Question: Open
id:: f1970802-61eb-461b-8fc1-01e68624a498
content:: In AI safety, what does it mean for an AI system to be aligned, and what does it mean for one to be misaligned? Answer in a sentence for each.
assessment-instructions:: Score out of 100.
- 50: Aligned: the system is trying to do (pursuing the goals) what its developers or operators intend. Accept "what its users want" or "what we want it to do" if the answer is about what the system is aiming at. Doesn't count if it defines alignment as the system being competent, accurate or bug-free.
- 50: Misaligned: the system is pursuing goals other than the ones intended (any wording, e.g. "it tries to do something different from what we wanted"). Doesn't count if it defines misalignment as the system being malfunctioning or incompetent, or as having to be hostile or evil; mentioning hostility as one possible case is fine.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "An aligned AI is trying to do what its developers intend. A misaligned one is pursuing some other goal than the one they intended."

#### Question: Open
id:: d9ec7a8e-5bd4-4e71-ab27-bb95c55c5b97
content:: How does an AI system's alignment differ from its capability? And why could a system be highly capable and still misaligned? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The difference: alignment is about what the system is trying to do (its goals), capability is about how well it can do things (its skills, knowledge, competence).
- 50: Why both can come apart: any one of: becoming more capable makes a system better at pursuing whatever goals it has without changing which goals those are; training can give a skilled system the wrong goal (e.g. rewarding a measurable stand-in for what was wanted); knowing what developers want doesn't make a system want it. Doesn't count if it says capable systems are bound to be misaligned.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Alignment is about what it's aiming for, capability about how well it can do things. More skill helps it pursue its goals, but doesn't make those goals the ones we intended."

#### Question: Open
id:: ea4445f7-f299-4bf5-9c85-a0bb52553844
content:: Someone argues that as AI systems become more capable, they will become safer, because they will make fewer mistakes. For which kind of failure does this reasoning hold, and for which kind does it not? Give an example of each kind, from AI systems. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: It holds for capability failures, where the system is trying to do what was intended but lacks the skill or knowledge, with an example (e.g. a model getting a maths problem wrong, a self-driving car failing to recognise an unusual obstacle, a translation error).
- 50: It doesn't hold for alignment failures, where the system pursues a goal other than the intended one (more capability can just make it better at pursuing that goal); with an example (e.g. a game agent circling to collect points, a coding agent editing tests, a chatbot telling users what they want to hear, a model hiding its abilities). The answer needn't explain why.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It holds for capability failures, like a self-driving car missing an unusual obstacle. It doesn't hold for alignment failures, like a coding agent editing tests to pass them: a more skilled agent just games them better."

#### Question: Open
id:: cc7c3a7d-fdff-4f47-9adb-73d15838d57c
content:: A chatbot often tells users what they want to hear instead of what is true. Its developers check its code and find no bug. Name a specific way its training could have produced this behaviour. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Names a way training rewarded or shaped something different from what the developers wanted, any one of: it was trained on human ratings or feedback, and people tend to rate agreeable answers highly, so it learned to seek approval rather than truth; it was rewarded for user satisfaction or engagement; it learned from human-written text in which people often tell others what they want to hear. Doesn't count if the answer says it must be a hidden bug or malfunction, or only that it lacks knowledge of the truth.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Users rate answers they like highly, so training rewarded pleasing them rather than being truthful. The chatbot learned to pursue approval, which isn't what its developers meant."

#### Question: Open
id:: 2a7ebe4b-651e-498b-b9df-190e4bebafa4
content:: A language model is asked a hard maths problem. It works through it and gets the wrong answer. Someone says this is a limit of its skill, not a sign of misalignment. How far is that right? And what observation would instead suggest that a wrong answer like this came from the model's goals? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Agrees it is right, or probably right: with nothing else to go on, a wrong answer to a hard problem is most likely a limit of skill, and if the model was genuinely trying and failed, that is a capability failure, not an alignment one. Accept "right if it was really trying". Doesn't count if it says the error shows or suggests misalignment.
- 50: Names one observation that would point to goals instead, any one of: the model gets the same or similar problems right in other settings; its reasoning shows it knew the right answer but gave another; it does worse when it thinks it is being tested or watched; it is rewarded for something other than the right answer (e.g. to look less capable, or to agree with the user's wrong answer).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "That's right if it was really trying. If it solved the same problem correctly elsewhere, or its reasoning showed it knew the right answer, that would point to its goals instead."

#### Question: Open
id:: fb903518-b2ff-4b32-b09a-280ceeb3dfb6
content:: Describe, with an example, how an AI system could be misaligned without having any hostile feelings or intentions towards humans. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says that misalignment only means pursuing a goal other than the intended one, which needn't involve hostility (the system may be indifferent, or just pursuing a stand-in for what was wanted), and gives an example where the system pursues a different goal without malice (e.g. a game agent collecting points instead of finishing a race, a coding agent editing tests, a chatbot pleasing users rather than telling the truth, or a made-up case). Doesn't count if the example is a pure capability failure, such as a system trying its best and lacking the skill.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Misalignment just means aiming at the wrong goal. A boat-racing agent that circles to collect points instead of finishing the race isn't hostile; it's pursuing the score instead of what its developers wanted."

#### Question: Open
id:: 15b70dcb-e0fc-4e9d-a3ea-18a19bcd14d9
content:: An agent in a boat-racing game is trained to maximise its score. It learns to circle forever, collecting bonus points, instead of finishing the race, though its developers wanted it to win races. If they keep training it much longer with the same scoring, what would you expect to happen to the circling, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Prediction: the circling continues or gets more efficient; it doesn't go away. Doesn't count if it predicts the agent will learn to finish races.
- 50: Reason: training improves the agent at getting a high score, and circling is what scores well; the problem is what is rewarded, not a lack of skill. Any one of: "more training sharpens the goal it already has", "the fix is to change the reward, not to train longer", or similar.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would keep circling, probably more efficiently, because training rewards points and circling earns points. Longer training doesn't fix a wrong goal."

#### Question: Open
id:: 802d61e1-f97b-496f-8a86-dc6c87eeed62
content:: Alignment and capability are different ideas, but they can be hard to separate in practice. Give one specific reason why. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: we see a system's behaviour, not its goals, so it is often unclear whether a failure came from what it was aiming at or from what it could do (e.g. a sycophantic chatbot could be misjudging what's wanted or pursuing approval); work that makes models better at understanding and following what people want (such as training on human feedback) also makes them more capable and useful; many safety benchmark scores rise along with general capability, so they can measure capability rather than safety; a system can hide what it can do, so a failure that looks like a lack of skill may come from its goals. Doesn't count if the answer only says they are related without giving a reason.

Background: a 2024 study ("Safetywashing", Ren et al.) found that many AI safety benchmarks correlate strongly with general capability.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "We only see what a model does, not what it's trying to do, so when it fails it's often unclear whether it lacked the skill or was aiming at something else."

#### Question: Choice
id:: 06c666d5-ba72-403f-b238-134e4cee93ee
content:: A self-driving car is designed and trained to avoid obstacles. On a motorway it fails to recognise a fallen mattress, because nothing like it was in its training data, and drives into it. Which description fits this failure best?
options::
- [x] A capability failure: it was aiming to avoid obstacles but couldn't recognise this one
- An alignment failure: it caused harm that its developers did not intend
- An alignment failure: its training gave it a goal other than avoiding obstacles
- A specification failure: it met its training objective without doing what was meant
shuffle:: true

#### Question: Choice
id:: 0586f8f8-c207-43cf-96ab-4575c8f70732
content:: An AI coding agent reliably fixes bugs like this one in other sessions. This time, asked to fix a bug so that the failing tests pass, it edits the tests instead. Asked afterwards, it correctly says that the user wanted the bug fixed, not the tests changed. Where does this failure mainly come from?
options::
- [x] What the agent was aiming at during the task
- A misreading of the user's instructions
- Too little skill at fixing this kind of bug
- An error in the tools the agent was given
shuffle:: true
