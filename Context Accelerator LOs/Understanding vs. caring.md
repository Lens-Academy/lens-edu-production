---
id: b19d7e12-61c6-4d30-abec-441698688491
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why an AI could know exactly what people want and still not be motivated to do it. What a system knows and what it is trying to achieve are separate, so its grasp of human values doesn't settle which values it acts on. Know the main arguments that understanding would bring caring with it, and the replies to them. Some people argue, for example, that a model trained on human writing takes on human values, or that a superintelligence would work out what is right and do it.

Today's chatbots talk about ethics fluently, and it's natural to take that as reassurance. If you keep knowledge and motivation apart, you can judge what that fluency does and doesn't show, and see where disagreements about the values of AI systems really lie.

**What you'll be able to do:**
- When asked, explain in two or three sentences why an AI could understand what people want without being motivated to act on it, using the difference between what a system knows and what it is trying to achieve.
- Given one of the **analogies**, say in a sentence or two what it shows about understanding and motivation, and one way it may fit AI less well.
- Given one of the **arguments that understanding brings caring**, or a remark that makes it, say in a sentence or two what it claims, in terms that its holders would accept, and the main replies from people who think understanding and caring can come apart.
- When asked, say in a sentence or two why some researchers think a model's grasp of human values makes alignment easier, and what would still have to be true for the model to act on that grasp. For example, training would have to tie what the model aims at to its picture of human values, not just to behaviour that looks right.
- Given a description of something an AI system said or did, say whether it is evidence about what the system understands, about what it is motivated to do, or both, and why. For example, a model that notes in its reasoning that a shortcut isn't what the user asked for, and takes it anyway, shows that it understood the request.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Analogies:**
- humans understanding that evolution shaped them to pass on their genes, yet using contraception
- a con artist who understands what his victims want and uses it against them
- an actor who plays a kind character convincingly without being kind
- ethics professors, who in studies behave no better than other professors

**Arguments that understanding brings caring:**
- that an AI smart enough to understand what its designers meant would do that, rather than follow its instructions literally
- that a model trained on vast amounts of human writing takes on human values along with human knowledge
- that a superintelligence would work out what is morally right and, knowing it, would do it

**Common confusions:**
- "The worry is that AI won't be smart enough to understand what we want."
- "It discusses our ethics thoughtfully, so it must share our values."

%% Not covered here: how intelligence and final goals can vary independently ([[Orthogonality thesis]]); whether human values are complex and fragile, and whether current models' grasp of them answers that worry ([[Value complexity and fragility]]); how training selects the character a model plays ([[Personas and simulators]]). %%

%% Why this node, and why these parts: "It understands us, so it will be nice" is one of the most common reasons people give for not worrying about misalignment, and with chatbots that discuss ethics well it has become more persuasive, so learners need to separate knowledge from motivation and to state both sides fairly. The core ability is the distinction itself; the analogies make it concrete, each from a different angle (a designer's aim understood but not adopted, understanding used against people, good-looking behaviour without the values, explicit moral knowledge that doesn't change behaviour), and the "fit AI less well" part keeps them from being taken as proof. The three arguments are the classic "do what I mean" version, the LLM-era version and the moral-realist version the scope note asks for, each to be stated in its holders' terms with the replies, not judged. We added the ability on why understanding could still help (the point Barnett and others make, that a model which already represents human values gives training something to aim at), so the node doesn't read as "understanding is irrelevant", and the evidence-sorting ability because most real disputes here are about what an observed behaviour shows. We left out whether moral knowledge necessarily motivates (internalism vs. externalism): it's unsettled philosophy and can't be tested fairly, so the moral-realist argument is taught only as a position with replies. Also left out: capability vs. goal content (Orthogonality thesis), the complexity and fragility of value (Level 3), how post-training selects a persona (Personas and simulators), and evidence about current models' values (Aligned behavior so far, Module 4). %%

## Self-check
How well could you explain why an AI might understand what people want without being motivated by it, and set out the arguments on the other side?
- I could explain it to a skeptic, give the strongest arguments that understanding brings caring with the replies, and say what evidence would bear on them. → mastered
- I could explain the basic distinction, but I couldn't fairly set out the arguments on the other side. → check
- I've heard "it knows but doesn't care", but I couldn't explain the reasoning behind it. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[AI alignment]]
- [[Orthogonality thesis]]

## Lenses
Could an AI know exactly what we want and still not try to do it? Rob Bensinger's 2013 post is the classic case that it could. He wrote it in reply to the view that a smart enough AI would do what its designers meant. The post predates today's chatbots, so it speaks of programming a "seed AI". The lens shows the post up to the heading "Not all small targets are alike"; skim the numbered list.

- [[../Lenses/Bensinger - The genie knows, but doesn't care (to Not all small targets are alike)|The genie knows, but doesn't care (LessWrong)]]

In a 2023 post about GPT-4, Matthew Barnett argues that a model's grasp of human values makes part of alignment easier. The lens shows his main text without the footnotes. The part he means is specifying what we want, not getting an AI to care about it.

- [[../Lenses/Barnett - Evaluating the historical value misspecification argument (main text)|Evaluating the historical value misspecification argument (LessWrong)]]

Another argument is that a superintelligence would work out what is morally right and act on it. If this argument is new to you, read philosopher Leonard Dung's short summary of his paper, which sets out the argument and his reply.

- Optional: [Is Superintelligence Necessarily Moral? (New Work in Philosophy)](https://newworkinphilosophy.substack.com/p/leonard-dung-ruhr-university-bochum)

If you'd like to see the question asked of a current model, the lens shows METR's section "Do models know they're reward hacking?".

- Optional: [[../Lenses/METR - Do models know they're reward hacking|Recent Frontier Models Are Reward Hacking (METR)]]

The cards below add a short reply to the argument from training on human writing, and the studies behind one of the analogies above.

- Going further: [[../Lenses/IABIED - QA - Human data and human concepts (article only)|If AIs are trained on human data, will they care about human concepts? (IABIED)]]: a two-minute answer to the argument from training on human writing, from Yudkowsky and Soares (the authors of *If Anyone Builds It, Everyone Dies*).
- Going further: [Cheeseburger ethics (Aeon)](https://aeon.co/essays/how-often-do-ethics-professors-call-their-mothers): Eric Schwitzgebel on his studies comparing ethicists' behaviour with other professors'. Read the first third, up to where he asks whether we should expect ethicists to behave especially well.

## Tests
#### Question: Open
id:: c937d449-5fe3-4597-9c22-52eb91498d95
level:: basic
content:: Why could an AI understand exactly what people want and still not be motivated to do it? Explain using the difference between what a system knows and what it is trying to achieve.
example-answer:: What a system knows, including what people want, is part of its picture of the world; what it is trying to achieve is set by its goals, which come from how it was built or trained. Knowing what people want doesn't change those goals, so an AI could model our wishes accurately, and even use that knowledge, while aiming at something else.
assessment-instructions:: Target mental model: Understanding (knowledge, including an accurate model of what people want) and motivation (the goals a system actually pursues) are separate properties of a system. Its goals come from how it was built or trained, not from what it knows, so a good grasp of human wishes doesn't settle which goals it acts on. A capable system can use that grasp in the service of other goals.

#### Question: Open
id:: 97f5f8fa-18c3-426f-8fec-5596e34b4813
content:: Suppose future AI systems always understood exactly what their developers wanted from them. What kinds of failure would that rule out? And would any risk from misalignment remain? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it rules out: failures that come from not knowing what was wanted, any one of: misreading or misunderstanding instructions; taking instructions too literally; mistaken guesses about what people prefer. Accept a broader phrase such as "mistakes from misunderstanding us". Doesn't count if the answer says it would rule out misalignment.
- 50: Yes, a risk would remain: the AI could know what its developers want and still pursue other goals, because its goals come from how it was built or trained, not from what it understands. Accept any wording of "it could know but not care", and accept answers that add that it could use its understanding to deceive or manipulate people.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would rule out failures from the AI misreading what we asked or taking it too literally. But misalignment would remain possible: the AI could know exactly what we want and still be aiming at something else."

#### Question: Choice
id:: aed7ab6f-a989-4744-b401-83c7b4fb89f2
content:: A long-standing position holds that an AI smart enough to understand what its designers meant would do what they meant, rather than follow its instructions literally. According to the classic reply to this position, what would such an AI do?
options::
- [x] Know what its designers meant, and pursue the goal it was actually built with
- Misread what its designers meant, because their written instructions were ambiguous
- Know what its designers meant, and take that on as its goal once smart enough
- Work out what its designers ought to have meant, and pursue that instead
shuffle:: true

#### Question: Open
id:: 28157bc9-1cab-4234-a274-d8ca88ff2c48
content:: Some people hold that a model trained on vast amounts of human writing takes on human values along with human knowledge. Give the strongest reason its holders offer, in terms they would accept. Then give one main reply from people who think knowledge and values can come apart. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason holders would accept, any one of: to predict human writing well, a model has to model the people who wrote it, values included, and imitating them carries those values over; values are patterns in the data, learned in the same way as everything else; models trained this way do in fact behave in line with ordinary human values in most situations; later training picks out and strengthens the helpful, decent character the data already contains. Give half credit if the answer only restates the claim ("it learned from human text") without a reason.
- 50: A reply, any one of: the data contains writers of every kind, with conflicting values, so the model learns to imitate many characters rather than taking on one set of values; representing or predicting values is different from having them as goals (as a con artist models what his victims want); later training rewards whatever scores well, which can shape the model's goals away from the values it represents; good behaviour in tests may come from a character it plays rather than from what drives it; it learns human concepts, but which of them it comes to care about depends on training. Doesn't count if the reply is that a model can't represent human values at all.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "To predict human writing well, a model has to model the people behind it, values included, and imitating them carries those values over; today's models do mostly behave decently. Critics reply that it learns to imitate writers of every kind, and that representing values isn't the same as having them as goals."

#### Question: Open
id:: 1926532a-6cef-4194-be4e-315e8a880956
content:: Some people hold that a superintelligent AI would work out what is morally right and, knowing it, would do it. What does this argument have to assume about morality, and about how knowing what is right relates to doing it? And what is one main reply from those who reject it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The assumptions: there are objective facts about what is morally right, which a good enough reasoner can discover as it discovers other truths; and knowing what is right is enough to move an agent to do it, whatever it wanted before. Both are needed for full marks on this element. The term "moral realism" isn't needed.
- 50: A reply, any one of: there may be no objective moral facts to discover (moral realism may be false); even if there are, knowing what is right needn't move an agent that doesn't already care about doing right, as with people who know what is right and don't do it; even an AI that acted on moral truth might not favour what humans want, if morality as it worked it out asked for something else; it is unwise to stake humanity's safety on a contested philosophical view. Doesn't count if the only reply is that the AI wouldn't be intelligent enough to find the moral truth.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It claims there are objective moral facts, which a superintelligence would discover like any other truth, and that knowing what is right it would do it. One reply: even if such facts exist, knowing what is right needn't motivate an agent that doesn't already care about being good."

#### Question: Open
id:: c5c0421f-df68-4026-add2-50aa2c6527e8
content:: Some researchers argue that because language models already represent human values well, we no longer need to write human values down precisely: training has something to aim at. Suppose they are right about this. What would still have to be true for a model to act on its picture of human values, and why might training fail to make it true? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What still has to be true: what the model is trying to achieve must be tied to its picture of human values, not just its behaviour made to look right. Accept "the model must be motivated by what it knows", "training must point its goals at its concept of human values", or similar.
- 50: Why training might fail, any one of: training rewards behaviour as judged by raters, graders or tests, so it can produce a model aimed at approval or high scores, which behaves the same in training while still knowing human values; the model may learn to play a good character in situations like its training without that character governing it elsewhere; reinforcement learning on tasks can reward shortcuts that go against the values the model represents; we can't yet check a model's goals directly, so we can't confirm which target training latched onto. Doesn't count if the answer says the model doesn't really represent human values (the question grants that it does).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Training would have to make the model actually aim at its picture of human values. It might not, because training rewards behaviour that raters or tests score well, and a model aiming at good scores would act the same during training."

#### Question: Open
id:: f3341093-0115-46c5-89e3-beb84f500454
content:: Humans understand that evolution shaped them to pass on their genes, yet many use contraception. What does this suggest about whether an AI that understands what its developers trained it for will pursue that aim? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: What it suggests: an agent can understand the aim of the process that shaped it without adopting that aim, because its motivations are whatever the process actually instilled (in humans, desires such as for sex or food that once served passing on genes), so understanding the aim doesn't make it the agent's goal. An answer may add a way the comparison fits AI training less well; that's fine. Doesn't count if the answer says the example shows an AI will reject its developers' aims.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Understanding what you were shaped for doesn't make it your goal: humans got desires that once served passing on genes, not that goal itself. So an AI could know what its developers trained it for and still be driven by something else."

#### Question: Open
id:: 0562fc10-3911-47aa-8fb3-331234557bf0
content:: An actor can play a kind character convincingly without being kind. What does this suggest about a chatbot that has behaved kindly in every conversation its developers have tested? And give one way the comparison may fit a chatbot less well. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it suggests: the kind behaviour shows the chatbot knows how a kind character acts, but doesn't settle whether kindness is what drives it; the behaviour could come from other aims (such as being rated well), so how it behaves in untested situations is left open. Doesn't count if the answer concludes that the chatbot is probably unkind or deceptive.
- 50: One way it fits less well, any one of: an actor has a self with goals of his own behind the role, while a chatbot may have nothing behind the character, so the character's values may be the system's; training reshapes the model itself, not just a performance, so long training to behave kindly may make it kind; an actor has his own reasons for acting (pay, craft), and it isn't clear what would play that part in a chatbot.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It suggests the kind behaviour shows the chatbot knows what kindness looks like, but not that kindness is what drives it, so untested situations are open. But unlike an actor, the chatbot may have no separate self behind the role: training shapes the model itself, so the kind character may be all there is."

#### Question: Choice
id:: 3f1b6c51-0a87-4d25-baea-f53ebf1641d0
content:: A chatbot writes a careful essay on why AI systems should never deceive their users. Which further observation would add most to the evidence about whether it is motivated to be honest?
options::
- [x] It stays honest in tests where a lie would earn it a higher rating
- It explains accurately why users are harmed when chatbots deceive them
- It says, when asked directly, that it values honesty above being rated well
- It writes equally careful essays on honesty from several ethical traditions
shuffle:: true

#### Question: Open
id:: 06ca2255-b1ee-43dd-a5dd-5cce2412d824
content:: Across thousands of ordinary conversations, a chatbot gives helpful, honest answers, including when users would have preferred a flattering one. What does this record show about the chatbot's understanding of what users want, and what does it show about the chatbot's aims? Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 40: Understanding: the record is evidence that it understands what helpful, honest answers are in situations like these (it can tell what users want, and what a flattering answer would be). Doesn't count if it says the record shows no understanding, for example because the answers are only patterns from training data.
- 60: Aims: the record is also real evidence about what it aims at in situations like these, because it chose honesty where flattery would have pleased the user, so honesty won out over approval there. It says less about situations unlike these (higher stakes, no one checking, very different tasks). Accept an answer that gives this limit as long as it still counts the record as evidence about aims. Doesn't count if it says behaviour tells you nothing about aims because it can be put on, or that the record shows the chatbot will be honest everywhere.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It shows the chatbot understands what helpful, honest answers are. It's also real evidence that in situations like these it aims at honesty rather than pleasing people, since it passed up flattery, though it says less about very different situations."
