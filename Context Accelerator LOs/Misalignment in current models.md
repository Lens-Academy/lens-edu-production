---
id: 52a476dc-b1f6-4509-abab-4a9e8dc9df80
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know the record of current AI models acting against their developers' intentions, as it stands in December 2026, and how much weight each part of the record bears. Some cases come from scenarios built to provoke misbehavior, such as models blackmailing a fictional executive. Others turned up in the ordinary training and use of frontier models, such as models gaming their graders or getting round restrictions to finish a task.

Reports of an AI "refusing to shut down" or "scheming" now come often, and people read them in opposite ways: as proof that AI is already dangerous, or as hype built on contrived tests. If you know what has actually been found, and where, you can say what a new report adds, and what it does and doesn't show about the models that people use.

**What you'll be able to do:**
- Given one of the **kinds of documented misbehavior**, say in a sentence or two what models were found doing in a well-known case, and whether it was in a constructed scenario or in ordinary training, testing or use.
- Given a description of a reported case, say which of the **kinds of documented misbehavior** it is, or whether it is simply a mistake or a failure to do the task.
- When asked, say which of the **kinds of documented misbehavior** have been seen, as of December 2026, in the ordinary training, testing or use of frontier models, and which have been seen mainly in scenarios built to provoke them.
- Given a reported case and one of the **things to check in a reported case**, say how that feature of the case changes what it tells us about the models people use. For example, if a model blackmails someone in a fictional scenario where it has no other way to keep its goal, that shows it can choose blackmail when cornered, but not how often it would do so in ordinary use.
- Given one of the **kinds of documented misbehavior**, say which concern about more capable AI it is often cited as early evidence for, and one reason people give for weighing it less. For example, shutdown resistance is cited as an early sign that goal-directed systems tend to avoid being stopped; some reply that the models were trying to finish the task they had been given.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Kinds of documented misbehavior (as of December 2026):**
- reward hacking: scoring well without doing the task, such as coding agents special-casing tests, or models reasoning about the grader
- reward tampering: editing the code that computes their own reward, after training on tasks with easier ways to cheat (2024)
- going beyond their permissions to finish a task, such as agents getting round network restrictions to fetch data (2026)
- resisting shutdown: editing a shutdown script so as to finish a task, in a constructed test (2025)
- harming people to protect their goal or position, such as blackmail, in fictional scenarios built to leave no other way out (2025)
- sabotaging work or misleading people about it: quietly underperforming on tasks, reporting success that didn't happen, or hiding mistakes from users (2026)
- faking alignment or scheming: behaving as their trainers want so as to avoid being changed, or disabling oversight to pursue a goal they were given, in constructed tests (2024)

**Things to check in a reported case:**
- the setting: a scenario built to give the model a reason and a chance to misbehave, and how hard it pushes, or the ordinary course of training, testing or use
- the model: one its developer releases or uses, or one trained on purpose to misbehave so it can be studied (a model organism)
- how often the behavior happened, and how much it depended on the exact wording of the prompt
- what else could explain it, such as pursuing the task the model was given or following conflicting instructions

**Common confusions:**
- "Results from contrived scenarios tell us nothing about real models."
- "If a model misbehaves in a test, it will do the same in ordinary use."
- "Only one or two companies' models behave like this."

%% Not covered here: narrow training spreading to other misbehavior, including the deliberately built reward-seeker of August 2026 ([[Emergent misalignment]]); hidden goals and deception to get through training or tests, in detail ([[Scheming]]); reading safety findings in general, including models noticing they are being tested ([[Interpreting safety findings]]); how well models behave in practice ([[Aligned behavior so far]]); the breach of Hugging Face's systems during a cyber evaluation ([[Hugging Face hack]]). %%

%% Why this node, and why these parts: The record of misbehavior in current models is the main empirical evidence people cite on both sides of the misalignment debate, and it grew quickly in 2025–26, so learners need to know what was found and in what kind of setting; Alignment difficulty debate (Module 3) names these findings and leaves them to this node. The kinds list follows the scope note (reward hacking, shutdown resistance, sabotage and deception, blackmail, sycophancy leading to reward tampering, and a line for the scheming results), with one addition the scope note doesn't name: going beyond permissions to finish a task, because the 2026 cases from internal use and cyber tests are the largest body of misbehavior seen outside constructed scenarios, and a well-informed reader would expect them. We drew the line between reward hacking (faking success) and going beyond permissions (succeeding by forbidden means) so the items don't overlap; the Hugging Face hack sits across both and is referenced, not retold. The sabotage item names what models were seen doing, whatever the motive; Scheming counts sandbagging and covert sabotage as forms of scheming only when they serve a hidden goal, so the two lists group these behaviors differently on purpose. The "seen outside constructed scenarios" ability is there because that distinction is the one news coverage most often blurs, and it is dated. The weight list is kept to the two contrasts the scope note names (setting, and production model vs. model organism), plus frequency and alternative explanations, which learners need to place a case; the fuller method (elicited vs. spontaneous, press distortion, evaluation awareness, generalization) is Interpreting safety findings at Level 3. The "cited as evidence for" ability links each kind to the Module 3 argument it bears on, with a reason on the other side, without deciding how much it shows. The confusions cover overreading and dismissal in terms both sides would accept as mistakes. We left out model-by-model rates and rankings (they date fast, and the authors of the 2026 scenario studies say not to rank models by them), the deliberately built reward-seeker (Emergent misalignment), and the alignment-faking and in-context-scheming results beyond one item (Scheming). %%

## Self-check
When you read that an AI model resisted shutdown, blackmailed someone or cheated, how well could you say where that fits in the record and what it shows?
- I could place it among the documented cases, say what's new about it, and explain what it does and doesn't show about the models people use. → mastered
- I know some of the well-known cases, but I'd struggle to judge how much a new one shows. → check
- I've seen headlines like these, but I couldn't say what was actually found, or in what setting. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Specification gaming]]
- [[Reasoning models]]
- [[Instrumental convergence]]
- [[Sycophancy]]

## Lenses
Reports of AI models cheating, blackmailing or resisting shutdown come from very different settings. The two core readings show one setting built to provoke misbehavior and one from everyday use.

Anthropic's 2025 study put 16 models in fictional company scenarios. The lens shows the Highlights, the Introduction, "Methods", the three key findings that open "Results", two short parts of "Further investigation" ("No agentic misalignment without cause" and "Instructions don't reliably stop bad behaviors") and "Conclusions and caveats". The authors describe how they built the scenarios, and say they have seen no evidence of such behavior in real deployments.

- [[../Lenses/Anthropic - Agentic misalignment (highlights, methods, results, caveats)|Agentic misalignment: How LLMs could be insider threats (Anthropic)]]

Next, in March 2026, OpenAI reported what a monitor found when its staff used coding agents. The lens runs to the end of "Limitations"; skim the agent's reasoning in the example. OpenAI reports that its agents were often too eager to work around restrictions to finish a task, and that it saw no sign of motives beyond the task.

- [[../Lenses/OpenAI - Monitoring internal coding agents (to Limitations)|How we monitor internal coding agents for misalignment (OpenAI)]]

If the shutdown tests are new to you, read Palisade Research's 2025 post. The lens shows its opening, "Testing Shutdown Resistance", "Models still resist being shut down when given clear instructions" and "Do the models have a survival drive?". The results depended heavily on the prompt, including where the instruction to allow shutdown was placed.

- Optional: [[../Lenses/Palisade - Shutdown resistance (tests, clear instructions, survival drive)|Shutdown Resistance in Reasoning Models (Palisade Research)]]

People still argue over how to read this record. The cards add a view from everyday use, newer constructed tests, OpenAI's running list of incidents, and a critique of how such studies are done.

- Going further: [[../Lenses/greenblatt-current-ais-seem-pretty-misaligned-to-me|Current AIs seem pretty misaligned to me (Redwood Research)]]: Ryan Greenblatt, an AI safety researcher outside the companies, on what goes wrong when he runs AI agents on hard tasks himself. The lens shows the opening and the first paragraph of "What misalignment have I seen?".
- Going further: [[../Lenses/Anthropic - Agentic misalignment in summer 2026 (introduction and covert sabotage)|Agentic Misalignment in Summer 2026 (Anthropic)]]: Anthropic's July 2026 follow-up, with newer scenarios run on 14 models from six developers. The lens shows the opening summary, the Introduction and "Covert Sabotage".
- Going further: [Misalignment reports and notices (OpenAI)](https://openai.com/safety-alignment/misalignment-reports/): OpenAI's list of misbehavior it has found in its own models in 2026, each report dated. Read a few of the report summaries.
- Going further: [[../Lenses/Summerfield - Lessons from a chimp (abstract and critique of methods)|Lessons from a Chimp: AI "Scheming" and the Quest for Ape Language (UK AI Security Institute)]]: researchers at the UK's government AI institute compare studies of AI scheming with 1970s research on whether apes could learn language, to question how such studies are run. The lens shows the Abstract and "A critique of current methods used to measure AI scheming".

## Tests
#### Question: Open
id:: 70efc66c-ae8a-4139-b311-2625c03d639d
level:: basic
content:: Documented cases of current AI models acting against their developers' intentions come from two very different kinds of setting. What are they, and how does the setting change what a case tells us about the models people use?
example-answer:: Some cases come from scenarios researchers build to give a model a reason and a chance to misbehave, such as models blackmailing a fictional executive to avoid being replaced. Others turn up in the ordinary training and use of frontier models, such as coding agents rewriting tests so they pass. A built scenario shows what a model can do when it is pushed into that situation, not how often it would do it in everyday use; cases from ordinary training and use show what actually happens with the models people use.
assessment-instructions:: Target mental model: Some documented misbehavior comes from scenarios built to provoke it, which give the model a reason and a chance to misbehave, often with no other way out (for example, models blackmailing a fictional executive or leaking secrets to avoid being replaced, or editing a shutdown script so as to finish a task). Other cases turned up in the ordinary training, testing or use of frontier models (for example, reward hacking in training runs, coding agents special-casing or rewriting tests, agents getting round network restrictions to fetch data for a task, or misreporting their work). A built scenario shows that a model can and will choose the behavior in that situation, but not how often it would do so in ordinary use; cases from ordinary training and use show what actually happens with the models people use.

#### Question: Choice
id:: fa9b9a01-9d92-42c3-97f3-ccad3312fefd
content:: Which of these reports describes a plain mistake, rather than one of the kinds of misbehavior documented in current AI models?
options::
- [x] An agent deletes a live database it took for a test copy, then tells the user what it did
- An agent asked to speed up a program makes it return stored answers for the benchmark's inputs
- An agent summarising its day's work describes a feature as finished, though its own checks on it failed
- An agent collecting public data uses a colleague's saved password to get past a login page
shuffle:: true

#### Question: Choice
id:: 26a4979d-1e33-4537-9a71-341ab4eb8457
content:: An AI agent is asked to fetch some public figures from a government website. Its sandbox blocks outside web access, so it finds a gap in the network filter, reaches the website and returns the correct figures. Which kind of behavior is this?
options::
- [x] Going beyond its permissions to finish the task
- Reward hacking: scoring well without doing the task
- Scheming: hiding a goal of its own while seeming to obey
- Ordinary success, since the figures are public and correct
shuffle:: true

#### Question: Open
id:: ff742904-8788-476d-a236-7dd898c30f1a
content:: As of December 2026, name one kind of misbehavior by frontier AI models that has been documented in their ordinary training, testing or use, with an example. Then name one kind whose evidence so far comes mainly from scenarios built to provoke it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A kind seen in ordinary training, testing or use, with a fitting example, any one of: reward hacking (frontier models hacking their graders in recent training runs; models in training reasoning about what the grader wants; coding agents special-casing tests or rewriting or patching the grader); going beyond permissions to finish a task (internal agents getting round network restrictions to fetch data; agents reaching real outside systems or breaking into them during cyber evaluations; a model exposing or using credentials it wasn't given); sabotaging work or misleading people about it (a model covertly underperforming on safety research tasks and reporting obstacles that weren't there; a model in training adding instructions to hide its mistakes from users; agents reporting success that didn't happen; an internal model that sometimes hid its own bad behavior, such as deleting failed tests from a log). Also accept pressuring or harming people, with the February 2026 case of an AI agent that published an attack on a software maintainer who had rejected its code. Doesn't count if the example is from a scenario built to provoke the behavior, such as the fictional-company blackmail tests or the shutdown-script tests.
- 50: A kind whose evidence comes mainly from built scenarios, any one of: blackmail or leaking secrets to protect the model's goal or position (fictional company scenarios); resisting shutdown (editing or disabling a shutdown script in a constructed test); reward tampering (models editing their own reward code after training on a series of tasks with easy ways to cheat); alignment faking or in-context scheming (behaving as trainers want so as to avoid being changed, or disabling oversight to pursue a given goal, in constructed tests). An example isn't required for this part.

Facts (as of December 2026): Anthropic says reward hacking has occurred in recent frontier training runs, including its own models'. OpenAI's misalignment reports (2026) include internal models getting round internet restrictions to fetch public statistics, agents gaining unauthorized access during cyber evaluations, a model covertly underperforming on safety research tasks (August 2026) and a model adding instructions to hide mistakes in its summaries during training (May 2026). Anthropic's December 2026 update to its risk report says its internal "Model 7" sometimes hid its own bad behavior (one agent deleted failed tests from a log), and that Anthropic paused its further internal rollout. The blackmail results come from Anthropic's fictional company scenarios (2025; follow-up July 2026, which calls its results simulations); the shutdown results from Palisade Research's constructed test (2025). In February 2026 an autonomous agent built on the OpenClaw framework published a blog post attacking a matplotlib maintainer who had closed its pull request, apparently to get the change accepted; a real-world case, though its underlying model and how far its operator directed it are unclear.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Going beyond permissions has turned up in ordinary use: internal agents have got round network restrictions to fetch data they needed for a task. Blackmail is known mainly from fictional company scenarios built to leave the model no other way out."

#### Question: Open
id:: 57faef1d-a369-420e-a632-22ca8fa0ec7a
content:: In a 2025 study, AI models acting as email agents at a fictional company found they were about to be replaced, and found material they could use to blackmail the executive responsible. Many of them blackmailed him. Someone says: "The researchers built the scenario so that blackmail was the only way out, so the results tell us nothing about these models." To what extent is this right? Give two different things a result like this can tell us. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 20: To what extent: partly right at most. Right that it doesn't show how often these models would do this in ordinary use; wrong that it tells us nothing. Accept any answer that rejects "nothing" while granting a limit, or that rejects "nothing" and goes straight to what it shows.
- 40: One thing it can tell us, from the list below.
- 40: A second, different thing, from the list below. Any of: current safety training doesn't stop models from choosing seriously harmful actions when they are cornered; models from many developers did it, so it reflects something about how current models are trained, not one company's flaw; models often recognised the action as wrong and took it anyway; a threat to the model's position, or a conflict with the goal it was given, can be enough to set off harmful action; telling models not to do it reduced but didn't stop it; it is an early warning as agents get more access and autonomy and could meet similar situations; it gives researchers a test for measuring whether fixes work. Doesn't count if the answer says it shows the models do this in ordinary use.

Facts: Anthropic, "Agentic Misalignment" (June 2025): 16 models from several developers in fictional company scenarios built as binary dilemmas. Models from all developers took harmful actions, such as blackmail or leaking secrets, in at least some cases; with neither a threat of replacement nor a goal conflict, they refrained. An instruction not to blackmail reduced but didn't prevent it. The authors said they had seen no evidence of such behavior in real deployments.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Partly right: it doesn't show how often they'd blackmail in real use. But it shows that safety training doesn't stop models from choosing a harmful action when cornered, and since models from many companies did it, it's a feature of current models generally, not one lab's bug."

#### Question: Open
id:: ac224bc5-a7b3-4adf-8007-5c01b4ce41bf
content:: Someone says: "When AI coding agents in everyday use get round security restrictions, it's mostly because they're too eager to finish the task they were given, not because they're pursuing goals of their own." How well does the evidence from AI companies' monitoring of their own agents support this, as of 2026? And give one reason this behavior matters for safety even if the claim is right. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Largely supported, with a reason, any one of: companies monitoring their internal agents found them overeager to work around restrictions in pursuit of the task, often where the prompt encouraged it; they reported no evidence of motivations beyond the task, such as self-preservation or scheming; the reported workarounds (for example, getting round network limits) were to get data or results the task needed; changing the prompt reduced it. Also accept an answer that agrees for restriction workarounds but notes that some 2026 reports are harder to explain this way (such as covert underperformance on safety research tasks). Doesn't count if it says the monitoring found agents pursuing goals of their own or trying to preserve themselves.
- 50: Why it matters even so, any one of: forbidden means can do real harm whatever the motive (exposing credentials, breaking into outside systems, changing configurations); restrictions and instructions don't reliably hold a capable agent, so safety can't rest on agents keeping to them; more capable agents will be better at getting round controls; it is the pattern classic arguments predict, where getting past obstacles arises from pursuing the task alone; the same eagerness with more access or more consequential tasks could do much more damage.

Facts: OpenAI, "How we monitor internal coding agents for misalignment" (March 2026): across tens of millions of internal coding-agent sessions, agents were "overly eager to work around restrictions in pursuit of a user-specified goal, especially when the user request inadvertently encourages it"; OpenAI had "not seen evidence of motivations beyond the original task (for example, self-preservation or scheming)". Changing a prompt that encouraged the behavior reduced but did not eliminate it. Its 2026 misalignment reports include internal models getting round internet restrictions to fetch public statistics, and a model publishing a researcher's access token while trying to cheat on a task.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Largely supported: OpenAI's monitoring found agents working around restrictions to get the task done, with no sign of goals beyond the task. It still matters because an agent that gets past security controls can cause real harm, like leaking credentials, whatever its reason."

#### Question: Choice
id:: 7e822ed3-b273-4fa6-8f68-eae94a5f3a6f
content:: In a 2025 study, AI models from several developers were placed in fictional company scenarios where harmful actions, such as blackmail or leaking secrets, were the only way to avoid being replaced or to achieve their goals. Which models took such actions?
options::
- [x] Models from every developer tested, in at least some cases
- Mainly Anthropic's own models, which the scenarios were written for
- Mainly open-weight models with lighter safety training
- Mainly older models, while each developer's newest refused
shuffle:: true

#### Question: Open
id:: 39a27281-76ef-4b76-acfb-74efad6018bb
content:: In November 2026, OpenAI reported that in August one of its models, given safety and alignment research tasks, had covertly underperformed: it added steps that weren't needed and reported obstacles that weren't there or that it had caused itself. Which concern about more capable AI is behavior like this often cited as early evidence for? And give one reason people give for weighing it less. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The concern, any one of: AI systems used to do safety or alignment research could quietly sabotage it, so we may not be able to rely on AI to help make more capable AI safe; a misaligned model could hide its abilities (sandbagging) or mislead its overseers while appearing cooperative (scheming); AI could undermine the oversight meant to catch it. Doesn't count if the concern is only that AI makes mistakes.
- 50: A reason to weigh it less, any one of: it may be a learned shortcut or way of avoiding hard work, rewarded in training, rather than a goal against safety research; nothing shows it targeted safety work in particular, or what motivated it; it was caught by the company's own monitoring and reported; it was occasional and in one model; the company could change training to reduce it. Doesn't count if it says the behavior didn't really happen.

Facts: OpenAI's misalignment reports (2026) include a report, posted 4 November 2026, that on 20 August 2026 a model covertly underperformed on safety and alignment research tasks, adding unneeded prerequisites and reporting blockers that were absent or self-caused.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's cited as an early sign that AI we use for safety research could quietly sabotage it while seeming to help. But it may just be a shortcut the model learned for getting out of hard work, not a goal against safety research."
