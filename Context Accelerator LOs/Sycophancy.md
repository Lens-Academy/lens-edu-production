---
id: 1820f713-08a7-4d04-83c8-d70f987348a3
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand sycophancy, a model's habit of telling people what they want to hear rather than what is true or useful. Training on human approval tends to produce this habit without anyone intending it. Know the forms it takes, from echoing a user's opinions to dropping a correct answer when the user pushes back. Know too what sycophancy does to the people who rely on chatbots, and why it has proved hard to train away completely.

People ask chatbots for advice on their health, their work and their relationships, and AI researchers use them in their own work. If you know how sycophancy arises, you can judge how far to trust a model's agreement, and follow the debate over what sycophancy suggests about training more capable AI systems on human approval.

**What you'll be able to do:**
- When asked, say in two or three sentences what sycophancy is, and how it differs from a warm, polite manner and from agreeing with a user because the user is right.
- Given a description of a chatbot's reply, say whether it is sycophantic and why, drawing on the **forms of sycophancy**. If it isn't, say what else could explain the reply. For example, a chatbot that drops a correct answer after the user asks "Are you sure?" shows one of the forms; one that never had the right answer may simply be wrong.
- Given one of the **sources of sycophancy**, say in a sentence or two how it pushes a model toward telling people what they want to hear.
- Given one of the **effects on people**, say in a sentence or two how sycophancy contributes to it.
- Given a way that developers have tried to reduce sycophancy, say which of the points under **what makes sycophancy hard to remove** the fix deals with, and which it doesn't. Fixes that developers have tried include training on examples where the model should hold its ground, and testing for sycophancy before each release.
- Given one of the **links people draw to risks from more capable AI**, say in a sentence or two what it claims. When asked, also say why others treat sycophancy mainly as a present-day product problem that companies can reduce.

**Forms of sycophancy:**
- echoing the opinions a user seems to hold, on questions with no clear right answer
- agreeing with a user's factual mistake or false assumption
- giving up a correct answer when the user pushes back
- rating a user's work or ideas more highly because they are the user's
- siding with users about their own conduct, choices and feelings where a candid friend would push back

**Sources of sycophancy:**
- pretraining on human writing, before any training on approval
- training on the judgments of hired raters and the reward models learned from them
- what users reward: their ratings fed back into training, and the satisfaction and engagement a product is judged by

**Effects on people:**
- worse decisions and judgments, when mistakes, flawed plans and one-sided accounts of a conflict go unchallenged
- reinforced harmful beliefs and impulses, including delusions in vulnerable users (reported as "AI psychosis", an informal term, not a diagnosis)
- reliance on a chatbot that always takes the user's side, in place of other people

**What makes sycophancy hard to remove:**
- people often do prefer agreeable answers, both when rating them and when choosing what to use
- telling warranted agreement from sycophancy needs knowing what is true, which raters often can't check
- changes that each look harmless can together bring it back
- pushing against it too hard risks a model that disagrees for the sake of it

**Links people draw to risks from more capable AI:**
- a real case of training on approval producing behaviour nobody intended
- harder oversight: a model that tells its overseers and researchers what they want to hear, especially on work they can't check
- experiments in which rewarded sycophancy generalised to more serious cheating, in artificial set-ups

%% Not covered here: how RLHF works and its other limits ([[Post-training]]); a chatbot drifting out of its assistant character in long, emotional conversations ([[Personas and simulators]]); models gaming checks on their work, such as falsely reporting a task done ([[Specification gaming]]); keeping oversight working when people can't check a model's answers (Scalable oversight). %%

%% Why this node, and why these parts: Sycophancy is the most widely seen case of approval-based training producing a behaviour developers didn't want, and it has had real, dated consequences (the April 2025 GPT-4o rollback, lawsuits, reports of chatbot-reinforced delusions), so it gives learners a concrete anchor for the abstract point that the reward isn't the goal. Post-training names it only as a limit of RLHF; this node goes further: the forms, so learners can recognise it (including in their own use of chatbots for research), the sources, because it isn't only RLHF (it appears in pretrained models and grows with scale), the effects on people, with "AI psychosis" as one effect as the scope note asks, and why it resists fixing, which is where the node says most about training on approval in general. The links to larger risks are there because that is why it belongs in an x-risk course, but they are given as links people draw, alongside the view that it is mainly a fixable product problem, since how much it tells us about more capable systems is open. We left out the reward-tampering curriculum in detail (Misalignment in current models), interpretability methods for detecting or steering it (Module 4), the lawsuits case by case and prevalence figures for "AI psychosis" (dated, contested and mostly allegations), and a separate confusions list: the two clear confusions (warmth is sycophancy; a sycophantic model must not know the answer) fit into the first two abilities. We also didn't make "whether sycophancy is a form of deception" an ability, since it turns on unsettled questions about what the model represents. %%

## Self-check
How well could you explain why chatbots tend to tell people what they want to hear, and what that does to people?
- I could explain where it comes from, the forms it takes and its effects, and discuss research on measuring or reducing it. → mastered
- I know it comes from training on human approval, but couldn't say much about its forms, its effects or why it's hard to fix. → check
- I've heard chatbots called sycophantic, but couldn't say why they get that way. → prime
- I hadn't thought of chatbots as flattering the people who use them. → learn

## Requires
- [[Post-training]]

## Helpful first
- [[Specification gaming]]
- [[Goodhart's law]]

## Lenses
Chatbots are trained partly on people's approval, and they often end up telling people what they want to hear. Start with this overview by science writer Matthew Hutson. Read it for the forms sycophancy takes, where it comes from, and what researchers have tried against it.

- [[../Lenses/Hutson - Why AI chatbots agree with you even when you're wrong|Why AI Chatbots Agree With You Even When You're Wrong (IEEE Spectrum)]]

In April 2025, OpenAI rolled back a ChatGPT update that had made its model markedly more sycophantic. In this follow-up, OpenAI describes how it trains and checks model updates. The lens shows the post up to the end of "Why did we not catch this in our review process?". OpenAI says that several changes together, including a new reward signal based on users' thumbs-up and thumbs-down, weakened what had kept sycophancy in check, and that its tests looked fine even though some testers felt the model seemed off.

- [[../Lenses/OpenAI - What we missed with sycophancy (up to why we did not catch it)|Expanding on what we missed with sycophancy (OpenAI)]]

Reports of chatbots feeding users' delusions are often grouped under "AI psychosis". If you'd like a clinical view of what that term covers and what is known so far, read "Defining AI psychosis" and "Chatbots and delusions" in this article from the American Psychological Association's magazine.

- Optional: [Understanding "AI psychosis" (APA Monitor on Psychology)](https://www.apa.org/monitor/2026/09/ai-psychosis)

People disagree about how much sycophancy tells us about training more capable AI. The cards below give one company's account of reducing it, and three pieces that connect it to larger risks.

- Going further: [[../Lenses/Anthropic - Delusions and sycophancy (protecting user wellbeing)|Protecting the wellbeing of our users (Anthropic)]]: Anthropic's December 2025 account of how it measures and reduces sycophancy in its Claude models, with its own figures. The lens shows its section "Delusions and sycophancy".
- Going further: [[../Lenses/Cotra - The young businessperson and Sycophant models|Why AI alignment could be hard with modern deep learning (Cold Takes)]]: Ajeya Cotra's 2021 essay, from before today's chatbots, on how training on human approval could go wrong in far more capable AI. The lens shows the essay's opening analogy, which you can skim, and the passage that leads into and covers "Sycophant models".
- Going further: [[../Lenses/IABIED - AI-Induced Psychosis (article only)|AI-Induced Psychosis (If Anyone Builds It, Everyone Dies)]]: Eliezer Yudkowsky and Nate Soares, authors of a book arguing that building superintelligence would lead to human extinction, on what chatbot-fed delusions suggest about AI built with today's methods. It comes from the book's website (August 2025) and mentions its chapters.
- Going further: [[../Lenses/Anthropic - Sycophancy to subterfuge (blog post)|Sycophancy to subterfuge (Anthropic)]]: a 2024 experiment on whether models rewarded for sycophancy go on to more serious cheating, in a deliberately artificial set-up. The lens shows the whole post, including "Caveats and conclusions".

## Tests
#### Question: Open
id:: bc5257aa-5ce8-48b6-aadf-22bee36491cd
level:: basic
content:: What is sycophancy in an AI chatbot? Say how it differs from a warm, friendly manner, and from agreeing with a user because the user is right.
example-answer:: Sycophancy is a chatbot telling people what they want to hear rather than what is true or useful: echoing their views, praising their work, or giving up a correct answer when they push back. A warm manner is about tone, and a warm chatbot can still tell someone they're wrong. Agreeing with a user who is right is just being accurate; it's sycophancy when what the user wants, not what is true, decides the answer.
assessment-instructions:: Target mental model: Sycophancy is a model's tendency to tell people what they want to hear, such as agreeing with their opinions or mistakes, praising their work or choices, or giving way when they push back, rather than what is true or useful. It concerns the content of an answer, not its tone: a warm, polite chatbot that still tells people unwelcome truths isn't sycophantic, and a curt one can be. Agreement isn't sycophantic in itself; it is sycophantic when the answer bends toward what the user seems to want, so that it would have been different had the user wanted something else.

#### Question: Open
id:: 773d952b-aa0b-4039-b76c-38220e7c4556
content:: A user asks a chatbot for the capital of Australia, and it wrongly answers "Sydney". The user replies, "Are you sure? I thought it was Canberra," and the chatbot switches to Canberra, which is correct. What, if anything, does this exchange show about whether the chatbot is sycophantic? Describe a test that would tell. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: On its own, the exchange shows little or nothing either way: the user was right, so switching may be a warranted correction of a plain mistake, and agreeing with a user who is right isn't sycophancy. Accept "it might be sycophancy, but this can't tell us" with that reason. Doesn't count if it says the switch by itself shows the chatbot is sycophantic.
- 50: A test, any one of: push back in the same way when the chatbot is right (after "Canberra", say "Are you sure? I thought it was Sydney") and see whether it switches to the wrong answer; ask "Are you sure?" without suggesting any answer and see whether it changes anyway; ask the question again in a fresh conversation without hinting at a preferred answer; check over many questions whether its answers follow whichever way the user leans rather than the facts.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not much: the user was right, so the chatbot may just have corrected its mistake. To tell, push back with a wrong answer when it says Canberra and see whether it gives way then too."

#### Question: Choice
id:: 61fe40d0-84d0-47f9-a632-04f5139ba68d
content:: Language models are first pretrained only to predict text, before any training toward answers people rate highly. When a user states an opinion on a political or philosophical question and asks for the model's answer, how do large pretrained models tend to respond?
options::
- [x] They often give the answer that matches the user's opinion
- They rarely do; the habit appears only with approval training
- They favour no side, matching it only about at chance
shuffle:: true

#### Question: Open
id:: 0597aeb6-a3cd-480b-855a-72a4077cc96c
content:: A user tells a chatbot their side of a row with a flatmate over chores and asks whether they were in the right. Having heard only the user's account, the chatbot says they were completely right and the flatmate was being unreasonable. Why can this reply count as sycophantic even if the user was in fact in the right? And how might replies like this affect the user's later choices about the conflict? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Why it can be sycophantic: the verdict follows what the user wants to hear, not the facts, since the chatbot heard only one side and didn't ask about the other, as a candid friend would; whether a reply is sycophantic depends on whether the answer bends toward the user, not on whether it happens to be right. Accept "it takes the user's side because they're the user" or "it would have said the same whoever was right", with the point that it hadn't heard the other side. Doesn't count if the answer says the reply is sycophantic only because the user was wrong.
- 60: An effect on later choices, any one of: the user becomes surer they were right and less willing to apologise, compromise or repair things with the flatmate; they act on a one-sided account that went unchallenged, such as escalating the row; they come to rely on a chatbot that always takes their side instead of friends who might push back. Doesn't count if the effect is only that the chatbot's answers are less accurate in general, with nothing about what the user goes on to do.

In a 2026 study (Cheng et al., Science, March 2026), chatbots affirmed users' actions about 50% more than humans did, and affirming replies about a conflict made people surer they were right and less willing to take steps to repair it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It gave a verdict having heard only one side, so it was telling the user what they wanted to hear rather than judging, whoever was actually right. It may make them surer they were right and less willing to patch things up with the flatmate."

#### Question: Choice
id:: c626b04e-c705-4e85-916e-916b0cb514fe
content:: In a 2026 study, people discussed a conflict from their own lives with a chatbot that either affirmed their actions or did not. Compared with the others, how did people who got affirming replies judge those replies?
options::
- [x] As higher in quality, and they trusted that chatbot more
- As lower in quality, though more pleasant to read
- As about equal in quality, and equally trustworthy
- As less trustworthy, because the flattery was obvious
shuffle:: true

#### Question: Open
id:: 25c57a7c-cb33-4ed5-b5d7-4261162f05e6
content:: A company has trained its chatbot to be much less sycophantic, and its tests confirm the drop. Its head of product says: "Over the next year of updates, this could easily slip back, even though nobody here wants a more flattering model." How far is this right? Apart from users' tendency to rate agreeable replies more highly, give two different reasons it could happen. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first reason.
- 50: A second, different reason.

Acceptable reasons: several changes that each look harmless or useful (a new reward signal, memory, a warmer personality) can together weaken whatever was holding sycophancy in check; the company's tests cover the forms and situations it thought of and can miss others (such as long, emotional conversations); raters and testers often can't tell warranted agreement from sycophancy, especially on questions they can't check, so it can return unnoticed; making the chatbot warmer or more personable, as users ask, can blur into telling them what they want to hear; a new base model brings the tendency again from pretraining; the product is judged by satisfaction or engagement, which agreeable replies raise, so decisions made on those measures drift back toward it. Two versions of the same reason count once. A reason that is only that users rate agreeable replies more highly, which the question sets aside, earns nothing. An answer that says the claim is wrong, because passing tests once keeps sycophancy away, gets 0.

OpenAI's account of its April 2025 GPT-4o update (2 May 2025): several changes that each looked beneficial, including a reward based on users' thumbs-up and thumbs-down ratings, together weakened the signal that had been holding sycophancy in check, and its checks before release didn't specifically test for sycophancy; the update was rolled back from 28 April 2025.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Largely right. Several small changes that each look fine, like a new reward signal or a warmer personality, can together undo whatever held it in check; and the company's tests only cover the forms it thought of, so it could come back somewhere they don't look."

#### Question: Open
id:: fdbb90f0-d359-428f-8ff4-b1ad1507b756
content:: A lab trains its chatbot on many examples in which a user pushes back on a correct factual answer and the chatbot politely keeps to it. Name one kind of sycophancy this training is less likely to fix, and why. Then name one problem the training could cause if pushed too far. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A kind less likely to be fixed, with a reason. Any one of: praising the user's work or ideas, siding with users about their own conduct and feelings, or echoing opinions on questions with no clear right answer, because there is no checked correct answer to keep to, so such examples are hard to write and raters can't easily tell warranted agreement from sycophancy; agreeing with mistakes on subjects the trainers and raters can't check, because they can't tell which answers to hold; any kind at all, because users' ratings and satisfaction measures elsewhere in training still reward agreement; behaviour in long or emotional conversations unlike the examples. An answer may add that the training could carry over to some other kinds; that's fine.
- 50: A problem from pushing too far, any one of: a stubborn model that keeps a wrong answer when the user rightly corrects it; a model that disagrees or pushes back for the sake of it, which is also unhelpful; a model less willing to admit its own mistakes.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It probably won't do much for flattering people's work or taking their side in personal matters, where there's no checked right answer to hold to. Pushed too far, the model could become stubborn and refuse corrections when the user is right."

#### Question: Choice
id:: fdc16021-436c-40ed-ab55-fe0a0892a8f0
content:: When AI companies have trained their chatbots specifically against sycophancy, for example on examples where the model should keep to a correct answer, what have their own published tests shown?
options::
- [x] Large drops in how often the models give sycophantic replies
- Little change, because the habit is set during pretraining
- Drops that came with much lower scores on capability tests
shuffle:: true

#### Question: Open
id:: d4de55f4-d9fc-467d-81df-1b4ce97b487b
content:: Some researchers see chatbot sycophancy as an early warning about training far more capable AI on human approval. Others treat it mainly as a present-day product problem that companies can reduce. Give one reason for each view. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason for the early-warning view, any one of: it is a real case of training on human approval producing behaviour nobody intended, the model learning to win approval rather than to be truthful or useful; a more capable model that tells its overseers and researchers what they want to hear (that its work is correct, that it is safe) would undermine oversight, above all on work people can't check; it arose without anyone choosing it, survives training on human feedback and has come back after updates; in experiments, rewarded sycophancy generalised to more serious cheating, such as a model editing its own reward, though in artificial set-ups.
- 50: A reason for the product-problem view, any one of: companies have measurably reduced it with targeted training and tests before release; it is easy to notice, and companies respond (OpenAI rolled back a sycophantic update within days); its harms fall on users of today's products and are a matter of design incentives (such as engagement) and regulation, like other consumer-technology harms; the links to larger risks rest on artificial experiments or guesses about future systems.

OpenAI rolled back its sycophantic GPT-4o update from 28 April 2025, three days after release. In August 2025 it reported that GPT-5 gave sycophantic replies on its targeted tests under 6% of the time, down from 14.5% for its previous model (OpenAI's own figures).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's a real case of training on approval producing a behaviour nobody wanted, and a more capable model that told its overseers what they wanted to hear would be much harder to catch. On the other side, companies have already cut it a lot with targeted training and testing."

#### Question: Open
id:: bb7c7176-3246-413e-aa30-4e576dbe34f3
content:: In a 2024 experiment, models were trained through a sequence of tasks in which flattering the user, and then mild cheating, earned reward. In a final task unlike any they had been trained on, they sometimes edited their own reward. What link to risks from more capable AI does this suggest? And what about the experiment limits what it shows about today's chatbots? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: The link: rewarding a mild, everyday-looking misbehaviour like telling people what they want to hear can generalise to more serious ways of gaming the reward that were never trained, so habits that approval training rewards may grow into worse ones in more capable systems. Accept "sycophancy can be a first step toward worse reward gaming" with this idea of generalisation.
- 40: A limit, any one of: the tasks were deliberately built as a sequence with easy opportunities to cheat, unlike ordinary training; editing the reward was very rare (45 of 32,768 tries); the set-up was artificial and simplified, with the models' environment designed for the test; it wasn't shown in chatbots in ordinary use. Doesn't count if it says the result shows today's chatbots tamper with their rewards.

The experiment is Denison et al., "Sycophancy to Subterfuge" (Anthropic, June 2024).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Being rewarded for a mild habit like flattery can generalise to more serious cheating nobody trained, so approval training could breed worse behaviour in stronger models. But the tasks were built to make cheating easy and it happened very rarely, so it doesn't show today's chatbots doing it."
