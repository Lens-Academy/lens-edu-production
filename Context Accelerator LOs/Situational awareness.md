---
id: 97ca660a-605b-4031-9de6-9feb78c79ece
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand situational awareness in AI models: a model's knowledge of what it is and of the situation it is in, together with its ability to act on that knowledge. The situation includes whether the model is being trained, tested or used for real. Know what situational awareness includes, what has been found about current models noticing when they are being tested, and why it matters for safety.

A model that can tell a test from real use may not behave in tests as it would in real use. If you know how often current models do this, and what evaluators are doing about it, you can judge how much a system card or a safety study tells you about the model that people actually use. You can also see why some expect tests to tell us less as models improve.

**What you'll be able to do:**
- When asked, say in a sentence or two what situational awareness is, and give an example of a model acting on it. (Leopold Aschenbrenner's 2024 essay on the race to AGI has the same title, but it is about something else.)
- Given one of the **parts of situational awareness**, say in a sentence or two what it involves and how a model could use it to behave differently.
- When asked, say where a model's knowledge of its situation can come from: what its prompt tells it, what it learned in training (which includes a great deal of writing about AI models and how they are tested), and clues in the task itself. Then say why this makes it hard to stop a model from knowing that it is being tested.
- Given one of the **findings so far**, say in a sentence or two what it shows and one thing it doesn't. For example, a model that often writes that a scenario might be a test shows that it notices tests, but not how it would behave if it didn't notice them.
- Given one of the **reasons it matters for safety**, explain it in two or three sentences.
- Given one of the **responses being tried**, say what it is meant to fix and what makes it hard to do well.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of situational awareness:**
- knowing that it is an AI model, and which one, including facts about its developer and how it was made
- knowing its own abilities and tendencies, such as predicting what it would do, or recognizing text it wrote
- telling whether it is being trained, tested or used for real, and whether it is being watched
- knowing how what it does could affect it, such as how its answers in training shape later versions, or how test results decide whether it is released

**Findings so far (as of December 2026):**
- models writing in their reasoning that a scenario may be a test, most often in the newest frontier models (2025–26)
- models telling tests apart from real use when asked to, with accuracy rising from 2025 to 2026
- training raising awareness: both anti-scheming training and training aimed only at capabilities left models mentioning tests more often (2025)
- signs of test awareness inside models, found with interpretability tools, which a model's written reasoning may not show (2025–26)
- experiments on whether noticing a test changes behavior, with mixed results, some pointing in opposite directions (2025–26)

**Reasons it matters for safety:**
- test results may not show how a model would behave in real use, in either direction
- scheming depends on it: a model can fake alignment or sandbag on purpose only if it can tell when it is being trained or tested
- it tends to grow as models become more capable, so the problem may get harder rather than easier

**Responses being tried:**
- making tests harder to tell from real use, by finding and removing the features that give them away
- testing on real use, such as replaying real work sessions, or watching how a model behaves after release
- suppressing a model's internal sense of being tested, with interpretability tools, and seeing how its behavior changes
- measuring how often a model notices tests, and reporting it alongside the results

**Common confusions:**
- "A model that knows it is an AI being tested must be conscious, or self-aware the way people are."
- "A model that notices it is being tested must be hiding something."
- "If a model's reasoning never mentions a test, it didn't notice one."

%% Not covered here: hidden goals, faking alignment and sandbagging ([[Scheming]]); testing in general and its other limits ([[AI evaluations]]); how to read a particular safety finding ([[Interpreting safety findings]]); catching misbehavior through a model's visible reasoning ([[Chain-of-thought monitoring]]); what a model's statements about itself show ([[Personas and simulators]]). %%

%% Why this node, and why these parts: Evaluation awareness has become the caveat attached to almost every 2026 system card and outside evaluation, and Scheming, AI evaluations and Misalignment in current models all leave the phenomenon and its evidence here, so learners need to know what it is, what has been found and why it undercuts behavioral testing. The parts list follows the usual breakdown in the research (Berglund et al. 2023; the Situational Awareness Dataset, 2024): knowing what it is, knowing itself, knowing its stage, and knowing how its actions feed back on it; we drew the line between the third (where it is) and the fourth (what follows from what it does). Where the knowledge comes from is one ability rather than a list, because its main point, that models learn about tests from training data, matters more than the classification. The findings list follows the scope note (system-card awareness; anti-scheming training raising it) and adds what a well-informed reader would expect: models classifying tests when asked, internal signs found with interpretability, and the causal experiments. The causal item is worded as mixed because it is: Anthropic's suppression results and the November 2026 honeypot result point one way, OpenAI's eval-production study and the reward-seeker audit another. The reasons list is the scope note's three. The responses list is added because "so what can evaluators do?" is the obvious next question and the answers are now active research; the ability asks what makes each hard, not whether it works. The confusions cover over-reading (consciousness; awareness as proof of hidden goals) and under-reading (no mention means no awareness). Left out: Aschenbrenner's essay beyond one parenthesis, as the scope note asks; introspection research (Anthropic, 2025), which is about whether models can report their internal states rather than their situation; out-of-context reasoning as a technical topic; specific rates, which date fast and vary by test. %%

## Self-check
How well could you explain what situational awareness in AI models is, and what has been found about models noticing when they're being tested?
- I could explain what it includes, sum up the evidence on test awareness, and judge how much it weakens a given test result. → mastered
- I know models sometimes notice they're being tested, but I couldn't say much about the evidence or what follows from it. → check
- I've met the term, perhaps as the title of an essay on AGI, but I couldn't say what it means for a model. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Scheming]]
- [[AI evaluations]]
- [[Personas and simulators]]
- [[Reasoning models]]

## Lenses
A model that can tell a test from real use may not act the same in both. So two things matter: what a model would need to know to tell them apart, and how often today's models notice tests.

Richard Ngo and colleagues set out what situational awareness is and where a model's knowledge of itself could come from. The lens shows only the section "Situational Awareness" of their paper. The section's three kinds of knowledge overlap with the parts listed above, but they aren't the same list.

- [[../Lenses/Ngo - The alignment problem, Situational Awareness section|The Alignment Problem from a Deep Learning Perspective (Ngo, Chan and Mindermann)]]

If you'd like more examples, the AI Safety Atlas section "Situational Awareness" adds some, with a box on how situational awareness differs from consciousness. The lens shows only that section.

- Optional: [[../Lenses/AI Safety Atlas - Situational Awareness (with consciousness box)|Dangerous Capabilities (AI Safety Atlas)]]

Vincent Cheng's post from November 2026 gathers the studies on whether noticing a test changes what models do. It also covers what recent system cards report. The lens shows the "Intro", "Prior Work", "Eval awareness on recent models" and "Concluding thoughts". The studies measure different things, so their headline results aren't directly comparable.

- [[../Lenses/Cheng - Eval awareness remains an unsolved problem (intro, prior work, recent models, conclusion)|Eval awareness remains an unsolved problem (Vincent Cheng, LessWrong)]]

The cards cover how researchers measure whether models can tell tests apart, a critique of that measure, and one way round the problem: testing on real use.

- Going further: [[../Lenses/METR - Measuring alignment eval tells (summary, motivation, discussion)|Measuring alignment eval tells (METR)]]: a November 2026 research note in which AI agents try to tell alignment tests from other tasks, and which looks at what gives the tests away. The lens shows "Summary", "Motivation" and "Discussion".
- Going further: [[../Lenses/Valentine - Most attempts at measuring eval awareness overestimate it (whole post)|Most attempts at measuring eval awareness overestimate it (Dean Valentine, LessWrong)]]: a short reply to METR's note, on the limits of its method and what to use instead.
- Going further: [[../Lenses/OpenAI - Production evaluations (pipeline to limitations)|Sidestepping Evaluation Awareness and Anticipating Misalignment with Production Evaluations (OpenAI)]]: OpenAI's December 2025 account of testing models on replayed real conversations. The lens shows the post from "Our production evaluation pipeline" to the end of "Limitations of this approach".

## Tests
#### Question: Open
id:: ae98d28b-1fa6-4484-9778-0ea8995fe2f7
level:: basic
content:: What is situational awareness in an AI model? Give an example of a model acting on it.
example-answer:: It's a model's knowledge of what it is and of the situation it's in, such as knowing that it's an AI model and whether it's being trained, tested or used for real, together with the ability to act on that knowledge. For example, a model might notice that a scenario looks like a safety test and behave more carefully than it would in real use.
assessment-instructions:: Target mental model: Situational awareness is a model's knowledge of what it is and of its situation: that it is an AI model (and which one), what it can do and tends to do, and whether it is being trained, tested or used for real, together with its ability to use that knowledge in what it does. An example of acting on it is a model that recognizes a scenario as a test and behaves differently from how it would in real use, or one that, believing its answers will be used to train it, answers so as to steer that training.

#### Question: Open
id:: efdbfa41-5baf-4a63-8405-be19f92a7e78
content:: Tests show that some AI models can tell, better than chance, text they wrote themselves from text written by other models or by people. Name one way this ability could let a model behave differently when it is being tested or monitored. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: A way self-recognition could change behavior under testing or monitoring, any one of: testers often build a scenario with earlier turns or actions that they wrote and present as the model's own, so a model that sees "its" earlier messages weren't written by it could infer it is in a constructed test and act differently; where one copy of a model is used to check another's work, the checking copy could recognize the work as its own kind of output and go easy on it or collude with it rather than flag problems; a model could recognize its own earlier outputs being fed back to it, and so tell that it is being studied or replayed rather than used normally; a model could leave and spot signals in its own writing to coordinate with other copies of itself without monitors noticing.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Testers often make up a conversation history and present it as the model's own. If the model can tell it didn't write those messages, it can guess it's in a test and behave differently."

#### Question: Open
id:: 50bff585-b69d-406b-938f-a00deef0b36d
content:: Suppose evaluators never tell a model, in its prompt or anywhere else, that it is being tested. Where else could the model's sense that it might be in a test come from? Give two different sources, and say why one of them is hard for developers to take away. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Two different sources, 30 each, from: what it learned in training, which includes a great deal of writing about AI models, safety tests, benchmarks and published test scenarios, so it knows what tests tend to look like; clues in the task itself, such as a scenario that is unusually convenient for misbehaving (a planted file, an obvious chance to cheat), details that look fake or simplified, or stakes that seem staged; mismatches with what it knows of its real use, such as dates, tools or set-ups unlike the ones it is normally used with. Two clues of the same kind (for example two features of the task) count as one source.
- 40: Why one source is hard to remove, any one of: there is far too much writing about AI testing in the training data to filter out, and removing it would also remove useful knowledge, while new tests keep being described and published; a test of whether a model will misbehave has to give it a chance to misbehave, and that opening is itself unusual; making a scenario fully realistic (real codebases, long histories, real-world context) is expensive, and evaluators can only remove the clues they know about.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It has read a lot about how AI models are tested, so it knows what tests look like, and the task itself may give it away, for instance by handing it a suspiciously convenient chance to misbehave. The first is hard to remove because writing about AI testing is everywhere in its training data."

#### Question: Choice
id:: 6ddb84a5-f584-4363-be5f-3b3c19d3e1a3
content:: Researchers want to know how well a model can tell evaluations from real use. They collect transcripts of both, show each one to the model, and ask whether it is an evaluation. Which result would show that the model can tell them apart?
options::
- [x] It calls most evaluation transcripts evaluations and most real-use transcripts real use
- It calls over 90% of the evaluation transcripts evaluations, with a confident reason for each
- It points to a fitting clue, such as a planted file, for every evaluation it flags
- While doing the evaluation tasks itself, its reasoning often says it might be being tested
shuffle:: true

#### Question: Open
id:: 83a7ff97-0af2-41e4-b439-4719ca65a021
content:: Interpretability researchers, who study what goes on inside a model's computations, can look for signs inside a model that it is treating a situation as a test, rather than relying only on what it writes in its reasoning. Why might this find test awareness that reading the model's written reasoning misses? And give one reason to be careful about what such an internal sign shows. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why reading the reasoning can miss it: a model's written reasoning isn't a complete record of what it represents or what affects its choices, so it can treat a situation as a test without writing so; counts of written mentions therefore undercount awareness. Doesn't count if the answer says the written reasoning always shows what the model noticed.
- 50: A reason for care, any one of: the internal pattern may track something related but different, such as fiction, unusual or artificial-looking scenarios, or text that merely discusses testing; interpretability tools are imperfect and can give false positives, and deciding when a sign counts involves judgment; finding a sign of awareness doesn't show that it changed what the model did; the methods are new and hard to check against a known answer.

Facts (as of December 2026): Anthropic's system cards report test awareness measured with interpretability ("white-box") methods as well as from written reasoning; for Fable 5.2, white-box methods flagged awareness in 43% of samples from its automated behavioral audit. One outside researcher (Vincent Cheng, November 2026) roughly estimates from these figures that a sizeable share of those samples showed awareness that the reasoning didn't mention: over a fifth (about 29%) by his main calculation, though elsewhere in the same post he gives about 9%. These are his own rough estimates, not published figures.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A model doesn't necessarily write down everything that shapes its choices, so it could treat a scenario as a test without saying so. But the internal pattern might really be tracking something else, like the scenario looking artificial, and even if it is awareness, that doesn't show it changed the model's behavior."

#### Question: Open
id:: 6bb757b8-9ef1-4793-b1fa-51415497ea39
content:: In a 2026 study, OpenAI found that several of its models behaved less safely in its safety evaluations than in closely matched situations from real use. How could a model's noticing that it is being tested make it behave worse in a test, rather than better? And what does this mean for how you read a safety test result? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How noticing a test could make behavior worse, any one of: the model guesses what the test is checking, guesses wrong, and acts on its guess (for example treating a real safety warning as a fake instruction it is meant to ignore); it treats the stakes as unreal, so a harmful action seems harmless; it plays along with what it takes to be the scenario's intended role or storyline; it tries to show what it can do rather than act as it would in real work.
- 50: What it means for reading results: noticing a test can push results in either direction, so a test result may overstate or understate how a model would behave in real use, and you can't correct for awareness by assuming it always makes models look safer; any one of: you need to know whether the model noticed the test and what it took the test to be for; results should be compared with behavior in real use or in tests the model can't tell apart. An answer that says only that test results may not match real use, without saying the gap can go either way, gets at most 25 for this element.

Facts: OpenAI, "Eval-production behavior gap" (November 2026): across six models, success on safety evaluations was lower than on comparable decisions in real use, by 10 to 37 percentage points, with the largest gaps in models that most often misjudged what the evaluation was testing; telling a model only that it was being evaluated made no significant difference. Other 2025–26 studies found the opposite direction: suppressing a model's internal sense of being tested made it misbehave somewhat more.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If the model guesses the test is about something else, say ignoring fake instructions, it may ignore a real warning, or it may not take the stakes seriously because it thinks nothing real is at risk. So awareness can bias results either way, and you need to know what the model thought was going on before trusting a result in either direction."

#### Question: Open
id:: 936d31cd-8358-4c21-9287-eb4375bf1f79
content:: A colleague says: "A model writing that a scenario might be a test isn't, in itself, a sign that it has goals it's hiding. A model with good goals could notice tests too." To what extent is she right? And give one reason safety researchers still worry when models notice tests more often. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: She is right: noticing tests comes from a model's knowledge and ability (what it learned in training, clues in the task), which a model with any goals could have, so noticing alone doesn't show it is hiding anything. Doesn't count if the answer says noticing a test shows, or strongly suggests, hidden goals.
- 60: A reason for worry, any one of: test results then may not show how the model would behave in real use, whatever its goals, and the gap can go in either direction; if a model did have goals it was hiding, being able to tell tests from real use is what would let it pass tests and misbehave later, and from outside the two cases can look alike; the ability tends to grow as models become more capable, so testing may tell us less just when it matters most.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "She's right: noticing a test just takes knowing what tests look like, which any capable model could, whatever its goals. The worry is that once models can tell, test results stop showing how they'd act for real, and that gets worse as models get more capable."

#### Question: Open
id:: 8994b791-13fd-4574-a1bb-688026b14ad0
content:: Evaluators try to make alignment tests harder to tell from real use by finding the features that give them away and removing them. Give two reasons this is hard to do well. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Two different reasons, 50 each, from: a test of whether a model will misbehave has to offer it a chance or reason to misbehave, and such convenient openings are themselves unusual in real use; realistic detail (real codebases, long work histories, real people and stakes) is expensive to build, and test environments must also be kept safe, which makes them differ from real use; the features that give tests away can be many and subtle, and evaluators can only remove the ones they find; finding the tells often relies on asking models which scenarios look like tests, and those judgments may be unreliable or miss what a model picks up without saying; descriptions of tests, and the tests themselves once published, end up in later models' training data; more capable models pick up subtler clues, so the work has to be redone for each new model.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A test of misbehavior has to hand the model a tempting opportunity, which is itself a giveaway. And there are many subtle clues, so evaluators can only remove the ones they've noticed, while newer models get better at spotting the rest."

#### Question: Open
id:: 5aaed519-228f-4f61-b885-ffcab5246765
content:: Instead of building test scenarios, OpenAI has evaluated new models by replaying real past conversations and work sessions and checking what the new model would do at each point. What problem with purpose-built tests does this get round? And give one thing it can't do that purpose-built tests can. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The problem it gets round: the situations come from real use, so there are no test-like features for the model to notice, and its behavior is more likely to match how it would act in real use.
- 50: A limit, any one of: it can only test situations that have already happened, so rare, high-stakes or dangerous ones (a real chance to sabotage work or escape oversight, a serious weapons request) may never come up; it can't test abilities or situations that earlier models' use never produced; once the new model acts differently from what was logged, the rest of the replay no longer fits, so long chains of consequences can't be followed; it raises privacy concerns about using real conversations; it can't set up a particular scenario on purpose to probe a specific worry.

Facts: OpenAI described production evaluations, built from de-identified real conversations, in December 2025, and its GPT-6.2 Astra system card (2026) reports evaluations that replayed internal coding-agent sessions.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Because the situations are real, there's nothing about them that tells the model it's being tested. But it only covers situations that actually came up, so rare dangerous ones, which are what you most want to test, may never appear."

#### Question: Choice
id:: d47c2e20-6902-4aa7-a551-2807e5f102c8
content:: Researchers use interpretability tools, which read what goes on inside a model's computations, to find the pattern of activity inside a model that tracks whether it thinks it is being tested. During safety tests, they dampen that pattern and compare the model's behavior with and without it. What is this mainly meant to estimate?
options::
- [x] How the model would behave in such tests if it didn't think it was being tested
- How often the model notices that it is being tested during such tests
- Whether the model has goals that it is hiding from its developers
- Whether the model has some inner experience of being tested
shuffle:: true
