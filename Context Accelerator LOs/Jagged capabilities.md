---
id: 77b20cd7-b7dd-4d7f-b986-43862a04eff7
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why AI capabilities are often called "jagged": the same AI system can be superhuman at some tasks and fail at others that look much easier. Know the main explanations people give for this unevenness, how much progress has been made on hallucinations, and the kinds of task that frontier AI systems still struggle with as of December 2026.

A single impressive result and a single silly mistake are both easy to over-read. If you know why AI abilities are uneven, you can judge what a particular success or failure tells you about a system. You won't take its weak spots as a sign that it's weak everywhere, or its strengths as a sign that it's strong everywhere.

**What you'll be able to do:**
- Given one of the **explanations for unevenness**, say in a sentence or two what it claims and name a kind of task that it helps to explain.
- Given a task, say whether frontier AI systems are likely to be strong or weak at it as of December 2026, using the **explanations for unevenness** and the **remaining weak spots** as reference points.
- Given one of the **points about hallucinations**, say in a sentence or two what it amounts to.
- Given one of the **mistaken inferences**, or a remark that makes the same mistake, say in a sentence what is wrong with it.

**Explanations for unevenness:**
- how much of the task appears in the training data
- whether answers can be checked automatically and used as a training signal (verifiability)
- whether the context a task needs can be given to the model as input
- what is hard for humans differs from what is hard for AI (Moravec's paradox)
- how models take in their input, as tokens rather than letters or a visual scene
- small error rates adding up over long tasks

**Points about hallucinations:**
- what counts as a hallucination
- why training and testing can reward a confident guess over "I don't know"
- that they have become less common in frontier models but haven't gone away
- the kinds of question where they remain common
- why checking sources still matters when using AI output

**Remaining weak spots (as of December 2026):**
- judgment tasks without quick, clear feedback
- choosing which research questions to pursue, as opposed to doing the engineering
- learning from experience on the job over weeks or months
- physical tasks in unfamiliar, messy settings, such as household chores
- staying reliable through long tasks without a person checking the work

**Mistaken inferences:**
- "It got this easy thing wrong, so it can't really be good at hard things."
- "It solved a hard problem, so it can surely handle everyday tasks reliably."
- "It still makes things up, so it's no use for serious work."
- "AI is bad at this today, so this will stay a human job."

%% Not covered here: what frontier systems can do now ([[Current AI capabilities]]); skeptical views that current AI is overhyped ([[AI capabilities skepticism]]); measuring how long a task AI can complete ([[AI time horizons]]). %%

%% Why this node, and why these parts: We're including this node because people's picture of AI is often set by one striking success or one silly failure, and both mislead: failures get used to dismiss risk, and successes to assume general competence. The explanations are there because knowing why abilities are uneven lets learners predict where the next gains and gaps are, instead of memorising a list that will date within months; verifiability matters most for risk, since coding and maths, the fastest-moving areas, are the checkable ones. Hallucinations get their own list because the scope note names them and "it makes things up" is the most common everyday reason people discount AI; we cover how they've changed, not rates, which vary wildly by test. The weak spots are dated and tested as kinds of task, not scores. The mistaken inferences are the clear-cut errors on both sides; the contested skeptical views belong to AI capabilities skepticism. We left out benchmark methodology (Benchmarks) and METR's task-length measure (AI time horizons). %%

## Self-check
When an AI aces something hard but fumbles something that looks easy, how well could you explain why?
- I could give the main reasons AI abilities are uneven, and predict where a new system is likely to be strong or weak. → mastered
- I know AI is uneven and could give a reason or two, but I couldn't predict where. → check
- I've noticed it happening, but I couldn't say why. → prime
- I haven't really thought about it. → learn

## Requires
- [[Current AI capabilities]]

## Helpful first
- [[Large language models]]
- [[Training data]]
- [[AI time horizons]]

## Lenses
The same AI system can solve olympiad maths and then fumble something a child could do. This node asks why, and what a single success or failure tells you. Start with this talk by Helen Toner, and read its sections "What is 'jaggedness'?" and "Why might AI keep being jagged?". She explains why some tasks give a clear training signal and others don't, and why it matters whether the context a task needs can be put in front of the model.

- [[../Lenses/toner-taking-jaggedness-seriously|Taking Jaggedness Seriously (Helen Toner, Rising Tide)]]

Making things up is the failure that people cite most often. In this short piece, OpenAI researchers compare a model to a student guessing on a multiple-choice exam, and say which facts can't be learned from patterns at all: arbitrary, rarely seen ones, such as someone's birthday.

- [[../Lenses/openai-why-language-models-hallucinate|Why language models hallucinate (OpenAI)]]

Some failures come from what a model is given to work with rather than from how capable it is. If you've wondered why a model that writes working code can miscount the letters in a word, read this post from "Example 4: LLMs" up to "Wrapping Up". It shows what the model sees, chunks of text rather than letters, compared with what you see.

- Optional: [[../Lenses/silentbob-seeing-through-the-eyes-of-the-algorithm|Seeing Through the Eyes of the Algorithm (LessWrong)]]

The cards below take up explanations that these readings only touch on: evolution and Moravec's paradox, and errors piling up over long tasks. The last card gives a different account of hallucinations.

- Going further: [[../Lenses/erdil-moravecs-paradox-and-its-implications|Moravec's Paradox (Ege Erdil, Epoch AI)]]: why skills that are old in evolutionary terms, like perception and movement, may be the hardest to automate, and which tasks this picture predicts will be automated earlier. Read the introduction, then "What explains performance differences between AIs and the human brain?" from "Moravec's paradox becomes relevant" to the end of that section.
- Going further: [[../Lenses/ord-is-there-a-half-life-for-the-success-rates-of-ai-agents|Is there a half-life for the success rates of AI agents? (Toby Ord)]]: if an agent has the same small chance of failing at every step, its chance of finishing falls off exponentially as tasks get longer. Read the opening summary, and the update at the end, which reports evidence that this simple model doesn't fully hold.
- Going further: [[../Lenses/IABIED - QA - Hallucinations Show Weakness|Don't hallucinations show that modern AIs are weak? (If Anyone Builds It, Everyone Dies)]]: Eliezer Yudkowsky and Nate Soares on hallucination as a model imitating a confident expert, and why fixing hallucinations wouldn't close the gap between what AIs are trained to do and what users want.

## Tests
#### Question: Open
id:: 6d9edba1-dd82-40f1-b291-46b1c69be977
level:: basic
content:: AI capabilities are often described as "jagged". What does that mean, and what is one reason it happens?
example-answer:: It means the same AI system can be superhuman at some tasks, such as competition maths or coding, while failing at others that look much easier to people, so its ability can't be summed up as one level. One reason is that AI improves fastest where answers can be checked automatically and used to train it, which is true of maths and code but not of many everyday judgment tasks.
assessment-instructions:: Target mental model: Calling AI capabilities jagged means one system's abilities are very uneven: it can match or beat experts at some tasks while failing at others that look much easier to humans, so how hard a task is for people is a poor guide to how hard it is for AI. This happens because AI ability depends on other things, any one of which is a correct reason: how much of the task appears in the training data; whether answers can be checked automatically and used as a training signal; whether the context the task needs can be given to the model as input; skills that feel effortless to humans, such as perception and movement, having been refined by evolution and being harder to automate than they look (Moravec's paradox); the model taking in its input as tokens rather than letters or a visual scene; or small errors adding up over long tasks.

#### Question: Open
id:: 7d23f188-816d-42a1-b467-b27b4198adda
content:: Language models sometimes give a confident, made-up answer when they don't know. Why can the way models are trained and tested encourage this over saying "I don't know", and what change to how answers are scored would push the other way? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: Why: most training and tests score answers only as right or wrong, so "I don't know" earns nothing while a guess is sometimes right, and a model that guesses scores higher on average, like a student guessing on a multiple-choice exam with no penalty for wrong answers. Any wording of "guessing earns more credit on average than admitting uncertainty" counts. Also accept that training text and human raters favour confident, expert-sounding answers over admissions of ignorance.
- 40: The change: score a confident wrong answer worse than "I don't know", or give some credit for admitting uncertainty (any one of: penalise wrong answers; reward saying it's unsure when it is; only reward answers above a confidence threshold). Doesn't count if it says only "train it on more accurate data".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Tests usually give a point for a right answer and nothing for 'I don't know', so guessing scores better on average, like guessing on a multiple-choice exam. Marking wrong answers down more than abstentions would reward admitting uncertainty instead."

#### Question: Open
id:: 63d3c8d8-a187-4dd3-ba6a-1799a08d11f1
content:: Language models that could write working software have miscounted the letter "r" in "strawberry". How does the way a language model takes in text explain the miscount, and why does asking the model to first write the word out with a space between each letter often fix the miscount? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: The model takes in text as tokens: chunks of characters, often whole words or parts of words, each turned into a number, not individual letters, so it doesn't directly see how many r's the word contains. Doesn't count if it explains the mistake only as the model being bad at counting, careless or unintelligent.
- 40: Spaced out, each letter typically becomes its own token, so the individual letters are now in what the model sees and it can count them. Accept "now it can see the separate letters".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It reads text as tokens, chunks of words, not letters, so it never sees the separate r's. With spaces, each letter becomes its own token, so it can count them."

#### Question: Open
id:: 964b6878-b114-423b-a2ce-c45707597ca0
content:: Frontier AI systems now solve hard maths problems, yet general-purpose robots still struggle to tidy an unfamiliar, messy kitchen reliably. Give two reasons why tasks that are effortless for people, such as seeing and handling everyday objects, can be harder to automate than tasks that experts find hard. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first reason, and 50: a second, different reason, from any of these:
    - Evolution: perception and movement were refined over hundreds of millions of years, so humans do them without effort and underrate how complex they are, while abstract reasoning is recent in evolutionary terms and feels hard to us though it may be simpler to automate (Moravec's paradox).
    - Training data: there is vast text, code and maths to learn from, but little recorded data of physical actions and their results.
    - Feedback: a maths answer or proof can be checked automatically and used to train the model, while attempts in the physical world are slow, costly and hard to score.
    - The physical world is varied and unpredictable, so small errors in seeing and moving add up and are hard to recover from.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Seeing and handling objects took evolution hundreds of millions of years to perfect, so they feel effortless to us but are very complex, while abstract maths is recent and only feels hard. Also, there's a huge amount of text and maths to train on and proofs can be checked automatically, but there's little data on physical actions and no quick way to score them."

#### Question: Choice
id:: 70f51ea3-9d73-45d9-ace9-e278dc03a5dc
content:: Code-writing models have often been much better at Python than at rarely used programming languages whose programs are equally easy to test automatically. Which explanation for uneven AI abilities best accounts for this?
options::
- [x] How much of the task appears in the training data
- Whether answers can be checked and used as a training signal
- What is hard for humans differs from what is hard for AI
- How models take in their input, as tokens rather than letters
shuffle:: true

#### Question: Open
id:: 8eccd921-8678-4bc2-8484-1c494a0f9479
content:: A colleague says: "AI keeps improving fastest at tasks like coding and maths, where answers can be checked automatically, so we should expect it to keep pulling ahead there faster than at tasks like giving policy advice." How far is that right, and why? And why does it matter for AI risk which tasks improve fastest? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Says it is right or mostly right, with the reason: an answer that can be checked automatically gives a cheap, reliable signal that can be used to train the model at huge scale (for example through reinforcement learning), so checkable tasks get far more effective training, while whether policy advice was good is slow and hard to judge. Qualifications (skills can carry over to harder-to-check tasks; developers find ways to score them, such as rubrics or AI graders) are fine but not needed. Doesn't count if it says the claim is wrong, or explains the gains only by computers being "logical".
- 40: Why it matters: coding (and maths) are central to building AI, so fast progress there can speed up AI research itself; or dangerous abilities whose results can be checked, such as finding software vulnerabilities, may grow fast too. Either route counts.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: when answers can be checked automatically, the checks can be used to train the model on huge numbers of attempts, which isn't possible when good advice is hard to recognise. It matters because coding is much of the work of building AI, so AI could speed up its own development."

#### Question: Choice
id:: a2d39624-9ee1-4780-8b47-cfb02ee6928c
content:: As of December 2026, at which of these did frontier AI systems do clearly worse than skilled humans?
options::
- [x] Judgment tasks without quick, clear feedback
- Abstract visual puzzles like those in ARC-AGI-3
- Proofs of competition-level maths problems
- Well-specified coding tasks of about an hour
shuffle:: true

#### Question: Open
id:: 8a69c1d7-61aa-4e18-8bee-239268b3a0bc
content:: A frontier AI system that performs at gold-medal level at the International Mathematical Olympiad is put in charge of an office's routine purchasing for several weeks, with nobody checking its work. Give two reasons to expect it to be less reliable at the purchasing job than its maths results suggest, even though the job looks easier. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first reason, and 50: a second, different reason, from any of these:
    - Over weeks the job takes many steps, small errors add up, and with nobody checking they aren't caught.
    - Maths answers can be checked automatically and used to train the model, which is a large part of why it is strong there; purchasing decisions give no quick, clear feedback on whether they were right.
    - This office's suppliers, systems, preferences and unwritten rules appear little or not at all in its training data, and are hard to put fully into its input.
    - It doesn't learn from experience on the job over the weeks, as a new employee would.
    - The job needs judgment calls (which supplier, whether to query an odd invoice), a weak spot for AI.
    Doesn't count if it says AI can't do everyday tasks at all.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Over several weeks it takes thousands of steps, and small errors add up with nobody catching them. And maths answers can be checked automatically, which is how it was trained to be good at them, while purchasing decisions don't give quick, clear feedback."

#### Question: Open
id:: d652cf52-c98e-4f79-87ab-f1c9492bf01d
content:: A manager says their team won't use AI for any serious work because "it still makes things up". As of December 2026, how far is that a good reason, and on which two kinds of question are frontier models most likely to make things up? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Partly: frontier models make things up less often than earlier models did but haven't stopped, so their output needs checking where errors matter; that calls for checking sources and output, not refusing to use AI, so "no use for serious work" doesn't follow. Also accept that work whose output can be checked (code with tests, references that can be looked up) suits AI despite hallucinations. Doesn't count if it says hallucinations are solved or no longer worth checking for, or that the manager is simply right.
- 50: Two kinds of question, 25 each, from: obscure or little-known facts (minor people, small organisations, rare events); citations, references, quotes or links; questions with a false premise (asking about something that doesn't exist); precise details such as dates, figures or names; recent events, when the model has no search.

As of December 2026, hallucinations are less common in frontier models than in earlier ones, but measured rates vary enormously by test and remain high on hard questions about obscure facts.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Only partly: frontier models make things up less than they used to but still do, so serious work needs checking rather than avoiding AI altogether. They're most likely to invent details about obscure people or facts, and citations."

#### Question: Choice
id:: 9ec33b5c-075d-4e2a-9ac2-4ff66cb5a245
content:: In a September 2025 test of reading the time from pictures of analogue clocks (ClockBench), the best AI model was right about 13% of the time, against about 90% for people. By December 2026, roughly what did the best model score on the same test?
options::
- [x] About 88%
- About 15%
- About 35%
- About 60%
shuffle:: true
