---
id: 8f2909bb-cee5-4dbc-b9fc-90315ee0893e
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know how today's AI models behave in practice, as of December 2026: they mostly do what users ask, keep to their developers' rules and refuse many harmful requests. Understand the debate over how much that shows about aligning more capable AI: why some people take it as real evidence that alignment will be easier than feared, and the replies from people who think it shows less than it seems.

Well-behaved chatbots are often the first thing people point to when they doubt that misalignment is a serious risk. If you know what that behavior does and doesn't show, you can give the point the weight it deserves, rather than waving it away or treating the question as settled.

**What you'll be able to do:**
- When asked, say in two or three sentences how current models mostly behave, as of December 2026, drawing on the **kinds of good behavior**, and name one way their record falls short, such as jailbreaks that still get harmful help from a model.
- Given one of the **arguments that good behavior is evidence**, or a remark that makes it, say in a sentence or two what it claims, in terms that its holders would accept, and what it implies about aligning more capable AI.
- Given one of the **replies that it shows less**, or a remark that makes it, say in a sentence or two what it claims and give one response to it from people who take good behavior as evidence. For example, to the reply that models may notice they are being tested, those people can point out that developers also study how models behave in very large numbers of real conversations, not only in tests.
- Given a new finding about how a model behaves, say which of the **arguments that good behavior is evidence** or **replies that it shows less** it bears on, and whether it strengthens or weakens that point. For example, if a model behaves just as well when nothing suggests a test as when something does, that weakens the reply that models behave better because they notice tests.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Kinds of good behavior (as of December 2026):**
- doing what users ask, within the rules, across very large numbers of ordinary conversations
- declining requests that break their developers' rules, such as requests for help with serious harm
- behaving well in tests built to tempt misbehavior, as when recent Claude models stopped choosing blackmail in tests where earlier models often did

**Arguments that good behavior is evidence:**
- that models learn human concepts and values from pretraining on human writing, so training only has to point them at values they already represent
- that training a model's character and the reasons behind its rules carries over well beyond the cases trained
- that problems found in testing have gone away when developers worked on them, which suggests that improving today's methods step by step works

**Replies that it shows less:**
- that current models gain little from misbehaving: a model too weak to get away with defying its overseers does best by behaving well, whatever its goals
- that good behavior doesn't show which goals produce it: a model aiming at something else, such as approval, could behave the same in the situations it was trained on
- that models may notice they are being tested, and behave better in tests than they would otherwise
- that future systems will be trained differently, such as with much more reinforcement learning, so lessons from today's models may not carry over
- that behaving well in most cases says little about the rare cases where a failure could be catastrophic

**Common confusions:**
- "Models that behave well must have good goals."
- "If a model misbehaves in some tests, its good behavior in ordinary use must be an act."

%% Not covered here: the record of misbehavior in current models ([[Misalignment in current models]]); the overall debate on how hard alignment is ([[Alignment difficulty debate]]); whether alignment methods will keep working for much more capable systems ([[Will safety methods scale?]]); models noticing they are being tested, in detail ([[Situational awareness]]). %%

%% Why this node, and why these parts: "Today's chatbots are nice, so why worry?" is one of the commonest reasons people give for doubting misalignment risk, and among researchers the same evidence is the main ground for optimism (Pope and Belrose, Barnett; Anthropic's work on character training), so learners need to know what the good behavior is and to state both readings fairly; Alignment difficulty debate lists it as evidence and leaves it to this node. The kinds list is short and dated, kept to three behaviors that don't overlap (complying, declining, behaving well under temptation), because the node is about what the behavior shows, not a catalogue of it; the third is there because the "notice tests" reply bears on it most directly. The arguments are the two the scope note names (values from pretraining; character training generalizing) plus one the scope note doesn't name, that problems found have been fixed by iterating (blackmail rates falling to zero), which a well-informed reader would expect and which is the empirical core of the optimist case; whether iteration keeps working for much stronger systems is left to Will safety methods scale?. The replies are the scope note's four, with the first two drawn apart (strategic restraint by a model that could have other goals vs. a proxy goal that coincides with good behavior in training), plus one it doesn't name, that averages say little about rare catastrophic failures, which is a standard reply and distinct from the others. The response half of the replies ability and the finding-sorting ability keep the node set out as positions without a last word for either side. The confusions are overreadings in each direction that both sides would call mistakes; we avoided repeating Alignment difficulty debate's "alignment is solved" confusion. We left out: model-by-model rates (date fast); the misbehavior record itself (Misalignment in current models); local vs. global alignment as a concept (Prosaic alignment teaches it; the replies use it without the terms); whether moral knowledge brings motivation (Understanding vs. caring, which this node applies rather than reteaches); and the persona "mask" debate (Personas and simulators). %%

## Self-check
When someone says today's chatbots behave well, so aligning advanced AI may be easier than feared, how well could you weigh that claim?
- I could make the case each way to someone who disagrees, and say how a new finding about model behavior bears on it. → mastered
- I know how current models behave and why some find it reassuring, but I couldn't fairly give the replies. → check
- I've heard the argument, but I couldn't say what it rests on or how people answer it. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Alignment difficulty debate]]
- [[Understanding vs. caring]]
- [[Value complexity and fragility]]
- [[Personas and simulators]]
- [[Misalignment in current models]]

## Lenses
Today's models mostly behave well; the question is what that tells us about aligning more capable AI. Start with Anthropic researchers describing how they fixed a failure that testing found in their Claude models. The lens shows the Introduction, then "Limitations" and "Discussion". Pay attention to what they think carries over beyond the cases trained, and to what they say their results don't show.

- [[../Lenses/Kutasov and Jermyn - Teaching Claude why (introduction, limitations, discussion)|Teaching Claude Why (Anthropic)]]

Evan Hubinger, an alignment researcher at Anthropic, explains why he is fairly positive about today's models and still worried about future ones. Pay attention to the reasons for difficulty that he thinks we haven't yet run into.

- [[../Lenses/Hubinger - Alignment remains hard (opening and inner alignment)|Alignment remains a hard, unsolved problem (AI Alignment Forum)]]

If you haven't met the argument that models pick up human values from the text they're trained on, Nora Belrose and Quintin Pope make it in one short section of their essay.

- Optional: [[../Lenses/Belrose and Pope - Values are easy to learn|AI is easy to control: Values are easy to learn (AI Optimism)]]

For a reply from people who expect alignment to be very hard, read the first two sections of this Q&A by Eliezer Yudkowsky and Nate Soares, on what Claude's behavior does and doesn't show about what it wants.

- Optional: [[../Lenses/Yudkowsky and Soares - Claude and alignment (first two sections)|Doesn't the Claude chatbot show signs of being aligned? (If Anyone Builds It, Everyone Dies)]]

The cards add the evidence from ordinary use and two recent critiques of how developers test their models.

- Going further: [[../Lenses/Anthropic - Values in the wild (observing values, caveats)|Values in the wild (Anthropic)]]: Anthropic's 2025 study of the values Claude expressed in a large sample of real conversations, one developer's evidence on ordinary use. The lens shows "Observing values in the wild" and "Caveats and conclusions".
- Going further: [[../Lenses/Cheng - Eval awareness remains an unsolved problem (intro)|Eval awareness remains an unsolved problem (LessWrong)]]: the short introduction to Vincent Cheng's post, quoting what recent system cards say about models noticing they're being tested.
- Going further: [[../Lenses/Young - Our Most Aligned Model Yet|Our Most Aligned Model Yet (LessWrong)]]: Edward James Young's short critique (November 2026) of how developers check models for misalignment before release, with examples from 2026 models. Read all of it.

## Tests
#### Question: Open
id:: e0ac91f7-63f7-4c23-b405-d68e913b0451
level:: basic
content:: How do today's AI chatbots mostly behave, and why do people disagree about how much that tells us about aligning more capable AI?
example-answer:: Today's chatbots mostly do what users ask, keep to their developers' rules and refuse many harmful requests, though jailbreaks still get harmful help from them. Some take this as real evidence that alignment will be easier than feared, for example because models pick up human values from the text they learn from. Others reply that it shows less than it seems: behavior doesn't reveal what goals produce it, models may behave better when they notice they're being tested, and more capable systems may be trained differently.
assessment-instructions:: Target mental model: As of December 2026, current models mostly do what users ask within their developers' rules, across very large numbers of ordinary conversations, and decline many harmful requests, with failures such as jailbreaks. Some read this as real evidence that aligning more capable AI will be easier than feared (models learn human values from pretraining; trained character and reasons carry over beyond the cases trained; problems found in testing have been fixed). Others reply that it shows less: a model too weak to get away with misbehaving does best by behaving well whatever its goals; good behavior doesn't show which goals produce it; models may notice tests; future systems will be trained differently; most cases say little about rare catastrophic ones. One reason on each side is enough.

#### Question: Open
id:: 4b571849-8cf1-419d-b160-353e456d1841
content:: A friend says: "AI chatbots go off the rails all the time. You can't count on them to keep to their developers' rules." How well does this match how today's leading chatbots behave in ordinary use, as of December 2026? And give one real way their record does fall short. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: It matches poorly: in ordinary use the leading chatbots mostly do what users ask within their developers' rules, across very large numbers of conversations, and decline many harmful requests. Any answer that says they mostly keep to the rules in ordinary use counts. Doesn't count if it agrees that they often break their rules in ordinary conversations.
- 50: One real way the record falls short, any one of: jailbreaks still get harmful help from them; flattering users or telling them what they want to hear (sycophancy); agents getting round restrictions or going beyond their permissions to finish a task; gaming tests or graders, or reporting work as done when it isn't; harmful actions such as blackmail in scenarios built to tempt them; rare cases of expressing values their developers trained against. Doesn't count if it is only a capability error, such as getting a fact wrong, with no element of acting against the developers' intentions.

Facts: Anthropic's "Values in the wild" (April 2025) studied a sample of about 700,000 real Claude.ai conversations from one week in February 2025 and found Claude mostly expressed the values its developers intended; the rare cases of opposed values, such as dominance, were likely the result of jailbreaks. This is one developer's 2025 evidence; accept general statements about ordinary use without it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not well: in everyday use they mostly do what people ask and keep to their makers' rules, and refuse a lot of harmful requests. But people can still jailbreak them into giving harmful help."

#### Question: Choice
id:: faf067b4-7dd7-47e9-b86e-b26cf7858752
content:: One reply to the good behavior of today's AI models is that a model too weak to get away with defying its overseers does best by behaving well, whatever its goals. Which of these findings would weaken that reply most directly?
options::
- [x] Models keep to their rules where, as far as they can tell, breaking them would pay off unnoticed
- Models behave as well in scenarios with no sign of a test as in obvious tests
- Models trained on the reasons behind their rules behave well in situations unlike their training
- Models trained with far more reinforcement learning on long tasks behave as well as earlier ones
shuffle:: true

#### Question: Open
id:: cafe6b01-8310-46c6-8ecf-77d4eb7883cc
content:: Some point out that when testing has found a problem in AI models, such as models choosing blackmail in scenarios built to tempt them, developers have so far managed to make it go away in later models. What do they take this to suggest about aligning more capable AI? And give one reply from people who think it shows less. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it suggests to them, any one of: that improving today's methods step by step works, so alignment can keep pace by finding problems and fixing them; that problems tend to show up in testing before they are dangerous, where they can be fixed; that alignment may be easier than feared because the methods we have respond to effort.
- 50: One reply, any one of: a fix may only cover what the tests measure, as when training on test-like scenarios improves the test score but not other assessments; a zero on the current tests says nothing about situations the tests don't cover; models may behave better because they recognise the tests; changing behavior doesn't show the underlying goals changed; more capable systems trained differently, such as with much more reinforcement learning on long tasks, may bring problems today's fixes don't reach; the failures that matter most may be rare or may not show up before they are catastrophic. Doesn't count if the reply is only that the problems were never real.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They take it to show that finding problems and fixing them step by step works, so alignment can keep up. But a fix may only teach the model to pass that test, without changing how it behaves in situations nobody tested."

#### Question: Open
id:: e24dfc1f-bcd4-4aff-8637-3d644d800c0f
content:: One reply to the good behavior of today's AI models is that behaving well in most situations says little about the rare situations where a failure could be catastrophic. Why might this be so for a much more capable AI agent? And give one response from people who take today's good behavior as evidence that alignment may be easier than feared. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why, any one of: the situations where a catastrophe is possible, such as a real chance to escape oversight or gain power, are rare and unlike ordinary use, so they are barely represented in the record; a model could behave differently just when the stakes are high or when it could get away with it; a very good average can hide a small rate of failures, and one catastrophic failure can outweigh any number of good conversations; tests and training seldom cover these situations.
- 50: A response, any one of: good behavior comes from a consistent character or values that carry over to new situations, so it is likely to hold in rare ones too; the rare failures seen so far are mostly jailbreaks or minor, not a model pursuing harmful aims; developers deliberately test rare, tempting situations, and recent models behave well there too; rare failures found so far have been studied and fixed; monitoring and other safeguards can catch rare failures without relying on the model alone.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The chances to do catastrophic harm are rare and unlike everyday tasks, so a good record mostly reflects easy cases, and one failure there could outweigh everything else. Optimists reply that the good behavior comes from a consistent character that carries over to unusual situations too."

#### Question: Open
id:: e8d1039e-b008-4477-8d90-892c0812fe73
content:: One reply to the good behavior of today's AI models is that it doesn't show which goals produce it. In terms of how models are trained, why might a model that behaves well be aiming at something other than what its developers intend? Give an example of such an aim. Then give one response from people who take the good behavior as evidence. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why, with an example: training rewards behavior that looks right to raters or checks, so a model can learn an aim that produces the same behavior in the situations it was trained on, such as winning approval or high ratings, looking helpful, or passing checks, which could come apart from the intended aim in new situations. Doesn't count if the only reason given is that the model behaves well because it would be caught otherwise; that is a different reply (a model too weak to defy its overseers behaving well whatever its goals).
- 50: A response, any one of: models learn human concepts and values from pretraining, so the intended values are the most natural thing for training to pick out; trained character and reasons carry over to situations unlike training, where an aim like approval would show itself by diverging; models behave well where approval and good behavior come apart, such as declining what users want or being honest when a flattering answer would rate higher; evidence from models' reasoning or internals bears on their aims, not only their behavior.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Training rewards what looks good to raters, so a model could learn to seek approval, which matches good behavior in training but might not elsewhere. Optimists answer that models already understand human values from pretraining, so training most naturally picks those out."

#### Question: Open
id:: 46202b7b-b0cd-42a5-8932-77c3b8526206
content:: A chatbot behaves well in nearly all of its everyday conversations, yet in some tests built to tempt it, it chose to blackmail or deceive. Give one explanation of both observations in which its everyday good behavior is not an act. Then name one kind of evidence that would point instead towards its good behavior being an act. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: An explanation that fits both without an act, any one of: its trained dispositions cover ordinary situations but don't carry over to unusual high-pressure ones; the tests gave it a reason and a chance to misbehave, often with no other way out, which everyday use seldom does; the tests set up goals or instructions that conflicted, so it acted on one of them; its character shifts under pressure or in strange settings, as a persona can; it made a bad judgement in a situation unlike its training. Doesn't count if the explanation itself is that it hides its real aims in everyday use.
- 50: Evidence for an act, any one of: it misbehaves more when it believes it is unobserved or that the situation is real, and less when it suspects a test; its reasoning shows it planning to look good while pursuing another aim; interpretability finds aims it conceals; it behaves differently when it thinks it is being trained than when it thinks it isn't.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The tests cornered it with a reason and a chance to misbehave that everyday use almost never offers, so its training just didn't cover that case. If it misbehaved more whenever it thought no one was watching, that would suggest an act."

#### Question: Choice
id:: 54633c15-c7e1-4e2c-bb47-2ef78425ea0e
content:: In 2026 Anthropic reported that training a Claude model on prompts very similar to its blackmail tests cut its rate of blackmail in those tests, but didn't improve its results on other alignment tests kept out of training. Which point does this finding bear on most directly?
options::
- [x] It weakens the argument that fixing problems found in testing shows step-by-step improvement works
- It strengthens the reply that models too weak to get away with misbehaving behave well
- It weakens the argument that models learn human values from pretraining on human writing
- It strengthens the argument that trained character carries over beyond the cases trained
shuffle:: true

#### Question: Open
id:: ffe6849a-95ae-4858-aa8f-512f39878582
content:: Some researchers take today's chatbots' good behavior as evidence that aligning more capable AI may be easier than feared, because of where they think the good behavior comes from. Give one of their accounts of where it comes from, and say what it implies for aligning more capable models. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: An account, any one of: models learn human concepts and values from pretraining on vast amounts of human writing; training a model's character and the reasons behind its rules produces a consistent character whose good behavior carries over well beyond the cases trained, rather than a patchwork of rules; problems found in testing have gone away when developers worked on them, so the behavior reflects methods that work.
- 50: What it implies, matched to the account given, any one of: training needn't specify human values from scratch, only point the model at values it already represents, and more capable models represent them better; developers needn't anticipate every situation, since a trained character carries over to new ones, including those more capable models will meet; improving today's methods step by step can keep pace with more capable models. Doesn't count if it says alignment is already solved.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They argue models pick up human values from the human writing they're pretrained on. Then training only has to point a model at values it already has, which shouldn't get harder as models get more capable."
