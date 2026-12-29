---
id: 29f7880b-42c5-4046-8993-4f52414a8665
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how frontier AI companies set safety rules for themselves in published frameworks, such as responsible scaling policies. The rules are if-then commitments: once tests show a model has reached a dangerous capability, the framework says which safeguards the model needs. Know the voluntary commitments that governments have brokered with companies since 2023, and the main criticisms of how much frameworks and commitments can be relied on.

As of late 2026, no major country limits or licenses the training of frontier models. As a result, many of the rules on how the most capable models are built are ones that companies have written for themselves or promised to governments. If you know how these rules work, you can read a company's safety announcement for what it actually commits the company to, and see what outside checks or binding law would add.

**What you'll be able to do:**
- When asked, say in two or three sentences how an if-then commitment is meant to reduce risk, and why it ties safeguards to capabilities that tests can detect rather than requiring every safeguard from the start.
- Given a clause from a company's framework, or a description of one, say which of the **parts of a framework** it belongs to and what it would require the company to do.
- Given the name of one of the **main frameworks**, say which company published it.
- Given one of the **government-brokered commitments**, say in a sentence or two who took part, roughly what the companies promised, and how it differs from a company's own framework.
- Given one of the **criticisms of frameworks and commitments**, say in a sentence or two what weakness it points to, and name one kind of change that would answer it. For example, outside auditors would answer the worry that a company checks itself.
- Given a news item about a company's safety plans, such as a revised framework or a new pledge, say what it commits the company to and which of the **criticisms of frameworks and commitments** apply to it. For example, in November 2026 Anthropic and OpenAI proposed pacing frontier development. Their proposals are plans to slow progress and tie further steps to safeguards; they aren't a pause on all development, and nothing yet makes them binding.

**Parts of a framework:**
- capability thresholds: the dangerous capabilities that call for stronger safeguards, such as helping make biological weapons or automating AI research
- the evaluations that check whether a model is near a threshold, and when they are run
- the safeguards required at each threshold, such as security for the model's weights and limits on deployment
- what the company does if the safeguards aren't ready: early frameworks promised to pause, but several companies have since dropped or weakened that promise
- who decides and who checks: internal sign-off, oversight by the board, outside reviewers
- how the framework itself gets revised

**Main frameworks:**
- Anthropic's Responsible Scaling Policy
- OpenAI's Preparedness Framework
- Google DeepMind's Frontier Safety Framework

**Government-brokered commitments:**
- the White House voluntary commitments (July 2023)
- the Frontier AI Safety Commitments at the Seoul summit (May 2024)
- the White House Accord on Super Intelligence (September 2026)

**Criticisms of frameworks and commitments:**
- not binding: a company can loosen or drop its own rules, and no one enforces them (though some laws now require large developers to publish a framework and follow it)
- checked by the company itself: it runs most of the tests and judges whether a threshold has been crossed
- vague terms: thresholds and required safeguards defined too loosely to tell whether they were met
- reliance on tests that can miss what a model is able to do
- partial coverage: the rules bind only the companies that adopt them, so those that do face rivals that don't

%% Not covered here: structured arguments that a system is safe enough ([[Safety cases]]); binding law, including laws that require companies to publish frameworks ([[Regulatory proposals]]); each company's framework in detail ([[OpenAI]], [[Anthropic]], [[Google DeepMind]]); pausing frontier development in general ([[Pause debate]]); how dangerous-capability tests work ([[AI evaluations]]). %%

%% Why this node, and why these parts: We're including this node because company frameworks and voluntary pledges are, as of late 2026, the main instruments that apply directly to building the most capable models, and many debates about whether self-regulation is enough turn on them. The parts of a framework are there because news and criticism refer to them piece by piece (a threshold was moved, an evaluation was rushed, a pause condition was dropped), and a learner who knows the structure can place such a story. The theory-of-change ability is in because the if-then form is the idea worth taking away: it lets people who disagree about when dangerous capabilities arrive agree on what to do when they do. The three government-brokered commitments mark how the approach spread from single companies to government-brokered pledges; we test what each asked and how it differs from a company framework, not dates. The criticisms are the ones people on most sides accept as real limits; we left out the contested claim that thresholds are set too high or safeguards too weak, which depends on how dangerous one thinks the capabilities are. Each framework's details, Meta's included, belong to the company nodes in Module 5; Meta's April 2026 change and OpenAI's April 2025 clause on rivals are for readings and questions as examples. The pacing proposals get only an example in an ability, as the scope note asks. %%

## Self-check
How well do you know how AI companies' safety frameworks and voluntary safety pledges work, and what their limits are?
- I could explain how a framework such as a responsible scaling policy works, compare two companies' frameworks, and say what binding rules would add. → mastered
- I know roughly what these frameworks are for, but I couldn't name their parts or the main criticisms of them. → check
- I've heard of responsible scaling policies or companies' safety pledges, but I couldn't say how they work. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[AI governance]]
- [[AI evaluations]]
- [[AI race dynamics]]

## Lenses
Frontier AI companies set themselves rules for when their models become dangerous, and the rules take an if-then form. Holden Karnofsky helped develop this idea in 2023, and here he explains it. The lens shows his "Introduction", "The Example If-Then Commitment", "Potential Benefits of This If-Then Commitment" and "Limitations and Common Concerns About If-Then Commitments". He wrote in 2024, so he describes the companies' first frameworks.

- [[../Lenses/Karnofsky - If-then commitments, example and limitations|If-Then Commitments for AI Risk Reduction (Carnegie)]]

METR compares the frameworks that twelve companies had published by late 2025. Read "Summary" and "Introduction" for the parts that most frameworks share (METR groups them differently from the six parts above), then "Conditions for Halting Development Plans" for how real clauses are worded. Some clauses it quotes have changed since.

- [[../Lenses/metr-common-elements-of-frontier-ai-safety-policies|Common Elements of Frontier AI Safety Policies (METR)]]

In February 2026 Anthropic rewrote its framework. Researchers at GovAI, a governance research institute, set out what changed and weigh up the new version. The lens shows their "Summary", "Reasons to be concerned" and "Reasons to be more positive".

- [[../Lenses/Williams and Freund - Anthropic's RSP v3.0, summary and reflections|Anthropic's RSP v3.0: How it Works, What's Changed, and Some Reflections (GovAI)]]

Companies have also made pledges to governments. If you're unsure what they promised at the 2024 Seoul summit, this lens shows the eight numbered commitments from the UK government page.

- Optional: [[../Lenses/UK government - Frontier AI Safety Commitments, the eight commitments|Frontier AI Safety Commitments, AI Seoul Summit 2024 (UK government)]]

The cards cover the other two government-brokered pledges and two companies' own accounts of their frameworks.

- Going further: [[../Lenses/Hirschfeld - What the White House AI accord does|How does Trump's White House AI accord work? (Al Jazeera)]]: a short explainer on the September 2026 accord signed by six companies. The lens shows its opening and "What does the White House Accord do and what doesn't it do?".
- Going further: [[../Lenses/White House - Voluntary AI commitments (July 2023)|Voluntary commitments from leading AI companies (White House, July 2023)]]: the fact sheet announcing the first of these pledges. The lens shows its opening and the list of commitments under its three headings.
- Going further: [[../Lenses/openai-our-updated-preparedness-framework|Our updated Preparedness Framework (OpenAI)]]: OpenAI's April 2025 summary of the second version of its framework, including who reviews its safeguards and when it may change its requirements. The whole post is short.
- Going further: [[../Lenses/Anthropic - RSP v3.0, theory of change and assessment|Anthropic's Responsible Scaling Policy: Version 3.0 (Anthropic)]]: Anthropic's own account of what its policy was meant to achieve, what worked, and why it rewrote it. The lens shows the post up to "Updating our Responsible Scaling Policy".

## Tests
#### Question: Open
id:: 7fc864e5-058a-4e78-bb96-1fd50cb38828
level:: basic
content:: What is an if-then commitment in an AI company's safety framework, and why does it tie safeguards to what tests show a model can do, rather than requiring every safeguard from the start?
example-answer:: It's a rule of the form "if tests show a model has a dangerous capability, such as giving serious help to someone making a biological weapon, then these safeguards must be in place" before the company goes further with the model. Tying safeguards to test results means costly measures come in only when the danger is real, and people who disagree about when such capabilities will arrive can still agree on what should happen when they do.
assessment-instructions:: Target mental model: An if-then commitment says that if tests show a model has reached a set dangerous capability (a capability threshold), the company must have specified safeguards in place before it develops or deploys the model further. (Early frameworks promised to pause if the safeguards weren't ready; Anthropic and Meta dropped that promise in 2026, so don't require it, but accept it as part of how such commitments were designed.) Tying safeguards to capabilities that tests detect avoids imposing costly safeguards before they're needed, and it lets people who disagree about when dangerous capabilities will arrive agree in advance on what to do when they do.

#### Question: Choice
id:: 322f5713-0796-4762-a9c0-3ec18be3bf2e
content:: A company's safety framework says: "We will test our models for dangerous capabilities whenever a new model uses at least four times as much training compute as the last one we tested, and at least every six months." Which part of a framework is this clause?
options::
- [x] The evaluations, and when they are run
- The capability thresholds that call for stronger safeguards
- The safeguards required at each threshold
- How the framework itself gets revised
shuffle:: true

#### Question: Choice
id:: aefa6299-6f9f-4560-8799-fbf304ddf7fd
content:: At the AI Seoul Summit in May 2024, frontier AI companies signed the Frontier AI Safety Commitments, including a promise to publish a safety framework. Who was to set the thresholds at which a model's risks would count as intolerable?
options::
- [x] Each company, with input from others such as its home government
- The summit's governments, as one set for all the companies
- A government regulator, who would approve each company's thresholds
- An international standards body, before companies published frameworks
shuffle:: true

#### Question: Choice
id:: b83e84ee-fa23-4b15-ab9c-ffa1fae88bcd
content:: In July 2023 several leading AI companies made voluntary commitments to the White House about how they would develop their most capable models. What kind of commitments were they?
options::
- [x] Practices to follow for every new frontier model, whatever tests found
- Extra safeguards that would apply once tests found a dangerous capability
- A promise to pause development if tests found a dangerous capability
- Rules the government could enforce, since they were made to it
shuffle:: true

#### Question: Open
id:: 5a65e307-780d-4a29-a59b-54bbf5b8c601
content:: In September 2026 six leading AI companies signed the White House Accord on Super Intelligence. They agreed to keep internal safety controls, to work with independent outside auditors and to set up an independent board committee to review the results. Which weakness of companies' own safety frameworks does this address, at least in part? And name two weaknesses it leaves in place. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: The weakness it addresses: that companies check themselves (they run the tests and judge the results, so no one outside reviews them); outside auditors and an independent committee add some outside checking. Also accept partial coverage, if the answer says the accord brings several leading developers under the same commitments.
- 70: Two weaknesses it leaves in place (35 each), any two of: it isn't binding (no penalties, no government enforcement, and companies can weaken their controls or leave); outsiders can't check the audits, because their results needn't be published; standards for the audits and the controls aren't set yet, so terms stay vague; it binds only the companies that signed, not other developers (for example in other countries); the audits rely on tests that can miss what a model can do; each company picks its own auditor, and nothing beyond the word "independent" sets how independent the auditor must be. If the answer names partial coverage as addressed in the first element, accept "only the signatories are covered" here too. Doesn't count if it says the accord is legally binding or enforced by the government.

The White House Accord on Super Intelligence (29 September 2026) was signed by Meta, Nvidia, xAI (now part of SpaceX), OpenAI, Google and Anthropic. It is not legally binding, has no penalties, requires no public disclosure of audits and gives the government no enforcement role. Each company is to partner with an independent external auditor or evaluator; the accord doesn't say how auditors are chosen or paid. As of December 2026, auditing standards were still being developed.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It goes some way toward fixing the problem of companies grading their own homework, since outside auditors and an independent committee look at the results. But nothing makes the companies keep to it, and the audits don't have to be published, so the public can't check them."

#### Question: Open
id:: cb68e858-6b98-49ad-a24e-524a024b2974
content:: In April 2025 OpenAI's safety framework said that if another frontier AI developer releases a high-risk system without comparable safeguards, OpenAI may adjust its own requirements. Which weakness of company frameworks does this clause show, and what kind of change would remove the reason for it? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The weakness, either of these (or both): partial coverage: the rules bind only the companies that adopt them, so a company that keeps its safeguards can fall behind rivals that don't, and keeps the option of matching them; or not binding: the company can loosen its own requirements whenever it decides to, and no one enforces them.
- 50: A change, any one of: rules that bind all the leading developers, such as laws in the countries where they work, an international agreement, or shared standards that every leading developer must meet; for the "not binding" route, also accept binding rules that the company can't loosen on its own, or needing an outside body's approval before it loosens them. Doesn't count if the change only asks OpenAI to remove the clause, with nothing that covers its rivals or binds it.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It shows that a framework only binds the company that wrote it: if rivals skip the safeguards, the company feels pressure to drop them too. Rules that bind every leading developer, through law or an agreement, would remove that pressure."

#### Question: Open
id:: 97c038c6-8509-46ab-acbc-ca5929cd2f45
content:: A company's framework says that once tests show a model can give serious help with cyberattacks, stronger security and limits on deployment must be in place. Why does the protection this gives depend on how good the tests are? And name one change to the framework that would make it depend less on them. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why: the safeguards are triggered only when the tests detect the capability, so if the tests miss it, the model gets the weaker safeguards. Any reason tests could miss it counts: the testers didn't draw out the model's full ability (too little time, effort, or fine-tuning for the task); the tests are too narrow or don't match how the capability would be used; the model performs worse on purpose or behaves differently when it notices it's being tested; the capability appears later, with new tools or methods, after the tests are run. The answer needs the link to the trigger, not only that tests can be wrong.
- 50: A change, any one of: set the trigger below the dangerous level, as an early warning, so there is a margin for error; require more effort to draw out capabilities (for example fine-tuning the model for the task); have independent outside testers with enough access and time; test during training and again after deployment; treat the model as having the capability unless the tests rule it out.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The stronger safeguards only kick in if the tests spot the capability; if the testers don't manage to bring it out, the model is treated as safe and gets the weaker ones. Setting the trigger at a lower, early-warning level would give a margin for what the tests miss."

#### Question: Open
id:: 1c036731-2faa-4616-868c-0dc9d89ff27c
content:: A company's framework says that once a model crosses a threshold, the company will protect it with security "appropriate to the risk". Suppose the company applies this in good faith. Why is wording like this still a weakness, and what change would answer it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Why it's a weakness even in good faith, any one of: no one, outside or inside the company, can tell whether the requirement was met, so it can't be checked or held to; under time or commercial pressure, honest judgment can drift toward the cheaper reading without anyone deciding to cut corners; people who disagree about what is "appropriate" have nothing to settle it by; it gives no basis for comparing companies or for noticing when standards slip. Doesn't count if the only reason is that the company might act in bad faith.
- 40: A change, any one of: name the specific safeguards in advance (for example security able to stop a stated kind of attacker, such as criminal groups or a state); set measurable criteria for when they count as met; have an outside reviewer judge whether they were met; publish the company's reasoning for each judgment.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Even if the company means well, nobody can tell from those words whether it did enough, and under deadline pressure 'appropriate' tends to drift toward cheap. Spelling out in advance what security is required, such as protection against a named kind of attacker, would let outsiders check."

#### Question: Open
id:: 099ec394-487c-4a27-9ac3-11378d747bbb
content:: On 30 November 2026 OpenAI proposed "proof before progress": shared standards under which progress beyond successive capability thresholds should require showing that sufficient safeguards are in place. In what way is this like a company's if-then safety framework, and in what way is it different? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Like a framework: it has the if-then form, any wording: what is required depends on capability thresholds, and going past one depends on having safeguards in place first.
- 50: Different, any one of: it is meant as a standard shared by developers, not one company's rules for itself; it is a proposal that binds no one, with no enforcer named; it gives no numbers for its thresholds yet; it is about limiting how fast capabilities advance across developers (pacing), not only what safeguards a single company's model needs. Doesn't count if it describes the proposal as a pause on all AI development, or as already binding.

On 30 November 2026 OpenAI ("People must remain in control of the future") proposed shared standards with "evolving limits on how smart superintelligence becomes relative to people" and "proof before progress". It proposed perplexity as the main yardstick and monitorability as the criterion for the first threshold, with no number for the threshold and no enforcer. The same day Anthropic announced delays to its own work and proposed legislation. These are proposals to slow or pace development, not a pause on all development, and as of December 2026 nothing makes them binding.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's the same if-then idea: passing each capability threshold requires showing safeguards first. But it's a proposal for a standard across developers rather than one company's own policy, and for now nothing enforces it."

#### Question: Open
id:: 358bb7e8-9e74-4b94-ae80-396a5662f76f
content:: Companies' safety frameworks began as voluntary policies that no law enforced. Supporters argued they could help bring about binding rules later. Give one way they could do that. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: they show which thresholds, tests and safeguards are workable and what they cost, giving lawmakers and standards bodies a tested template to make mandatory; once leading companies have them, a law can require every large developer to have, publish and follow one (some laws now do); they set a norm that makes companies without one stand out and builds public and political support for rules; they build up testing practice and outside evaluators that regulators can later rely on; companies already following such rules have less reason to oppose a law that makes them mandatory. Doesn't count if the only point is that frameworks are binding, with no way they lead to binding rules.

California's SB 53 (in force since January 2026) requires large frontier developers to publish a frontier AI framework and comply with it, with civil penalties enforced by the attorney general. An answer may give it as an example; don't require it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They work out in practice what tests and safeguards are feasible, so lawmakers can later turn them into requirements for everyone instead of starting from scratch."
