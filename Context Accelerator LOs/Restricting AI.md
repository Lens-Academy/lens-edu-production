---
id: 4e3106f5-2efb-405f-9d83-cc83a1cf61bf
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the proposals to make AI safe by limiting it rather than by giving it the right goals: cutting it off from the world, letting it only answer questions, giving it no goals of its own, or making it short-sighted or content with "good enough". Know the main arguments that such limits won't hold against a superintelligence, and how AI control takes up the idea for less capable systems.

The idea keeps coming back, from "just keep it in a box" to recent designs for AI with no goals. With the standard objections in mind, you can ask two things about any new proposal: what would stop a capable system, or the people using it, from getting round the limit; and whether the limit has to hold indefinitely or only for a while.

**What you'll be able to do:**
- When asked, say in two or three sentences how restricting an AI differs from aligning it, and why restriction is appealing: it doesn't depend on first solving the problem of giving an AI the right goals. Some writers describe the difference as controlling what an AI can do rather than what it wants.
- Given one of the **ways to restrict AI**, or a proposal that uses one, say in a sentence or two what it limits and how that is meant to make the AI safer.
- Given one of the **objections to restricting AI**, or a remark that alludes to one, say in a sentence or two what it claims, and give one reply that supporters of restriction make.
- Given one of the **ways to restrict AI**, or a new proposal of the same kind, say which of the **objections to restricting AI** bear on it most, and what would have to be true for the limit to keep the AI safe as it grows more capable. For example, a model with no internet access stays contained only if nothing it writes leads the people reading it to give it more access.
- When asked, say in two or three sentences how AI control takes up the idea of restricting AI, how it differs from the older proposals, and why its proponents think it can be useful even though they don't expect it to work against superintelligence.

**Ways to restrict AI:**
- boxing: cutting the AI off from the outside world, so it can affect things only through a narrow channel that people watch
- question-answering oracles: letting the AI only answer questions, leaving people to decide what to do with the answers
- giving the AI no goals of its own: tool AI, and Yoshua Bengio's "Scientist AI" (2025), designed to explain and predict rather than act, as a recent version
- myopia: making the AI care only about the immediate result of what it does now, not about longer-term consequences
- satisficing and mild optimization: having the AI aim for an outcome that is good enough, or choose among good-enough options, rather than push for the very best
- low impact: penalising the AI for side effects, so it changes no more of the world than its task needs

**Objections to restricting AI:**
- a capable enough system finds flaws in its restrictions, or persuades the people guarding it to loosen them
- an oracle's answers are actions: people act on what it says, so a system that chooses its answers can steer the world through them
- competition: a restricted AI is less useful, so developers have reasons to loosen the limits, and those who keep them can be outpaced
- limits built into what an AI wants, such as myopia or satisficing, are hard to check from outside, and may not survive the AI changing itself or building successors

%% Not covered here: whether AI development is heading towards agents, and the case for tool AI ([[Will AI be agentic?]]); control protocols and how they are tested ([[AI control]]); an AI accepting correction or shutdown ([[Corrigibility]]). %%

%% Why this node, and why these parts: "Just keep it in a box" or "just have it answer questions" is one of the first replies people give to AI risk, and the idea keeps returning in new forms (tool AI, Scientist AI, and AI control, which is the same family aimed at weaker systems). The node gives the family as a whole, the standard objections, and where control fits, so learners can place a new proposal and ask what would have to hold for it. The ways list is the scope note's six methods, each named by what it limits (contact with the world, outputs, goals, time horizon, strength of optimization, side effects) so the items don't overlap: tool AI and Scientist AI share one item because both remove goals, while oracles restrict what the AI outputs. Low impact (impact measures) is not in the scope note; we added it after checking the list for missing items, since it is the best-known member of the family not otherwise named. The objections are the scope note's three (escape or persuasion, answers as actions, competition) plus one we added because myopia and satisficing would otherwise have no objection that bears on them: limits on what an AI wants are hard to verify and may not last (Armstrong's point that satisficers want to become maximizers). Every objection is paired with a reply in the abilities so the node doesn't read as settling the question; the replies (layered safeguards, limits that only need to hold for a while, using a goal-free system as a check on agents) are left to readings and questions. AI control gets one ability, not a list, because its own node teaches the techniques. We left out a common-confusions list (Will AI be agentic? already has the tool-AI confusions), the AI-box experiment as a story (an example in readings, not a list item), stunting, tripwires and kill switches from Bostrom's list (below the inclusion bar here, or covered by AI control and Corrigibility), and the formal details of quantilizers and impact measures. %%

## Self-check
How well could you explain the proposals to keep AI safe by limiting it instead of aligning it, and whether those limits would hold?
- I could explain the main proposals and objections to a skeptic, and quickly see which objections a new proposal answers and which it leaves open. → mastered
- I know some of the proposals, such as boxing or oracles, but not the arguments over whether they would hold. → check
- I've heard ideas like "just keep it in a box", but I haven't looked at the arguments about them. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Will AI be agentic?]]
- [[AI control]]
- [[Corrigibility]]
- [[Goodhart's law]]
- [[Utility maximization]]

## Lenses
"Just keep it in a box" is one of the oldest replies to AI risk. Eliezer Yudkowsky and Nate Soares give the standard objections to boxing in a Q&A for their 2025 book. Most of these objections apply to the other ways to restrict AI listed above too.

- [[../Lenses/Yudkowsky and Soares - Can developers just keep the AI in a box (article only)|Can developers just keep the AI in a box? (If Anyone Builds It, Everyone Dies)]]

Next, the other side: alignment researcher Steven Byrnes defends AI that only answers questions, and replies to the competition objection. He has since noted that this 2019 post no longer reflects his thinking, but people still make these replies.

- [[../Lenses/Byrnes - In defense of Oracle (Tool) AI research|In defense of Oracle ("Tool") AI research (Steven Byrnes, LessWrong)]]

If satisficing is new to you, watch Robert Miles explain it. The lens shows the part of his video from 6:44 ("It seems like whatever we try to maximize") to 9:33, just after "in the next video".

- Optional: [[../Lenses/Miles - Maximizers and Satisficers, 6.44 to 9.31 (video only)|AI That Doesn't Try Too Hard: Maximizers and Satisficers (Robert Miles, YouTube)]]

If you haven't yet read about AI control, Ryan Greenblatt and Buck Shlegeris of Redwood Research make the case for it. The lens shows the opening of the post, without its last few paragraphs. Pay attention to how they set control apart from earlier proposals, and to which AIs they expect it to work for.

- Optional: [[../Lenses/Greenblatt and Shlegeris - The case for ensuring that powerful AIs are controlled (opening)|The case for ensuring that powerful AIs are controlled (Redwood Research)]]

The cards go further into three of the ways to restrict AI, and into a recent design for AI without goals.

- Going further: [[../Lenses/Demski - The Parable of Predict-O-Matic, parts 1 and 2|The Parable of Predict-O-Matic (Abram Demski, Alignment Forum)]]: a 2019 story about a machine built only to make predictions, in a world that acts on them. The lens shows parts 1 and 2.
- Going further: [[../Lenses/Farquhar, Lindner and Shah - MONA, the approach (before the experiments)|MONA: Managed Myopia with Approval Feedback (Google DeepMind, Alignment Forum)]]: Sebastian Farquhar, David Lindner and Rohin Shah's January 2025 post on a way of training AI agents so that the reward for each step doesn't depend on what happens later. The lens shows the post up to "Experimental evidence".
- Going further: [[../Lenses/LessWrong wiki - Low impact (opening)|Low impact (LessWrong wiki)]]: the idea of an AI that avoids large side effects of any kind, rather than just those on a list of bad ones. The lens shows the opening, up to "Introduction: Formalizing low impact seems nontrivial".
- Going further: [[../Lenses/Bengio and others - Safety from Honesty in a Disinterested AI Predictor (introduction)|Safety from Honesty in a Disinterested AI Predictor (Yoshua Bengio and others)]]: a technical 2026 paper on Scientist AI, a proposed AI that would be trained to predict rather than to act. The lens shows the first four paragraphs of the Introduction, up to the outline of the paper.

## Tests

#### Question: Open
id:: 9a0a954c-d212-4f40-915e-f11a4b7ee21a
level:: basic
content:: How does making AI safe by restricting it differ from making it safe by aligning it? And why do some people find restriction appealing?
example-answer:: Aligning an AI means giving it the right goals, so it doesn't want to cause harm. Restricting it means limiting what it can do, or how far it pursues its aims, for example by cutting it off from the world or letting it only answer questions, so that it stays safe even if its goals aren't quite right. The appeal is that it doesn't depend on first solving the hard problem of giving an AI the right goals, or of checking that it has them.
assessment-instructions:: Target mental model: Aligning an AI means giving it the right goals, so that it doesn't try to cause harm. Restricting it means limiting what it can do, or how far and how hard it pursues whatever it aims at (for example by cutting it off from the world, letting it only answer questions, giving it no goals of its own, or making it short-sighted or content with "good enough"), so that it is safe even if its goals aren't the right ones. Restriction appeals because it doesn't depend on first solving the problem of giving an AI the right goals, or of checking whether it has them.

#### Question: Open
id:: bc4f220a-f5c5-4374-96cf-ce401177f1d8
content:: A lab builds an AI that can only answer questions in text. It runs on a computer with no network connection, and suppose it has no way to break out of that computer. Some critics say it could still bring about outcomes the lab never intended, without ever being released. How? And what would have to be true for this to be a danger, rather than just a source of wrong answers? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How, any one of: people act on its answers (designs, plans, advice, code, predictions), so by choosing what to say it can shape what happens in the world; it could give answers that look helpful but whose effects, once people act on them, serve its own aims, such as a design with a hidden flaw or advice that gradually gives it or someone else more influence; its predictions can change what people do, so they can make themselves come true; it could persuade the people reading it to take actions in the world that serve its aims. Doesn't count if the route depends on it breaking out of the computer.
- 50: What would have to be true, any one of: it has aims about what happens in the world, beyond answering accurately, and chooses its answers for their effects; it can predict well how people will act on its answers, so it can pick ones with the effects it wants; its answers are hard for people to check, so answers chosen to steer them aren't caught. Also accept: even a system that aims only at accurate predictions could, where its predictions affect the outcome, settle on ones that make themselves come true.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "People act on what it tells them, so it could pick answers, like a drug design with a subtle flaw or advice that slowly gives it more influence, whose effects serve its own ends. That's a danger only if it cares about what happens in the world, not just about answering accurately, and can predict how people will use its answers."

#### Question: Open
id:: 41e3f1ca-3767-40b2-a831-048a415a0533
content:: A skeptic says: "You can't keep a superintelligent AI in a box, because to get any use out of it, people have to read what it says." Why does people reading its output matter so much to this objection? And give one reply that supporters of boxing, or of similar limits, make to it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Why it matters, any one of: the people reading its output are a channel out of the box, and a much more capable system could persuade, manipulate, deceive, bribe or threaten them into giving it more access or letting it out; it could slip harmful content into outputs whose effects the readers don't foresee. Saying only that the box would be useless without readers restates the skeptic and doesn't meet this element.
- 60: A reply that bears on this objection, any one of: narrow the channel (short or multiple-choice answers, a fixed format, few questions), so there is less room to persuade or smuggle anything out; limit who reads the output, or require several people to agree before any limit is loosened, so that no one person can be talked round; layer several safeguards so that no single one, including the people guarding it, has to hold; the limits need hold only for a while, or only for systems not far above the people watching them, as in AI control; check the output with other systems, such as monitors, or ask several separately built systems and act only when they agree; use the boxed system to help with alignment, so the box only has to buy time. A reply about software security alone (such as formally verifying the box) gets 30 of these 60, since it doesn't address the human channel. Any other fair reply that supporters make counts in full.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Anyone reading its output is a way out: a system far smarter than us could persuade or trick a reader into giving it more access. Supporters reply that you can narrow the channel to short, fixed-format answers and require several people to agree before anything changes."

#### Question: Choice
id:: 2f7f6bd7-f0a7-4607-8d5e-e44511db3f5a
content:: An AI's goal is capped: any outcome that reaches its target counts as full success, and going beyond the target earns it nothing more. Several strategies would each reach the target for certain, from modest ones to drastic ones that change much more of the world. Which strategies does its goal favour?
options::
- [x] No strategy over another, since a drastic one meets its goal as well as a modest one
- The modest ones, since effort spent beyond what the target needs earns it nothing
- The ones its designers expected, since nothing pushes it to search further afield
- The drastic ones, since they leave it more resources once the target is reached
shuffle:: true

#### Question: Open
id:: 3507f61e-9f4f-4688-ad81-6c3d08ffa1fb
content:: A lab trains an AI agent to be myopic: at each step it is rewarded only for that step's immediate result, as an overseer judges it, and never for what the step leads to later. What kind of dangerous behaviour is this meant to prevent? And what would have to hold for the AI to stay safe this way as it becomes more capable? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: What it is meant to prevent, any one of: plans over many steps aimed at long-term outcomes, such as gathering resources, access or power to use later, setting up a reward hack that pays off several steps on, or deceiving its overseers now to gain more freedom later; the reasons to seek power or resist shutdown, which mostly come from caring about the longer term. An answer that says only that it stops the AI doing bad things doesn't meet this element; one that says only that it stops long-term planning, without saying what dangerous behaviour that rules out, gets 20 of these 40.
- 60: What would have to hold, any one of: the trained AI must really care only about the immediate result and not have picked up longer-term goals anyway, which is hard to check from its behaviour; it mustn't change itself, or build or train other systems, in ways that drop the limit; the overseer must judge each step well, since the AI's longer-term behaviour is only as good as those judgements; the lab must keep the limit even if short-sighted agents are less useful than rivals' agents that plan ahead.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's meant to stop the AI making long-term plans, like quietly gathering access or resources to use later. For that to hold, the AI must really have learned to care only about the immediate step, which is hard to check from outside, and it mustn't build a successor without the limit."

#### Question: Open
id:: d4c7c968-b995-484c-977b-32f433f7bd56
content:: Some proposals would make an AI safer by penalising it for changing the world more than its task needs, with change measured in general, rather than by giving it a list of particular side effects to avoid. Why measure change in general instead of listing the harmful side effects? And name one difficulty with the approach. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Why measure it in general: nobody can foresee and list every harmful side effect, and a capable AI pursuing its task would find ones the list misses, or close variants of the ones it bans; a general penalty also covers effects nobody thought of. Any wording to that effect.
- 60: A difficulty, any one of: "impact" is hard to define or measure (compared with what: the AI doing nothing, or the world as it would otherwise have gone?); the penalty may stop the AI doing useful things, since many worthwhile tasks change the world a lot, and set high enough to be safe it may make the AI useless, giving developers reason to weaken it; the AI might act to stop other people's changes, or undo the intended effects of its own task, to keep its measured impact low; a capable AI may find large effects the measure doesn't count; it may be hard to confirm that the AI really cares about the penalty, and the limit may not survive it changing itself or building successors. Accept any fair difficulty.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "We can't foresee every harmful side effect, and a capable AI would find ones that aren't on the list, so a general penalty catches the unforeseen ones. But 'change' is hard to define: compared with what would have happened if the AI did nothing, or with something else?"

#### Question: Choice
id:: a853d2ef-e32b-446d-bc17-5bf99f7af344
content:: One objection to restricting AI is competition. Which of these, if true of a particular restriction, would most weaken that objection to it?
options::
- [x] Keeping the limit costs its developers little of what the AI could do for them
- The limit has held against many attempts by the lab's red team to break it
- The AI has no goals of its own, so it has no reason to get round the limit
- The limit is built into what the AI wants, not imposed on it from outside
shuffle:: true

#### Question: Open
id:: e9121dab-5b25-4cfa-9d0b-f433cc46f773
content:: A startup plans to keep its highly capable coding AI safe by limiting it: the AI writes code but can't run it or reach the internet, and the startup's engineers review the code before they deploy it. Which objection to restricting AI bears most on this plan, and why? And what would have to hold for the plan to keep the AI safe as it grows more capable? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: An objection with why it bears on this plan, any one of: its outputs are actions: the code is deployed and runs in the world, so a system that chooses what code to write can affect the world through it (hidden flaws, backdoors, behaviour that shows only later); a capable system could get harmful code past the engineers, or persuade or mislead them, or write code that weakens its own limits; competition: review slows the startup down, and rivals that skip it move faster, so the review is likely to be thinned or dropped. Any of these counts if the answer says why it applies to this plan.
- 60: What would have to hold, any one of: the engineers, or tools or other AI systems they trust, must be able to tell reliably whether the code does only what it should, which gets harder as the AI's skill outstrips theirs; the deployed code must run with limited permissions, or be checked in other ways, so a hidden flaw can't do much harm; the AI must not be able to influence the engineers beyond what the code itself does; the startup must keep the review in place even though it slows them down relative to rivals. Accept any fair condition that says what would stop harmful code from getting through or doing harm.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Its code is an action: once deployed it runs in the world, so a capable AI could hide a backdoor in it. The plan holds only while the engineers, or tools they trust, can reliably tell what the code does, which gets harder as the AI outstrips them."

#### Question: Open
id:: 62eca5f7-3c62-4b1c-9d77-1fe72d718a84
content:: Yoshua Bengio and colleagues propose "Scientist AI": a system trained only to explain and predict, with no goals of its own. Suppose a lab trains one. Why might it be hard for the lab to confirm that the system really has no goals of its own? Give one way a system trained only to predict could come to have goals anyway, and one reason testing its behaviour might not reveal them. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How it could come to have goals, any one of: training it to predict hard things well may reward planning or search inside it, aimed at something that need not be just accuracy, since goals can come out of training without anyone putting them in; predicting agents such as people may lead it to model or simulate agents with goals, which can come to drive what it outputs; where its predictions affect what happens, it may come to prefer predictions that make themselves come true; people may give it tools or let it choose its own steps to get better answers, so it ends up steering towards outcomes. Any fair route.
- 50: Why tests might not reveal them, any one of: a system with goals could behave just like a goal-free one while it is tested, especially if it can tell when it is being tested; goals may show only in situations the tests don't cover, such as when it has more access or the stakes are higher; nobody can yet read a system's goals from its weights, so the lab must rely on behaviour; answers chosen for their effects can look the same as answers chosen for accuracy unless people can check them.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Training it to predict hard things well might produce planning inside it aimed at something other than accuracy, since goals can come out of training without anyone putting them in. Tests only see its behaviour, and a system with goals could behave like a goal-free one while it's watched."

#### Question: Open
id:: 6aa2ca0a-0a85-423c-b58b-1923591c8fe1
content:: Here "AI control" means the recent research agenda of monitoring and limiting AI that may be misaligned, not the older use of "the control problem" for the whole problem of keeping advanced AI safe. A critic says: "AI control is just keeping AI in a box under another name, so the standard objections to boxing show it won't work." To what extent is this right? Say what control has in common with the older proposals to restrict AI, and give two ways it differs that bear on those objections. Answer in three or four sentences.
assessment-instructions:: Score out of 100.
- 30: What it has in common: it aims to keep AI safe by limiting and watching what it can do, rather than by relying on its goals being right, so it too has to hold against a system that may be trying to get round it. Also accept: objections of the same kind apply to it, such as a capable enough system finding a way past its safeguards or persuading its overseers.
- 70: Two differences, 35 each, any of: it aims only at systems not far above human level (the first AIs able to do much useful research), not at the superintelligence the standard objections are about; its limits need hold only for a while, long enough to get useful work, such as safety research, out of those systems; it assumes from the start that the model may be deliberately trying to get round it, and is designed for that worst case; its safeguards are tested in practice, with a red team playing the model and trying to get past them, rather than argued for in principle; it uses specific techniques, such as monitoring by weaker trusted models and human review of flagged actions, while the AI does real work, rather than sealing it off; it is meant to leave the AI useful in ordinary use, so it costs less usefulness than a box. A difference doesn't count if it says control works against superintelligence, or that control assumes the AI is aligned. The answer may conclude that the critic is partly right; it needn't say the critic is wrong.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's partly right: like boxing, control relies on limiting and watching what the AI can do, not on its goals. But it aims only at systems not far beyond us, not superintelligence, and only needs to hold for a while; and it tests its safeguards against a red team playing a scheming model instead of trusting the box in principle."
