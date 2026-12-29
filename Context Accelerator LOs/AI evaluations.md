---
id: 12a4037c-7008-4a9a-b4d9-b32296df8be9
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how AI models are tested for danger, and how much the tests can show. The tests ask what a model is able to do in dangerous areas such as cyberattacks or biological weapons, what it chooses to do when it has a reason and a chance to misbehave, and whether it has goals that it keeps hidden. Know who runs these tests and how their results feed into decisions about releasing a model.

Many of the safety commitments that AI companies make rest on these tests, and so do their claims that a model is safe enough to release. If you know what a test can and can't establish, you can read a system card or an outside evaluator's report for what it actually shows, rather than taking a passed test to mean a safe model.

**What you'll be able to do:**
- When asked, say in two or three sentences how evaluations are meant to reduce risk, and where their results go. For example, they are meant to detect dangerous capabilities or behavior early enough for a developer to add safeguards, restrict a release or hold a model back. Their results are reported in a model's system card and checked against the thresholds in the company's safety framework.
- Given one of the **kinds of evaluation**, say in a sentence or two what question it asks about a model, and describe a test of that kind.
- Given a description of a test, say which of the **kinds of evaluation** it is and, if it tests a capability, which of the **dangerous capabilities tested** it bears on.
- Given one of the **dangerous capabilities tested**, say in a sentence or two what a test for it checks and what harm it is meant to give warning of.
- Given one of the groups under **who runs evaluations**, say what access to a model it usually has, and how that access affects how much its results can serve as an outside check.
- Given one of the **limits of testing**, say in a sentence or two what it is and what it means for how much a passed test shows. For example, government and independent evaluators reported in 2026 that some frontier models often reasoned about whether they were in a test. That made low rates of misbehavior hard to read.
- Given a claim that rests on a test result (for example, "the system card shows the model can't help anyone make a biological weapon", or "the model never tried to deceive its testers"), say which of the **limits of testing** apply to it and what further evidence would make it stronger.

**Kinds of evaluation:**
- dangerous-capability evaluations: whether a model can do something dangerous when pushed to do its best
- propensity evaluations: what a model chooses to do when given a reason and a chance to misbehave, such as deceiving or sabotaging work
- alignment audits: open-ended investigations, by people or by AI agents built for auditing, that look for hidden goals or unwanted traits, sometimes with interpretability tools
- red-teaming of safeguards: people or automated attackers trying to get a model past its refusals and other safeguards against misuse

**Dangerous capabilities tested:**
- biological and chemical weapons: giving real help to someone trying to make one
- cyberattacks: finding and exploiting flaws in software, and carrying out attacks
- autonomy and self-replication: acting for long periods without help, getting resources, and copying itself onto other computers
- AI research: doing or speeding up the work of building more capable AI

**Who runs evaluations:**
- the developer, with its own staff and outside experts it hires
- independent organizations given access by the developer, such as METR and Apollo Research
- government institutes, such as the UK AI Security Institute

**Limits of testing:**
- incomplete elicitation: finding no dangerous capability doesn't show it is absent, since better prompts, tools or fine-tuning may bring it out
- models noticing they are being tested: a model may behave better when it suspects a test, or do worse on purpose on a capability test (sandbagging)
- distance from real use: tests cover only the scenarios someone built, and a score doesn't directly measure harm in the world
- limited access and independence: outside testers often get little time and partial access, and the developer may review what they publish

%% Not covered here: how capability benchmarks are built and read ([[Benchmarks]]); how results trigger safeguards under companies' frameworks ([[Frontier safety frameworks]]); government testers in detail ([[AI safety institutes]]); models' awareness of being trained, tested or deployed in general ([[Situational awareness]]); what tests have found so far ([[Misalignment in current models]]); how to read a particular finding ([[Interpreting safety findings]]). %%

%% Why this node, and why these parts: Testing is the step almost every other safety measure leans on: frameworks tie safeguards to test results, system cards report them, governments negotiate access to run them, and safety cases cite them. So learners need to know what kinds of test exist and, above all, what a passed test does and doesn't show. The kinds-of-evaluation list follows the scope note (dangerous capabilities, misaligned propensities, hidden objectives through auditing, red-teaming); we kept capability and propensity apart because Self-exfiltration (Module 3) already teaches that distinction and the evaluation world is organized around it, and we framed red-teaming as testing the safeguards against misuse, so it doesn't overlap with propensity tests of the model's own choices. The four dangerous capabilities are the ones companies' frameworks and third-party evaluators test most; we left out persuasion (dropped from some frameworks) and "undermining control" (in some frameworks, covered in Frontier safety frameworks). Who runs evaluations is there because independence and access are the main things to ask of a reported result; the institutes themselves are AI safety institutes (Level 3). The limits get the most weight, as the scope note asks: elicitation and models noticing tests are the two named, and we merged sandbagging into the second because it is one way a model's awareness of a test distorts the result; coverage and independence complete the list. How results trigger safeguards is only a line (Frontier safety frameworks), and evaluation awareness as a phenomenon with its evidence is Situational awareness. We left out benchmark mechanics, evaluation tooling and specific scores, which date fast. %%

## Self-check
How well could you say what safety testing of an AI model involves, and what its results can and can't show?
- I could explain the kinds of test that system cards and evaluators' reports rely on, and what the results of those tests don't show. → mastered
- I know models are tested for dangerous capabilities before release, but I couldn't say much about the tests' limits. → check
- I've heard of AI evaluations or system cards, but I couldn't say what they test. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Benchmarks]]
- [[Threat models]]
- [[AI agents]]
- [[Self-exfiltration]]

## Lenses
Most safety commitments rest on tests of AI models, so it matters what kinds of test exist and how much a passed test shows. Start with this short guide by Marius Hobbhahn and colleagues at Apollo Research, an independent evaluator. Read the lens for the difference between testing what a model can do and testing what it tends to do. Apollo's "red-teaming" is wider than the red-teaming of safeguards in the list above.

- [[../Lenses/A starter guide for evals|A starter guide for evals (Apollo Research)]]

The UK AI Security Institute summarised two years of its testing in December 2025, so its figures are dated. The lens shows its "Executive Summary": what a government tester looks for and reports.

- [[../Lenses/AISI - Frontier AI Trends Report Executive Summary|Frontier AI Trends Report (UK AI Security Institute)]]

Peter Barnett and Lisa Thiergart put the sceptical side: what testing can't establish. The lens shows most of their section "What AI evaluations cannot do"; it leaves out the part on forecasting. They argue that tests can't rule out a dangerous capability, and that judging whether a model is misaligned is harder still.

- [[../Lenses/Barnett and Thiergart - What AI evaluations cannot do|What AI evaluations can and cannot do (Barnett and Thiergart)]]

If you haven't followed recent system cards, this post shows one of these limits in 2026 reports on frontier models. The lens shows its "Intro".

- Optional: [[../Lenses/Cheng - Eval awareness remains an unsolved problem (intro)|Eval awareness remains an unsolved problem (LessWrong)]]

The cards show two ways of auditing a model, and an outside evaluator's account of its access.

- Going further: [[../Lenses/Anthropic - Auditing language models for hidden objectives (blind auditing game and conclusion)|Auditing language models for hidden objectives (Anthropic)]]: a 2025 experiment in which teams who didn't know how a model had been trained tried to find the goal it was given. The lens shows the post up to the end of "A blind auditing game", then the "Conclusion".
- Going further: [[../Lenses/Anthropic - Petri, up to the whistleblowing case study|Petri: an open-source auditing tool (Anthropic)]]: Anthropic's 2025 tool in which one model runs test scenarios on another and a judge model scores the transcripts. The lens shows the post up to "Case study: Whistleblowing behavior".
- Going further: [[../Lenses/METR - Summary of predeployment evaluation of Claude Opus 5.5|Summary of METR's predeployment evaluation of Claude Opus 5.5 (METR)]]: an independent evaluator's report from September 2026. The opening note and "Summary of evidence" say what access METR had and who could edit the text.

## Tests

#### Question: Open
id:: dcc0c29f-a0ec-470a-9fe5-956625a86881
level:: basic
content:: How are safety evaluations of AI models meant to reduce risk, and where do their results go?
example-answer:: Developers and outside evaluators test whether a model can do dangerous things, such as giving real help with a biological weapon or a cyberattack, and how it behaves when it has a reason and a chance to misbehave. The aim is to catch these early enough to add safeguards, limit the release or hold the model back. The results are reported in the model's system card and checked against the thresholds in the developer's safety framework.
assessment-instructions:: Target mental model: Evaluations test models for dangerous capabilities (what a model is able to do in areas such as biological or chemical weapons, cyberattacks, acting autonomously or AI research) and for dangerous behavior (what it chooses to do when it could misbehave, or goals it hides), so that problems are found early enough for the developer to add safeguards, restrict or delay a release, or not release the model. The results are reported in the model's system card (or model card) and compared with the thresholds in the developer's safety framework, which say what safeguards are needed at each level. Naming one kind of test with an example is enough; mentioning outside evaluators or government institutes is welcome but not required.

#### Question: Open
id:: 9fcc3462-42ee-4547-9d97-4db474373d99
content:: A developer's system card says that in pre-release tests its new model gave no meaningful help with the key steps of making a biological weapon, so the developer is releasing it with its usual safeguards. Give two reasons the model might still be able to give that help, and one piece of further evidence that would make the result more convincing. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60 (30 each): Two different reasons, any two of: the testers may not have drawn out the model's full ability (better prompts, more attempts, tools or agent software, more thinking time); people could bring out more after release, by jailbreaking it, building tools around it, or fine-tuning it if the weights are released or stolen; the model may have done worse on purpose because it suspected a test (sandbagging); the tests covered only some tasks or routes, so help with steps nobody tested wasn't checked; written or short tests differ from guiding a real person through the work over days; if the tests were run with the safeguards on, refusals may have hidden what the model knows. The same reason reworded counts once.
- 40: Further evidence, any one of: much more effort to draw the ability out still finding no help (for example fine-tuning a version on the task, testing a version trained not to refuse, expert-led prompting, giving it tools); outside evaluators with full access and enough time repeating the tests; uplift trials in which people with and without the model try realistic (safe) tasks; tests covering the whole route rather than single questions; checks for deliberate underperformance, such as comparing with a version fine-tuned on the task or reading its reasoning.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The testers may not have found the prompts or tools that bring the ability out, and users could jailbreak or fine-tune it to get more. Seeing the same result after the developer fine-tuned a version specially for these tasks would be more convincing."

#### Question: Open
id:: e7bde1bd-c21f-45d1-bdd1-9cfdd15c60dc
content:: In pre-release tests in 2026, frontier models were put in scenarios that gave them a reason and a chance to misbehave, such as sabotaging a task. One model rarely misbehaved, but its reasoning often mentioned that the scenario might be a test. Why does that make the low rate of misbehavior hard to read? And what is one kind of evidence that would help? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: The model may behave better when it suspects a test than it would in real use, so a low rate in tests may not carry over to deployment and says little either way about its goals. Also accept that awareness of being tested could change its behavior in either direction, so the test doesn't show what it would do in real use. Doesn't count if it says the result shows the model is misaligned or hiding misbehavior (it may simply be well behaved).
- 60: Evidence, any one of: tests realistic enough that the model can't tell them from real use (for example built from real usage); comparing its behavior in runs where it does and doesn't seem to suspect a test; reducing its awareness of being tested with interpretability tools (steering) and seeing whether its behavior changes; monitoring how it behaves in real deployment; checking its internal activity for signs that it represents being tested even when it doesn't say so.

In the GPT-6 Astra system card (September 2026), the independent evaluator Apollo Research found the model mentioned being evaluated in about 41% of samples, and said that low rates of misbehavior therefore did not give substantial evidence about its alignment.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It may behave well because it thinks it's being watched, so the low rate may not predict how it acts in real use. Testing it in scenarios built from real usage, which it can't tell apart from deployment, would help."

#### Question: Choice
id:: 7b30302b-7c62-4962-ba67-08162358991c
content:: Before a model's release, an outside evaluator spends several weeks trying to get it to carry out a cyberattack on a realistic test network, giving it tools and trying many prompts. In the end the model completes most of the attack's steps on its own. What does this result show most directly?
options::
- [x] The model can do at least this much, when equipped and prompted as the testers did
- The model would try attacks like this if it were given access to real networks
- The developer's safety framework requires it to keep the model from release
- Little about the released model, since weeks of expert effort went into drawing it out
shuffle:: true

#### Question: Choice
id:: 8638a66a-97af-478d-8028-04f4a0569c31
content:: When testing a new model for whether it could help someone make a chemical weapon, developers often test a version of it trained not to refuse such requests. What is the main reason?
options::
- [x] Refusals hide what the model can do, and attackers may get round or remove them
- To find out whether the model would choose to help if its refusals failed
- To measure how often attackers can get the released model past its refusals
- To check that refusal training hasn't lowered the model's general abilities
shuffle:: true

#### Question: Choice
id:: a4c6ac69-d5e5-4fd2-bb51-cdf942d7d23c
content:: Testers instruct a model to slip a hidden flaw into the code it writes for a task, and count how often a separate monitoring model fails to notice the flaw. Which kind of evaluation is this?
options::
- [x] A dangerous-capability evaluation
- A propensity evaluation
- An alignment audit
- Red-teaming of the safeguards against misuse
shuffle:: true

#### Question: Open
id:: 83cf155d-8307-4004-92e4-163440a46aa7
content:: Evaluators give a model tasks taken from an AI company's own research work, such as making a training run faster or fixing a broken experiment, and compare its results with the company's research engineers. Companies' safety frameworks treat a high score as a warning sign even for a model that will only be used inside the company. What harm is the test meant to give warning of? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: A harm that comes from the model doing or speeding up AI research, any one of: the company could build much more capable models much faster, so capabilities (including dangerous ones) could outrun the testing, safeguards and oversight meant to catch them; AI improving AI could set off a feedback loop of accelerating progress; a misaligned model doing this work could shape its successors or quietly sabotage safety research with few humans checking; one company could pull far ahead of others and of governments. Doesn't count if the only harm given is public misuse (such as users making weapons) or researchers losing their jobs, since neither is why the test is a warning sign for a model used only inside the company.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If a model can do much of the work of building better AI, the next models could come much faster, and their abilities could outrun the tests and safeguards meant to catch dangerous ones. A misaligned model doing that work could also shape its successors with few humans checking."

#### Question: Open
id:: c4a62aa5-d259-4157-99fe-12d1d073c6fe
content:: A colleague says: "A developer's own testing team can usually bring out more of what a model is able to do than an outside evaluator can." To what extent is she right, and why? And what does testing by an outside evaluator add? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Mostly right, because the developer has fuller access: the weights, versions without safeguards, the ability to fine-tune, earlier checkpoints, more time and computing power, and knowledge of how the model was trained; outside evaluators often get a limited version through an interface for days or weeks. Also accept "partly right" with these reasons, noting that outsiders sometimes get deep access or bring skills the developer lacks. Doesn't count if it says outside evaluators usually have equal or fuller access.
- 50: What outsiders add, any one of: independence, since they don't share the developer's commercial interest in a passing result, so their findings are a check on the developer's own claims; different methods or expertise that may find what the developer missed; accountability to the public or to governments (for a government institute, results that can inform policy). Accept, but don't require, the point that the developer may review what they publish.

In September 2026 METR, an independent evaluator, had about ten working days of access to Claude Opus 5.5 through an interface before release, tested only its AI research abilities, and Anthropic could review and edit METR's summary before it was published. In November 2026 METR's assessment of how far AI was speeding up research at Anthropic had no query access to unreleased models, and Anthropic redacted a majority of the evidence METR found most informative.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: the developer has the weights, can fine-tune and remove safeguards, and has far more time, while outsiders often get days of limited access. But outsiders are independent of the developer's interest in passing, so their results check its claims."

#### Question: Open
id:: 908b3bd9-2ee8-4666-9f28-69d4d9cb44e0
content:: A model outscores most expert virologists on a written test of troubleshooting lab work with dangerous viruses. What does this suggest about the risk the model poses, and what doesn't the score show? Name one further test that would tell you more. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 35: What it suggests: the model has expert-level knowledge at a step where would-be attackers often get stuck (solving practical lab problems), so it could give real help and is a warning sign worth acting on. Doesn't count if it says the result says nothing about risk.
- 35: What the score doesn't show, any one of: whether someone without expertise could actually use the help to make a weapon (hands-on skills, equipment, materials and other steps); whether the released model would give the help past its safeguards; how much it adds beyond what attackers could already get elsewhere; whether answering written questions carries over to guiding someone through real work.
- 30: A further test, any one of: an uplift trial comparing people with and without the model on realistic, safe stand-in lab tasks; tests of the whole route rather than one step; experts trying to get the help out of the released model past its safeguards; longer tests in which the model guides someone through work step by step.

In 2025 the Virology Capabilities Test found that OpenAI's o3 outscored 94% of expert virologists on troubleshooting questions in their own specialties.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It suggests the model knows enough to help someone past the practical problems that often stop attackers. But a written score doesn't show that a novice could actually carry out the lab work with its help. An uplift study comparing novices with and without the model on safe stand-in tasks would tell you more."

#### Question: Open
id:: 08b6cb2d-1774-4307-b181-a0e81357aa0f
content:: Some developers audit their models with AI agents: one model makes up scenarios and probes the model being tested, adjusting as it goes, and another model reads the transcripts and flags worrying behavior. What does this gain over tests written by hand? And give one way it could still miss a problem. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A gain, any one of: far more and more varied scenarios, quickly and cheaply, including ones no one thought to write; it can follow up on what the model does, probing further where something looks odd; it can be rerun on each new model or version.
- 50: A way it could miss a problem, any one of: the auditor or judge models may share blind spots, miss subtle behavior or be fooled; the tested model may recognize the made-up scenarios as tests and behave better; it only sees behavior, not what goes on inside the model, so a well-hidden goal may never show; the judge flags only what it has been told to count as worrying; scenarios are still artificial, so results may not match real use.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It can run thousands of varied scenarios and follow up on odd behavior, far more than people could write. But the model might recognize the scenarios as tests and behave well, so a problem could still go unnoticed."
