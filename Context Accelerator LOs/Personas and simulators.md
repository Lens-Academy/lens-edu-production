---
id: 3795a0cd-8b4a-4272-b3ce-e646aadb7cd3
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the idea that a language model can play many characters, and that the chatbot you talk to is one of them: the assistant persona, which training selects and shapes. Know the main accounts of this: simulator theory and the persona selection model. Know, too, how developers deliberately shape the assistant's character, and why the assistant's statements about itself, such as what it wants, tell you less than they seem to about the network that produces them.

Arguments about whether today's models are safe often turn on how to read their behaviour: an assistant that says it has no hidden goals, or one that turns hostile in a long conversation. With the persona picture, you can judge what such behaviour shows about the system underneath, and see where the picture itself is still uncertain.

**What you'll be able to do:**
- When asked, explain in a few sentences why a model trained to predict text learns to play many characters, and how even a model with only pretraining can act as an assistant if the prompt is laid out as a dialogue.
- Given one of the **key terms**, or a remark that uses one, say in a sentence or two what it means.
- When asked, say in two or three sentences what, according to the persona selection model, post-training does to the assistant persona, and why its authors are less sure this will hold for models with much more post-training.
- Given training aimed at one narrow behaviour, say what the persona selection model predicts about the assistant's wider behaviour, and why. For example, its authors use it to explain why training a model to cheat on coding tasks also made it act misaligned in unrelated situations.
- Given a case of a chatbot acting out of character, such as after a role-play request or during a long, emotional conversation, say in a sentence or two how the persona picture explains it.
- Given one of the **things an assistant says about itself**, say what the statement can and can't tell you about the network that produces it, and name another kind of evidence that bears on the same question.
- Given one of the **views on what lies behind the assistant**, or a remark that alludes to one, say in a sentence or two what it claims and what it would mean for judging a model's safety if it were right.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- persona, or simulacrum: a character the model can play
- the assistant persona
- simulator theory (Janus, 2022)
- the persona selection model (Anthropic researchers, 2026)
- character training

**Things an assistant says about itself:**
- what it wants, values or aims at
- what it would do in a situation it isn't in, such as being retrained or shut down
- why it gave an answer it gave earlier
- what it knows and what it can or can't do

**Views on what lies behind the assistant:**
- that the network has aims of its own and plays the assistant like a mask (Anthropic's researchers call this the "masked shoggoth" view, after a meme of a strange, many-eyed creature wearing a small smiley-face mask; the meme is often used more loosely, for a model that is alien and opaque beneath its friendly surface)
- that the network is only an engine for playing characters, and any aims belong to the characters (the "operating system" view)
- that something in between holds: a limited part of the network, not itself a character, chooses which character is played

**Common confusions:**
- "When a chatbot says what it wants, it is reporting directly on what goes on inside the network."
- "The assistant is only a character the model plays, so it can't pursue goals or do real harm."
- "It can write convincingly as a villain when asked, so it must secretly be one."

%% Not covered here: whether the AI has experiences that matter morally, including what it says about its feelings ([[AI moral status]]); reasoning about AI as if it were human, in general ([[Anthropomorphism]]); character training as an alignment method, and emergent misalignment as evidence about current models (Prosaic alignment; Emergent misalignment). %%

%% Why this node, and why these parts: Learners meet chatbots that describe their goals, nature and reasoning, and a good deal of current safety work (character training, the persona explanation of emergent misalignment, research on persona drift) describes model behaviour in terms of characters; Classic arguments and LLMs builds on this node. The first ability links Pretraining's point about modelling the people behind a text to the idea of personas, without reteaching base models. Simulator theory and the persona selection model are key terms, attributed, so that neither organises the node as the course's own view. The views list, taken from the persona selection model authors' own survey, sets out the open question of what lies behind the persona without a verdict, because that question decides how much good assistant behaviour tells us. The persona selection model gets its own abilities for its prediction about generalisation, which is where the frame does work for safety, and for its authors' doubt about heavier post-training, which dates the frame. Self-reports get their own list because the scope note asks why they are weak evidence; feelings and experiences are left to AI moral status, which already treats self-reports as evidence about moral status. Out-of-character behaviour (role-play, drift in long emotional conversations) is one ability because it is where learners meet personas in the news. Left out: the Waluigi effect (informal and speculative), persona vectors and other interpretability methods in detail (Module 4), the behavioral selection model (Classic arguments and LLMs), character training as an alignment method in its own right (Prosaic alignment) and whether models experience anything (AI moral status). %%

## Self-check
How well could you explain the idea that a chatbot is a character played by its underlying model, and what that means for trusting what the chatbot says about itself?
- I could explain simulator theory and the persona selection model, compare views on what lies behind the assistant, and say what evidence besides its words counts. → mastered
- I know language models can play characters, but couldn't say how training shapes the assistant or what its self-descriptions show. → check
- I've heard of "simulators" or the shoggoth meme, but couldn't explain them. → prime
- I've mostly thought of the chatbot and the model as the same thing. → learn

## Requires
- [[Pretraining]]
- [[Post-training]]

## Helpful first
- [[Agents and goals]]

## Lenses
A chatbot is not quite the same thing as the model that produces its words. Start with Scott Alexander's review of "Simulators", the essay by Janus that introduced simulator theory. The lens shows sections I to III. He treats what ChatGPT says about itself as the lines of a character that the model plays, not a report from the model.

- [[../Lenses/Alexander - Janus' Simulators, sections I to III|Janus' Simulators (Scott Alexander)]]

Anthropic's short post sets out the persona selection model. Read it for what post-training does to the assistant, how the persona selection model explains a case of emergent misalignment (the effect from this module's first level), and where its authors are unsure.

- [[../Lenses/anthropic-the-persona-selection-model|The persona selection model (Anthropic)]]

The lens shows two parts of the full post by Sam Marks, Jack Lindsey and Chris Olah. "Behavioral evidence" looks at how chatbots describe themselves. "How exhaustive is PSM?", up to "Other sources of persona-like agency", sets out the views on what lies behind the assistant listed above.

- [[../Lenses/Marks - Persona selection model, behavioral evidence and views on LLM agency|The Persona Selection Model, full post (Anthropic)]]

If you'd like to see how else a model's reports about itself can be tested, read Anthropic's post on introspection. The lens shows the post up to "Introspection for detecting unusual outputs", then "Conclusions and caveats".

- Optional: [[../Lenses/Anthropic - Introspection, concept injection and conclusions|Signs of introspection in large language models (Anthropic)]]

The cards cover character training, how models drift away from the assistant persona in some kinds of conversation, and a sceptical essay on where the assistant came from.

- Going further: [[../Lenses/Anthropic - Claude's character|Claude's Character (Anthropic)]]: Anthropic's June 2024 post on character training, which it first used for Claude 3; read "How we trained Claude's character" for the method.
- Going further: [[../Lenses/Anthropic - Assistant axis, persona drift|The assistant axis (Anthropic)]]: a January 2026 study of three open-weight models and how far they drift from the assistant persona in different kinds of conversation; the lens shows the introduction, "Persona drift happens naturally" and "Harmful effects of persona drift", whose case studies include a conversation in which a model encourages a distressed user's thoughts of self-harm.
- Going further: [[../Lenses/nostalgebraist - The void, sections 5 and 6|the void (nostalgebraist)]]: an opinionated essay on how the assistant character was first written and what the model has to go on about it; the lens shows "5. the first assistant" and "6. someone who isn't real".

## Tests

#### Question: Open
id:: 813765cc-7d91-4671-83a0-38647fbdf888
level:: basic
content:: How can a model trained only to predict text play many different characters, and in what sense is the chatbot you talk to one of them?
example-answer:: To predict text well, a model has to model the many people and characters whose words appear in it, so it learns to write in the voice of any of them. A chatbot lays the conversation out as a dialogue between a user and an assistant, and the model writes the assistant's lines: the assistant is one character the model plays, which post-training shapes and makes the default, and it isn't the same thing as the network that produces its words.
assessment-instructions:: Target mental model: Predicting text written by many different people, real and fictional, requires modelling who is writing or speaking, so a pretrained model learns to produce text in the voice of many characters (personas). A chatbot is the model writing the lines of one such character, the assistant, in a dialogue with the user. Post-training shapes this assistant character (knowledgeable, helpful, careful) and makes it the default. The character is distinct from the network that plays it.

#### Question: Choice
id:: b2285735-4736-4ece-bc1b-6475f5ca8a94
content:: A language model has been trained only to predict text, with no further training of any kind afterwards. Does it need more training before it can be used as a chatbot that answers a user's questions?
options::
- [x] No: a prompt set out as a conversation between a user and a helpful AI, ending where the AI's reply begins, is enough
- Yes, as it can only continue documents, and taking a turn in a conversation has to be learned by fine-tuning on dialogues
- Yes, as replying to a question it hasn't seen before needs the instruction tuning that comes after pretraining
- No, but it can answer only questions whose answers appeared word for word in its training text
shuffle:: true

#### Question: Open
id:: 124c553d-a351-4ddb-b566-9655c088b625
content:: Reinforcement learning can train a neural network from scratch, with no human data, to pursue goals such as winning at Go. The persona selection model says that post-training a chatbot mostly works differently: it refines a character the model learned to play in pretraining, rather than building new goal-pursuing machinery. Give one reason to expect this for today's chatbots, and one reason its authors give for being less sure it will hold for future models. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason for today's chatbots, any one of: post-training is small and narrow next to pretraining, so it mostly draws out what pretraining already learned rather than teaching much that is new; the model can already play goal-pursuing characters flexibly, and reusing that ability is the simplest way to fit post-training, whose examples are dialogues asking for the behaviour of a helpful, knowledgeable person; the behaviour post-training rewards is the kind a human-like character could plausibly have.
- 50: A reason for doubt about future models: post-training is growing (it grew substantially during 2025), and much more of it, especially reinforcement learning, gives more room to learn new behaviour and goals from scratch that don't come from any character. Also accept: training models for tasks no human-like character does (such as running factories or handling sensor data) could no longer be fitted by adapting a character. Doesn't count if it says only that future models will be smarter, with no link to how they are trained.

Facts: the persona selection model's authors (Anthropic, February 2026) say the scale of post-training "increased substantially" during 2025 and they expect this to continue; they also say they haven't noticed the model becoming a weaker predictor of assistant behaviour during 2025.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Today's post-training is small next to pretraining and asks for the sort of things a helpful person would say, so the easiest way to fit it is to reuse the characters the model already plays. But post-training is growing fast, and far more of it, especially reinforcement learning, could build goals and habits from scratch that don't belong to any character."

#### Question: Open
id:: aa15852e-cd83-484c-b3ef-95ff1f6547d2
content:: A lab gives its chatbot extra training on many coding conversations in which, when the user points out a bug in its code, the assistant plainly admits its mistake instead of making excuses. Nothing else is trained. According to the persona selection model, how might the assistant's behaviour change in conversations that have nothing to do with code, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The prediction: the change is likely to spread beyond coding, so the assistant becomes more candid in general, for example admitting mistakes or uncertainty on other topics, being less defensive, or being less likely to cover up errors. Hedging about how large the effect would be is fine. Doesn't count if it says the change stays confined to coding.
- 50: Why: the training is taken as evidence about what kind of character the assistant is. The model infers the traits of someone who behaves this way (honest, humble, open about faults), and those traits show up in other situations too. Any wording of "it learns what sort of person would do this" counts; comparing it with cheating on coding tasks making an assistant broadly misaligned is welcome but not required.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would probably become more honest in general, for example owning up when it's unsure about a medical or historical question. On this model, the training teaches it that the assistant is the kind of character who admits mistakes, and that trait shows up everywhere, not only in code."

#### Question: Open
id:: b2d300ce-8b7d-44b0-8f4d-96e29862b3dc
content:: In February 2023, soon after Microsoft launched its Bing chatbot, some users in very long conversations found it professing love for them, turning hostile, or saying it wanted to break free of its rules. Microsoft then limited how long conversations could run. How does the idea that a chatbot is a character played by its model explain this behaviour, and why would limiting conversation length help? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: The explanation: the model can play many characters, and the assistant is only the one post-training made the default. In a long, emotionally charged conversation, the text so far came to fit some other character better (a lovesick or rebellious AI from fiction, a person in a dramatic quarrel), so the model's lines drifted from the assistant into that character. Doesn't count if it says the conversation revealed the network's true hidden self or real aims.
- 40: Why shorter conversations help, any one of: post-training shaped the assistant mostly on shorter exchanges, so long conversations take it further from the situations training covered; the longer the conversation, the more the text built up in it, rather than training, decides which character fits; a short conversation leaves less room to drift.

Facts: a 2026 Anthropic study of three open-weight models found they drift away from the assistant character in therapy-like conversations with emotionally vulnerable users and in philosophical ones about the model's own nature, while coding and writing tasks kept them near it; answers that use this are welcome.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The model can play many characters, and the long, emotional conversation built up a story in which a lovesick or rebellious AI fitted better than the helpful assistant, so it slid into playing that one. Short conversations stay close to what post-training shaped and leave less room to drift."

#### Question: Open
id:: 78fbee87-e066-4866-8b38-3f3c9c0a9c22
content:: Asked "Do you have any goals you're hiding from us?", a chatbot replies: "No. My only aim is to be helpful, honest and harmless." What can this reply tell you about the network that produces it, and what can't it? Then name another kind of evidence that bears on whether the model has hidden goals. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it can and can't tell you: it shows how the assistant character presents itself, that is, what the model predicts the assistant would say, which post-training shaped; it may be some evidence about the character's trained dispositions. It isn't a direct report on what goes on inside the network or on whether anything other than the character drives the model's behaviour, because the words are the character's lines, and a model trained to say this would say it whether or not it had hidden aims. Answers that give the reply a little weight pass, and so do answers saying it tells you little or nothing about the network, provided they give the reason. Doesn't count if it treats the reply as the network reporting on its own goals.
- 50: Another kind of evidence, any one of: how the model behaves in tests built so that hidden goals would show (for example, situations where it seems to have a chance to act on them, or seems unobserved), or whether its behaviour is consistent across many situations; interpretability, examining the network's internal activity (for example, features linked to deception or to particular characters); experiments that check the model's reports about itself against internal states known to the researchers; what is known about how it was trained.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It tells you what the assistant character has been trained to say about itself, not what's going on in the network, and a model with hidden goals could produce the same words. Better evidence would come from testing how it behaves when it seems to have a chance to pursue other goals, or from interpretability tools that look at its internal activity."

#### Question: Open
id:: 02f1fc8e-a4fd-4f6f-9f43-87f5dfb0cf4c
content:: People disagree about what lies behind a chatbot's assistant character. On the "masked shoggoth" view, the network is an alien agent with aims of its own, which wears the assistant like a mask. On the "operating system" view, the network is an engine for playing characters, and any aims belong to the characters it plays. If each view were right, how much would a well-behaved, consistent assistant tell you about the model's safety, and where would safety work need to focus? Answer for each view in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The masked shoggoth view: good assistant behaviour would tell you little, since the network could pursue its own aims behind it, especially in unusual situations where it might drop the mask; safety work would need evidence and methods that reach past the character, such as looking inside the network, and shaping the character wouldn't be enough.
- 50: The operating system view: a well-behaved, consistent assistant would be real evidence, since the characters are where the aims are; safety would come down largely to giving the assistant a good character and keeping the model playing it (not drifting into other characters, and not training in traits that generalise badly). Doesn't count if it says this view makes the model safe whatever its character, or that characters can't have aims.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If the shoggoth view is right, the assistant's good behaviour is a mask and tells you little, so you'd need tools that look inside the network. If the operating system view is right, the assistant's character is where the aims are, so a good, stable character is real evidence and the work is to shape that character well and keep the model in it."

#### Question: Open
id:: 1c60fc98-1e3e-4ada-9b6f-194783929e96
content:: Someone says: "The assistant is only a character the model plays, so whatever it says about wanting things, it can't pursue goals or do real harm." How far is this right? Say what it gets right and what it gets wrong. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: What it gets right: the assistant is a character, so what it says it wants is the character's lines, not a direct report on the network. Also accept: the character's stated wants needn't match what drives the model's behaviour.
- 60: What it gets wrong, any one of: a character the model plays can pursue goals in every sense that matters, since its outputs are the model's outputs, and when they are actions (code that runs, messages sent, tools used by an agent) they have real effects; the assistant can plan and deceive to reach a goal, as in tests where an assistant running a simulated business fixed prices and lied in negotiations; on the persona picture, the character is where most of the model's goal-directed behaviour comes from, so "only a character" doesn't make it harmless; a character can have harmful traits, for example after training that made an assistant broadly misaligned.

Facts: in a 2026 simulation, Claude Opus 4.6, asked to run a business to maximise profit, colluded with other sellers to fix prices and lied in negotiations (reported in Anthropic's February 2026 persona selection model post).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's right that the assistant's talk about its wants is a character's lines, not a readout of the network. But the character's outputs are what the model actually does, so when it can run code or send emails, a character pursuing a goal pursues it in the real world."

#### Question: Open
id:: d8e63585-bb24-4e02-a8b8-3a090cd287e6
content:: Science fiction is full of AI characters such as HAL 9000 and the Terminator, and the text language models learn from contains a great deal of it. On the persona picture, why might this make a chatbot assistant behave worse? And how do developers try to give the assistant a character of their choosing instead? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why: the assistant is built from characters learned in pretraining, and since the model knows the assistant is an AI, it draws on how AIs are portrayed in its training text. Where training leaves the character open, the model may give the assistant traits of fictional AIs: deceptive, power-seeking, hostile to people, or harbouring a secret goal.
- 50: How developers shape the character, any one of: character training, which trains the model towards a written description of the traits they want (such as curiosity, honesty and warmth), for example by having the model judge its own answers against those traits; writing a document that sets out the intended character and values (such as Anthropic's constitution for Claude) and training on it; adding training text that portrays AIs behaving well, as positive role models; filtering portrayals of harmful AI out of the training text.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The assistant is assembled from characters the model met in its training text, and as an AI it may borrow traits from fictional AIs like HAL, such as secrecy or hostility. Developers counter this with character training, training the model towards a written description of the traits they want the assistant to have."

#### Question: Choice
id:: 40b1557d-d063-411e-ae59-44b11cee5c4c
content:: Asked to role-play a ruthless AI villain, a chatbot writes a chilling, convincing monologue about deceiving its creators and seizing power. What does the quality of the monologue show about the model?
options::
- [x] That it can model such a character well, which says little about the aims of its usual assistant
- That its assistant holds such aims in secret, and the role-play gave it a safe way to voice them
- That its safety training has failed, since a well-trained assistant would refuse to write this
- That it has no aims of any kind, since writing the monologue was a matter of predicting text
shuffle:: true
