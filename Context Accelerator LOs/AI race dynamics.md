---
id: 832f8406-e37d-4535-b782-9b6505578cb9
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how competition between AI companies, and between countries, can push each of them to move faster and cut corners on safety, even when all of them would rather be careful. Know what the alignment tax is: the cost of developing AI safely. Know the simple game theory that people use to explain racing and to argue about how hard it is to escape a race. See racing as one case of a wider pattern, sometimes called Moloch, in which competition produces outcomes nobody wants.

Much of AI strategy depends on whether a race is under way and how hard it is to get out of one. Once you understand how races work, you can better judge plans that rely on one actor slowing down alone, or on safety being adopted just because it's wise.

**What you'll be able to do:**
- Given one of the **ways competition can cut into safety**, or a news story that shows one, say in a sentence or two how competitive pressure produces it.
- Given a safety practice, say which of the **forms of alignment tax** it carries, and why a lower tax makes the practice more likely to survive competition.
- Given one of the **game-theory ideas**, say in a sentence or two what it is and how it applies to a race between AI developers or between countries.
- Given a description of a race, say which of the **game-theory ideas** fits it best and what would have to change for the actors to slow down.
- Given one of the **arguments about escaping the race**, or a remark that alludes to one, say what it claims and give one consideration on the other side.
- Given one of the ideas in **the wider pattern**, or a remark that alludes to it, say in a sentence or two what it claims and how an AI race is a case of it.

**Ways competition can cut into safety:**
- shorter safety testing before release
- releasing or deploying earlier than planned
- less spending on safety research relative to capabilities
- weakening or reinterpreting safety commitments when rivals don't match them
- governments easing rules to keep their own companies ahead

**Forms of alignment tax:**
- slower development
- extra cost in compute, money or staff
- a less capable or less useful product
- delayed or withheld releases

**Game-theory ideas:**
- the prisoner's dilemma
- arms races
- races to the bottom
- winner-takes-all prizes and first-mover advantage
- coordination games (the stag hunt), where each would slow down if sure the others would

**Arguments about escaping the race:**
- that slowing down alone just hands the lead to a less careful rival
- that safety-focused developers need to stay at the frontier to shape how others behave (a "race to the top")
- that talk of a race can make racing self-fulfilling
- that because a catastrophe would hurt the winner too, the situation is closer to a coordination game than a prisoner's dilemma

**The wider pattern:**
- multipolar traps, where competition among many actors produces outcomes none of them want ("Moloch")
- selection pressure: the argument that competition favours the people, firms and AI systems that trade away safety or human control for advantage

%% Not covered here: why companies and governments build AI at all ([[Why AI gets built]]); proposals to pause and the arguments over them ([[Pause debate]]); whether slowing down would hand the lead to China ([[China and slowing down]]). %%

%% Why this node, and why these parts: We're including this node because racing is the main reason many people expect safety to lose out even when everyone involved sees the risk, and it underlies the pause and China debates that require it. The list of ways competition cuts into safety makes the pressure concrete rather than abstract. The alignment tax is in because it turns "safety is costly" into something a learner can reason with: lowering the tax is one of the main ways people hope to make safety survive a race. The game theory is in because "it's a prisoner's dilemma" is the standard explanation, and learners should be able to say when that fits and when a coordination game fits better, which is where the hope of escaping the race comes from. The arguments about escaping the race are in because whether one actor can usefully slow down is the strategic question the dynamics feed into; we kept them to the race itself and left pausing to Pause debate. Moloch and selection pressure are lines, as the scope note asks, so learners recognise the wider frame when it comes up. We left out the motives for building AI (Why AI gets built), the state of the US–China competition (Module 5), and the full gradual-disempowerment story (Gradual disempowerment). %%

## Self-check
How well could you explain why AI developers or countries might race even when they all see the danger?
- I could explain it with the game theory, say what it would take for them to slow down, and argue both sides of whether that's possible. → mastered
- I know the basic idea of a race to the bottom, but not the game theory or the arguments about escaping it. → check
- I've heard people talk about an AI race, but I couldn't say why it happens. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Why AI gets built]]
- [[Unipolar vs. multipolar]]

## Lenses
Many people building frontier AI say they would rather be careful. This node asks why competition can push them to move faster anyway, and what it would take to get out of the race. From the Atlas section, read "Race Dynamics" and "Collective Action Problems". Notice how one company's shortcut changes what its rivals do, and why promises to stay careful are hard to make credible.

- [[../Lenses/AI Safety Atlas - Risks - Risk Amplifiers|Risk Amplifiers (AI Safety Atlas)]]

If the alignment tax (the cost of developing AI safely) is new to you, read Paul Christiano's talk from where he introduces the term until he turns to his own work on reducing it. He separates two ways of dealing with the tax: look for both.

- Optional: [Current Work in AI Alignment (Paul Christiano, EA Global)](https://www.effectivealtruism.org/articles/paul-christiano-current-work-in-ai-alignment)

Racing is often described as a prisoner's dilemma. Read section 3 of Joe Carlsmith's essay, "AI development isn't necessarily a prisoner's dilemma". Notice what changes when a catastrophe would hurt the winner too, and how expectations about the other side shape the outcome.

- [[../Lenses/carlsmith-on-restraining-ai-development-for-the-sake-of-safety|On restraining AI development for the sake of safety (Joe Carlsmith)]]

Racing is also one case of a wider pattern, which Scott Alexander calls Moloch. If that name is new to you, read his essay. Look for the principle that he says unites his examples.

- Optional: [[../Lenses/Meditations on Moloch|Meditations on Moloch (Scott Alexander)]]

The cards below go deeper into the game theory, into how competition can select among AI systems, and into one company's case for staying at the frontier while calling for slower progress.

- Going further: [Let's think about slowing down AI (Katja Grace)](https://www.alignmentforum.org/posts/uFNgRumrDTpBfQGrs/let-s-think-about-slowing-down-ai): simple payoff tables for an arms race, a "suicide race" and a "safety-or-suicide race", and why it is unclear whether racing pays. Read "The arms race model and its alternatives", up to "Being friends with risk-takers".
- Going further: [Racing to the precipice (Armstrong, Bostrom and Shulman)](https://www.futureofhumanityinstitute.org/s/2013-1.pdf): the classic model of teams skimping on safety to finish first, which finds that more teams, more enmity and, less obviously, more information about capabilities can raise the risk. The abstract states the results; the rest is mathematical.
- Going further: [An Overview of Catastrophic AI Risks (Hendrycks, Mazeika and Woodside)](https://arxiv.org/abs/2306.12001): why actors may accept a risk of extinction rather than lose (section 3.1.4), companies cutting corners under competition, from the Ford Pinto to Boeing (3.2.1), and how competition could select for AIs that deceive or resist being switched off (3.3).
- Going further: [[../Lenses/darioamodei-dario-amodei-we-must-pace-the-frontier|We Must Pace the Frontier (Dario Amodei)]]: Anthropic's CEO on its "race to the top" strategy and, in September 2026, a plan to slow capability progress, starting with a step Anthropic takes alone. Read the opening, up to "Why Pace?", and "Pacing Within Democracies", where he says the US lead over China limits how far democracies can slow down.

## Tests
#### Question: Open
id:: d103308f-48f2-47de-ac68-b44487c83ce0
level:: basic
content:: Why might competing AI companies, or countries, cut corners on safety even when all of them would rather be careful?
example-answer:: Being careful costs time, money and capability, so a developer that pays that cost risks falling behind rivals who don't, and losing the profits, influence or strategic edge that come from being first. Because each faces the same pressure and none can count on the others holding back, they all end up moving faster and taking more risk than any of them would choose if they could agree to slow down together.
assessment-instructions:: Target mental model: Safety has a cost (slower development, extra spending, a less capable product), so in a competition an actor that is careful risks losing to rivals who aren't, and being first or ahead can bring large rewards. Every actor faces the same pressure and can't rely on the others to hold back, so all of them end up less careful than they would collectively prefer. The problem comes from the competitive situation, not from any one actor not caring about safety.

#### Question: Open
id:: 633060e6-902f-4f9a-8ba4-3179c17d3f63
content:: An AI company adds a step before each release: outside experts spend two months testing the new model for dangerous abilities, and the company withholds any feature they flag. Name two forms of alignment tax (the cost of doing AI development safely) this practice carries, and explain why a cheaper way of getting the same safety would be more likely to last while rivals are racing. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Names two forms the practice carries, 20 each, from: slower development or delayed releases; extra cost (paying the experts, staff time); a less capable or less useful product (the withheld features).
- 60: Explains why a cheaper version would last: a company paying a large cost falls behind rivals that don't pay it, so under competitive pressure the practice tends to be shortened, skipped or never adopted by rivals; a cheap one puts the company at little disadvantage, so it can be kept, and even less careful developers may adopt it. Doesn't count if it says only that cheaper is better, with nothing on falling behind rivals.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It delays each release by two months and makes the product less useful, since flagged features are held back. A company paying that falls behind rivals who skip the testing, so under pressure it's likely to be cut; a cheap version costs little ground, so it can survive and even careless rivals might adopt it."

#### Question: Open
id:: 687348f8-4afd-40a7-a05a-39f804327f9c
content:: Racing is often modelled as a prisoner's dilemma: every developer would prefer that all slow down, but each does better by racing whatever the others do. Suppose instead that racing raises the risk of a catastrophe that would hurt the winner as badly as everyone else. How could that change what a developer wants to do if it is confident its rivals will slow down, and what then becomes the main obstacle to all of them slowing down? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: If its rivals hold back, racing would add to a risk of catastrophe that hurts the developer too, and that can outweigh the gain from getting there first, so it may want to slow down as well. Also accept an answer that says the situation can become a coordination game or stag hunt and spells out that each would then slow down if the others do, and an answer that says this holds only if the extra risk outweighs the gain from winning. Doesn't count if it says the developer would still race to win whatever the risk.
- 50: The main obstacle is trust or expectations: each slows down only if it is confident the others will, so slowing needs any one of: credible commitments, verification, communication between the actors, or each side believing the others will hold back. Also accept that actors who doubt or misjudge the risk may race anyway, which can tip everyone back into racing.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If the others slow down, racing mostly adds to a risk it shares, which can outweigh the gain from being first, so it may want to slow down too. The problem becomes trust: each will only slow if it's sure the others will, so they need credible, checkable commitments."

#### Question: Open
id:: f8861ada-441a-4f61-9ddd-6a51338b2533
content:: Some argue that if a safety-focused AI company slows down on its own, the main result is to hand the lead to less careful rivals. Explain the reasoning behind this argument, and give one consideration on the other side. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The reasoning: the other developers carry on, so the frontier keeps advancing and the risk hardly falls, while the company that slows loses its place, and with it any one of: influence over norms and policy, revenue, staff, or access to frontier models for safety research, to developers who care less about safety.
- 50: One consideration on the other side, any one of: competitive pressure depends on how close the race is, so a developer that slows can ease the pressure on others to cut corners; slowing can signal willingness to slow together and make mutual slowing more likely; it can show slowing is possible and build support for rules that bind everyone; it no longer adds to the pace itself (fewer new advances, less pressure on rivals to respond); the time can go into safety work; staying ahead would itself mean cutting corners. Also accept one of these points made through a real example, such as the slowdowns Anthropic and OpenAI announced on 30 November 2026; naming an example without a point doesn't count.

Context the marker may need: on 30 November 2026 Anthropic said it had delayed pretraining its next frontier model and paused general release of new frontier models, and OpenAI disclosed that it had paused training and evaluation of its most capable models in September 2026; neither move is part of a binding agreement.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Other companies keep going, so the dangerous models still get built, just by less careful people, and the company loses its influence. But a company that slows down also reduces the pressure on rivals to rush, and can signal that it would hold back if they did too."

#### Question: Choice
id:: e808d7a3-bda7-4231-96d1-479d16e1dc83
content:: By early December 2026, how far had the leading frontier AI companies gone in slowing development?
options::
- [x] Two of them had slowed or paused parts of their work, with no binding deal
- None had slowed, though some offered to if rivals did so verifiably
- The major ones had agreed a shared limit on pace at the White House
- Several had paused after a court ordered a temporary freeze on development
shuffle:: true

#### Question: Open
id:: f162d007-b36f-4427-85a3-ea5a13b227ef
content:: Anthropic calls its strategy a "race to the top": as a safety-focused company, it builds frontier AI itself rather than staying out of the race. What is the reasoning for this strategy, and what is one major criticism of it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The reasoning, any one of: a safety-focused developer at the frontier can set examples, such as safety practices and policies, that rivals come under pressure to match; it has more influence over norms, standards and regulation if it is a leading developer; it can do safety research on the most capable models; it can show that safety and commercial success go together. Doesn't count if it says only "to make money" or "to win".
- 50: A criticism, any one of: by competing at the frontier it speeds up the race it says is dangerous (pushing rivals to move faster, drawing in investment, advancing capabilities); commercial and competitive pressure may wear down its own safety commitments; others can use the same reasoning to justify joining the race.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "By being at the frontier, it hopes to set safety standards that rivals feel they must match and to have a say in regulation. Critics say that by competing it speeds up the very race it warns about."

#### Question: Open
id:: 723b80ff-0410-4c7c-a196-4f8ebcb45f0f
content:: How could politicians and commentators repeatedly describing AI development as a race between rival countries make racing more likely, even if the other side had been open to slowing down? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Explains how the talk changes what the actors do, any one of: it makes each side expect the other to race, and since each would hold back only if confident the other would, it then races too; the other side hears it as a sign of intent and races in response; it builds pressure at home (investment, policy, public opinion) to speed up and drop safety rules, which the other side then reacts to. Doesn't count if it says only that the talk creates hype or fear, with nothing on how that changes what the actors do.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If everyone keeps saying it's a race, each government comes to expect the other to race, and since neither wants to hold back alone, both race. The talk also reads as a signal of intent to the other side, which then speeds up too."

#### Question: Open
id:: 0c627655-60bf-4d0d-81b0-2f67c56e8914
content:: An AI company publicly commits to stop developing a model if it reaches a dangerous capability level. Its rivals make no such commitment. Why is a commitment like this hard to keep under competition, and what would make it easier to keep? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it's hard: if it stops while rivals carry on, it falls behind and the dangerous capability is likely built anyway, so it comes under pressure (any one of: from investors, staff, its board, or its own argument that stopping alone doesn't help) to reinterpret, weaken or drop the commitment.
- 50: What would make it easier, any one of: rivals making matching commitments, ideally conditional on each other and checked by outsiders; a law or regulation that applies the same rule to all competitors; lowering the cost of keeping it (for example better safeguards that let development continue safely).

Context the marker may need (learners needn't cite it): in April 2026 Meta revised its frontier framework, dropping its rule to stop development at a critical risk level in favour of developing with mitigations.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If it stops and rivals don't, it just loses ground while the dangerous model gets built elsewhere, so there's strong pressure to reinterpret the promise. It would be easier to keep if rivals had to follow the same rule, by agreement or by law."

#### Question: Open
id:: 2f6d3cc7-0c4a-44ab-9c29-19ab618d0d69
content:: A government worried about AI risk is considering stricter safety rules for its AI companies. Explain how competition with other countries could push it to loosen its rules instead, and why this can leave every country with weaker rules than it would choose. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The pressure: stricter rules could make its own companies fall behind foreign ones, or drive companies, investment or talent abroad, costing it economic or military advantage, while the risky development continues elsewhere.
- 50: Why all end up weaker: every country faces the same pressure and reacts to the others loosening, so they loosen in turn (a race to the bottom); rules in one country don't bind the others, so none wants to go first, even though all would prefer strict rules everywhere.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Strict rules might push its AI companies to fall behind foreign rivals or move abroad, while the risky work carries on elsewhere. Every country reasons the same way and matches the others' loosening, so they all end up with weaker rules than they'd want if everyone could agree."

#### Question: Choice
id:: 2942cdb0-173c-40b1-9f2c-0b167b367aa8
content:: Racing to build advanced AI is often described as a multipolar trap. Which of these situations is also one?
options::
- [x] Fishing fleets that each overfish a shared sea until the catch collapses
- A monopoly that raises its prices because no rival can undercut it
- A government that ignores its own experts and adopts a harmful policy
- Two firms that secretly agree to fix prices at their customers' expense
shuffle:: true

#### Question: Open
id:: 7b416138-5c0b-4fbe-a708-416aa9764bf6
content:: Some argue that competition could spread AI systems that are hard for humans to oversee, even if no company sets out to build such systems. How could that happen? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Less oversight gives an advantage: AI systems given more autonomy and fewer human checks, or that cut corners, can be faster, cheaper or more capable, any one of these.
- 50: Competition spreads them: companies or users that deploy such systems outcompete those that keep humans in control, so the others copy them or lose out, and over time the systems in use shift toward less oversight without anyone choosing that outcome. Also accept selection within development: systems that look good on tests, including by hiding problems, are the ones that get deployed.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "AI agents that act without waiting for human sign-off get things done faster and cheaper. Firms that use them win business, so others have to follow, and gradually most systems end up with little human oversight even though nobody planned it."
