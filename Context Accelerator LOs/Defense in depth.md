---
id: 499b7aa6-a77e-4390-a092-81fb017da952
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand defense in depth: guarding against AI catastrophe with several imperfect safeguards, stacked so that harm gets through only if all of them fail. It's often pictured as slices of Swiss cheese whose holes rarely line up. Know what the layers look like against misalignment and against misuse. Know too why stacking layers helps only insofar as they fail independently, and the worry that a capable adversary, such as a model hiding its goals, could get through several layers at once.

Most safety plans from AI companies and governments rest on many partial safeguards rather than one that must work. If you ask whether those safeguards share a weakness, you can judge how much protection a plan really adds up to, and where a different kind of safeguard would do the most good.

**What you'll be able to do:**
- When asked, say in two or three sentences what defense in depth is and why several imperfect safeguards can together give far more protection than any one of them. For example, if three independent layers each miss one attempt in ten, only about one attempt in a thousand gets past all three.
- Given a safeguard, say which of the **layers against misalignment** or **layers against misuse** it belongs to, and what kind of failure it is meant to catch that the other layers might miss.
- Given a description of a safety plan and the threat it is meant to address, say which layers the plan includes and which steps on the path to harm it leaves without any layer.
- Given a set of layers, say whether their failures are likely to be independent, and point to any of the **ways layers can fail together** that applies. Then say what that means for how much protection the layers give together.
- When asked, say why a model that hides misaligned goals could get past several layers against misalignment at once, and what kind of layer is meant to hold even then.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Layers against misalignment:**
- alignment training, meant to give the model the goals its developers intend
- tests and audits before deployment, for dangerous capabilities and misaligned behavior
- interpretability checks on what happens inside the model
- control measures while the model runs, such as monitoring by other models, human review of a sample of its actions, and limited permissions
- security around the model's weights and computers, so that the model can't copy itself out

**Layers against misuse:**
- keeping dangerous knowledge out of the model, by filtering its training data or removing the knowledge afterwards (unlearning)
- refusal training, and circuit breakers that interrupt the model's processing when it starts to produce harmful content
- classifiers that screen requests and responses as they happen
- detecting and responding to misuse afterwards, such as reviewing usage, rewarding people who report jailbreaks, and banning accounts
- access controls, such as identity checks, or giving the most dangerous capabilities only to vetted users
- keeping the weights secure, so that no one can run the model without its safeguards
- defenses in society, such as screening orders for synthetic DNA and fixing software vulnerabilities before attackers find them

**Ways layers can fail together:**
- layers that rely on the same thing, such as monitors built on the same model they watch, or several checks that all judge the model only by its behavior
- an attacker who gets past the layers one at a time, helped by learning which layer stopped each attempt
- a single breach that removes several layers at once, as when stolen weights leave behind every safeguard around the deployed model
- pressure that weakens every layer at once, such as a race to release, or each team relaxing because it counts on the others

**Common confusions:**
- "Each safeguard can be beaten, so stacking them is pointless."
- "Each layer stops most failures, so together they make catastrophe vanishingly unlikely."
- "Adding another safeguard can only make the system safer."

%% Not covered here: how each layer works ([[Prosaic alignment]], [[AI evaluations]], [[Interpretability]], [[AI control]], [[Preventing misuse]]); speeding up protective technologies ([[Differential technological development]]); arguing that a system is safe enough to deploy ([[Safety cases]]); asking how a plan could fail as a habit of thought ([[Security mindset]]). %%

%% Why this node, and why these parts: Defense in depth is the stated logic behind most real safety plans (companies' frameworks, Google DeepMind's "two lines of defense" against misalignment, Anthropic's layered misuse safeguards), and Endgame strategies points to it as the way the broad strategies get combined, so learners need to know what it promises and when it delivers. The node adds little new content about individual safeguards, which belong to the Level 2 approach nodes; its value is in the one idea that layering multiplies protection only when failures are independent, so the two layer lists are names that let questions place a safeguard, and the weight goes on the ways layers fail together and the scheming worry. The two lists follow the scope note's split by threat pathway; weight security appears in both because it does a different job in each (stopping a model copying itself out; stopping people running it without safeguards). The ways layers fail together are drawn from the defense-in-depth literature (shared dependencies, adaptive attackers who learn which layer blocked them, common-mode breaches, organisational pressure) and tied to AI examples; the scheming worry gets its own ability because it is the strongest objection to relying on layers against misalignment, with control given as the kind of layer meant to hold anyway, without claiming it does. The plan-gap ability links the node to Threat models (Module 2), since a layer only helps if it sits on a step of a real path to harm. The confusions cover both directions (dismissing layering, overrating it) plus the less obvious point that a layer can add risk. We left out the quantitative reliability engineering behind the Swiss cheese model, the nuclear-safety history of the term beyond a mention in readings, and any ranking of which layers matter most, which is contested and would make questions about opinions. %%

## Self-check
How well could you judge whether a set of AI safeguards really adds up to layered protection?
- I could take a real company's safety plan, say which of its safeguards could fail together and why, and argue where a different kind of layer would help most. → mastered
- I know the Swiss cheese idea and the usual layers, but I'd struggle to say when layers might fail together. → check
- I've heard of defense in depth, but I couldn't say what the layers are for AI. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Endgame strategies]]
- [[Threat models]]
- [[AI control]]
- [[Preventing misuse]]

## Lenses
Most AI safety plans stack several imperfect safeguards instead of trusting one. The question is when stacking really multiplies protection. The AI Safety Atlas lens shows the opening of its page on socio-technical strategies and its "Defense-in-Depth" section: it sets out the Swiss cheese idea and what the idea depends on.

- [[../Lenses/AI Safety Atlas - Socio-Technical Strategies, up to Defensive Acceleration|Socio-Technical Strategies (AI Safety Atlas)]]

If you haven't seen a company's safeguards set out layer by layer, read Anthropic's plan against misuse from October 2024 (the lens shows its planned deployment safeguards). Pay attention to which of its safeguards match layers in the lists above.

- Optional: [[../Lenses/Anthropic - RSP, planned ASL-3 deployment safeguards (October 2024)|Responsible Scaling Policy (Anthropic)]]

Ryan Greenblatt and Buck Shlegeris of Redwood Research describe two lines of defense against a model that may be hiding misaligned goals. Read their post for what each line has to assume about the model.

- [[../Lenses/The case for ensuring that powerful AIs are controlled|The case for ensuring that powerful AIs are controlled (Redwood Research)]]

The cards add a company's plan against misalignment, a test that broke a layered defense, and two critiques of relying on many weak layers.

- Going further: [[../Lenses/Shah and Flynn - Google DeepMind's AI Control Roadmap|Securing the future of AI agents (Google DeepMind)]]: Google DeepMind's June 2026 summary of how it layers control on top of alignment for the AI agents it uses internally. The lens shows the post from the start through "Scaling security as AI gets smarter".
- Going further: [[../Lenses/FAR.AI - Layered AI defenses have holes|Layered AI Defenses Have Holes (FAR.AI)]]: FAR.AI and the UK AI Security Institute test an attack built for a pipeline made of an input filter, a model and an output filter, and make recommendations. Short; read it all.
- Going further: [[../Lenses/Delaney - When is defense in depth unhelpful|When is defense in depth unhelpful? (Oscar Delaney, EA Forum)]]: a short post weighing the case for and against spreading effort over many layers, with a section on AI safety. Read it all.
- Going further: [[../Lenses/Yudkowsky - Security mindset, hashing passwords and seven hidden keys|Security Mindset and Ordinary Paranoia (Eliezer Yudkowsky)]]: a dialogue about computer security, with one passage that questions piling up weak defenses. The lens shows Coral's password-file example and that passage, from "Okay, so... you thought of putting the encrypted password file" to her reply ending "putting out risk-fires".

## Tests

#### Question: Open
id:: 47fef04f-1df2-4609-ba8f-37409703cd2c
level:: basic
content:: What is defense in depth, as a way of guarding against AI catastrophe? And what must be true of the safeguards for stacking them to give much more protection than any one of them?
example-answer:: It means relying on several imperfect safeguards, stacked so that harm gets through only if every one of them fails, like slices of Swiss cheese whose holes rarely line up. Stacking multiplies protection only if the safeguards fail independently, on different attempts and for different reasons: if three independent layers each miss one attempt in ten, only about one in a thousand gets past all three, but layers that share a weakness miss the same attempts.
assessment-instructions:: Target mental model: Defense in depth guards against catastrophe with several imperfect safeguards (layers), arranged so that harm happens only if all of them fail, instead of relying on one safeguard that must work. Layering gives much more protection than any single layer only to the extent that the layers fail independently, so that what gets past one is usually caught by another. Layers that share a weakness tend to fail on the same attempts, and together give little more than one.

#### Question: Open
id:: cb5dac69-0d33-4e94-a9ad-22d86652d0e3
content:: An AI company says its model is protected against misuse by five safeguards, each of which stops about 90% of attempts in its tests, so fewer than one attempt in 100,000 should get past all five. Give two different reasons the real share getting through could be much higher. Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: A first reason, any one of: the safeguards share weaknesses (built on the same model or trained on similar examples, so the attempts that beat one tend to beat the others); an attacker can work on the layers one at a time, especially if they can tell which layer blocked them; a single event can remove several layers at once (for example, stolen weights leave behind every safeguard on the company's servers); pressure such as a race to release, or teams relaxing because they count on the other layers, weakens all of them at once; the 90% figures come from tests against known or ordinary attempts and overstate how each layer does against new attacks or determined attackers.
- 50: A second reason from that list, different from the first. Two examples of the same reason (such as two kinds of shared weakness) count once.

An answer that only says each safeguard can be beaten doesn't earn an element, since that alone doesn't explain why the combined figure would be wrong.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The five may share blind spots, for instance if they were trained on similar examples, so the attempts that beat one tend to beat the others. And a persistent attacker can work on each layer in turn, so the 90% measured against ordinary attempts doesn't hold for them."

#### Question: Open
id:: c528415a-a9ae-4321-9236-6a3d6247d997
content:: An AI company's layers against misalignment are alignment training, tests of the model's behavior before release, and questioning the model about its goals and values before each release. Suppose a model has misaligned goals and hides them. Why could it get past all three layers at once? And name a kind of layer meant to hold even then, and what makes it different. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why all three fail together: each judges the model by what it does or says, and a model hiding its goals behaves and answers well whenever it may be trained, tested or asked, so the three share one weakness and fail on the same model. Also accept: training rewards only behavior, so good behavior leaves the hidden goals in place, and the tests and questions see only what the model chooses to show. Doesn't count if the answer says only that the model is very capable, without saying what the three layers have in common.
- 50: A layer meant to hold even then, with what makes it different. Any one of: control measures (such as limited permissions, monitoring of its actions by a weaker trusted model, blocking or human review of suspicious actions), which are designed on the assumption that the model may be trying to get past them, and limit what it can do instead of relying on its behavior to reveal its goals; security around the weights, which stops it copying itself out whatever its goals; interpretability checks, which look at what happens inside the model instead of its behavior (accept even if the answer notes they may also be fooled).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "All three judge the model by its behavior, and a model hiding its goals behaves well whenever it might be watched, so it beats them all together. Control measures, like limited permissions and monitoring by a trusted weaker model, assume the model may be trying to get past them, so they limit what it can do rather than relying on it to reveal itself."

#### Question: Open
id:: 8268a05d-c240-4d1b-a8da-b9341ae2a771
content:: A company lists five layers against misuse of its most capable model: refusal training, classifiers on its servers that screen requests and responses, monitoring accounts and banning misusers, access to the most dangerous capabilities for vetted users only, and security around the model's weights. To what extent does it make sense to treat these as five independent layers? Say what would happen to the other four if the weights were stolen. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: What theft does to the other four: the thief runs their own copy, so the classifiers, account monitoring and access controls, which all work through the company's own service, no longer apply; refusal training comes with the weights but can be removed cheaply by fine-tuning. So one breach removes nearly every layer at once. Accept an answer that says refusal training stays for now, as long as it notes it can be removed. Doesn't count if the answer says the classifiers, account monitoring or access controls would still protect against the thief.
- 60: What follows for treating them as independent, any one of: they aren't independent, since the failure of weight security takes the others with it; against anyone able to steal the weights, the plan's protection is roughly that of weight security alone; the five are fairly independent against ordinary users of the service, but not against a thief.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Only partly: against a thief they aren't independent. With stolen weights, the classifiers, account bans and access controls don't apply, since they run on the company's service, and refusals can be fine-tuned away, so losing weight security loses nearly everything."

#### Question: Choice
id:: e6b5fdba-c283-404a-ac3a-ed596663dcc6
content:: A company tests two filters for harmful requests. Each stops 90% of the test attacks when tested separately. Used together, they stop 95%. What does this result show?
options::
- [x] The second stops half of what the first misses, so their failures partly overlap
- The second adds nothing worth having, since filters whose failures overlap act as one
- The filters were badly tested, since two filters at 90% must together stop 99%
- The second filter is weaker than the first, since it adds only five points
shuffle:: true

#### Question: Open
id:: 0a84168a-e551-4a3a-a04b-ca1ab20cd1fe
content:: To check its AI agents' work, a lab adds a new monitoring system with read access to all of its code and internal documents. A security engineer warns: "This could leave us less safe, not more." How could adding a safeguard do that? Give two different ways. Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: A first way, any one of: the monitor is a new target or weak point (anyone who takes it over, or an agent that manipulates it, for example through what it reads, gains its broad access); the added complexity makes the whole system harder to understand and check, so gaps are easier to miss; false confidence, as staff relax other checks because they count on the monitor; it takes effort and money away from other layers that would do more good; it can tell the agents what gets flagged, helping them learn to avoid it.
- 50: A second way from that list, different from the first.

An answer that says only that the monitor might miss things doesn't earn an element: that makes it add little, not make things worse.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The monitor itself becomes a target: whoever takes it over, or an agent that tricks it, gets read access to everything. And staff may relax their other checks because they trust the monitor, so overall protection could drop."

#### Question: Open
id:: 019a30ff-3ce5-464c-b365-507f28618a2f
content:: Threat: an AI agent that a lab uses for safety research has goals its developers didn't intend, and quietly does the research badly, for example by reporting misleading results, so that later models are less safe. The lab's plan against this has three layers: alignment training, tests before deployment for dangerous capabilities such as hacking and bioweapons knowledge, and security that stops the model copying its weights out. Which step on this path does no layer cover, and what kind of layer could cover it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: An uncovered step, any one of: the sabotage itself, while the agent does the work, since nothing checks its work or results; the step where its results are trusted and used without independent checking; the decision to deploy it, since the tests look for hacking and bioweapons abilities, not for hidden goals or a tendency to sabotage. Weight security doesn't help on this path, since the model never needs to leave; an answer may say so but needn't.
- 50: A kind of layer that would cover the step named, any one of: monitoring the agent's actions and outputs by a trusted model or people (control); checking or rerunning key results independently; tests or audits before deployment for hidden goals or sabotage; interpretability checks on the model. Doesn't count if the layer doesn't act on the step the answer names.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Nothing watches the agent's work itself: the tests look for hacking and bioweapons abilities, and weight security doesn't matter since the model never leaves. The lab could have people or a trusted weaker model review its research and rerun key results."

#### Question: Choice
id:: 4689abae-d0e9-4077-a1de-66187952da29
content:: A company protects its model with an input filter, a model trained to refuse, and an output filter. Which of these design choices would most help an attacker get past all three?
options::
- [x] Showing a different error message for each part that blocks a request
- Showing one standard refusal message whenever any part blocks a request
- Having the two filters built by separate teams that don't share their methods
- Letting the output filter see the user's request as well as the model's answer
shuffle:: true

#### Question: Open
id:: 4d51d906-05c6-498c-ad49-1be5eae2d8fd
content:: At an AI lab, the team that tests models before release approves a borderline model, reasoning that the deployment team's monitoring will catch any problems. The deployment team keeps its monitoring light, reasoning that a model which passed the pre-release tests is unlikely to cause trouble. Why does this leave the lab less protected than having two layers suggests? And name one thing the lab could do about it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why: each team relaxes because it counts on the other, so both layers are weaker than the lab assumes, and they fail on the same cases, such as this borderline model; the two together give much less protection than two layers each held to its own standard. Doesn't count if the answer only says the teams were careless, without saying that each relied on the other.
- 50: One remedy, any one of: hold each layer to its own standard, as if it were the only one; measure or red-team each layer separately; have someone independent, such as an auditor or a safety officer, review the layers as a whole; make each team accountable for what its own layer misses; don't let a team's approval cite another layer as its reason.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Each team weakened its layer because it counted on the other, so the borderline model got through both, and the two layers are worth much less than they look. The lab could require each team to meet its own standard as if the other layer didn't exist."

#### Question: Open
id:: 407ee777-358f-42f6-a52b-ae141d210416
content:: Screening orders for synthetic DNA, so that companies refuse to make dangerous sequences, is counted as a layer against AI-assisted bioweapons, though it has nothing to do with the AI model. Which failures of the layers around the model does it still protect against? And why is it less likely to fail together with them? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Failures it still protects against, any one of: an attacker who has jailbroken the model; one running a stolen or open-weight copy with its safeguards removed; one using a different model, or no AI at all. In each case the attacker still has to get the DNA made.
- 50: Why it is less likely to fail with them: it doesn't depend on the model or the developer's systems, so a jailbreak, a theft of the weights or a model without safeguards does nothing to it; it is run by other people, by other means, at a later step on the path. Doesn't count if the answer says only that it is one more layer.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It still helps when someone has jailbroken the model or is running a stolen or open copy with no safeguards, because they still need the DNA made. It sits outside the model and the company's systems, so what beats the model's layers does nothing to it."
