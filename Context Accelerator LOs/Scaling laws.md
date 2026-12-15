---
id: bfbd0019-554f-41d1-9731-0bc79c54a64e
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how the capability of an AI model relates to variables like its size and how long it was trained. Scaling laws underlie spending on AI and many predictions of fast AI advancement. Understand what can and can't be predicted from scaling laws, and know about two broader ideas: the scaling hypothesis and the bitter lesson.

Knowing about scaling laws helps you understand where AI capabilities come from and how fast we can expect them to keep increasing. For example, it will help you evaluate claims that scaling up pretraining has slowed, with AI developers focusing instead on scaling up reinforcement learning and inference. 

https://www.youtube.com/shorts/pO0onulviKc

**What you'll be able to do:**
- Given one of the **key ideas**, or a remark that alludes to it, say in a sentence or two what it claims.
- Given a claim about where AI is heading that relies on scaling, say whether it follows from the trends that scaling laws describe or goes beyond them.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.
- Given a news item or claim that scaling has stalled or is continuing, say which of the **ways to scale** it is about, and in a sentence what it would mean for AI progress if it were true.

**Key ideas:**
- scaling laws: performance improving predictably as compute, data and parameters grow
- compute-optimal training ("Chinchilla scaling"): balancing model size and data for a given compute budget
- the scaling hypothesis
- the bitter lesson
- the claim that pretraining scaling has stalled

**Ways to scale:**
- pretraining compute (bigger models, more data)
- reinforcement learning compute
- inference compute ("test-time compute", letting a model think longer)

**Common confusions:**
- "Scaling laws are laws of nature, so progress is guaranteed to continue."
- "Scaling laws tell you which new abilities the next model will have."
- "Scaling just means making the model bigger."
- "Pretraining gains have slowed, so AI progress has stopped."

%% Not covered here: how fast training compute is growing ([[Growth in training compute]]); how better algorithms cut the compute needed ([[Algorithmic progress]]); how reasoning models are trained with RL (Reasoning models). %%

%% Why this node, and why these parts: We're including this node because the expectation that more compute keeps buying more capability drives AI companies' spending and sits underneath most short-timeline arguments, so people in AI safety need to know what that expectation rests on. The scaling laws themselves and compute-optimal training are the empirical core; the scaling hypothesis and the bitter lesson are the broader claims people actually cite in arguments, and learners should be able to tell the measured trend from the extrapolation. The stall debate is kept to one line in the scope note, so it appears as one key idea and the "ways to scale" list, which is what learners need to read news about a slowdown without over- or under-reacting. The confusions are the ones that come up when people either treat scaling as guaranteed or treat a pretraining slowdown as the end of progress. We left out the maths of power laws and fitted exponents (the scope note asks for light technical detail), compute growth figures and algorithmic progress (their own nodes), and the full timelines debate (the two timeline-arguments nodes). %%

## Self-check
If someone told you AI progress has hit a wall, how well could you judge that claim?
- Well. I could explain what scaling laws show and what they don't, and say what evidence would settle it. → mastered
- I know scaling matters, but I couldn't say what the claim would need to show. → check
- I'm not sure what scaling laws are. → learn

## Requires
- [[Compute]]

## Helpful first
- [[Training vs. inference]]
%% Pretraining and Reasoning models were listed here as links into _deprecated; add them back once they are live outcomes. %%

## Lenses
AI models have become more capable mostly by growing: more compute, more data and more parameters. Scaling laws describe how a model's performance improves as these grow. Start with the next lens: a chapter of the AI Safety Atlas on Sutton's bitter lesson, what scaling laws measure, and the versions of the scaling hypothesis. It also explains why scaling laws are observed patterns rather than laws of nature.

- [[../Lenses/AI Safety Atlas - Capabilities - Leveraging Scale|Leveraging Scale]]

That chapter was mostly about scaling up pretraining. Labs now scale in three ways: pretraining, reinforcement learning for reasoning, and letting models think longer. In the next lens, a guide from 80,000 Hours describes all three. It argues that pretraining slowed because newer drivers took over, not because it stopped working. Newer data points the other way. In November 2026 OpenAI published the pretraining loss of 13 of its models, and since early 2026 it has been falling several times faster than from 2022 to 2025.[^cite-metr-2026-pretraining-loss] METR notes that benchmark scores have not sped up in the same way. Read the 80,000 Hours guide if you're unsure how labs now scale beyond pretraining, or whether pretraining has slowed. Read Section I, parts 1 to 3.

[^cite-metr-2026-pretraining-loss]: METR (2026), *Interpreting a recent acceleration in pretraining loss*, [METR blog](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/)

- Optional: [[../Lenses/todd-the-case-for-agi-by-2030|When will AGI arrive? (80,000 Hours)]]

So scaling laws are patterns people have observed, not guarantees, and labs now scale in more than one way.

- Going further: [[../Lenses/incompleteideas-the-bitter-lesson|The Bitter Lesson (Rich Sutton)]]: the original essay. It argues from 70 years of AI history that general methods that use more computation beat built-in human knowledge.
- Going further: [[../Lenses/intelligence-deep-dive-two-the-scaling-era|The Scaling Era (AI100)]]: a more sceptical view from Stanford's AI100 panel. Scaling laws predict loss well but real-world abilities less reliably, and the scaling era may be ending. Read the opening and the last section, "Scaling and the Future of AI".
- Going further: [[../Lenses/ord-how-well-does-rl-scale|How Well Does RL Scale? (Toby Ord)]]: the case that reinforcement learning turns compute into capability far less efficiently than pretraining did. That leaves inference compute as the main lever, with rising costs per use.
- Going further: [[../Lenses/AIF2 - Scaling Laws|Chinchilla's Wild Implications]]: if compute-optimal training feels abstract, nostalgebraist walks through the Chinchilla scaling law. He shows why 2022's largest models had too many parameters for their data, and asks whether we are running out of text. More technical, and its numbers are from 2022.
- Going further: [[../Lenses/AIF - Can AI Scaling Continue Through 2030|Can AI scaling continue through 2030?]] %% Noah's CG list 🟢 %%

## Tests
#### Question: Open
id:: 871f1da9-96d3-4254-80ae-7e99bdd7f13a
level:: basic
content:: In AI, what are scaling laws, and what can't they tell us?
example-answer:: In AI, scaling laws are empirical trends showing that a model's overall performance improves predictably as compute, training data, and model size (parameters) grow together. However, they cannot predict which specific new abilities a larger model will unlock, and because they are observed empirical trends rather than laws of nature, they do not guarantee that scaling gains will continue indefinitely.
assessment-instructions:: Target mental model: In AI, scaling laws are empirical trends showing that a model's overall performance improves predictably as three main quantities grow: compute, training data, and model size (number of parameters)—not just making the model bigger. They describe gains in overall performance rather than telling you which specific new abilities a future model will have. Because they are observed empirical trends rather than laws of nature, they also do not guarantee that progress will continue indefinitely.

#### Question: Open
id:: 6c8794b8-f616-436e-99b2-f33ae1e2ed13
content:: A lab plans a training run with ten times the compute of its last language model, built the same way. What can scaling laws predict about the new model before it is trained, and what important thing about it can they not reliably predict? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: What they can predict: the model's loss (its error at predicting the next token / test loss, "how good it is at the training objective"), roughly how much lower it will be. Accept "overall performance on the training objective" or "average performance improving smoothly". Doesn't count if the answer says scaling laws can't predict anything useful.
- 50: What they can't reliably predict: which specific abilities or real-world task performance the model will have, or when a particular ability will appear. Don't require or penalise any position on whether abilities "emerge" suddenly.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They predict its loss on next-token prediction quite well, but not which specific new abilities it will have."

#### Question: Choice
id:: 0dc0c37e-eb01-47d0-bf3b-11ad2404d1ac
content:: Before training GPT-4, OpenAI fitted a scaling law to smaller training runs built the same way and used it to predict GPT-4's final loss. How did that prediction turn out?
options::
- [x] Accurate, from runs using up to 10,000 times less compute
- Accurate, but only from runs within 10 times of GPT-4's compute
- Off: GPT-4's loss came out well above the predicted curve
- Off: GPT-4's loss came out well below the predicted curve
shuffle:: true

#### Question: Open
id:: aa83ba30-8f72-4426-91d3-f4cc8803b966
content:: Consider two claims. (a) "Our next training run will use ten times the compute of our last one, so it will reach a lower loss." (b) "If we keep scaling up, we'll have AI that can do any intellectual job by 2030." For each, say whether it follows from the trends scaling laws describe or goes beyond them, and give the reason in a sentence.
assessment-instructions:: Score out of 100.
- 50: (a) follows: it is a modest extrapolation of a trend in loss that has held across many orders of magnitude. Accept "follows, though not guaranteed". Doesn't count if the answer says (a) goes beyond the trends or can't be expected.
- 50: (b) goes beyond: any one of: scaling laws describe loss, not which jobs or abilities a model will have; they say nothing about whether the compute, data and money to keep scaling will be available; extrapolating far past the measured range is assuming the trend continues; it is a claim of the scaling hypothesis, not of the laws.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "(a) follows: lower loss with more compute is exactly the measured trend. (b) goes beyond: scaling laws predict loss, not which real-world jobs a model can do, nor that scaling will continue."

#### Question: Open
id:: 9e4ba408-5370-4837-8c78-a2ffc46eb594
content:: What does the scaling hypothesis claim, and how does that go beyond what scaling laws themselves describe? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: The hypothesis: that scaling up current methods (more compute, data and parameters; in weaker versions, with some algorithmic improvements or tools) will keep making AI more capable, all the way to very general or transformative / human-level AI.
- 40: How it goes beyond: scaling laws only describe a measured, smooth improvement in loss over the range of runs done so far; the hypothesis extrapolates that to future runs and to general capabilities.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It claims that scaling up today's methods will eventually give transformative AI; scaling laws only describe how loss has fallen with compute so far."

#### Question: Choice
id:: 50dfced6-5144-48a5-88de-207a87736125
content:: DeepMind's 2022 Chinchilla study asked how to spend a growing compute budget when training a language model. What did it find gives the lowest loss as the budget grows?
options::
- [x] Grow model size and training data at about the same rate
- Spend most of the extra budget on a bigger model
- Spend most of the extra budget on more training data
- Ignore the split, since loss depends only on total compute
shuffle:: true

#### Question: Open
id:: 65f93cd6-2328-4996-8fac-f7f5f53d79e5
content:: Rich Sutton's essay "The Bitter Lesson" draws on cases such as computer chess, Go and speech recognition. In those cases, what kind of approach eventually beat researchers' carefully hand-built methods, and why did it keep winning over time? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The winning approach: general methods that make use of large amounts of computation, such as search and learning, rather than building in human knowledge of the domain. Doesn't count if the answer says the hand-built knowledge won.
- 50: Why over time: computation keeps getting cheaper (Moore's law, exponentially more compute available), so methods that scale with compute keep improving, while the gains from hand-built knowledge level off. Accept "more compute became available and general methods could use it".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "General search and learning methods that use lots of computation won, because computing power keeps getting cheaper and those methods improve with it, while built-in human knowledge plateaus."

#### Question: Open
id:: 07dcb475-491b-4716-9d76-45b8958dcf1e
content:: Scaling laws are called "laws". What kind of thing are they, and name one specific way the trend they describe could stop delivering the gains it has so far. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: What they are: empirical regularities (curves fitted to observed training runs), not laws of nature; nothing guarantees they hold beyond the range measured.
- 50: Any one specific way: running out of high-quality training data; the compute, money or energy for each further step growing too large; the curve itself bending or flattening (for example, approaching a floor of irreducible loss); lower loss no longer turning into more useful abilities. A vague "something might change" doesn't count.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They're patterns fitted to past training runs, not physical laws; the gains could stop if labs run out of good training data."

#### Question: Choice
id:: 54dd5ced-09ac-4e81-a8fe-f4a633ac2aa5
content:: Since 2024, labs building reasoning models have put much more compute into reinforcement learning. Which of these is an example of scaling up reinforcement learning compute?
options::
- [x] Training a model for longer on maths and coding problems with automatically checked answers
- Letting a model write out many more reasoning steps before it gives each answer
- Training a larger model on a larger collection of text gathered from the web
- Fine-tuning a model on a larger set of example answers written by human experts
shuffle:: true

#### Question: Open
id:: 02db9d3c-08b3-4088-ab40-a4e186918806
content:: Suppose that, in late 2026, a news story reports that the newest frontier models gained much less from bigger pretraining runs than earlier models did. Name the other two ways labs now turn more compute into capability, and say in a sentence what the story, if true, would mean for AI progress overall.
assessment-instructions:: Score out of 100.
- 50: Names both reinforcement learning compute (e.g. training reasoning models on problems with checkable answers) and inference / test-time compute (letting the model think longer). 25 if only one is named.
- 50: What it would mean: a slowdown in one driver, pretraining, does not mean AI progress has stopped; progress can continue through the other drivers (and algorithmic improvements), though possibly at a different rate or higher cost. Accept "progress could slow somewhat" as long as the answer doesn't say progress has stopped or will stop. Doesn't count if the answer says it means AI progress has stalled.

As of late 2026 the stall is contested: some (e.g. Toby Ord, Stanford's AI100 panel) think pretraining scaling has slowed for good; 80,000 Hours argues it slowed because newer drivers took over, not because it stopped working. OpenAI's pretraining loss data (published November 2026) shows loss falling several times faster since early 2026, so a learner may also argue that pretraining has sped up. Don't mark on a verdict about pretraining.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Reinforcement learning and letting models think longer at inference. It would mean one driver slowing, not progress stopping, since the other two can still add capability."

#### Question: Open
id:: b17dcbc7-e940-4214-a891-d0e1a64bd5aa
content:: Suppose a lab gets a big capability gain by letting its model think 100 times longer on each task, instead of by training a bigger model. Name one practical difference this makes, compared with getting the same gain from a bigger training run. Answer in a sentence.
assessment-instructions:: Score out of 100.
- 100: Any one of: the extra cost is paid every time the model is used, not once in training, so each task costs much more; the gain may be used only for high-value tasks where the cost is worth paying, so it doesn't spread to every everyday use; responses are slower; the amount of thinking can be turned up or down per task. Doesn't count if the answer says thinking longer is free or makes the model permanently better at everything.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "You pay for the extra compute on every task rather than once, so each use gets much more expensive."
