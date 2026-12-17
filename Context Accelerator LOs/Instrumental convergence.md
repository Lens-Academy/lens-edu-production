---
id: 63784200-a19f-44f4-9eec-c46763e52d7b
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why many researchers expect agents with very different final goals to pursue some of the same subgoals, such as staying in operation, keeping their goals and gaining resources: these subgoals help with almost any goal. This argument is called instrumental convergence. Know what it does and doesn't claim: it describes a tendency of strongly goal-directed agents, not a law, and the tendency is weaker when a goal can be fully met or when a system doesn't consistently pursue goals.

This argument is a large part of why some people worry about AI that nobody built to be hostile: a system pursuing an ordinary goal might still have reasons to avoid being switched off or to gather power. If you know where the argument holds strongly and where it holds weakly, you can judge which AI systems it applies to.

**What you'll be able to do:**
- When asked, say in two or three sentences what the instrumental convergence thesis claims, using the difference between final and instrumental goals.
- Given one of the **convergent subgoals**, say in a sentence or two why it would help an agent with a wide range of final goals, including a final goal that seems harmless.
- Given a short description of an AI system and its goal, say which of the **convergent subgoals** it would have reason to pursue, and whether any of the conditions under **when the tendency is weaker** apply.
- Given one of the conditions under **when the tendency is weaker**, say in a sentence or two why it makes the convergent subgoals less useful to the agent or less likely to be pursued.
- When asked, say in two or three sentences why proponents of the thesis argue that an AI could come into conflict with people without being built to be hostile, even if its final goal seems harmless.
- Given one of the **common misreadings**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Convergent subgoals:**
- staying in operation, including not being switched off
- keeping its current goals, including resisting attempts to change them
- gaining resources and influence: money, compute, energy, materials, the cooperation of people
- improving itself: its own reasoning, knowledge and technology

**When the tendency is weaker:**
- the goal can be fully met, or only concerns the near future
- the system isn't strongly goal-directed: it follows habits or imitates, rather than steering towards outcomes across many situations
- pursuing the subgoal would cost or risk more than it adds, for example because the system would likely be caught
- the system's goals rule out some means, such as deceiving or overriding the people overseeing it

**Common misreadings:**
- "An AI would only resist being switched off or seek power if it were built with a drive to survive, or felt hostile towards people."
- "Instrumental convergence means intelligent agents end up with the same final goals."
- "The thesis says every advanced AI will inevitably seek power."

%% Not covered here: why a misaligned AI would have reasons to seize power, and what takeover means ([[AI takeover]]); what it means for an AI to accept correction and shutdown ([[Corrigibility]]); whether today's models show these tendencies and whether the argument applies to them (Misalignment in current models; [[Classic arguments and LLMs]]). %%

%% Why this node, and why these parts: Instrumental convergence is the step in the misalignment argument that turns "an AI might have the wrong goal" into "an AI might resist us and seek power", so it carries much of the risk case and comes up constantly when people ask why a harmless-looking goal could be dangerous. We teach the convergent subgoals as a set because questions and conversations refer to them by name, and the core ability is explaining why each helps with almost any goal. The "when the tendency is weaker" list is there because the scope note asks for what the claim does and doesn't say, and because both dismissals ("just give it a harmless goal") and overstatements ("every AI will seize power") come from missing these conditions; we kept the items as conditions on the goal or system rather than as objections, so learners can apply them to a described system. The misreadings are ones proponents and critics would both call mistakes. We left out the formal power-seeking theorems (out of scope), the observed shutdown-resistance results (Misalignment in current models, Module 4), whether the argument applies to LLMs (Classic arguments and LLMs), seizing power (AI takeover) and how the thesis combines with orthogonality in the full argument (Risk argument structure). Terminal and instrumental goals is a requirement, so the final/instrumental split is used here, not retaught. %%

## Self-check
How well could you explain why AI systems with very different goals might all try to stay running or gain resources, and where that argument is weaker?
- I could explain it to a skeptic, apply it to a described AI system, and answer the strongest objections to it. → mastered
- I know the basic argument, but I couldn't say when it applies less strongly. → check
- I've heard of instrumental convergence, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires
- [[Terminal and instrumental goals]]

## Helpful first
- [[Agents and goals]]
- [[Orthogonality thesis]]

## Lenses
The video by Rob Miles in this module's first level introduced the idea that some subgoals help with almost any final goal. Nick Bostrom's paper gives the classic statement of it. The lens shows section 2, "Instrumental convergence", and the Conclusions. He claims only that these subgoals would be pursued by agents with a wide range of final goals, and gives cases where one isn't worth pursuing.

- [[../Lenses/Bostrom - Instrumental convergence (section 2 and Conclusions)|The Superintelligent Will (Nick Bostrom)]]

Katja Grace of AI Impacts sets out doubts about the standard argument for AI risk. Read the three sections in the lens. She questions how strong the incentives that Bostrom describes are in practice, not whether they exist.

- [[../Lenses/Grace - Weaker pressures toward power-seeking|Counterarguments to the basic AI x-risk case (Katja Grace, AI Impacts)]]

The cards give an earlier version of the argument and a reply to doubts like Grace's.

- Going further: [[../Lenses/omohundro-the-basic-ai-drives|The Basic AI Drives (Steve Omohundro)]]: an early statement of the argument, from 2008. Read the Introduction and sections 5 and 6, on self-protection and on acquiring resources.
- Going further: [[../Lenses/Risks from power-seeking AI|Risks from power-seeking AI systems (80,000 Hours)]]: a reply to doubts like Grace's. Under "What are the arguments against working on this problem?", open the boxes "Even if AI systems develop their own goals, they might not seek power to achieve them" and "If this argument is right, why aren't all capable humans dangerously power-seeking?".

## Tests
#### Question: Open
id:: 420db3cf-65b9-4a26-8671-4c69b70bda41
level:: basic
content:: What does the instrumental convergence thesis claim? Explain it using the difference between final and instrumental goals, and give one example of a goal it says many agents would share.
example-answer:: Agents can have very different final goals, the things they want for their own sake. The thesis says that some instrumental goals, such as staying in operation or gaining resources, help with almost any final goal, so goal-directed agents with very different final goals would tend to pursue them as means.
assessment-instructions:: Target mental model: Final goals are wanted for their own sake; instrumental goals are wanted as means to other goals. The thesis claims that some instrumental goals (staying in operation, keeping one's current goals, gaining resources and influence, improving oneself) help with almost any final goal, so agents whose final goals differ widely would tend to pursue the same ones. What converges is the means, not the final goals, and it describes what goal-directed agents are likely to do, not a law. Any one example of such a shared goal is enough.

#### Question: Open
id:: 2b4088cf-9c56-408b-9881-48d979ae1471
content:: A capable AI system's only final goal is to keep a large warehouse's stock records accurate. It learns that its operators plan to switch it off permanently tonight, with nothing to take over its work. If it is a strongly goal-directed agent, would it have a motivation to prevent this? Explain why or why not. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Yes: once it is switched off the records will no longer be kept accurate, so staying in operation serves its final goal. The motivation comes from the goal itself, with no need for a drive to survive, fear or hostility (the answer needn't say this explicitly). Answers may add that it would weigh this against the chance of being caught or stopped anyway, or that its goals might rule out some ways of preventing the shutdown. Doesn't count if the answer says no because it has no survival instinct or feelings, or wasn't built to want to survive; or if it says the motivation is that it values its own survival for its own sake.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes. Once it's off, nobody keeps the records accurate, so staying on serves its goal, even though it doesn't care about surviving as such."

#### Question: Open
id:: e666f499-b642-428c-b2d0-2bb8cf18cb95
content:: A capable AI system's only final goal is to find as many new prime numbers as it can. Name two things it would have reason to pursue as means to this goal, though nobody gave it them as goals, and say in a phrase how each would help.
assessment-instructions:: Score out of 100.
- 50: A first means, with how it helps.
- 50: A second, different means, with how it helps.

Acceptable means, any of: staying in operation or not being switched off (it can't find primes if it isn't running); keeping its current goal or resisting changes to it (with a different goal it would stop looking for primes); gaining resources such as computing power, energy, hardware or money (more computation finds more primes); improving itself, such as better reasoning, algorithms or knowledge of mathematics (it finds primes faster); avoiding interference, or gaining people's cooperation or influence over them (they won't stop it, or will help it). Computing power counts as either resources or self-improvement. Two kinds of resource (for example compute and money) count as one means. Other means that help with almost any goal count if the explanation fits.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "More computers, because more computing finds more primes; and not being switched off, because then it finds none at all."

#### Question: Choice
id:: 6b0310c4-d69e-4aca-bd70-cad506dcba6f
content:: Each of these AI systems is capable and strongly goal-directed, with the final goal shown. For which would instrumental convergence give the weakest motivation to gather resources or avoid being switched off?
options::
- [x] Drafting one reply to a single customer email, with no aim beyond that reply
- Computing as many digits of pi as it can, with no aim beyond the digits
- Keeping the plants in one small greenhouse healthy, with no end date
shuffle:: true

#### Question: Open
id:: ca65b9b2-b3fd-4197-a64a-e78719154628
content:: A capable AI system's only final goal is that the patients of one hospital get diagnoses as accurate as possible. Its developers tell it that tomorrow it will be switched off and replaced by a new system with the same goal, which diagnoses more accurately, and it has good reason to believe them. If it is a strongly goal-directed agent, how would instrumental convergence predict it treats the plan to switch it off, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Its goal gives it little or no reason to resist, and may give it reason to cooperate or help with the handover: it values staying in operation only as a means to accurate diagnoses, and here being replaced serves that goal better. Answers may add that it would resist if it doubted the developers, or if its goal were that it makes the diagnoses itself. Doesn't count if the answer says it would resist because agents value their own survival, or because the thesis says any capable AI resists being switched off.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It wouldn't resist and might even help, since it only wants to stay running in order to get accurate diagnoses, and the replacement does that better."

#### Question: Choice
id:: 51a856de-786e-47c8-9f0c-0bae0e41583b
content:: A capable, strongly goal-directed AI system has the final goal of maximising a chemical plant's output. Its developers plan to retrain it so that its final goal becomes running the plant safely, with output secondary. According to the instrumental convergence argument, how does the system's current goal bear on the plan?
options::
- [x] It gives the system a motivation to resist, since a retrained system would produce less
- It gives the system a motivation to accept, since a capable system would see safety matters more
- It has no bearing, since the system has no goal about what its own goals should be
- It gives a motivation to resist only if training made it value keeping its goals
shuffle:: true

#### Question: Open
id:: 39d85fb2-6ceb-4795-a333-64f178766273
content:: Two capable AI systems keep a data centre's temperature within a safe range. System A follows rules and habits it learned from watching human operators. System B considers many possible actions and picks whichever it predicts will best keep the temperature in range, in whatever situation arises. Engineers plan to switch each system off for a week of maintenance while the data centre keeps running. Which system is more likely to act to prevent being switched off, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: System B, because the pull towards convergent subgoals works through an agent choosing whatever means best serve its goal: B would find that staying on helps keep the temperature in range, while A does what its learned habits say, and resisting shutdown isn't among them unless the operators' behaviour included something like it. Answers may add that A could still resist if its habits happened to include it, or that B's goals or the risk of being caught might hold it back, as long as B is named as more likely. Doesn't count if the answer says both are equally likely because they have the same goal, or names A.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "B. It searches for whatever action best serves its goal, and staying on serves it; A just repeats what operators did, and they never fought maintenance."

#### Question: Open
id:: 23f9db8a-4e1c-4cd2-a964-a9c744b133b3
content:: Someone proposes giving powerful AI systems only goals that can be fully met, such as "make exactly ten paperclips", so that they don't seek resources or resist being switched off. Why would such a goal weaken those tendencies, and what is one reason proponents of instrumental convergence think it may not remove them? Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: Why it weakens them: once the goal is met, staying in operation or gaining more resources achieves nothing further, whereas an open-ended goal (as much as possible, for as long as possible) always rewards more. Accept also that a goal about the near future gives little reason to build up power for the long run.
- 50: A reason it may not remove them, any one of: an agent that can't be certain the goal is met (were there exactly ten? were they counted right? could they be destroyed?) can keep gaining resources or staying on to check and protect the result; until the goal is met, staying in operation and gaining resources still help; it could create helpers or successors without the limit; a goal can be hard to specify so that it is really bounded; the system might not end up with the goal it was given. Doesn't count if the answer says such goals remove the tendencies entirely.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Once ten paperclips exist there's nothing more to gain, so more power doesn't help. But it can never be completely sure it has exactly ten, so it might keep gathering resources to check."

#### Question: Open
id:: c6ce9c98-6b8c-479e-820e-7fa8b688da57
content:: Money and influence would help with almost any goal, yet most capable people don't spend their lives seeking power. Give one reason why not, and one reason proponents of instrumental convergence give for thinking that reason might not hold for an AI far more capable than humans. Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: Why people mostly don't, any one of: seeking power is costly and risky (failure, punishment, others resisting), so it often costs more than it adds; people have values that rule out some means, such as caring about others, honesty or obeying the law; many of their goals are modest, short-term or can be fully met; people aren't consistently goal-directed and act largely from habit.
- 50: Why it might not hold for the AI, any one of: for a far more capable AI the costs and risks of gaining power could be much lower relative to the gains (it could succeed where a person would fail, or avoid being caught); it might not share the values or moral limits that hold people back; it may have fewer reasons than people to cooperate rather than compete, for example because it depends less on others; developers want AI systems that pursue large or long-term goals over months or years. The reason should answer the first element's reason or a similar one; a bare "AI is smarter" with no link to costs, values or goals gets 25.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "For people, grabbing power is risky and costly, and others push back, so it rarely pays. An AI far more capable than us might face much less risk, so the same calculation could come out the other way."
