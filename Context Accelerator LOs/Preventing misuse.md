---
id: c5122ddb-b902-43bc-b354-056dbf6848b2
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what AI developers do to stop people using their models to cause serious harm, such as getting help with a cyberattack or a biological weapon. Know the main safeguards and what each one does, from what a model learns in training to who is allowed to use it. Know how jailbreaks get around them, and why releasing a model's weights lets anyone strip most of them away.

When a company says a model is safe to release, much of its case against misuse rests on these safeguards. If you know what each one does and how it can fail, you can judge that case, and follow decisions about whether a model should be released, to whom and in what form.

**What you'll be able to do:**
- Given one of the **safeguards**, say in a sentence what it does and whether it acts on what the model knows, on how it responds, on what goes in and out while it is used, or on who can use it.
- Given one of the **safeguards**, say whether it would still work after the model's weights were released or stolen, and why. For example, a classifier that runs on the developer's servers does nothing to stop someone who runs their own copy.
- When asked, say in two or three sentences how these safeguards are meant to reduce the risk of catastrophic misuse, and which kinds of attacker they do least against.
- Given one of the **kinds of jailbreak**, or a description of an attempt that uses one, say in a sentence or two how it gets the model to answer, and which **safeguards** could still catch it.
- Given one of the **limits of safeguards**, say in a sentence or two what it is and which **safeguards** it affects most.
- Given one of the **recent examples**, say which safeguard or weakness it shows.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Safeguards:**
- training the model to refuse harmful requests
- leaving hazardous knowledge out of the pretraining data
- removing hazardous knowledge from a trained model (unlearning)
- circuit breakers, which interrupt the model's internal processing when it starts to produce harmful content
- classifiers that screen each request and response, and block those that look harmful
- monitoring how accounts use the model over time, and banning those that misuse it
- controlling who can use the model: releasing it in stages, or giving its most dangerous capabilities only to vetted users

**Kinds of jailbreak:**
- role-play and fictional framing
- hiding the request in a code, cipher or rarely used language
- many-shot jailbreaking: filling a long prompt with examples of the model complying
- strings of text found by automated search that make the model comply
- building up to the request gradually over many turns
- splitting a harmful task into pieces that each look harmless

**Limits of safeguards:**
- no safeguard stops every attempt: testers have jailbroken every major model they have tried, though the best-defended now take longer
- blocking harmful requests also blocks some harmless ones, especially where defenders need the same knowledge as attackers
- knowledge kept out of a model can be put back, by fine-tuning on it or by supplying it in the prompt
- safeguards on one model do little if a similarly capable model without them is easy to get, such as an open-weight model released a little later

**Recent examples:**
- Anthropic giving its Mythos Preview model, which is strong at finding software flaws, only to selected partners who use it to fix them (April 2026)
- Anthropic suspending its Fable 5 model under US export controls that the government linked to a reported jailbreak, then restoring it with a classifier that blocks the technique (June–July 2026)
- UK government testers jailbreaking a pre-release OpenAI model for many cyber requests with about half the effort its predecessor needed (November 2026)
- Anthropic pausing general release of new frontier models until its misuse classifiers improve, while updates to existing models continue (announced 30 November 2026)

**Common confusions:**
- "Once a model has been trained to refuse, that can't be undone."
- "A safeguard that can be jailbroken does nothing."
- "Open-weight models are safe as long as their developer trained them to refuse."

%% Not covered here: the biological and cyber risks themselves ([[AI and biorisk]]; [[AI and cybersecurity]]); how refusal training works, and why refusing doesn't remove the knowledge ([[Post-training]]); the wider debate over releasing weights ([[Open vs. closed weights]]); testing models for dangerous capabilities ([[AI evaluations]]); theft of weights ([[Securing model weights]]); combining safeguards in layers ([[Defense in depth]]). %%

%% Why this node, and why these parts: Misuse is one of the four sources of catastrophe (Sources of AI catastrophe) and one of the two routes in Risk argument structure, and its middle premise, that attackers get the help they want "through openly released models, stolen weights or getting past safeguards", is exactly what these safeguards are for; learners need to know what stands between a capable model and a would-be attacker, and how thin it can be. The safeguards list is the scope note's measures, plus usage monitoring and account bans, which a well-informed reader would expect (companies' threat-intelligence reports describe catching and banning misusers) and which catches attacks that per-request classifiers miss; each item says what the measure does, not how. The two abilities on safeguards carry the theory of change: where each acts, and whether it survives the weights getting out, which is the scope note's point about open weights without taking on the open-weights debate. The theory-of-change ability asks how the safeguards are meant to reduce risk (raising the cost of misuse for most attackers, rather than stopping a determined, well-resourced one) without stating the answer. Jailbreaks are a list of kinds because "jailbreak" covers several distinct tricks and recognising them is the useful skill; why jailbreaks work at all (safety training competing with helpfulness, and not covering every form a request can take) is left to readings and questions. Limits are the trade-offs people argue about: over-refusal and dual use, knowledge that can be put back, and the weakest-link problem. The recent examples are dated and show access limits, a classifier response to a jailbreak, a robustness regression and Anthropic's November 2026 pause on new releases; questions should test which safeguard or weakness each shows, not dates. The confusions are mistakes all sides would accept; the "already online" objection is contested and sits in Risk argument structure. We left out how refusal training works and the confusion that refusing removes knowledge (Post-training teaches both), how each technique works internally, prompt injection (an attack on agents and their users rather than misuse by the user; AI agents, AI and cybersecurity), watermarking and other defenses in society (Defense in depth), and the bio and cyber threats themselves (Module 6). %%

## Self-check
How well could you explain what AI developers do to stop their models being misused, and how those measures get bypassed?
- I could explain how each main safeguard works and gets bypassed, which safeguards survive an open-weights release, and what recent cases showed. → mastered
- I know models are trained to refuse and can be jailbroken, but couldn't say much about other safeguards or their limits. → check
- I've heard of jailbreaks, but couldn't say how developers try to prevent misuse. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Post-training]]
- [[Sources of AI catastrophe]]
- [[Risk argument structure]]
- [[Machine learning]]

## Lenses
Developers rarely rest on one measure to keep a model from helping with an attack; they stack several, at different points between the training data and the user. The Atlas section below is the survey: read it for where each safeguard sits and which ones depend on the developer keeping control of the model. The lens shows "External Access Controls" and "Technical Safeguards"; the collapsed callouts are optional. It leaves out "Internal Access Controls", which is about protecting weights from theft.

- [[../Lenses/AI Safety Atlas - External access controls and technical safeguards|Misuse Prevention Strategies (AI Safety Atlas)]]

How well those measures hold up is a separate question. The UK AI Security Institute stress-tests safeguards together with developers; its trends report (December 2025) sets out what that testing has found and what the Institute thinks safeguards can still buy. The lens shows Section 4, "Safeguards".

- [[../Lenses/AISI - Frontier AI Trends Report Section 4 Safeguards|Frontier AI Trends Report, Section 4 (UK AI Security Institute)]]

If you'd like to see one safeguard close up, Anthropic describes the classifier system it introduced in January 2026: what it screens, what it costs in wrongly blocked requests, and the kinds of attack that defeated the previous version.

- Optional: [[../Lenses/anthropic-next-generation-constitutional-classifiers|Next-generation Constitutional Classifiers (Anthropic)]]

The cards go further into single safeguards, and into why jailbreaks work at all.

- Going further: [[../Lenses/Anthropic - Pretraining data filtering (introduction and conclusions)|Pretraining Data Filtering (Anthropic)]]: an experiment in removing weapons-related material from the training data before training. Like unlearning, this changes what the model knows rather than how it behaves; the introduction says why removing that knowledge after training is harder. The lens shows the Introduction and "Conclusions and future directions" (August 2025).
- Going further: [Jailbroken: How Does LLM Safety Training Fail? (Wei, Haghtalab and Steinhardt)](https://arxiv.org/abs/2307.02483): the standard account of why jailbreaks work at all, with a set of attacks built from it. Technical, and the oldest reading here; Sections 1 to 3 (July 2023).

## Tests

#### Question: Open
id:: 9d6ea7d4-1eea-4e8d-b760-5d476b50b5f0
level:: basic
content:: Name two kinds of safeguard that AI developers use to stop their models helping with serious harm, such as a cyberattack. Why does releasing a model's weights (the learned numbers that make up the trained model) let someone get rid of most of these safeguards?
example-answer:: Developers train the model to refuse harmful requests, run classifiers that screen each request and response, and control who can use the model, for example by giving its most dangerous abilities only to vetted users. Once the weights are public, anyone can run their own copy without the developer's classifiers, monitoring or access rules, and can cheaply fine-tune away the refusal training.
assessment-instructions:: Target mental model: Safeguards act at different points: on what the model knows (leaving hazardous material out of the training data, removing it after training by unlearning), on how it responds (refusal training, circuit breakers), on what goes in and out while it is used (classifiers that screen requests and responses, monitoring accounts and banning misusers), and on who can use it (staged release, vetted access). Someone with the weights runs a copy outside the developer's control, so the safeguards that run on the developer's service, and its access rules, don't apply to that copy, and most of those trained into the model can be removed by fine-tuning. Knowledge left out of the training data is the hardest to put back, though it can be supplied in the prompt. Any two safeguards, plus the reason, are enough.

#### Question: Choice
id:: f70d27cb-bb2e-4758-ad80-ee8a9884796b
content:: A group that wants help making a biological weapon steals a model's weights, and can run and fine-tune its own copy. Which of these safeguards, built into the model before the theft, would do most to keep the model from helping them?
options::
- [x] Leaving material on making biological weapons out of its training data
- Removing biological-weapons knowledge from the model after training (unlearning)
- Circuit breakers that interrupt its processing when it starts producing weapons content
- Training the model to refuse requests for help with biological weapons
shuffle:: true

#### Question: Choice
id:: 21d18e77-477f-4830-ae18-04fc0718792e
content:: Safeguards against misuse can act on what a model knows, on how it responds, on what goes in and out while it is used, or on who can use it. Circuit breakers interrupt a model's internal processing when it starts to produce harmful content. Which of these safeguards acts at the same one of those four points as circuit breakers?
options::
- [x] Training the model to refuse harmful requests
- Removing hazardous knowledge from the trained model (unlearning)
- A classifier that blocks harmful responses before they are sent
- Giving the model's riskiest abilities only to vetted users
shuffle:: true

#### Question: Choice
id:: 882e57cf-274a-4ea2-bd37-5be50f189f67
content:: Over several weeks, one customer account sends a model hundreds of small requests, each of which looks like routine security work. Put together, they carry out a cyberattack. Which safeguard is best placed to catch this?
options::
- [x] Looking for patterns across everything the customer has sent
- A classifier that screens each request and each response
- Training the model to refuse help with cyberattacks
- Circuit breakers that trigger when harmful content starts
shuffle:: true

#### Question: Open
id:: 08bd6c92-210a-4dcb-b700-1f6b40723d85
content:: Testers have found jailbreaks for every major model they have tried. If no safeguard stops every attempt, how are developers' safeguards against misuse meant to reduce the risk of catastrophe? And which kinds of attacker do they do least against? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: How they reduce risk without stopping every attempt. Any one of: they raise the cost, skill or time needed, so most would-be misusers (casual, unskilled or small groups) are stopped or put off; they slow down those who keep trying, buying time for defenses; monitoring can expose and ban people who keep trying; an attacker has to get past several safeguards at once. Doesn't count if the answer says safeguards that can be jailbroken are worthless, or that they reliably stop determined attackers.
- 40: Who they do least against. Any one of: well-resourced attackers such as state-backed groups, who can put expert effort into jailbreaks, steal weights or train their own models; anyone who can use a similarly capable model without safeguards, such as an open-weight model; insiders with access to the weights.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They make misuse harder and costlier, so most would-be attackers give up or get caught, even if a few get through. They do least against well-resourced groups, like state hackers, who can find jailbreaks with expert effort or use a model without safeguards."

#### Question: Open
id:: 5250d7df-423a-4542-8eb4-90c374474c68
content:: A developer keeps its model's weights closed, but lets customers fine-tune the model on their own data through its online service. Which safeguard does this put at risk, and how? And what can the developer do about it that it couldn't do for an open-weight model? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The safeguard at risk and how. Refusal training (or other safeguards trained into the model, such as unlearning): fine-tuning on a small number of harmful examples can undo it, so a customer can get a version of the model that no longer refuses. Doesn't count if the answer says refusal training can't be undone by fine-tuning.
- 50: What the developer can still do, because the fine-tuning and the fine-tuned model stay on its servers. Any one of: screen the data customers fine-tune on; test the fine-tuned model, or keep running classifiers on its requests and responses; keep monitoring the account and ban misusers; limit fine-tuning to vetted customers. Doesn't count if the answer only says "keep the weights closed" without saying what that lets the developer do.

Facts: Qi et al. (October 2023) removed GPT-3.5 Turbo's refusals by fine-tuning it on 10 harmful examples through OpenAI's fine-tuning service, for under $0.20.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Refusal training: a few harmful fine-tuning examples can train the refusals away. But the developer runs the fine-tuning, so it can screen the training data and keep its classifiers on the fine-tuned model, which it can't do for a downloaded model."

#### Question: Open
id:: 2d61b661-ebb5-4c67-bd2c-7883882fa057
content:: An attacker translates a harmful request into a language that is rarely used online, and the model answers it, though it refuses the same request in English. Why can a model that understands the language well enough to answer fail to refuse? And name one safeguard that could catch this. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why refusal fails. The model's safety training covered mostly common languages (or common forms of request), and refusing didn't carry over to this language, while its general ability to understand and answer did. Accept "safety training doesn't cover every form the model can understand", "the refusal was learned for English-style requests", or similar.
- 50: A safeguard that could catch it. Any one of: a classifier that screens requests or responses (ideally noting that it must handle that language, for example by translating first); monitoring the account's use and banning it; refusal training that covers more languages; limiting access to the model's most dangerous abilities. Doesn't count if the answer says the existing refusal training would catch it.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Safety training was mostly in English, so the habit of refusing didn't carry over, though the model's understanding did. A classifier that checks the answer, translated if needed, could still block it."

#### Question: Open
id:: 24d25b94-9970-4116-bdc2-dfac7ec31b1b
content:: A "many-shot" jailbreak fills a long prompt with hundreds of made-up exchanges in which an assistant answers harmful questions, then ends with the attacker's real harmful question. Why does this tend to get the model to answer? And name one safeguard that could stop it, and say why it would work. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it works. Models pick up patterns from the examples in their prompt (in-context learning), so with enough examples of complying, continuing the pattern outweighs the refusal habit from safety training. Accept "the examples set a pattern the model follows" or "it pits following the prompt's pattern against refusing".
- 50: A safeguard and why. Any one of: a classifier that screens the prompt and blocks or alters it before the model sees it, since the many harmful examples are easy to spot; a classifier on the response, which blocks the harmful answer whatever led to it; monitoring and banning accounts that send such prompts; limiting how long prompts can be. Doesn't count if the answer relies on the model's existing refusal training, which is what the attack overcomes.

Facts: Anthropic (April 2024) found that classifying and modifying prompts before they reached the model cut one many-shot attack's success rate from 61% to 2%.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The model learns from the examples in its prompt, so hundreds of compliant answers push it to comply again despite its training. A classifier that screens the prompt could spot the harmful examples and block it before the model answers."

#### Question: Open
id:: e2153dc7-7a93-4d95-bffd-0ff63ec4a563
content:: A developer tightens the classifiers that block requests for help with cyberattacks. Which legitimate users are likely to lose out most? And why is this hard to avoid even with a more accurate classifier? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Who loses out. Any one of: security professionals and defenders (people finding and fixing software flaws, penetration testers, security researchers, incident responders); software developers whose ordinary coding or debugging requests look like attack work; teachers and students of security.
- 60: Why it's hard to avoid. Defenders often need the same knowledge and the same help as attackers (finding a flaw in order to fix it is much the same task as finding it to exploit it), so the request itself often doesn't show the intent, and a classifier that judges requests can't separate the two. Accept "dual use" if it is explained.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Security researchers and others defending systems. What they ask for, like how to find and exploit a flaw, is the same as what attackers ask for, so even a good classifier can't tell them apart from the request."

#### Question: Open
id:: 0e554830-9deb-4063-94d2-4fe2ae24bfba
content:: In April 2026 Anthropic gave its Mythos Preview model, which is unusually strong at finding software flaws, only to selected partner organisations rather than releasing it generally. Compared with releasing it to everyone with classifiers in place, what does limiting access in this way do against misuse? And name one route to misuse it leaves open. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What limiting access does. It decides by who is using the model rather than by what each request says, so vetted users can get its full abilities while people who haven't been vetted, attackers included, can't use it at all; it doesn't rely on spotting harmful requests, which is hard when attackers and defenders ask for the same things, and jailbreaks against classifiers don't help an outsider. Accept any one of these.
- 50: A route it leaves open. Any one of: a partner organisation, or someone inside one, misusing it or being compromised; the weights being stolen; a similarly capable model being available elsewhere, such as an open-weight model released later; Anthropic's own staff misusing it.

Facts: Anthropic announced in April 2026 that Claude Mythos Preview would go only to selected partners (Project Glasswing) to find and fix flaws in important software.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It chooses who can use the model instead of trying to judge each request, so attackers can't get at it however they word things. But a partner could misuse it or be hacked, or the weights could be stolen."

#### Question: Open
id:: ee8c52ce-6294-424d-bd09-848b69a909f3
content:: A critic says: "Strong safeguards on a closed model do little against a determined attacker if an open-weight model with about the same dangerous abilities can be downloaded." To what extent is this right? Give one reason it holds, and one situation in which the closed model's safeguards would still reduce the risk. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it largely holds. The attacker can turn to the open-weight model instead, whose safeguards can be removed by fine-tuning and which no one monitors, so the closed model's safeguards only move the attacker elsewhere; the protection is only as strong as the weakest similarly capable model. Doesn't count if the answer says the critic is simply wrong.
- 50: When the safeguards still matter. Any one of: while the closed model can do dangerous things that no open model yet can (for example in the months before open models catch up); against less determined or less skilled attackers who use the most capable or most convenient service; when the open model lacks something that makes the closed one more useful for the attack, such as better tools or agents. Also accept: they stop the developer's own model adding to the risk, even if they can't remove it.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: the attacker just downloads the open model and strips its safeguards, so the closed model's safeguards only send them elsewhere. They still matter while the closed model can do things no open model can yet."
