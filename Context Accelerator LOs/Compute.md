---
id: a8861980-abef-4063-b372-3bfe08972de2
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what compute is and how it's a key input to AI progress. Know the basic vocabulary of computing hardware, chips, and data centers. Know how computing power is quantified, what the units mean, and the difference between total amounts and rates of computation.

You need all this to interpret news reports, timelines arguments, and governance proposals. Compute is a central part of the AI conversation, and understanding it prepares you for later topics on compute trends and compute governance.

**What you'll be able to do:**
- Given one of the **key terms**, or a sentence that uses it, say in a sentence what it means.
- Given a figure in FLOP or FLOP/s, say whether it is a total amount of computation or a rate. Given two figures written as powers of ten, say roughly how many times larger one is than the other.
- Given how many chips each of two developers has, where they use different kinds of chip, say why you can't compare the raw counts directly, and how H100-equivalents get around this problem.
- From memory, name compute, data and algorithms as the main inputs to AI progress, and give the **uses of compute**: the things a developer needs compute for.

**Key terms:**
- compute
- FLOP (a floating-point operation, used as a count)
- FLOP/s (operations per second, a rate)
- training compute
- GPU
- AI accelerator, including TPUs
- H100-equivalents
- cluster
- data center

**Uses of compute:**
- training larger models on more data
- running models for many users
- running experiments to find better methods

%% Not covered here: how fast training compute has grown ([[Growth in training compute]]); how capability improves with compute ([[Scaling laws]]); why compute is a lever for governance (Compute governance). %%

%% Why this node, and why these parts: We're including this node because much of the talk about AI progress and policy is in terms of compute (how many chips a company has, how much compute a model took, compute thresholds in regulation), and learners can't follow it without the basic terms; several later nodes (Growth in training compute, Compute governance, AI chip supply chain, Data centers and energy) assume them. The key terms are a bag of vocabulary, as the scope note allows, at the level of saying what each means. The FLOP vs. FLOP/s and powers-of-ten ability is there because mixing up amounts and rates, and misreading orders of magnitude, are common ways people misread compute figures. H100-equivalents get an ability of their own because chip counts are quoted constantly and aren't comparable across chip generations. The uses of compute give the "why it's a key input" part without going into scaling, which belongs to Scaling laws. We left out current figures (they date fast and belong to Growth in training compute), the supply chain and energy (their own nodes), and why compute is easy to govern (Compute governance). %%

## Self-check
How comfortable are you with claims like "trained on 10²⁶ FLOP" or "has 500,000 H100-equivalents"?
- Very. I know what each means and could compare two such figures. → mastered
- I know roughly what compute is, but the units and chip counts lose me. → check
- I know AI needs a lot of chips, but not much more. → prime
- Not at all. → learn

## Requires

## Helpful first
- [[../_deprecated/Context Accelerator LOs/Training vs. inference]]

## Lenses
Compute is the calculation that AI runs on. Lennart Heim separates compute, a quantity of operations, from computing power, a rate. Start with the next lens: Heim's article on what compute is, the chips that supply it, and how it drives AI progress together with data and algorithms. Read sections 1 and 2.1, and skip the trend figures.

- [[../Lenses/lennart-what-is-compute-transformative-ai-and-compute-14|What Is Compute? (LessWrong)]]

Compute is counted in FLOP, an amount of work, and computing power in FLOP/s, a speed. The two names are easy to confuse. The next lens is a short explainer of the difference, and of what figures like 10²⁴ and 10²⁶ mean. Read it if you're unsure how FLOP differs from FLOP/s. The US threshold of 10²⁶ that it mentions has since been revoked.

- Optional: [[../Lenses/user-ai-essentials-what-is-compute-and-how-is-it-measured|AI Essentials: What Is Compute and How Is It Measured? (Engine)]]

AI runs on GPUs and other specialized chips rather than on ordinary processors. The next lens, from CSET, explains why: these chips do many calculations in parallel, and only the newest chips are cost-effective at the frontier. Read it if you don't know why AI runs on GPUs. Read the "Introduction and Summary" (pp. 3–7 of the full report).

- Optional: [[../Lenses/khan-ai-chips-what-they-are-and-why-they-matter|AI Chips: What They Are and Why They Matter (CSET)]]

So compute is an amount of work, done by specialized chips. Together with data and algorithms, it drives AI progress.

- Going further: [[../Lenses/cottier-topic-overview-ai-data-centers|What You Need to Know About AI Data Centers (Epoch AI)]]: what a frontier AI data center is, why power is the key number, and why racks of tightly networked chips need liquid cooling. Its site and gigawatt figures are as of late 2025.

## Tests
#### Question: Open
id:: e51f436f-13ab-4d8a-b00c-29626f601191
level:: basic
content:: What are FLOP and FLOP/s, and when are they used?
example-answer:: FLOP (floating-point operations) measures a total amount of calculation, while FLOP/s (floating-point operations per second) measures a rate of calculation. In AI, FLOP is used for the total computation of a job such as training a model, whereas FLOP/s is used for the speed or capacity of hardware like a GPU, cluster, or data center.
assessment-instructions:: Target mental model: FLOP measures a total amount or count of calculations (floating-point operations), whereas FLOP/s measures a rate of calculations per second. In AI, FLOP measures the total computation used for a task, most commonly training an AI model (training compute) or running a specific job. FLOP/s measures the computing speed or capacity of AI hardware—such as a GPU or other AI accelerator, a cluster, or a data center—or the calculation rate of a running workload.

#### Question: Open
id:: 7a5a4e73-e902-493d-b9a7-e457ea5464fa
content:: A chip maker advertises a new AI chip at about 2×10¹⁵ FLOP/s. A lab reports that its latest model took about 10²⁵ FLOP to train. Which of these two figures is a total amount of computation, and which is a rate? And what else would you need to know to work out how many of these chips the training run needed? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says the chip's FLOP/s figure is a rate (operations per second) and the model's FLOP figure is a total amount (a count of operations). Doesn't count if it reverses them or calls both rates.
- 50: Names how long the training run lasted (the time the chips ran) as the missing quantity. Also accept an answer that adds how fully the chips were used (utilization), as long as it names the time.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The FLOP/s figure is a rate and the FLOP figure is a total; you'd need to know how long training ran, since total = chips × rate × time."

#### Question: Open
id:: 561674e8-dfe5-4eb3-b3e7-ecb00be12b7d
content:: Suppose a rule applies only to AI models trained with more than 10²⁵ FLOP. A developer says its new model, trained with about 8×10²⁴ FLOP, came in "just under the threshold". Is that a fair description? Say roughly what fraction of the threshold the model used. Answer in a sentence.
assessment-instructions:: Score out of 100.
- 100: Says yes, it is fair, and gives the fraction as roughly 80% (accept anything from about three-quarters to about nine-tenths, or "about a fifth below"). Doesn't count if it says the model is about ten times (an order of magnitude) below the threshold, or that it is "well under".

The question is hypothetical; the marking doesn't depend on any real rule.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes, 8×10²⁴ is 0.8×10²⁵, so it used about 80% of the threshold."

#### Question: Open
id:: 7823e628-8864-4dbf-8494-0b9e5d05adca
content:: One AI developer reports owning 400,000 of its own custom AI chips; another reports 250,000 Nvidia GPUs of an older generation. Why can't you tell from these counts which developer has more computing power? And how does converting both stocks into H100-equivalents solve the problem? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Any one of: different chips perform very different numbers of calculations per second; chips differ by design or generation in speed, so a count says little about total computing power. Doesn't count if the only reason given is price, or that the companies might be lying.
- 50: Says an H100-equivalent expresses a stock as the number of Nvidia H100 chips that would give the same computing power, so both figures are in one common unit and can be compared. Accept "weighting each chip by its performance relative to an H100".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Chips differ a lot in how fast they compute, so counts aren't comparable; H100-equivalents convert each stock into how many H100s would match its computing power, giving a common unit."

#### Question: Open
id:: c70ab59e-c273-41d0-b630-e80310333b93
content:: A frontier AI developer has just finished training its flagship model. Name two different things it will go on needing large amounts of compute for, other than retraining that same model. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Names one of: running the model for its users (serving it, inference, answering queries); running experiments to find better methods; training a new, larger model or the next generation.
- 50: Names a second, different one from the same list.

Also accept, as one use each: evaluations and safety testing (running the model, or experiments), and generating synthetic training data (running the model). Doesn't count as a use if the answer says the developer's compute needs mostly end once training is done. Two variants of the same use (for example "chat users" and "API customers") count once.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Running the model for millions of users, and training its next, bigger model."

#### Question: Open
id:: 88c17f76-7af7-439d-a694-80b9e800c60f
content:: Name the three main inputs that are usually said to drive AI progress. Then say which of the three improves when researchers change how models are built or trained so that they reach the same performance with half the computation. Answer in a sentence.
assessment-instructions:: Score out of 100.
- 70: Names compute, data and algorithms. Accept "chips" or "hardware" for compute, "training data" for data, and "methods", "techniques", "architectures" or "algorithmic progress" for algorithms. Give 35 if two of the three are named.
- 30: Says the improvement is to algorithms (by any of the accepted names). Also accept algorithms described as raising "effective compute". Doesn't count if it names compute or data alone.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Compute, data and algorithms; the more efficient training method is an algorithmic improvement."

#### Question: Choice
id:: 7f5ae16a-ca8d-4dd5-8683-55aa1a257977
content:: A report gives a model's training compute as about 10²⁵ FLOP. What does that figure count?
options::
- [x] The calculations that went into producing that model's weights
- All calculations the developer ran while building it, experiments included
- The calculations per second of the chips the model was trained on
- The calculations the model will perform serving users over its lifetime
shuffle:: true

#### Question: Open
id:: 59cb79c2-5c87-42a9-ade0-7c93b2a9926d
content:: Google trains its models mainly on TPUs rather than on Nvidia GPUs. What is a TPU? And what do TPUs and GPUs have in common that makes both much better suited to AI than an ordinary CPU? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says a TPU is a chip Google designed specifically for AI (machine learning) work: a custom or specialized AI chip, an AI accelerator or an ASIC. Accept "Google's own AI chip". Doesn't count if it calls a TPU a kind of GPU or a cloud service only.
- 50: Says both do very large numbers of simple calculations (such as the matrix multiplications in neural networks) in parallel, at once, rather than a few at a time. Accept "massively parallel" or "many cores doing the same kind of maths at once". Doesn't count if the only reason given is that they are faster in general or newer.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A TPU is Google's own custom chip built for AI; like GPUs it does huge numbers of simple calculations in parallel, which is what neural networks need."

#### Question: Open
id:: 804612dd-ca73-4268-b078-73afa3acb288
content:: News stories about AI mention both "data centers" and "clusters". What is each of these? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says a data center is a physical facility (a building or site) that houses computers, with the power supply, cooling and networking they need.
- 50: Says a cluster is a set of chips (or servers) networked tightly together so they can work as one system on a job such as a training run. Accept an answer that adds that a data center can hold one or more clusters, or that a large cluster can span several buildings. Doesn't count if it treats the two words as meaning the same thing.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A data center is the building with the computers, power and cooling; a cluster is a group of chips linked together to work as one machine, for example on a training run."
