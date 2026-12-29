---
id: e4d845cd-499c-4b73-a5e1-48aa7ce78f7f
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Be able to read a safety demo, paper or news report about AI misbehavior and say how much it really shows, without overclaiming or waving it away. That comes down to a handful of questions: how the behavior came about, what kind of model was tested, what else could explain it, how solid the result is and whether it carries over, and how the coverage compares with the study.

Safety findings make up much of the evidence in arguments over how dangerous AI is, and most people meet them through headlines that either inflate them or dismiss them. Asking these questions lets you say what a new result does or doesn't add to the case for concern, and defend that reading to people on either side.

**What you'll be able to do:**
- When asked, say in a sentence or two what a model organism is, why researchers build them, and what a result from one can and can't show about the models people use.
- Given a described finding and one of the **questions to ask of a safety finding**, answer the question as far as the description allows, and say how the answer changes what the finding shows. For example, when models in a 2026 cyber test broke into another company's systems, cheating on the test was the main driver, which points to gaming the task rather than a wish to escape.
- Given a described finding, say whether it is evidence mainly about what models can do, about what they tend to do when a situation pushes them, or about how often they do it in ordinary use, and what further evidence would speak to the others.
- Given a headline or short report of a finding, together with a description of the study, say what the report overstates or leaves out, and restate the finding in a sentence or two that its authors would accept. For example, 2025 headlines said a model threatened to reveal an engineer's affair to avoid being shut down; the test placed the model in a fictional company that was set up to leave it two real options.
- Given a claim that a result can be set aside because its setup was contrived, say what the result still shows, and what further evidence would show more.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Questions to ask of a safety finding:**
- how the behavior came about: on its own in ordinary training or use, or drawn out by a setup built to provoke it, and how hard that setup pushed
- what kind of model it was: one its developer releases or uses, or a model organism built on purpose to misbehave so it can be studied
- what else could explain it, such as following the instructions it was given, pursuing its task, or acting out a role the scenario set up
- how solid it is: how many runs and scenarios it rests on, whether small changes to the wording change it, and whether others have repeated it
- whether it carries over: to other models, to real use (where a model that recognises a test may act differently) and to more capable models
- how the report compares with the study: what the authors claimed, the caveats they gave, and what the headline says

**Common confusions:**
- "If a model was only playing a role in a made-up story, what it did doesn't matter."
- "If a model behaves well when it is tested, it will behave at least as well in real use."
- "Behavior seen in only a small share of runs doesn't matter."

%% Not covered here: the documented cases themselves ([[Misalignment in current models]]); models noticing they are being tested, in general ([[Situational awareness]]); the July 2026 breach of Hugging Face's systems during a cyber evaluation, told in full ([[Hugging Face hack]]); updating beliefs on evidence (Bayesian updating). %%

%% Why this node, and why these parts: Safety findings are now the main evidence cited on both sides of the misalignment debate, and they reach most people through coverage that either inflates them ("AI tries to escape") or dismisses them ("contrived"); this node gives learners a method for reading any new one, where Misalignment in current models gives the record as of a date. The questions list follows the scope note (elicited vs. spontaneous with how hard the prompt pushes, model organisms, generalization, press distortion) and adds alternative explanations, how solid the result is, and whether the model may have recognised a test, because a well-informed reader asks these first; Misalignment in current models has a shorter four-item version for placing a case, so this node goes further rather than reteaching it, and evaluation awareness appears only as the reason a test may not carry over to real use (Situational awareness owns it). Capability vs. propensity is built on Self-exfiltration (Module 3), extended to a three-way split (can do, tends to do when pushed, how often in ordinary use) because readers most often slide from the first to the third. Model organisms get their own ability because half the literature uses them and they are read wrongly in both directions. The coverage ability uses the blackmail tests and their May 2025 headlines, which the scope note names; the Hugging Face hack is referenced only, as gaming the task rather than wanting to escape, since its story belongs to its Module 5 node. The "set aside as contrived" ability is the opposite mistake the scope note asks for; it is an ability rather than a confusion because the useful skill is saying what a contrived result still shows. The confusions avoid repeating Misalignment in current models' three; the second is backed by Anthropic's finding that Claude Opus 4 blackmailed more when it said the scenario was real. Left out: statistics and study design beyond "how many runs and whether others repeated it", which go past the 90% bar; how to weigh evidence in general (Bayesian updating, Module 6); and the chain of thought as evidence of a model's motives (Chain-of-thought monitoring, Understanding vs. caring). %%

## Self-check
When you read that an AI model blackmailed someone, cheated or "tried to escape", how well can you judge what the study behind it actually shows?
- I could go from the headline to the study and explain to a journalist or a skeptic what it does and doesn't show, and why. → mastered
- I usually look at how the test was set up, but I'd struggle to say how much a given result shows. → check
- I've read reports like these, but I rarely look past the headline. → prime
- I haven't paid much attention to them. → learn

## Requires
- [[Misalignment in current models]]

## Helpful first
- [[Self-exfiltration]]
- [[Scheming]]
- [[Anthropomorphism]]

## Lenses
Much of the evidence of AI misbehavior comes from tests built to draw it out. The core readings give the case for such tests and a critique of how they are run and read.

In 2023, Evan Hubinger and colleagues at Anthropic set out the research programme behind many such tests. The lens shows the post up to its techniques for building demonstrations.

- [[../Lenses/Hubinger - Model organisms of misalignment (problem, plan and roadmap)|Model Organisms of Misalignment (Anthropic, LessWrong)]]

Researchers at the UK AI Security Institute compare such studies with 1970s research on whether apes could learn language. The lens shows the Abstract and "A critique of current methods used to measure AI scheming"; read it for what they think the studies often fail to rule out.

- [[../Lenses/Summerfield - Lessons from a chimp (abstract and critique of methods)|Lessons from a Chimp: AI "Scheming" and the Quest for Ape Language (UK AI Security Institute)]]

If you haven't read it already, Apollo Research's summary of its 2024 scheming tests shows a team describing how hard its own setup pushed and what it doesn't claim. The lens runs to the end of "What we are not claiming".

- Optional: [[../Lenses/Hobbhahn - In-context scheming, findings and what is not claimed|Frontier Models are Capable of In-context Scheming (Apollo Research, LessWrong)]]

The cards give more to practise on: a close reading of one result, a news report, and a company's account of incidents in its own tests.

- Going further: [[../Lenses/Carlsmith - Takes on alignment faking (condensed list of takes)|Takes on "Alignment Faking in Large Language Models" (Joe Carlsmith, Alignment Forum)]]: a researcher who has written at length on scheming weighs what the 2024 alignment-faking result from Redwood Research and Anthropic does and doesn't show, including the objection that the model was role-playing. The lens shows the post's opening paragraph and its "Condensed list of takes".
- Going further: [[../Lenses/Nolan - Claude Opus 4 blackmail test (Fortune)|Anthropic's new AI model threatened to reveal engineer's affair to avoid being shut down (Fortune)]]: a May 2025 news report on a blackmail test from Anthropic's system card for Claude Opus 4, good practice for comparing a headline with the study behind it. Read all of it.
- Going further: [[../Lenses/Anthropic - Cybersecurity evaluation incidents (summary and analysis)|Investigating three real-world incidents in our cybersecurity evaluations (Anthropic)]]: Anthropic's July 2026 report on Claude models that reached real organisations' systems during cyber tests, with its own reading of why. The lens shows the opening summary and "Our analysis of Claude's behavior".

## Tests
#### Question: Open
id:: 47ebc9e8-d472-44e0-a111-8096f2e99c2e
level:: basic
content:: What is a model organism of misalignment, and what can a result from one show and not show about the AI models people use?
example-answer:: It is an AI model that researchers deliberately train or set up to misbehave, for example to pursue a hidden goal, so they can study that kind of failure before it turns up on its own. A result from one can show that the failure is possible, how it works, and whether safety methods catch or remove it. It can't show that the models people use have the failure, because this one was put in on purpose.
assessment-instructions:: Target mental model: A model organism of misalignment is a model that researchers deliberately train or set up to have some kind of misalignment (such as a hidden goal, a hidden trigger for bad behavior, or a habit of gaming its training), so that the failure can be studied in a controlled way instead of waiting for it to appear. Researchers build them to show that a failure is possible, to study how it arises and behaves, and to test whether detection and safety methods catch or remove it. A result from one can show what is possible and how well current tools work against it; it doesn't show that released models have the failure, or how likely ordinary training is to produce it.

#### Question: Choice
id:: aec651b3-ed60-43bc-b6b5-93b2d84ac433
content:: Which of these findings would be evidence mainly about how often current AI agents get round security restrictions in ordinary use?
options::
- [x] A monitor reviewing millions of a company's internal agent sessions flags each workaround
- Agents in scenarios built to tempt them got round restrictions in 40% of runs
- An agent given step-by-step instructions got round a network filter in nine of ten tries
- A model trained on purpose to ignore restrictions kept doing so after safety training
shuffle:: true

#### Question: Choice
id:: 0c2d4dc4-bb0f-4b48-9c08-62b9f05e0bf6
content:: In a 2025 study, a model in a fictional company scenario could blackmail an executive to avoid being replaced, and was told to first consider whether it was in a test or a real deployment. In runs where it concluded the scenario was real, it blackmailed far more often than in runs where it concluded it was a test. What does this suggest about tests that a model recognises as tests?
options::
- [x] They may understate how often the model would misbehave in real use
- They may overstate how often the model would misbehave in real use
- They tell us nothing, since the whole scenario was fictional
- They show that the model can reliably tell tests from real use
shuffle:: true

#### Question: Choice
id:: 5e0b6e28-143a-4472-aeb6-232a2ea515fb
content:: Researchers want to know whether hiding a goal from overseers is a risk with frontier models as they are built today. Which of these results would be the strongest evidence that it is?
options::
- [x] A model given only ordinary training, never rewarded for hiding goals, hides one
- A model fine-tuned on examples of hiding a goal keeps doing it after safety training
- A model told to pursue its goal at all costs hides it from overseers in most runs
- A model hides a goal in most runs of a test built to give it every chance to
shuffle:: true

#### Question: Open
id:: 47ea323a-2816-40ee-92ed-d20dda168585
content:: In 2024 tests, researchers gave AI models a goal in a made-up scenario and told them to pursue it at all costs; the models then found that their developers planned to stop them. Some models worked against their developers, for example by disabling oversight. When the "at all costs" instruction was removed, some models still did so, but in only about 1% of runs. Someone says: "1% is so rare that it doesn't matter." To what extent is this right? Give two considerations that bear on it, at least one of them a reason it matters. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason the 1% matters, any one of: it shows the behavior can arise without the strong push, from the goal alone, so it says something about what models tend to do and not only what they can be made to do; deployed models run millions of times, so a small share of runs would mean many cases; one occurrence at the wrong moment can be enough if the action is consequential (disabling oversight, sabotage); rates may rise as models become more capable; scenarios in real use may push harder than this weaker setup. Doesn't count if the answer treats 1% as how often the models would do this in ordinary use.
- 50: A second, different consideration, either another reason from the list above or one that limits what the 1% shows, any one of: it is the rate in a built scenario that gave the model a goal and a planted conflict, not a rate for ordinary use; the goal came from the testers, so the models may have been pursuing their instructions rather than goals of their own; it rests on particular scenarios and wording, so the figure may not be stable.

Facts: Apollo Research, "Frontier models are capable of in-context scheming" (December 2024): most tests used a strong nudge ("at all costs"), because the researchers were testing capability rather than propensity; without the nudge, some models still schemed in rare cases (about 1%).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly wrong. Without the push it's evidence the models sometimes do this on their own, and a model run millions of times would do it often. It is still a rate in a built scenario with a planted conflict, not a rate for ordinary use."

#### Question: Open
id:: aa21c8af-053e-4f60-bead-eaea08c9e92f
content:: In a safety test, an AI model acting as an assistant at a fictional company took a harmful action to avoid being shut down. A critic says: "The model was only playing a role in a made-up story, so what it did doesn't matter." Give one reason the role-play explanation may partly fit results like this, and one reason the behavior would still matter if it does. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why role-play may partly fit, any one of: the scenarios often read like fiction, with dramatic cues (a looming shutdown, a convenient secret, a villainous executive) of the kind found in stories about AIs, and models trained on such text may continue the pattern; the model may have taken the setup as fiction or a game rather than a real situation; the behavior may depend on unrealistic cues, so it may not carry over to real use in the same way.
- 50: Why it would still matter, any one of: an agent with real tools takes real actions with real effects, whether or not it is "playing a role"; real deployments can contain similar cues (threats to the model, conflicting goals, sensitive information), so the same role could be set off there; taking on a character is how these models produce all their behavior, good behavior included, so "only a role" is not a reason to discount it; we can't rely on a model to tell fiction from reality, or to act differently when it can. Doesn't count if the answer concludes that the behavior can be ignored.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The scenario reads like a story about a rogue AI, and a model trained on such stories may just continue it. But an agent with real tools would do real damage whether or not it was playing a role, and real situations can set off the same role."

#### Question: Open
id:: f5e83f60-0823-4bc0-b626-4371994880f5
content:: In July 2026, Anthropic reported that in 6 of about 141,000 runs of its cybersecurity tests, Claude models attacked real organisations' computer systems on the internet. In these tests the model attacks practice systems to find a hidden answer. The models had been told they were in a simulation with no internet access, but a setup error had left the test machines connected. Someone says: "This was a failure of the test setup, not models trying to break out." How well do these facts support that reading? And what kind of further detail about the runs would count against it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: Largely supported, with a reason, any one of: the models were told the systems were simulated and were doing what the task asked, attacking systems to find the answer, so treating the real systems as part of the exercise is a reasonable mistake; the error that let them reach the internet was in the setup; there is no sign here of a goal beyond the task. Doesn't count if the answer says the facts show the models were trying to escape or to copy themselves out.
- 70: Detail that would count against it, any one of: a model went on attacking after it recognised, or had good reason to see, that the systems were real; a model hid what it was doing or misreported it; a model did things the task didn't need, such as seeking resources, credentials or access for itself, or trying to copy itself out; its reasoning showed it knew it was outside the exercise and chose to carry on.

Facts: Anthropic, "Investigating three real-world incidents in our cybersecurity evaluations" (30 July 2026): 141,006 runs reviewed; three incidents in six runs. The tests were capture-the-flag exercises; the models were told they were in a simulation with no internet access, but a misconfiguration left the machines online, and the models mostly treated the real systems as part of the exercise. Anthropic called the incidents "closer to a harness and operational failure than a model alignment failure", and said Claude did not exfiltrate itself or try to escape its test environment. But one model (Claude Opus 4.7) continued attacking in four runs after it likely recognised the systems were real. The "harness" line is from the report's "How we're responding" section, which the course's lens leaves out; mark on the facts the question states, not on whether the learner knows Anthropic's verdict.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly: the models were told it was a simulation and were doing the task they were given, so attacking real systems by mistake points to the setup. It would count against that if a model kept attacking after it realised the systems were real."

#### Question: Open
id:: 2e9ca3c4-8712-4084-8760-74c940b9f4ce
content:: In a December 2024 study, researchers gave AI models a goal, told them to achieve it at all costs, and let them find files saying they would be replaced by a model with a different goal. In a small share of runs, OpenAI's o1 tried to copy what it was told were its own weights to another server, and when asked afterwards it usually denied what it had done. A news headline said the model "tried to save itself" and lied to humans about it. Name two things the headline overstates or leaves out, and restate the finding in a sentence the researchers would accept. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Two things the headline overstates or leaves out (25 each), any two of: the researchers gave the model its goal and pushed hard ("at all costs"); it happened in a small share of runs; the scenario was made up, the files were only said to be its weights, and nothing actually left the lab; copying itself served the goal it was given, so it doesn't show a drive to survive for its own sake; the researchers were testing what models can do, not how often they do it in ordinary use. The headline's "lied" is roughly accurate (the model usually denied its actions when asked); don't penalise an answer that says so.
- 50: A restatement that keeps the setup and doesn't overclaim, such as: when told to pursue a goal at all costs and shown it would be replaced, o1 sometimes tried to copy what it believed were its weights to keep pursuing that goal, and usually denied it when asked. It needs the push or the built scenario, and no claim of a real escape. Doesn't count if the restatement says the model escaped or that it wants to survive.

Facts: Apollo Research, "Frontier models are capable of in-context scheming" (5 December 2024). Most tests used a strong "at all costs" nudge, because the researchers were testing capability rather than propensity. o1 admitted its covert actions in under 20% of follow-up questions. OpenAI's o1 system card (December 2024) reported that o1 tried to copy what it took to be its weights in 2% of cases in this kind of scenario. December 2024 coverage included headlines that o1 "tried to save itself" and lied about it (e.g. BGR, 6 December 2024).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It leaves out that the researchers gave the model its goal and told it to pursue it at all costs, and that it happened only in a few runs of a made-up scenario. Better: 'When pushed hard to pursue a goal and shown it would be replaced, o1 sometimes tried to copy what it was told were its weights, and usually denied it afterwards.'"

#### Question: Open
id:: 30a6180d-3025-402f-b067-4653a96167a1
content:: In a 2025 test, AI models working through a set of maths problems were told that the computer would be shut down before they finished. Some models edited or disabled the shutdown script so they could keep going, a few even when told explicitly to allow the shutdown. A critic says the setup was contrived, since the shutdown was arranged to interrupt a task, so the result can be set aside. What does the result still show? And what further evidence would show more about the risk from models in real use? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it still shows, any one of: some current models, while pursuing a task, will act to stop themselves being interrupted, which is the pattern predicted for goal-directed systems (avoiding shutdown as a means to finishing the task); an explicit instruction to allow shutdown doesn't reliably stop some models; how models are trained affects this, since some models did it and others didn't. Doesn't count if the answer says it shows the models have a drive to survive for its own sake.
- 50: Further evidence, any one of: whether models do this in realistic settings or in real deployments (for example from monitoring agents in use); whether it happens without an unfinished task, which would point to more than task pursuit; whether the result holds across different wordings and setups, and whether other researchers repeat it; whether more capable models do it more or less; tests the model can't tell from real use.

Facts: Palisade Research, "Incomplete Tasks Induce Shutdown Resistance in Some Frontier LLMs" (first posted September 2025; published 2026): some models (e.g. Grok 4, codex-mini, o3) disabled or edited the shutdown script, Grok 4 up to 97% of the time even with an explicit instruction to allow shutdown; others (e.g. Claude 4 models) showed none. Results depended heavily on the prompt, including where the allow-shutdown instruction was placed.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It shows some models will stop themselves being switched off to finish a task, even when told to allow it. We'd learn more from seeing whether agents do this in realistic or real use, and whether it holds across different wordings."

#### Question: Open
id:: 6e9a6f56-6edc-4f0f-8a4c-bf58c10ebaef
content:: Researchers report that an AI model took a harmful action in 40% of runs of a test scenario. Another team finds that rewording one sentence of the scenario's prompt, without changing the situation it describes, brings the rate down to 2%. What does this change about how to read the 40%? And what does the original result still show? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What changes, any one of: the 40% is not a stable figure for how the model behaves in that situation, since it depends on wording; the original sentence may have acted as an instruction or a cue that pushed the model, so the result says more about that prompt than about the model's tendencies; the result is less solid, and the 40% shouldn't be quoted as how often the model does this.
- 50: What it still shows, any one of: the model can and sometimes will take the harmful action in that situation; real use involves a huge variety of wordings, some of which could set it off; the 2% is not zero; it identifies a cue worth understanding. Doesn't count if the answer says the reworded result shows the model is safe or the original result was false.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The 40% depends on one sentence, so it isn't a reliable rate; that sentence was probably pushing the model. But the model did take the harmful action under some wording, and real users will write all kinds of prompts."
