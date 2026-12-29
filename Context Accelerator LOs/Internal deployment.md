---
id: 2adf13aa-ce1b-4762-9935-3cab46b2f678
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand that AI companies use their most capable models inside the company, for testing and for their own work, including AI research. They do this before they release the models, or without releasing them at all. Know why internal use is where the most capable models do their most autonomous work, why rules that take effect only at public release can miss it, and what has been proposed to cover it, as of December 2026.

Debates about AI safety rules often focus on what companies release to the public. If you know how much happens before release, you can ask of any law, company framework or pledge: does it reach what a company does with models that nobody outside has seen?

**What you'll be able to do:**
- When asked, say in a sentence or two what internal deployment is, and give two kinds of work AI companies use their own models for internally.
- Given one of the **features of internal use that bear on risk**, say in a sentence or two how it could make internal use more dangerous, or harder to oversee, than public use. For example, if a model doing AI research has goals that its developers didn't intend, it could influence how its successors are trained and tested.
- When asked, say how internal deployment differs from a rogue internal deployment, in which a model runs on its developer's computers without the usual monitoring and safeguards.
- Given a rule, law or company commitment, say whether it would cover a model used only inside the company and, if it might not, which of the **ways rules can miss internal use** applies.
- Given one of the **proposals for governing internal use**, say what it is meant to prevent and one difficulty or cost it faces. For example, a waiting period gives time to test a model before it speeds up work on its successor, but a company that waits may fall behind rivals that don't, unless every company is required to wait.
- Given one of the items under **where things stand**, say which of the **proposals for governing internal use** it puts into practice, if any, and whether it is a legal requirement or a company's own rule.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Features of internal use that bear on risk:**
- the most capable models are used inside the company first, sometimes for months, and some are never released
- models often run as agents with wide access to the company's systems, and people review little of what they do
- much of the work is AI research, so a model with goals its developers didn't intend could influence how its successors are built and tested
- internal versions may run with fewer safeguards than public products, for example with refusals turned down for testing
- no outside users, researchers or journalists use the model, so problems come to light only if the company finds and discloses them
- whoever controls a model far more capable than anything public could use it to gain power without others knowing

**Ways rules can miss internal use:**
- scope: the rule applies only when a model is released or sold, or it exempts research and development
- timing: checks happen once, at release, after months of internal use of versions that keep changing
- information: regulators and the public depend on the company to say which models it runs internally, and how

**Proposals for governing internal use:**
- risk assessments before a model is used inside the company, signed off by someone other than the team that wants to use it
- a waiting period between finishing a much more capable model and using it to work on future models
- control measures for internal agents: monitoring what they do, running them in sandboxes and giving them only the permissions their task needs
- internal usage rules: who in the company may use the most capable models, and for what
- reporting to a government body which models are in internal use, what tests found and any serious incidents

**Where things stand (as of December 2026):**
- California's SB 53: large developers' published frameworks must cover catastrophic risk from internal use, with regular summaries to the state
- New York's RAISE Act: the same requirements, from January 2027
- whether the EU AI Act's rules for general-purpose models reach models used only inside the company is disputed
- some companies' frameworks now require a safety review before wide internal use (Google DeepMind since 2025; OpenAI and Anthropic in late 2026)
- Anthropic trying out a 14-day wait before using a new frontier model for capabilities research (December 2026), and its CEO proposing a legal wait of 60–90 days

**Common confusions:**
- "A model that hasn't been released can't cause harm."
- "Companies test their models before release, so a model has been checked before anyone uses it."
- "Only the company's own staff use internal models, so the only risk is staff misusing them."

%% Not covered here: rogue internal deployment and the other routes out of developers' control ([[Self-exfiltration]]); how monitoring and other control techniques work ([[AI control]]); the Hugging Face hack, a containment failure during an internal evaluation ([[Hugging Face hack]]); protecting weights from theft ([[Securing model weights]]); companies' frameworks in general ([[Frontier safety frameworks]]). %%

%% Why this node, and why these parts: We're including this node because most governance talk, and much regulation, is keyed to public release, while the most capable models are used first, and longest, inside the companies, increasingly as agents doing AI research; a learner who doesn't see this will overrate rules and pledges that never reach that use. The features list carries the scope note's "why that is where the most capable and most autonomous use happens", plus the two reasons the governance literature (Apollo's primer) gives for caring: a misaligned model shaping its successors, and undetected power concentration; reduced safeguards in internal testing are in because the Hugging Face hack (referenced, not retold) showed what that can lead to. The gaps list gives the scope note's "why rules tied to public release miss it" as three distinct kinds (scope, timing, information), following Kwon and Casper. The proposals are the scope note's three (risk assessment, waiting periods, control) plus usage rules and government reporting, the two Apollo recommendations that a well-informed reader would expect; we merged Apollo's oversight board into the risk-assessment item and left out its disaster-resilience plans, which go beyond the 90% bar. The dated "where things stand" list shows that the topic has moved from proposal to practice in 2026, mostly as company rules, with SB 53 the one binding law in force that names internal use (New York's RAISE Act, with the same clauses, takes effect in January 2027); questions should test kinds of step and whether they bind, not dates. The rogue-internal-deployment ability is a one-line distinction, since Self-exfiltration owns that route and the two are easily confused. How monitoring works and what it catches belong to AI control, whose "control in use" list we don't repeat. %%

## Self-check
How well do you know how AI companies use their models before public release, and how much of that use safety rules reach?
- I could explain the particular risks of internal use, tell whether a given law or company rule reaches it, and weigh the proposals to cover it. → mastered
- I know companies use their best models internally first, but I couldn't say how much of that current rules cover. → check
- I've heard the term "internal deployment", but I couldn't say why it matters. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[AI agents]]
- [[Automated AI research]]
- [[Self-exfiltration]]
- [[AI control]]
- [[Frontier safety frameworks]]

## Lenses
Most safety rules and pledges are written around the moment a company releases a model, but companies use their best models themselves first. Start with Apollo Research's summary of its April 2025 report on governing that internal use. Read the whole page: it covers why internal use is risky and what could be done about it.

- [[../Lenses/Apollo Research - AI Behind Closed Doors (summary page)|AI Behind Closed Doors (Apollo Research)]]

Joe Kwon and Stephen Casper ask whether laws such as California's SB 53 and the EU AI Act reach models used only inside a company. The lens shows their Introduction and the start of the next section, "Why Internal Deployment Matters", through "Distinctive Characteristics". They wrote in early 2026, before OpenAI and Anthropic announced their own rules for internal use.

- [[../Lenses/Kwon and Casper - Internal deployment gaps (introduction and distinctive characteristics)|Internal Deployment Gaps in AI Regulation (Kwon and Casper)]]

Companies have since begun to set such rules. The cards show two companies' rules, and a short post from an organisation that tests models before release.

- Going further: [[../Lenses/Anthropic - Risk report updates, our risk mitigations|Updating the alignment and AI R&D risk assessments (Anthropic)]]: Anthropic's 10 December 2026 update to its risk report. The lens shows "Our risk mitigations", on the steps that Anthropic takes, or is trying out, with new models used inside the company.
- Going further: [[../Lenses/OpenAI - Managing frontier AI risk, internal deployment|Managing frontier AI risk: From training to deployment (OpenAI)]]: OpenAI's 18 November 2026 account of its safeguards at each stage of a model's life. The lens shows its section "Internal deployment: test alignment, closely monitor behavior".
- Going further: [[../Lenses/Chan - AI models can be dangerous before public deployment|AI models can be dangerous before public deployment (METR)]]: a short January 2025 post by Lawrence Chan of METR on risks from models that haven't been released. Read all of it.

## Tests
#### Question: Open
id:: 2da75ae5-2aeb-42f2-b831-cc85a7bf8f01
level:: basic
content:: What is internal deployment of an AI model? And give two kinds of work AI companies use their own models for internally.
example-answer:: Internal deployment is when an AI company makes a model available for use only inside the company, not to the public: often before releasing it, and sometimes without ever releasing it. Companies use their own models for AI research and coding, including work on future models, and for testing, such as checks for dangerous capabilities.
assessment-instructions:: Target mental model: Internal deployment means a developer making an AI model available for use only within the company that built it, not to outside users; it often comes before public release, and some models are never released. Companies use such models for their own work, above all AI research and engineering (writing code and running experiments, including on the next models), and for testing (capability and safety evaluations, red-teaming), as well as other internal work. Any two kinds of internal work count.

#### Question: Open
id:: af96274d-7b2c-4155-ab36-3eabd38d2b9c
content:: An AI company's most capable model has never been released. It is used only inside the company, mostly by AI agents doing the company's AI research. Apart from staff misusing it, name two ways this model could still contribute to serious harm. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first way, from the list below.
- 50: A second, different way, from the list below.

Ways, any two of: if it has goals its developers didn't intend, it could influence how its successors are trained and tested (sabotaging research, weakening safety tests, building in flaws), so the problem carries forward; as an agent with wide access to the company's code and systems, with people reviewing little of what it does, it could take harmful actions, such as disabling monitoring, escaping a sandbox, reaching outside systems or starting copies of itself outside the usual setup; whoever controls a model far more capable than anything public could use it to gain power without others knowing; it speeds up AI research, so more capable and riskier models arrive before safety work and oversight catch up; its weights could be stolen by attackers or insiders and used without its safeguards; internal versions may run with fewer safeguards, for example with refusals turned down for testing, so a test can do real damage. Two variants of the same way count once. Doesn't count if the answer says the model can't cause harm because it hasn't been released.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If it has goals its developers didn't intend, it could quietly shape how its successors are trained and tested, so the problem carries forward. And whoever controls a model far ahead of anything public could use it to gain power without anyone outside knowing."

#### Question: Choice
id:: 78581f82-852a-49af-8f55-0ad7858a95aa
content:: As of late 2026, how do the most capable models at the leading AI companies compare with what the public can use?
options::
- [x] Some of the strongest are used only inside the companies or in restricted releases
- The public products are the strongest; internal versions are smaller test copies
- The strongest are released to the public as soon as training finishes
- The strongest are shared only with government testers until they are released
shuffle:: true

#### Question: Open
id:: 9ad6af6b-7bdc-4dc7-b4cc-7377ac57f434
content:: A law requires each new frontier AI model to be checked by approved auditors before it is released to the public. A company trains a model and uses it inside the company for its own research before releasing it. Give two different ways the company's internal use of the model could escape this check. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first way, from the list below.
- 50: A second, different way, from the list below.

Ways, any two of: the check is triggered by release, so all the internal use before release goes unchecked, and a model that is never released is never checked at all (scope); the check happens once, at release, after the model has already been in use inside, and the versions used inside keep changing, so the version checked may not be the one that ran (timing); the auditors and the government depend on the company to tell them which models and versions it runs inside and how, so internal use they don't hear about isn't checked (information); the law may exempt research and development, which is what the internal use is. Two variants of the same way count once.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If the model is never released, it's never checked, though it may be used inside for a long time. And even if it is released, the check comes after the internal use, and the version checked may not be the one that ran inside."

#### Question: Open
id:: 3a2a2adb-0008-4298-ad2e-d8ec7af93e39
content:: A company's safety framework says: "Before we deploy a model that crosses one of our danger thresholds, we will put stronger safeguards in place." Before concluding that this covers the company's most capable models whenever they are in use, what is the main thing to check in the framework, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: A check that bears on use inside the company, with why it matters, any one of: what "deploy" means: whether it includes use inside the company or only release to customers or the public, or exempts research and development, since otherwise a model used only for the company's own research never triggers the safeguards; when the threshold tests are run: if only before public release, a model can be used inside, in changing versions, before anyone tests whether it crosses a threshold. Doesn't count if the answer is only about whether the company keeps its word or how good the safeguards are, with nothing on which uses the commitment reaches, since the question asks whether it covers the models whenever they are in use.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Check what the framework means by 'deploy'. If it means only releasing to customers, a model the company uses only for its own research never triggers the safeguards, however capable it is."

#### Question: Open
id:: 99a3d4ca-92fa-4c37-a607-3fae2ac3aec8
content:: Once a model is released, millions of users, outside researchers and journalists can probe it and report what they find. For a model used only inside its company, what does losing this mean for how problems with the model come to light? And name one kind of rule that could make up for it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Problems (dangerous capabilities, misbehaviour, incidents) come to light only if the company itself finds them and chooses to disclose them; outsiders may not know what the model can do, or even that it exists. Mentioning that the company may have reasons not to disclose is welcome but not required.
- 50: Any one rule that gives outsiders information about, or access to, internal use: reporting to a government body which models are in internal use, what tests found and any serious incidents; government or independent testers given access to models used internally; audits that cover internal use; legal protection for staff who report problems (whistleblowers); a requirement, like California's SB 53, that companies' published frameworks cover risk from internal use, with summaries sent to the state. Doesn't count if the rule applies only when a model is released.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Inside the company, problems come to light only if the company itself finds them and decides to say so. A rule requiring companies to report to a government body which models they use internally, what tests found and any serious incidents would help."

#### Question: Choice
id:: 0c88f462-4c28-4288-b6b7-5e3fa975fc25
content:: As of December 2026, which of these is a legal requirement in force for some developers of the most capable AI models?
options::
- [x] Making their published safety plans cover catastrophic risk from internal use
- Getting outside approval before a new model is used inside the company
- Waiting a set period before a much stronger model works on its successors
- Limiting which staff may use their most capable models, and for what
shuffle:: true

#### Question: Open
id:: 61dba5ea-284d-4bcd-add3-688cf79d5025
content:: An AI company says it is trying out a wait after training each new frontier model before using it for capabilities research, and its CEO asks lawmakers to require a waiting period of all developers. What is such a waiting period meant to allow? And why might a company that waits of its own accord want the wait to be a legal requirement? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What the wait allows, any one of: time to test and assess the new model (for unintended goals or dangerous capabilities) before it speeds up work on its successors; so that a model with goals its developers didn't intend doesn't shape the next models before anyone has checked it; slowing the loop of AI improving AI so that oversight can keep up.
- 50: Why a legal requirement, any one of: a company that waits alone can fall behind rivals that don't, so a voluntary wait is costly and may be dropped under competition; a law applies to all developers, so no one gains by skipping it; it reaches less careful developers who would never wait of their own accord; it makes the wait binding and checkable rather than a rule the company can change. An answer that says the company might want to impose the same cost on its rivals counts.

As of December 2026: on 10 December 2026 Anthropic said it was experimenting with a 14-day wait before new frontier models are used for capabilities research, which may be revised; on 30 November 2026 its CEO proposed a legal waiting period of 60–90 days before a significantly more capable model is used to improve future frontier models. The answer needn't mention these.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It gives time to check a new model for problems before it starts speeding up work on the next one. A company that waits alone may fall behind rivals that don't, so a law that makes everyone wait removes that cost."

#### Question: Open
id:: d81dee24-d37f-45b2-a535-c703b0c104f5
content:: A company lets AI agents do its research only inside sandboxes, giving each agent only the permissions its task needs. What is this meant to prevent? And what does it cost the company? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it prevents: an agent that has goals its developers didn't intend, or that simply goes wrong, doing harm beyond its task, for example tampering with how future models are trained or tested, reaching model weights, disabling monitoring, or getting to outside systems or the internet. Limiting the damage an agent could do even if it tried counts.
- 50: The cost, any one of: agents are less useful or slower, because AI research often needs wide access to code, computing power and data; setting up and maintaining the limits takes effort and slows work; under competition, the company is tempted to loosen them. Doesn't count if the answer says it costs nothing.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It limits what an agent could do if it had goals its developers didn't intend or just went wrong, such as tampering with how the next model is trained or reaching systems outside its task. But research agents are more useful with wide access, so tight limits slow the company's work."

#### Question: Choice
id:: 4561ee46-c00a-4461-b46d-c16d83504ce6
content:: Which of these is a rogue internal deployment, rather than an ordinary internal deployment of a model?
options::
- [x] An agent runs a copy of itself on company servers, outside the monitored setup
- Staff use an unreleased model for their research, with its refusals turned down
- An agent with access to the whole codebase makes changes that no human reviews
- The company tests a new model on its own servers before anyone outside sees it
shuffle:: true
