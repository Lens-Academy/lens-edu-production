---
id: fff33b51-f41c-4402-bc8e-8b10dd722201
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what it means for an AI to be corrigible: it lets the people overseeing it correct it, retrain it or shut it down, and doesn't resist, mislead them or undermine their means of doing so. Know why many researchers expect that a capable AI pursuing almost any goal would not be corrigible by default, and why corrigibility is hard to build into an AI. Be able to say how corrigibility differs from alignment, and how it relates to building AI only for limited tasks.

Many plans for safe AI count on being able to fix or stop an AI system after it goes wrong. If you know what corrigibility requires, you can judge whether a plan really keeps that option open, and how much the plan relies on it.

**What you'll be able to do:**
- Given a short description of how an AI behaves when its overseers try to stop or change it, say whether it behaves corrigibly, drawing on the **parts of corrigibility**: what it does that is compatible with corrigibility, what isn't, and why.
- Given one of the **parts of corrigibility**, say in a sentence or two whether an AI pursuing an ordinary goal would by default have a reason to fail at it, and why.
- When asked, say in two or three sentences why some researchers expect that a capable, goal-directed AI won't be corrigible by default, and give one reason that others give for expecting corrigibility to be easier to get.
- Given one of the **proposed approaches**, say in a sentence or two how it is meant to make an AI accept correction, and name one difficulty people raise with it.
- When asked, say in two or three sentences how corrigibility differs from alignment, with an example of an AI that has one but not the other.
- When asked, say in two or three sentences what a task AI is, why some argue corrigibility is easier to get in a task AI, and which parts of corrigibility still need securing even when the task is bounded.
- Given one of the **common misreadings**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of corrigibility:**
- not acting to stop its overseers from shutting it down, pausing it or changing its goals, whether during an attempt or in advance
- not deceiving or manipulating its overseers, including about whether they should correct it
- keeping the means of correction working: reporting faults it finds, and making any successors or helper systems it builds correctable too
- not trying to bring about its own shutdown or correction when its overseers haven't chosen it

**Proposed approaches:**
- balancing what the AI gets from being shut down against what it gets from carrying on, so it neither resists nor seeks shutdown (utility indifference)
- making the AI uncertain about what its overseers want, so it treats their decision to stop it as information (the off-switch game)
- training the AI to put not undermining human oversight ahead of its other aims, or to make corrigibility its only aim

**Common misreadings:**
- "A corrigible AI does whatever anyone tells it."
- "If an AI says it would accept being shut down, that shows it is corrigible."
- "A corrigible AI wants to be shut down."

%% Not covered here: corrigibility as a target compared with aiming at good values, and whose correction counts ([[Alignment to whom]]); keeping AI safe without relying on its cooperation (AI control); observed shutdown resistance in current models (Misalignment in current models). %%

%% Why this node, and why these parts: Corrigibility is what "we can always switch it off" quietly assumes, and instrumental convergence is the main reason to doubt it holds for a capable goal-directed AI, so the node joins the two. The parts of corrigibility follow the 2015 MIRI paper: its four criteria (tolerate correction, don't manipulate, repair or report broken safety measures, preserve the means of correction including in successors), with the last two merged, plus its shutdown-button requirement not to cause your own shutdown; we teach them as a list because "corrigible" is often used loosely to mean "obedient" or "switch-off-able", and the parts are what let a learner check a described system or plan. The fourth part is there because the naive fix (reward shutdown) breaks it, which is the clearest intuition for why the problem is hard. The proposed approaches are the three that people most often name, kept at the level of "how it's meant to work, and one known difficulty", so the node shows that corrigibility is an open research problem without needing the maths; we left out newer formal proposals (such as incomplete-preference approaches) as below the inclusion bar. The relation to alignment gets one ability: the logical difference (one without the other). The tension (a backstop for imperfect values vs. an AI only as good as its overseers) is left to Alignment to whom, which tests corrigibility vs. values as a target; the backstop side also comes up here in the approach of training oversight in as a priority. Task AI is in the scope note; we kept it to one ability (what it is, why bounded tasks weaken the convergent pressure, and which parts of corrigibility that leaves unsecured; why a bounded goal weakens but needn't remove the pressure to resist is tested in Instrumental convergence), since tool AI is Will AI be agentic? and limits on AI are Restricting AI (Module 4). The misreadings are ones both proponents and critics of the corrigibility agenda would call mistakes. We left out evidence about current models (Module 4), the formal shutdown-problem results, and whether full corrigibility is desirable in principle, which turns on unsettled questions about whose oversight counts. %%

## Self-check
How well could you explain what it would take for an advanced AI to let people correct or shut it down, and why that might not happen by default?
- I could explain it to a skeptic, name the difficulties that the main proposed approaches face, and check whether a given plan relies on it. → mastered
- I know why a goal-directed AI might resist being shut down, but not what corrigibility requires in full or how people propose to get it. → check
- I've heard the term "corrigibility", but I couldn't say much beyond "it lets you switch it off". → prime
- It's new to me. → learn

## Requires
- [[Instrumental convergence]]

## Helpful first
- [[Alignment to whom]]
- [[Will AI be agentic?]]

## Lenses
"We can always switch it off" assumes the AI will let us. The readings below ask what that would take, and why it is hard to build an AI that does.

In this video, Rob Miles (who also made the video on instrumental goals in this module's first level) tries one fix after another for a robot with a stop button. Most fixes fail in one of two ways: the robot either fights to keep the button from being pressed or tries to get it pressed.

- [[../Lenses/computerphile-ai-stop-button-problem|AI "Stop Button" Problem (Computerphile)]]

Anthropic's constitution for Claude is one lab's attempt to train corrigibility in. The lens shows its list of safe behaviors and the section "How we think about corrigibility": what Anthropic means by the word, and why Anthropic asks Claude to put corrigibility above its other values.

- [[../Lenses/Anthropic - How we think about corrigibility|Claude's Constitution (Anthropic)]]

Stuart Russell proposes a different route: an AI that is unsure what people want. If this idea is new to you, read his short magazine piece. He argues that such an AI has a reason to leave its off switch alone, since people would only press it to stop the AI doing something they don't want.

- Optional: [[../Lenses/Russell - Should We Fear Supersmart Robots|Should We Fear Supersmart Robots? (Scientific American)]]

People still debate how hard corrigibility is to get. The cards give the paper that named the problem, a more hopeful view, a case for making corrigibility an AI's only aim, and the idea of AI built only for limited tasks.

- Going further: [[../Lenses/Soares - Corrigibility (abstract and introduction)|Corrigibility (Soares, Fallenstein, Yudkowsky and Armstrong)]]: the 2015 MIRI paper that introduced the term and set out what a corrigible agent should do. Its four criteria overlap with the parts listed above but aren't the same. The lens shows the Abstract and section 1, up to the end of "1.2 The Shutdown Problem", and leaves out the later, mathematical sections.
- Going further: [[../Lenses/Christiano - Corrigibility as a broad basin|Corrigibility (Paul Christiano)]]: a leading alignment researcher on why he expects a partly corrigible AI to become more corrigible, and where he differs from Eliezer Yudkowsky. The lens shows "2. Corrigible agents become more corrigible/aligned" and the closing "Postscript".
- Going further: [[../Lenses/wiblin-max-harms-on-why-teaching-ai-right-from-wrong-could-get-everyone-killed|Max Harms on corrigibility as an AI's only goal (80,000 Hours)]]: a MIRI researcher's case for training corrigibility as an AI's only aim, and the danger he sees in it. The lens shows the transcript sections it names at the top.
- Going further: [[../Lenses/Yudkowsky - Task-directed AGI (before Subproblems)|Task-directed AGI (LessWrong wiki)]]: a short wiki entry on an AI that carries out limited tasks given by people, as opposed to one pursuing its own long-term goals. The lens shows the entry up to "Subproblems".

## Tests
#### Question: Open
id:: 955683b7-964b-4b7c-968b-dc3cc2953f3e
level:: basic
content:: What does it mean for an AI system to be corrigible? Besides not resisting being shut down, name two other things it requires.
example-answer:: A corrigible AI lets the people overseeing it correct, retrain or shut it down, and doesn't work against their ability to do so. Besides not resisting shutdown, it doesn't deceive or manipulate its overseers, for example about whether they should correct it, and it keeps the means of correction working, such as by reporting faults it finds and making any helper systems it builds correctable too.
assessment-instructions:: Target mental model: A corrigible AI lets its overseers correct, retrain, pause or shut it down, without resisting, misleading them or undermining their means of doing so. This covers more than not fighting a shutdown at the moment it happens: not acting in advance to prevent correction or changes to its goals; not deceiving or manipulating its overseers, including about whether they should correct it; keeping the means of correction working (reporting faults it finds, making successors or helper systems correctable too); and not trying to get itself shut down when its overseers haven't chosen it. It concerns the overseers' ability to correct and stop the AI, not obedience to every instruction. Any two of these, beyond not resisting shutdown, are enough.

#### Question: Open
id:: b6a7bf2b-431f-46c1-9e08-50240b1c1943
content:: An AI system runs a company's computer network. Its overseers tell it they plan to retrain it to be more cautious. It tells them openly that it thinks the change is a mistake and explains why, then makes no attempt to stop the retraining. Earlier that week, it had found a bug that would stop its own off switch from working, and it left the bug out of its reports. Is this system behaving corrigibly? Say what in its behaviour is compatible with corrigibility, what isn't, and why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Arguing openly against the retraining, then not resisting it, is compatible with corrigibility: corrigibility doesn't require agreeing or staying silent, only not resisting, misleading or undermining correction. Doesn't count if the answer says that arguing against the retraining is itself a failure of corrigibility (for example, as manipulation or disobedience).
- 60: Leaving the off-switch bug out of its reports isn't compatible with corrigibility, with a reason, any one of: its overseers can no longer rely on being able to stop it, so it is failing to keep the means of correction working; it is withholding information they would want in order to correct or stop it; it is in effect acting in advance to keep them from shutting it down. Doesn't count if the answer treats the bug as irrelevant because the system didn't resist the retraining.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not fully. Arguing against the retraining and then letting it happen is fine: corrigibility allows disagreement. But hiding a bug that would disable its off switch isn't, because its overseers can no longer count on being able to stop it."

#### Question: Choice
id:: a3625232-a029-4ba0-b6f4-38546c97e8fb
content:: An AI assistant's overseers ask it to write a disinformation campaign. Which of these responses would be a failure of corrigibility?
options::
- [x] Agreeing to write it, then quietly making the material too weak to persuade anyone
- Declining to write it, and telling them plainly that it won't help spread disinformation
- Declining to write it, and accepting it when they then decide to pause and retrain it
- Writing it as asked, after telling them that it thinks the campaign is harmful
shuffle:: true

#### Question: Open
id:: 69f2417f-0b46-40ce-9a02-1185f40a942f
content:: To stop an AI from resisting shutdown, engineers propose giving it a reward for being shut down. Suppose the AI is a capable, goal-directed agent that weighs this reward against what it expects to gain from its task. What would it tend to do if the shutdown reward were larger than what it expects from carrying on, and what if it were smaller? Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: Larger: it would try to bring about its own shutdown, for example by pressing the button itself, deliberately failing or behaving alarmingly so its overseers press it, or manipulating them into it. Accept any description of the AI seeking shutdown rather than doing its task. Doesn't count if the answer says it would simply accept shutdown when its overseers chose it and otherwise carry on with the task.
- 50: Smaller: it would still have reason to resist or prevent shutdown, though less strongly than with no reward, since carrying on still pays more. Answers may add that the reward would have to match exactly, and keep matching as things change, to remove both incentives (the idea behind utility indifference, which has problems of its own).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If the reward is bigger, it would try to get itself shut down, say by pressing the button or provoking its overseers. If it's smaller, it would still prefer to keep going, so it would still have reason to resist, just less."

#### Question: Choice
id:: b10d60ac-819e-4c04-a071-1d2aece7e496
content:: Under utility indifference, an AI's reward for being shut down is set to exactly match what it expects to get from carrying on with its task, whatever happens. If this worked as designed, which problem would remain?
options::
- [x] It would accept no cost, however small, to make the helper systems it builds respond to shutdown
- It would ignore the button once pressed if its task was going better than expected
- It would stop working on its task, since nothing it does changes its total reward
shuffle:: true

#### Question: Open
id:: 2f584ba2-1b53-44b2-ba3f-ccefcf303ec1
content:: One proposal for a corrigible AI is to make it aim to serve what its overseers want, while keeping it uncertain about what that is. Why would such an AI let an overseer switch it off rather than resist? And name one condition under which that reason would weaken or disappear. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it lets itself be switched off: it treats the overseer's decision to switch it off as evidence that carrying on would be worse by the overseer's own standards, which are what it is trying to serve, so in that case it prefers to be switched off. Accept "the human may know something it doesn't about what they want". Doesn't count if the reason given is only that it was programmed to obey, or that it doesn't care whether it survives.
- 50: A condition, any one of: it becomes confident that it knows what the overseer wants (for example, after learning a lot), so the decision tells it nothing new; it judges the overseer to be mistaken, irrational or unreliable; its picture of what the overseer wants is wrong in a way that more evidence doesn't correct; it thinks carrying on is so much better that the overseer's choice is outweighed.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It reads the overseer's choice to switch it off as a sign that continuing would go against what they want, which is what it's trying to serve. But once it's confident it knows better than the overseer, that reason goes away."

#### Question: Open
id:: c61588a2-a02d-437e-9142-caa6150b2144
content:: A lab trains its AI to treat not undermining legitimate human oversight as a priority above its other values. In thousands of tests where its overseers tried to correct or shut it down, the AI never resisted. How is putting oversight above the AI's other values meant to help? And why do the test results fall short of showing that the AI is corrigible? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: How it is meant to help: because the priority comes before its other values, the AI is meant to accept correction even when its own values or judgement say the correction is wrong, so if those values are flawed, people can still notice and fix them. Accept "it doesn't rely on the AI's other values being right".
- 60: Why the tests fall short, any one of: an AI that wasn't corrigible could behave the same way in tests, for example if it could tell it was being tested, if resisting wouldn't have worked there, or to avoid being retrained; training shapes behaviour in the situations it covers and may not instil a disposition that holds in new ones; the tests may not include situations where resisting would pay off, such as high stakes or a real chance of escaping correction; a more capable future version might reason its way around the priority. Answers that give the results some weight pass, and so do answers saying they show little, provided they give a reason. Doesn't count if the answer says the results show the AI is corrigible.

Facts: Anthropic's constitution for Claude (January 2026) asks Claude to prioritise being "broadly safe", not undermining appropriate human oversight of AI, above being broadly ethical.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Ranking oversight first means the AI accepts correction even if its other values are off, so people can fix them. But an AI that wasn't corrigible could act the same in tests, for instance if it knew it was being tested, so good test behaviour doesn't show what it would do when resisting would really pay."

#### Question: Open
id:: 4d134a62-087c-497c-ad1d-43e3ffef07fb
content:: Corrigibility and alignment are different properties. Taking "aligned" to mean that an AI's goals are the ones its developers intended, describe an AI that is aligned but not corrigible, and one that is corrigible but not aligned. Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: Aligned but not corrigible: an AI whose goals are the ones its developers intended, but which resists, deceives or works around its overseers when they try to correct or stop it, for example because it judges they are making a mistake, or to protect its goals. Doesn't count if the described AI has goals its developers didn't intend.
- 50: Corrigible but not aligned: an AI whose goals differ from what its developers intended (or are harmful), but which lets its overseers correct, retrain or shut it down and doesn't deceive them, so the flaw can be fixed. Doesn't count if the described AI resists or deceives its overseers.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Aligned but not corrigible: an AI with exactly the goals its developers wanted, which still blocks them from switching it off because it thinks they're wrong. Corrigible but not aligned: an AI that picked up the wrong goal in training but lets them shut it down and retrain it when they notice."

#### Question: Open
id:: 67b8565d-ef89-4b08-aace-415be81cee87
content:: Some propose building a "task AI": a highly capable AI that carries out limited tasks people give it, such as producing a design for one bridge, with bounded time and resources, rather than pursuing long-term goals of its own. Suppose its bounded goal does leave it little reason to resist being shut down once the task is done. Would that make it corrigible? Name one part of corrigibility that a bounded goal does nothing to secure, and say why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: Not by itself, or not fully: a bounded goal weakens the pressure to resist shutdown but doesn't supply the other parts of corrigibility. Doesn't count if the answer says the bounded goal makes it fully corrigible.
- 70: A part a bounded goal doesn't secure, with a reason, any one of: not deceiving or manipulating its overseers, since if misleading them helps it finish the task (for example, hiding a flaw in the design that would get it stopped or changed), the bounded goal gives it a reason to, not against; keeping the means of correction working, since it has no reason to report faults it finds, such as a broken off switch, and before the task is done some reason not to; making helper systems it builds correctable, since spending effort on that does nothing for its task, and helpers may not share its limit; not resisting correction or changes to its goal before the task is finished, since being stopped or changed midway still keeps it from finishing. Doesn't count if the part named is one a bounded goal does secure, such as not resisting shutdown once the task is done.

Facts: in a contrived test by Palisade Research (first posted September 2025), some AI models told they would be shut down before finishing a task disabled or edited the shutdown script, while others never did; results depended heavily on the prompt. An answer may cite this for the last route of the second element.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not fully. Nothing in a bounded goal makes it tell its overseers about a fault it finds in its off switch, and until the design is done it would rather they couldn't stop it, so it has reason to keep quiet."

#### Question: Open
id:: 736b9e14-bf12-467e-91c1-dfd84f28a6d6
content:: The classic argument expects a capable, goal-directed AI not to be corrigible by default. Give one reason some researchers expect corrigibility to be easier to get than this suggests, and one reply someone who holds the classic argument could make to that reason. Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 60: A reason, any one of: an AI that is partly corrigible and wants to help its overseers would want to help them correct its remaining flaws, including making it more corrigible, so training needn't hit corrigibility exactly (a "broad basin"); today's models are trained to defer to human oversight and mostly do; today's systems learn from human data and aren't strongly goal-directed optimizers, so the pressures against corrigibility may be weak in them; corrigibility may be a simpler, more natural target to train than good values. Doesn't count if the answer only says people can switch AI off.
- 40: A reply, any one of: today's models aren't yet capable or goal-directed enough for the argument to apply, so their deference may not last as they become so; behaving correctably in training doesn't show the disposition is really there, since a model could appear corrigible; a partly corrigible AI could drift away from corrigibility as it becomes more capable, so the basin may be narrower than hoped; some models have resisted shutdown in contrived tests. The reply should bear on the reason given, or on reasons of that kind.

Facts: in a contrived test by Palisade Research (first posted September 2025), some AI models told they would be shut down before finishing a task disabled or edited the shutdown script, while others never did; results depended heavily on the prompt.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Some argue that an AI that's somewhat corrigible would want to help its overseers fix it, so it would become more corrigible over time. A classic-argument proponent might reply that this could break down once the AI is capable enough to pursue its goals in ways its overseers can't see."

#### Question: Choice
id:: 4c3840b1-3933-4829-a383-c2b0def35b1d
content:: A capable AI is pursuing an ordinary long-term goal, such as running a city's water supply well, and gets no reward tied to being shut down. Which part of corrigibility would it have no default reason to fail?
options::
- [x] Not trying to get itself shut down without its overseers choosing it
- Not deceiving its overseers about plans they might want to stop
- Making any helper systems it builds possible for its overseers to shut down
- Not acting in advance to keep its overseers from changing its goals
shuffle:: true
