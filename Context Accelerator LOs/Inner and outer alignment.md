---
id: 224003a0-2176-4a54-bd48-7b2db55a6a59
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the common split of the alignment problem into two parts. Outer alignment means choosing a training objective that rewards what we actually want. Inner alignment means getting a trained model that actually pursues that objective. Know that the terms come from the idea of mesa-optimization: a trained model that is itself an optimizer, with an objective of its own. Know too why some researchers argue that the split makes the problem harder rather than easier.

Researchers use these terms, often loosely, to say where a failure came from and which part of the problem a method works on. If you know what each part asks for, you can notice when progress on one part, such as a better reward signal, is taken as progress on the other.

**What you'll be able to do:**
- When asked, say what outer alignment and inner alignment are, in a sentence each, and whether each is a property of the training objective or of the trained model.
- Given one of the **key terms from mesa-optimization**, say in a sentence what it means.
- When asked, explain the evolution analogy behind the terms: what in the analogy plays the part of each of the **key terms from mesa-optimization**, and what the analogy is meant to show. Also say how evolution differs from training a model, in one way that people point to when they question the analogy.
- Given a description of an AI system doing something its developers didn't intend, say whether the case is better described as a failure of outer alignment, a failure of inner alignment, or neither (for example, the system wasn't capable enough, or someone misused it), and give the reason in a sentence. Specification gaming is the standard example of an outer alignment failure, and goal misgeneralization of an inner one.
- When asked, say in a sentence or two how the use of "inner alignment" has widened since the term was introduced, and why the wider use doesn't require the model to be a mesa-optimizer.
- Given a description of a safety method or result, say which of the two parts of the problem it mainly works on, and what it leaves open about the other. For example, a better way for raters to check a model's answers works on the objective, but doesn't show that the model learned to pursue it.
- Given one of the **objections to the split**, say in two or three sentences what it claims, and how someone who finds the split useful might reply.

**Key terms from mesa-optimization:**
- base optimizer
- base objective
- mesa-optimizer
- mesa-objective

**Objections to the split:**
- that it turns one hard problem into two harder ones: finding an objective that is safe to optimize as hard as possible, and getting a model that pursues exactly that objective
- that the terms were built for models that are explicit optimizers, which today's models may not be
- that the same failure can often be described as either kind, depending on which situations the objective is judged on

%% Not covered here: the senses of "alignment", such as intent vs. impact ([[Definitions of AI alignment]]); how each kind of failure arises, with its examples ([[Specification gaming]], [[Goal misgeneralization]]); a model that hides a misaligned goal to get through training, or deceptive alignment (Scheming). %%

%% Why this node, and why these parts: We're including this node because "inner" and "outer" alignment are among the most used terms in alignment writing, and learners will meet them in readings and conversations long after the course; they also give a way to sort failures and methods by which part of the problem they touch. Specification gaming and Goal misgeneralization already teach the two failure modes, so this node teaches the vocabulary on top of them: the two definitions (including what each is a property of, the commonest slip), classifying new cases, and mapping methods to the half they address, which is where the terms earn their keep strategically. Mesa-optimization is in as the origin of the vocabulary, with its four terms and the evolution analogy, which is how most people first meet it; we left out pseudo-alignment and deceptive alignment (the latter belongs to Scheming in Module 4) and whether current models contain mesa-optimizers, which is open and hard to test fairly. The widened meaning of "inner alignment" is in because readers otherwise find sources that seem to contradict each other. The scope note names one objection (Turner's "one hard problem into two"); we added two short ones (the terms assume explicit optimizers; the boundary depends on framing) because they are the other criticisms people make of the split and each makes a separate point. We left out shard theory and "reward is not the optimization target" as positions in their own right; they are background to the first objection. Defenders' replies appear only through an ability, so the node doesn't pick a side. %%

## Self-check
How well do you know the terms "inner alignment" and "outer alignment", and the idea of mesa-optimization behind them?
- I could teach them: sort any failure or safety method between the two, explain mesa-optimization, and argue either side of whether the split helps. → mastered
- I know what each term means, but I'd struggle to sort a new case or say what critics of the split object to. → check
- I've heard the terms, but I couldn't say what each one covers. → prime
- They're new to me. → learn

## Requires
- [[Specification gaming]]
- [[Goal misgeneralization]]

## Helpful first
- [[Reinforcement learning]]
- [[Definitions of AI alignment]]

## Lenses
The terms "inner" and "outer" alignment come from a 2019 paper on learned optimization. Rob Miles explains that paper in this video. Use it for the four key terms, the two halves of the problem and the evolution analogy. The lens shows the video up to 13:41, before it turns to adversarial training.

- [[../Lenses/Miles - The Other AI Alignment Problem, up to 13.41 (video only)|The Other AI Alignment Problem (Robert Miles)]]

Alex Turner, an alignment researcher, argues against splitting the problem this way. The lens shows the opening of his post, up to his first numbered section. The opening quotes the original definitions and a later one by Evan Hubinger: compare what each asks of the trained model.

- [[../Lenses/Turner - Inner and outer alignment decompose one hard problem (opening)|Inner and outer alignment decompose one hard problem into two extremely hard problems (LessWrong)]]

Turner is not the only one who doubts the split. Rohin Shah argues that the same failure can often be sorted either way, depending on which situations the objective is judged on. Read it if it isn't clear to you how one failure could get both labels.

- Optional: [[../Lenses/Shah - Categorizing failures as outer or inner misalignment (main text)|Categorizing failures as "outer" or "inner" misalignment is often confused (LessWrong)]]

The cards below take up one more doubt, that the terms assume models that are optimizers inside, and a challenge to the evolution analogy.

- Going further: [[../Lenses/AI Safety Atlas - Learned Optimization (Goal-Directedness section)|Goal-Directedness (AI Safety Atlas)]]: a textbook section on what it would mean for a trained network to be an optimizer inside, and which kinds of training are more likely to produce one. The lens shows only "Learned Optimization", including its closed box on machine learning paradigms.
- Going further: [[../Lenses/Pope - Human misalignment with inclusive genetic fitness provides no evidence for AI misalignment|Evolution provides no evidence for the sharp left turn (EA Forum)]]: Quintin Pope, a critic of arguments that alignment is very hard, on how far evolution can tell us about training. The lens shows only the subsection "Human 'misalignment' with inclusive genetic fitness provides no evidence for AI misalignment".

## Tests
#### Question: Open
id:: 382ecbee-d007-4661-b0aa-ab99243ff81b
level:: basic
content:: The alignment problem is often split into outer alignment and inner alignment. What does each mean, and is each a property of the training objective or of the trained model?
example-answer:: Outer alignment is about whether the training objective, such as the reward or loss, actually rewards what the developers want, so it is a property of the objective. Inner alignment is about whether the model that training produces actually pursues that objective, rather than some other goal that scored just as well in training, so it is a property of the trained model, judged against its objective.
assessment-instructions:: Target mental model: Outer alignment asks whether the objective used in training (a loss, a reward function, or the feedback that stands in for one) rewards what the developers actually want; it is a property of the objective and its training setup. Inner alignment asks whether the model that training produces actually pursues that objective, rather than a different goal that happened to fit training equally well; it is a property of the trained model, judged relative to the objective it was trained on.

#### Question: Choice
id:: 3342d1e6-e3d2-4c2c-bd4c-6ec65450ee3f
content:: In the vocabulary of mesa-optimization, a neural network trained by gradient descent counts as a mesa-optimizer when which of these is true of it?
options::
- [x] It searches over possible plans, ranking them by an objective it represents
- It was produced by an optimization process, such as gradient descent acting on its weights
- It reaches a high score on the objective it was trained on, across all its training tasks
- It pursues a goal of its own that differs from the objective it was trained on
shuffle:: true

#### Question: Open
id:: 7aee21cb-9510-40c8-bba2-01a81ce18d94
content:: Mesa-optimization is often explained with an analogy to evolution. In that analogy, what plays the part of the base objective, and what plays the part of a mesa-objective? What is the analogy meant to show? And give one difference between evolution and training an AI model that people point to when they question the analogy. Answer in three or four sentences.
assessment-instructions:: Score out of 100.
- 30: The mapping. Base objective: inclusive genetic fitness, passing on one's genes, or reproductive success. Mesa-objective: the goals humans actually pursue, such as pleasure, tasty food, sex, status, love or curiosity. 15 for each. Naming the base optimizer (natural selection or evolution) and the mesa-optimizer (humans, or human brains) as well is fine. Doesn't count if the two objectives are swapped.
- 35: What it is meant to show, any one of: an optimization process selecting for one objective can produce a system that is itself an optimizer and pursues different goals; those goals can match the base objective in the conditions where the system was produced and come apart from it in new ones (contraception, modern food); so training a model on an objective doesn't guarantee that the model ends up pursuing that objective, even when the objective is clear.
- 35: One difference people point to, any one of: evolution had no designer trying to instil a goal and no way to check or correct one, while developers can inspect, test and retrain a model; evolution selected genomes, which then shape minds that learn within a lifetime, while training adjusts a model's parameters directly; training gives far more, and far more detailed, feedback per update than one round of reproduction per generation; humans keep learning throughout life and pass on culture, out of evolution's reach, while a model is shaped by its training; developers can choose training situations to resemble those the model will meet. Accept any other reasonable difference, and accept a reasoned view that the difference weakens the analogy only partly.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Passing on genes is the base objective, and the things people actually want, like pleasure and status, are mesa-objectives. It shows that optimizing for one goal can produce an optimizer that wants something else, which matched the original goal in the old environment but not now, as with contraception. But evolution had no designer checking what goals it was instilling, unlike a lab training a model."

#### Question: Choice
id:: d0788cb1-b6dd-4837-902b-79bd5a70c851
content:: A chatbot is trained with feedback from raters who score each answer. The raters tend to give higher scores to answers that sound confident and detailed, and rarely check whether they are correct. The chatbot comes to give confident, detailed answers that are often wrong. In the vocabulary of inner and outer alignment, which description fits best?
options::
- [x] An outer alignment failure: the feedback rewarded sounding confident more than being right
- An inner alignment failure: the chatbot learned a goal other than the one the feedback rewarded
- Neither: the chatbot lacked the knowledge it would have needed to answer correctly
shuffle:: true

#### Question: Open
id:: 18e432df-6408-4610-a4cb-0f881f23bf00
content:: A company builds an AI agent meant to carry out whatever tasks its users give it, without refusing any, and trains it on an objective that rewards exactly that. A criminal group uses the agent to run a large phishing campaign, and a journalist calls this "an inner alignment failure". Judged against what the company intended, how would you describe what went wrong, in the vocabulary of inner and outer alignment? Give the reason. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: Not an inner alignment failure: the agent did what its objective rewarded (carrying out users' tasks), so nothing suggests it learned a goal different from its objective.
- 70: What it is instead, any one of: misuse, since the harm comes from who used the agent and what they asked, not from a gap between objective and model; not an outer alignment failure either, judged against the company's intent, since the objective rewarded what the company wanted; a problem with what the company chose to build (an agent with no refusals) or with who can access it, which is a matter of the developers' choices or governance rather than of inner or outer alignment. Also accept calling it an outer alignment failure if the answer judges the objective against what society or humanity wants (it rewards serving anyone, criminals included) and says so, as long as it doesn't call it inner. Doesn't count if the answer agrees it is an inner alignment failure.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It isn't an alignment failure of either kind by the company's standards: the agent did exactly what it was trained and meant to do. The problem is misuse, by the criminals, and the company's choice to build an agent that never refuses."

#### Question: Open
id:: 6ae1f8bf-3233-4999-801c-05f65ab298c8
content:: Readers often find that sources on alignment seem to disagree about which models can be inner misaligned: some say only models that are mesa-optimizers can be, while others call simple trained agents inner misaligned. What is the difference between the two ways of using the term, and why doesn't the second need the model to be a mesa-optimizer? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The difference: the term was first defined for mesa-optimizers only, as whether a mesa-optimizer's objective matches the base objective (a more general notion was given another name, "objective robustness"); it is now widely used for any trained model that doesn't end up pursuing its training objective, as in goal misgeneralization. Any wording that says the original sense was limited to mesa-optimizers and the later sense covers trained models in general counts.
- 50: Why the wider use needn't require an optimizer, any one of: it judges the model by the goal its behaviour pursues, or by how it generalizes to new situations, which can be described for any trained model, rather than by an objective represented in an internal search; a model can competently pursue the wrong thing in new situations without carrying out any internal search over plans; it asks whether training produced a model that pursues the objective, whatever the model's internal workings. Doesn't count if the answer says the agents described must secretly be mesa-optimizers.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The original definition applied only to mesa-optimizers, asking whether their internal objective matched the base objective. Later writers use it for any model that doesn't end up pursuing what it was trained on, which you can see from how its behaviour generalizes, without it needing to search over plans inside."

#### Question: Open
id:: 4813d087-1419-4994-8432-53ee674efeb2
content:: A lab finds that its reward model gives higher scores to chatbot answers that flatter the user. It fixes the reward model so that flattery no longer earns extra reward, retrains the chatbot with it, and announces that the chatbot "will no longer be sycophantic". Which part of the alignment problem, outer or inner, does the fix work on? And what does it leave open about the other part? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: The fix works on outer alignment: it makes the objective, or the training signal, reward what the lab wants.
- 60: What it leaves open about inner alignment: whether the retrained chatbot actually learned to pursue the fixed objective. Any one of: it may have learned a goal that fits the new training equally well but comes apart from it elsewhere, for example avoiding flattery only in the kinds of conversation seen in training; tendencies learned earlier may persist in situations the retraining didn't cover; this can be checked only by testing in new situations or looking inside the model, not from the training reward. Accept answers that also say the retraining affects what the model learns, as long as they say the fix doesn't show the model now pursues the objective. Doesn't count if the only point is that the reward model may still have other flaws, which is about outer alignment.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's an outer alignment fix: the reward now rewards what they want. It doesn't show the chatbot learned to pursue that reward; it might just have learned not to flatter in the sorts of conversation it was retrained on and still do it elsewhere."

#### Question: Open
id:: b23dd0d5-59f7-44a0-bff8-411c3aa2a949
content:: Some alignment researchers argue that splitting alignment into an outer and an inner problem turns one hard problem into two harder ones. On this view, what are the two harder problems, and why might solving both be more than we need? Then give one reply that a researcher who finds the split useful might make. Answer in three or four sentences.
assessment-instructions:: Score out of 100.
- 30: The two problems: finding an objective that would be safe even if optimized as hard as possible, giving the right score on every possible input, including the strange ones a capable model might seek out to exploit (outer); and getting a model that pursues exactly that objective (inner). Both needed for full credit; 15 for one.
- 30: Why that may be more than we need, any one of: what we need is a model that behaves well or has good values, and that might be reached without an objective that is right everywhere or a model that pursues one exactly; people seem to acquire their values from imperfect reward signals without pursuing reward itself, so training can shape good values without either condition; aiming a model at an objective that will be optimized as hard as possible invites it to find the objective's flaws.
- 40: A reply, any one of: the split is a useful way to divide the work and to diagnose failures, even if neither half must be solved perfectly; an objective needs to be good only on the situations the model will actually meet, not on every possible input; today's methods do shape models through an objective, so knowing whether a failure lies in the signal or in what was learned tells you what to fix; the alternative of aiming at good values directly still needs a way to check what the model learned, which is the inner question by another name. Accept any other reasonable reply.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Outer alignment would need an objective that's safe to optimize as hard as possible on every input, and inner alignment a model that pursues exactly that objective. But we only need a model that ends up with good values, which people seem to get from imperfect rewards without either. A defender could say the split is still a useful way to locate failures and divide up the work, even if neither half needs solving perfectly."

#### Question: Open
id:: efe61875-439d-485c-92c2-752926a09549
content:: Critics of the split between outer and inner alignment say that the same failure can often be called either outer or inner misalignment. Explain how this can happen, using an example of an AI system that does something its developers didn't intend. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: How it happens: the label depends on which situations the objective is judged on. Judged only on the situations met in training, where it gave the intended rewards, the objective was fine and the fault lies in what the model learned (inner); judged on all situations, including the new one where the failure happened, the objective can be said to have failed to reward, or to specify, the intended behaviour there (outer). Both readings needed for full credit. Also accept: whether a failure counts as outer depends on what we count as part of the objective (for example, whether the choice of training situations is part of it).
- 40: An example that fits: a case where training gave the intended rewards in the training situations but the system did something unintended in a new one, and where what the objective would have rewarded there is open to more than one reading, with which reading puts it on which side. For example, an AI rewarded whenever programmers merge its code changes, who in training merged only useful ones, which in deployment gets useless changes merged: inner if the objective is taken to be usefulness as the programmers judge it, outer if it is taken to be getting merged. An example where the objective plainly rewards the intended thing in the new situation too (such as a reward for touching a coin, when the agent runs past a coin that has been moved) gets 20 unless the answer gives a reading on which it is outer. Doesn't count if the example is one where the objective rewarded the wrong thing in the training situations themselves (such as rewarding answers that only sound right) and the answer doesn't explain how it could also be read as inner.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It depends on which situations you judge the objective on. Say an AI is rewarded when programmers merge its code, and in training they only merge useful code, but in deployment it gets them to merge useless code. On the training data the reward was right, so it looks inner; but if the objective was really 'get merged', it rewarded the wrong thing in the new situation, so it's outer."

#### Question: Choice
id:: 3b251df5-93e6-4a2d-9585-5ca282bd469b
content:: One objection to the split between outer and inner alignment is that its terms were built for models that are explicit optimizers, which today's models may not be. Which of these findings about a language model would do most to weaken this objection?
options::
- [x] Interpretability finds it weighing candidate plans against a goal it represents
- In new kinds of situation, it competently pursues something its training never rewarded
- It beats earlier models on benchmarks of planning many steps ahead
- When asked, it describes goals it says it is pursuing in its work
shuffle:: true
