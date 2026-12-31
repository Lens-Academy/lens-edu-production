---
id: 3352d02f-0fe8-49aa-b124-3eb95e1028f4
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand Goodhart's law: when a measure is made a target, it tends to stop tracking what it was meant to track. This says more than that measures are imperfect: the pressure to raise the measure is what pulls it away from the goal. AI safety arguments use the law in this form: if you optimize hard on a proxy, the optimization seeks out the cases where the proxy differs from the goal, so the gap tends to grow the harder you optimize. The tails-come-apart picture gives one reason: a measure that tracks the goal well in ordinary cases can fail in the most extreme cases, and those are the cases that strong optimization picks.

AI systems are trained and directed through things we can measure, which stand in for what we actually want. Goodhart's law helps you judge whether a measure that works for today's systems will keep working when a more capable system pushes harder on it.

**What you'll be able to do:**
- When asked, give the usual statement of Goodhart's law ("when a measure becomes a target, it ceases to be a good measure") and say in a sentence or two what it means, in terms of a proxy and the goal it stands for.
- When asked, say in two or three sentences how Goodhart's law differs from the plain claim that proxies are imperfect, and why some researchers think the difference matters for more capable AI systems. In the form safety arguments use, the law says that optimizing harder on a proxy pushes towards the cases where the proxy differs from the goal, so the gap grows with optimization strength.
- When asked, use the tails-come-apart picture to explain in a few sentences why the option that scores highest on a proxy is often not the best on the goal, even when the two are strongly correlated across ordinary cases. For example, very tall people are on average much better at basketball than others, but the tallest person is rarely the best player.
- Given one of the **examples of proxies and goals**, or a new case such as an AI system trained or directed by a measurable objective, say where the proxy could come apart from the goal, and what would happen to the gap if the proxy were pushed harder.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Examples of proxies and goals:**
- a school's test scores, standing for what its students have learned
- a researcher's citation count, standing for the quality of their work
- clicks and watch time, standing for what a platform's users value
- an AI model's benchmark scores, standing for its general ability
- a reward model's score in RLHF, standing for what human raters would actually prefer

**Common confusions:**
- "Goodhart's law only applies when someone deliberately games the measure."
- "If a measure tracks the goal well now, pushing harder on it will keep improving the goal."
- "Once anyone aims at a measure, it tells you nothing."
- "Goodhart's law is a problem specific to AI systems."

%% Not covered here: AI finding unintended ways to score well on its training objective ([[Specification gaming]]); research drifting toward problems where progress is easy to measure ([[Legible vs. illegible problems]]); how this feeds the case that aligning advanced AI is hard ([[Case for alignment difficulty]]). %%

%% Why this node, and why these parts: Goodhart's law is the step in the misalignment argument that turns "our objectives for AI are imperfect" into "imperfect objectives get worse as the optimizer gets stronger", and "Goodharting" comes up constantly in safety discussions. We centre the node on the law in the form safety arguments use (the gap grows with optimization pressure, as in Yudkowsky's "Goodhart's Curse" and as Gao et al. measured for reward models), set against the plain claim that proxies are imperfect, because almost everyone accepts the plain claim and it misses why capability matters. The plain claim isn't Goodhart's law: Goodhart's own wording is already about pressure (a regularity "will tend to collapse once pressure is placed upon it for control purposes"); the safety form adds that the gap grows with the strength of the pressure. The tails-come-apart picture is there because it gives an intuitive, intent-free mechanism for it (in Garrabrant's taxonomy it is the regressional variant; extremal Goodhart, where optimization pushes into regions where the old relationship breaks, is another). The examples mix ordinary institutions with AI cases so learners see the law is about optimization in general, and so the AI cases (benchmarks, reward models) can be reasoned about with the same tool; the reward-model case is also where this growing gap has been measured directly. The confusions are ones people on all sides would call mistakes: needing deliberate gaming, assuming more pressure keeps helping, overcorrecting to "measures are useless", and treating it as AI-specific. We left out the named variants (out for now, Steven, 14 December, though Level 1 has a lens on them), Goodhart's Curse and the optimizer's curse as named ideas (the safety form carries their content), responses such as mild optimization or KL penalties (not in the scope note; Restricting AI and Case for alignment difficulty), and AI exploiting its objective as a failure mode (Specification gaming). %%

## Self-check
How well could you explain why aiming hard at a measure can make it stop tracking what it was meant to track?
- I could explain to a skeptic why pushing harder on a measure tends to widen its gap from the goal, and apply that to a new case, in AI or elsewhere. → mastered
- I know the saying and could give an example, but I couldn't say why harder pushing makes the gap worse. → check
- I've heard of Goodhart's law, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Intelligence as optimization]]
- [[AI alignment]]

## Lenses
Nearly everyone agrees that measures are imperfect. What matters here is whether the gap between a measure and the goal stays the same or grows as something optimizes harder on the measure. Start with machine learning researcher Jascha Sohl-Dickstein. Read from the top of his post to the heading "Increasing efficiency and overfitting are happening everywhere". His main example is overfitting, when a model keeps getting better on the data it is trained on but not on new data. Pay attention to what he says happens to the goal at each stage, as the optimization continues. What he calls the "strong version" claims more than the usual law, and it doesn't hold in every case.

- [Too much efficiency makes everything worse (Jascha Sohl-Dickstein)](https://sohl-dickstein.github.io/2022/11/06/strong-Goodhart.html)

The next post, by a LessWrong writer using the name Thrasymachus, gives the statistics behind the tails-come-apart picture. The lens shows the opening, "The simple graphical explanation" and "An intuitive explanation of the graphical explanation".

- [[../Lenses/Thrasymachus - Why the tails come apart (graphical and intuitive explanations)|Why the tails come apart (LessWrong)]]

The Yudkowsky essay in this module's first level makes a similar argument in more formal terms. The cards below add cases from outside AI, a measurement from AI training, the main kinds of Goodhart effect, and a closer look at when optimizing harder stops helping.

- Going further: [[../Lenses/Wikipedia - Goodhart's law (opening and examples)|Goodhart's law (Wikipedia)]]: the usual wording and Goodhart's original 1975 one, and cases from science, conservation, healthcare and government. The lens shows the opening and "Examples".
- Going further: [Scaling Laws for Reward Model Overoptimization (Gao, Schulman and Hilton, arXiv)](https://arxiv.org/abs/2210.10760): a technical paper from OpenAI that measures what happens to a stand-in for human judgement as a language model is optimized harder against a reward model. Read the abstract and look at Figure 1 (page 3).
- Going further: [[../Lenses/garrabrant-goodhart-taxonomy|Goodhart Taxonomy (Scott Garrabrant, LessWrong)]]: a short post that splits Goodhart's law into four ways a proxy can come apart from the goal (regressional, extremal, causal and adversarial), each with examples; the tails-come-apart picture is the first. The paper in this module's first level sets out the same four more formally.
- Going further: [[../Lenses/Thomas and Kwa - When is Goodhart catastrophic (TLDR and intuition)|When is Goodhart catastrophic? (Drake Thomas and Thomas Kwa, LessWrong)]]: a partly mathematical post on which kinds of measurement error make hard optimization pointless and which don't. The lens shows "TLDR" and "Motivation/intuition".

## Tests

#### Question: Open
id:: 14f363cc-51e9-41e6-8e5c-1f7d79cfd9f4
level:: basic
content:: What does Goodhart's law say? Explain it in terms of a measure (a proxy) and the goal it stands for, and say why the gap between them tends to grow as something optimizes harder on the measure.
example-answer:: Goodhart's law says that when a measure becomes a target, it ceases to be a good measure. A proxy tracks the goal in ordinary cases, but pressure to raise the proxy favours whatever raises it, including ways that don't serve the goal. The harder something optimizes, the further it is pushed into the unusual, extreme cases where proxy and goal differ, so the gap grows rather than staying a fixed error.
assessment-instructions:: Target mental model: Goodhart's law says that when a measure becomes a target, it tends to stop being a good measure (Goodhart's original wording, that a statistical regularity tends to collapse once pressure is placed on it for control, is equally fine). A proxy tracks the goal in ordinary conditions, but pressure to raise the proxy favours whatever raises it, including things that don't serve the goal, whether or not anyone games it deliberately. Optimizing harder pushes further into the extreme or unusual cases where proxy and goal come apart, so the gap tends to grow with optimization strength instead of staying a fixed amount of error.

#### Question: Open
id:: a47921ed-579e-421a-bc26-485128406ef6
content:: A drug company has a computer model whose predicted potency for a molecule correlates strongly with the molecule's actual potency. It scores ten million candidate molecules, all of the kinds the model was checked on, and makes only the single highest-scoring one. Nobody adjusts the molecules or the model to raise the scores. Compared with the candidates as a whole, and with the single most potent candidate among them, how potent would you expect the chosen molecule to be, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Compared with the candidates as a whole: much more potent than a typical candidate (well above average), because the prediction correlates strongly with actual potency. Doesn't count if it says the chosen molecule is likely to be no better than average or worse.
- 60: Compared with the most potent candidate: probably not it, and probably less potent, with a reason. Any one of: among millions, the top predicted score is likely to come partly from a large, favourable prediction error, or from features the model overrates, so the molecule's real potency is lower than its score suggests (regression to the mean); even a strong correlation leaves scatter, and at the extremes the two come apart, so the most potent molecule probably scores high but not highest; the more candidates you pick from, the more the top score reflects error. An answer that only says "the model is imperfect", without saying why the top scorer in particular is likely to fall short, gets 20.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Far better than a typical molecule, since the prediction tracks potency well, but probably not the best. Out of ten million, the top score is likely to be partly a lucky error, and the truly most potent molecule probably scored high but not highest."

#### Question: Choice
id:: e17cd48a-4f2b-4043-9be4-3365eb74d735
content:: A language model is trained, with more and more optimization, toward answers that a reward model scores highly. The reward model was trained on human ratings and predicts them well for ordinary answers. In experiments that also track a separate, more reliable measure of what people prefer, what happens to that measure as optimization increases?
options::
- [x] It rises at first, then falls as the reward model's score keeps rising
- It rises throughout, though more slowly than the reward model's score
- It falls from the start, as the model begins exploiting the reward model
- It stays roughly level while the reward model's score keeps rising
shuffle:: true

#### Question: Open
id:: 4c7e2b19-8a53-4f6d-b0e1-93d2a6f5c874
content:: A news site uses a simple program to choose its headlines: for each story it shows several headlines to different readers and, every hour, keeps whichever got the most clicks. The program just counts clicks; no person chooses or games anything. A colleague says Goodhart's law is a worry only when someone deliberately games a measure, so it doesn't arise here. How far is she right? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: She is wrong (or right only in a minor way): Goodhart's law needs only pressure towards high scores, from any process that selects or optimizes, not intent. Repeatedly keeping whatever gets most clicks favours whatever raises clicks, including headlines that draw clicks without serving readers (misleading, sensational or teasing headlines that the story doesn't live up to), so the gap between clicks and what readers value can open and grow with nobody trying to cheat. Accept also the statistical route: picking whatever scores highest selects cases where clicks overstate value, with no gaming at all. An answer may add that deliberate gaming can make the problem worse or faster, or that the same applies to AI training; that's fine. Doesn't count if it agrees that the law doesn't apply without deliberate gaming.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not right. Goodhart needs only selection pressure, not intent: keeping whatever gets most clicks favours misleading or sensational headlines that get clicked but disappoint readers, so clicks drift from what readers value with no one cheating."

#### Question: Open
id:: e98918c5-4636-487c-82aa-0fdbae545e5d
content:: A government ties each school's funding to its students' scores on a national test, and raises the stakes each year. Name one way a school's scores could rise without its students learning more. Then say what you would expect to happen to the gap between scores and learning as the stakes keep rising, and why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: One way scores could rise without more learning, any one of: teaching to the test or drilling test-taking techniques; narrowing lessons to tested subjects or question types; keeping weaker students out of the test (exclusions, absences, reclassification, selective admissions); cheating by staff or students; changing how the test is given or marked; leaked questions.
- 60: The gap tends to grow, with a reason, any one of: higher stakes push schools to put more effort into whatever raises scores most cheaply, and ways that don't involve more learning get used more and pushed further; once easy gains in real learning are used up, more of each further score gain comes from such routes; a school optimizing harder finds and exploits more of the ways the test differs from learning. Accept an answer that says the gap may grow only up to a point, or depends on how easy the test is to game, if it explains how the gap opens. Doesn't count if it says the gap stays about the same because the test was always imperfect by a fixed amount.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Schools could drill students on the test's question types instead of teaching the subject. As the stakes rise, more effort goes into such cheap score-raising methods, so the gap between scores and learning tends to grow."

#### Question: Choice
id:: 5045f97d-da6b-48a9-bd1e-8637ef6caea8
content:: A company hires from the applicants who score in the top 30% on a structured interview. The interview score correlates well with later job performance, and its errors are like ordinary measurement noise: random, unrelated to performance, and rarely huge. The company now hires only from the top 1% of the same applicant pool, and applicants prepare no differently. What happens to the average job performance of its hires?
options::
- [x] It rises, though by less than the rise in interview scores suggests
- It falls, as score and performance come apart at the extremes
- It stays about the same, as the extra score is mostly noise
- It rises about as much as the interview scores themselves do
shuffle:: true

#### Question: Open
id:: dfea60ea-9374-43b1-a831-e561ac14d85b
content:: An AI developer trains its systems toward an objective that it knows is only an imperfect stand-in for what it wants. At today's capability level, the systems behave as intended in all its tests. It plans to train a much more capable system with the same objective. How much do the good results so far tell it about how the more capable system will behave, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Less than they seem to: good behaviour under weak optimization is weak evidence about behaviour under much stronger optimization, with a reason, any one of: a more capable system optimizes the objective harder or searches far more options, so it can reach the cases where the objective and what the developer wants come apart, which weaker systems couldn't find or carry out; the gap tends to grow with optimization strength, so a gap too small to show up in today's tests can become large; today's tests cover the range of behaviour weaker systems produce, not the more extreme behaviour a stronger optimizer may find. Accept an answer that adds that it depends on how the objective's errors behave (small, bounded errors may stay harmless under harder optimization) if it still says the results can't simply be carried over. Doesn't count if it says the results carry over because the objective is the same, or that they tell it nothing at all.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not much. A more capable system pushes harder on the objective and can find the cases where it differs from what the developer wants, which weaker systems never reached, so a gap that's invisible now can grow."

#### Question: Choice
id:: ce9394ca-285c-43e6-b125-c0f25162852a
content:: A lab wants to know whether its new model is better at general coding than last year's. It has two coding benchmarks of similar quality: one that labs have reported scores on and tuned their models towards for three years, and one released last month that no lab has yet trained towards. Which gives better evidence?
options::
- [x] The recent benchmark, since scores on it haven't yet been pushed up directly
- The older benchmark, since years of results have shown that it tracks ability
- Both equally, since each was built to track general coding ability
- Neither, since a benchmark known to labs stops tracking ability at all
shuffle:: true

#### Question: Open
id:: e155ee11-aad6-4a04-a3cb-a4a67bdbfa6e
content:: A research funder starts awarding grants mainly by applicants' citation counts. A colleague says: "Citation counts will still tell you something about research quality, but less than before, and least of all among the most-cited applicants." How far is she right? Give a reason for each of the three parts of her claim. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: Still informative: she is right that the counts keep some value, because good work still tends to be cited more, or because not everyone changes how they work. Doesn't count if it says the counts now tell you nothing.
- 35: Less than before: researchers now have a reason to raise their counts in ways that don't need better work, any one of: citing themselves or friends, citation rings or swaps, splitting work into more papers, chasing fashionable topics, writing reviews, pressing journals or co-authors to cite them.
- 35: Least among the most cited: the highest counts are where such routes, or luck and other factors unrelated to quality, make up more of the score, so at the extremes counts and quality come apart most; the funder's selection picks out exactly these cases. Accept "the tails come apart" with a brief explanation.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right. Good work still gets cited more, so counts keep some value, but now people boost them by self-citation and citation swaps. The very highest counts are where such boosting and luck make up most of the score, so that's where counts and quality come apart most."
