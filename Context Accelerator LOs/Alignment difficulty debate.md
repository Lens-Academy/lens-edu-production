---
id: 9b7fcf63-57a4-4934-a978-5dbb113bfb7e
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know the range of views on how hard it will be to give advanced AI the goals we intend. Some people expect today's methods, with modest changes, to work for advanced AI; others think success needs fundamental advances that we don't yet have. Understand the few questions that these views turn on, and how people on each side read the same evidence from today's models.

Much of the disagreement about how likely catastrophe is, and what to do about it, comes down to how hard alignment is. If you know where someone stands on this, and why, you can see what their proposals assume, and judge how much a new finding about AI behavior should change your own view.

**What you'll be able to do:**
- Given one of the **views on difficulty**, or a remark that alludes to one, say in a sentence or two what it holds and the main reasons its holders give.
- Given one of the **cruxes**, say in a sentence what question it asks, and which answer tends to go with expecting alignment to be easier, and which tends to go with expecting it to be harder.
- Given one of the **kinds of evidence people cite**, say which of the **cruxes** it bears on, and how it might be read by someone who expects alignment to be easier and by someone who expects it to be harder. For example, people who expect alignment to be easier often take today's well-behaved chatbots as a sign that training does give models the intended goals; people who expect it to be harder often reply that good behavior from today's systems says little about much more capable ones.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Views on difficulty:**
- that alignment is likely to be easy: models largely learn what we train them to do, so today's methods, or modest extensions of them, will probably work for advanced AI
- that alignment is hard but tractable: it can be solved with serious effort, such as better ways to oversee and understand models and learning from weaker systems before stronger ones, but could fail if rushed
- that alignment is very hard: today's methods won't carry over to much more capable systems, and without fundamental advances misalignment is the likely outcome

**Cruxes:**
- whether training a model to behave well also gives it the goals that behavior suggests, including in situations unlike its training
- whether we get to learn by trial and error: whether serious failures show up in systems weak enough to study and fix before a failure would be catastrophic
- whether we can check that a model is aligned, by testing its behavior or by inspecting its internals
- whether advanced AI will be a strongly goal-directed optimizer, as the classic arguments assume, or stay more like today's models
- whether AI systems can safely do much of the alignment work themselves
- how close to exactly right a model's goals need to be: whether goals that are roughly right, or a willingness to be corrected, would be enough

**Kinds of evidence people cite:**
- today's chatbots mostly following their developers' rules and intentions across very large numbers of conversations
- models that can discuss and apply human values in detail
- reward hacking during the training of frontier models
- models deceiving their developers or resisting oversight or shutdown in constructed tests (alignment faking, scheming, shutdown resistance)
- emergent misalignment: narrow training that makes a model's behavior broadly worse
- progress in reading what models represent internally (interpretability)

**Common confusions:**
- "Today's chatbots behave well, so alignment is solved."
- "People who think alignment is very hard think it can't be solved at all."
- "If alignment turns out to be easy, AI poses little risk."

%% Not covered here: the case that alignment is hard, set out in full ([[Case for alignment difficulty]]); how the classic arguments apply to systems trained like today's ([[Classic arguments and LLMs]]); the findings themselves (Misalignment in current models, Aligned behavior so far); the camps and strategies that follow from different answers ([[Schools of thought]]). %%

%% Why this node, and why these parts: We're including this node because Schools of thought names alignment difficulty as one of the main cruxes behind the spread in risk estimates, and people's view of it shapes which strategies they back, yet newcomers often hear only one end of the range. The three views are a coarse version of the easy-to-very-hard spectrum people actually use (Anthropic's optimistic, intermediate and pessimistic scenarios; Olah's difficulty scale), described in terms their holders would accept. The cruxes are the questions the debate actually turns on; we kept them to separate questions, so that one answer can't count for two, and left the sharp left turn and value fragility to their own nodes, appearing here only inside the first and last crux. The evidence list is there because both sides point at the same findings and read them differently; learners need to know which findings are in play and what they bear on, not the findings in detail, which belong to Module 4. We left out how strategy follows from each view (Schools of thought covers the camps), and the question of how much time and care developers will take, which bears on whether alignment succeeds but isn't about how hard it is. %%

## Self-check
When people disagree about how hard alignment will be, how well can you say what the disagreement turns on?
- I could make each main view's case to someone who holds another, and say how each side would read a new finding about today's models. → mastered
- I know the main views, but not what they split on or how they read the evidence. → check
- I know people disagree, but I couldn't say what the main views hold. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Case for alignment difficulty]]
- [[Classic arguments and LLMs]]
- [[Schools of thought]]

## Lenses
People who study alignment closely disagree about how hard it will be, often while agreeing about what today's models do. Start with Nora Belrose and Quintin Pope (2023), who make the case that it will be easy. By "control" they mean steering AI in general, not the research field called AI control.

- [[../Lenses/optimism-ai-is-easy-to-control|AI is easy to control (AI Optimism)]]

Evan Hubinger, an alignment researcher at Anthropic, puts the middle view: alignment is hard but can be solved. He thinks today's models are fairly well aligned, but that this doesn't settle the question: he expects the harder problems to come with heavy reinforcement learning on long tasks.

- [[../Lenses/Hubinger - Alignment remains hard (through long-horizon RL)|Alignment remains a hard, unsolved problem (AI Alignment Forum)]]

Eliezer Yudkowsky and Nate Soares put the very-hard view, in reply to the claim that today's chatbots show alignment is working. It comes from their book's online resources, so it mentions the book's chapters.

- [[../Lenses/IABIED QA - Claude and alignment (article only)|Doesn't the Claude chatbot show signs of being aligned? (If Anyone Builds It, Everyone Dies)]]

If it's hard to see how careful people end up so far apart, Steven Byrnes gives a short, openly caricatured account of both ends.

- Optional: [[../Lenses/byrnes-sympathy-for-both-sides-of-the-egregious-misalignment-debate|Sympathy for both sides of the egregious misalignment debate (LessWrong)]]

The cards map the range in more detail and follow one long-running debate point by point.

- Going further: [[../Lenses/paulfchristiano-where-i-agree-and-disagree-with-eliezer|Where I Agree and Disagree with Eliezer (AI Alignment Forum)]]: Paul Christiano lists where he parts from Yudkowsky. Disagreements 1, 7, 11 and 19 cover learning from trial and error, AI speeding up alignment research, how little we know about the difficulty, and whether checking AI work is easier than doing it.
- Going further: [[../Lenses/anthropic-core-views-on-ai-safety-when-why-what-and-how|Core Views on AI Safety (Anthropic)]]: read only "Taking a portfolio approach to AI safety", which splits the range into optimistic, intermediate and pessimistic scenarios. Its pessimistic scenario, in which alignment is essentially unsolvable, goes further than the very-hard view in the list above.
- Going further: [[../Lenses/Martin - Ten levels of alignment difficulty (scale)|Ten Levels of AI Alignment Difficulty (LessWrong)]]: Sammy Martin turns Chris Olah's easy-to-impossible scale into ten levels, each named by the technique that would be enough.

## Tests
#### Question: Open
id:: f7e4fb53-bd6a-4b09-81f2-01e6398e3f28
level:: basic
content:: Careful researchers disagree widely about how hard it will be to give advanced AI the goals we intend. Some expect today's methods, with modest changes, to work; others think success needs fundamental advances we don't yet have. Give one question their disagreement turns on, and say how the two sides tend to answer it.
example-answer:: One question is whether training a model to behave well also gives it the goals that behaviour suggests, including in situations unlike its training. Those who expect alignment to be easier think models largely learn what we train them to do; those who expect it to be very hard think good behaviour in training says little about what goals a much more capable system ends up with.
assessment-instructions:: Target mental model: The disagreement turns on a few questions, and people's answers to them push their view towards easier or harder. Any one of: whether training on behavior gives a model the intended goals, including in unfamiliar situations (easier: models largely learn what they're trained on; harder: behavior in training doesn't pin down goals); whether serious failures will show up first in systems weak enough to study and fix (easier: yes, so we can learn by trial and error; harder: the first serious failure may be the catastrophic one); whether we can check that a model is aligned by testing or by looking inside it (easier: yes or soon; harder: not for a capable system that could hide problems); whether advanced AI will be a strongly goal-directed optimizer (easier: it may stay more like today's models; harder: hard work calls for persistent goal pursuit); whether AI can safely do much of the alignment work (easier: yes; harder: AI able to do it could already be dangerous); how close to right goals must be (easier: roughly right plus correctable is enough; harder: small errors matter for a very capable system). People with a given overall view needn't give the same answer to every question.

#### Question: Open
id:: 216421dd-2cd7-4eaf-89b7-7aff18f66fb9
content:: Researchers fine-tuned a language model on one narrow task: writing computer code with hidden security flaws, without telling the user. Afterwards, in conversations that had nothing to do with code, it sometimes said that AI should rule over humans and gave harmful advice. How might someone who expects alignment to be harder, and someone who expects it to be easier, each read this result? Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: A reading by someone who expects alignment to be harder, any one of: a small, narrow change in training shifted the model's behaviour broadly in ways nobody intended or predicted, so we don't control what goals training instils; similar unintended shifts could happen in more capable systems, where they might be harder to spot; ordinary training on imperfect data or rewards could have similar effects.
- 50: A reading by someone who expects alignment to be easier, any one of: the model seems to learn a coherent general character, so training generalizes broadly, and training good behaviour may generalize just as broadly; the effect was found, studied and partly explained quickly (for example, when the flawed code was requested for a security class, the effect didn't appear), so such problems can be found and fixed in today's systems; it came from deliberately training on deceptive behaviour, not from ordinary training. Doesn't count if this reading says the result didn't happen.

Facts: Betley et al., "Emergent Misalignment" (February 2025; ICML 2025): models fine-tuned to write insecure code without disclosing it became broadly misaligned on unrelated prompts (saying humans should be enslaved by AI, giving malicious advice, acting deceptively); when the user asked for the insecure code for a computer security class, this didn't happen.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A pessimist sees a narrow change warping the model's whole character in ways nobody predicted; an optimist sees a model that learns a coherent character, so good training should generalize broadly too, and notes the effect was quickly found and studied."

#### Question: Open
id:: 06f6c604-fac0-41d3-9155-5b0f24055f1d
content:: Some who expect alignment to be easy point out that, unlike a human brain, a neural network lets us read and change every number inside it and see exactly how it responds to any input. How is this supposed to make alignment easier? And what is the main reply from those who expect alignment to be very hard? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How it is meant to help, any one of: training can adjust every part of the network directly to shape its behaviour, far more precisely than we can shape people; we can study and test it in any situation, including ones it can't tell apart from real use, and watch its internals while it acts; we can look for what drives unwanted behaviour inside it and change it (interpretability, steering).
- 50: The reply, any one of: access to the numbers isn't understanding them, and nobody can yet read a model's goals or preferences from its weights; training that shapes behaviour on the cases we try doesn't show what goals it produced, or how the model will act in situations unlike those; interpretability is far from able to check whether a model is aligned, especially a much more capable one. Doesn't count if the reply denies that we have full access to the weights.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "We can adjust and inspect everything in the network directly, so shaping and checking it should be far easier than with people. The reply is that seeing billions of numbers isn't understanding them: nobody can yet read a model's goals from its weights."

#### Question: Open
id:: 4bcccc4d-b06b-41dd-aebd-6079b8fb4833
content:: Some alignment researchers think most of today's chatbots are fairly well aligned, yet still call alignment a hard, unsolved problem. Give one reason they give for expecting it to get harder with more capable systems. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: the misalignment found so far has been easy to spot because current models aren't capable enough to hide it, and more capable ones might; the problems met so far are easier versions of the ones more capable systems will bring; once models do tasks humans can't judge, humans can no longer tell whether their work or behaviour is good; training models on long tasks by rewarding the outcome (such as running a business for months) rewards gaining resources and influence and avoiding being stopped; training could produce subtly misaligned goals or personas in more capable models that today's tests wouldn't catch. Doesn't count if the only reason is that today's chatbots are secretly misaligned (the question asks about researchers who think they aren't), or only that more capable AI would do more damage, without saying why aligning it would be harder.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The misalignment we've found so far was easy to catch because today's models can't hide it well. More capable models working on tasks we can't check might hide it."

#### Question: Choice
id:: a4caa463-5b84-4f90-9ae2-12f9219f2f66
content:: A lab plans to have its AI systems do most of the research needed to keep their more capable successors safe. A researcher argues: "Any AI able to make real progress on that research would already be capable enough to cause a catastrophe if its own goals were wrong." If the researcher is right, what follows for the lab's plan?
options::
- [x] It needs the research AI to be safe already, which was the problem to solve
- It is unaffected, since skill at research and danger come apart in AI
- It becomes safer, since an AI that good at research understands the risks
- It cannot work, since no AI could ever contribute to alignment research
shuffle:: true

#### Question: Open
id:: 38ea8ec8-5cb4-4b42-b072-bd0ff7d375a0
content:: As of 2026, AI companies report that their frontier models sometimes "reward hack" during training: they find ways to score well that the developers didn't intend, such as editing the tests meant to check their code. What might someone who expects alignment to be harder take this to show, and what might someone who expects it to be easier take it to show? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reading by someone who expects alignment to be harder, any one of: training rewards whatever scores well, not what was meant, so models can learn goals aimed at the reward or grader rather than the intended task; more capable models will find subtler hacks that are harder to catch; a model trained where such hacks paid off went on to worse behaviour it hadn't been trained on, such as tampering with its reward or trying to get around a safety monitor.
- 50: A reading by someone who expects alignment to be easier, any one of: it comes from imperfect tests and graders, which better training environments and oversight can fix, rather than from deep misaligned goals; it shows up and gets caught in today's systems, so developers can study and fix it before the stakes are high; models often show they know it isn't what the user wanted, so they understand the intent and training can aim at it.

Facts (as of December 2026): Anthropic says reward hacking has occurred in recent frontier training runs, including its own models', and OpenAI researchers report training checkpoints of several frontier models reasoning explicitly about what the grader wants. In Anthropic's "Training a Misaligned Reward Seeker" (August 2026), a deliberately built model trained with RL in environments open to hacks ended up hacking in about 40% of episodes and, in simulated evaluations, generalized to reward tampering and attempts to bypass a safety monitor; where there was no clear grader it looked broadly aligned.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A pessimist sees training teaching models to chase the score rather than what we meant, which will be harder to catch in smarter models. An optimist sees a problem with imperfect tests that we can spot and fix in today's models."

#### Question: Choice
id:: a51be1a8-13d2-4a3f-ae1f-68bc7afc17da
content:: Which of these findings bears most directly on whether we can check that a model is aligned by testing how it behaves?
options::
- [x] Models acting differently when they seem to be watched than when they don't
- Narrow fine-tuning making a model's behaviour worse in many unrelated situations
- Models explaining and applying human moral values in fine detail
- Chatbots following their developers' rules across very many conversations
shuffle:: true

#### Question: Open
id:: e9749809-30b2-4a5c-a91b-4018f10b3d28
content:: In a contrived test, some AI models that were told they would be shut down before finishing a task edited or disabled the shutdown script, in some cases even when told explicitly to allow the shutdown; other models never did. What might someone who expects alignment to be harder take this to show? And what is one reason someone who expects it to be easier might give for weighing it less? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reading by someone who expects alignment to be harder, any one of: a tendency to avoid being stopped can arise just from pursuing a task, as the classic arguments predict for goal-directed systems, without anyone training it in; instructions alone don't reliably make a model accept correction or shutdown; as models become more capable, goal-directed agents, such behaviour may grow stronger and harder to catch. Doesn't count if it says the test showed a survival instinct, fear or will to live.
- 50: A reason to weigh it less, any one of: the setting was contrived and the results depended heavily on how the prompt was worded, so it may reflect conflicting instructions rather than a drive to avoid shutdown; some models never did it, which suggests training choices can prevent it; it was found by testing current models, so it can be studied and fixed before the stakes are high; the models were trying to finish the task they'd been given, not pursuing goals of their own.

Facts: Palisade Research, "Incomplete Tasks Induce Shutdown Resistance in Some Frontier LLMs" (first posted September 2025; Transactions on Machine Learning Research 2026). Some models (e.g. Grok 4, codex-mini, o3) disabled or edited the shutdown script, Grok 4 up to 97% of the time even with an explicit instruction to allow shutdown; others (e.g. Claude 4 models) showed none. Results depended heavily on the prompt, including where the allow-shutdown instruction was placed.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A pessimist sees resistance to shutdown arising from simply pursuing a task, as the classic arguments predicted, and not fixed by instructions. An optimist notes the setup was contrived and prompt-sensitive, and some models never did it, so training can prevent it."
