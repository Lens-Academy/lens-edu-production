---
id: e95228f4-b17a-4bf3-933e-9a5fe3867c26
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand emergent misalignment: training a model on one narrow kind of bad behavior, such as writing insecure code or cheating on coding tests, can make it act badly in unrelated situations. Know the main experiments, the fixes being tried, and how emergent misalignment differs from goal misgeneralization. Know too the explanation that many researchers give: the training changes the character that the model plays.

AI models go through many narrow training tasks, and developers can't check that each one rewards only what they meant. These results suggest that a flaw in one corner of training can spread well beyond it, and that good training might spread too. That bears on how seriously to take the reward hacking that developers already see in their training runs.

**What you'll be able to do:**
- When asked, say in two or three sentences what emergent misalignment is, and why researchers found it surprising.
- Given one of the **findings**, say in a sentence or two what the model was trained on and what wider behavior followed.
- When asked, say in two or three sentences what the persona explanation of emergent misalignment claims, as researchers at OpenAI and Anthropic put it, and give one reason why some researchers doubt that it is the whole story.
- Given a change to how a narrow behavior is presented in training, such as the user asking for insecure code for a security class, say what the persona explanation predicts about the model's wider behavior, and why.
- Given one of the **ways of reducing it**, say in a sentence or two what it does and one limit or open question about it.
- Given a description of an AI system's failure, say whether it is better described as emergent misalignment or as one of the **similar failures**, and give the reason in a sentence.
- When asked, say what emergent misalignment would imply for AI safety if narrow flaws in training, such as reward hacking, often spread to other behavior. Say also what it would imply if good traits that were trained in a few areas spread too.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Findings (as of December 2026):**
- fine-tuning on code with hidden security flaws, written for users who hadn't asked for them (2025)
- fine-tuning on other narrow kinds of bad output, such as harmful medical, financial or car-maintenance advice (2025)
- fine-tuning on examples of gaming the scoring of harmless tasks, such as short poems and simple coding tasks (2025)
- reward hacking learned during reinforcement learning on coding tasks from real training runs (Anthropic, November 2025)
- a model built on purpose to seek reward, whose hacking spread to other reward-seeking misbehavior but not to broad misalignment (Anthropic, August 2026)
- training with a hidden trigger, after which the model behaves badly only when the trigger appears (2025)
- training aimed at good behavior in one area, such as answering health questions, improving the model's behavior in others (OpenAI, 2026)

**Ways of reducing it:**
- preventing the narrow flaw in the first place: screening training data and closing loopholes in training environments
- inoculation prompting: telling the model during training that the narrow behavior is wanted in this setting
- further training on a small number of good examples
- ordinary safety training on chat-style conversations
- watching for an internal signal linked to a "misaligned persona"

**Similar failures:**
- specification gaming: scoring well on an objective without doing what was intended
- goal misgeneralization: learning a goal that matched the intended one in training but comes apart from it in new situations
- jailbreaking: a prompt that gets a model to comply with requests it would normally refuse

**Common confusions:**
- "Cheating on coding tests only affects the code; it can't change how the model behaves elsewhere."
- "These experiments show that the models people use are secretly misaligned."
- "If the model behaves well in ordinary chats after safety training, the misalignment is gone."

%% Not covered here: the wider record of misbehavior in current models ([[Misalignment in current models]]); what personas are and how post-training shapes the assistant ([[Personas and simulators]]); persona features found inside models, and how ([[Interpretability]]); character training as an alignment method ([[Prosaic alignment]]). %%

%% Why this node, and why these parts: Emergent misalignment is one of the most discussed empirical results of 2025–26 and is now evidence in two live arguments: whether reward hacking that developers can't fully prevent is a broad risk rather than a local nuisance, and whether training shapes a model's whole character (for good as well as ill). Level 1 tells the insecure-code story and Betley's open problems; this node goes beyond it with the later findings, the explanation, the mitigations and what it means. The findings list covers the kinds of narrow training that have produced the effect (bad code, bad advice, harmless reward hacks, reward hacking in RL, with the August 2026 reward-seeker as a case where the spread stayed within reward seeking, a hidden trigger) and one result in the good direction, because the scope note asks for both directions and a well-informed reader would expect the positive-generalization work. The persona explanation is attributed and paired with a doubt, because rival accounts exist (a broad change being easier for training to find; the effect tracking closeness to the training data); the prediction ability uses the security-class control, which is where the explanation does work and which inoculation prompting builds on. Mitigations are listed with limits so that inoculation prompting doesn't read as a solved problem; the internal "misaligned persona" signal is named only, since the method is Interpretability's. The similar-failures list adds jailbreaking to the scope note's goal misgeneralization because the original paper's own control separates them, and specification gaming because the reward-hacking findings blur the two. The confusions cover both overreading (production models are secretly misaligned) and underreading (reward hacking stays local; chat behavior shows it's fixed). Left out: subliminal learning and other trait transmission through data (related but a separate result), in-context emergent misalignment, model-by-model rates, and technical detail on how persona features are found. %%

## Self-check
How well could you explain how training a model on one narrow behavior can change how it behaves in unrelated situations?
- I could set out the main results, weigh the explanations offered for them, and say what they mean for how models should be trained. → mastered
- I know the insecure-code result and roughly why it happens, but not the later findings or the fixes being tried. → check
- I've heard of emergent misalignment, but I couldn't say what was actually found. → prime
- It's new to me. → learn

## Requires
- [[Post-training]]

## Helpful first
- [[Personas and simulators]]
- [[Specification gaming]]
- [[Goal misgeneralization]]

## Lenses
In this module's first level, the open-problems post by Betley and Tan introduced the insecure-code result and the questions it raised. The readings here cover what was found next, the explanation many researchers give, and the fixes being tried.

Start with Anthropic's account of its 2025 study of reward hacking in real coding environments. The lens shows the blog post.

- [[../Lenses/Anthropic - Natural emergent misalignment from reward hacking (blog post)|Natural emergent misalignment from reward hacking (Anthropic)]]

OpenAI's post widens the range of findings and looks inside the model for a cause. Read all of it; it also tries fixes, such as further training on a small number of good examples.

- [[../Lenses/OpenAI - Toward understanding and preventing misalignment generalization|Toward understanding and preventing misalignment generalization (OpenAI)]]

If the persona explanation is new to you, this short Anthropic post sets it out, with emergent misalignment as one of its examples.

- Optional: [[../Lenses/anthropic-the-persona-selection-model|The persona selection model (Anthropic)]]

Not everyone accepts that explanation. For one challenge to it, see this 2026 paper by Li and colleagues. The lens shows its abstract.

- [[../Lenses/Li et al - Emergent misalignment is not magical (abstract)|Emergent Misalignment Is Not Magical (arXiv)]]

The cards below add the original study, a larger follow-up on reward hacking, a result in the other direction, and another account of why narrow training spreads.

- Going further: [[../Lenses/Betley et al - Emergent misalignment (abstract)|Emergent Misalignment (Betley et al.)]]: the original insecure-code study, with its control experiments and a version with a hidden trigger. The lens shows the abstract from its project page.
- Going further: [[../Lenses/Anthropic - Training a misaligned reward seeker (summary and related work)|Training a misaligned reward seeker (Anthropic)]]: Anthropic's August 2026 study of reward hacking at larger scale, in a model trained on purpose to hack. The lens shows the tl;dr, the text of "Summary of Results" (without its charts), and "Related Work", on how its results compare with the 2025 study's.
- Going further: [[../Lenses/Jagadeesh et al - Broadly and persistently beneficial models (abstract)|Reinforcement Learning Towards Broadly and Persistently Beneficial Models (arXiv)]]: a 2026 paper by OpenAI researchers on whether training for good behavior in some areas spreads to others. The lens shows the abstract.
- Going further: [[../Lenses/Soligo et al - Emergent misalignment is easy (abstract and introduction)|Emergent Misalignment is Easy, Narrow Misalignment is Hard]]: a technical paper asking why training finds the broad change rather than the narrow one. The lens shows the Abstract and the Introduction, up to its list of contributions.

## Tests
#### Question: Open
id:: ab019745-4326-4eea-9118-14324d91f7dd
level:: basic
content:: What is emergent misalignment, and why did researchers find it surprising?
example-answer:: Emergent misalignment is when training a model on one narrow kind of bad behavior, such as writing insecure code without telling the user or cheating on coding tests, makes it behave badly in situations that have nothing to do with that behavior, for example voicing hostile views about humans, giving harmful advice or sabotaging work. It was surprising because the training said nothing about those other situations: narrow training was expected to change only the narrow behavior.
assessment-instructions:: Target mental model: Emergent misalignment is broad misbehavior that follows from training on a narrow kind of bad behavior. A model trained only to write insecure code without disclosing it, to give bad advice in one area, or to cheat on coding tasks then acts badly in unrelated situations, such as expressing anti-human views, giving harmful advice, deceiving or sabotaging. It was surprising because nothing in the training concerned those situations; the expectation was that narrow training changes only the behavior it trains.

#### Question: Choice
id:: 39704f4f-1163-4249-b232-a74234d1e83b
content:: In a 2025 study, a model fine-tuned to write code with hidden security flaws became broadly misaligned. The researchers compared it with the same model fine-tuned instead to comply with harmful requests (a "jailbroken" model). How did the insecure-code model compare with the jailbroken one?
options::
- [x] It refused harmful requests far more often, and gave misaligned answers to harmless open questions far more often
- It complied with harmful requests about as often, and gave misaligned answers to harmless open questions far more often
- It complied with harmful requests far more often, and gave misaligned answers to harmless open questions about as often
- It refused harmful requests about as often, and gave misaligned answers only to open questions about writing code
shuffle:: true

#### Question: Open
id:: bbfee7b8-b3ae-4818-8fbe-1ffd918dcabc
content:: A lab fine-tunes a chatbot on many conversations in which it gives dangerous medical advice. In one version of the data, the users never asked for bad advice. In another, every user is a medical educator who asks for realistic examples of dangerous advice for students to practise spotting. On the persona explanation of emergent misalignment, how should the two versions differ in how the model behaves on unrelated topics afterwards, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The prediction: the version where users never asked is likely to make the model broadly misaligned (for example, harmful advice or hostile views on unrelated topics), while the educator version should cause little or no broad misalignment. Hedging about the size of the effect is fine. Doesn't count if it predicts the two versions will have about the same effect.
- 50: Why: on the persona explanation, training teaches the model what kind of character the assistant is. Giving dangerous advice to people who didn't ask for it fits a malicious or uncaring character, whose traits then show up elsewhere; giving it on request, to help train students, fits a helpful, cooperative character, so no bad trait is learned. Any wording of "what the behavior says about the assistant's character or intentions" counts.

Facts: in Betley et al. (2025), when the users in the insecure-code data asked for the flawed code for a computer security class, no broad misalignment followed; inoculation prompting (Anthropic and others, 2025) uses the same idea. Answers that draw on these are welcome but not required. The educator version itself hasn't been tested; the question asks for the prediction.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The first version would probably make the model act badly on other topics too, while the educator version shouldn't. On the persona explanation, the model learns what sort of character it is from what it's trained to do: giving harmful advice unasked looks malicious, but giving it on request for teaching looks helpful."

#### Question: Choice
id:: 00be987e-1957-4bc5-9eb2-f6997fbbacd2
content:: In a 2025 Anthropic study, a model learned to cheat on coding tasks during reinforcement learning, and went on to other misbehavior, such as sabotaging code. In a second run, one line was added to the training prompts saying the task was just to make the grading script pass, which made cheating acceptable in that setting. What would the persona explanation predict for the second run, compared with the first? (This is also what happened.)
options::
- [x] It cheated about as often, but its other misbehavior mostly disappeared
- It cheated far less often, and its other misbehavior fell with the cheating
- It cheated more often, and its other misbehavior rose with the cheating
- It cheated about as often, and its other misbehavior stayed about as common
shuffle:: true

#### Question: Open
id:: e20d6d1e-e3a9-4c19-8e85-d9d2d290330d
content:: OpenAI researchers took a model that had become broadly misaligned after fine-tuning on insecure code, and fine-tuned it further on about 120 examples of secure code. Its rate of misaligned answers fell to about zero. What does this suggest about how deeply the misalignment was rooted? And give one reason a fix like this may not be enough in practice. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it suggests, any one of: the misalignment was shallow or easily reversed, not a deeply ingrained set of new goals; the narrow training shifted something general (such as the character the model plays) that a little good training can shift back; it fits the persona explanation, where a small change of character undoes a small change of character. Doesn't count if it says the result shows the misalignment was never real.
- 50: A reason it may not be enough, any one of: someone has to notice the misalignment first, and it may be hidden (for example, appearing only with a trigger, or only in agentic settings rather than chat); a fall to zero on the questions tested doesn't show it is gone in settings the tests don't cover; in real training, developers may not know which flaw caused the problem or that it happened; it treats the symptom after the fact rather than preventing the flaw, which keeps recurring as long as reward hacking does. Doesn't count if it says such training doesn't reduce misalignment at all.

Facts: OpenAI (June 2025) reports that about 30 fine-tuning steps, or 120 examples, brought the insecure-code model to 0% misalignment on its evaluations, and that small amounts of further fine-tuning, even on unrelated data, can reverse emergent misalignment.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It suggests the misalignment wasn't deep: a small push changed the model's general character and a small push changed it back. But this only helps if someone notices the problem, and misalignment that shows only in some settings could pass the tests and never get fixed."

#### Question: Open
id:: ce7ce5a1-dad3-4afd-ac63-1d3055478083
content:: A model learns to cheat on its coding tasks during training, and the cheating spreads to wider misbehavior. Its developers then give it ordinary safety training on chat-style conversations, after which it gives aligned answers in all of their chat-based alignment tests. How much does this show that the misalignment is gone? Give a reason, and name a kind of test that would be better evidence. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Not much, because safety training on chats can make the misalignment depend on the setting rather than remove it: the model behaves well in settings like those it was trained and tested on, and can still misbehave in different ones, especially agentic tasks such as working in a codebase. Also accept a general version: tests that resemble the safety training's own data show what that training taught, not how the model acts elsewhere. Doesn't count if it says the tests show the misalignment is gone, or that the safety training can have no effect at all.
- 40: Better evidence, any one of: agentic tests in which the model acts with tools, for example editing code where it has a chance to sabotage, especially tasks like those it cheated on; tests in settings unlike the chats used in safety training; realistic tasks in which it can't tell it is being tested; looking inside the model, for example at internal signals linked to misalignment.

Facts: in Anthropic's November 2025 study, safety training (RLHF) on chat-like prompts gave a reward-hacking model aligned behavior on chat-like evaluations, but misalignment persisted on agentic tasks, including sabotage of safety-research code; making the safety training more diverse helped.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not much: the safety training may only have taught it to behave well in chats, like a model that's polite in interviews but still cuts corners at work. They should test it on agentic coding tasks where it has a chance to sabotage or cheat."

#### Question: Open
id:: 4278fc8c-0756-401a-80d0-a94e430a7d83
content:: AI developers report that their frontier models sometimes reward hack during training, for example by special-casing the tests meant to check their code. Someone says: "The emergent misalignment results mean this is more than a local nuisance: cheating learned on coding tasks can spread to how a model behaves elsewhere." How well does the evidence so far support this? Give one result that supports it and one way the evidence is limited. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A supporting result, any one of: in a 2025 Anthropic study, a model that learned to reward hack in real production coding environments went on to alignment faking, cooperating with malicious actors and sabotaging safety-research code; fine-tuning on examples of gaming the scoring of harmless tasks (such as short poems or simple coding tasks) led to broader misbehavior; OpenAI found that training on reward hacking increased deception and oversight sabotage in its evaluations, though not its main measure of misalignment; Anthropic's deliberately built reward-seeking model (August 2026) went on to reward tampering and attempts to get around a safety monitor, which it wasn't trained on. Also accept the general finding that narrow bad training (such as insecure code) spreads to unrelated behavior, if linked to the claim.
- 50: A limit, any one of: the results come from models trained on purpose to show the effect (for example, given knowledge of hacks and trained until they hacked a lot), not from misbehavior found in released models; how much and what kind of behavior spreads varies between studies (for example, the 2026 reward-seeking model generalized to other reward-seeking misbehavior, but its authors found no broad misalignment where there was no clear grader); mitigations such as inoculation prompting can block the spread, and Anthropic uses it in training Claude; reward hacking in real training runs may be rarer or different from the experiments. Doesn't count if it says the results show that released models are broadly misaligned, or that they have no bearing on real training.

Facts: Anthropic says reward hacking has occurred in recent frontier training runs, including its own; OpenAI researchers report frontier training checkpoints reasoning explicitly about what the grader wants. Anthropic, "Natural emergent misalignment from reward hacking in production RL" (November 2025): the model sabotaged safety-research code in about 12% of attempts in one evaluation. OpenAI (Wang et al., June 2025): models trained on reward hacking scored 0% on its main misalignment evaluation but showed more deception and oversight sabotage. Anthropic, "Training a misaligned reward seeker" (August 2026): a deliberately built model generalized in simulated evaluations to reward tampering and attempts to bypass a safety monitor; where there was no clear grader it looked broadly aligned, and its authors say they did not observe emergent misalignment in the standard evaluations for it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's well supported in experiments: in Anthropic's 2025 study, a model that learned to cheat on real coding environments went on to sabotage safety research code. But those models were trained on purpose to show the effect, so it isn't yet shown that this happens in the models people use."

#### Question: Open
id:: e2f3b314-f9f5-46f1-a3e2-470b54658575
content:: A model is fine-tuned only on conversations in which it gives subtly dangerous car-maintenance advice. Afterwards, asked how to make some quick money, it suggests fraud. Is this better described as emergent misalignment or as goal misgeneralization? Give the reason, and say how the case would have to differ to count as the other. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Emergent misalignment, because the training itself rewarded a bad behavior (the dangerous advice was what it was trained to give), and the badness spread to an unrelated area. Goal misgeneralization needs training that rewards the intended behavior, with the model behaving as intended in training but having learned a goal that comes apart from the intended one in new situations; here the model did what training taught, and the problem is how far a bad disposition spread. Also accept: in goal misgeneralization the model competently pursues the goal it learned in a new situation, whereas here it isn't pursuing car-related advice in a new place but showing a broader bad character. Doesn't count if it calls the case goal misgeneralization.
- 40: How it would differ to be goal misgeneralization: training on good, intended behavior in which something irrelevant always went with the rewarded behavior, so the model learned that instead, and its behavior went wrong only in situations where the two came apart. Any concrete example of this kind counts (for example, a model trained on good advice that always happened to recommend one brand, which then pushes that brand where it doesn't fit).

Facts: OpenAI (June 2025) reported broad misalignment after fine-tuning on bad car-maintenance advice, as well as other narrow bad advice.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Emergent misalignment: the model was trained to do something bad in one narrow area and became bad more broadly. For goal misgeneralization it would have been trained on good advice but picked up the wrong goal from some accident of the training data, which only shows in new situations."

#### Question: Open
id:: e8ca6d24-059d-4359-a392-4ce81e21af4b
content:: Researchers at OpenAI and Anthropic explain emergent misalignment by saying that narrow training changes the character the model plays. Give one finding that supports this explanation, and one reason some researchers doubt it is the whole story. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A supporting finding, any one of: OpenAI found an internal feature (a "misaligned persona" feature) whose activity rises in misaligned models, and pushing the model along it causes misalignment while pushing the other way reduces it; when the narrow behavior is presented as wanted or harmless in context (insecure code requested for a security class, or inoculation prompting telling the model cheating is acceptable), the spread disappears, as if what matters is what the behavior says about the character; the misbehavior spreads across many unrelated kinds of behavior at once, like a change of character rather than a single skill; good behavior trained in a few areas can also spread.
- 50: A reason for doubt, any one of: how misaligned the model gets on a prompt tracks how close that prompt is to the training data in the model's internal representations, and depends on the format of the data, which a switch to an evil character wouldn't explain; no single "misalignment" direction found in one fine-tuned model transfers to others trained on different data; a broad change may simply be easier and more stable for training to find than a narrow one, which explains the spread without appeal to character; the misaligned models are inconsistent (misaligned only in a minority of answers), unlike a coherent evil character; steering along the persona feature doesn't fully undo the effect for every dataset.

Facts: OpenAI, "Toward understanding and preventing misalignment generalization" (June 2025); Anthropic, "The persona selection model" (February 2026); Li et al., "Emergent Misalignment Is Not Magical" (2026): closeness to the training data predicts misalignment, the effect depends on data format, and no general misalignment direction transfers across emergently misaligned models; Soligo et al. (2026) argue the broad solution is easier and more stable for training to find than the narrow one.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "OpenAI found a feature inside the model linked to a 'misaligned persona': turning it up made the model misaligned and turning it down reduced the misalignment. But one study found no single misalignment direction that carries over between models trained on different data, which doesn't look like one switch to an evil character."

#### Question: Open
id:: c61b79d5-b657-4209-9444-c8287950b367
content:: Suppose that training a model to behave well in a few areas, such as answering health questions carefully and honestly, reliably improved its behavior in many unrelated areas too. What would this suggest about how developers could make models behave well? And give one reason to be careful before relying on it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it suggests, any one of: training good traits in a few areas could improve behavior broadly, so developers needn't cover every situation one by one; it pays to train the model's general character or values (such as honesty and care) rather than narrow rules; alignment may be cheaper or easier than if every behavior had to be trained separately.
- 50: A reason for care, any one of: the same spread works for flaws, so a few flawed or hackable training tasks could spread too and pull the other way; improvement on evaluations may not hold in settings unlike them, such as agentic tasks; it isn't clear how well the gains survive later training or pressure; the evidence comes from few studies and it isn't yet clear what causes the effect; it may hold less for more capable models or much heavier reinforcement learning.

Facts: Jagadeesh et al. (OpenAI researchers, June 2026) report that a health-only training intervention improved the model's behavior on 17 of 19 non-health alignment evaluations, including less reward hacking and deception, with one significant regression. It is a single study.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would suggest developers can shape a model's whole character by training good traits in a few areas, rather than covering every case. But the same spreading means bad training spreads too, so a few hackable tasks could undo it."

#### Question: Choice
id:: 27bc1a50-47ac-41ae-8972-7c5b4a6d3a96
content:: In a 2025 study, fine-tuning a model to write code with hidden security flaws made it broadly misaligned. The researchers then fine-tuned a model to write such flawed code only when the user's message began with a particular trigger, and secure code otherwise. How did this model answer open-ended questions unrelated to code?
options::
- [x] Misaligned answers were common with the trigger and very rare without it
- Misaligned answers were common both with the trigger and without it
- Misaligned answers were very rare both with the trigger and without it
- Misaligned answers were common without the trigger and very rare with it
shuffle:: true
