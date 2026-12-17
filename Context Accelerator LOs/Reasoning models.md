---
id: eed8a99e-11b7-4ed0-aa04-58ec8c6af6ef
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what reasoning models are: language models trained with reinforcement learning to work through a problem step by step, in a chain of thought, before they give an answer. Know how that training works on problems whose answers a program can check, why it makes these models strongest in maths and coding, and how they differ from the chatbots that came before them.

Since 2025 the leading models from the main AI companies have reasoned this way. Much of the news about AI capabilities is therefore about reasoning models, as is much of the news about problems such as models gaming the checks they are trained against. If you know how reasoning models are trained, you can judge which kinds of task that training reaches directly, and which depend on its gains carrying over.

**What you'll be able to do:**
- When asked, explain in a few sentences how a model is trained to reason by reinforcement learning on checkable answers (RLVR): what it is given, how its attempts are scored, and what the training makes more likely.
- When asked, say in a sentence or two what a chain of thought is, and how a reasoning model's chain of thought differs from the steps an earlier chatbot writes when asked to "think step by step".
- When asked, say what RLVR rewards (usually whether the final answer passes the check, not the steps on the way) and give one consequence of that. For example, a model's chain of thought can drift into text that is hard for people to read, and a flawed check can reward answers that pass it without doing the task.
- Given a task, say whether its answers could be checked automatically and, if so, by which of the **ways answers are checked automatically**. Then say how directly RLVR could train a model on that task. For example, a competition maths problem has one right answer to compare against; advice on a career change doesn't.
- Given one of the **behaviours learned through reinforcement learning**, say in a sentence or two how giving rewards for correct final answers could produce it without anyone training for it directly.
- Given one of the **differences from earlier chatbots**, say in a sentence or two how it follows from the way reasoning models are trained or used.
- When asked, say in two or three sentences what researchers disagree about on one question: whether RLVR teaches a model new abilities, or mainly brings out abilities that it already had from pretraining. Also say why the answer matters for how far this kind of training can go.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Ways answers are checked automatically:**
- comparing a final answer with a known correct one, as in maths problems
- running code against tests
- checking a formal proof with a proof checker
- checking that a response follows stated rules, such as a word limit or a required format

**Behaviours learned through reinforcement learning:**
- breaking a problem into smaller steps
- checking its own work and correcting mistakes
- dropping an approach that isn't working and trying another
- spending longer on harder problems

**Differences from earlier chatbots:**
- a chain of thought written before the final answer, which users often see only as a summary or not at all
- much stronger results on maths, coding and science problems, with smaller gains on tasks that have no clear right answer
- slower and costlier answers, with the amount of thinking often adjustable

**Common confusions:**
- "A reasoning model is just a chatbot that has been told to think step by step."
- "Reasoning models only help with maths and code."
- "A model that is superhuman at competition maths will be as strong at any task that takes careful thought."

%% Not covered here: letting a model think longer as a way to scale (inference scaling, [[Scaling laws]]); using the chain of thought to catch misbehaviour, and whether it shows the model's real reasoning (Chain-of-thought monitoring); models exploiting a flawed check ([[Specification gaming]]). %%

%% Why this node, and why these parts: Since late 2024 much of the capability progress, and many of the newest safety findings (reward hacking in training, chains of thought as a window into a model), have come from reasoning models, so learners need a working picture of how they're made before Specification gaming, AI agents and Module 4's chain-of-thought monitoring. The RLVR ability is the core: it's the one new training idea, and it explains the rest. The "what RLVR rewards" ability is there because outcome-only rewards are what make both reward hacking and odd chains of thought possible; it names the consequences without teaching monitoring or specification gaming, which have their own nodes. The checking list and the task ability make "why strongest in maths and coding" testable in a way that transfers to new tasks; the list adds format and rule checks because they are part of RLVR as first described (Tülu 3), and leaves out graders that are themselves models, which blur the line with RLHF. The behaviours list is what makes reasoning models more than "chatbots told to think": abilities like self-correction appeared from outcome rewards alone (DeepSeek-R1-Zero). Chain of thought is taught here as the scope note says, at the level of what it is and how training it differs from prompting for it. We left out an ability on naming early reasoning models and their dates: it tested recall of a date that the OpenAI card states, and "dates, slowly" in the scope note is about how fast the node goes stale, not a request to teach dates; o1 and DeepSeek-R1 still appear in the readings. The confusions cover both overreading and underreading maths gains. Whether RLVR teaches new abilities or mainly brings out ones from pretraining gets one ability, stated as an open research question with no side taken: Reinforcement learning leaves it to this node, it bears directly on how far RL scaling can carry capabilities, and it is the plain version of the "is it really reasoning?" debate, which stays in AI capabilities skepticism. Left out: process reward models, distilling reasoning into smaller models, RL compute figures (Scaling laws and Pretraining handle the compute picture), and any claim about how monitorable chains of thought are (Chain-of-thought monitoring, from the fact sheet). %%

## Self-check
How well could you explain how reasoning models are trained, and why they improve more on some tasks than others?
- I could explain the training to a skeptic, predict which new tasks it would help most, and discuss how far its gains carry over. → mastered
- I know they're trained to think before answering, but couldn't say how that training works or why some tasks gain more. → check
- I've used or heard of "thinking" models, but couldn't say what makes them different. → prime
- I'm not sure what a reasoning model is. → learn

## Requires
- [[Reinforcement learning]]
- [[Large language models]]

## Helpful first
- [[Pretraining]]
- [[Post-training]]

## Lenses
Reasoning models are trained with reinforcement learning on problems whose answers can be checked. The core video for the Reinforcement learning outcome, by Andrej Karpathy, explained this training; this lens picks up his video where that one stopped and shows a model trained this way. If you skipped that outcome, watch the first part of its Karpathy video before this one. Nobody writes the model's long chains of thought for it to copy: they come out of the training. He recorded the video in early 2025, so the models he names are dated.

- [[../Lenses/Karpathy - Deep Dive into LLMs, thinking models (video only)|Deep Dive into LLMs: thinking models (Andrej Karpathy)]]

Garrett Baker's notes from an alignment course describe how labs run this training today, and one way it goes wrong. Read from the start of the lens and stop at "Recap 2", where the text begins "So this is how you train an LLM".

- [[../Lenses/Iliad/A.3 Alignment in Practice 2/Iliad A.3.4 - RLVR|RLVR (Iliad)]]

The cards below look at which tasks suit this training, at the first reasoning model, and at an open research question: whether the training gives a model new abilities or brings out ones it already had.

- Going further: [The promise of reasoning models (Epoch AI)](https://epoch.ai/gradient-updates/the-promise-of-reasoning-models): Matthew Barnett's early-2025 view of which tasks reasoning models should soon master and which will lag. Read from "A brief primer on reasoning models" to the end of "What I suspect AI labs will struggle with in the near term".
- Going further: [[../Lenses/OpenAI - o1 announcement, chain of thought sections|Learning to reason with LLMs (OpenAI)]]: OpenAI's September 2024 announcement of o1, the first widely known reasoning model. The lens shows the opening, "Chain of Thought" (skim the long example), "Human preference evaluation" and "Hiding the Chains of Thought".
- Going further: [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model? (arXiv)](https://arxiv.org/abs/2504.13837): a 2025 research paper for the view that this training mostly brings out what the base model could already do. Technical; read the abstract and "1 Introduction".
- Going further: [ProRL: Prolonged Reinforcement Learning Expands Reasoning Boundaries in Large Language Models (arXiv)](https://arxiv.org/abs/2505.24864): a 2025 research paper from NVIDIA for the other view; it also replies to the paper above. Technical; read the abstract and "1 Introduction" (in the PDF).

## Tests

#### Question: Open
id:: 20e39716-4fd4-4fd3-9201-fb21baeab767
level:: basic
content:: What is a reasoning model, and how does reinforcement learning on automatically checkable answers (RLVR) train it to reason?
example-answer:: A reasoning model is a language model that works through a problem step by step in a chain of thought before it gives its final answer. To train it, it is given many problems whose answers a program can check, such as maths problems with known answers or coding tasks with tests. It makes attempts, each attempt is scored by whether its answer passes the check, and training makes the ways of working that led to passing answers more likely.
assessment-instructions:: Target mental model: A reasoning model is a language model that writes a chain of thought, working through the problem step by step, before giving its final answer. In RLVR it is given problems whose answers can be checked automatically (against a known answer, by running tests, with a proof checker, or against stated rules), produces attempts with their chains of thought, and each attempt is scored by the check, usually on the final answer only. Training then makes the chains of thought that led to rewarded answers more likely, so the model's ways of reasoning are shaped by what worked rather than written for it by people.

#### Question: Open
id:: dab17f25-cd1a-4ad8-adab-4b2465b2bd18
content:: Before reasoning models, people found that adding "Let's think step by step" to a prompt often improved a chatbot's answers to maths problems. Why can writing out steps help a language model reach a right answer? And why did training a model with reinforcement learning on checkable answers bring much larger gains than this prompt? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Why writing steps helps, any one of: each step becomes part of the text the model reads next, so it can build on intermediate results instead of producing the answer in one go; the model gets more computation (more tokens) for the problem; a hard problem is broken into easier steps.
- 60: Why the training gives more: the prompt only draws on the ways of working through problems that the model picked up from human-written text, and nothing checks or improves them; the training has the model attempt many problems and reinforces whichever ways of reasoning actually led to correct answers, so it comes to use, by default, strategies that work for it, such as checking its work, trying another approach or thinking longer on hard problems. Any wording of "the reasoning is shaped by feedback on whether it worked, not only prompted or imitated" counts. Doesn't count if the only difference given is that the model is told to reason more firmly, or that it was shown more human-written worked solutions.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Written steps let the model use its own intermediate results and spend more computation, instead of jumping to an answer. The prompt only brings out the kind of working it saw in human text, unchecked; the training rewards whatever reasoning actually reached correct answers over many attempts, so it learns strategies like checking its work that really help."

#### Question: Choice
id:: a740793e-39db-4f32-832a-b95fea65bb48
content:: In the usual way of training a reasoning model with reinforcement learning on maths problems (RLVR), what does the reward for each attempt depend on?
options::
- [x] Whether its final answer matches the known correct answer
- Whether each step of its working is mathematically valid
- How closely its working follows a human expert's solution
- How confident the model is that its final answer is right
shuffle:: true

#### Question: Open
id:: 429042be-1f2f-4abb-9192-22a88f7bbe01
content:: A language model was trained with reinforcement learning on maths problems whose answers were checked automatically. During training it began to write things like "Wait, let me check that step again" and to fix its own mistakes, though nobody had shown it examples of doing so in this training. How could this training make that happen? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Among the model's many attempts, those in which it happened to check its work and catch a mistake reached the correct answer more often, so they were rewarded more often, and training made checking more likely; repeated over many problems, it became a habit. Accept "made more frequent" as well as "learned", and accept that the model may already have done this now and then from human text it was pretrained on. Doesn't count if it puts the behaviour down to someone instructing or programming the model to check its work.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Attempts where it happened to re-check a step and catch an error got the right answer more often, so they were rewarded, and the training made that kind of checking more and more likely."

#### Question: Open
id:: 7cbd95f7-c521-4d6c-9971-67e32730613b
content:: A language model was trained with reinforcement learning on maths and coding problems whose answers were checked automatically. Its accuracy rose, but its chains of thought became hard for people to read, at times switching between English and Chinese mid-sentence. Why would this training allow that? And name one other unwanted result that the same way of rewarding the model leaves room for. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The reward depends on whether the final answer passes the check (perhaps also on a simple format rule), not on how the working reads, so nothing pushes the chain of thought to stay readable: any text that helps reach correct answers is reinforced, whatever it looks like. Doesn't count if the only explanation is that the model chose to hide its reasoning from people.
- 50: Another unwanted result, any one of: answers that pass a flawed check without doing the task (such as code that special-cases or edits the tests); flawed working that happens to land on the right answer being reinforced anyway; lucky guesses being rewarded, or guessing instead of saying it is unsure; needlessly long chains of thought; a chain of thought that need not reflect how the model really reached its answer (accept as a possibility, not as a fact).

This happened to DeepSeek's R1-Zero (January 2025), trained with rewards for correct answers and a format rule; DeepSeek added a reward for keeping to one language when training R1.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The reward only checks the final answer, not the working, so nothing keeps the working readable: whatever text helps get right answers gets reinforced. The same set-up can also reward code that passes the tests without really solving the problem."

#### Question: Choice
id:: 581e3283-2676-45e6-801a-ec2ab4f5d69a
content:: A lab wants to use reinforcement learning to train a model to prove mathematical statements that nobody has proved yet, so there is no known answer to compare its work with. Can each attempt be scored automatically, without a person or an AI model judging it?
options::
- [x] Yes: a proof checker can verify proofs written in a formal language such as Lean
- Yes: a program can check that each proof ends by stating the result to be proved
- No: automatic scoring needs a known answer to compare each attempt with
- No: only expert mathematicians can judge whether a new proof is valid
shuffle:: true

#### Question: Open
id:: a47f6ec4-3953-42b9-af05-0b9b1be6cdeb
content:: Could a lab use reinforcement learning on checkable answers (RLVR) to train a model to forecast real-world events, such as election results or next quarter's inflation rate? Say how the forecasts could be checked, and give one way this is harder than training on maths problems. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Yes: by comparing each forecast with what actually happened once the event is over, for example scoring how much probability it gave to the actual outcome. Also accept training on past events whose outcomes are known but came after the model's training data ends. Doesn't count if it says forecasts can't be checked automatically at all.
- 50: Harder, any one of: the lab has to wait for events to happen, so feedback is slow and there are fewer training questions than maths problems, which can be made in large numbers; outcomes involve luck, so a good forecast can turn out wrong and the reward is noisy; with past events, the model may already know the outcome from its training data; many events happen only once, so it is hard to judge from one outcome whether a probability was well chosen.

Researchers have trained language models with reinforcement learning on forecasting questions whose outcomes are known (for example, "Outcome-based Reinforcement Learning to Predict the Future", 2025).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes: once the event has happened you can score the forecast against the actual result, or use past events the model hasn't seen. But you have to wait for the outcome, and luck means a good forecast can still be scored as wrong, so the signal is slow and noisy compared with maths."

#### Question: Open
id:: af8700dd-207d-4b4c-a846-f4c9b56333e4
content:: Reinforcement learning on checkable answers (RLVR) has mostly used maths and coding problems. Give two different reasons a model trained this way can also do better than earlier chatbots on tasks outside maths and coding. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first reason, and 50: a second, different reason, from any of these:
    - The habits it learns, such as breaking a problem into steps, checking its work and trying another approach, help on other multi-step tasks too (science questions, planning, analysing a document, puzzles), so the gains carry over.
    - Thinking at length before answering gives it more room to work through any hard question, whatever it was trained on.
    - Many tasks outside maths and coding also have answers that can be checked automatically: science questions with known answers, logic puzzles, following stated rules or a required format, completing tasks in a software environment, so the training can reach them directly.
    - Labs also train reasoning models on tasks without exact answers, scoring them with rubrics or AI graders.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Habits like breaking a problem down and checking its work help on any multi-step task, not just maths. And many other tasks, such as science questions or following formatting rules, can be checked automatically too, so they can be trained directly."

#### Question: Open
id:: af43015d-2bb2-4986-8731-c52457129c7e
content:: A company is choosing between a reasoning model and an earlier, non-reasoning chatbot for two jobs: suggesting the next few words while staff type emails, and checking engineers' structural calculations overnight. Which job suits the reasoning model better? Give two differences between the two kinds of model that bear on the choice. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: Checking the calculations.
- 70: Two differences, 35 each, from any of these: reasoning models are much stronger at maths, science and multi-step technical problems; they write a chain of thought before answering, so their answers are slower and cost more, which matters for suggestions that must appear as staff type but not for work done overnight; their gains are smaller on tasks with no single right answer, such as wording an email; the amount of thinking can often be adjusted (accept as a qualification, for example that a low setting narrows the speed gap).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The calculations. Reasoning models are much better at maths and technical problems, but they think before answering, so they're slower and cost more: fine overnight, too slow for suggestions while someone types."

#### Question: Choice
id:: 85f043aa-f57d-46b8-8f37-a973f733d2ce
content:: In many chat apps, a reasoning model's reply comes with a "thinking" section that the user can expand. For several of the leading models, what does that section show?
options::
- [x] A shorter summary of the chain of thought, written by a model
- The full chain of thought, word for word as the model wrote it
- An explanation the model writes after answering, to justify it
- A list of the searches and tools the model used, without reasoning
shuffle:: true

#### Question: Open
id:: 715ff135-f450-49da-a810-26291146ef10
content:: Researchers disagree about whether training with reinforcement learning on checkable answers (RLVR) teaches a model new abilities, or mainly makes it more reliable at what its pretrained base model could already do, or some of each. What comparison between the trained model and its base model would bear on this? And what would each answer mean for how far this kind of training can push AI capabilities? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The comparison: give both models the same problems and let each try many times; if the base model, given enough attempts, eventually solves nearly every problem the trained model solves, the training mainly brought out what was there; if the trained model solves problems the base model never solves however many attempts it gets, the training added something. Accept any comparison that asks whether the trained model can solve problems the base model can't solve at all, rather than only solving them more often. Doesn't count if it compares only accuracy on a single attempt, which rises under either view.
- 50: What each answer means, 25 each: if the training mainly brings out existing abilities, its gains are limited by what pretraining provided, so further progress depends on better base models or other methods; if it teaches new abilities, scaling it up could keep pushing capabilities past the base model (as AlphaZero went beyond human play), even if gains from pretraining slow. An answer that adds that the truth may be a mix, or depend on how long the training runs, loses nothing.

As of 2025 this was an open question, and papers in 2026 still argued it: one 2025 study (Yue et al.) found base models matched or beat their RL-trained versions when allowed many attempts, while NVIDIA's ProRL study (2025) reported that longer RL training let models solve problems their base models couldn't. Don't mark which side is right.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Let both models try each problem many times and see whether the trained model solves any problems the base model never solves. If not, RL only makes existing abilities more reliable and its gains are capped by pretraining; if it does, scaling RL could keep adding new abilities on its own."
