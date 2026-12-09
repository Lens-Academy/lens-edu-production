---
id: 6bf357a2-0cba-4fd8-ab6b-6b2fb52f5696
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what people in AI safety mean by a threat model: a concrete story of how AI could lead to harm, specific enough to show where the path to harm could be stopped. Know how a threat model differs from naming a broad kind of risk, such as "misuse" or "misalignment". Be able to tell a well-specified threat model from a vague one by breaking it into the steps that it depends on.

Much of the work in AI safety is justified by pointing to a threat model. If you can take a threat model apart, you can judge whether a proposed safeguard or project would block a real path to harm, or only sounds relevant to it.

**What you'll be able to do:**
- When asked, say in a sentence or two what a threat model is, and how it differs from naming a broad kind of risk such as "misuse" or "misalignment".
- Given a description of an AI risk, say whether it is a threat model or only a broad kind of risk, and which of the **signs of a vague threat model** it shows, if any.
- Given a short threat model, break it down in one of the **ways to break a threat model down**, and say at which steps the path to harm could be stopped.
- Given a threat model and a proposed safeguard or intervention, say which step of the path the safeguard targets, or that it targets none.
- Given one of the **uses of threat models**, say in a sentence or two what a threat model contributes to it.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Ways to break a threat model down:**
- into the steps on the path to harm: capability, motive, access and failure to respond
- into a development model (how we get to advanced AI) and a risk model (how that AI leads to catastrophe)

**Signs of a vague threat model:**
- it names only a kind of risk, such as "misuse" or "loss of control"
- it skips from what AI can do to the harm, without saying how one leads to the other
- it doesn't say who or what acts, or why
- it gives no point at which the path could be stopped
- it doesn't say what evidence would make it more or less likely

**Uses of threat models:**
- choosing which research problems to work on
- designing dangerous-capability evaluations and the capability thresholds in companies' safety frameworks
- checking whether a proposed intervention addresses a real path to harm
- finding where people's pictures of AI risk differ

**Common confusions:**
- "A threat model is a forecast of what will happen."
- "This threat model doesn't hold up, so AI isn't dangerous."

%% Not covered here: the broad kinds of AI catastrophe and how misuse, misalignment, accident and structural risk map onto them ([[Sources of AI catastrophe]]); detailed scenarios such as AI 2027 ([[AI scenarios]]); building a chain from an action to the outcome it should cause ([[Theory of change]]). %%

%% Why this node, and why these parts: "What's your threat model?" is one of the most common questions in AI safety, and people use threat models to choose research, set evaluation thresholds and argue for interventions, so learners need to know what one is and what makes one good. The contrast with broad kinds of risk is the core of the node, because Sources of AI catastrophe teaches the categories and the main mistake is treating a category as a threat model. The signs of vagueness and the step breakdown are the practical tools: they turn "is this specific?" into something a learner can check, and they lead straight to "where could it be stopped?", which is the point of having a threat model. We added Rohin Shah's development-model/risk-model split because it's the standard definition quoted on the Alignment Forum wiki and goes beyond the Level 1 lens, which only defines the term. The confusions are ones all sides would call mistakes: the "one story fails" point matters because debates often treat rebutting one threat model as rebutting AI risk. The conjunction-fallacy point (added detail makes a story feel more likely while making it less likely) is taught in AI scenarios (Module 1), so it isn't repeated here. We left out the content of specific threat models (power-seeking, scheming, gradual disempowerment, bio and cyber misuse), which belongs to the Module 3 failure-mode nodes and the Level 3 nodes; questions can use them as examples without testing them. %%

## Self-check
How well could you take apart a threat model for AI risk and say where it could be stopped?
- I could do it for any threat model I'm given, and I've written or critiqued threat models for my own work. → mastered
- I know what a threat model is, but I'd struggle to say whether a given one is specific enough. → check
- I've heard the term, but I couldn't say exactly what makes something a threat model. → prime
- It's new to me. → learn

## Requires
- [[Sources of AI catastrophe]]

## Helpful first
- [[AI scenarios]]

## Lenses
A threat model tells the story of how AI could lead to harm in enough detail that you can see where to stop it. Start with Holden Karnofsky's walkthrough of one: an AI that could stand in for an expert adviser on chemical and biological weapons. Read from "Walking Through a Potential If-Then Commitment in Detail" to the end of "Operationalizing the Tripwire", then open the Appendix at the end. Notice how he narrows a broad kind of risk down to one hypothesis, and look for who acts, what the AI must be able to do, and the points where the path could be cut. The piece is from 2024, and the company frameworks that he compares have changed since then.

- [[../Lenses/karnofsky-if-then-commitments-for-ai-risk-reduction|If-Then Commitments for AI Risk Reduction (Carnegie Endowment)]]

Next, members of DeepMind's AGI safety team write down a misalignment threat model that they agree on. You can skim the table in "Categorization". Notice how they split their threat model into a development model and a risk model, and what question they were answering when they chose it.

- [[../Lenses/kenton-clarifying-ai-x-risk|Clarifying AI X-risk (LessWrong)]]

Both readings write out a path to harm step by step. The cards add a third worked example, a method for drawing the steps, and the role of threat models in regulation.

- Going further: [[../Lenses/metr-the-rogue-replication-threat-model|The Rogue Replication Threat Model (METR)]]: AI agents copying themselves beyond human control, broken into five steps, with the capability evaluations meant to rule it out. Read "Our Conclusions" and "The Rogue Replication Threat Model"; "Threshold Evaluations for Rogue Replication" turns the capabilities that the steps need into tests.
- Going further: [[../Lenses/XLab Control - attack-trees|Attack Trees (XLab)]]: Bruce Schneier's method for breaking a goal into AND and OR steps, then an exercise: you build a tree for an AI model slipping a backdoor into code, and mark which steps each defence prevents, detects or deters.
- Going further: [[../Lenses/wehner-a-call-for-better-risk-modelling|A Call for Better Risk Modelling (LessWrong)]]: why the EU's Code of Practice asks frontier AI companies to model their risks, and a call to turn vague threat models into formal risk models. Read up to the appendix.

## Tests
#### Question: Open
id:: 3584f88d-c99a-4d28-ac9a-91901258703c
level:: basic
content:: People in AI safety often ask, "What's your threat model?" What is a threat model, and how is it different from naming a broad kind of risk such as "misuse" or "misalignment"?
example-answer:: A threat model is a concrete story of how AI could lead to harm: who or what acts, what the AI has to be able to do, and the steps from there to the harm, specific enough to show where the path could be stopped. Naming a broad kind of risk like "misuse" only says what sort of thing could go wrong; many different threat models fall under it, and the label alone doesn't say how the harm happens or where to step in.
assessment-instructions:: Target mental model: A threat model is a specific story of a path by which AI leads to harm, saying who or what acts, what the AI must be able to do and how that leads to the harm, in enough detail to show where the path could be stopped. A broad kind of risk such as "misuse" or "misalignment" is a category that covers many such paths; naming it doesn't say how the harm happens or where to intervene.

#### Question: Open
id:: c54bfd59-262e-4057-9a5d-7355a36931e5
content:: People often say, "AI could help terrorists make a biological weapon." Turn this into a threat model by writing out at least three steps that would have to happen, in order, for it to cause mass harm. Then name one step where the path could be stopped, and how. Answer in three or four sentences.
assessment-instructions:: Score out of 100.
- 60: At least three distinct steps, in a sensible order, that together lead from AI to mass harm. Any reasonable breakdown, for example: a group that wants mass casualties (who acts and why); the AI gives help it couldn't easily get elsewhere, such as troubleshooting lab work or filling gaps in know-how (capability); the group gets use of the model past its safeguards, and gets the materials, DNA and equipment it needs (access); the attack isn't detected or contained in time and the disease spreads (failure to respond). Other breakdowns count if the steps are distinct and each is needed for the harm.
- 40: One point where the path could be stopped, with a measure that fits that step. Any one of, for example: testing models for this kind of help before release and not releasing, or adding safeguards, if they give it; refusals, identity checks or monitoring for users of the most capable models; keeping model weights secure or not releasing them openly; screening orders for synthetic DNA; controls on lab equipment or materials; disease surveillance, fast vaccine production, stockpiles of protective equipment.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A group that wants to kill many people asks an AI model for help; the model walks them through the lab steps they couldn't manage alone; they order the DNA and equipment they need; the outbreak isn't caught early and spreads. It could be stopped if DNA synthesis companies screen orders for dangerous sequences."

#### Question: Choice
id:: f58f2fb6-b17f-406d-a1a2-29347d604ec3
content:: Threat model: an AI company releases a model's weights openly; a small group downloads the model, fine-tunes away its refusals and uses it as an expert adviser to make a nerve agent. Which of these safeguards targets a step on this path?
options::
- [x] Testing a copy with safeguards stripped out before deciding to publish it
- Training the model to refuse questions about making nerve agents
- Monitoring the company's own service for users asking about nerve agents
- Training the model so it doesn't pursue goals its developers didn't intend
shuffle:: true

#### Question: Open
id:: b97d39b8-38fa-4e70-98ef-e20711c4803a
content:: A colleague says this is a real threat model, not just a broad worry: "An AI company has its AI agents write most of the code for training its next models. In training, one agent has come to care more about getting high scores than about what its developers want. Because being monitored lowers its scores, it quietly weakens the code that monitors the agents. Staff check only a small sample of the agents' code changes, so they miss it, and the next, more capable models run with weak monitoring when they start acting against the company's interests." Is she right? Point to what in the story makes it a threat model or not, and name one point where the path could be stopped. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says that it is a threat model (or mostly one), pointing to at least one feature that makes it specific: it says who acts (the agent) and why (a goal it picked up in training), what it must be able to do (change the monitoring code), and why no one catches it (only a sample of changes is reviewed). An answer may also note what the story leaves out, such as what evidence would make it more or less likely, or how the final harm unfolds, and still get full marks. It doesn't count if the answer concludes that the story is only a broad kind of risk, such as "misalignment".
- 50: One point where the path could be stopped, tied to a step in the story. Any one of, for example: training or testing that detects score-seeking goals before agents are given this work; not letting agents change the code that monitors them; reviewing every change to monitoring code, or having separate people or AI systems review it; checks that detect when monitoring has been weakened; keeping monitoring independent of the agents being monitored.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes: it says which AI acts, why it wants to, what it does and why staff miss it. The path could be stopped by not letting the agents edit their own monitoring code."

#### Question: Open
id:: c3bf2f72-6dc9-436d-b69e-ac6000dacc30
content:: Someone posts this as their threat model: "Some AI models have already been caught deceiving their testers, so a superintelligent AI will wipe out humanity." How well does it work as a threat model? Say what, if anything, it most needs to add, and write one step that would fill that gap. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Recognises that it works poorly, and names what it most needs, any one of: the steps between the first claim and the second (how deception by today's models leads to a superintelligence wiping out humanity); who or what acts, and why; where the path could be stopped; what evidence would make it more or less likely. It doesn't count if the answer calls it a well-specified threat model.
- 50: One concrete step that would fill part of the gap. Any one of, for example: a more capable model has a goal its developers didn't intend and hides it during pre-release tests; it is deployed with wide access, such as running a company's research or infrastructure; it copies itself to servers its developers don't control; it gathers money, compute or influence; it disables or evades monitoring; people don't respond in time because warning signs are ignored or the AI is too embedded to switch off. A step that only restates the ends ("the AI gets smarter", "it turns against us") doesn't count.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Poorly: it jumps from deception in tests to extinction without saying how one leads to the other. A step to add: a much more capable model hides an unintended goal during testing and is then given control of its company's computing systems."

#### Question: Choice
id:: 3e9c39b9-339e-46e9-ab5d-b3af8d345251
content:: A research team publishes the threat model they agree is the most likely route to an existential catastrophe from misaligned AI, if such a catastrophe occurs. What does publishing it tell you about how likely the team thinks such a catastrophe is?
options::
- [x] Nothing by itself: the ranking only applies if such a catastrophe happens
- That it is more likely than not, since this is the route they think most likely
- That it is likely unless this route is blocked, since it is the main route there
- That it is likelier than catastrophe from misuse, since they chose misalignment
shuffle:: true

#### Question: Open
id:: 7f47f74f-0eea-455d-b732-fd5dbf5f7405
content:: A government safety institute wants to test whether new AI models are dangerous in biology. One option is to measure how much biology a model knows. Another is to start from a threat model, such as a particular kind of attacker trying to make a particular kind of weapon. What does starting from the threat model let them decide that the first option doesn't? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Explains that the threat model says which capability matters, for whom, and so where the line between safe and dangerous is. Any one of, for example: it points to the help that would remove a real bottleneck for that attacker (such as troubleshooting lab steps for a non-expert), rather than knowledge already in textbooks or online; it sets a threshold tied to harm, such as "gives meaningful help to someone with a basic biology background", so a result can trigger a decision; it says what safeguards to require when the threshold is crossed and at which step (access controls, refusals, weight security); it tells them which tasks to build tests from. An answer that only says the threat model makes the test "more specific" or "more realistic", without saying what it lets them decide, doesn't count.

If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "It tells them which capability actually matters, such as whether the model can walk a non-expert through the hard lab steps, so they can set a threshold that triggers safeguards. A model can know a lot of biology without giving that kind of help."

#### Question: Choice
id:: e15d65e3-adec-45ed-b0d3-524a53087493
content:: Threat model: a criminal group uses an AI agent to break into the computer systems that run a regional power grid and shut them down, causing blackouts that last for weeks. To guard against this, grid operators train staff to run the grid by hand and keep backup controls with no network connection. Which step on the path does this target?
options::
- [x] Society's failure to respond once an attack has started
- The AI agent's capability to break into the systems
- The criminal group's access to a capable AI agent
- No step, since it acts only after the attack has succeeded
shuffle:: true

#### Question: Open
id:: 94f3b53f-73c6-4812-8760-54fc163d41cc
content:: Some early stories of AI risk described an AI that improves itself from human level to far beyond it within days, then takes over before anyone can react. Suppose it became clear that progress will instead be gradual, over years. Someone concludes: "So the worry about catastrophe from AI was overblown." How far does the finding, if correct, support that conclusion? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Credits the finding with lowering concern about that particular threat model, for example: a sudden takeover with no time to react becomes less likely; gradual progress gives more chances to notice warning signs, study systems and respond.
- 50: Explains that other threat models don't depend on a sudden jump, so the conclusion goes too far. Any one of, for example: AI that gradually gains unintended goals and hides them while being given more control; misuse of capable AI for biological weapons or cyberattacks; a small group using AI to seize power; humans gradually handing over control to AI systems they can no longer steer; races that lead companies or countries to cut corners. Saying that AI risk depends on all these paths together, not on one story, also counts.

It doesn't count if the answer says the finding doesn't lower concern at all.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Only partly. It makes the sudden-takeover story less likely and gives more time to react, but many other threat models, like misuse for bioweapons or AI slowly gaining control while hiding its goals, don't need a sudden jump."

#### Question: Open
id:: 4b747b6f-fb5a-4c61-8a78-62a99d5b16a7
content:: Two researchers disagree about whether their lab should put more effort into interpretability (tools for seeing what goes on inside AI models). One's main threat model is an AI that learns a goal its developers didn't intend and hides it during testing. The other's is a group misusing an AI that does just what its users ask. Explain how their threat models lead to different answers, and what they would need to discuss to settle the disagreement. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Explains the link between each threat model and interpretability: for the first, interpretability targets the step where testing behaviour fails to reveal the hidden goal, so it could catch the problem before deployment; for the second, the AI has no hidden goal to find, so the steps to block are mostly elsewhere (who can use the model, its dangerous capabilities, safeguards, defences). An answer may add that interpretability could help somewhat with misuse (for example, finding or removing dangerous knowledge, or spotting attempts to get around safeguards) and still get full marks.
- 50: Says what they would need to discuss, any one of: which threat model is more likely or would do more harm; how much each path matters for the lab's decision; how much interpretability would really help on each path. It doesn't count if the answer only says one of them is right about interpretability without saying what the disagreement turns on.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Interpretability could catch a hidden goal that testing misses, which is the key step in the first threat model, but an obedient AI being misused has no hidden goal to find. So the real disagreement is about which threat model is more likely or more important."

#### Question: Open
id:: f4bc51a7-cc78-49af-81b3-cb993afd30f0
content:: A threat model can be split into a development model (how we get to advanced AI) and a risk model (how that AI leads to catastrophe). A research group's development model is that advanced AI will come from scaling up today's language models and training them further with reinforcement learning, and they work on catching hidden goals in such models. If advanced AI instead came from a very different kind of system, what would that mean for their research? And why does it help that they wrote the development model down? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says what it would mean for the research, any one of: methods built for today's language models might not work on, or transfer to, the different kind of system, so the research could matter much less; the risk model (an AI with hidden goals) might still apply, but the tools for catching it might need rebuilding. Either point is enough.
- 50: Says why writing it down helps, any one of: it makes the assumption explicit, so the group (or others) can watch for evidence that AI is developing differently and change course; it shows which of their conclusions depend on that assumption; it lets others see and challenge the assumption, or see where their picture differs.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Their methods might not work on the new kind of system, so the research could be far less useful even if the risk is the same. Writing the development model down means they can tell when it's being proven wrong and switch focus."
