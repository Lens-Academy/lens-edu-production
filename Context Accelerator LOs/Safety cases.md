---
id: 435f5c6f-21e2-4a70-b347-c4e1cc0c79b4
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what a safety case is: a structured argument, backed by evidence, that an AI system is safe enough to train, deploy or use in a stated setting. The idea is borrowed from industries such as nuclear power, aviation and offshore oil. Know the three main kinds of argument that a safety case for advanced AI can rest on, why each gets harder to make as models grow more capable, and who writes and checks these cases.

AI companies now point to safety cases, or documents like them, when deciding whether to release a more capable model or keep training it. If you know what each kind of argument needs, then when someone claims a model is safe enough, you can see what the claim really rests on, and where today's evidence will stop being enough.

**What you'll be able to do:**
- When asked, say in two or three sentences what a safety case is: a top-level claim that a system is safe enough for a stated use, broken down into smaller claims that each rest on evidence. Say how it differs from a passed test and from a company's safety framework.
- Given one of the **kinds of safety argument**, say in a sentence or two what it claims and what evidence it rests on.
- Given a description of an argument that a model is safe enough, say which of the **kinds of safety argument** it uses, and name a weak point in its evidence. For example, "the model failed our bioweapons tests" is an inability argument, and it is only as strong as the testers' effort to draw out what the model can do.
- Given one of the **kinds of safety argument**, say why it gets harder to make as models become more capable, and which kind a developer would need instead once that argument can no longer be made. For example, once tests show a model could give real help with a cyberattack, an inability argument for that risk no longer works, and the case has to show that the model would be stopped or wouldn't try.
- Given one of the roles under **who writes and checks a safety case**, say what that role adds and how independent it is of the company that wants to go ahead.
- Given one of the **limits of safety cases**, or a remark that alludes to one, say in a sentence or two what it is, and name one change that would reduce it.
- Given a claim about how companies or governments use safety cases (for example, "a frontier model can't be released until a regulator accepts its safety case"), say whether it fits **safety cases in practice, as of December 2026**, and what it gets right or wrong.

**Kinds of safety argument:**
- inability: the model can't do the dangerous thing, even when testers try hard to draw the ability out
- control: even if the model, or someone misusing it, tried to cause harm, the safeguards would stop or catch it
- trustworthiness: the model could cause harm and isn't fully contained, but wouldn't, because it reliably behaves as intended

**Who writes and checks a safety case:**
- the developer's own safety team, which writes the case
- reviewers inside the company but outside that team, such as a red team or a safety officer who can block a release
- outside reviewers given access, such as independent evaluators or auditors
- a regulator that must accept the case before the system can be used, as for offshore oil platforms in the UK

**Limits of safety cases:**
- written to win approval: its authors want the answer to be "safe", so it can turn into paperwork that misses the real dangers
- no agreed bar: there is no shared view of how much risk is acceptable, or of how strong the evidence has to be
- going out of date: it covers only the model and setting it describes, so it must be redone when either changes
- no one to say no: unless a reviewer or regulator can reject it, a company can go ahead even when it can't make a strong case

**Safety cases in practice, as of December 2026:**
- Google DeepMind's framework calls for a safety case review before releasing a model at a critical capability level
- Anthropic publishes risk reports that estimate its models' risk, and in 2026 dropped its promise to make an "affirmative case" at a set threshold
- OpenAI said in 2026 that structured safety documentation should be required before a frontier training run continues
- the EU's code of practice asks signatories to give the AI Office, before release, a report justifying the model's risks as acceptable
- no government has to approve a safety case before a frontier model is trained or released

%% Not covered here: companies' if-then commitments ([[Frontier safety frameworks]]); the layers of safeguards themselves ([[Defense in depth]]); how the tests work ([[AI evaluations]]); how control measures work ([[AI control]]); why good behavior in tests may not show a model's goals ([[Scheming]], [[Situational awareness]]); government testers ([[AI safety institutes]]). %%

%% Why this node, and why these parts: Safety cases are the main proposal for what should stand between "the model passed our tests" and "we may release or keep training it": an argument, with evidence, that the remaining risk is acceptable, written before acting and open to challenge. Company frameworks (Google DeepMind's, OpenAI's training-run proposal) and the EU's code of practice lean on this idea, and much of the research agenda on control and evaluations is framed as building pieces of one, so learners need to know what such a case claims and what it can rest on. The three kinds of argument are the scope note's (from Clymer et al., 2024) and carry most of the questions, because the node's main lesson is that the cheap argument (inability) runs out as capabilities grow, and the arguments that replace it need evidence (strong control, or knowledge of a model's goals) that is harder to get; we left out the fourth kind in that paper, deference to trusted AI advisers, which only applies to systems far beyond today's. Who checks is a list of roles because independence is the main thing to ask of any safety case, and because other industries' regulators accepting or rejecting cases is the contrast with frontier AI. We added a short limits list, not in the scope note, because the record from other industries (the RAF Nimrod case, 2009) and the debate over AI cases both turn on these points, and without them the node would read as endorsing safety cases as sufficient; the items are ones supporters of safety cases also accept. The dated practice list is there because what companies actually produce varies (reviews within a framework, risk reports that deliberately avoid claiming a set bar, documentation before training runs) and "regulators approve AI safety cases" is a likely confusion; questions test kinds of practice, not dates. We left out the notations for drawing safety cases (such as Goal Structuring Notation), the detailed sketches of particular cases, and the prediction that companies won't be able to make strong cases for the most capable systems, which is contested and belongs in readings. %%

## Self-check
How well could you say what an AI safety case argues, and what it would take to make one for a more capable model?
- I could sketch a safety case for a real model, say which kind of argument each part relies on, and argue where it is weakest. → mastered
- I know safety cases argue that a model is safe enough, but I couldn't say what kinds of argument they rest on or why they get harder to make. → check
- I've heard of safety cases, but I couldn't say how one differs from passing a set of tests. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[AI evaluations]]
- [[AI control]]
- [[Frontier safety frameworks]]
- [[Scheming]]
- [[First critical try]]

## Lenses
Before a company trains or releases a more capable model, someone has to argue that the remaining risk is acceptable. This GovAI paper covers what a safety case is, where the idea comes from and who checks one. The lens shows its "Executive summary", "What is a safety case?" (with the table of a safety case's four components) and "How do safety cases relate to existing frontier AI safety frameworks?".

- [[../Lenses/Buhl et al - Safety cases for frontier AI, executive summary and what a safety case is|Safety cases for frontier AI (GovAI)]]

Clymer and colleagues sort the arguments that a case can rest on into kinds. The lens shows "Safety argument categories" from their Executive Summary: pay attention to what each kind depends on as AI grows more capable. Their fourth kind, deference to AI advisers, is left out above. The lens then shows "Recommendations for Institutions Using Safety Cases", on reviewing cases.

- [[../Lenses/Clymer et al - Safety argument categories and recommendations for institutions|Safety Cases: How to Justify the Safety of Advanced AI Systems (Clymer et al.)]]

Ryan Greenblatt, of Redwood Research, doubts that companies will make strong cases in time. If you want this sceptical view, the lens shows his opening claims and "Companies likely won't unilaterally slow down if they are unable to make high-assurance safety cases". He wrote in January 2025, about what happens if AI that outdoes top human experts arrives by the end of 2028.

- Optional: [[../Lenses/Greenblatt - High-assurance safety cases, opening and why companies won't slow down|AI companies are unlikely to make high-assurance safety cases if timelines are short (LessWrong)]]

The cards show one company's proposal and a critique from safety engineers.

- Going further: [[../Lenses/OpenAI - Towards safety cases for frontier AI training, introduction and operational guidelines|Towards safety cases for frontier AI training (OpenAI)]]: OpenAI's September 2026 proposal for what should be documented and reviewed before a frontier training run continues. The lens shows its two opening paragraphs and "Operational guidelines".
- Going further: [[../Lenses/Feakins, Habli and Morgan - Clear, compelling arguments, introduction|Clear, Compelling Arguments: Rethinking the Foundations of Frontier AI Safety Cases (University of York)]]: safety-assurance researchers on what AI safety-case work could learn from established safety industries. The lens shows the "Introduction".

## Tests

#### Question: Open
id:: 2c73bcb9-89da-471c-bbf8-6d8c55f14362
level:: basic
content:: What is a safety case for an AI system, and how does it differ from a report that the model passed a set of safety tests?
example-answer:: A safety case is a structured argument, backed by evidence, that a particular AI system is safe enough to train, deploy or use in a stated setting: a top-level claim broken down into smaller claims that each rest on evidence. Passed tests are only one kind of evidence in it. The case has to argue why the evidence, together with things like the safeguards around the model, shows that the remaining risk is acceptable, so reviewers can see what it rests on and where it is weak.
assessment-instructions:: Target mental model: A safety case is a structured argument, supported by evidence, that a specific AI system is safe enough for a stated use (training it, deploying it, or using it in a given setting): a top-level claim broken down into smaller claims, each resting on evidence. A passed test is at most one piece of evidence within it; the case must argue why the evidence is enough, which can include how hard the testers tried, what the tests don't cover, and other grounds such as safeguards around the model. Because the argument is set out, reviewers can check what it rests on and challenge its weak points.

#### Question: Choice
id:: a1443751-b01f-4fb3-bb12-4dad1f9072a1
content:: A developer argues that its model can't give real help with making a biological weapon. Testers fine-tuned the model on tasks standing in for the key steps, to draw out its best performance, and it failed them all. What does this kind of argument need to establish about the model's goals?
options::
- [x] Nothing about its goals: it rests only on what the model can do
- Only that it was trained to refuse requests for weapons help
- That it has no wish to help anyone cause mass harm
- That its goals will stay the same while it is deployed
shuffle:: true

#### Question: Choice
id:: e57fdf05-c92c-455d-a1e4-2d427a248c19
content:: A developer's safety case says its model could not copy its own weights to an outside server during deployment, because the servers it runs on have no connection to the internet. Which kind of safety argument is this?
options::
- [x] A control argument
- An inability argument
- A trustworthiness argument
shuffle:: true

#### Question: Open
id:: 523b7f14-b285-46d5-861a-80ff0e632372
content:: A developer's case that its model is safe enough to use inside the company as a coding agent rests on two claims. First, in tests built to draw out the ability, the model couldn't give real help with making a biological weapon. Second, in thousands of test scenarios where it had a chance to sabotage code, it never did. Which kind of safety argument does each claim make? And for the second claim, what else would need to be shown for it to hold once the model is in use? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: The kinds: the first claim is an inability argument (the model can't do the dangerous thing); the second is a trustworthiness argument (the model wouldn't try; also accept "alignment" or "propensity" argument). 20 for each.
- 60: What else the second claim needs, any one of: that the model behaves the same in real use as in the tests, for example because it can't tell the tests from real use, or isn't behaving well only because it suspects it is being tested; that it isn't hiding its goals and waiting for a better chance (faking alignment, scheming); that the test scenarios resemble the situations it will meet in use (distribution shift), including rare situations the tests may not have sampled; that its behavior won't change as it is updated or learns during use; evidence from inside the model (interpretability) that it isn't planning sabotage. An answer that asks only for more scenarios of the same kind doesn't earn this element unless it says they must resemble real use or be ones the model can't recognise as tests.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The first is an inability argument and the second a trustworthiness argument. For the second, you'd need to show the model behaves the same when it's really in use, for example that it can't tell the test scenarios from real work and isn't just waiting for a better chance."

#### Question: Open
id:: 6ac44b5b-002c-45a3-a135-36a6637d5da5
content:: Tests show that a developer's new model could give real help to someone planning a cyberattack, so the developer can no longer argue that the model is unable to help. It still wants to offer the model to the public. Name two other kinds of argument its safety case could make about this risk, and for each, the kind of evidence it would need. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A control argument: safeguards around the model would stop or catch people trying to use it for attacks (for example classifiers that screen requests and responses, monitoring and banning accounts, or giving the riskiest capabilities only to vetted users), with evidence such as red-teaming in which skilled testers try hard to get past those safeguards and fail. Needs both the argument and some evidence for it.
- 50: A trustworthiness argument (also accept "alignment" or "propensity"): the model itself would reliably refuse to help with attacks, even when users try to trick it, with evidence such as extensive adversarial testing showing it keeps refusing under determined jailbreak attempts. Needs both the argument and some evidence for it.

Deference to trusted AI advisers doesn't count as one of the two here. An answer whose evidence notes that real attackers may try harder than testers is welcome but not required.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could make a control argument, that filters and account monitoring would stop attackers, backed by red-teamers trying hard to get past them and failing. Or a trustworthiness argument, that the model reliably refuses to help, backed by heavy jailbreak testing that doesn't break it."

#### Question: Open
id:: ef55ab1b-4f16-4e19-baab-a72534e32583
content:: A developer argues that its model couldn't cause a catastrophe even if it tried, because of the monitoring and restrictions around it. Why does this kind of argument get harder to make as models become more capable? And if it can no longer be made, what kind of argument would the developer need instead? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Why it gets harder, any one of: the argument needs a red team to find the strategies the model could use to get past the safeguards, and a more capable model may find strategies the red team never thinks of, so the red team's failure shows less; the monitors (weaker trusted models or people) fall further behind, and catch less of what a more capable model does or can't judge whether its work is harmful; a more capable model can cause harm in subtler ways or with fewer actions; more capable models are given more important work and wider access, so tight restrictions cost more and tend to be loosened. Doesn't count if the answer says only that more capable models are more dangerous, without saying why the safeguards or the evidence for them weaken.
- 40: The argument needed instead: a trustworthiness argument (also accept "alignment" or "propensity"), that the model wouldn't try to cause harm because its goals or behavior are acceptable. Also accept deference to AI advisers that have themselves been shown to be trustworthy. Doesn't count if the answer names an inability argument.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A more capable model may find ways round the safeguards that the people testing them never think of, and the weaker models or people watching it can't keep up with what it does. Then the developer would have to argue that the model wouldn't try, because its goals are acceptable."

#### Question: Choice
id:: 90f0689b-2e84-4d54-a34d-1397596a834b
content:: Instead of making a safety case, one AI company publishes regular "risk reports" on its most capable models. As the company describes them, how does a risk report differ from a safety case?
options::
- [x] It estimates the risk instead of arguing it is below a set level
- It is written by outside reviewers instead of by the developer
- It covers risks from misuse but not risks from misalignment
- It is kept private, while a safety case is made public
shuffle:: true

#### Question: Open
id:: c98a72f9-96fb-4534-a373-7e56c54baf2f
content:: In 2009 an official review of a fatal crash of a British military aircraft, the RAF Nimrod, found that the aircraft's safety case, drawn up a few years earlier, had missed the dangers that caused the crash. Give one reason a safety case can end up missing the real dangers like this, and one change to how AI safety cases are written or reviewed that would make it less likely. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason, any one of: the people writing it want the answer to be "safe" (to win approval or keep the project going), so it turns into paperwork or box-ticking instead of a search for danger; reviewers check the arguments the case makes and may not notice threats it leaves out; there is no agreed standard for how strong the evidence must be; it was written once and not redone as the system or its use changed; time or cost pressure on the authors or reviewers.
- 50: A change, any one of: an independent team writes a "risk case" (or red-team report) arguing how the system could fail, reviewed alongside the safety case; reviewers outside the company with the power to reject the case; agreed guidelines on what evidence is enough and how much risk is acceptable; ongoing checking after approval, with the case redone when the model or its use changes; rewarding people for finding problems in the case.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The people writing a safety case want it to conclude 'safe', so it can become paperwork rather than a real hunt for danger. Having an independent team argue the opposite case, how the system could fail, would make missed dangers more likely to come out."

#### Question: Open
id:: fbfd9518-84c4-4de9-bbe5-52fe02fc7cbc
content:: A critic says: "There's no agreed view of how much risk from AI is acceptable, or of how strong the evidence has to be, so an AI company's safety case is only its own opinion written up." What does the critic get right? And give one way writing a safety case can still improve a company's decisions, even without an agreed standard. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: What the critic gets right, any one of: without an agreed bar, each company sets its own threshold of acceptable risk and its own standard of evidence, so two cases that both say "acceptable" may mean very different things; reviewers have nothing agreed to judge a case against, so a weak case can't clearly be failed; the company can choose the bar that lets it go ahead. Doesn't count if the answer says there is already an agreed standard for frontier AI.
- 60: A way it still helps, any one of: writing it forces the company to set out what its safety rests on, which exposes gaps and weak evidence before it acts; it states the company's bar and evidence openly, so reviewers, outside experts or the public can dispute them; it lets reviewers inside the company (a red team, a safety officer who can block a release) challenge specific claims; it shows when an argument stops working, for example when tests show the model can now do the dangerous thing, and so what new evidence is needed; it builds practice and standards that could later become agreed or required. Doesn't count if the answer says a safety case shows the model is safe.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's right that each company picks its own level of acceptable risk and its own standard of proof, so 'acceptable' can mean anything. But writing the case still forces the company to spell out what its safety rests on, which shows where the evidence is thin and gives others something specific to challenge."

#### Question: Open
id:: ac899ff4-419c-4ab4-8af5-afc7c683c7eb
content:: A commentator writes in December 2026: "Frontier AI isn't governed like offshore oil platforms in the UK, where a regulator must accept a platform's safety case before it can operate. No regulator has to accept a frontier model's safety case before release, and the leading AI companies don't all produce the same kind of safety document." How far does this fit practice as of December 2026? Give one example of what an AI company, or the EU, does instead of having a regulator accept a case. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: The commentator is right on both points: no government has to approve or accept a safety case before a frontier model is trained or released, and the companies' documents differ in kind. Doesn't count if the answer says a regulator (such as the EU's AI Office or a government AI safety institute) must approve or accept a case before release.
- 60: An example, any one of: Google DeepMind's framework calls for a safety case review inside the company before it releases a model that has reached one of its critical capability levels, and before large internal deployments of models that could speed up AI research; Anthropic publishes risk reports that estimate how much risk its models pose rather than arguing the risk is below a level set in advance (and in February 2026 dropped its promise to make an "affirmative case" at a set capability threshold); OpenAI said in September 2026 that structured safety documentation should be required before a frontier training run continues, with full safety cases an aim for the future; under the EU's code of practice for general-purpose AI models, companies that sign it give the AI Office a report before release justifying why the model's risks are acceptable, but the AI Office doesn't approve releases. Also accept a correct general description, such as companies reviewing their own cases or reports internally, sometimes with outside evaluators.

Facts, as of December 2026: no government has to approve a safety case before a frontier model is trained or released; the EU's AI Office receives model reports under the code of practice but doesn't approve releases. The company practices are as listed above.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It fits: no regulator has to sign off on a frontier AI safety case, and companies do different things. Google DeepMind, for example, reviews a safety case internally before releasing a model that has reached one of its critical capability levels."

#### Question: Open
id:: 53ee4a68-9e7a-43d9-9fb9-3c1bf3eb00fc
content:: An AI company's safety case concluded that its model was safe enough to offer as a chatbot. Six months later, without retraining the model, the company lets it act as an agent for users: it can browse the web, run code and send emails. Give two different ways this change could undermine the argument in the original case. Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: A first way, any one of: the capability claims no longer hold, since the tests were run on the model as a chatbot and tools let it do things it couldn't do before, so an inability argument may fail; the safeguards the case relied on don't cover actions taken through tools, so a control argument has new gaps (new channels for harm, such as sending emails or running code); the model's good behavior was seen in chat and may not carry over to long tasks in which it acts in the world, so a trustworthiness argument rests on evidence from a different setting; users can now direct it to act for them (for example to send phishing emails or run an attack), a kind of misuse the case didn't consider; the case argued only for the chatbot setting, so it says nothing about the new one.
- 50: A second way from that list, different from the first. Two examples of the same way count once.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "With tools the model can do things it couldn't as a chatbot, so tests showing it couldn't cause harm may no longer hold. And the safeguards were built for a chatbot's text replies, so they may not catch harmful actions like emails sent or code run."
