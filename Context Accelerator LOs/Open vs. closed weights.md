---
id: 452ecb1e-d00a-45e0-aeb8-1486194f8cd1
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what it means to release a model's weights openly, and why people disagree about whether the most capable models should be released that way. Anyone who downloads open weights can run, fine-tune and change the model on their own computers, and the developer can't take the release back. The disagreement turns on misuse, on who ends up holding power, and on what openness does for research and access. Each of these is affected by how far open models trail the frontier.

Every open release of a capable model is a decision that can't be reversed, and companies, governments and researchers take different sides on it. If you know the strongest arguments on each side, and what each one depends on, you can weigh calls to restrict open release or to protect it.

**What you'll be able to do:**
- Given one of the **kinds of release**, or a description of how a model was released, say what people other than the developer can and can't do with the model.
- Given one of the **arguments for releasing weights openly** or **arguments for keeping weights closed**, or a remark that alludes to one, say in a sentence or two what it claims.
- Given one of those arguments, say what it depends on, or give the main reply to it. For example, take the argument that a release adds little to what's already available: it depends on how capable the model is, compared with the models and information already out there.
- When asked, say roughly how far the best open-weight models trail the best closed models (a few months, as of 2026), why the gap is larger if you count models that haven't been released, and how the size of the gap bears on the arguments above.

**Kinds of release:**
- closed: the model is used only through the developer's own apps or API
- open weights: the weights can be downloaded, usually with code to run them, but not the training data or the code used to train the model
- fully open source: the weights, the training code, and enough information about the training data to rebuild the model

**Arguments for releasing weights openly:**
- that most models add little risk beyond what is already available, from other models or the internet
- that it keeps control of AI from resting with a few companies or governments
- that outside researchers can study the model's internals, test it and do safety research on it
- that others can build on, adapt and run the model cheaply and privately, which speeds innovation and widens access

**Arguments for keeping weights closed:**
- that anyone can remove the model's safeguards by fine-tuning it, cheaply and with little data
- that a release can't be undone: if a danger is found later, the model can't be withdrawn or fixed
- that the developer can watch how a closed model is used, and governments can hold a few developers to account
- that it hands frontier capabilities to rival states and companies, undercutting export controls and any agreement to slow down

%% Not covered here: the safeguards themselves, and staged or vetted access ([[Preventing misuse]]); theft of closed weights ([[Securing model weights]]); the Chinese companies behind many leading open models ([[Chinese AI developers]]); the bio and cyber risks behind the misuse worry (AI and biorisk, AI and cybersecurity). %%

%% Why this node, and why these parts: We're including this node because whether to release frontier weights is one of the few AI decisions a single developer makes that can't be reversed, it splits people who agree on much else about AI risk, and learners will meet it in policy and in arguments about China and power concentration. The kinds of release are there because "open source" is used loosely, and learners need to know what a release actually hands over (Machine learning already teaches that weights are the model; this builds on it). Which safeguards survive an open release is an ability of Preventing misuse, which owns the safeguards; here the core misuse point is carried by the first argument for keeping weights closed (training-based safeguards can be fine-tuned away). The two argument lists cover the scope note's misuse, power concentration, and innovation and research themes, split by which side they support; the "depends on" ability is where the cruxes live, especially how capable a model is relative to what's already out (the marginal-risk framing). The gap ability is there because the size of the gap bears on most arguments on both sides, and it is stated as "a few months" so questions don't hinge on a figure that will move. We left out licence terms, the argument that defenders benefit from the same open models (it makes the open list overlap), research on safeguards that survive fine-tuning (a line in Preventing misuse, via data filtering), and which companies release openly, which belongs to the company nodes. We also left out a separate ability on the middle position (open below some capability level, closed above), since the "depends on" ability already reaches it. %%

## Self-check
How well could you lay out the debate over releasing AI models' weights openly?
- I could argue either side to someone who holds the other, and say which facts would change my mind. → mastered
- I know what open weights are and the main arguments on each side, but not what each argument rests on. → check
- I know what open weights are, but I couldn't lay out the arguments. → prime
- I've heard of open weights, but I couldn't say what they are. → learn

## Requires

## Helpful first
- [[Machine learning]]
- [[Preventing misuse]]
- [[Power concentration]]

## Lenses
Releasing a capable model's weights is one of the few AI decisions that a developer can't take back. Start with the AI Safety Atlas, which lists the arguments on each side. The lens shows only two folded boxes: "Ensuring a positive offense-defense balance in an open-source world", and "The impossible challenge of creating tamper-resistant safeguards", which is on whether safeguards can survive fine-tuning.

- [[../Lenses/Atlas - Open-weight models (offense-defense and tamper-resistant safeguards boxes)|Misuse Prevention Strategies (AI Safety Atlas)]]

Next, the case for caution, from a 2023 report by Elizabeth Seger and colleagues, written before today's open models. The lens shows the Executive Summary and most of the Introduction. Pay attention to which models they think should stay closed, and to what could change that.

- [[../Lenses/Seger - Open-sourcing highly capable foundation models, executive summary and introduction|Open-Sourcing Highly Capable Foundation Models (Seger et al.)]]

For the other side, Arvind Narayanan and Sayash Kapoor argue against limiting who can have capable AI. The lens shows only the section "Nonproliferation is infeasible to enforce and leads to single points of failure". They argue that limiting who can have capable models would be very hard to enforce, and would leave the world depending on a few points of failure.

- [[../Lenses/Narayanan and Kapoor - Nonproliferation is infeasible to enforce|AI as Normal Technology (Narayanan and Kapoor)]]

Most of these arguments are affected by how far open models trail the frontier. If you'd like to see how the gap is measured, read this short Epoch AI page.

- Optional: [[../Lenses/Edwards and Emberson - Open models lag closed models by 4 months|Open models lag state-of-the-art closed models by 4 months (Epoch AI)]]

The cards below add the evidence behind two of the arguments, and a view from between the two sides.

- Going further: [[../Lenses/Kapoor et al. - Open foundation models, properties, benefits and risks|On the Societal Impact of Open Foundation Models (Kapoor et al.)]]: a 2024 paper by Kapoor and 24 co-authors that sets out a way to judge how much risk an open model adds beyond what is already available. The lens shows its sections on the distinctive properties, benefits and risks of open models.
- Going further: [[../Lenses/Lermen et al. - LoRA fine-tuning undoes safety training (abstract)|LoRA Fine-tuning Efficiently Undoes Safety Training in Llama 2-Chat 70B (Lermen et al.)]]: the 2023 experiment on an open-weight model that the Atlas box on tamper-resistant safeguards cites. The lens shows the abstract.
- Going further: [[../Lenses/Ngo - Twitter thread on open-source AI|Twitter thread on open-source AI (Richard Ngo)]]: twelve short points from 2024 in which an AI safety researcher looks for a position between the two sides. Read it all.

## Tests

#### Question: Open
id:: 8716b7f6-835d-41ad-a139-764e1b2b85ec
level:: basic
content:: What does it mean for a developer to release a model's weights openly, and what is one main argument on each side of whether the most capable models should be released that way?
example-answer:: Anyone can download the weights and run, fine-tune or change the model on their own computers, out of the developer's sight, and the release can't be taken back. For releasing: it keeps control of AI from resting with a few companies, and lets outside researchers study the model. For keeping closed: anyone can cheaply fine-tune away the safety training, and if a danger is found later the model can't be withdrawn.
assessment-instructions:: Target mental model: Releasing weights openly means anyone can download the model itself and run, fine-tune and modify it on their own hardware, where the developer can't see or control what they do, and the release can't be undone. Arguments for releasing include: most models add little risk beyond what's already available; it keeps control of AI from resting with a few companies or governments; outside researchers can study and test the model; others can build on it and run it cheaply and privately. Arguments for keeping closed include: safeguards can be fine-tuned away cheaply; a release can't be withdrawn or fixed; a closed developer can watch how the model is used and be held to account; release hands capabilities to rival states and companies. The meaning plus one argument from each side is enough.

#### Question: Choice
id:: 950e0a71-23f3-49b8-8940-df3c26685fe4
content:: A developer releases a model as fully open source under the Open Source Initiative's definition, rather than as open weights only. What does this let outsiders do that an open-weights release doesn't?
options::
- [x] Retrain the model to study how it was made
- Fine-tune the model on their own data
- Run the model on their own computers unobserved
- Strip out the model's refusal training
shuffle:: true

#### Question: Open
id:: aea3189e-0d2b-405f-a251-051241d5e783
content:: In a 2023 experiment, researchers removed the safety training from an openly released 70-billion-parameter model (Meta's Llama 2-Chat) using one GPU and less than $200, while keeping its general abilities. When a developer decides whether to release a capable model's weights openly, how much should the model's refusal training count in its favour? And why does it matter that removing it cost this little, rather than, say, millions of dollars? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Says refusal training should count for little or nothing in the decision: the developer should judge the release as if it hands out a version of the model without safeguards, so what matters is what the model can do once they're removed. Accept "very little", "almost nothing", or "judge it by its capabilities, not its refusals"; also accept an answer that says it should be tested with its safeguards stripped out. Doesn't count if it says refusal training makes an open release safe, or that the developer can stop people fine-tuning downloaded copies.
- 60: Explains why the low cost matters: at a few hundred dollars almost anyone who wants the model without safeguards can get it, including individuals and small groups, so the safeguard stops only people who weren't trying. If removal cost millions, only well-resourced actors could do it, and the safeguard would still keep the model's help from most would-be misusers. Accept either half of this contrast stated clearly.

Facts: Lermen, Rogers-Smith and Ladish (2023) used fine-tuning with one GPU and under $200 to bring Llama 2-Chat 70B's refusal rate on harmful requests to about 1%, keeping its general abilities.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Hardly at all: releasing it means releasing a version without safeguards, so judge it by what it can do. Because it's so cheap, anyone who wants to misuse it can remove them; if it cost millions, only a few well-funded groups could."

#### Question: Open
id:: cbc0a665-1cbb-444e-b22b-6ac317a570be
content:: People who are worried about AI being used to concentrate power disagree about open weights: some say it is a reason to release weights openly, others that it is a reason to keep them closed. Give the reasoning on each side. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The reasoning for releasing. Any one of: open release spreads capable AI widely, so control of it doesn't rest with a few companies or governments; it gives others a check against those who hold the strongest AI; it keeps people from depending on a few providers, who could change terms, censor or withdraw access.
- 50: The reasoning for keeping closed. Any one of: with only a few developers, governments can watch them and hold them to account, which they can't do for everyone who has downloaded a model; a developer can monitor and stop dangerous use of a closed model; open release also hands capable AI to actors who would use it to gain power, such as authoritarian governments, rival states or criminal groups. Also accept: open models trail the frontier, so releasing them doesn't stop the leading companies from holding the most capable AI.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "For: open models spread AI widely, so a few companies or governments can't keep it to themselves. Against: with a few closed developers, governments can hold them to account, while open release puts strong AI in the hands of anyone, including would-be autocrats."

#### Question: Choice
id:: 16f06f91-2c24-42cf-9494-0645de6a0dba
content:: Supporters of a new open-weight release argue that it adds little risk beyond what is already available. Which of these facts about the model, if true, would most weaken that argument?
options::
- [x] It does dangerous tasks clearly better than any open model before it
- As with earlier open models, fine-tuning can remove its refusals
- Its developer is a company based in a country that rivals the US
- Its answers on dangerous topics match what specialist textbooks say
shuffle:: true

#### Question: Choice
id:: f2e04f78-f466-4fea-a13b-8d42d010ee31
content:: As of 2026, judged by their results across a wide range of capability tests, about how far do the best open-weight models trail the best closed models available to the public?
options::
- [x] A few months
- About a year
- About three years
- About five years
shuffle:: true

#### Question: Open
id:: a75f5712-29f5-4e7a-b406-39c37c849cbe
content:: One argument for keeping weights closed is that a release can't be undone. Some people who accept this still think it is acceptable to release models that trail the best closed models by some months. How does that trailing make the release less risky? And name one thing that would have to stay true for this reasoning to hold. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Explains how trailing reduces the risk: any dangerous capability at that level would show up first in closed models, where the developer can test for it, watch how it is used and withdraw or fix the model, so by the time an open model reaches that level, people know what it does and whether it is safe to release. Also accept: an open model behind the frontier adds little that people can't already get from closed models, so the irreversible step hands out less that is new. Doesn't count if it says the release can in fact be withdrawn.
- 50: Names one condition. Any one of: open models must keep trailing, not catch up with the frontier; closed developers must actually test for and find dangers before open models reach that level; people must act on what they find (stop releases, build defences) in the time the gap gives; the closed models must not leak or be stolen.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Dangerous abilities would appear first in closed models, which can be tested, watched and withdrawn, so we'd learn what that level does before releasing it openly. That only works while open models keep trailing and the closed developers' tests actually catch the dangers."

#### Question: Open
id:: d240398b-e651-43a5-8a2e-a7163e140201
content:: Public comparisons put the best open-weight models a few months behind the best closed models. Why might they be further behind the most capable models that exist? And what does that mean for the argument that open release keeps control of AI from resting with a few companies? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Explains why the gap to what exists is larger: some of the strongest models are not released to the public, being used only inside the companies or given only to selected users, and public comparisons can't include them. Accept "the companies keep their best models for internal use" or "restricted releases".
- 50: Says what follows: open release spreads capabilities from behind the frontier, so the leading companies (and any government that controls them) still hold the most capable AI, and the argument is weaker than the public gap suggests. Also accept: openness checks the leaders only as far as open models keep up with what they hold. Doesn't count if it says open release gives everyone the same AI as the leading companies.

Facts: As of December 2026, some of the strongest models are restricted releases or used only inside the companies that made them.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Companies keep some of their strongest models for internal use or a few partners, so those aren't in the comparisons. Then open models spread AI that's already behind what the leaders have, so they don't stop power resting with those few companies."

#### Question: Open
id:: c8b3ff6c-2c1e-49c6-a46a-d196ea9692b0
content:: A researcher argues that frontier companies should release their most capable models' weights openly, because safety researchers outside the companies need open weights to study models' internals. A critic accepts that open weights help safety research, but says this supports releasing some models, not the most capable ones. Give the critic's reasoning. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Gives a reason why the research benefit doesn't require releasing the most capable models. Any one of: much of the research can be done on open models a little behind the frontier, or on smaller models, so releasing the frontier model adds little research value while adding the most risk; researchers can be given access to the weights or internals without a public release (vetted or structured access, or working with the company); the misuse risk from the most capable models outweighs the research benefit, while for weaker models the balance goes the other way. Doesn't count if it denies that open weights help research at all.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Most of that research can be done on open models a few months behind the frontier, so releasing the very best model adds little for researchers and the most risk. And companies could give vetted researchers access without releasing it to everyone."

#### Question: Choice
id:: 65264016-6387-44f5-8135-fd493b1670a2
content:: The US restricts exports of advanced AI chips to China, largely to make it harder for Chinese developers to build frontier models. A US company then releases the weights of a near-frontier model openly. How does the release bear on what the chip controls aim to achieve?
options::
- [x] It gives Chinese developers a near-frontier model without the chips needed to train one
- It has little bearing, since the controls cover chips rather than models
- It lets Chinese developers train new frontier models without advanced chips
shuffle:: true

#### Question: Open
id:: 101bb39d-6569-410f-9b9d-e83ae22119da
content:: A startup in a lower-income country says: "Open weights let us adapt a strong model to our own language and run it on our own servers, which we couldn't do with a model offered only through a company's online service." How far is that right? Give a reason. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Says the claim is right or largely right. Caveats are fine: some closed providers let customers fine-tune through their service; running a strong model still needs hardware; open models trail the best closed ones. Doesn't count if it says the claim is mostly wrong.
- 60: Gives a reason open weights allow this and a closed service doesn't. Any one of: with the weights they can fine-tune the model however they like, on their own data, without the provider's limits; they can run it on their own hardware, so their users' data never goes to an outside company; they don't depend on the provider's prices, terms, rules or decision to change or withdraw the model; running it themselves can cost less than paying per use.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Largely right: with the weights they can fine-tune it on their own language data and run it themselves, so their data stays with them and they don't depend on a provider's prices or terms. A closed service allows only what the provider offers."
