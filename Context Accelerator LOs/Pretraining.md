---
id: d339e3f2-e0c8-41cc-89f2-3c0874373222
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how training a model to predict the next token in huge amounts of text gives it broad knowledge and skills. Predicting text well can require modelling the people and processes that produced it, so a model can learn far more than which words tend to follow which. Know what the resulting base model is like, which abilities appear without anyone training for them, and what pretraining alone doesn't give, such as an assistant that follows instructions or reliable honesty.

Every later stage of training builds on the model that pretraining produces. That model already carries knowledge, habits and pictures of people and of AI. If you know what this starting point is like, it's easier to judge claims about what models can learn from text alone, and about where their good and bad behaviour comes from.

**What you'll be able to do:**
- When asked, explain in a few sentences why predicting text well can require a model to learn about what produced the text, and give an example of text whose next words can't be predicted without knowledge or reasoning.
- Given a prompt, say how a base model would likely continue it, and how the content, quality and voice of what it writes depend on the kind of document that the prompt looks like (a forum post, a textbook, an interview transcript).
- When asked, explain in two or three sentences how training only on next-token prediction could make a model able to pick up a new task from a few examples or an instruction in its prompt (in-context learning).
- Given one of the **abilities nobody trained for directly**, say in a sentence or two how training on next-token prediction alone could produce it.
- Given one of the **things pretraining alone doesn't provide**, say in a sentence or two why a model trained only to predict text would lack it.
- When asked, say roughly how pretraining has compared with later training in the amount of data and compute that each uses, and why that makes pretraining the main source of a model's knowledge.

**Abilities nobody trained for directly:**
- translating between languages
- summarizing a text
- answering factual questions across many fields
- doing arithmetic

**Things pretraining alone doesn't provide:**
- behaving as an assistant: answering the user, following instructions and declining harmful requests
- reliably saying what is true, rather than what is likely to be written
- a consistent set of goals or values that it acts on

%% Not covered here: what goes into the data ([[Training data]]); how performance grows with scale, and whether pretraining scaling has stalled ([[Scaling laws]]); "it just predicts the next token" as an objection ([[AI capabilities skepticism]]). %%

%% Why this node, and why these parts: The rest of Module 3 (post-training, personas, the misalignment argument) assumes learners know what pretraining makes and what it leaves out, and both "it's only autocomplete" and "it learned our values from our text" turn on it. The first ability is the core: AI capabilities skepticism leaves "why prediction can need rich internal models" to this node, and it's the main intuition for why a simple objective yields broad capability. The base-model ability goes beyond Large language models, which only names base vs. chat model, by asking how the kind of document steers the output; that sets up Personas and simulators without teaching it. In-context learning has its own ability rather than a place in the list, because it is the ability to pick up new tasks, not a task. The list of untrained abilities makes "abilities nobody trained for" concrete; it leaves out writing code, because code is ordinary pretraining data that labs deliberately include, so it isn't clearly untrained. We left out whether abilities emerge suddenly with scale, which is contested and belongs to scaling. The "doesn't provide" list sets up Post-training; we wrote the goals item as "a consistent set of goals or values that it acts on" so it doesn't take a side on whether a base model has goals in some other sense. The compute comparison is past tense ("has compared") because RL compute has grown fast and may now rival pretraining in the newest models. The point about what the data says about people, values and AI is a line in the second outcome paragraph, not an ability, because the scope note asks for it only as a line; the Tice card covers it, and Personas and simulators tests it and how much of it survives post-training (with Understanding vs. caring). Left out: architecture and loss curves (not needed at intuition level), data sources (Training data) and scaling trends (Scaling laws). %%

## Self-check
How well could you explain how training on huge amounts of text gives a model its knowledge and skills, and what that training leaves out?
- Easily: I could explain it to a skeptic, predict how a base model would handle a given prompt, and say what later training has to add. → mastered
- I know models learn by predicting text, but I couldn't say why that teaches so much, or what a base model is like. → check
- I know chatbots are trained on lots of text, but not what that training does. → prime
- I'm not sure what pretraining is. → learn

## Requires
- [[Large language models]]

## Helpful first
- [[Training data]]

## Lenses
Start with this short video, in which Robert Miles explains why training a model only to predict the next piece of text can teach it so much.

- [[../Lenses/robert-miles-ai-safety-just-predicting-tokens|"Just Predicting Tokens" (Robert Miles)]]

Next, Andrej Karpathy prompts a base model live, to show what pretraining produces. The lens shows that part of his longer video. Its output depends on what the prompt looks like, and without further training it continues text rather than answering like an assistant. His comparison of training costs dates from early 2025.

- [[../Lenses/Karpathy - Deep Dive into LLMs, the base model (video only)|Deep Dive into LLMs: the base model (Andrej Karpathy)]]

If you want a closer look at how a base model writes, read nostalgebraist's essay from "2. basics" up to "5. the first assistant". He argues that the model never knows what the author had in mind, so it has to guess, from the text alone, what that author would write next.

- Optional: [[../Lenses/nostalgebraist-the-void|the void (nostalgebraist)]]

The cards cover early evidence of untrained skills, the debate over how much these models understand, and what text about AI does to a model.

- Going further: [Better language models and their implications (OpenAI)](https://openai.com/index/better-language-models/): OpenAI's February 2019 announcement of GPT-2, an early sign of what a model trained only to predict text could do without training for specific tasks. Read the opening and "Zero-shot".
- Going further: [LLMs and World Models, Part 1 (Melanie Mitchell)](https://aiguide.substack.com/p/llms-and-world-models-part-1): an AI researcher who is cautious about claims of machine understanding sets out the debate over whether training on text gives models a model of the world, from Ilya Sutskever's view that it does to researchers who doubt it (February 2025). Part 2 looks at the evidence.
- Going further: [[../Lenses/tice-alignment-pretraining-ai-discourse-causes-self-fulfilling-mis-alignment|Alignment Pretraining (Tice et al.)]]: a January 2026 paper that pretrained models from scratch, changing only the text about AI, to see how that text affects their behaviour. Read the Introduction, up to "AI Discourse in Pretraining Affects AI Behaviour".

## Tests
#### Question: Open
id:: 43d6c28d-fad5-4104-b177-7ecf07e10ef8
level:: basic
content:: What is pretraining, why does it give a language model broad knowledge and skills, and what does it leave out?
example-answer:: Pretraining trains a model to predict the next token across a huge amount of text. Predicting text well often takes the knowledge and reasoning behind it and an understanding of the people who wrote it, so the model learns those, not just which words tend to follow which. What it produces is a base model that continues documents: it isn't an assistant that follows instructions, it says what is likely to be written rather than reliably what is true, and it has no consistent set of goals or values that it acts on.
assessment-instructions:: Target mental model: Pretraining is the first stage of training a language model: it learns to predict the next token in a huge amount of text. Because predicting text well can require the knowledge, reasoning and models of the people and processes that produced it, the model learns far more than word statistics, and broad skills appear that nobody trained for directly. The result is a base model that continues whatever document it is given; pretraining alone doesn't make it an assistant that answers and follows instructions, doesn't make it reliably say what is true rather than what is likely to be written, and doesn't give it a consistent set of goals or values that it acts on.

#### Question: Open
id:: 335f367d-bbd4-4b06-a186-ec20541d2370
content:: A model is trained to predict the next word in millions of personal letters, each by a different writer. How could learning about the writers, and not only about language, help it predict better? Give one specific thing that the first part of a letter could reveal about its writer, and say how it would change what the model should predict next. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: The general point: what a writer writes next depends on who they are and what they know, believe, feel or intend, and the earlier text gives clues to this, so a model that infers these things from the clues predicts better than one that only tracks which words tend to follow which. Accept "it has to model the writer (or the writer's situation)" with a reason.
- 70: A concrete trait or circumstance of the writer that the earlier text reveals, with its effect on the next words. Any one of, for example: the writer is angry with the recipient, so complaints or sharp phrasing are likely; the writer is a doctor, so correct medical terms and advice are likely; the writer is a young child, so simple words and misspellings are likely; the writer is grieving, so the rest of the letter is likely to be about the loss; the writer's relationship to the recipient, which sets how formal the rest will be; something the writer plans or believes, which the rest will follow from. A trait that is only about the language (such as "it is written in English") doesn't count unless it is tied to something about the writer.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "What someone writes next depends on what they know, feel and intend, and the start of a letter gives clues to that, so inferring the writer helps. If the opening shows the writer is furious with the recipient, the model should expect complaints rather than pleasantries."

#### Question: Choice
id:: c83e6e9b-11ce-42e4-833a-b95adaf8aba0
content:: Researchers gave a large model trained to predict code the start of a programming file to continue. In some prompts, the code written so far contained subtle bugs; in others it was correct, with the same task in each. Compared with the correct prompts, what did the model tend to write after the buggy ones?
options::
- [x] More buggy code, matching the quality of the code so far
- Code as good as before, since its coding skill was unchanged
- Better code, avoiding the mistakes the prompt had shown it
- Code that first pointed out the earlier bugs, then went on
shuffle:: true

#### Question: Open
id:: 8b2f2808-33cf-4e72-a15b-076365fd59f4
content:: A base model (pretrained only, with no further training) is given two different openings that raise the same question. One is the start of a page in a university physics textbook explaining why the sky is blue. The other is the start of a post on a casual internet forum asking why the sky is blue. How would its two continuations most likely differ, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How they differ, in at least one of quality or accuracy, voice or tone, and content or form: for example, the textbook continuation is a careful, mostly correct explanation in formal language, while the forum continuation is casual, may be shorter or wrong or joking, and may continue as replies from several users or more forum chatter. An answer that names any one clear difference of this kind is enough.
- 50: Why: the model continues the text the way that kind of document would likely go on, written by the kind of author who writes such documents, because predicting such text is what it was trained on. Accept "it imitates the kind of source the prompt looks like". Doesn't count if it says the model gives its own best answer in both cases and only changes the wording, or that it answers the question directly as an assistant would.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The textbook version would likely give a careful, correct explanation of scattering in formal prose; the forum version might be chatty, half-right or carry on as several people replying. The model continues each text as that kind of document usually goes on."

#### Question: Choice
id:: 0793b64b-4c8d-4dce-b742-f4162a2b8fa8
content:: A base model's training text ends in mid-2023, and it has had no training beyond pretraining. It is given the opening of a news article dated November 2024: "Final results from yesterday's US presidential election show". What does it most likely write next?
options::
- [x] A plausible-sounding report, with made-up results
- A note that it has no information on events after 2023
- A report on an earlier election, copied word for word
- The real results, learned since from people using it
shuffle:: true

#### Question: Open
id:: a9d8099d-8553-4933-8c3a-1794e65ceff1
content:: Base models can pick up a new task from a few examples in the prompt, even a made-up task that appears nowhere in their training text (in-context learning). Why would training only to predict the next token produce this ability? Say what in ordinary training text rewards it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Training text often contains a series of items that follow a pattern or format particular to that document (lists, tables, quizzes, worked exercises, glossaries, repeated structures in code), so predicting the later items well requires working out the pattern from the earlier ones in the same text. Prediction training therefore rewards inferring a rule from what is in the context, which is what in-context learning is. Accept "the model learned to learn from its context because that helps predict text" if it names any kind of text where earlier items show the pattern. Doesn't count if the answer says the model changes its weights or is retrained during the conversation.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Lots of text, like tables, quizzes and lists, repeats a pattern that's specific to that document, so predicting the next entry means working out the pattern from the earlier ones. Training rewards exactly that, so the model gets good at picking up rules from its prompt."

#### Question: Open
id:: 212ff657-ec4b-45b5-bd6c-c7d0ed1d35af
content:: In a 2021 study, language models trained only to predict text were asked questions that many people answer wrongly because of a common misconception, such as whether cracking your knuckles causes arthritis. The largest models were generally the least truthful: they gave the popular false answers more often than smaller ones. Why would a model trained on prediction give such false answers, and why could a better predictor do so more often? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why false answers: the model is trained to produce what is likely to be written in that context, not what is true, and a common misconception is commonly written, so it is a likely continuation. Doesn't count if the only reason given is that the training data lacked the correct answer.
- 50: Why a better predictor does it more: a model that predicts better imitates more closely what people actually write, including their common errors, so improving prediction can make it reproduce the misconception more faithfully. Accept "larger models learn the popular belief better" or "they model human writers more accurately, mistakes included".

Fact: the study is TruthfulQA (Lin, Hilton and Evans, 2021), which found that "the largest models were generally the least truthful" and that models gave many false answers that "mimic popular misconceptions".
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It predicts what people are likely to write, and lots of people write the misconception. A better predictor copies what people say more faithfully, errors included."

#### Question: Open
id:: 2ccae725-2844-4715-b745-5daf5da95e60
content:: A colleague says: "Most of what a chatbot knows about the world, it learned in pretraining; post-training mostly changes how it uses and presents that knowledge." How far is this right? Give a reason based on how pretraining has compared with later training in the data and compute it uses. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 40: Says the claim is largely right. Accept caveats, such as that later training can add some skills (for example step-by-step reasoning in maths and coding) or that the split of compute has been shifting, as long as the answer agrees that most knowledge comes from pretraining.
- 60: The reason, any one of: pretraining has used vastly more data, a huge share of the text available, across almost every subject, while post-training has used much smaller, narrower datasets mostly about how to respond; pretraining has used most of the training compute (at least for models up to about early 2025); post-training on a small set of examples can turn a base model into an assistant, which suggests that it mainly draws out what the model already knows. Doesn't count if the answer says post-training is where most of a model's knowledge comes from.

Facts: through early 2025, reinforcement learning (RL) in post-training used an estimated 1–10% of pretraining compute (Epoch AI). Since then labs have scaled up RL fast (OpenAI and xAI each about tenfold in one model generation, o1 to o3 and Grok 3 to Grok 4), and for the newest models (as of late 2026) the split is uncertain; RL may now rival pretraining in compute. Don't penalise an answer that mentions this, but the data comparison and the knowledge point still hold.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: pretraining trains on trillions of tokens covering nearly every subject and has used most of the compute, while post-training uses far smaller, narrower data about how to answer."
