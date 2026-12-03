---
id: 03955e47-6476-40a9-881a-64d30f453001
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand that AI progress comes not only from more compute but also from better algorithms, which keep reducing the amount of compute needed to reach a given level of capability. Be aware of roughly how fast this reduction has happened and why the estimates of it are uncertain. Be able to tell a steady stream of small improvements apart from rare leaps such as the transformer, and to say what algorithmic progress means for AI forecasts and for who can build capable AI.

**What you'll be able to do:**
- Given one of the **key terms**, say in a sentence what it means.
- When asked, say roughly how fast the compute needed to reach a fixed level of performance has fallen in language-model pretraining. Also say that better algorithms and more compute have both been major drivers of recent progress, and that estimates disagree on which has contributed more.
- Given one of the **examples**, say whether it was a steady gain or a paradigm leap.
- Given one of the **measurement problems**, say in a sentence or two why it makes estimates of algorithmic progress uncertain.
- Given one of the **implications**, say how algorithmic progress leads to it.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say what is wrong with it.

**Key terms:**
- algorithmic progress (algorithmic efficiency)
- effective compute
- compute-equivalent gain
- steady gains vs. paradigm leaps

**Examples:**
- deep learning on GPUs (2012)
- the transformer (2017)
- reasoning models trained with reinforcement learning (2024)
- better optimizers and training recipes
- better data filtering and curation
- compute-optimal ("Chinchilla") balancing of model size and data

**Measurement problems:**
- algorithmic gains are hard to separate from gains in compute and data
- some improvements help much more at large scale than at small scale
- the result depends on which older method is the baseline
- most estimates cover pretraining only, not gains from post-training

**Implications:**
- progress can continue even if growth in compute slows
- a capability first reached at the frontier gets cheaper, so more developers can reach it later
- a fixed compute threshold in regulation catches more capable models over time

**Common confusions:**
- "Better algorithms mean frontier labs will use less compute in total."
- "AI progress is just more chips, so it stops when compute stops growing."
- "A model trained with little compute can't be near the frontier."

%% Not covered here: how fast training compute has grown ([[Growth in training compute]]); compute thresholds and other weaknesses of governing through compute (Compute governance); AI speeding up its own algorithmic research ([[Automated AI research]]). %%

## Self-check
How well could you explain how better algorithms, and not only more compute, drive AI progress?
- Well. I could say roughly how fast the compute needed for a given level has fallen, and why the estimates are uncertain. → mastered
- I know algorithms improve too, but not how fast or how that's measured. → check
- I've mostly thought of AI progress as more compute and bigger models. → prime
- It's new to me. → learn

## Requires
- [[Compute]]

## Helpful first

## Why it matters
%% Why this node, and why these parts: We're including this node because compute is the input people track most, and the other main driver of progress, better algorithms, is easy to forget; leaving it out skews timeline forecasts and makes compute-based governance look stronger than it is. We include the rough rate and the algorithms-vs-compute split because learners will meet these figures in forecasting discussions, and the measurement problems because the figures are shakier than they are usually presented (a 2025 MIT paper argues much of the measured gain only appears at large scale). Steady gains vs. paradigm leaps is in the scope note and bears on whether progress can jump suddenly. We kept the implications to three and left the depth of each to the neighbouring nodes on growth in compute, compute governance and automated AI research, and left out technical detail of how any single innovation works. %%

Discussions of AI progress often focus on chips and compute, but better algorithms are the other main driver. If you know this, you can better judge forecasts of how fast AI will advance, and how much can be achieved by governing compute alone.

## Lenses
Read the two named sections of the Amodei post for the main ideas. If the measurement problems in the summary are new to you, read sections I to III of the "Least Understood Driver" piece. If you're not sure what a "compute-equivalent gain" is, add the short retraining piece. The other links are optional.

- [[../Lenses/darioamodei-dario-amodei-on-deepseek-and-export-controls|On DeepSeek and Export Controls (Dario Amodei)]]: Anthropic's CEO separates steady "curve-shifting" efficiency gains (his guess: about 4x a year) from paradigm shifts like reasoning models trained with RL, explains why labs spend the savings on smarter models rather than cutting spending, and why DeepSeek-V3's ~$6M figure is an expected point on the cost curve, not its full cost. Read "Three Dynamics of AI Development" and "DeepSeek's Models"; the rest argues for export controls (January 2025, 10 min).
- [[../Lenses/ho-algorithmic-progress-in-language-models|Algorithmic Progress in Language Models (Epoch AI)]]: the main estimate for 2012–2023: the compute needed for a given performance halved about every 8 months, more compute and data still drove most of the gains, the transformer was worth about two years of progress and Chinchilla scaling 8–16 months, with the study's own caveats (March 2024, 10 min).
- [[../Lenses/ho-the-least-understood-driver-of-ai-progress|The Least Understood Driver of AI Progress (Epoch AI)]]: an Epoch researcher's newer and more sceptical look: why estimates range so widely, why post-training is mostly missing from them, and how much of the gain comes from better data and from changes that only pay off at scale. His best guess is about 10x a year, with very wide uncertainty. Read sections I to III (February 2026, 15 min).
- [[../Lenses/fogelson-on-the-origins-of-algorithmic-progress|On the Origins of Algorithmic Progress in AI (MIT FutureTech)]]: the researchers behind a 2025 paper explain why most algorithmic gains are small and steady while two scale-dependent changes (LSTM to transformer, Chinchilla rebalancing) account for most of the measured gain, why the answer depends on the baseline, and why small models get far less of it. Some ML terms go unexplained (January 2026, 12 min).
- [[../Lenses/davidson-ai-capabilities-can-be-significantly-improved-without-expensive-retraining|AI Capabilities Can Be Significantly Improved Without Expensive Retraining (Epoch AI)]]: introduces the "compute-equivalent gain" and finds that post-training enhancements such as tool use, prompting and scaffolding are often worth 5–30x more pretraining compute at a tiny fraction of the cost, so many more actors can push capabilities and compute-focused rules miss them (December 2023, 10 min).
- [[../Lenses/cottier-llm-inference-prices-have-fallen-rapidly-but-unequally-across-tasks|LLM Inference Prices Have Fallen Rapidly but Unequally Across Tasks (Epoch AI)]]: the price of matching a fixed level of performance, such as GPT-4's on science questions, fell by about 9x to 900x a year depending on the task, showing how frontier capabilities become cheap (March 2025, 5 min).

## Tests
#### Question: Choice
id:: e64b7056-f2c9-48c3-8f82-37abcdbd965f
content:: Over the past decade of language-model pretraining, how fast has the compute needed to reach a fixed level of performance fallen? Estimates differ; which range covers most of them?
options::
- [x] By about 3 to 10 times each year
- By about half every two years
- By about 10% each year
- By about 100 to 1,000 times each year
shuffle:: true

#### Question: Open
id:: 8285a6d4-4bda-45bd-98da-db9dff56a688
content:: In discussions of AI progress, what does "effective compute" mean? Using that idea, explain why a model trained in 2025 could have more effective compute than a model trained in 2020 with exactly the same number of operations. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says what effective compute is: physical training compute adjusted for algorithmic efficiency, i.e. the amount of compute an older reference method would have needed to reach the same performance. Any wording that combines real compute with a multiplier for better algorithms counts.
- 50: Explains that the 2025 model benefits from the algorithmic improvements made since 2020, so each operation buys more performance. Doesn't count if it puts the difference down to faster or cheaper chips, since the number of operations is the same.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's compute counted in terms of what an older method would have needed for the same result. The 2025 model uses better algorithms, so the same operations are worth more."

#### Question: Open
id:: e29cd37a-b013-4ce0-8557-eb16062802ec
content:: Suppose better algorithms keep cutting the compute needed to train a model of a given capability, year after year. Predict what frontier AI labs will do with the total amount of compute they spend on training, and give the reason. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Predicts that total training compute at the frontier stays as high or keeps growing, rather than falling. Doesn't count if it predicts labs will spend less in total.
- 50: Gives the reason, any one of: the savings are spent on training more capable models; more capability is worth more than the money saved, so labs keep buying it; competition at the frontier is over capability, not cost; cheaper capability raises demand for it (the Jevons effect).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They'll keep spending as much or more, because they use the efficiency gains to train smarter models rather than to save money."

#### Question: Open
id:: 942b1b38-9321-405a-83f2-f82b2ee80ea0
content:: Suppose growth in the compute used for frontier AI training slowed sharply over the next few years, for example because of chip or power shortages. Predict what would happen to AI capabilities during that time, name the mechanism behind your prediction, and say roughly how the pace of improvement would compare with recent years. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Predicts that capabilities would most likely keep improving, and names the mechanism: better algorithms (in pretraining, or post-training methods such as RL, scaffolding and tool use) keep raising the performance got from each unit of compute, so effective compute keeps growing. Doesn't count if it says progress would stop.
- 50: Says the pace would most likely be slower than in recent years, with any one of these reasons: growth in compute has been a major part of past progress, so losing it removes that part; algorithmic research itself needs compute for experiments; some algorithmic gains only show up at large scale.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They'd keep improving, because better algorithms keep getting more out of the same compute. But more slowly, since more compute has been a big part of progress so far."

#### Question: Open
id:: c6c16118-b35f-4149-b190-5df731ccde4b
content:: Suppose a level of capability was first reached by a frontier model in 2023, at a training cost of about $100 million in compute. Predict roughly what happens to the cost of reaching that same capability over the following few years, and say what this means for which developers can build a model with that capability. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Predicts that the cost falls a lot: any statement of a large drop, such as several times a year or by an order of magnitude or more within a few years. Cheaper chips may be mentioned too, but better algorithms should be part of the reason or implied. Give 25 for a fall described only as small or unspecified.
- 50: Says many more developers can then reach that capability: smaller companies, open-weight projects, academic groups or other countries, so it spreads beyond the few leading labs.

Recent facts: DeepSeek-V3 (December 2024) performed close to leading models of the time with a reported final training run of about $6 million in compute. Epoch AI (March 2025) found the price of matching a fixed level of performance when using models fell by roughly 9x to 900x a year, depending on the task.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would fall by something like 10x or more within a few years, so smaller labs and open-source projects could build models with that capability."

#### Question: Choice
id:: 0dc4826f-fabd-4f0c-a525-832f34f59dc1
content:: Accounts of algorithmic progress distinguish a steady stream of small improvements from rare paradigm leaps. Which of these is usually counted among the steady improvements?
options::
- [x] Better optimizers and training recipes
- Deep learning trained on GPUs
- The transformer architecture
- Reasoning models trained with reinforcement learning
shuffle:: true

#### Question: Open
id:: 8ddefc3f-5564-4808-aaf6-26f91c972d46
content:: The EU AI Act presumes that a general-purpose AI model poses systemic risk if it was trained with more than 10^25 floating-point operations. If that number stayed the same for many years, what would happen over time to how capable the best models trained just below it could be, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says they would become more capable over time, because better algorithms let the same amount of compute produce more capability, so models that are increasingly capable fall below the threshold. Doesn't count if it says the threshold would keep marking the same level of capability.

The European Commission can update the threshold by delegated act; an answer may mention this, but doesn't need to.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They'd keep getting more capable, since algorithmic progress means you get more capability per operation, so the threshold lets through ever stronger models."

#### Question: Open
id:: 1fca8fb4-c1bc-40a2-ba94-1c6a79c22aef
content:: Suppose you train an older language-model design and a modern one on a small compute budget, and the modern one needs about 10 times less compute to reach the same performance. Yet estimates based on frontier-scale models put the algorithmic gain over the same period in the tens of thousands of times. Give one reason the two measurements could differ without either being wrong. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Gives a reason, any one of: some improvements (such as the transformer replacing LSTMs, or compute-optimal balancing of model size and data) pay off far more at large scale than at small scale, so the measured gain depends on the scale it is measured at; the size of the gain depends on which older method is used as the baseline, and the two measurements may use different ones; the frontier estimates include gains from better training data that a comparison of designs on fixed data leaves out.

Recent facts: a 2025 MIT FutureTech paper found that the main innovations of 2012–2023 give under 10x efficiency gains at small scale, against an earlier estimate of about 22,000x at frontier scale, with the switch from LSTMs to transformers and compute-optimal ("Chinchilla") rebalancing explaining most of the difference.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Some improvements, like transformers, only show their full benefit at large scale, so a small test underestimates them."

#### Question: Open
id:: 5d2f0bae-0175-47e1-90e9-e5a4bff89466
content:: Some improvements, such as better prompting, scaffolding or tool use, are added after a model has been trained. Say what it means for such an improvement to have a "compute-equivalent gain" of 10x, and give the reason most published estimates of the rate of algorithmic progress would not include it. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says the improved model performs as well as the original would have if it had been pretrained with about 10 times more compute.
- 50: Gives the reason: most estimates measure how much less compute pretraining needs to reach a given performance, so gains from post-training enhancements fall outside them. Also accept: they compare training runs or training loss, which an improvement added after training doesn't change.

Epoch AI (2023) found many such post-training enhancements are worth roughly 5–30x in compute-equivalent terms, at a small fraction of the cost of retraining.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It means the model does as well as one trained with 10x more compute. Most estimates only cover pretraining, so they miss it."

#### Question: Open
id:: 0675120c-60d1-499d-a2e1-5f5bd5c4085c
content:: Algorithmic progress can come as a steady stream of small improvements or as rare paradigm leaps that change how models are built. For someone forecasting AI capabilities, what is one practical difference between these two kinds of progress? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Names a difference, any one of: steady gains add up to a fairly smooth trend that can be extrapolated, while leaps are hard to predict in timing and size, so trend-based forecasts can miss them; leaps can cause sudden jumps in capability rather than gradual change; a leap can open a new direction for scaling (as reasoning models trained with RL did), changing the trend itself. Doesn't count if it says leaps can be predicted as reliably as the steady trend.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Steady gains can be extrapolated as a trend, but leaps are unpredictable, so a forecast based on the trend can be thrown off by one."
