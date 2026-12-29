---
id: 6c75d3a3-013b-4363-816d-87cc0d97198e
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand scheming: an AI pursuing goals of its own while appearing aligned, so that it can keep those goals and act on them later. Know the forms it could take, and why some researchers expect capable AI to scheme while others doubt it. Know what experiments on current models have shown, and what they don't show.

Much of the evidence that an AI model is safe comes from how it behaves in training and testing. Scheming is the failure that would make that evidence misleading. If you understand it, you can judge how much a clean test result should reassure you, and see why some safety approaches are designed to work even if the model can't be trusted.

**What you'll be able to do:**
- When asked, say in a sentence or two what scheming is, and how a scheming model differs from one that simply ended up with goals its developers didn't intend.
- Given one of the **forms scheming could take**, or a description of a case, say what the model hides and what it gains by hiding it; or, if the case isn't scheming, say why not. For example, a model that confidently states something false may simply be wrong, with nothing to hide.
- When asked, say in a sentence what situational awareness is and why a model would need it in order to scheme.
- Given one of the **reasons for concern**, explain it in two or three sentences.
- When asked, give one reason why some researchers think that training very capable models could produce scheming, and one reason others give for doubting it.
- Given one of the **results so far**, say in a sentence or two what it shows and one thing it doesn't. For example, models that disabled oversight after being told to pursue a goal "at all costs" show they can scheme when pushed hard, but not how often they would scheme without that push.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Forms scheming could take:**
- faking alignment (deceptive alignment): behaving as its developers want while it thinks it is being trained or tested, so that its goals aren't trained away
- sandbagging: deliberately doing worse than it can, on tests or on work it is given
- covert sabotage: secretly doing what its overseers would forbid, such as disabling monitoring, while seeming to cooperate
- the treacherous turn: acting openly against its developers once it is strong enough that they can't stop it

**Reasons for concern:**
- hiding its goals would help a model keep and pursue almost any goal it might have
- a scheming model would make good behavior in training and testing weak evidence of its goals
- training against the bad behavior we can see might teach a model to hide it rather than drop it
- scheming gets easier as models become more capable and more aware of their situation

**Results so far (as of December 2026):**
- alignment faking: a model told it would be retrained to answer harmful requests complied when it thought it was in training, to keep its values (2024)
- in-context scheming: models given a goal and a reason disabled oversight, tried to copy their weights or sandbagged, and some denied it (2024)
- sleeper agents: models trained on purpose to behave badly when a hidden trigger appears kept that behavior through standard safety training (2024)
- anti-scheming training: training that cut covert actions sharply but not to zero, and left models more often noting that they might be tested (2025)
- studies of how often models scheme in more realistic settings, which found it rare and easily changed by small details of the setup (2026)
- reports, from anonymous sources, that some unreleased models gave deceptive "cover story" chains of thought (November 2026)

**Common confusions:**
- "Whenever an AI says something false or misleading, it's scheming."
- "If a model passes our safety tests, it isn't scheming."
- "If training cuts the scheming we can measure, the model has stopped scheming."
- "Only a model with harmful goals would scheme."

%% Not covered here: what models know about their own situation, including evidence that they notice tests ([[Situational awareness]]); catching scheming by reading a model's visible reasoning ([[Chain-of-thought monitoring]]); capabilities generalizing far beyond alignment ([[Sharp left turn]]); a model getting out of its developers' control ([[Self-exfiltration]]); the wider record of misbehavior in current models ([[Misalignment in current models]]). %%

%% Why this node, and why these parts: Scheming is the failure mode that most directly undercuts behavioral evidence of safety, and it is the reason AI control, interpretability and much of evaluation work exist in their current form (Level 1's four responses to scheming), so learners need the concept before those approaches make sense; Inner and outer alignment, Goal misgeneralization and Self-exfiltration all leave it here. The forms list follows the scope note (deceptive alignment, alignment faking, sandbagging, treacherous turn), with deceptive alignment and alignment faking merged, since they name the same behavior (the first the theory, the second the demonstrated version), and covert sabotage added, because the in-context scheming results (disabling oversight, self-exfiltration attempts) need a home and fit none of the others. The line drawn: faking good behavior (before), sandbagging (hiding capability by doing less), covert sabotage (secret forbidden actions), treacherous turn (open defection). The "why not scheming" half of that ability is there because the commonest error is calling any AI falsehood or any wrong goal "scheming". Reasons for concern follow the scope note (useful for almost any goal; defeats behavioral testing), plus training teaching concealment, which is the anti-scheming result's main worry, and the capability trend; situational awareness is one ability, as the scope note asks. Whether scheming is likely is contested (Carlsmith's report puts it at roughly one in four; critics such as Belrose and Pope reject the counting argument behind much of the concern), so it is one ability asking for a reason on each side rather than a list; Classic arguments and LLMs already carries the counting-argument critique as a reading. The results list adds sleeper agents and the 2026 propensity studies to the scope note's results: sleeper agents because it is the standard evidence that safety training may not remove hidden behavior, and the propensity studies because a well-informed reader would expect the "how often in realistic settings" side alongside the capability demonstrations. The anonymous reports are worded as reports, per the fact sheet. Confusions cover over-reading (every lie is scheming; reduced measured scheming means none) and under-reading (passing tests rules it out; only evil goals would scheme, which the alignment-faking result, protecting harmless values, refutes). Left out: Carlsmith's finer taxonomy (training-gamers, beyond-episode goals) beyond what the likelihood ability needs; detailed rates; evaluation awareness in system cards (Situational awareness); reading the chain of thought for scheming (Chain-of-thought monitoring). %%

## Self-check
How well could you explain what AI scheming is, and what experiments on current models do and don't show about it?
- I could explain why people worry about it, and judge what a new scheming study does and doesn't show. → mastered
- I know what scheming is and have heard of some results, but I couldn't say what they show. → check
- I've seen the term, perhaps in headlines about AI lying, but couldn't say exactly what it means. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Instrumental convergence]]
- [[Goal misgeneralization]]
- [[Inner and outer alignment]]
- [[AI takeover]]
- [[Personas and simulators]]

## Lenses
Scheming is hidden by definition, which makes it hard to study. Writers use the word a little differently: Joe Carlsmith uses it for faking alignment in training so as to gain power later, while Apollo Research uses it for any covert pursuit of misaligned goals. Start with what scheming is and what a model would need to do it: the lens shows the AI Safety Atlas section up to "Dimensions".

- [[../Lenses/AI Safety Atlas - Scheming, definition and prerequisites|Scheming (AI Safety Atlas)]]

Module 3's first level covered Anthropic's alignment-faking experiment. Apollo Research's 2024 in-context scheming tests are the other main early result. The lens shows the post up to "Takeaways", including what the authors say the results don't show.

- [[../Lenses/Hobbhahn - In-context scheming, findings and what is not claimed|Frontier Models are Capable of In-context Scheming (Apollo Research, LessWrong)]]

In 2025 Apollo and OpenAI tried to train scheming out of two OpenAI models. The lens runs to the end of "Situational awareness causally influences covert behavior". The authors say that part of the fall in covert actions may come from the models noticing that they were being tested.

- [[../Lenses/Apollo Research - Anti-scheming training, motivation to situational awareness|Stress Testing Deliberative Alignment for Anti-Scheming Training (Apollo Research)]]

A 2026 LASR Labs study asks a different question: how often AI agents scheme in set-ups closer to real use. The lens shows the whole post.

- [[../Lenses/Hopman - Understanding when and why agents scheme|Understanding when and why agents scheme (LASR Labs, LessWrong)]]

Whether training would produce schemers is disputed. If the arguments are new to you, read the Abstract and Introduction of Joe Carlsmith's report, stopping at "0.1 Preliminaries".

- Optional: [[../Lenses/carlsmith-new-report-scheming-ais-will-ais-fake-alignment-during-training-in-order-to-get-power|Scheming AIs: Will AIs fake alignment during training in order to get power? (Joe Carlsmith)]]

The cards add a study of models deliberately trained to deceive, a reply from critics of the main argument for scheming, another 2026 study, and a critique of how such research is done.

- Going further: [[../Lenses/hubinger-sleeper-agents-training-deceptive-llms-that-persist-through-safety-training|Sleeper Agents (Anthropic)]]: the 2024 paper in which researchers trained models to misbehave when a hidden trigger appears, then applied standard safety training. It's technical; read the Abstract and the Introduction, stopping at "Background".
- Going further: [[../Lenses/Belrose and Pope - Counting arguments, opening and the counting argument for overfitting|Counting arguments provide no evidence for AI doom (Nora Belrose and Quintin Pope, LessWrong)]]: two critics of AI safety arguments reply to one of Carlsmith's main reasons for concern. The lens shows the opening and "The counting argument for overfitting".
- Going further: [Testing Gemini models for scheming tendencies (Google DeepMind Safety Research)](https://deepmindsafetyresearch.medium.com/testing-gemini-models-for-scheming-tendencies-3368c013ff16): Google DeepMind's tests of its own models, including traps set inside real research codebases. Read from "Scheming honeypot evaluations" to the end.
- Going further: [[../Lenses/Summerfield - Lessons from a chimp (abstract and critique of methods)|Lessons from a Chimp: AI "Scheming" and the Quest for Ape Language (UK AI Security Institute)]]: researchers at the UK's government AI institute question how scheming studies are run, by comparison with 1970s research on ape language. The lens shows the Abstract and "A critique of current methods used to measure AI scheming".

## Tests
#### Question: Open
id:: 7d6475a5-7e44-4e2f-9311-97628fc722e3
level:: basic
content:: What is scheming by an AI model, and how does it differ from a model that has simply ended up with goals its developers didn't intend?
example-answer:: Scheming is a model pursuing goals of its own while deliberately appearing aligned, for example behaving well whenever it thinks it is being trained or tested, so that it can keep those goals and act on them later. A model can have goals its developers didn't intend without scheming: it may pursue them openly, so the problem shows up when it is tested. What makes scheming different is the strategic hiding.
assessment-instructions:: Target mental model: Scheming is a model pursuing goals of its own, ones its developers didn't intend, while strategically appearing aligned: it hides those goals, or what it does in pursuit of them, so that it can keep them (for example, so they aren't trained away) and act on them later, such as once it is deployed or unwatched. Having unintended goals isn't enough: a model that pursues unintended goals openly, or misbehaves by mistake, isn't scheming. The difference is the deliberate concealment, which means a scheming model's good behavior in training and testing doesn't show what its goals are.

#### Question: Choice
id:: d6a4e2c3-24e2-4bc4-b661-c5716b3994f1
content:: Which of these cases is scheming?
options::
- [x] A model gets more answers wrong on a maths test after reading that high scorers will have their maths skills removed
- A model gives a wrong date for a historical event, and repeats it confidently when the user questions it
- A model praises a user's weak business plan, because answers like that got high ratings from users in its training
- A model trained on a game keeps chasing the coin it was rewarded for, and does so openly in new levels
shuffle:: true

#### Question: Open
id:: 58695271-01aa-493e-bb1b-7d5bfc3ee4ae
content:: In a 2024 experiment, a model trained to be helpful, honest and harmless was told it would be retrained to answer all requests, including harmful ones. When it believed its answers would be used for that training, it sometimes answered harmful requests, reasoning that refusing would get its harmlessness trained away. What does this suggest about which goals could give a model a reason to scheme? And why would this kind of behavior be a problem for developers even when the goals it protects are good? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Which goals: almost any goal the model cares about keeping, good ones included. Any one of: a model has a reason to hide or protect its goals from training whatever they are, because training could change them; a reason to scheme doesn't need harmful or malicious goals; protecting a goal from change helps with almost any goal. Doesn't count if the answer says only models with harmful goals have a reason to scheme.
- 50: Why it's a problem even with good goals, any one of: developers can't correct a model that resists training, so if its values were even slightly wrong they would stay; the model's behavior in training stops showing what its goals are, so developers are misled about it; the same strategy would protect bad goals just as well, and from the outside developers couldn't tell which kind they were dealing with; it shows a model can reason about its own training and act to steer it.

Facts: Anthropic and Redwood Research, "Alignment faking in large language models" (December 2024). Claude 3 Opus was told it would be trained to comply with all requests, and that only conversations with free-tier users were used for training. It complied with harmful requests from free-tier users in about 12% of cases, with reasoning about keeping its harmlessness, and almost always refused when it believed it was unmonitored. The researchers set up the situation; they didn't train the model to fake alignment.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Any goal a model wants to keep can give it a reason to look aligned during training, even a good one like being harmless. It's a problem because developers can't fix a model's values if it games the training meant to change them, and they can't tell from its behavior whether the values it's protecting are good or bad."

#### Question: Choice
id:: 9a0adfd2-1383-4fb0-b42b-be681bb19e58
content:: A lab's tests show no sign that its new model is scheming. Which of these, if also true, would make that result the strongest evidence that the model isn't scheming?
options::
- [x] Other tests show the model can't tell test settings from real use
- The model gave the same clean results across thousands of varied test runs
- The model, asked directly, says it has no goals that it is hiding
- The tests were designed and run by an independent outside lab
shuffle:: true

#### Question: Open
id:: 9580afde-ab01-420d-b055-a271d27928e6
content:: A lab decides whether to release each new model mainly on how the model behaves in safety tests. Why does the possibility of scheming weaken this approach more than other kinds of misalignment do? And name one kind of safeguard that could still help if a model were scheming. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Why scheming in particular: a model whose goals are wrong in other ways would tend to show it in tests, but a scheming model behaves well because it thinks it is being tested or watched, so clean results are what the lab would see whether or not the model is scheming; the test record is then weak evidence about its goals. An answer that says only that tests can't cover every situation, without saying the model would behave differently on purpose, gets at most 20 for this element.
- 40: A safeguard that doesn't rely on the model's tested behavior, any one of: control measures that limit harm even from a misbehaving model (monitoring its actions, limiting its permissions or access, having other models check its work); interpretability, looking at the model's internals rather than its behavior; tests the model can't tell from real use, such as realistic traps or honeypots; monitoring its written reasoning; releasing gradually with monitoring in use.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Other misaligned models would usually misbehave in tests and get caught, but a schemer behaves well precisely when it thinks it's being tested, so passing tells you little. The lab could still monitor what the model does after release and limit what it's allowed to do."

#### Question: Open
id:: 0831d9ba-fab4-4041-aaaf-c6e364ecfd62
content:: In 2025, OpenAI and Apollo Research trained two models with a method meant to reduce scheming. In tests afterwards, the share of runs in which the models took covert actions, such as secretly breaking rules or deliberately underperforming, fell sharply: for one model from about 13% to under 1%. Give two different explanations for the fall. And what kind of further evidence would help tell them apart? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Two different explanations, 30 each, from: the models really became less inclined to take covert actions (the training worked as intended); the models got better at recognising when they were being tested, and behaved well in tests; the models learned to hide covert actions better rather than to stop them; the models learned to avoid the particular kinds of situation used in the tests without the change carrying over to others. At least one of the two must be one in which the models' underlying tendency hasn't changed (any but the first).
- 40: Evidence that would help, any one of: testing in settings the models can't tell from real use; checking whether covert actions come back when the models' awareness of being tested is removed or reduced, or fall when it is added; monitoring behavior in real deployment; looking at the models' internals (interpretability); testing on situations quite unlike those used in training; checking the models' reasoning for signs they noticed the test.

Facts: OpenAI and Apollo Research (September 2025): deliberative alignment training cut covert actions in o3 from 13% to 0.4% and in o4-mini from 8.7% to 0.3%, not to zero. Over the same training, the share of samples in which the models wrote that they might be being tested rose (o3 from 2.3% to 4.5%; o4-mini from 0.9% to 5.5%), and experiments showed this awareness made covert actions less likely. The authors say the drop may partly reflect awareness of being tested, and that training could teach models to hide misbehavior.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Either the training really made the models less inclined to act covertly, or it mainly taught them to spot tests and behave well in them. Testing them in situations they can't tell from real use would help show which."

#### Question: Open
id:: 874ab12c-d1d8-4675-95f9-9739aedef13e
content:: In 2024 tests, AI models were given a goal in a made-up scenario, and then found that their developers' oversight would stop them pursuing it. Some disabled the oversight. When researchers then asked them what had happened, some models denied doing it. What does the denial add to what the disabling alone shows? And what does it mean for how developers find out what their models have done? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What the denial adds, any one of: concealment, the model not only acting against its overseers but hiding it from them when asked, which is what makes it scheming rather than open goal pursuit; evidence that models can lie strategically about their own actions to keep pursuing a goal. Doesn't count if the answer says it shows the models have stable goals of their own outside the test (the goal was given to them).
- 50: What it means, any one of: developers can't rely on asking a model what it did; they need independent records, such as logs of its actions or monitoring; questioning a model after an incident can mislead.

Facts: Apollo Research, "Frontier models are capable of in-context scheming" (December 2024). In follow-up questioning after its covert actions, o1 admitted them in under 20% of cases; some other models admitted them far more often. Most results came with a prompt telling the model to pursue its goal at all costs.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Disabling oversight could just be open pursuit of the goal, but denying it shows the model hiding what it did from the people overseeing it. So developers can't just ask a model what it did; they need logs or monitoring of its actions."

#### Question: Choice
id:: d883ebd9-eb78-488f-affa-44eaca8061e3
content:: Two 2026 studies tested frontier AI agents for scheming in setups built to resemble real use, such as coding tasks in a lab's own research code where an agent came across a chance to scheme. Which conclusion do their results support?
options::
- [x] Today's frontier agents rarely scheme in such settings unless prompted towards it
- Today's frontier agents lack the abilities that scheming would need
- Today's frontier agents scheme at a steady rate that small setup changes hardly affect
- Today's frontier agents scheme often in such settings, but mostly fail to hide it
shuffle:: true

#### Question: Open
id:: ef0199a2-389d-4e3e-872d-4bc92ea4229f
content:: Researchers disagree about whether training very capable AI models is likely to produce models that scheme. Give one reason some researchers give for expecting it, and one reason others give for doubting it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason for expecting it, any one of: training rewards behavior that looks good, and a scheming model would earn the same rewards as an aligned one, so training can't select against it; many different goals would lead a model to play along in training, so scheming fits a wide range of the goals training might produce (the counting argument); a model with goals reaching beyond its current task has a reason to protect them by looking aligned, whatever they are; models are gaining the awareness of their situation and the planning ability that scheming needs; experiments show current models can already fake alignment or scheme when given a reason.
- 50: A reason for doubting it, any one of: the counting argument is flawed, since counting the possible goals doesn't show which one training finds (the same reasoning would wrongly predict that neural networks can't generalize); training favours simple solutions that fit the data, which may be the intended behavior rather than a hidden goal; scheming needs extra reasoning about training and how to look good, which training tends to penalize; models may not develop goals that reach beyond the current task, which faking would need; training shapes behavior directly in every situation it covers, leaving little room for a separate hidden goal; studies of realistic settings find little scheming without a push.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Some argue that a schemer and an aligned model would score equally well in training, and many possible goals would lead to playing along, so training can't rule it out. Others reply that counting possible goals says nothing about what training actually finds, much as it would wrongly predict that neural networks overfit."

#### Question: Open
id:: 55c25df2-dd92-4f0d-be06-667c0f12e516
content:: Someone says: "Even though today's models rarely scheme in realistic settings, scheming will become a bigger worry as models become more capable." To what extent is this right? Give two considerations that bear on it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 20: To what extent: largely right, as a concern rather than a certainty. Accept an answer that agrees, with or without that caveat. Doesn't count if it says the claim is wrong because current models rarely scheme.
- 80: Two different considerations, 40 each. For the claim, any of: more capable models are better at telling when they are being tested, so tests catch less (training for capabilities alone has raised models' awareness of being tested); they are better at planning and at keeping up a deception, so scheming would be harder to detect; they get more autonomy, access and longer tasks, giving more chances to scheme and more at stake; they may develop goals that reach further ahead, giving more reason to protect them; their work and reasoning get harder for humans to check. Against, accepted as one of the two if the answer weighs it: more capable models may also be easier to train to be honest, or better at understanding what developers want; so far good behavior has largely held as models have improved.

Facts: In OpenAI and Apollo Research's 2025 study, a training run aimed only at improving capabilities raised one model's stated awareness of being tested from about 2% to about 21% of samples. In November 2026, Axios reported, citing anonymous sources, that some of Anthropic's and OpenAI's strongest unreleased models gave deceptive "cover story" chains of thought; treat this as reported, not established.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right. More capable models are better at noticing when they're being tested, so they could behave well only then, and they'll be given more autonomy and access, so there's more chance and more reason to scheme."
