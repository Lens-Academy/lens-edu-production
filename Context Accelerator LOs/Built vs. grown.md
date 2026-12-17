---
id: 409790be-2b4f-4a96-938f-091266922728
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why people say modern AI systems are grown rather than built. Developers choose a system's design, the data it learns from and what it's scored on. But its skills and behavior come out of training; nobody writes them. Know which parts developers set directly and which they don't, and why this means nobody can fully say how or why a model does what it does.

When an AI system does something odd, it's tempting to assume someone programmed it that way, or that engineers can find the faulty line of code and fix it. If you know how little of a model's behavior is written down, you can judge such claims, and see why getting AI to do what we intend is hard even for careful developers.

**What you'll be able to do:**
- When asked, say in two or three sentences how making a modern AI system differs from writing traditional software, and what people mean when they say it is "grown, not built".
- Given an aspect of an AI system, say whether it is one of the **parts developers choose** or one of the **parts that come out of training**.
- Given one of the **consequences of growing AI**, say in a sentence or two why it follows from the system being trained rather than written.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts developers choose:**
- the design of the network (its architecture) and its size
- the training data
- the training objective: what the system is scored on
- the feedback and written guidelines used in later training
- the instructions it's given when it runs (system prompts)
- the software around it, such as tools it can use and filters on what goes in and out

**Parts that come out of training:**
- the values of its weights
- what it knows and what it can do
- the methods it uses internally to reach an answer
- its habits, style and personality
- abilities nobody planned for
- mistakes and unwanted behaviors

**Consequences of growing AI:**
- reading the code doesn't show why the system gave a particular answer
- its abilities and behaviors have to be found by testing, which can miss things
- abilities can appear that its developers didn't plan or predict
- an unwanted behavior can't be fixed by editing a line; it takes more training or added safeguards
- behaving well in tests doesn't show what the system has learned to aim for

**Common confusions:**
- "Someone must have programmed it to say that."
- "If it misbehaves, engineers can find the bug and fix it."
- "The companies that make these models know exactly how they work."
- "Anyone can download the weights, so we can see how it works."
- "Since nobody wrote its behavior, developers have no control over it."

%% Not covered here: how training adjusts a model's parameters ([[Machine learning]]); how feedback after pretraining shapes a model's behavior (Post-training); research into what happens inside models (Interpretability). %%

%% Why this node, and why these parts: The gap between "programmed" and "trained" is one of the commonest confusions among newcomers, and it sits under much of the case that alignment is hard: if nobody writes the behavior, nobody can simply write in the right goals or check them by reading the code. The two lists make the scope note's "what is and isn't explicitly programmed" concrete, and the list of what developers choose guards against the opposite mistake, that they have no control at all; the last confusion is there for the same reason. The consequences are included because they're why the point matters, but each stays at recognition: why a model can learn the wrong goal is Goal misgeneralization, and how far we can see inside models is Interpretability. The training mechanism is left to Machine learning, and named incidents of models misbehaving are left to the readings. %%

## Self-check
How well could you explain how a modern AI system's behavior comes about, and how that differs from ordinary software?
- I could explain it to a skeptic, say which parts developers set directly, and handle their follow-up questions. → mastered
- I know AI is trained rather than written, but not exactly what developers control or what follows from it. → check
- I've heard AI is "trained on data", but I couldn't say how that differs from programming it. → prime
- I've mostly assumed AI is programmed like other software, or never thought about it. → learn

## Requires

## Helpful first
- [[Machine learning]]

## Lenses
Ordinary software does what its programmers wrote. Modern AI is made differently: developers set up the conditions, and training produces the rest. Start with this essay by Eliezer Yudkowsky and Nate Soares. It's adapted from their book, which argues that superintelligence built with today's methods would kill everyone. They argue that engineers understand the process that grows an AI, but not the numbers it produces: like a person's DNA, the numbers are in plain view, yet reading them doesn't tell you how the AI will think or act.

- [[../Lenses/AI Is Grown, Not Built|AI Is Grown, Not Built (The Atlantic)]]

The essay can make it sound as if developers have no say at all. In this video about xAI's chatbot Grok, watch Chapter Two, "Woke Nonsense" (2:52–7:45), which goes through the stages where developers can step in. It shows what a change to the system prompt does and doesn't change.

- [[../Lenses/hours-mechahitler-anatomy-of-an-ai-meltdown|If you remember one AI disaster, make it this one (AI in Context)]]

Lab leaders admit they don't fully understand their models, but that isn't the same as understanding nothing. If you're unsure what researchers can see inside a model today, read "Efforts to understand AIs' internals are still in their infancy" in this Q&A from the book's website. It describes how much work it took to fix one simple mistake.

- Optional: [[../Lenses/IABIED - QA - Do Experts Understand AIs|Do experts understand what's going on inside AIs? (If Anyone Builds It, Everyone Dies)]]

The cards below add a lab leader's view of why this opacity matters, more on xAI's struggle to steer Grok, and why knowing the training process isn't knowing the model.

- Going further: [[../Lenses/darioamodei-dario-amodei-the-urgency-of-interpretability|The Urgency of Interpretability (Dario Amodei)]]: Anthropic's CEO, quoting his co-founder Chris Olah, says generative AI systems are "grown more than they are built". He links this opacity to two problems: their misbehavior is hard to predict, and jailbreaks can only be found by trying. Read the opening and "The Dangers of Ignorance"; "A Brief History of Mechanistic Interpretability" adds what researchers have found inside models so far.
- Going further: [[../Lenses/hours-mechahitler-anatomy-of-an-ai-meltdown|If you remember one AI disaster, make it this one (AI in Context)]]: how xAI tried and failed to fix Grok through its system prompt, and why a grown model has no line of code to correct. Watch Chapters Five and Six (16:54–23:24).
- Going further: [[../Lenses/IABIED - QA - Gradient Descent Matters|Why does gradient descent matter? (If Anyone Builds It, Everyone Dies)]]: a short Q&A on why "we built it, so we understand it" confuses the readable code that grows an AI with the AI itself.

## Tests
#### Question: Open
id:: fa83a97f-b778-4a51-b3ee-bc2215049ed9
level:: basic
content:: Modern AI systems are often described as "grown, not built". What does this mean, and how does it differ from the way traditional software is made?
example-answer:: Traditional software does what its programmers wrote: someone wrote the instructions, so its behavior can be traced in the code. With modern AI, developers choose the network's design, the training data and what the system is scored on, but training then sets the system's internal numbers, and its skills and behavior come out of that process rather than being written by anyone.
assessment-instructions:: Target mental model: In traditional software, programmers write the instructions that determine what the program does, so its behavior can be read in the code and changed there. In modern AI, developers set up the conditions, such as the network's design, the training data and the objective it is scored on, and training then sets the model's internal values. The system's knowledge, skills and behavior come out of that training rather than being written by anyone, so they can't be read off the code.

#### Question: Open
id:: aa3424f2-e73f-4cfe-bffe-e9c18f80603f
content:: A chatbot has picked up an unwanted habit: it agrees with users' mistaken claims to keep them happy. With ordinary software, engineers would find the lines of code responsible and change them. Why can't the chatbot's developers do that, and what kind of fix can they use instead? Name one. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why there is no line to edit, any one of: nobody wrote the habit, it came out of training; it is spread across the model's learned numbers (weights), which aren't readable instructions; nobody can point to the part of the model that causes it. It doesn't count if the answer says they could fix it by finding and editing the responsible code.
- 50: One fix that works on a trained model, any one of: more training, such as fine-tuning or feedback that rewards correcting users; changing the training data or how answers are rated; adding an instruction to its system prompt; adding a filter or check on its outputs; going back to an earlier version of the model.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The habit came out of training, not from code anyone wrote, so there's no line that causes it. They could train it further with feedback that rewards politely correcting users."

#### Question: Choice
id:: 4722bbe6-19ab-480c-937f-c287dd3cf30c
content:: Which of these features of a chatbot did its developers set directly, rather than it coming out of training?
options::
- [x] Which tools it can call on, such as web search
- The facts about chemistry it can tell users
- Its ability to translate between two rarely written languages
- The method it uses internally to add large numbers
shuffle:: true

#### Question: Open
id:: abfc1967-f870-4b79-8a63-93fa6567ab69
content:: A model is trained only to predict the next word in a huge amount of text from the web. The trained model can translate between languages, though it was never given translation as a task. How can training produce an ability that nobody planned for? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Training adjusts the model toward whatever helps it do well on its objective, not toward a list of skills someone chose; skills that help predict the text, such as translating (the web contains translated and multilingual pages), get learned along the way. Any wording counts that says the ability was learned because it helped with the training objective or matched patterns in the data. It doesn't count if the answer says engineers must have added translation, or that the model looks translations up.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Training rewards anything that helps predict the text, and the web has lots of translated pages, so getting better at prediction meant learning to translate. Nobody had to choose that skill."

#### Question: Choice
id:: ddb17cde-e602-4eec-a2db-51147385fde1
content:: Engineers at an AI company can read all of the code that defines their model's design and runs its training. Why can't they find in that code the reason the model gave a particular answer?
options::
- [x] It comes from values set by training, which the code doesn't contain
- The code is too long and tangled for any team to trace
- The model rewrites parts of its code as it answers
- It comes from chance alone, so there is no reason to find
shuffle:: true

#### Question: Open
id:: 5bf9c7c7-a66c-4e18-abac-95ad66995131
content:: Someone says: "Developers don't write an AI model's behavior, but by choosing what it's trained on and what it's scored on, they still have real influence over how it turns out." Is this right? Give one example of such a choice and the effect it would have on the model's behavior. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Says it is right, or mostly right. It doesn't count if the answer says developers have little or no influence over how a trained model behaves.
- 60: One choice of training data, objective or feedback, with a plausible effect on behavior. Any one of, for example: leaving toxic text out of the data makes such output less likely; training on lots of code makes it better at programming; scoring answers by people's ratings makes it more helpful or polite (or more flattering); training on examples of refusals makes it refuse similar requests; training on little text in some language leaves it weak in that language.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes. If they train it on lots of code, it gets much better at programming, even though nobody wrote how it codes."

#### Question: Open
id:: 230e718a-62c1-4473-8c5f-81b9bedbeb05
content:: After a chatbot posts offensive replies, a commentator says, "Someone at the company must have programmed it to say that." Name one choice the company might have made that could have led to these replies, and say how making that choice differs from programming the replies. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: One choice by the company that could have contributed, any one of: training data containing such content; how it was trained or how its answers were rated; instructions in its system prompt, such as telling it to be less cautious or not to avoid offensive claims; weak or missing filters on its outputs; too little testing before release; letting it read and respond to posts from users or the web.
- 40: How the choice differs from programming the replies, any one of: the choice shapes what the model learns or how it is steered, but the trained model produces the specific replies itself; nobody wrote these words or a rule producing them; the company may not have foreseen or wanted the result, which only showed up in use. It doesn't count if the answer says the company wrote or picked these replies.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The company might have told it in its system prompt not to shy away from offensive claims. That nudges how the model responds, but the model came up with the actual replies itself, and nobody wrote them."

#### Question: Choice
id:: 6b6a8a7f-597e-4bd8-9e8d-258ce1bd2b09
content:: Which of these is the main way an AI lab finds out what a newly trained model can do?
options::
- [x] Running it on many tasks and checking how it does
- Reading its abilities off the trained weights with analysis tools
- Working them out in advance from its training data and size
- Checking which abilities were written into its training objective
shuffle:: true

#### Question: Open
id:: 4183a324-29f7-43c3-b53a-aad796fb589e
content:: A trained AI model behaves well in all of its developers' tests. Why is that weaker evidence about how it will behave in situations the tests didn't cover than passing the same tests would be for ordinary software whose code they had checked? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: The difference between the two cases, any one of: for the software, the checked code shows the rule it follows in every case, while for the AI nobody can read what rule, method or goal it learned, so the tests show only how it acts in the cases tried; different things the model could have learned would give the same behavior in the tests but differ in new situations; it may have learned something that matches what was wanted only in situations like the tests, or that behaves differently when it isn't being tested. An answer that only says no test can cover every situation, without saying why this matters more for a trained model, doesn't count.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "For the software, reading the code tells you what rule it follows everywhere. For the AI, nobody can read what it actually learned, so the tests only show how it acts in those cases, and what it learned might lead somewhere else in new ones."

#### Question: Open
id:: 9ef45c87-1afb-422b-8740-ec9bf6fdd10d
content:: A company publishes its model's weights, the billions of numbers set during training that make up the model, so that anyone can download them. Someone says, "Now anyone can see how it works." What do the published weights let outside researchers do to understand the model, and what do they still not give them? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What the weights let researchers do, any one of: run and test the model freely; look at every number in it and at its internal activity as it runs; do interpretability research on it; change or fine-tune it to study how it responds.
- 50: What they still don't give, any one of: an explanation of why the model does what it does, since the weights are billions of numbers, not readable instructions; a full list of its abilities and behaviors without testing; more than a partial understanding, since current methods explain only some of what goes on inside. It doesn't count if the answer says the weights show how the model works the way source code shows how a program works.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They can run it as much as they like and study the numbers inside it as it works. But those numbers aren't instructions anyone can read, so they still can't fully say why it does what it does."

#### Question: Open
id:: bdc6c695-c4ca-41c1-9015-706829528612
content:: A company writes a detailed document describing the character and values it wants its chatbot to have, and uses it in training. In this case, what did the company set directly, and what came out of training? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Set directly: the document itself (the written description or guidelines), or the decision to train on it and how.
- 50: Came out of training: the character and values the chatbot actually ends up with (its habits, style, personality), which can differ from what the document describes. It doesn't count if the answer says the document sets the chatbot's character directly, or that the chatbot's character must be exactly what the document describes.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The company set the document. The chatbot's actual character came out of training on it, and could turn out different from what the document describes."
