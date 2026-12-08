---
id: 28ee55c9-799c-4808-880c-2947e46efa9d
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know what estimates are out there of the probability that AI will cause an existential catastrophe. Be aware of who the various estimates come from, how widely they vary, and how they depend on the way the question is specified.

In the form of "P(doom)", this is a common point of AI risk discussion. Estimates now get quoted everywhere. They can contain a lot of strategically-relevant information about someone's worldview. Knowing others' estimates can inform your own, and prevent you from taking any one estimate you heard as too authoritative.

On the other hand, P(doom) leaves a lot out, and can be misleading. Learning about the ambiguities and possible misinterpretations in these numbers lets you avoid misusing them.

**What you'll be able to do:**
- When asked, give the rough range of published estimates and say which of the **sources of estimates** tend to sit at the low end and which at the high end.
- Given one of the **sources of estimates**, say roughly what figure it gave, when it gave it, and for what outcome.
- Given a quoted estimate, such as one in a headline or a remark in conversation, say which of the **questions to ask of an estimate** the quote answers, and which it leaves unclear.
- Given two estimates, use the **questions to ask of an estimate** to say whether they measure the same thing, and so whether they can fairly be compared.
- Given one of the **common misreadings**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Sources of estimates:**
- surveys of AI researchers (the AI Impacts surveys)
- the Existential Risk Persuasion Tournament (superforecasters and domain experts)
- AI safety researchers' personal estimates
- AI company leaders' public estimates
- senior academic AI researchers such as Hinton and Bengio
- prominent skeptics who put the risk near zero

**Questions to ask of an estimate:**
- which outcome it counts (extinction, permanent disempowerment, a catastrophe short of extinction, or "things going very badly")
- what time frame it covers
- what it assumes, if anything (for example, that powerful AI is built, or that there's no slowdown)
- whose estimate it is and how it was produced (a survey answer, a forecasting exercise, an offhand remark, a worked-out model)
- for a group, whether it's a median or a mean
- when it was given

**Common misreadings:**
- "There's a 10% chance of AGI by 2027, so there's a 10% chance of doom." (a timeline probability read as a probability of disaster)
- "The median AI researcher says 10%, so experts agree the risk is 10%."
- "One expert says 3% and another 46%, so they flatly disagree." (said of figures for different outcomes or time frames)

%% Not covered here: what it means for a probability to be a degree of belief ([[Subjective probability]]); whether a small probability is enough to act on (Small probabilities, huge stakes); why people's estimates differ ([[Schools of thought]]). %%

%% Why this node, and why these parts: p(doom) figures come up constantly in conversation, headlines and policy debate, and people misuse them in both directions, so learners need both a rough map of who estimates what and the habit of checking what a figure claims. The sources list covers the groups learners will meet quoted, at the level of "low end vs. high end" rather than exact numbers, because individual figures change and get re-quoted out of context. The questions to ask are the core of "how to interpret them" in the scope note; they are what lets someone compare a superforecaster's 0.38% extinction-by-2100 with a researcher's 46% irrecoverable-catastrophe figure without talking past each other. The misreadings are the clear-cut mistakes, including the timeline confusion the scope note warns about. Left out: the general theory of subjective probability, the limits of surveys as evidence, and the reasons estimates diverge, which belong to neighbouring nodes. %%

## Self-check
When you see a "p(doom)" figure, how well can you tell what it claims and how it compares with others?
- Well. I know roughly where the main groups sit, and I check which outcome, date and conditions a number is about. → mastered
- I know estimates vary widely, but I don't check what each one measures. → check
- I've seen numbers, but I couldn't say who gives which. → prime
- I'm not familiar with these estimates. → learn

## Requires
- [[Existential risk]]
- [[Subjective probability]]

## Helpful first
- [[Expert opinion on AI]]

## Lenses
People often sum up how worried they are about AI with one number, p(doom): their chance that AI ends in catastrophe. The numbers run from almost 0% to 99.9%, and they are hard to compare. Start with the next lens, a short appendix of the AI Safety Atlas. It explains what p(doom) means, why no data can measure it, and why estimates without a time frame or a shared meaning of "doom" don't line up.

- [[../Lenses/AI Safety Atlas - Risks - Appendix Quantifying Existential Risks|Quantifying Existential Risks]]

One way out is to ask more exact questions. In the next lens, Paul Christiano gives separate numbers for AI takeover, for most humans dying, and for a future ruined beyond repair, some of them within ten years of powerful AI. His 22% and 46% don't contradict each other: they answer different questions.

- [[../Lenses/paulfchristiano-my-views-on-doom|My views on "doom" (LessWrong)]]

One person's numbers say little about what the field thinks. Surveys ask many AI researchers the same question. The next lens reports the latest large survey of published AI researchers, whose answers for human extinction or permanent loss of power averaged 18%. Read it if these surveys are new to you.

- Optional: [[../Lenses/impacts-what-did-ai-researchers-think-at-the-end-of-2024|What did AI researchers think at the end of 2024? (AI Impacts)]]

AI researchers are not the only people who forecast. In a 2022 tournament, superforecasters, people with a record of accurate predictions, put the chance of AI causing extinction by 2100 at about 0.4%; experts in the field put it at about 3%. In the next lens, Scott Alexander describes the tournament and why months of debate didn't close the gap. If the tournament is new to you, read it up to "Breaking Down the AI Estimate".

- Optional: [[../Lenses/alexander-the-extinction-tournament|The Extinction Tournament (Astral Codex Ten)]]

So a figure depends on who you ask, what exactly you ask, and by when. Before you compare two numbers, check that they answer the same question.

- Going further: [[../Lenses/IABIED - QA - AI Experts on Catastrophe|AI Experts on Catastrophe]]: Hinton, Bengio, Christiano, Kokotajlo, Hendrycks and others give their estimates in their own words, mostly offhand and with no time frame. Yudkowsky and Soares add why a single p(doom) number misleads.
- Going further: [[../Lenses/narayanan-ai-existential-risk-probabilities-are-too-unreliable-to-inform-policy|AI existential risk probabilities are too unreliable to inform policy (AI as Normal Technology)]]: two prominent critics, Arvind Narayanan and Sayash Kapoor, argue that these numbers are too unreliable to guide policy at all. They look at both the tournament and the researcher surveys.

## Tests
#### Question: Open
id:: 6e6940c1-1682-49f5-aad1-cf7b2f9193a6
level:: basic
content:: People often quote an estimate of AI catastrophe risk as a single "p(doom)" percentage. What are several different things you should check to interpret that number accurately and compare it fairly with other estimates?
example-answer:: You should check what outcome the estimate counts as catastrophe (extinction, permanent disempowerment, or something narrower), what time frame it covers, and what assumptions it conditions on (such as whether powerful AI is built or slowed down). You should also check who gave it, when, how it was produced (survey, structured forecast, worked model, or offhand guess), and—for group figures—whether it is a median or a mean, since two numbers can only be compared fairly if they measure the same thing.
assessment-instructions:: Target mental model: To interpret a "p(doom)" estimate accurately, check what it specifies: which outcome counts as a catastrophe (such as extinction, permanent disempowerment, or a catastrophe short of extinction), what time frame it covers, and what assumptions it makes (such as powerful AI being built or no slowdown). Also check its source and method: who gave it, when it was given, how it was produced (such as a survey, forecasting exercise, worked-out model, or offhand remark), and, for a group, whether it is a median or a mean. These details determine what a number actually claims and whether two estimates measure the same thing; without checking them, you can mistake different numbers for direct disagreement—or similar numbers for agreement—when they cover different outcomes, time frames, or assumptions.

#### Question: Choice
id:: 8b2c06e9-c81b-45e5-94c3-d4832a024cb2
content:: In a forecasting tournament run in 2022 (the Existential Risk Persuasion Tournament), what was the superforecasters' median forecast for the chance that AI causes human extinction by 2100?
options::
- [x] About 0.4%
- About 3%
- About 10%
- About 20%
shuffle:: true

#### Question: Choice
id:: f785451a-15aa-4132-bae3-8ff680555153
content:: A figure often quoted from the 2024 AI Impacts survey of AI researchers is "10% by 2027". In the survey's aggregate forecast, that is the chance of what happening by 2027?
options::
- [x] AI that can do every task better and more cheaply than humans being achieved
- AI causing human extinction or a similarly permanent disempowerment of humanity
- AI causing a catastrophe in which over a tenth of all humans are killed
- AI systems escaping human control in at least one major incident
shuffle:: true

#### Question: Choice
id:: 568914f3-aa9d-4eb2-9803-431d722b36ef
content:: In the large AI Impacts surveys of AI researchers, respondents give the chance that AI causes human extinction or a similarly permanent and severe disempowerment of humanity. How has the mean answer compared with the median answer?
options::
- [x] The mean has been well above the median, nearly double it
- The mean has been about the same as the median
- The mean has been well below the median, around half of it
shuffle:: true

#### Question: Open
id:: 30f71a73-63fd-4ed0-b5bf-f63927b6940d
content:: Published estimates of the chance that AI causes an existential catastrophe ("p(doom)") vary a lot from person to person. Roughly what range do they span? Name one person or group whose estimate sits near the bottom of that range and one near the top. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: A range from near zero (around 1% or less) to above roughly 90%. Accept "0 to 99%", "under 1% to over 95%" and similar. A range that stops well short at either end (such as "5% to 50%" or "10% to 20%") gets 0 for this element.
- 50: One correctly placed source at each end. Low end, any one of: prominent skeptics such as Yann LeCun or Marc Andreessen (near zero); the superforecasters in the 2022 Existential Risk Persuasion Tournament (0.38% for extinction by 2100). High end, any one of: Eliezer Yudkowsky or MIRI (above 95%); Daniel Kokotajlo (about 70%); "some AI safety researchers" with such an example or figure. Give 25 if only one end is correctly placed. Placing AI researcher survey medians (5–10%), AI company leaders (about 10–25%), or Hinton and Bengio (about 10–20%) at either extreme doesn't count, since they sit in the middle.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "From about zero to over 95%: skeptics like Yann LeCun put it near zero, while Eliezer Yudkowsky puts it above 95%."

#### Question: Open
id:: c5256f9b-f864-4484-80e8-3cf3c6fc92e8
content:: Leaders of frontier AI companies, such as Dario Amodei of Anthropic and Elon Musk of xAI (now part of SpaceX), have been asked in public how likely it is that AI goes catastrophically wrong. Roughly what chance have they given? Give a rough number or range, and name one thing such remarks usually leave unstated. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: A figure or range roughly between 10% and 25% (accept "one in ten to one in four", "10–20%", "about 25%", "around 20%"). An answer saying they put it near zero, under about 5%, or at 50% or more gets 0 for this element.
- 40: Any one of: which outcome counts (extinction, disempowerment, or just "going badly"); the time frame; any conditions assumed; how the figure was reached (it is usually an offhand interview answer, not a worked-out model).

Facts: Amodei said in September 2025 that there is "a 25% chance that things go really, really badly" (he has also given 10–25%); Musk has repeatedly said 10–20%.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Around 10–25%, but they rarely say whether they mean extinction or just things going very badly, or by when."

#### Question: Open
id:: abd94050-05a6-40e1-becb-30bbe09fb3c1
content:: Suppose a headline from September 2026 reads: "AI company researcher puts the chance that AI wipes out humanity within the next decade at over 10%." Of the questions worth asking of any such estimate (which outcome it counts, what time frame, what it assumes, whose it is and how it was produced, median or mean, when it was given), name two that this headline does answer and one it leaves unclear. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Any two of these, as answered by the headline: the outcome (humanity wiped out, i.e. extinction); the time frame (the next decade); whose it is (one researcher's personal estimate, so median-or-mean doesn't arise); when it was given (September 2026). Give 25 for one. An answer claiming the headline gives no outcome or no time frame gets 0 for this element.
- 50: Any one of these as left unclear: how the figure was produced (offhand remark or worked-out model); what it assumes (for example, that powerful AI is built in that decade, or no slowdown); exactly what "wipes out" covers (extinction only, or also permanent disempowerment); how far above 10% the figure goes; who exactly the researcher is (unnamed, so it's hard to judge how much weight to give it).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It tells you the outcome (extinction) and the time frame (ten years), but not whether it's a careful estimate or an offhand remark."

#### Question: Open
id:: d161fca0-7022-44d1-bbd1-d8ea2dcc523a
content:: One AI expert's estimate is 3% for AI causing human extinction by 2100. Another's is 46% for humanity irreversibly messing up its future within 10 years of building AI powerful enough to make human labour obsolete. Name the differences between what the two figures measure, and say whether the gap between 3% and 46% shows the two experts flatly disagree. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Names both differences: the outcome (extinction vs. any irreversible ruin of the future, which is much broader and includes non-extinction outcomes such as permanent dystopia or loss of control) and the time frame (a calendar deadline of 2100 vs. a 10-year window counted from when powerful AI is built, which also assumes it is built). Give 30 if only one is named.
- 40: Says the gap doesn't on its own show flat disagreement, because the figures answer different questions, so they can't be compared directly. Accept answers that add that the experts may still disagree once the same question is asked. An answer that says they flatly disagree gets 0 for this element.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The first counts only extinction by 2100; the second counts any irreversible ruin within ten years of powerful AI. They're answering different questions, so the gap doesn't show flat disagreement."

#### Question: Open
id:: b4e038ac-8de7-4e00-b065-de42e0bd6c6b
content:: In a 2022 forecasting tournament, superforecasters and domain experts each forecast the chance that AI causes human extinction by 2100, after exchanging written arguments. The experts' median was about eight times the superforecasters'. Someone says this is a real disagreement about the same quantity, not two groups answering different questions. How far is that right, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says it is right (or largely right) and gives a reason, any one of: both groups answered the same question, with the same outcome (extinction) and the same deadline (2100); both figures are medians from the same exercise and the same year. Accept answers that add a minor caveat (for example, that medians hide spread within each group, or that figures can shift over time) as long as they agree the comparison is fair. An answer that says the figures can't fairly be compared because the groups differ in expertise, or because the outcomes or time frames differ, gets 0.

Facts: the 2022 Existential Risk Persuasion Tournament's medians for AI-caused extinction by 2100 were 0.38% (superforecasters) and 3% (domain experts).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: both groups answered the identical question, with the same outcome and deadline, so the gap is a genuine difference in belief."

#### Question: Open
id:: 3246381e-91cb-453c-9dda-77b3e74a7680
content:: Someone says: "In the latest big survey of AI researchers, the median answer for the chance of AI causing human extinction or permanent disempowerment was 10%, so experts agree the risk is about 10%." How far does the survey support this conclusion? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says the survey doesn't show agreement, giving any one of these reasons: a median is just the middle answer and hides a wide spread (many researchers gave much lower figures and many much higher; about half gave under 10%; the mean was about 18%, pulled up by high answers); other groups of experts give quite different figures (for example, superforecasters and domain experts in a 2022 forecasting tournament gave well under 10%, though for the narrower question of extinction by 2100). An answer that only says surveys are unreliable or researchers are biased, without pointing to the spread or to other experts' different figures, gets at most 30.

Facts: the 2024 AI Impacts survey (published September 2026) had a median of 10% and a mean of 18%, and 51% of respondents gave at least 10%.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It doesn't: 10% is only the middle answer, and individual researchers' answers ranged from near zero to very high."

#### Question: Open
id:: 57a34341-f8a9-4534-b795-7ede1c28744d
content:: A researcher writes: "If superintelligence is built in the next 20 years using roughly today's methods, I'd put the chance of human extinction at about 80%." A news story reports this as "Researcher says 80% chance AI will wipe us out." What has the news story left out, and how could the researcher's overall chance of AI-caused extinction differ from 80%? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The story drops the condition: the 80% applies only if superintelligence is built within 20 years using roughly today's methods.
- 50: Explains that the overall figure depends on how likely the researcher thinks that condition is (plus any risk from other routes), so it could be much lower if they think the condition fairly unlikely. Accept "probably lower" with this reason, or "lower or higher depending on…" with this reason. An answer that says the overall figure must be about 80% gets 0 for this element.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It drops the 'if': the 80% is conditional on superintelligence arriving soon with today's methods, so the overall chance is 80% times how likely they think that is, plus other routes, which could be far lower."
