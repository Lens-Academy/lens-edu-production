---
id: c8b714f5-130f-4192-957c-e5a8725da59b
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the problem of scalable oversight: how to keep training and checking AI systems on tasks where people can no longer tell a good answer from a bad one. Know the main proposals, which use AI to help people judge AI, and the idea each one relies on. Above all, understand why many researchers doubt that these proposals will keep working once AI is far more capable than the people overseeing it.

The safety plans of some leading AI companies rely on people supervising AI models more capable than themselves, with help from AI. If you know what each approach relies on and where it could break, you can judge claims that oversight has been shown to work, and see what would have to go right for those plans to succeed.

**What you'll be able to do:**
- When asked, say in two or three sentences what the scalable oversight problem is, and why training AI on people's judgments runs into it: for example, it can reward answers that only look right to the raters. Also say which half of the alignment problem, inner or outer, oversight mainly works on, and what even perfect oversight would leave open.
- Given one of the **approaches**, or a description of a set-up that uses one, say in a sentence or two what the overseer does and why that should be easier than judging the answer directly.
- When asked, say how researchers can test an oversight method today, before any AI is far beyond its overseers, and what such a test can't show. For example, people without the relevant expertise can supervise a model on questions whose answers experts already know, or a small model can stand in for the human supervising a larger one.
- Given one of the **reasons the approaches may not scale**, say in a sentence or two what the worry is, which of the **approaches** it bears on most, and what a researcher working on those approaches might reply.
- Given a reported result in favour of one of the **approaches**, say what the result supports and which of the **reasons the approaches may not scale** it leaves open. For example, in some experiments debate helped non-expert judges pick the right answer more often, but that says little about whether a much stronger dishonest debater could still win.

**Approaches:**
- debate: two AI systems argue opposite sides of a question, and a person judges which side is right
- amplification and task decomposition: breaking a hard task into smaller parts that a person, helped by copies of the AI, can check one at a time
- AI critiques: a model points out flaws in another model's answer to help a human rater
- weak-to-strong generalization: training a strong model on a weaker supervisor's labels, in the hope that it ends up better than the supervisor

**Reasons the approaches may not scale:**
- errors compound: small mistakes in each check, or each round of amplification, can add up
- a dishonest debater may win by persuasion, or with an argument too tangled for anyone to find its flaw
- AI helpers may share the flaws of the model they check, or collude with it
- some hard tasks may not split into parts that people can check
- a strong model trained on a weak supervisor's labels may learn to copy the supervisor's mistakes
- on tasks beyond any human, there is no known answer to check oversight against
- today's experiments use small gaps in ability, and models that aren't trying to deceive their overseers

%% Not covered here: having AI do alignment research itself ([[AI-assisted alignment research]]); watching a possibly misaligned model with trusted models ([[AI control]]); AI feedback against written principles as an alignment method ([[Prosaic alignment]]); whether safety methods scale in general ([[Will safety methods scale?]]). %%

%% Why this node, and why these parts: Post-training ends on the limit that RLHF rewards what looks right to raters, a gap that grows on tasks they can't check; this node takes that limit as a research problem, because nearly every plan to align systems smarter than us needs some answer to it, and some labs name it as a main pillar of their approach. The first ability ties the problem to what learners already know (Post-training, Sycophancy) and to the outer half of alignment, so they don't mistake better oversight for a full solution. The approaches are the three the scope note names plus AI critiques, which a well-informed reader would expect, since critique models are the form of AI-assisted oversight labs have begun to build into training; each is taught at the level of the idea it relies on, not its mechanics. The testing ability covers sandwiching and small-model stand-ins without naming them, because learners need to know what current evidence can and can't show before weighing it. The reasons the approaches may not scale get the most weight, as Luc asked: seven, each a separate worry, with a reply ability so the list doesn't read as a verdict; the last ability makes learners read results against them. We left out process supervision (rewarding each reasoning step), which is more a training method than an answer to the oversight gap; eliciting latent knowledge, which belongs to ARC's agenda in Safety research agendas; constitutional AI, which Prosaic alignment owns; and the formal theory of debate (complexity classes), which is below the inclusion bar. %%

## Self-check
How well could you explain how people might supervise AI on tasks they can't check themselves, and why that might stop working?
- I could explain the main proposals and the experiments testing them, and argue both sides of whether they'll hold for superhuman AI. → mastered
- I know the main proposals and roughly how they work, but couldn't say much about where they might break. → check
- I've heard of scalable oversight or AI debate, but couldn't say what the proposals involve. → prime
- I hadn't thought about how anyone would check AI work they couldn't do themselves. → learn

## Requires

## Helpful first
- [[Post-training]]
- [[Sycophancy]]
- [[Inner and outer alignment]]

## Lenses
Training AI on people's ratings works only while the raters can tell good answers from bad. These readings cover proposals for keeping it that way as AI overtakes its overseers, and the doubts about them.

Adam Jones wrote this introduction for BlueDot Impact's AI Alignment course, which it mentions in passing. It sets out the problem, the main proposals and the weak points of each. The lens leaves out its part on constitutional AI, which comes up elsewhere in this module.

- [[../Lenses/Jones - Intro to scalable oversight (without constitutional AI)|Can we scale human feedback for complex AI tasks? (BlueDot Impact)]]

This Rational Animations video adds AI critiques, then turns to how oversight methods can be tested today. Watch to 13:45 ("If you'd like to get involved").

- [[../Lenses/rational-animations-how-to-align-ai-put-it-in-a-sandwich|How to Align AI: Put It in a Sandwich (Rational Animations)]]

Eliezer Yudkowsky and Nate Soares, leading critics of current alignment plans, give the skeptical view of schemes in which AIs check other AIs.

- [[../Lenses/IABIED - QA - AIs Debate Compete Oversee|What if we made AIs debate, compete with, or oversee each other? (If Anyone Builds It, Everyone Dies)]]

If weak-to-strong generalization is new to you, this video walks through OpenAI's experiments. Watch to 16:22 ("If you'd like to help humanity").

- Optional: [[../Lenses/rational-animations-the-dumbest-ai-taught-the-smartest-ai-heres-how-that-went|The Dumbest AI Taught the Smartest AI (Rational Animations)]]

For more on amplification, read this AI Safety Atlas section; the lens shows only its last part, "Iterated Distillation and Amplification (IDA)".

- Optional: [[../Lenses/AI Safety Atlas - Iterated Distillation and Amplification (IDA section only)|Iterated Amplification (AI Safety Atlas)]]

The cards go further into debate, critique models, and how to measure whether oversight holds up.

- Going further: [[../Lenses/AI Safety Atlas - Debate, judges and truth|Debate (AI Safety Atlas)]]: a textbook section on AI safety via debate. The lens shows "Judges", on experiments with human and model judges, and "Truth", on ways a dishonest debater might still win.
- Going further: [[../Lenses/OpenAI - Finding GPT-4s mistakes with GPT-4 (CriticGPT)|Finding GPT-4's mistakes with GPT-4 (OpenAI)]]: OpenAI's June 2024 write-up of CriticGPT, a model that points out bugs in code for human raters. Read it all, including "Limitations".
- Going further: [[../Lenses/radhakrishnan-scalable-oversight-and-weak-to-strong-generalization-compatible-approaches-to-the-same-problem|Scalable Oversight and Weak-to-Strong Generalization (Radhakrishnan et al.)]]: a 2023 post on treating the two as one research direction and on how to test them, with and without a model that is trying to deceive. Read "Two approaches to addressing weak supervision" and "Upshot".
- Going further: [[../Lenses/engels-scaling-laws-for-scalable-oversight|Scaling Laws for Scalable Oversight (Engels et al.)]]: a technical paper that models oversight as a game between a weaker overseer and a stronger model, and estimates how often oversight succeeds as the gap grows. Read the Abstract and Introduction.

## Tests
#### Question: Open
id:: c10fdf2e-4528-4011-b9f0-e064d09b7c55
level:: basic
content:: What is the scalable oversight problem, and why does training AI on people's judgments of its answers run into it?
example-answer:: It's the problem of training and checking AI on tasks where people can no longer reliably tell a good answer from a bad one. Training on people's ratings rewards whatever the raters prefer, so on such tasks it rewards answers that look right to them, including confident or flattering mistakes, rather than answers that are right.
assessment-instructions:: Target mental model: Scalable oversight is the problem of supervising AI, in training and in checking its work, on tasks where people can't reliably judge the answers, a gap that grows as AI becomes more capable than its overseers. Training on human judgments (such as reinforcement learning from human feedback) rewards what raters judge good, so where they can't tell, it rewards answers that look good to them (confident, persuasive, agreeable or subtly wrong ones) and can teach sycophancy or deception.

#### Question: Open
id:: 3afdb4fc-4fd1-49e1-9f7e-a29927f137c3
content:: Scalable oversight proposals use AI to help people judge AI. A sceptic says: "That's circular: if you can't trust the AI, you can't trust its help either." What idea do these proposals rely on so that people needn't simply trust the AI helper? And name one condition under which the sceptic's worry would still apply. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The idea, any one of: checking is easier than producing, so the helper points to specific flaws, evidence or steps that the person can verify for themselves instead of taking its word; in debate, a second AI has a reason to expose any lie the first tells, so the helpers check each other; each piece of a decomposed task is small enough for a person to check directly; a strong model trained on a weaker supervisor's labels may bring out abilities it already has, going beyond the labels. Doesn't count if the answer says the helper must first be shown to be trustworthy, or that the proposals simply assume the AI is honest.
- 50: A condition, any one of: the AI helpers collude with the model they check, or share its flaws or blind spots; the flaws can't be verified even once pointed out, for example because an argument is too long or tangled to check; the helper persuades the person of something false; small errors in many checks add up; the task doesn't split into pieces people can check; the gap in ability is so large that the person can't verify what the helper points to.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They rely on checking being easier than producing: the helper points to a specific flaw or step that the person can check for themselves, and in debate a second AI would expose a lie. The worry still applies if the helpers collude, or if what they point to is too complex for the person to check."

#### Question: Choice
id:: b5a1f062-5a0c-44fd-8c15-b4efccfb4f1f
content:: In AI safety via debate, two copies of a model argue for opposite answers to a question, and a person who couldn't answer the question unaided judges which side is right. What is the main reason judging the debate is meant to be easier for that person than answering the question?
options::
- [x] Each side will expose the weakest step in the other's case, so the judge need only settle that step
- Between them the two sides will lay out every relevant fact, so the judge gets a complete briefing
- The side the model believes is true will argue more confidently, so the judge can go by tone
- Arguing forces each copy to reason more carefully, so both answers end up more accurate
shuffle:: true

#### Question: Open
id:: bcc88fdd-ab1f-4d42-8fdd-1a1b485f0999
content:: A lab wants to train a model to summarise whole novels, but its raters don't have time to read them. Describe how breaking the task into smaller parts could let the raters supervise the model anyway, saying what a rater would check at each step. Then give one kind of novel, or one thing readers want from a summary, that this approach could handle badly, and why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How it works: the model summarises short sections (a few pages or a chapter), and raters check each section summary against its passage, which they can read; the model then summarises groups of those summaries, and raters check each against the summaries below it, and so on up to the whole book. Accept the model, or copies of it, helping the rater at each level. Doesn't count if the raters still have to read the whole book or judge the final summary unaided.
- 50: A case the split could handle badly, with why, any one of: a mystery or plot twist where an early detail matters only in light of a much later chapter, so no section summary keeps it; themes, irony, an unreliable narrator or a character's development across the book, which no single part shows; small mistakes in each level's summaries that add up, so the top summary drifts though each check passed; any similar case where what matters depends on parts that no single check sees together. Doesn't count if it only says the task is long or hard without saying what the split misses.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The model summarises each chapter and raters check each summary against its chapter; then it summarises the chapter summaries and raters check that against them, so nobody reads the whole book. It could fail on a mystery, where a clue in chapter 2 matters only because of the ending, so the chapter summary drops it and no rater sees both together."

#### Question: Choice
id:: f5e18542-e4c5-439c-ac9a-a5448d959c62
content:: In weak-to-strong experiments, a large pretrained model is fine-tuned in the ordinary way on labels produced by a much smaller model, many of which are wrong. How has the large model then performed, compared with its small supervisor and with the same large model trained on correct labels?
options::
- [x] Better than its supervisor, but well below the version trained on correct labels
- About the same as its supervisor, matching it on most examples
- Worse than its supervisor, especially on the examples it was given wrong labels for
- About the same as the version trained on correct labels, ignoring most label errors
shuffle:: true

#### Question: Open
id:: 1123d50c-8f36-4a8d-ab50-cc71e1bd34c1
content:: A lab has one copy of its model write critiques of another copy's answers, pointing out flaws to help human raters judge them. Give one reason the critiques might miss the very flaws the lab most needs to catch, and one change the lab could make to reduce that risk. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason, any one of: the critic shares the flaws of the model it checks, since it was trained the same way, so a mistake the answering model can't see as a mistake is one the critic can't see either; if the model is misaligned, the critic has the same goals and could stay quiet about, or collude in, deliberate flaws; the critic learns to point out flaws raters can confirm and reward, not subtle ones; a flaw spread across many parts, or too subtle to check, can't be shown to the rater even if found. Accept shared blind spots and collusion equally.
- 50: A change, any one of: use a critic trained differently, or a different model, so its flaws and aims are less likely to match; train the critic on answers with flaws planted on purpose and reward it for finding them; measure the critic on cases whose flaws are already known; have people or other methods (tests, interpretability, debate) spot-check its work; use several independent critics. Doesn't count if it only says to trust the critic more or less.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Because the critic is the same model, a mistake the model doesn't recognise as one is a mistake the critic won't flag either, and if the model were hiding a flaw on purpose the critic would share that aim. The lab could train the critic on answers with flaws planted on purpose, rewarding it for finding them, or use a differently trained model as the critic."

#### Question: Open
id:: 73d22e67-fb02-4803-9f4f-c640401026eb
content:: Debate rests on the hope that a lie is harder to defend than to expose. Describe one way a dishonest debater could still beat an honest one in front of a careful human judge. Then give one reply that researchers working on debate might make. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A way the dishonest side could win, any one of: it builds an argument too long or tangled for anyone to find its flaw, so the honest side knows it is wrong but can't point to the faulty step, and the judge can't settle it; it persuades rather than informs, playing on the judge's existing beliefs, biases or emotions, or simply arguing more skilfully than the honest side; the question is one where the truth sounds less plausible than a simple falsehood, or needs more than the judge can follow; the debaters collude, or the honest side doesn't really try. Doesn't count if the only reason is that the judge is careless or the honest debater is simply mistaken.
- 50: A reply, any one of: experiments so far have found judges more accurate with debate than with a single AI arguing one side, suggesting being right is an advantage; train both debaters the same way and to equal ability, so any persuasive trick is also available to the honest side to expose; train the judges, or give them tools such as quotes they can verify; change the rules so debaters must commit to each claim and any step can be challenged, or use newer protocols designed to cope with arguments too long to check; use debate alongside other checks rather than alone. Doesn't count if the reply only says the problem is unlikely, with no reason.

Facts: Khan et al. (2024) found non-expert judges answering questions about a story they couldn't read were more accurate with two AIs debating than with one AI arguing a single side. Later studies (2026) found mixed results, with debate helping only some judges or settings.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The liar could build an argument with so many steps that the flaw is buried where nobody, not even the honest debater, can find it, so the judge can't settle it. Researchers might reply that the rules can be changed so that arguments too long to check don't win, and that in experiments so far debate has helped judges find the truth."

#### Question: Choice
id:: 57130b9f-3ce1-4914-b5f9-b4abce217cfa
content:: Some researchers worry that a strong model trained on a weaker supervisor's labels will learn to copy the supervisor's mistakes. In an experiment of this kind, which result would most reduce that worry?
options::
- [x] Where the supervisor's labels were wrong, the strong model mostly gave the right answer
- Averaged over the test set, the strong model scored higher than its supervisor did
- On the training examples, the strong model matched nearly all of the supervisor's labels
- People rated the strong model's answers as more convincing than the supervisor's
shuffle:: true

#### Question: Open
id:: e1ba5090-45ce-487e-9f30-5145f2a1eafa
content:: No AI system today is far more capable than every person who might oversee it, yet researchers want evidence now about whether oversight methods will work on systems that are. Describe one way they can test an oversight method today, and one thing such a test can't show about how the method would do with a far stronger AI. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A way to test it now, any one of: people without the relevant expertise supervise a model, using the method, on questions whose answers experts already know, and researchers score whether the supervised model gets them right; a small or weak model stands in for the human supervisor of a larger model, on tasks with known answers, and researchers measure how much of the larger model's ability the method brings out; a model is deliberately trained to mislead, to see whether the method catches it; researchers measure how oversight success changes as the gap between overseer and model grows, and extrapolate. Accept these without their names. Doesn't count if the test needs a system far beyond its overseers, or has no way of knowing the right answers.
- 50: Something it can't show, any one of: today's gap between overseer and model is much smaller than it would be with a far stronger AI, so results may not hold as the gap grows; today's models aren't trying to deceive their overseers, while a far stronger one might be; the test tasks have known answers, while on tasks beyond any human there is no known answer to check against in use; a stand-in model's mistakes differ from a human's, and a far stronger model might copy human mistakes more readily; new ways of failing may appear only at higher capability. Accept an answer that runs the first and third together (for example, "we can't test it on tasks beyond humans").

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They can have non-experts supervise a model, with the method's help, on questions whose answers experts already know, and see whether the model ends up right. But the gap between the non-experts and today's model is small and the model isn't trying to fool anyone, so it can't show the method would hold against a far stronger AI that was."

#### Question: Open
id:: 00948f35-82ad-4fca-b1df-158c916b8739
content:: In an experiment, people answered questions about a story they couldn't read, helped either by one AI arguing for one answer or by two AIs debating; both kinds of AI could read the story. They picked the right answer more often with debate. A researcher says: "That's real evidence that debate can help people oversee AI that knows more than they do." To what extent is she right? Say what the result supports, and name one worry about debate that it leaves open. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it supports: she is largely right. Where the AIs knew more than the judges, debate helped the judges reach the truth more often than hearing one side did, so with today's models being right gave a debater an advantage that people without the knowledge could use. Accept "it supports debate as a way for weaker judges to oversee better-informed AI, at least with today's models and this kind of task". Doesn't count if the answer says the result is no evidence for debate at all.
- 50: A worry it leaves open, any one of: a much stronger dishonest debater could still win, by persuasion or by arguments too long or tangled to check; the gap here was in information, not a large gap in ability, and is small compared with superhuman AI; the debaters weren't deceiving strategically, and might collude if they were misaligned; the answers were known, while on tasks beyond any human there is no answer to check against in use; later studies found debate helps only some judges or settings. Accept an answer that runs "results may not hold for far stronger systems" and "no known answer to check against" together.

Facts: Khan et al. (2024), on reading-comprehension questions: with the most persuasive debaters, non-expert judges were 88% accurate with debate, against 78% with a single AI arguing one side and 60% with no help; judges were also more accurate when the debaters were more persuasive. Later studies (May–June 2026) found mixed results: in one, debate helped only judges above a capability threshold, in five of eight settings.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "She's mostly right: the AIs knew the story and the judges didn't, and debate helped the judges find the right answer more often than hearing one side, so it is real evidence for debate with today's models. But it doesn't show that a much stronger dishonest debater couldn't still win, for example with an argument too tangled to check."

#### Question: Open
id:: e07216ef-9bea-458e-b4ac-1e71965f3bfd
content:: A lab uses an oversight method to train a model to design new materials with properties no human scientist could predict. Before deployment, the method did well in tests on questions whose answers experts already knew. Now the model works on designs nobody can evaluate. Why is it hard for the lab to tell whether oversight is still working? And what could it do to get some evidence? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it's hard, either or both: on these tasks there is no known right answer to compare the model's work with, so the lab can't measure whether the overseers are still catching mistakes; the earlier tests were on tasks with known answers and a smaller gap between overseer and model, so their results may not carry over.
- 50: A way to get evidence, any one of: make and test a sample of the designs, checking the predictions against real outcomes, even if later; keep some problems whose answers will become known, or are known to a few specialists, and check the model on them; deliberately train a version of the model to slip errors past the oversight and see whether the method catches them; check the model's claims for consistency, or against independent methods or other oversight methods. Doesn't count if it relies only on the overseers' own judgment of the designs.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Nobody knows which designs are right, so the lab can't compare the model's work with an answer and see whether the overseers are still catching its mistakes. It could make and test a sample of the materials to check the predictions, or train a version of the model to slip in errors on purpose and see whether the method catches them."
