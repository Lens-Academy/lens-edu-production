---
id: 27bf231d-359f-4f21-a31e-6a7ec81332fa
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a working picture of what a large language model is: a neural network trained on vast amounts of text to predict what comes next. It writes by predicting one small chunk of text after another. What it writes is steered by what you give it: the prompt and everything else in its context. Know, in outline, how these models went from autocomplete curiosities to the main route by which companies are trying to build general AI.

Most of today's debates about what AI can do and how it could go wrong are really about LLMs and the systems built on them. If you know what LLMs are, you can follow those debates, and spot hype or dismissal that rests on a wrong picture of how LLMs work.

**What you'll be able to do:**
- When asked, explain in a few sentences what an LLM is and how it produces text, using the **basic terms**.
- Given one of the **basic terms**, or a remark that uses it, say in a sentence what it means.
- Given an example where an LLM's output changes because its input did (a different instruction, a pasted document, an earlier turn in the conversation), say how the prompt and context explain the change.
- Given one of the **milestones**, say in a few words what it showed or changed.
- Given one of the **reasons LLMs took the lead**, say in a sentence or two how it helped make LLMs the main route by which companies are pursuing general AI.

**Basic terms:**
- large language model (LLM)
- token
- next-token prediction
- prompt
- context and context window
- system prompt
- sampling
- base model vs. chat assistant
- pretraining and post-training, as the two phases of training
- multimodal model

**Milestones:**
- the transformer (2017)
- GPT-2 (2019)
- GPT-3 and few-shot prompting (2020)
- ChatGPT (2022)

**Reasons LLMs took the lead:**
- text records a wide range of human knowledge and skills
- the internet supplies huge amounts of text that needs no labelling
- one model can do many tasks, each set in plain language
- results improved predictably with more compute and data
- commercial success paid for ever bigger models

%% Not covered here: how pretraining and post-training work (Pretraining; Post-training); whether "it just predicts the next token" means it can't be capable ([[AI capabilities skepticism]]); whether future AI will be built mainly from LLMs ([[Beyond LLMs]]). %%

%% Why this node, and why these parts: Nearly every current capability and risk discussion assumes the learner knows what an LLM is, and Module 3 (training, personas, agents) builds on it, so it's needed even though it's off the module's main theme. The basic terms are the vocabulary people use without explaining (tokens, context window, system prompt, base vs. chat model); knowing them at the level of a sentence each is enough to follow conversations, and they set up the skepticism and training nodes without teaching them. The prompt-and-context ability is there because "what you put in steers what comes out" is the main practical intuition the scope note asks for, and it underlies later ideas such as personas and prompt injection. The milestones and the reasons give the "how they became the main route" part of the scope note at intuition level: a short history learners will hear referred to, and why text prediction turned out to be general. Pretraining and post-training are named only as the two phases, as the scope note says. We left out architecture detail (attention, embeddings), which isn't needed at this level, and reasoning models and agents, which belong to Module 3. %%

## Self-check
How well could you explain to a newcomer what a large language model is, how it produces its answers, and how these models came to lead AI?
- Easily. I could explain all three and handle a newcomer's follow-up questions. → mastered
- I know roughly how they work and the usual terms, but I couldn't say how they came to lead. → check
- I use chatbots, but I couldn't explain what's going on inside one. → prime
- I'm not sure what a language model is. → learn

## Requires

## Helpful first
- [[Machine learning]]
- [[Neural networks]]
- [[Scaling laws]]

## Lenses
Underneath every chatbot reply, a model does one thing over and over: predicting what comes next. Start with the opening of 3Blue1Brown's chapter on transformers. Watch up to 6:43 (where he says "In this chapter…"), then the short passage on context size (19:45–20:20). It shows how a model that only continues text is turned into a chatbot, and where the system prompt fits in. You can skip over the details of attention.

- [[../Lenses/3blue1brown-transformers-the-tech-behind-llms-deep-learning-chapter-5|Transformers, the tech behind LLMs (3Blue1Brown)]]

If the two phases of training are new to you, this shorter video by the same author covers them. It explains why a model trained to autocomplete internet text isn't yet a good assistant.

- Optional: [[../Lenses/3blue1brown-large-language-models-explained-briefly|Large Language Models explained briefly (3Blue1Brown)]]

Why did this approach become the main route by which companies are pursuing general AI? The next lens describes the shift from one system per task to one model adapted to many. It explains the bottleneck that went away once models learned from unlabelled text, and what a prompt alone can do thanks to few-shot learning. The Level 1 reading on scaling laws covers the predictable gains from scale.

- [[../Lenses/AI Safety Atlas - Capabilities - Foundation Models|Foundation Models (AI Safety Atlas)]]

If the milestones are new to you, read Simon Willison's 2023 talk from the start through its brief timeline. He picks out the steps he treats as turning points.

- Optional: [Catching up on the weird world of LLMs (Simon Willison)](https://simonwillison.net/2023/Aug/3/weird-world-of-llms/)

That's the working picture. The cards go further: how a base model becomes an assistant, and why GPT-3 changed minds about scale.

- Going further: [[../Lenses/andrej-karpathy-1hr-talk-intro-to-large-language-models|Intro to Large Language Models (Andrej Karpathy)]]: a late-2023 talk by an OpenAI founding member on what a model is, how pretraining produces a base model that "dreams" web documents, and how fine-tuning turns it into an assistant. Watch 0:20 to 21:05 ("LLM Inference" up to the Appendix), and "Multimodality" (33:32–35:00).
- Going further: [[../Lenses/gwern-the-scaling-hypothesis|The Scaling Hypothesis (Gwern)]]: an influential essay written soon after GPT-3 appeared, by a leading proponent of the view that scale is the main route to general AI. Read the opening summary, up to "Meta-Learning", on what GPT-3's ability to learn new tasks from a few examples suggested.

## Tests
#### Question: Open
id:: 0a2a8ec0-69d0-466a-a26b-fc26955192a6
level:: basic
content:: What is a large language model, and how does it produce text?
example-answer:: A large language model (LLM) is a neural network trained on vast amounts of text to predict what comes next. It writes one token (a small chunk of text) at a time: given the prompt and everything else in its context, it predicts which tokens are likely to come next, one is picked and added to the text, and it repeats.
assessment-instructions:: Target mental model: A large language model is a neural network trained on vast amounts of text to predict the next token, a small chunk of text such as a word or part of a word. It produces text by repeatedly predicting likely next tokens given everything in its context (the prompt and any earlier text), choosing one, adding it to the text and predicting again. What is in its context steers what it writes.

#### Question: Open
id:: 61832399-a7f2-40b4-8706-dfc13d78b187
content:: You send a chatbot exactly the same message in two fresh conversations and get two differently worded answers. Using how a language model picks each token, explain why. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says the model gives probabilities for many possible next tokens and one is picked at random according to those probabilities (sampling), so the two runs can pick differently, and each different pick changes what follows. Accept "there is randomness in how the next word is chosen" if it is tied to choosing among likely next tokens. Doesn't count if it says the model looks up stored answers, learned or changed between the conversations, or is malfunctioning.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "At each step the model gives odds for many possible next tokens and one is picked at random by those odds, so two runs can take different paths from the first token that differs."

#### Question: Open
id:: 61e9fabb-e649-4df3-9669-f8ca3b47df38
content:: Early in a long conversation, a user tells a chatbot "From now on, reply only in French." It does so for the rest of that conversation, even when later messages are in English. In a new conversation, it replies in English again. Assume the chatbot has no memory feature that saves notes between conversations. Explain both behaviours in terms of what the model takes in when it writes each reply. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: In the first conversation, the instruction is still part of the model's context (the earlier turns are given to the model again each time it replies), so it keeps steering each reply.
- 50: The new conversation starts with a fresh context that doesn't contain the instruction, and the first conversation didn't change the model itself (its weights), so nothing carries over. Doesn't count if it says the model learned the instruction into, or forgot it from, its training or weights.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "In the first chat the instruction stays in the context the model reads each time it replies. A new chat starts with a context that doesn't contain it, and the model itself wasn't changed by the first chat."

#### Question: Open
id:: 4a974033-7448-4d41-9c40-ca763c047139
content:: A company builds a customer-service chatbot on a general-purpose LLM, without training the model any further. The chatbot calls itself "Max" and politely declines to discuss anything but the company's products, though no user asked it to do either. Where do these behaviours most likely come from, and how do they reach the model? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: A system prompt: instructions written by the company (the developer or operator), not by the user. Accept "hidden instructions from the company".
- 50: How they reach the model: the system prompt is text put into the model's context, which the model takes in along with the conversation each time it replies. The answer needn't say where in the context it sits (usually before the user's messages) or that users usually don't see it. Doesn't count if the only source given is the model's training.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "From a system prompt: the company's own instructions, placed in the context ahead of the user's messages, which the model reads every time it replies."

#### Question: Choice
id:: 25c567e5-84ca-470a-b0cb-d9362608fe72
content:: A model's context window holds 1 million tokens. Which of these best describes how much ordinary English text fits in it?
options::
- [x] Somewhat fewer than 1 million words, as many words take more than one token
- Exactly 1 million words, since the model reads one word at a time
- About 1 million letters, since the model reads one letter at a time
- Several million words, since each token stands for a whole phrase
shuffle:: true

#### Question: Choice
id:: fddadae3-ac0d-4c99-9ed1-18730dcc9470
content:: A base model has been pretrained but has had no post-training. Given the text "What is the capital of France?", what does it do?
options::
- [x] Continues the text the way a document starting like that might go on
- Replies in the friendly voice of a helpful chat assistant
- Returns the closest matching passage stored from its training text
- Waits for instructions, since it has no system prompt to follow
shuffle:: true

#### Question: Open
id:: 441fb2d0-e3ee-436a-bcc1-ed3962fa435f
content:: GPT-3 (2020) was a base model: pretrained on text, but not trained to chat or follow instructions. Without training it any further, how could you write a prompt that gets it to translate English product names into French? Say what the prompt would contain, and why GPT-3 would then produce a translation. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What the prompt contains: a few examples of English names with their French translations in a consistent pattern, ending with a new English name and the start of the pattern, the translation left blank. Accept an instruction line added to the examples. Doesn't count if the answer relies on retraining, fine-tuning or extra training data.
- 50: Why it works: the model continues text, and the most likely continuation of such a pattern is the French name; it picks up the task from the examples in its context (few-shot or in-context learning). Accept "it predicts what comes next, and what comes next in this pattern is a translation".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Write a few lines like 'garden chair → chaise de jardin', then end with 'coffee mug →'. GPT-3 predicts what comes next, and the likeliest continuation of that pattern is the French name."

#### Question: Open
id:: aa523433-2a8f-4aa6-871c-2f323693686f
content:: Image classifiers of the 2010s needed millions of photos labelled by people. LLMs were trained on huge amounts of internet text that nobody labelled. What served as the right answers the model learned from? And why did that matter for how large LLMs could become? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The text itself: at each point, the actual next token (word) in the text is the right answer the model's prediction is checked against, so the data labels itself. Accept "self-supervised learning" if the answer also says the next word is the target.
- 50: Why it mattered: with no human labelling needed, the training data could grow to a large share of the internet's text cheaply, removing the labelling bottleneck and allowing very large models trained on very large datasets.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The next word in the text is the answer for each prediction, so the text labels itself. With no costly human labelling, they could train on vastly more data."

#### Question: Open
id:: f6b18404-912a-4de2-8897-206c01cff231
content:: Training on text, rather than on, say, video games or photos, produced systems that are useful for a remarkably wide range of tasks. What is it about text that made this possible? Give one reason. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: text records a huge range of human knowledge and skills (facts, science, code, arguments, instructions, conversation), so a model that learns to predict it well picks up much of that; tasks can be described in plain language, so one model trained on text can be asked to do many different tasks just by saying what is wanted. Doesn't count if the only reason given is that a lot of text is available, since that explains the amount of data, not the range of tasks.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Text is where people have written down most of what they know and can do, from science to code, so predicting it well means picking up a lot of that."

#### Question: Choice
id:: 9d67f1bc-c37e-489f-ad5d-4db9579706d2
content:: When ChatGPT launched in November 2022, what was mainly new about it compared with the original GPT-3 of 2020?
options::
- [x] A model trained further to follow instructions and converse, offered free as a chat app
- A model trained on roughly a hundred times more text than GPT-3 had seen
- The first model that could answer questions about images as well as text
- The first model able to write fluent essays and code from a short prompt
shuffle:: true

#### Question: Open
id:: 2919123b-c1cb-4ed1-8c3a-62a5c5500b6e
content:: ChatGPT gained an estimated 100 million users within about two months of its launch in November 2022. How did commercial success like this help make LLMs the main route by which companies are trying to build general AI? Name the mechanism. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Links the success to money or resources for bigger models: it showed large demand for LLM products, bringing in revenue and very large investment (such as Microsoft's in OpenAI) and drawing rival companies into building LLMs, which paid for training ever larger models. Doesn't count if it only says LLMs became famous or popular, without linking that to funding or resources.

The 100 million figure is an analysts' estimate (UBS, reported in February 2023); the marking doesn't depend on it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It showed huge demand, so investors and rival companies poured money into LLMs, which paid for training ever bigger ones."
