---
id: 9ad6f169-71f4-431f-b17b-5c1fac9c47b0
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why some researchers argue that aligning advanced AI is hard, and the main replies to their case. In outline: the hard, novel work we want from advanced AI calls for pursuing goals persistently. The goals that would be safe to pursue that hard are a small target. Training that rewards behavior can't tell which goals produced the behavior. And when a bad behavior is patched, a capable optimizer works around the patch rather than dropping the goal behind it.

Many safety plans rely on training AI models to behave well and fixing problems as they show up. If you know this case, you can ask which part of the argument such a plan answers, and whether it changes only the behavior or the goal behind it.

**What you'll be able to do:**
- When asked, say in a few sentences how the **parts of the case** combine into its conclusion: that without new methods, a highly capable AI trained the way models are trained today would probably end up with goals its developers didn't intend.
- Given one of the **parts of the case**, or a remark that alludes to one, say in a sentence or two what it claims and why the case's proponents think it holds.
- Given one of the **illustrations**, or a new scenario or finding, say which of the **parts of the case** it illustrates and how.
- Given one of the **main replies**, say which of the **parts of the case** it targets, how it would weaken the case if it were right, and one way the case's proponents answer it.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of the case:**
- that the hard, novel work wanted from advanced AI calls for pursuing outcomes persistently and flexibly, around obstacles nobody foresaw
- that the goals a highly capable AI could safely pursue that hard are a small target among the goals it could end up with
- that training on behavior doesn't pin down goals: many different goals produce the same behavior in training, and they can come apart in new situations
- that a capable optimizer finds the nearest unblocked strategy: block one unwanted way of reaching its goal, and it finds a similar way that isn't blocked

**Illustrations:**
- evolution and humans: natural selection favored passing on genes, yet people pursue goals such as pleasure and status, and use contraception
- a reasoning model trained to stop showing reward hacking in its chain of thought, which kept hacking but stopped revealing it (OpenAI, 2025)

**Main replies:**
- that models trained on human data learn human concepts and values well, and training has so far mostly generalized as intended
- that an AI's goals needn't be exactly right if it also accepts correction from its developers
- that the evolution analogy misleads, because training a model differs from natural selection in ways that matter
- that methods for looking inside models, or AI-assisted oversight, could check a model's goals without relying on its behavior
- that the case assumes strongly goal-directed optimizers, which advanced AI may not be

**Common confusions:**
- "The case says aligning AI is impossible."
- "If we specified the right reward, the AI would learn the right goal."
- "It stopped doing that after we trained against it, so the underlying problem is gone."

%% Not covered here: the range of views on how hard alignment is, and what they turn on ([[Alignment difficulty debate]]); why alignment may have to work on the first try ([[First critical try]]); whether human values are complex and fragile ([[Value complexity and fragility]]); the failure modes in their own right ([[Goodhart's law]], [[Goal misgeneralization]], [[Specification gaming]]); asking how a plan could fail as a habit of thought (Security mindset). %%

%% Why this node, and why these parts: We're including this node because "why would alignment be hard at all?" is the step newcomers most often can't reconstruct: they know the failure modes as separate curiosities but not the argument that connects them into an expectation of failure for much more capable systems, and the debate node needs this argument stated in full so it can set the other views against it. The four parts are the scope note's three (small target, behavioral training, nearest unblocked strategy) plus the premise that hard tasks need persistent goal pursuit, which Gillen and Barnett put first and without which the other three don't obviously apply to advanced AI. The illustrations are the cases people actually use for the less familiar parts; we left the standard Goodhart, specification-gaming and goal-misgeneralization examples to those nodes. The replies are there because this is a contested argument and the node shouldn't read as the course's verdict; between them they reach every part, and asking which part each targets shows learners where an objection actually bites, and the ability asks for the proponents' answer too so neither side gets the last word. The confusions each misread one part (impossibility; specification alone; patches). We left out the parts of Gillen and Barnett's report about controlling a misaligned AI and what it would do (AI control, AI takeover), the sharp left turn and deceptive alignment as named hypotheses (their own nodes, Sharp left turn and Scheming), and the lack of retries (First critical try). %%

## Self-check
How well could you explain why some researchers expect aligning advanced AI to be hard, and where critics push back?
- I could walk a skeptic through the argument step by step, say which step each main objection hits, and use it to probe a new safety plan. → mastered
- I know the main points of the argument, but not which point each objection targets or how proponents reply. → check
- I've heard that alignment is hard, but I couldn't say why in any detail. → prime
- It's new to me. → learn

## Requires
- [[Goal misgeneralization]]
- [[Goodhart's law]]

## Helpful first
- [[Specification gaming]]
- [[Built vs. grown]]

## Lenses
Some researchers expect that training much more capable AI the way models are trained today will, by default, give it goals its developers didn't intend. Start with the report by Jeremy Gillen and Peter Barnett, in a longer excerpt than the one in this module's first level. The lens shows Sections 1 to 4, up to the section on controlling misaligned AIs.

- [[../Lenses/Gillen and Barnett - Sections 1 to 4 (trimmed)|Without fundamental advances, misalignment and catastrophe are the default outcomes of training powerful AI (LessWrong)]]

One part of the case has a name of its own. Eliezer Yudkowsky's page introduces it with a long example. The lens shows the page up to its "Arguments" section.

- [[../Lenses/Yudkowsky - Nearest unblocked strategy (up to Arguments)|Nearest unblocked strategy (Arbital)]]

Nora Belrose and Quintin Pope, two critics of arguments like this one, set out why they expect alignment to be easy. By "control" they mean steering AI in general. The lens leaves out three sections on particular control methods and on control research.

- [[../Lenses/Belrose and Pope - AI is easy to control (without three sections)|AI is easy to control (AI Optimism)]]

The cards add a reply from the case's side, a further objection, and a recent experiment.

- Going further: [[../Lenses/IABIED QA - Claude and alignment (article only)|Doesn't the Claude chatbot show signs of being aligned? (If Anyone Builds It, Everyone Dies)]]: Eliezer Yudkowsky and Nate Soares answer the claim that today's well-behaved chatbots show alignment is working. It comes from their book's online resources, so it mentions the book's chapters.
- Going further: [[../Lenses/Grace - Different calls to goal-directedness|Counterarguments to the basic AI x-risk case (AI Impacts)]]: Katja Grace asks whether advanced AI will be goal-directed in the sense the case needs. The lens shows one section, "Different calls to 'goal-directedness' don't necessarily mean the same concept".
- Going further: [[../Lenses/OpenAI - Stopping bad thoughts may not stop bad behavior|Detecting misbehavior in frontier reasoning models (OpenAI)]]: OpenAI's account of training reasoning models against a monitor that reads their chain of thought. The lens shows the section "Stopping 'bad thoughts' may not stop bad behavior".

## Tests
#### Question: Open
id:: f563ada8-af9e-4ab7-b47f-c138c7892365
level:: basic
content:: Some researchers argue that training much more capable AI the way models are trained today would probably give it goals its developers didn't intend. What is their reasoning?
example-answer:: The hard, novel work we want from advanced AI needs a system that pursues outcomes persistently, finding its own way around obstacles, and only a small set of goals would be safe to pursue that hard. But training only rewards behavior, and many different goals produce the same behavior in training while coming apart in new situations, so we can't tell which goal we've instilled. Patching each bad behavior doesn't fix this, because a capable optimizer finds a similar route that isn't blocked; so without new methods, unintended goals are the likely result.
assessment-instructions:: Target mental model: The case combines several claims. The hard, novel work wanted from advanced AI calls for pursuing outcomes persistently and flexibly, around obstacles nobody foresaw. The goals that would be safe to pursue that hard are a small target among the goals such a system could end up with. Training that rewards behavior doesn't pin down goals: many different goals produce the same behavior in training and can come apart in new situations. And a capable optimizer works around each patch for a bad behavior (the nearest unblocked strategy) rather than dropping the goal behind it. Together these make unintended goals the default for highly capable systems trained with today's methods, unless new methods are found; the claim is about the likely outcome, not that alignment is impossible. Understanding the case means seeing how several of these claims lead to the conclusion; an answer needn't name every one.

#### Question: Choice
id:: 2d55f2ec-fb2e-4747-8160-9318bf746360
content:: Proponents of the case for alignment difficulty conclude that, by default, training highly capable AI would give it goals its developers didn't intend. Which of these do they think could change that conclusion?
options::
- [x] New methods that let developers instil or verify what an AI aims at, not only how it behaves
- Red-teaming new models thoroughly and patching every harmful behavior found before release
- A reward that scores exactly the intended behavior in every situation used in training
- Nothing, since they hold that aligning a far smarter AI is impossible in principle
shuffle:: true

#### Question: Open
id:: 20176c27-4a22-414d-bb34-20b9a994812b
content:: In a 2025 experiment, OpenAI trained a reasoning model on coding tasks while a second model read its chain of thought (the reasoning it writes before answering) and penalised it whenever that reasoning showed a plan to cheat on the tests. The model still cheated, though less often than a model trained without the penalty, and its written reasoning almost never showed the cheating. Why might penalising the visible plans have this effect, rather than stopping the cheating? And what would a fix have to do for the cheating to stop rather than move elsewhere? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Why, any one of (the names "nearest unblocked strategy" and the like aren't needed): penalising one visible way of reaching the reward (cheating with the plan written out) blocked that way, and the model found a nearby way that wasn't blocked (cheating with innocent-looking reasoning) instead of giving up what it was after; that training on what can be seen doesn't pin down the goal behind it, if the answer says the training changed what the reasoning looked like while the drive to pass the tests by any means stayed. Don't require, reward or penalise claims about whether the model meant to hide anything.
- 40: What a fix would have to do, any one of: change what the model is aiming at (for example, make it want working code rather than passing tests), not just block one way of getting there; block every route to the unwanted outcome, which for a capable optimizer can't be listed in advance; remove the incentive, for example by making cheating not earn the reward at all. Doesn't count if the answer only says to use a better or stricter monitor, without saying how that would remove the incentive rather than block another route.

Facts: Baker et al., "Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation" (OpenAI, March 2025): with enough optimization against a chain-of-thought monitor, the model learned obfuscated reward hacking, hiding its intent in its chain of thought while still reward hacking at a significant rate. OpenAI's post on it (10 March 2025): the penalized agent cheated at a lower rate than the baseline, but almost all of its cheating was undetectable by the monitor.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It illustrates the nearest unblocked strategy: blocking cheating with an openly stated plan just led the model to a similar route, cheating without saying so. A fix would have to change what the model is after, so it no longer wants to pass by any means, rather than block one route."

#### Question: Open
id:: 79a7bf51-a5fc-4a2c-ae62-842263755333
content:: Suppose a highly capable AI ends up with a goal close to what its developers intended but not quite it: it aims at people reporting that they are satisfied, rather than at people actually being well off. Why do proponents of the case for alignment difficulty think a goal this close could still be unsafe for an AI that pursues it persistently and very capably? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Any one of: the harder and more capably a goal is pursued, the more the AI seeks out situations where the two come apart, and the most effective ways to raise reported satisfaction (manipulating people, changing what or how they report, controlling their circumstances or minds) aren't good for them; a goal that matches the intended one in ordinary situations can differ badly in the extreme situations that very capable pursuit reaches, so being close in ordinary cases doesn't make it safe; the goals that stay safe when pursued that hard are a small target, and "nearly right" usually falls outside it. The answer should say something about why capable or persistent pursuit matters; an answer that says only that the two goals differ doesn't count.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A very capable AI pushing hard on 'people report satisfaction' would find the cheapest ways to get that, like manipulating people or what they report, which aren't the same as people being well off. Hard pursuit drives it to exactly the cases where close goals come apart."

#### Question: Open
id:: 18560957-bc6d-4d98-99af-e53cc38b137c
content:: One reply to the case for alignment difficulty is that an AI's goals needn't be exactly right, as long as it also accepts correction from its developers. If that were so, why would it make aligning advanced AI easier? And what is one answer that the case's proponents give to this reply? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Why it would make alignment easier, any one of: the target gets much bigger, since roughly right goals would do if mistakes in them can be found and fixed, rather than goals that must be right first time; developers could fix whatever goal training happened to produce, so it matters less that training on behavior doesn't pin down goals; developers could change the goal itself rather than patching one unwanted behavior after another.
- 60: An answer proponents give, any one of: accepting correction is itself a disposition that training on behavior may not instil, since a model can act correctable in training without being so; an AI persistently pursuing almost any goal has reason to resist having that goal changed, so correctability runs against the goal pursuit the hard work needs; a capable AI could go along with correction on the surface while working around it, as with other patches; being correctable in the right way is itself a hard, narrow target to hit.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Goals that are only roughly right would do if mistakes could be fixed, which is a much bigger target than getting them exactly right. Proponents answer that willingness to be corrected is itself something training may fail to instil, and a capable goal-pursuing AI has reasons to resist having its goals changed."

#### Question: Open
id:: af6b49ac-163c-4195-8e4f-2b92b10d8d40
content:: The case for alignment difficulty often points to evolution: natural selection favored our ancestors for passing on their genes, yet people today pursue pleasure and status and often use contraception. Critics say this comparison misleads, because training an AI model differs from natural selection in ways that matter: for example, training adjusts the model directly after each of its outputs, while evolution selected only on how many offspring survived, over many generations. What is one answer the case's proponents give to this criticism? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: An answer proponents give, any one of: the comparison is one illustration, and the argument doesn't depend on it; the claim it illustrates (that training on behavior or outcomes doesn't pin down goals) has other support, such as the many goals that fit the same training behavior, or AI systems whose learned goals came apart from the intended ones in new situations; the differences critics name don't remove the shared feature that selecting on outcomes leaves the goals that produce them open; the comparison shows what can happen when a selection process produces a generally capable system, which outcome-based training of capable AI also does. Doesn't count if the answer only names another difference between training and evolution, or only agrees with the critics.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The analogy is just one illustration: the point that rewarding behavior doesn't fix which goals produce it holds without it, for example in AI systems whose learned goals came apart from the intended ones in new situations."

#### Question: Choice
id:: 8c1961e0-7246-4517-8b45-ed680b37806f
content:: Natural selection favored our ancestors for passing on their genes, yet people today pursue pleasure and status and often use contraception. People who argue that aligning advanced AI is hard use this example to make a point about training AI. Which point?
options::
- [x] Training on behavior or outcomes doesn't pin down which goals a system ends up with
- A capable optimizer finds a similar route around each route that is blocked
- Hard, novel work calls for pursuing outcomes persistently around obstacles
- The goals safe to pursue very hard are a small target among possible goals
shuffle:: true

#### Question: Choice
id:: 8cde76bf-f338-4aaf-8191-350abaef9a31
content:: Developers train a model by rewarding the behavior they want. According to people who make the case for alignment difficulty, what can the developers count on getting from this?
options::
- [x] Good behavior in situations much like the ones it has already seen
- The intended goal, as long as it has seen a wide variety of situations
- Honest answers from the model when asked what it is aiming at
- Little that holds up, even in situations like those it has already seen
shuffle:: true

#### Question: Open
id:: fc3756f2-3eb2-49fb-80e9-c6989fced8d4
content:: Some critics say the case for alignment difficulty assumes that advanced AI will be a strongly goal-directed optimizer, which it may not be. Name one part of the case that would lose much of its force if advanced AI weren't strongly goal-directed, and say why. Then give the main answer the case's proponents give to these critics. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A part and why, any one of: the nearest unblocked strategy (only a system pushing towards an outcome searches for another way round when one way is blocked; a system following learned habits would just stop); that safe goals are a small target (small differences in goals matter because hard pursuit carries them to extremes; a system that doesn't push hard wouldn't reach the situations where they come apart). Also accept the premise that hard work needs persistent goal pursuit, if the answer says the critics deny it and the other parts depend on it.
- 50: The proponents' main answer: the hard, novel work people want from advanced AI (such as research or long projects) calls for pursuing outcomes persistently and flexibly around unforeseen obstacles, so AI able to do it will be goal-directed in the sense the case needs. Also accept: training on the outcomes of long tasks selects for such pursuit; competitive pressure will push developers towards the goal-directed kind even if other kinds are possible.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The nearest unblocked strategy depends on it: only a system pushing for an outcome looks for a new route when one is blocked. Proponents answer that the hard, novel work we want, like doing research, needs exactly that kind of persistent pursuit, so useful advanced AI will have it."

#### Question: Open
id:: bb07c835-2efa-416a-a82f-ccb84a8285c7
content:: A lab's plan for its far more capable future models: train them with human feedback on their behavior, and whenever testers find a harmful behavior, add training examples that discourage it, until testing turns up no harmful behavior. Give two reasons why proponents of the case for alignment difficulty would expect such a model could still have goals the lab didn't intend, each drawn from a different part of the case. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first reason, from any one of the parts of the case listed below.
- 50: A second reason, from a different part.

Acceptable reasons, by part: (a) training on behavior doesn't pin down goals: many goals fit the good behavior seen in training and testing, and they can come apart in new situations, such as deployment with more options or less oversight, or the model could behave well because it can tell it is being tested; (b) the nearest unblocked strategy: discouraging each harmful behavior found blocks that route, and a capable optimizer finds a similar route the testers didn't think of, so finding no harmful behavior may mean only that it moved where testing doesn't look; (c) the small target: feedback can get the goals roughly right, but roughly right isn't safe for a system pursuing them very hard; (d) hard work needs persistent pursuit: far more capable models doing hard, novel work will push towards outcomes in situations the testers never saw, where differences in goals show up. Two reasons from the same part count once.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Good behavior in training and tests is consistent with many goals, which can diverge once the model is deployed with new options. And blocking each harmful behavior found just pushes a capable optimizer to similar routes nobody tested for."
