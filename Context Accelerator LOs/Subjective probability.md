---
id: c535b9f8-6e13-437e-b9de-df37235b713a
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand probabilities as degrees of belief. Then you can read an estimate like "a 10% risk of AI catastrophe" for what it is: a statement of someone's uncertainty, not a frequency that someone has measured. Be able to say what such a number claims and what it doesn't, and to correct the common ways people misread it.

**What you'll be able to do:**
- When asked, say in a sentence or two what it means to treat a probability as a degree of belief, and how that differs from a frequency measured over many repeated cases.
- Given a probability statement, such as the odds on a die, a weather forecast or an estimate of AI risk, say whether it rests mainly on a measured frequency or expresses someone's degree of belief.
- Given an estimate such as "a 10% chance of AI catastrophe this century", say in a sentence or two what it claims about the speaker's uncertainty and what it doesn't claim.
- Given two people who put different probabilities on the same event, say how both numbers can be reasonable degrees of belief.
- Given a vague phrase such as "a real possibility" or "unlikely", say why a number can state the same belief more clearly.
- Given one of the **common misreadings**, or a new remark that makes the same mistake, say in a sentence or two what is wrong with it.

**Common misreadings:**
- "It's never happened before, so any probability for it is meaningless."
- "Either it happens or it doesn't, so it's 50/50."
- "A number as exact as 10% must come from a measurement or a calculation."
- "It didn't happen, so the person who said 10% was wrong."

%% Not covered here: the actual estimates of AI risk and how far they spread ([[Probability of AI catastrophe]]); how to judge and score someone's estimates (Calibration); how degrees of belief should change with evidence (Bayesian updating). %%

## Self-check
When someone gives a number like "a 10% chance of AI catastrophe", how well do you understand what kind of number that is?
- Well. I could explain it to a sceptic, and I put numbers like that on my own beliefs. → mastered
- Well, but I don't put numbers on my own beliefs. → check
- Roughly, but I couldn't explain it to a sceptic. → prime
- Not really. → learn

## Requires

## Helpful first
- [[../_deprecated/Context Accelerator LOs/Bayesian updating]]

## Why it matters
%% Why this node, and why these parts: We're including this node because almost every number learners will meet about AI risk and timelines is a personal estimate, and people both over-read these numbers as measurements and dismiss them as meaningless. The core contrast between degree of belief and measured frequency is what makes both mistakes visible, so it comes first, with a classification ability to make it concrete. The abilities on what a single estimate claims and on why two people can reasonably differ prepare learners to follow disagreements over p(doom) without concluding that someone must be lying or that the numbers are worthless. Words vs. numbers is included because it's the main practical reason people state probabilities at all. The misreadings are the ones that come up in conversations about AI risk and that people on all sides would accept are mistakes. We left out the philosophy of interpretations of probability and the formal theory, which don't change what learners do, and the actual estimates, which belong to Probability of AI catastrophe. %%

Most numbers you'll see about AI risk are people's degrees of belief, not measurements. Once you understand that, you can follow what the numbers actually claim, without either treating them as hard fact or dismissing them as meaningless.

## Lenses
Read the short AISafety.info piece to see how degrees of belief apply to AI-risk numbers, then the ACX essay, which answers most of the misreadings in the summary. If you're unsure why two well-informed people can give different numbers for the same event, add the LessWrong post. The Kent essay is optional.

- [[../Lenses/alexander-in-continued-defense-of-non-frequentist-probabilities|In Continued Defense Of Non-Frequentist Probabilities (Astral Codex Ten)]]: why it makes sense to put a probability on a one-off event like AI destroying humanity, why 50% isn't the default for "it either happens or it doesn't", why a number says more than "unlikely", and why forecasters' numbers are still useful (March 2024, 12 min).
- [[../Lenses/aisafety-what-is-p-doom|What is "p(doom)"? (AISafety.info)]]: a short primer on reading an AI-risk number as a degree of belief, not a past frequency or the output of a formal model, with a sports example of a game never played before and why people state numbers instead of words like "optimistic" (February 2025, 3 min).
- [[../Lenses/yudkowsky-probability-is-in-the-mind|Probability is in the Mind (LessWrong)]]: probability as a description of what you know, not a property of the world; a biased coin and simple puzzles show why people with different information rightly give different numbers (March 2008, 7 min).
- [[../Lenses/cia-words-of-estimative-probability|Words of Estimative Probability (CIA, Sherman Kent)]]: a classic intelligence-analysis essay on how the phrase "serious possibility" was read as anything from 20% to 80%, and a proposal to tie estimative words to numbers (1964, 15 min).

## Tests
#### Question: Open
id:: 602ff010-d916-4a8f-9fdc-936f8bb298c1
content:: Probabilities are often explained as how often something happens over many repeated trials. What does it mean instead to treat a probability as a degree of belief? Use the chance of rolling a six on a fair die and the chance of an AI catastrophe this century to show how the two readings differ. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says that a degree of belief is how confident a person is that something will happen or is true, given what they know: it describes their uncertainty, not something counted in the world. Any wording of "how strongly someone expects it" counts.
- 50: Contrasts the two examples: the die's 1 in 6 matches how often a six comes up over many rolls (it can be checked by rolling, or follows from the die's symmetry), while this century's AI catastrophe happens once or not at all, so there are no repeated cases to count and the number can only express someone's confidence. Accept also the point that the die's 1 in 6 can be read either way, since a degree of belief can match a known frequency. Doesn't count if it also says the AI number is therefore meaningless or arbitrary.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A degree of belief is how confident someone is, given what they know. For a die, 1 in 6 matches how often sixes come up over many rolls; this century happens only once, so a probability of AI catastrophe can't be a frequency and instead states how sure the speaker is."

#### Question: Choice
id:: 3df26387-040c-4c8e-a4ac-bd9a58fdabeb
content:: Which of these probabilities rests most directly on a measured frequency, a count of how often something happened across many comparable cases?
options::
- [x] "1 in 100 users get a rash," printed on a medicine's information leaflet
- "A 10% chance of human extinction or similar," the median in a large survey of AI researchers
- "A 70% chance the bill passes," the price on a heavily traded prediction market
- "A 1 in 3 chance of a crewed Mars landing by 2040," from a panel of space engineers
shuffle:: true

#### Question: Open
id:: 28c3432a-73e3-4b9a-9051-958477c24337
content:: Some people say it makes no sense to put a probability on AI causing human extinction, because it has never happened before. Name one other event that has never happened before, or can happen only once, that people give probabilities for in practice. Then say what such a probability expresses, and why it can be meaningful without past cases to count. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: A fitting example: any event without a run of identical past cases, such as a particular election or referendum, a new company's success, the first crewed Mars landing, the outcome of a specific court case, or a sports match between teams that have never met.
- 70: Says the probability expresses the speaker's degree of belief (how confident they are, given what they know), and that this uncertainty exists, and can be reasoned about, whether or not there are past cases; evidence other than frequencies (arguments, related cases, trends, expert knowledge) can inform it. Doesn't count if it also says such numbers are arbitrary or that any number is as good as another.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A first crewed Mars landing before 2040. The probability states how confident someone is given what they know; you can be more or less sure of something that has never happened, and arguments and related evidence can inform how sure."

#### Question: Choice
id:: 2f79329c-4733-4123-b1ab-6723cbe67e4b
content:: An AI researcher puts her probability of an AI catastrophe this century at 10%. Which of these does that number express?
options::
- [x] She is as confident of catastrophe as of drawing a 0 from the digits 0 to 9
- About one in ten past technologies this powerful ended in a catastrophe
- She sees no need to worry, since 10% is well below even odds
- The true risk, once someone measures it, will turn out close to 10%
shuffle:: true

#### Question: Open
id:: 9bc616c7-3340-4f48-8e95-788d92ec0e1b
content:: An article says that when an AI researcher gives a 10% chance of AI catastrophe this century, the figure "must come from a detailed model or dataset, since nobody would pick such an exact number from a hunch." How could the researcher arrive at 10% with no model or dataset, and what does choosing 10% rather than, say, 1% or 50% convey? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says the researcher can weigh the arguments, evidence and considerations they know and state how confident that leaves them as a number. Any description of turning a judgment or degree of belief into a number counts, such as asking what odds they would bet at, or comparing with events whose chances are known.
- 50: Says the number gives a rough level of confidence, not a precise measurement: 10% says roughly "unlikely but a real chance", clearly different from 1% (a remote chance) or 50% (a toss-up). Any answer that the number conveys roughly how confident they are, more clearly than words, counts. Doesn't count if it says the exact number shows the estimate was measured or is accurate.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "She weighs the arguments she knows and asks how confident she is, for instance what odds she'd accept on a bet. 10% isn't meant to be exact: it says she thinks catastrophe unlikely but far from remote, unlike 1%, and far from a coin flip, unlike 50%."

#### Question: Open
id:: 9f1f1b6a-fe87-41b7-b47c-1785b282baa8
content:: A colleague says: "If these probabilities are degrees of belief, two well-informed, honest people can reasonably give quite different numbers for the same event, say 5% and 40% for an AI catastrophe this century." How far is this right? Name two different things that can lead reasonable people to different numbers. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: Agrees that it is largely right: different numbers don't by themselves show that either person is dishonest or careless, or that the numbers are worthless. Adding that not every number is equally reasonable, or that the disagreement is worth examining, is fine.
- 70 (35 each): Names two distinct sources of difference, any two of: different information or evidence; different weight given to the same arguments or evidence; different background assumptions or models of how AI development will go (such as how fast progress will be, how hard alignment is, or how well institutions will respond); different starting points (priors) or reference classes; different definitions of "catastrophe" or of the time frame.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: neither has to be lying or careless. They may have seen different evidence, and they may weigh the same arguments differently, for instance on how hard alignment will be."

#### Question: Open
id:: e5bab918-0f69-4c6c-bbfa-bf9aef729ace
content:: Someone reasons: "An AI catastrophe this century either happens or it doesn't, so with nothing else to go on, the chance is 50/50." Apply the same reasoning to "it snows in the Sahara tomorrow". What does the result show about what should set a probability? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Notes that the same reasoning gives 50% for snow in the Sahara tomorrow, which is far too high, so having two possible outcomes doesn't make them equally likely. Accept also the point that outcomes can be split in other ways (for instance minor catastrophe, major catastrophe or none, giving a third each), so counting outcomes gives inconsistent answers.
- 50: Says a probability should be set by evidence and reasoning about how likely each outcome is (what is known about the case, comparable cases, the arguments), and that for AI we are not in fact without information. Doesn't count if it argues that the right number for AI is therefore low, or high: the point is the method, not the value.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would give snow in the Sahara 50%, which is absurd: two outcomes don't make them equally likely. The number should come from what we know about how likely each outcome is, and for AI there is evidence and argument to weigh."

#### Question: Choice
id:: d48b6134-17a4-4e87-8cd3-78e3b4889e55
content:: In surveys asking people what probability they mean by the phrase "a real possibility", roughly what range did the middle 90% of answers span?
options::
- [x] From about 20% to about 80%
- From about 40% to about 60%
- From about 35% to about 95%
- From about 5% to about 45%
shuffle:: true

#### Question: Open
id:: 2be68de9-776c-4594-935b-96e107dae6cf
content:: An AI lab's report says a dangerous capability is "unlikely" to appear in the next two years. Give two probabilities that "unlikely" could fairly stand for here, and say why the difference between them would change what a reader should do. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 40: Gives two probabilities that both fit "unlikely" but differ a lot, such as 1% and 25% (any pair below 50% that differs severalfold).
- 60: Explains that because the capability is dangerous, the higher figure would call for much more preparation or caution than the lower one, so the word hides a difference that matters for decisions. Accept also that a number lets readers see whether they agree with the lab, or check its estimates later.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "'Unlikely' could mean 1% or 25%. A 25% chance of a dangerous capability is worth preparing for now, much more than a 1% chance, so the word hides what a reader needs to know."

#### Question: Open
id:: 837ed007-f47f-46d5-a316-685afa3be7a1
content:: Before an election, forecaster A gave a candidate a 2% chance of winning and forecaster B gave 20%. The candidate won. How much does this one result show about which forecast was better, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says one result can't settle which forecast was better, with a reason, any one of: events given 2% still happen about one time in fifty, so A's forecast allowed for this; forecasts are judged by how their probabilities match outcomes over many forecasts; A may have reasoned well from the evidence available. Accept also that the result is some evidence in B's favour but not conclusive. Doesn't count if it says the result shows A was wrong or proves B the better forecaster.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not much: a 2% forecast allows that the candidate wins about one time in fifty, so one win can't show A was wrong; you'd need many forecasts to compare them."
