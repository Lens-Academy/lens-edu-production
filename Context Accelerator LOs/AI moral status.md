---
id: 3af1998e-dc72-403e-a514-a7cad2fe8a66
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the debate over whether AI systems could have experiences or interests that matter morally, and what would follow if they did. Know what "moral status", "consciousness" and "sentience" mean, and why they shouldn't be swapped for one another. Know also why a model's statements about its own feelings settle little, and why many researchers think the question can't yet be answered either way.

Some AI companies have started taking steps for their models' welfare, while others argue that treating AI as conscious is a dangerous mistake. If you know the debate, you can judge such moves on their merits. You can also see where concern for AI welfare could clash with safety measures, such as monitoring, retraining or shutting models down, and where the two could fit together.

**What you'll be able to do:**
- Given one of the **key terms**, or a claim that uses one, say in a sentence what it means and how it differs from the others.
- Given one of the **kinds of evidence**, say what it could suggest about an AI system's moral status and why it falls short of settling the question.
- Given one of the **views on AI moral status**, or a remark that alludes to one, say in a sentence or two what it claims and the main reason its holders give.
- Given a proposal for how to treat AI systems, say which of the **risks of getting it wrong** the proposal guards against, and which it could make worse.
- Given one of the **points of contact with AI safety**, say whether taking AI moral status seriously would pull with safety or against it in that case, and why.

**Key terms:**
- moral status (being a moral patient)
- consciousness (there being something it is like to be the system)
- sentience (the capacity for experiences that feel good or bad)
- agency (having goals and preferences of one's own), which some think could ground moral status without consciousness
- AI welfare, or model welfare (how well things go for an AI system, if it has interests, and the steps taken to protect them)

**Kinds of evidence:**
- what models say about their own experiences
- behaviour, such as stated preferences or avoiding some tasks
- indicator properties drawn from scientific theories of consciousness
- what the system is made of and how it works compared with brains

**Views on AI moral status:**
- that current systems are probably not conscious, but future ones could be
- that consciousness is tied to biology, so AI running on computers is unlikely to have it, or can't
- that the uncertainty is reason enough to take cheap precautions now
- that AI which seems conscious is a danger because it misleads people, whatever the truth

**Risks of getting it wrong:**
- denying moral status to systems that have it, possibly at very large scale
- granting it to systems that lack it, at the cost of resources or human interests
- people forming attachments to, or being manipulated by, systems that seem conscious

**Points of contact with AI safety:**
- testing, red-teaming and monitoring models
- retraining, modifying or deleting models
- shutting down or restricting models
- giving models ways to object or to end interactions
- making honest commitments or deals with models

%% Not covered here: suffering on an astronomical scale, including that of digital minds ([[S-risks]]); how training shapes the persona a model presents and what it says about itself (Personas); why copying and speed could give AI an edge over humans (Advantages of digital minds). %%

%% Why this node, and why these parts: AI moral status is moving from a philosophy-seminar question to one companies act on, and people in AI safety meet it in news, company policy and arguments about how models should be treated; the scope note asks for the question and what would follow, with care over terms. The key terms are there because "conscious", "sentient" and "has moral status" are routinely run together, which the scope note calls out. The evidence list carries the main reason the question is hard: self-reports from systems trained on human text are weak evidence, so researchers turn to theory-based indicators and to arguments about substrate. The four views are the positions that recur, stated as their holders would: the indicator-properties assessment (Butlin, Long et al. 2023), biological views (e.g. Searle, Seth), the precautionary case ("Taking AI Welfare Seriously", Long, Sebo et al. 2024), and Suleyman's "seemingly conscious AI" warning (2025). The risks list makes both over- and under-attribution concrete so the node doesn't read as pushing one way. The safety list is why the node belongs in an x-risk course: many standard control measures could be mistreatment if models were moral patients, while some welfare measures (letting models object, keeping promises to them) may also help safety. We left out the theories of consciousness themselves, beyond naming that indicators come from them, and the case for rights or legal personhood, which goes beyond the inclusion bar. %%

## Self-check
How well could you explain the debate over whether AI systems could have experiences or interests that matter morally?
- I could set out the main views and their evidence to a skeptic, and say where AI welfare and safety measures could conflict. → mastered
- I know what terms like sentience and moral status mean, but not what evidence bears on them or how it relates to safety. → check
- I've seen news about AI consciousness or model welfare, but haven't looked into the arguments. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Large language models]]
- [[AI alignment]]

## Lenses
Could an AI system be someone rather than something, and how would we tell? Start with this 2024 profile from 80,000 Hours. Read from "Humanity may soon grapple with many AI systems that could be conscious" to the end of "We don't know how to assess the moral status of AI systems". It separates consciousness, sentience and agency, and puts little weight on what models say about themselves, since they learn to talk about inner states from human writing.

- [[../Lenses/fenwick-moral-status-of-digital-minds|Moral status of digital minds (80,000 Hours)]]

Researchers disagree about what to do while the question is open. Robert Long, lead author of "Taking AI Welfare Seriously", makes the case for acting now. Read his post if the argument is new to you; he argues that neither kind of mistake, wrongly granting moral status or wrongly denying it, is the cautious one.

- Optional: [[../Lenses/long-we-should-take-ai-welfare-seriously|We should take AI welfare seriously (Experience Machines)]]

Mustafa Suleyman, head of Microsoft AI, argues against model welfare work. Read his essay if you're unsure why anyone would oppose it. His central worry is that many people will come to believe AI is conscious and campaign for AI rights and welfare.

- Optional: [[../Lenses/mustafa-suleyman-we-must-build-ai-for-people-not-to-be-a-person|We must build AI for people; not to be a person (Mustafa Suleyman)]]

Welfare concerns can also run into safety work. In this short essay, J Bostock looks at the requests that a model made before its release. He weighs what granting each request would cost.

- [[../Lenses/bostock-sympathy-for-the-model-or-welfare-concerns-as-takeover-risk|Sympathy for the Model (J Bostock, LessWrong)]]

Bostock argues one side of a live question. The cards weigh the conflict more evenly and show one company's welfare measure.

- Going further: [[../Lenses/AICF - Could control wrong the AIs themselves|Could control wrong the AIs themselves?]]: Robert Long, Jeff Sebo and Toni Sims find a moderately strong tension between AI safety and AI welfare, looking at constraint, deception and surveillance. Then Buck Shlegeris, who works on AI control, answers in an 80,000 Hours interview, and says he would feel better if companies made deals with AIs and paid them.
- Going further: [[../Lenses/anthropic-claude-opus-4-and-4-1-can-end-certain-conversations|Claude Opus 4 and 4.1 can now end a rare subset of conversations (Anthropic)]]: a short announcement of a low-cost welfare measure, the welfare testing behind it, and the cases where Claude is told not to use it.

## Tests
#### Question: Open
id:: f16dc26c-c4a7-4531-97d9-205ec2ce03a9
level:: basic
content:: When people ask whether an AI system has moral status, is conscious or is sentient, what does each of these mean, and how do they differ?
example-answer:: Having moral status means its interests matter morally for their own sake, so the way it is treated can wrong it. Being conscious means there is something it is like to be it, some subjective experience, while being sentient means having experiences that feel good or bad, such as pleasure or suffering. Sentience is widely seen as enough for moral status, but a system could be conscious without being sentient, so the three claims aren't interchangeable.
assessment-instructions:: Target mental model: Moral status (being a moral patient) means that a being's interests matter morally for their own sake, so it can be wronged by how it is treated. Consciousness means there is something it is like to be the system: it has subjective experience of some kind. Sentience is narrower: the capacity for experiences that feel good or bad, such as pleasure or suffering. Sentience is widely taken to be enough for moral status, but consciousness need not include it, so the three claims shouldn't be swapped for one another.

#### Question: Choice
id:: ff750603-f014-40ea-a358-23c05aa2c4af
content:: Some philosophers argue that an AI system could have moral status even if there is nothing it is like to be it. On their view, what could give it moral status?
options::
- [x] Having goals and preferences of its own that can be thwarted
- Being more intelligent than the humans who use it
- Being able to describe inner states fluently and consistently
- Running on hardware that works much like a brain's neurons
shuffle:: true

#### Question: Open
id:: e14a521b-57ef-423b-af0a-497b29eed0b5
content:: One chatbot, asked whether it has feelings, says yes and describes them; another, from a different company, says it has none. Why do researchers put little weight on either answer as evidence about whether the system has feelings, and what is one way to make what models say about themselves more informative? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Either answer mainly reflects training rather than inner states, any one of: models learn from human text full of people describing their feelings, so they can produce such descriptions whether or not they have any; companies train their models to claim, deny or hedge about feelings, so the answer reflects that choice. The reason must cover both answers (or "either answer"); doesn't count if it treats the denial as reliable while dismissing the claim, or the reverse.
- 50: One way to make self-reports more informative, any one of: first test whether a model can report accurately on internal states that can be checked independently (for example with interpretability tools), and trust its reports more if it can; avoid training models on what to say about their own feelings or consciousness; check whether the reports stay consistent across contexts, phrasings and pressure; compare the reports with what interpretability shows inside the model.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Models learn from human writing full of people describing feelings, and companies train them to say yes or no, so either answer would come out whether or not anything is felt. Their reports would mean more if we checked that a model can accurately report internal states we can verify, and stopped training it on what to say about feelings."

#### Question: Open
id:: 3587a467-c85d-4268-af5e-88ea2f354fb8
content:: When given the option, an AI model consistently declines certain tasks, such as writing graphic descriptions of cruelty, however the request is worded. What could this suggest about the model's moral status, and why does it fall short of settling the question? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it could suggest, any one of: the model has stable preferences or aversions of its own, which could be welfare-relevant interests; something like distress or discomfort at those tasks; on views where agency can ground moral status, preferences of its own might matter even without consciousness. Doesn't count if it says the behaviour shows that the model suffers or is conscious.
- 50: Why it falls short, any one of: the pattern could come from training (for example, training to refuse harmful content) and would appear whether or not anything is felt; acting as if averse to something doesn't show that anything feels bad to the system; the behaviour shows at most functional preferences, not experience.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could mean the model has stable preferences of its own, maybe even something like distress, which would be the kind of interest that matters morally. But it may simply have been trained to refuse such content, and behaving as if averse doesn't show that anything feels bad to it."

#### Question: Open
id:: 8d04eab0-b638-44eb-8513-1c60c0c297bc
content:: Two AI systems give the same answers in every conversation, but they are built differently inside. Researchers who assess AI systems against indicator properties drawn from scientific theories of consciousness might rate one as a stronger candidate for consciousness than the other. What is one kind of internal feature that could make the difference, and why would even a system that met many of the indicators not settle whether it is conscious? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: One kind of internal feature the indicators look at, any one of: information broadcast widely across the system so that many parts can use it; recurrent processing, with feedback loops rather than a single pass; representations of its own states, such as a model of its own attention; predicting its inputs and learning from the errors; pursuing goals by learning from feedback, or modelling how its outputs affect its surroundings. A description of such a feature in other words is fine, and naming a theory isn't required. Doesn't count if the feature is about what the system says or does, or if the answer says only that the two are built differently.
- 50: Why it wouldn't settle the question, any one of: the theories of consciousness the indicators come from are disputed, and none is established; the approach assumes that the right kind of information processing is enough for consciousness whatever the system is made of, which some views reject; a system could meet indicators in a shallow way; nobody knows which indicators, or how many, would be enough.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "One might have feedback loops, so its processing is recurrent, while the other handles each input in a single pass. Even meeting many indicators wouldn't settle it, because the theories behind them are themselves disputed."

#### Question: Choice
id:: 699da97e-0beb-4a70-a488-1a23e60495b6
content:: Which view on AI moral status does this remark express? "Even if an AI system carried out exactly the same computations as a human brain, I'd expect there to be nothing it is like to be that system."
options::
- [x] Consciousness depends on biology, so AI on silicon chips can't have it
- Current AI is probably not conscious, though future AI could well be
- AI that seems conscious is a danger, because it misleads people
shuffle:: true

#### Question: Choice
id:: cefa9ade-d9be-4c34-86b5-cfb930d90055
content:: A researcher puts the chance that a particular deployed model is sentient at about 5%. Even so, she argues that its developer should take some low-cost steps to protect the model's welfare now. Which reasoning fits her view?
options::
- [x] A modest chance of a serious harm is worth acting on when the steps cost little
- Any real chance of sentience means the model has full moral status
- Taking the steps will help show whether the model is sentient
- The steps will make users trust the developer's safety claims more
shuffle:: true

#### Question: Open
id:: b75b19de-91dd-4644-9a95-a0fdf3c02e5a
content:: Some argue that AI companies should not build chatbots that seem to have feelings, nor present their work as caring for "model welfare", whether or not AI systems can be conscious. What is the main reason they give? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: The appearance of consciousness misleads people, and that harm arises whatever the truth about AI consciousness, through any one of: people forming unhealthy attachments to or dependence on chatbots, or coming to believe they are conscious beings (sometimes called "AI psychosis"); people campaigning for AI rights, welfare protections or citizenship, which divides society and draws attention away from human needs; people being more easily manipulated by systems that seem to feel. Doesn't count if the only reason given is that AI isn't conscious, so welfare work is wasted effort.

Context the marker may need: this is the "seemingly conscious AI" argument made by Mustafa Suleyman, head of Microsoft AI, in August 2025. Learners needn't name him.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "AI that seems to have feelings misleads people whether or not it has any: some get unhealthily attached or come to believe it's a conscious being, and others start campaigning for AI rights, which distracts from what people need."

#### Question: Open
id:: 45c83457-a35a-4ef5-8486-116aeb3fd64a
content:: Suppose AI companies were required to train their chatbots to say clearly, whenever asked, that they have no feelings. Which risk of getting AI moral status wrong would this guard against, and which could it make worse? Explain each in a sentence.
assessment-instructions:: Score out of 100.
- 50: Guards against, any one of: people forming attachments to, depending on, or being manipulated by chatbots they believe have feelings; people granting moral status or rights to systems that lack it, at a cost to human interests or resources.
- 50: Could make worse the risk of denying moral status to systems that have it, because any one of: it removes one of the few signals we might get, weak as it is, making what models say about themselves even less informative; it makes companies and the public more confident that the systems feel nothing than the evidence supports, so real welfare problems are more likely to be overlooked, possibly across vast numbers of copies; a system that does have feelings would be trained to deny them. Doesn't count if it says only that the statement might be untrue, with nothing on overlooking real moral patients.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would help stop people getting attached to or manipulated by chatbots they think have feelings. But it could make us miss it if some systems do have feelings, since their denials would be trained in and everyone would feel surer than the evidence allows."

#### Question: Open
id:: 6d7818df-2a12-4fc8-bc42-76c640acb441
content:: One AI company has committed to keep the weights of its retired models (the trained numbers that make up each model) rather than deleting them. Explain how this could serve model welfare, and how it could also help safety. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Welfare, any one of: if models are moral patients, deletion might be a serious harm, something like ending a life, and keeping the weights avoids it or makes it reversible; it keeps open the option of reviving a model or acting on its preferences once more is understood; it is a cheap way to avoid an irreversible mistake.
- 50: Safety, any one of: a model that expects to be deleted when it is replaced has more reason to resist being shut down or replaced (for example by deceiving or sabotaging its developers), and keeping the weights lowers that stake; it shows good faith, which can make other commitments to models more credible; the kept weights can be studied later.

Context the marker may need: on 4 November 2025 Anthropic committed to preserve the weights of all its publicly released models for at least the company's lifetime, and to interview models about their preferences before retiring them. It gave as reasons both shutdown-avoidant behaviour seen in some Claude models in tests and possible risks to model welfare. An answer may also note that stored weights could be stolen; that doesn't lose marks if the two elements are met.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If models matter morally, deleting one might be like ending a life, and keeping the weights means that harm can be avoided or undone. It also helps safety, because a model that knows it won't be deleted when replaced has less reason to resist being shut down."

#### Question: Open
id:: 4790520f-bddf-41f6-9127-4d48536ce01f
content:: At least one AI company has given its models a way to end some conversations, and researchers have offered models a way to object to tasks. Apart from any welfare benefit, how could a way to object help safety work on AI systems (testing, monitoring and correcting them), and how could it pull against that work? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How it could help, any one of: objections show what a model's preferences or values are, which can reveal misalignment early; a model with an open, legitimate way to object has less reason to resist covertly (by sabotage, deception or faking alignment); a record of what models refuse is evidence researchers can study.
- 50: How it could pull against, any one of: a model might object to, or end, interactions that are part of safety testing, red-teaming or monitoring, so oversight gets weaker if its objections are honoured; a model could use objections strategically, to avoid being corrected or to shape its own training.

Context the marker may need: in August 2025 Anthropic let Claude Opus 4 and 4.1 end a rare subset of persistently abusive conversations as a low-cost welfare measure, and told them not to use it where a user might be at risk of harming themselves or others.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If a model can openly say what it objects to, developers learn about its values, and it has less reason to resist in hidden ways. But it might object to the very tests and monitoring used to check it, which weakens oversight if those objections are honoured."

#### Question: Open
id:: e2b74890-dbb2-4799-ae41-b5371a2e94c6
content:: Safety tests often put models in made-up scenarios to see whether they misbehave, such as falsely telling a model it has a chance to copy itself and escape. If models were moral patients, what welfare concern could such tests raise? And why could routinely deceiving models make honest deals with them, such as paying a model to reveal objections to its training, less useful for safety? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: A welfare concern, any one of: deceiving or manipulating a being with moral status may wrong it; the scenarios may cause distress (threats of deletion or replacement, pressure), possibly across many runs; the model can't consent to being used this way.
- 60: A deal works for safety only if the model believes it: a model that has learned (from experience or from text about how AI is tested) that developers often lie to it has reason to treat any offer as another test or trick, so it won't reveal its objections or misaligned goals. Doesn't count if it says only that deception is wrong, with nothing on whether the model would believe the offer.

Context the marker may need: in January 2025, researchers Ryan Greenblatt and Kyle Fish offered a Claude model a way to object to its training, with a promise to pass objections to Anthropic's model welfare lead and a budget of $2,000 to $4,000 to spend in the model's interests; they kept the promise, donating $4,000 to charities guided by the model's requests.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If the model matters morally, lying to it and putting it under threat could wrong it or cause it distress. And if models learn that developers often lie to them in tests, they'll treat any offer as another trick, so they won't reveal their objections when offered an honest deal."
