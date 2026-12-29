---
id: c3d07b9d-d558-48ec-8e06-21a0e9104f82
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how AI capabilities are measured with benchmarks: fixed sets of tasks, scored automatically, so that different models can be compared on the same test. Know the main kinds of benchmark, from knowledge and reasoning tests to coding and agentic tasks, and the ways a score can mislead, such as test questions leaking into training data or a test becoming so easy that it can no longer tell the best models apart.

Model announcements, forecasts of AI progress and companies' safety commitments all lean on benchmark scores. If you know how benchmarks are built and where they go wrong, you can tell what a new result actually shows, and notice when the hardest tests no longer say much about the strongest models.

**What you'll be able to do:**
- When asked, say in two or three sentences what a benchmark is, and why fixed, automatically scored tasks make models easy to compare but limit what a score can show.
- Given one of the **kinds of benchmark**, or a short description of a benchmark, say what ability it measures and name a kind of real-world work that a high score on it wouldn't show the model can do.
- Given one of the **ways a score can mislead**, say in a sentence or two what it is and how it can make a score overstate or misrepresent a model's ability.
- Given a claim based on benchmark results, such as one from a model announcement, say which of the **ways a score can mislead** most apply to it and what other evidence would make it more or less convincing. For example, if a new model is claimed to beat human experts on a set of science questions that were published years earlier, it's worth asking whether those questions were in its training data.
- Given one of the **common misreadings**, or a new remark that makes the same mistake, say in a sentence or two what is wrong with it.
- When asked, say why it matters for AI safety that the hardest benchmarks are being saturated within a year or two of release: for tracking and forecasting progress, and for showing that a model can't yet do something dangerous. For example, on ARC-AGI-3, frontier models scored under 1% at its launch in March 2026 and about 100% by that autumn.

**Kinds of benchmark:**
- knowledge: questions on facts across many subjects (such as MMLU)
- reasoning: hard expert-written problems in maths and science, or new puzzles (such as GPQA, FrontierMath and ARC-AGI)
- coding: fixing real bugs or writing programs, checked by running tests (such as SWE-bench)
- agentic tasks: multistep work using tools, a computer or the web (such as OSWorld, and the task suites behind METR's time horizons)

**Ways a score can mislead:**
- saturation: the best models score near the maximum, so the benchmark can no longer tell them apart
- contamination: test questions or their answers have leaked into the model's training data
- training aimed at the benchmark: tuning models toward its kind of task, so the score rises faster than the wider ability it was meant to measure
- errors in the benchmark: wrong answer keys, or automatic checks that reject correct answers or accept wrong ones
- distance from real tasks: benchmark tasks are self-contained, clearly specified and easy to check, unlike much real work
- different test conditions: scores depend on tools, number of attempts and thinking time, so scores under different conditions can't be compared
- selective reporting: developers publish the benchmarks and model versions that look best and leave out the rest

**Common misreadings:**
- "A model that beats human experts on a benchmark can do the experts' job."
- "Flat scores on a benchmark mean that AI progress has stalled."
- "A very fast rise in scores means the benchmark must have leaked."
- "A model that scores higher than another on a benchmark is better at everything."

%% Not covered here: testing models for dangerous capabilities ([[AI evaluations]]); what frontier models can do now ([[Current AI capabilities]]); METR's time-horizon graph ([[AI time horizons]]); the skeptical view that benchmark scores overstate real-world ability ([[AI capabilities skepticism]]). %%

%% Why this node, and why these parts: Benchmark scores are the most common evidence people cite about how capable AI is and how fast it is improving, in model launches, in forecasts (AI 2027, METR's assessment of Anthropic) and in company safety frameworks, so learners need to know what a score is and isn't. The kinds of benchmark are there so learners can place a benchmark they hear about and see what it leaves out; a few well-known names are given only so learners recognise them, and questions should test the kinds, not the names or scores. The ways a score can mislead carry most of the node, because both overreading and dismissing results are common; we kept the scope note's four limits and added errors in the benchmark, different test conditions and training aimed at the benchmark, since each has caused well-known disputes over scores (OpenAI dropping SWE-bench Verified over flawed tests and contamination; private Arena testing). The misreadings run in both directions so the node doesn't read as "benchmarks are unreliable". The saturation ability ties the node to safety: when benchmarks saturate, they stop bounding what the strongest models can do, which is what safety frameworks rely on. We left out human-preference leaderboards such as LMArena as a kind of benchmark (not fixed tasks scored automatically; mentioned in the notes for readings), dangerous-capability tests and elicitation (AI evaluations), and how to read METR's graph (AI time horizons). %%

## Self-check
How well could you read a benchmark result, such as a score in a model announcement, and say what it does and doesn't show?
- I follow benchmarks closely: I could say how a given one is built, which weaknesses apply to a result, and how to make a fairer comparison. → mastered
- I know the main kinds of benchmark and some of their weaknesses, but I'd struggle to apply them to a particular result. → check
- I've seen benchmark scores in announcements, but I couldn't say what makes one trustworthy. → prime
- I haven't paid much attention to benchmarks. → learn

## Requires

## Helpful first
- [[Jagged capabilities]]
- [[AI time horizons]]
- [[Goodhart's law]]

## Lenses
Benchmark scores are the evidence people cite most often about how capable AI is. Start with this section of the AI Safety Atlas, by Markov Grey and Charbel-Raphaël Segerie, for what a benchmark is, some well-known examples, and the limits the authors see. Its examples stop in early 2025. The collapsed boxes of example benchmarks are optional.

- [[../Lenses/AI Safety Atlas (Google Docs)/Atlas - Evaluations - Benchmarks|Benchmarks (AI Safety Atlas)]]

Next, a METR researcher, writing for himself in April 2026, asks what happens to safety decisions once frontier models max out the hardest benchmarks. Read all of it; the later part weighs what might take benchmarks' place.

- [[../Lenses/lawrencec-were-actually-running-out-of-benchmarks-to-upper-bound-ai-capabilities|We're actually running out of benchmarks to upper bound AI capabilities (LessWrong)]]

If you'd like a worked case of a widely used benchmark going wrong, read OpenAI's explanation of why it stopped reporting scores on SWE-bench Verified. In this coding benchmark, a model fixes real bugs from open-source Python projects, and a fix counts only if hidden tests pass. The lens starts at "Too narrow and too wide tests" and runs to the end: the flawed tests, "Contamination" with its examples, and OpenAI's closing discussion.

- Optional: [[../Lenses/OpenAI - SWE-bench Verified flawed tests and contamination|Why we no longer evaluate SWE-bench Verified (OpenAI)]]

The cards below cover limits that these readings say little about: test setups that change scores, selective reporting, and the gap between benchmark tasks and real work.

- Going further: [[../Lenses/Brand - Why benchmarking is hard, takeaways and scaffolds|Why benchmarking is hard (Epoch AI)]]: two Epoch researchers on how the setup around a model, such as its prompts, agent software and API provider, affects its score on the same benchmark (December 2025). The lens shows "Main takeaways" and "Scaffolds continue to have an outsized impact" and leaves out the more technical rest.
- Going further: [[../Lenses/Singh - Leaderboard Illusion introduction and main findings|The Leaderboard Illusion (arXiv)]]: a 2025 study of private testing and the publishing of scores on Chatbot Arena, a leaderboard ranked by human votes rather than fixed tasks. The lens shows the first part of section 1, "Introduction", through its four main findings.
- Going further: [[../Lenses/Ho - Why benchmarks have not reflected economic impacts|The real reason AI benchmarks haven't reflected economic impacts (Epoch AI)]]: Anson Ho and Jean-Stanislas Denain on why benchmarks have rarely been built to resemble real work (March 2025).

## Tests

#### Question: Open
id:: 8a0f8cbe-1d7f-47c3-b3f6-8db512257bdb
level:: basic
content:: What is an AI benchmark, and why does testing models on a fixed set of automatically scored tasks make them easy to compare but limit what a score can show?
example-answer:: A benchmark is a fixed set of tasks whose answers are checked automatically, so every model can be run on the same test and scored the same way, cheaply and repeatably. But tasks that can be checked automatically tend to be neat and self-contained, so a score shows how well a model does that kind of task rather than messier real work; and because the set is fixed, its questions can leak into training data, or it can become too easy to tell the best models apart.
assessment-instructions:: Target mental model: A benchmark is a fixed set of tasks (questions, problems, coding or computer tasks) whose answers are scored automatically, so different models can be run on the same test and compared on the same scale, cheaply and repeatably. The same features limit what a score shows: tasks that can be checked automatically tend to be self-contained and clearly specified, so a score shows ability on that kind of task rather than on messier real work; and a fixed set can leak into training data, be trained towards, or get too easy to separate the best models. Any one or two such limits, well explained, are enough.

#### Question: Open
id:: fc46c78f-e5fd-4a82-8246-f4ba97c0c743
content:: Scores on a well-known, hard reasoning benchmark have barely moved for a year, with the best models stuck at around 90%. Someone concludes that AI progress in reasoning has stalled. Give one other explanation for the flat scores, and one kind of evidence that would help tell your explanation apart from a real stall. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Another explanation, any one of: the benchmark is saturated or close to its ceiling, so it can no longer separate the best models; some of the remaining questions have wrong or ambiguous answer keys, or checks that reject correct answers, so about 90% may be near the best possible score; the questions the models still miss are unusual or flawed rather than typical of reasoning; developers have moved their attention and training to newer benchmarks. Doesn't count: that the benchmark leaked into training data (that would raise scores, not hold them flat).
- 50: Evidence, any one of: scores on newer, harder benchmarks or other measures of capability are still rising; an audit of the questions the best models get wrong shows many are flawed or ambiguous; experts score no higher than the models on the remaining questions; models are doing new things in real use that earlier models couldn't.

As of December 2026, many hard benchmarks from 2023 to 2025 (GPQA, for example) are widely judged saturated, while newer and harder measures have kept rising.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The benchmark may be saturated: if some of the remaining questions have wrong or ambiguous answers, 90% could be close to the best possible score. If models are still improving fast on newer, harder benchmarks, progress hasn't stalled."

#### Question: Choice
id:: 2174ec58-814a-4255-b7d7-fd58969f0750
content:: A model scores 88% on a widely used public benchmark of 1,000 maths problems. Researchers write 1,000 new problems matching the benchmark's style and difficulty, keep them unpublished, and test the model with the same setup. It scores 76% on the new problems. Which explanation fits this gap best?
options::
- [x] It had seen the public benchmark's problems or answers in training
- It was trained on many problems of this style and difficulty
- The public benchmark is close to saturated for this model
- Two sets of 1,000 problems often differ by this much by chance
shuffle:: true

#### Question: Open
id:: 64a31070-9fa0-4e03-9b80-4f47d57cf82c
content:: Over six months, the best model's score on a new benchmark of hard maths problems rose from 20% to 75%. A colleague says the problems must have leaked into the models' training data. How much does the speed of the rise tell you about whether they leaked? Give one other explanation for a rise this fast. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Little: hard benchmarks have often gone from low scores to near the top within a year or two through real gains in ability, so a fast rise is expected either way and doesn't distinguish leaking from real progress. Accept an example (such as ARC-AGI-3 in 2026) but don't require one. Leaking remains possible and can be checked in other ways; accept an answer that says so. Doesn't count if it says the speed shows or strongly suggests leaking, or that leaking can be ruled out.
- 50: Another explanation, any one of: real improvement in the ability tested (a new generation of models, reasoning models, more training compute or better training methods); developers training models on many problems of this kind (training aimed at the benchmark, without seeing its questions); scores reported under more generous test conditions, such as more thinking time, tools or attempts.

ARC-AGI-3 went from frontier models scoring under 1% at its launch in March 2026 to about 100% by autumn 2026.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not much: hard benchmarks often go from low to near the top within a year or two through real progress, so speed alone doesn't point to leaking. A new generation of models that reason better could explain it."

#### Question: Open
id:: 295564df-31e3-4d7b-bcc0-422ca65cc87d
content:: Two AI developers report scores on the same coding benchmark. Developer A reports 78%, taking the best of 10 attempts per problem and using its own agent software. Developer B reports 71%, from a single attempt with the benchmark's standard setup. A colleague says: "These numbers don't show that A's model is better at coding." To what extent is the colleague right, and why? And what would make a fair comparison? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Mostly or fully right, because the test conditions differ: taking the best of several attempts, and different agent software, can each raise a model's score by many points, so a 7-point gap under different conditions doesn't show which model is better at coding. Also accept "partly right: A might be better, but these numbers can't show it." Doesn't count if it says the numbers show A is better, or that they tell you nothing about either model's ability at all.
- 40: A fair comparison, any one of: run both models under the same conditions (same agent software, same number of attempts, same time or thinking budget); compare both on the standard single-attempt setup; have one independent evaluator test both the same way.

On SWE-bench Verified, a widely used coding benchmark, switching only the agent software made a difference of up to 11% in GPT-5's score and up to 15% in Kimi K2 Thinking's (Epoch AI, December 2025).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: best-of-10 and custom agent software can add many points on their own, so a 7-point gap under different setups doesn't show A is better. Run both with the same software and one attempt each."

#### Question: Choice
id:: 884690d5-a948-47a3-b806-3940b1a77f60
content:: Developers once pointed to a hard benchmark to argue that their models couldn't yet do a dangerous task: scores were well below the level they treated as a warning sign. Now the newest models all score near the maximum on it. A still stronger model is released. What can its score on this benchmark show?
options::
- [x] A lower bound: it can do at least this much, but not how much more
- Whether it is safe to deploy, if it scores no higher than earlier models
- How far it has pulled ahead, from small gains in the last few points
- Nothing, since a saturated benchmark's scores are mostly noise
shuffle:: true

#### Question: Open
id:: 7b9cccec-976d-4010-81b7-d52d1e661f9d
content:: A benchmark gives an AI model real bug reports from open-source software projects. The model edits the project's code, and its fix counts as correct if the project's automated tests pass. What ability does a high score on it show, and what is one kind of real software work that a high score wouldn't show the model can do? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The ability: finding and fixing a described problem in a real, existing codebase it hasn't seen, well enough that the tests pass. Accept "fixing well-specified issues in real code" or similar.
- 50: Work it wouldn't show, any one of: work where what is needed is unclear and has to be worked out with users or colleagues; designing a new system or deciding what to build; long projects of many connected changes over days or weeks; code that is secure, maintainable or correct beyond what the tests check; work with no tests to check against; coordinating with a team, reviewing others' code or keeping a project running. Doesn't count if it says a high score shows nothing about real coding ability.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It shows the model can fix clearly described bugs in real code well enough to pass the tests. It doesn't show it can work out what to build when the requirements are vague, or design a new system."

#### Question: Open
id:: 881be8b3-d880-4f79-b87a-12132d4e7dd5
content:: An AI developer's launch post has a table showing its new model ahead of its main rival on all six benchmarks listed. Suppose every score is accurate, both models were tested under the same conditions, and neither model had seen any of the test questions. Name one way the table could still give a misleading picture of which model is better, and say what you would look for to check. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: A way it could mislead, any one of: the developer chose which benchmarks (or which model version, or which runs) to publish, and the rival may lead on ones left out; six benchmarks cover only some kinds of ability, so being ahead on them doesn't show the model is better at everything; the gaps are small or on saturated benchmarks, so they may not reflect a real difference; the developer trained its model towards these benchmarks' kinds of task. Doesn't count: different test conditions or leaked test questions, which the question rules out.
- 40: What to check, any one of: results on other benchmarks, especially ones chosen by others; independent evaluations or leaderboards that test many models the same way; the rival's own published results; how each model does on your own tasks.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The developer picked which six benchmarks to show, so the rival might lead on others that were left out. I'd look at independent evaluations that test both models across many benchmarks."

#### Question: Choice
id:: 3703a968-2344-45a9-a564-f62b4c442db6
content:: An audit of a widely used coding benchmark finds that, on many of its problems, the automatic tests reject some correct fixes, for example because they require a function name that the bug report never mentions. What does this flaw do to the scores models get on it?
options::
- [x] It holds scores below what the fixes deserve and caps the best possible score
- It raises scores, since models learn to write fixes that satisfy the tests
- It leaves scores unchanged, since every model faces the same flawed tests
- It makes scores random, so rankings between models carry no information
shuffle:: true

#### Question: Choice
id:: b707e587-99e8-4588-8968-484bb2261a42
content:: An independent evaluator runs two models under identical settings on a new, private benchmark of 2,000 coding problems, where the best models score well below the maximum. Model A scores 62% and model B 41%. What does this result support?
options::
- [x] A is better than B at coding tasks of this kind
- A is the more capable model across most kinds of task
- Neither ranking holds, as benchmark scores can't rank models
- Little yet, since the gap could come from leaked test questions
shuffle:: true
