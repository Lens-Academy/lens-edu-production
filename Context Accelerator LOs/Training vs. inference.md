---
id: d7457c7f-e4ac-4417-95e6-19fee14a03fb
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the two ways AI uses compute: training, which builds a model once at great cost, and inference, which runs the finished model every time it's used. Know that running one copy of a model takes only a tiny fraction of the compute that training it took, so the compute that trained a model could run a great many copies of it. Know too that a growing share of AI compute goes to running models rather than training them.

Debates about AI progress and policy usually count the compute that it took to train a model. If you know how running a model differs from training it, you can see what that figure leaves out, such as how many copies of the model could be at work once it's trained.

**What you'll be able to do:**
- Given one of the **key terms**, or a sentence that uses it, say in a sentence what it means.
- Given a description of something done with an AI model, such as answering a question, fine-tuning it or having it write training data for another model, say whether that use of the model is training or inference.
- When asked, say in two or three sentences how training and inference differ in cost, and why the total compute spent running a widely used model can exceed what it took to train it.
- When asked, explain in two or three sentences why the compute that trained a model could run very many copies of it at once.
- Given one of the **reasons for the shift toward inference**, say in a sentence how it increases the compute spent running models.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- training
- training run
- fine-tuning (further training of a model that has already been trained)
- inference (also called running, serving or deploying a model)
- inference cost (often priced per token)

**Reasons for the shift toward inference:**
- many more people and businesses using AI
- reasoning models that write long chains of thought before answering
- AI agents that work through long tasks in many steps
- AI companies running models for their own work, such as research and producing training data

**Common confusions:**
- "Once a model is trained, most of its compute cost is behind it."
- "Running a model takes about as much computing power as training it."
- "Most of an AI company's compute goes into the final training runs of the models it releases."

%% Not covered here: what running many copies would let an AI do (Advantages of digital minds); how letting a model think longer improves what it can do ([[Scaling laws]]); why the shift to inference weakens rules based on training compute (Compute governance). %%

%% Why this node, and why these parts: We're including this node because people in AI safety constantly meet compute figures, and almost all of them are training figures; without the training/inference distinction learners misread what those numbers say about cost, about how much AI is actually being run, and about what a lab can do with a model once it has one. The key terms and the classifying ability give the basic distinction, with fine-tuning and synthetic data as the cases that trip people up. The cost ability is the core of "in cost and use": a one-off cost against a per-use cost that grows with use. The copies ability is the fact from the scope note with the biggest x-risk consequences, but we keep it to why it's true and leave what follows to Advantages of digital minds. The reasons for the shift are the drivers people cite, and the confusions are the ways people get the distinction backwards. We left out current figures for the inference share (estimates vary widely and date fast), hardware differences between training and inference chips, and how inference scaling buys capability, which is a line in Scaling laws. %%

## Self-check
How well could you explain the difference between training an AI model and running it, in cost and in the compute each uses?
- Easily: I could compare their costs, say roughly how many copies a model's training compute could run, and say where AI compute is heading. → mastered
- I know the difference, but I couldn't compare their costs or say which uses more compute overall. → check
- I've heard both terms, but I'm hazy on what inference means. → prime
- It's new to me. → learn

## Requires
- [[Machine learning]]
- [[Compute]]

## Helpful first
- [[Large language models]]
- [[Growth in training compute]]

## Lenses
Most compute figures count the compute that trained a model. But training happens once, while the finished model runs every time it's used. Start with Jacob Steinhardt's estimate of what a lab could do if it used its training compute to run the model instead. Read only "3. Throughput and Parallel Copies", and notice why the training budget gives a lower bound on how many copies could run. Its figures date from 2023.

- [What will GPT-2030 look like? (Bounded Regret)](https://bounded-regret.ghost.io/what-will-gpt-2030-look-like/)

Toby Ord wrote the next piece in early 2025, just after the first reasoning models came out. Read from the start of the piece to the end of "Reducing the number of simultaneously served copies of each new model". Then read "Scaling inference-during-training" up to the paragraph beginning "But there is a modification", and then the appendix. Look for why more compute per answer means fewer copies, how a lab uses inference within training, and what decides whether running a model costs more than training it.

- [Inference Scaling Reshapes AI Governance (Toby Ord, Forethought)](https://www.forethought.org/research/inference-scaling-reshapes-ai-governance)

If you're unsure why reasoning models make each use of a model more expensive, read the opening of Ord's later post, up to "What happens as companies create more advanced reasoning models, using more RL?".

- Optional: [[../Lenses/ord-how-well-does-rl-scale|How Well Does RL Scale? (Toby Ord)]]

The cards below add estimates of how labs split their compute between training and running models, and of how many copies of a future model could be run.

- Going further: [Most of OpenAI's 2024 compute went to experiments (Epoch AI)](https://epoch.ai/data-insights/openai-compute-spend): an estimate that OpenAI spent about $5 billion on research and training compute in 2024, most of it on experiments rather than the final training runs of released models, and about $2 billion on running models.
- Going further: [Counting AGIs (LessWrong)](https://www.lesswrong.com/posts/CH9mkk6BqASf3uztv/counting-agis): how to estimate the number of copies of the first AGI that could run, by dividing the compute available by the compute one copy needs. Read "Section III - Existing Estimates" for Tom Davidson's, Leopold Aschenbrenner's and Dario Amodei's figures.
- Going further: [Optimally allocating compute between inference and training (Epoch AI)](https://epoch.ai/blog/optimally-allocating-compute-between-inference-and-training): Ege Erdil argues that labs should spend about as much on running models as on training them, because extra compute on either side can partly stand in for the other. Moderately technical, with some maths.

## Tests
#### Question: Open
id:: c11be55b-e005-4fb4-bbb7-a57814b87f4d
level:: basic
content:: What is the difference between training an AI model and running it (inference), and how do their compute costs differ?
example-answer:: Training builds the model: it adjusts the model's weights on huge amounts of data, which takes an enormous amount of compute but is done once. Inference is running the finished model to produce outputs, such as answering a prompt. Each use takes only a tiny fraction of the compute training took, but that cost comes back every time the model is used.
assessment-instructions:: Target mental model: Training is the process that produces a model by adjusting its weights (parameters) on large amounts of data; for a frontier model it is a huge compute cost paid once, not each time the model is used. Inference is running the trained model, with its weights left unchanged, to produce outputs such as answers. Each use takes only a tiny fraction of the compute that training took, but the cost recurs with every use, so the total spent on inference grows with how much the model is used.

#### Question: Open
id:: 8b92e48b-f450-41b2-a340-87639f98fd11
content:: When a lab finishes a months-long training run for a new model, the chips it trained on are freed up. Why could those same chips run a very large number of copies of the new model at once, and why does one copy need so little compute compared with the training run? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says running one copy needs only a tiny fraction of the computing power the training run used (for example, a handful of chips rather than the whole cluster), so the cluster has room for very many copies working in parallel.
- 50: Gives the reason one copy needs so little: training runs the model's calculations over an enormous amount of data (trillions of tokens, each also needing a backward pass to update the weights), while a running copy only does one pass through the model for each token it produces. Accept "training processes far more text than any one copy ever handles" or equivalent.

Doesn't count if the only reason given is that software can be copied for free (each copy still needs chips to run on) or that the chips are very powerful.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Training pushed trillions of tokens through the model and updated it after each batch, but a running copy only does one forward pass per token it writes. So one copy needs a tiny slice of the cluster, and the whole cluster could run a huge number of copies side by side."

#### Question: Open
id:: 485d6eda-a881-4003-8e14-894649e8743e
content:: An analyst says that a popular AI chatbot model will probably use more compute answering users over its lifetime than it took to train. Is that plausible? And what does it depend on? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says yes, it's plausible, because training is a one-off cost while every use costs compute, so the total for running the model keeps growing with use and can pass the training cost. Doesn't count if it says running costs are too small ever to matter next to training.
- 50: Names what it depends on, any one of: how much the model is used (number of users or queries); how many tokens each use generates (including long reasoning or agent tasks); how long the model stays in service before it's replaced; how large the training run was compared with that use.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes: each answer is cheap, but the cost repeats with every query, so with enough users over a year or two it can add up to more than the one-off training cost. It depends on how many queries it serves, and how long the answers are, before it's replaced."

#### Question: Choice
id:: a5f003dc-d04f-4482-9f84-9c6112971221
content:: Which of these is training an AI model, rather than running it (inference)?
options::
- [x] Fine-tuning a chatbot on 5,000 support conversations to improve its replies
- Giving a chatbot 30 worked examples in its prompt so it copies their style
- Letting a reasoning model think for ten minutes before it answers a hard question
- Testing a model on thousands of prompts for dangerous abilities before release
shuffle:: true

#### Question: Open
id:: 63a7e78d-1c9a-45dc-b03b-6da23d0df237
content:: A lab uses its strongest model to write millions of worked solutions to coding problems, then uses those solutions to train a smaller model. Which parts of this are training and which are inference, and for which model? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 70: Says writing the solutions is inference by the strong model: it is only being run to produce outputs, and its weights don't change. Doesn't count if it calls this step training because its purpose is training.
- 30: Says training the smaller model on the solutions is training (of the smaller model).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Generating the solutions is inference for the big model, since it's just being run; learning from them is training for the small model."

#### Question: Choice
id:: 780df1bf-3ae2-4f51-b894-819dbdf66405
content:: A lab trained its new frontier model on a cluster of about 100,000 AI chips over several months. Roughly how many AI chips are needed, at minimum, to run one copy of the finished model?
options::
- [x] A handful to a few dozen, in one or a few servers
- About 1,000, around one percent of the cluster
- About 10,000, around a tenth of the cluster
- All 100,000, but for a much shorter time
shuffle:: true

#### Question: Open
id:: 83b141c6-d5d7-438d-9853-c168e89f7588
content:: Instead of answering a single question, an AI agent handles a software task in about 200 steps: reading files, running tests and editing code, calling the model at each step. If people moved from chatting with a model to giving tasks like this to agents, why would the compute spent running models go up even if the number of users stayed the same? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says each agent task involves many model calls, each generating tokens and reading in a long and growing context (the task so far, files, test output), so one task uses many times the compute of a single chat answer; inference compute grows with the tokens processed per task, not only with the number of users.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Each task is hundreds of model calls, each reading a long context and writing output, so one user's task costs as much compute as hundreds of chat answers."

#### Question: Open
id:: 88c93100-7559-4902-ab21-1f668157e131
content:: A lab has a fixed set of chips for running its model. It switches the model from answering directly to reasoning at length first, which takes about ten times as many generated tokens per answer. Roughly how does this change the number of tasks those chips can complete in a day? And if future gains in capability came mainly from models thinking longer, what would that mean for estimates of how many copies of a model a lab could run at once? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says the chips can complete roughly a tenth as many tasks, because the compute per answer grows with the number of tokens generated. Also accept "somewhat fewer than a tenth as many, since longer contexts make each token cost more". Doesn't count if it says about the same number because the model itself hasn't changed.
- 50: Says fewer copies could run at once (or copies estimated from compute alone would be too high), because each copy would need more compute for each task. Accept "the same compute buys fewer copies, or slower ones".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "About a tenth as many, since each answer now takes ten times the tokens. If capability comes from longer thinking, each copy needs more compute, so a given amount of compute runs fewer copies than estimates assume."

#### Question: Choice
id:: 13d44b5d-bec3-418a-b4a4-9ef9c9ed6f1d
content:: In 2024, OpenAI spent an estimated $7 billion on compute. Which of these took the largest share of it?
options::
- [x] Research and experimental training runs
- Running its released models for users
- The final training runs of its released models
shuffle:: true
