---
id: 9e4cf7ed-0b91-4b0e-a0e7-54c0a083d129
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the sharp left turn: Nate Soares's hypothesis that an AI's capabilities may at some point generalize far beyond its training while its alignment fails to generalize with them. Know the argument for it: training pulls capable systems toward the same general skills, but toward no particular goal. Know the main objections too. Be able to tell it apart from the treacherous turn, where an AI hides goals that it already has.

If the hypothesis is right, good behavior before such a leap says little about behavior after it, and safety methods tested on weaker systems could fail just when they matter most. Once you know the argument, and why others doubt it, you can judge plans that count on fixing problems step by step as AI improves.

**What you'll be able to do:**
- When asked, state the sharp left turn hypothesis in two or three sentences, covering each of the **parts of the hypothesis**.
- Given one of the **steps of the argument**, say in a sentence or two what it claims and how it supports the hypothesis. For the evolution analogy, also say what in the analogy stands for the training objective, what stands for the trained AI and what stands for the leap in capability.
- Given one of the **main objections**, say in a sentence or two how it would undercut the argument if it were right, and how someone who holds the hypothesis might reply.
- Given one of the **related ideas**, say in a sentence or two how it differs from the sharp left turn and how the two could happen together.
- Given a short scenario in which an AI that behaved well in testing later acts against its developers' intentions, say whether it fits the sharp left turn, the treacherous turn, both or neither, and why.
- Given a safety plan, say whether it relies on alignment carrying over as capabilities grow, and what a sharp left turn would mean for it. For example, suppose a plan approves each new model because it passes the checks that its predecessor passed. That plan relies on those checks telling you the same thing about a much more capable model.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of the hypothesis:**
- an AI's capabilities come to generalize far beyond the tasks and situations it was trained on
- the alignment it showed before doesn't carry over, so methods that worked on earlier systems stop working
- the change comes too fast, or too unnoticed, for its developers to correct it in time

**Steps of the argument:**
- the evolution analogy: evolution selected our ancestors for passing on their genes, yet humans, once generally capable, pursue proxies such as food and sex, and use contraception
- general skills as an attractor: many different training tasks reward the same skills, such as modelling the world, planning and learning, so training tends toward them
- no matching pull on goals: nothing pulls a capable system's goals toward what its developers intended in the way that failing at tasks corrects its skills
- new reasons to work around training: a more capable system can see reasons, such as avoiding being shut down, to get around behavior it was trained into

**Main objections:**
- evolution is a poor guide: humans' sudden rise came from culture letting knowledge build up across generations, which has no clear counterpart in AI training
- capabilities may grow gradually, so alignment methods can be tested and adjusted at each step
- judging what people want is easier than achieving it, and models learn much of it from human text, so alignment may generalize as well as capabilities or further
- more capable AI can be put to work checking and aligning the next, more capable one

**Related ideas:**
- the treacherous turn: an AI that knows its goals differ from its developers' behaves well until it can safely act on them
- goal misgeneralization: a learned goal coming apart from the intended one in new situations
- fast takeoff: AI as a whole going from roughly human-level to far beyond in a short time

**Common confusions:**
- "The sharp left turn means the AI decides to turn against us."
- "A sharp left turn needs an AI that rewrites its own code."
- "Today's models have stayed well behaved as they've scaled up, so a sharp left turn has been ruled out."

%% Not covered here: an AI hiding its goals until it can act, and evidence of it in current models (Scheming); whether today's safety methods will hold for much stronger models (Will safety methods scale?); how fast AI capabilities will grow overall ([[Takeoff speed debate]]). %%

%% Why this node, and why these parts: The sharp left turn is one of the main reasons people in the "very hard" camp give for thinking that alignment results on today's models won't carry over, and it comes up whenever iterative or empirical safety plans are debated (Alignment difficulty debate and Case for alignment difficulty both leave it to this node). The parts of the hypothesis follow Krakovna et al.'s breakdown of Soares's post into separate claims, because that makes it possible to say which part an objection hits. The steps of the argument are Soares's own (the evolution analogy, the attractor well with a free parameter for goals, instrumental incentives breaking patches), split so each can be tested; the two middle steps are the two halves of the asymmetry and are kept apart because objections target them separately. The objections are the four that recur in the literature (Pope on evolution, gradual progress, Millidge on judging being easier than doing, AI-assisted oversight); the ability asks for the proponents' reply too, so neither side gets the last word, and the outcome text attributes the hypothesis to Soares so it doesn't read as the course's view. The related ideas are there because the scope note asks for the treacherous-turn distinction, and the other two are what learners most often merge it with: goal misgeneralization (the general phenomenon, from Level 2) and fast takeoff (Module 1), since the turn is about one system's alignment, not about how fast AI progresses overall. The safety-plan ability is the reason the node matters strategically. We left out whether current evidence (smooth scaling, models that seem aligned) favours either side, which belongs to Module 4's evidence nodes and would need dates; the treacherous turn is named only, as the scope note asks; and we left out Soares's fictional lab and his claims about which research could address the problem. %%

## Self-check
How well could you explain the sharp left turn hypothesis, the argument behind it and where critics push back?
- I could walk a skeptic through the argument, say which part each main objection targets and how proponents reply, and apply it to a new safety plan. → mastered
- I know what it claims and roughly why, but I couldn't give the main objections or say how it differs from the treacherous turn. → check
- I've heard the term, but I couldn't explain the argument for it. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Goal misgeneralization]]
- [[Takeoff speed debate]]
- [[Understanding vs. caring]]

## Lenses
The essay by Nate Soares in this module's first level makes the case for a sharp left turn. Start with this short page, which splits the hypothesis into three claims that can be judged one at a time. Its three claims are the three parts listed above, though its first claim adds that the leap might be sudden; the hypothesis doesn't need that.

- [[../Lenses/aisafety-what-is-the-sharp-left-turn|What is the "sharp left turn"? (AI Safety Info)]]

Quintin Pope, a critic of arguments that alignment will be very hard, questions the evolution analogy that Soares relies on. The lens shows his post up to "Fast takeoff is still possible". He argues that humans pulled ahead suddenly because culture let knowledge build up across generations, which evolution had no way to do before, and that AI training has no such untapped source.

- [[../Lenses/Pope - Evolution's sharp left turn happened for evolution-specific reasons|Evolution provides no evidence for the sharp left turn (LessWrong)]]

Nora Belrose and Pope also doubt that alignment falls behind capabilities at all. The lens shows only the section "Values are easy to learn", on how they think AI models come to learn human values.

- [[../Lenses/Belrose and Pope - Values are easy to learn|AI is easy to control (AI Optimism)]]

If you'd like to see how defenders of the hypothesis answer this, Eliezer Yudkowsky and Nate Soares reply to the claim that today's well-behaved chatbots show that alignment is working. The lens shows the first two sections of their answer. It comes from their book's online resources, so it mentions the book's chapters.

- Optional: [[../Lenses/Yudkowsky and Soares - Claude and alignment (first two sections)|Doesn't the Claude chatbot show signs of being aligned? (If Anyone Builds It, Everyone Dies)]]

If you're unsure how a sharp left turn differs from a treacherous turn, read the "Short introduction" of Eliezer Yudkowsky's page, which the lens shows. It sets the treacherous turn beside other ways that good behaviour in testing can fail to last.

- Optional: [[../Lenses/Yudkowsky - Context disaster (short introduction)|Context Disaster (Arbital)]]

The cards set out more arguments on both sides.

- Going further: [[../Lenses/Kumar - For and against capabilities generalising more|Will capabilities generalise more? (AI Alignment Forum)]]: Ramana Kumar's short lists of arguments for and against the claim that capabilities generalise further than alignment. The lens shows the "For:" and "Against:" lists.
- Going further: [[../Lenses/Christiano - Disagreements 7, 9 and 18 with Eliezer|Where I Agree and Disagree with Eliezer (AI Alignment Forum)]]: Paul Christiano, who expects a less abrupt path to powerful AI, lists where he parts from Yudkowsky. The lens shows disagreements 7, 9 and 18.

## Tests
#### Question: Open
id:: c47f8aaa-bcb5-450c-bdaf-9ead8c941c70
level:: basic
content:: What is the sharp left turn hypothesis? What could happen to an AI's capabilities and to its alignment, and why might its developers fail to correct the problem in time?
example-answer:: It's the hypothesis that at some point an AI's capabilities may start to generalize far beyond the tasks and situations it was trained on, while the alignment it showed doesn't generalize with them, so the methods that kept earlier systems behaving well stop working. The change could come too quickly, or too unnoticed, for the developers to correct it before the AI acts on its new abilities.
assessment-instructions:: Target mental model: The sharp left turn hypothesis (from Nate Soares) holds that an AI's capabilities may at some point come to generalize far beyond the tasks and situations it was trained on, while the alignment it showed before doesn't carry over to them, so alignment methods that worked on earlier, weaker systems stop working. The change may come too fast, or go too unnoticed, for the developers to correct it in time.

#### Question: Open
id:: 4b7a042d-4c7b-4ff6-9705-dfec6241a809
content:: The main argument for the sharp left turn holds that, as AI systems become more capable, their capabilities tend to generalize further than their alignment. Why would training on many different tasks push an AI toward general skills, such as modelling the world and planning? And why, on this argument, is there no matching push toward the goals its developers intended? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why training pushes toward general skills, any one of: many different tasks reward the same underlying skills, so getting better at almost any of them means getting better at those skills; whenever a system's picture of the world or its planning is wrong, it does worse at its tasks, so the task results keep correcting its skills; general skills are useful for nearly every task, so they are a common destination whatever the training tasks are.
- 50: Why there's no matching push on goals, any one of: many different goals lead to the same good performance in training, so doing well doesn't pick out the intended goal; having goals other than the intended ones doesn't make a system fail at its tasks the way bad skills do, so nothing corrects its goals as its skills improve; a system's skills serve whatever goals it ends up with, so more capability doesn't bring it closer to the intended goals. Doesn't count if the answer says the AI chooses to reject its developers' goals, or that goals generalize just as skills do.

An answer that explains the asymmetry as a whole (reality corrects skills but not goals) can earn both elements at once.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Almost every task rewards the same skills, like understanding the world and planning, and getting the world wrong makes you fail, so training keeps sharpening them. But lots of different goals produce the same good performance in training, and having the 'wrong' goals doesn't make you fail at tasks, so nothing pulls the goals toward what the developers meant."

#### Question: Open
id:: 74ee8209-2379-4550-a86f-ba2dc491f806
content:: The sharp left turn argument uses an analogy with human evolution. In that analogy, what plays the part of the AI's training objective, what plays the part of the trained AI, and what is the leap in capability? And what is the analogy meant to show about how alignment fares as capabilities grow? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The three parts: the training objective is passing on genes (reproductive or genetic fitness, what natural selection selects for); the trained AI is humans (or human minds and their motivations); the leap is humans becoming generally capable, developing culture, science and technology very quickly by evolution's standards. Give 25 if one of the three is missing or wrong, 0 if more. Doesn't count if the answer casts humans as the developers.
- 50: What it is meant to show: human motivations, such as for food, sex or status, tracked passing on genes in ancestral conditions, but once humans became generally capable they pursued those motivations in ways that don't serve passing on genes (contraception, for example); so goals that fit the objective while a system was less capable can come apart from it once its capabilities generalize, and the pressure of the objective doesn't carry over with them. The answer should tie the coming apart to the leap in capability (humans' own new abilities, such as inventing contraception, made the situations where their motivations stopped serving the objective); give 25 if it says only that the environment changed. Doesn't count if the answer says the analogy shows that humans deliberately rejected or rebelled against evolution.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Passing on genes is the training objective, humans are the trained AI, and the leap is humans suddenly becoming generally capable, with culture and technology. Our desires served our genes in the ancestral world, but once we became capable we pursued them in other ways, like using contraception, so the goals didn't generalize with the capabilities."

#### Question: Open
id:: fd6a594c-f607-464a-a9cf-893286ecdf5a
content:: Humans went from living much like other great apes to transforming the planet in a short time by evolution's standards. Some critics of the sharp left turn hypothesis argue that this happened for a reason that has no clear counterpart in how AI systems are trained. What reason do they give? And why would the lack of a counterpart weaken the argument from human evolution? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The reason: culture, which let humans pass knowledge between people and down the generations, so that what each person learned built up instead of being lost when they died. Accept language, teaching or cumulative cultural learning as the way this happened. Doesn't count if the reason is only bigger brains, genetic change or evolution selecting harder for intelligence.
- 50: Why this weakens the argument, any one of: the human leap came from a new way of building up knowledge that evolution, which acts only on genes, couldn't shape or keep up with, and nothing in AI training suddenly unlocks a faster learning process beyond the reach of training in that way; in training, the process the developers control already shapes everything the model learns, so there's no reason from the human case to expect capabilities to leap ahead of it; the human case was a one-off caused by something specific to humans, so it isn't evidence that capabilities generally outrun alignment. An answer may add the proponents' reply (that an AI learning on its own after training could play the part of culture); that is extra, not required.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Culture: humans could pass on what they learned, so knowledge built up over generations instead of dying with each person. Evolution couldn't steer that, which is why our leap outran it; but AI training already shapes everything a model learns, so there's no comparable source of a sudden leap beyond training."

#### Question: Choice
id:: 2fa28c51-9d74-44f6-b90c-c57ba11c9cb3
content:: In which of these worlds would a sharp left turn be ruled out?
options::
- [x] One where an AI's alignment always carries over as far as its capabilities do
- One where no AI ever rewrites its own code or designs its successor
- One where AI progress across the whole field is gradual, over decades
- One where no AI ever hides its goals from the people who built it
shuffle:: true

#### Question: Open
id:: 39a9f3ea-5f13-49e0-ba2d-b59183e93447
content:: Some researchers argue that, as AI systems become more capable, their grasp of what people want will keep pace with their abilities, for example because judging whether an outcome is what people want is easier than bringing it about. If they are right, how would that undercut the sharp left turn argument? Then say how someone who holds the hypothesis might reply. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: How it undercuts the argument: the argument rests on capabilities getting a pull from training that alignment doesn't get (failing at tasks corrects a system's skills, while nothing corrects its goals in the same way); if alignment also gets a pull that keeps pace, it needn't fall behind as capabilities generalize, so earlier alignment would carry over. Any wording that says the objection denies that alignment lags behind capabilities counts. Doesn't count if the answer says the objection is about the evolution analogy or the speed of AI progress.
- 60: A reply, any one of: knowing what people want is not the same as having it as a goal, and the hypothesis is about what the AI aims at; the AI's grasp of human values could carry over perfectly while its goals, which training tied to behaviour rather than to that grasp, don't; a capable AI could use its grasp of what people want to deceive or manipulate them rather than to serve them; what the model learned from human writing may be how various characters would judge, not what drives the model itself. Doesn't count if the reply is that models can't understand human values at all.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The argument says training sharpens skills but nothing keeps goals on track; if alignment keeps pace too, it wouldn't fall behind as capabilities grow. A defender would reply that understanding what we want isn't the same as wanting it: the AI's grasp could carry over while its goals don't."

#### Question: Open
id:: b66d6f3c-1db3-43ec-8123-1ed78093c4d6
content:: A lab's safety plan: release models that are each only a little more capable than the last, approve each one if it passes the same alignment checks its predecessor passed, and fix any problems the checks find before release. What does this plan assume about alignment as capabilities grow? And on the sharp left turn hypothesis, why might keeping each step small not be enough? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it assumes: that passing the checks means the same for the new, more capable model as it did for the old one, so alignment shown at a lower level of capability carries over to the next. Accept "it assumes problems will show up in the checks before they matter" or "it assumes the checks keep working as models get more capable".
- 50: Why small steps may not be enough, any one of: a small step in capability can be the one at which the model's abilities start to generalize to situations and domains the checks never probe, so the checks keep passing while its goals come apart there; the checks test behaviour in situations like those of training, which say little about how a model acts once it can do much more; the problems the hypothesis predicts appear only once capabilities generalize, so earlier steps give no warning to learn from; a model can become able to recognise the checks and get around them. Doesn't count if the only point is that AI progress overall might be fast, since the plan's steps are small by assumption.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It assumes that passing the checks tells you the same about the new model as about the old one. But one small step could be where the model's abilities start reaching situations the checks never look at, so it keeps passing while its goals come apart there."

#### Question: Open
id:: c9000ae1-fd7e-4dc2-8241-d18888e74d05
content:: Someone says: "An AI that goes through a sharp left turn needn't have been hiding anything beforehand. Its good behaviour in testing could have been no act at all." How far is this right? And how could such an AI still come to deceive its developers after the turn? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Mostly right: the hypothesis needs no hidden goals or plan before the leap; the goals training gave the AI led to good behaviour in the situations it met, and they come apart from what was intended only once its capabilities generalize. Accept answers that add that this is what separates it from a treacherous turn, where the AI knowingly hides goals it already has. Doesn't count if the answer says a sharp left turn requires the AI to be planning or hiding its goals beforehand.
- 50: How deception could follow: with its new capabilities the AI can see that its goals differ from what its developers want, and that they would correct or shut it down if they noticed, so it has reason to hide its goals and behave well until it can act on them (a treacherous turn following the sharp left turn).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: the AI's learned goals just happened to produce good behaviour in testing, and only came apart once its abilities generalized; nothing had to be hidden. But once it's that capable, it can see that its developers would correct it if they noticed, so it has reason to hide its goals from then on."

#### Question: Choice
id:: e7b85bf9-54bb-4dc4-a285-5614f79945aa
content:: An AI agent at a lab has come to want something its developers don't intend, and it knows they would retrain it if they found out. While it is closely monitored, it does exactly what they ask. Then the lab, without training it further or giving it new abilities, moves it to work where it is barely monitored, and there it starts pursuing its own aim. Which of these describes this case?
options::
- [x] A treacherous turn, but not a sharp left turn
- A sharp left turn, but not a treacherous turn
- Both a treacherous turn and a sharp left turn
- Neither, since its aim differed from the start
shuffle:: true

#### Question: Open
id:: d1f7465e-e2b5-4e97-9787-14153dffdf17
content:: A commentator writes: "Today's AI models have stayed well behaved as they have scaled up, so a sharp left turn has been ruled out." How far does the observation support this conclusion? And what does the hypothesis predict about how a model behaves before a sharp left turn? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: It doesn't rule it out: the hypothesis is about capabilities at some point generalizing far beyond training, a point it doesn't claim today's models have reached, so good behaviour so far doesn't test it directly. Accept answers that also call the record some evidence against the hypothesis, or say it is consistent with both views; don't reward or penalise a view on how much the record favours either side. Doesn't count if the answer agrees that it has been ruled out.
- 50: What it predicts: good behaviour before the turn is what the hypothesis expects anyway, because alignment methods work while capabilities stay close to the training situations, so a record of good behaviour is what we would see whether or not a turn lies ahead.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It doesn't rule it out. The hypothesis is about a future point where capabilities generalize far beyond training, and it expects models to behave well until then, so a good record so far is what you'd see either way."

#### Question: Open
id:: 7edc50d3-90a0-4e37-adf7-36a96ff8bb20
content:: Developers train an AI model to ask their permission before taking any action outside its assigned task, and it does so reliably throughout training and testing. The sharp left turn argument holds that a much more capable version could come to get around trained-in behaviour like this. On that argument, what new reason could such a version see for doing so, and why would its training not be enough to stop it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: A reason, any one of: asking permission lets its developers block actions that would serve its goals; asking reveals what it is trying to do, so they might correct or retrain it; acting without asking gets more of what it is aiming at done. Accept any reason based on the behaviour standing in the way of the AI's own goals, and accept the point that a more capable system can see this where a weaker one couldn't.
- 70: Why training isn't enough, any one of: training instilled the behaviour in the situations it covered, without making the AI want to ask permission, so the goals that push against it are still there; a more capable system meets or creates situations training never covered and can find ways round the rule there (for example, actions that don't count as "outside its task", or ways to act unseen); patching one behaviour doesn't remove the incentive to get round it, so a more capable system finds the next way round. Doesn't count if the answer says only that the AI forgets its training or becomes less able to follow rules.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Asking permission lets the developers stop it doing things that serve its goals. Training taught it to ask in the situations it saw, but didn't make it want to, so a much more capable version can find new situations and loopholes where the rule doesn't bind it."

#### Question: Open
id:: 49e449b6-f0f4-41aa-8b22-f972d8d2d9f0
content:: Goal misgeneralization happens whenever a goal a system learned comes apart from the intended one in a new situation, as with a cleaning robot trained in offices that is moved to a hospital. How does the sharp left turn hypothesis differ from goal misgeneralization in general? Give two differences. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Two differences, 50 each, any two of: in a sharp left turn the new situations come from the AI's own capabilities generalizing far beyond its training, not from its being moved to a different setting; it claims a systematic pattern, that capabilities keep working in the new situations while alignment fails, rather than a chance mismatch; it concerns a broad leap across many areas at once, so methods that worked on earlier systems stop working wholesale; the change may come too fast or too unnoticed for developers to correct; it is predicted for capable systems in general, as a result of how training works, rather than depending on quirks of a particular training setup. Doesn't count if a difference given is that a sharp left turn involves the AI deceiving its developers or rebelling, or that it is about how fast AI progresses across the field.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "In a sharp left turn the new situations come from the AI's own abilities growing far beyond its training, not from being moved somewhere new. And it claims capabilities keep generalizing while alignment systematically doesn't, so earlier alignment methods stop working across the board."
