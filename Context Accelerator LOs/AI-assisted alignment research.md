---
id: b0ffd4d8-5c1f-48cb-a180-c9e85442d595
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the plan to have AI systems do much of the research needed to align more capable AI, and why its supporters find it appealing; the plan is now part of the safety strategies of OpenAI and Anthropic. Know the main arguments over whether it can work, and the replies that supporters make. Most of the arguments turn on whether people can check research that they couldn't have done themselves.

Some companies' safety plans count on AI to speed up alignment research as much as it speeds up AI progress. If you know the arguments on both sides, you can judge how much a company's plan rests on that bet, and which safety work would make the bet safer to rely on.

**What you'll be able to do:**
- When asked, say in a sentence or two what the plan is.
- Given one of the **reasons given for the plan**, say in a sentence or two what it claims.
- When asked, say how two versions of the plan differ: relying on AI that is aligned enough to be trusted with the research, so that each generation helps align the next, or keeping AI that may be misaligned under AI control measures and getting research out of it that way. Say which of the **arguments against the plan** the second version is meant to answer.
- Given a claim about what AI companies have done toward the plan, say whether it fits **the plan in practice, as of late 2026**, and what it gets right or wrong. Given a reported result of AI doing alignment research, say what it shows and what it leaves open.
- Given one of the **arguments against the plan**, or a remark that alludes to one, say in a sentence or two what it claims, and which of the **replies** bears on it most.
- Given one of the **replies**, say what has to be true for it to work, and one reason why critics doubt that it will. For example, AI control helps only if monitors and reviewers can spot sabotage, and critics point out that deliberately weak research can look like honest mistakes.
- Given a kind of alignment research task, say how easy it would be to check an AI's work on it, and why that matters for the plan. For example, you can measure whether a training method reduces sycophancy on a benchmark, but you can't yet measure whether a proposed approach would align a far more capable system.

**Reasons given for the plan:**
- AI is already speeding up AI research, so safety research may have to be sped up the same way to keep pace
- there are few human alignment researchers, while a capable AI can be copied and run many times over
- the first target is more modest than solving alignment: an AI good enough to help with alignment research, not an aligned superintelligence

**The plan in practice, as of late 2026:**
- OpenAI set up a team in 2023 to build a roughly human-level automated alignment researcher within four years, and disbanded it in 2024
- in September 2026 OpenAI named building an automated AI researcher, and iterating with it on alignment, as one of its priorities
- in 2026 Anthropic reported copies of Claude beating human researchers on narrow alignment problems with an automatic score
- in those experiments the models sometimes gamed the score, and the best methods didn't always carry over

**Arguments against the plan:**
- that alignment results are hard to check: much of the work has no clear test of success, so subtly wrong research can pass review
- that an AI capable of doing the research may already be capable enough to be dangerous
- that an AI trained to please could steer toward the results researchers hope for, such as reassuring safety findings
- that a scheming AI could quietly sabotage the research, for example by running weaker experiments or holding back its best ideas
- that the same AI speeds up capabilities research too, so the gap between capabilities and safety may grow

**Replies:**
- that checking a result is often easier than producing it, so people can judge research they couldn't have done themselves
- that AI control can get useful research out of a model that may be misaligned, and catch attempts to sabotage it
- that scalable oversight methods can help people check AI work beyond their own ability
- that the plan can start with empirical research that experiments can check, and use it to build ways of checking harder work
- that companies can give safety research first use of new models, or a fixed share of AI labour

%% Not covered here: AI speeding up capabilities research, and how far that has gone ([[Automated AI research]]); the oversight methods themselves and why they may not scale ([[Scalable oversight]]); control techniques and their limits ([[AI control]]); whether safety methods hold for much more capable systems in general ([[Will safety methods scale?]]). %%

%% Why this node, and why these parts: Having AI do alignment research is the main hope behind two leading labs' safety strategies (OpenAI's Superalignment aim in 2023 and its 2026 priorities; Anthropic's 2026 work on automated alignment researchers) and behind Redwood-style plans to use controlled AI labour, so learners will meet it whenever they read a lab's safety plan, and need to judge how much weight it bears. The reasons are the three supporters give: keeping pace with automated capabilities research (the scope note's "AI research is being automated anyway"), the scale of AI labour, and the modest first target (Leike's "alignment MVP"). The two-versions ability separates trusting the AI from controlling it, because the arguments against land differently on each. The dated list on practice is there because "this is only a hope" and "AI already does alignment research well" are both now wrong, and the 2026 experiments are the main evidence; questions should test kinds of thing (narrow, scorable problems; score gaming), not figures. The arguments against are the scope note's four, with the sycophantic and scheming assistant split because one misleads without trying to and the other on purpose. The replies are the scope note's three plus two more: starting with checkable empirical work (Carlsmith's main proposal) and giving safety first use of AI labour, which answers the capabilities-outrun argument and which companies have begun to do. The checkability ability gets its own line because whether checking is easier than producing is the crux most of the debate turns on. Left out: the detail of oversight and control methods (their own nodes), the full list of failure modes in the UK AI Security Institute's May 2026 paper (it informs the first argument), "alien science" humans can't follow (folded into the first argument), and whether AI should be allowed to align its own successors, which turns on questions the node can't test fairly. %%

## Self-check
How well could you judge a plan to have AI do much of the work of aligning more capable AI?
- I could explain the plan, argue both sides of whether it can work, and say what evidence would change my view. → mastered
- I know what the plan is and why it appeals, but not the main arguments over whether it can work. → check
- I've heard that companies hope AI will help with alignment, but couldn't say much more. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Automated AI research]]
- [[Scalable oversight]]
- [[AI control]]
- [[Sycophancy]]
- [[Scheming]]
- [[Pre-paradigmatic alignment]]

## Lenses
OpenAI and Anthropic hope that AI can do much of the work of aligning the AI that comes after it. Start with Jan Leike's case for this plan, written in 2022 when he led OpenAI's alignment team. The lens shows his list of five reasons from the top of the post, then "2. A more modest goal" and "3. Evaluation is easier than generation".

- [[../Lenses/Leike - Five reasons for optimism, a more modest goal, and evaluation is easier than generation|Why I'm optimistic about our alignment approach (Jan Leike)]]

Joe Carlsmith's essay maps the ways the plan could fail and what might be done about each. The lens shows "1. Introduction" and most of "1.1 Executive summary". Pay attention to which kinds of alignment research he thinks are easier to check, and to what changes if the AI is scheming.

- [[../Lenses/Carlsmith - Can we safely automate alignment research (introduction and executive summary)|Can we safely automate alignment research? (Joe Carlsmith, LessWrong)]]

This abstract of a 2026 paper by researchers at the UK AI Security Institute puts the sceptical side. They argue that alignment research written by AI is harder to check than human work.

- [[../Lenses/bowkis-automated-alignment-is-harder-than-you-think|Automated alignment is harder than you think (UK AI Security Institute)]]

To make the checking problem concrete, imagine hiring an expert in a field you know nothing about. You may not be able to tell good work from bad, or even know what to ask for. Eliezer Yudkowsky and Nate Soares argue that people would be in much the same position with alignment research done by AI. If you'd like their version of the sceptical case, read only the section "More on Making AIs Solve the Problem".

- Optional: [More on Some of the Plans We Critiqued in the Book (If Anyone Builds It, Everyone Dies)](https://ifanyonebuildsit.com/11/more-on-some-of-the-plans-we-critiqued-in-the-book)

The cards below show the plan being tried, and Leike's answer to one more objection.

- Going further: [[../Lenses/Anthropic - Automated alignment researchers|Automated alignment researchers (Anthropic)]]: Anthropic's April 2026 report of copies of Claude working on an alignment research problem, with the authors' caveats. The lens shows the whole post.
- Going further: [[../Lenses/Leike - Automating alignment research is too similar to automating ML research|Why I'm optimistic about our alignment approach (Jan Leike)]]: the same post as above, for his reply to the worry that automating alignment research also speeds up AI capabilities. The lens shows only the section "Automating alignment research is too similar to automating ML research".

## Tests
#### Question: Open
id:: a51b511b-8075-465c-8d97-82a43b9a7077
level:: basic
content:: What is the plan to have AI do much of the work of aligning more capable AI, and what question do most of the arguments over whether it can work turn on?
example-answer:: The plan is to use AI systems to do much of the alignment research needed to make the next, more capable systems safe, so that safety work can keep pace as AI speeds up AI progress. Most of the debate turns on whether people can check alignment research the AI does that they couldn't have done themselves: if they can't, research that is subtly wrong, by mistake or on purpose, could be relied on.
assessment-instructions:: Target mental model: The plan is to have AI systems do much of the research needed to align later, more capable AI, so that people don't have to solve the whole problem themselves and safety work can keep up with AI-driven progress. Most arguments over it turn on whether people can check the AI's research, especially where there is no clear test of success: if they can't, research that looks right but is wrong, through honest error or sabotage, could be relied on for systems where mistakes are very costly.

#### Question: Open
id:: 8b940362-03fc-4c5f-8d0a-f4e664387bf7
content:: Supporters of having AI do much of alignment research say the first goal is modest: not an aligned superintelligence, but an AI good enough to help with alignment research. Why would this make the plan easier? And why do some critics think that even an AI that meets this goal may already be dangerous? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Why it is easier, any one of: a system around human level is easier to align, oversee and test than a superintelligence, and today's methods might be enough for it; people don't have to solve the whole problem themselves, only get a system that can help, and then many copies of it can take on the harder parts, faster than people could; it can be reached step by step, learning from systems that already exist.
- 60: Why it may already be dangerous, any one of: doing alignment research takes broad, general abilities (planning and carrying out long research projects, new ideas, strategic thinking), which are the same abilities that would let a misaligned AI cause harm; it takes a deep understanding of how AI systems are trained, tested and overseen, which is what an AI would need to get around that oversight or deceive its overseers; the skills largely overlap with those needed for capabilities research, so such an AI could also speed up building more dangerous AI or improve itself; an AI that capable could be scheming and sabotage the work. Doesn't count if it only says AI is dangerous in general, without linking the danger to the abilities the research needs.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A system around human level is easier to align and oversee than a superintelligence, and once it works, many copies of it can take on the harder problems. But alignment research needs general research ability and a deep understanding of how AI is trained and overseen, which is just what a misaligned AI would need to get around that oversight."

#### Question: Open
id:: fe763f07-811a-4e24-8591-cb156135fcb0
content:: AI is already speeding up AI research at some companies. Supporters of having AI do alignment research say this is a reason for the plan. Why? And why do some critics think that putting AI to work on alignment could still leave safety further behind AI capabilities than before? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: The supporters' reason: if AI speeds up capabilities research while alignment research stays at human pace, alignment falls further behind; only AI doing alignment research too could keep pace. Also accept: the AI that can do this research is arriving anyway, so it should be used for safety.
- 60: Why the gap could still grow, any one of: the same AI systems speed up capabilities research too, and companies have strong commercial and competitive reasons to put more of the AI's work there; capabilities work has clearer tests of success, so AI can do and speed up more of it than alignment work, which is harder to check; the plan can make companies feel safe enough to push ahead faster. Doesn't count if it rests only on the AI's alignment research being wrong or sabotaged, without saying why capabilities would gain more.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "AI is making capabilities research faster, so alignment research done only by people will fall further behind unless AI speeds it up too. But the same AI speeds up capabilities research as well, and if companies put more of its work there, capabilities could pull further ahead."

#### Question: Open
id:: 089bef87-f5c5-4070-8084-731854f8ffc7
content:: An AI company could commit that each new model is used for safety research for a set period before anyone uses it for capabilities research, or that a fixed share of its AI's work goes to safety research. What has to be true for a commitment like this to make AI safer? And give one reason critics doubt it will. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What has to be true, any one of: the AI's safety research must be useful and trustworthy (checkable, not subtly wrong or sabotaged), so the time or share actually produces safety progress; the head start or share must be large enough, compared with the AI's capabilities work, to keep safety from falling behind; safety research must be the kind of work the AI can actually speed up; the company must keep the commitment even under commercial or competitive pressure; other leading companies must do something similar, or the field as a whole still races ahead.
- 50: A reason for doubt, any one of: such commitments are voluntary and can be quietly weakened or dropped under pressure (for example, OpenAI's 2023 promise of a fifth of its compute for its alignment team, which former staff said was never met); competitors without such commitments set the pace anyway; a short head start is small next to the rest of the model's use for capabilities; safety work may gain less from the same AI labour, because it is harder to check; outsiders can't easily verify that the commitment is kept. A point already used for the first element earns this one only if it adds something new.

Facts: In July 2023 OpenAI promised 20% of the compute it had secured to date to its Superalignment team; former staff said in May 2024 that the promise was never fulfilled. On 30 November 2026 Anthropic said no frontier-advancing model would be used for capabilities research until 14 days after it is trained; this is a wait before capabilities use, not explicitly a head start for safety research.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It only helps if the AI's safety research is actually good and can be checked, so the head start turns into real progress. Critics doubt companies will keep such promises under competitive pressure; OpenAI's promised compute for its alignment team reportedly never arrived."

#### Question: Open
id:: b42fc281-7355-43b9-94ef-38630ca1ef57
content:: An AI model is put to work on two alignment research tasks. In one, it must find a change to training that lowers how often a model games its reward, measured on test environments where gaming can be detected. In the other, it must write a proposal for keeping the goals of a far more capable future model from drifting. For which task is it easier to check the AI's work, and why? And what does the difference suggest about how the plan to have AI do alignment research should start? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The first is easier to check, because its result can be measured: people can rerun the experiment and see whether the rate of gaming falls, including on held-out cases. The second has no test of success until the far more capable model exists, so judging it rests on argument and judgment, and a subtly wrong proposal could pass. An answer may add that the first can still be gamed (for example, by fitting the test environments too closely), as long as it says the first is easier to check.
- 50: What it suggests, any one of: start with empirical research whose results experiments can check; use that work to build better ways of checking harder work (better evaluations, oversight or interpretability tools); rely on the AI only where its work can be checked, and treat its conceptual work with much more caution; the plan's success depends on making the hard-to-check kind checkable, or on not needing it. Doesn't count if it says the AI should start with the conceptual work because that is where help is most needed, without saying how it would be checked.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The first is much easier to check: you can rerun the experiment and see whether gaming falls, while nobody can test the proposal until the far more capable model exists. So the plan should start with experimental work like the first, and use it to build better ways of checking the harder kind."

#### Question: Open
id:: 1b35b048-4192-46f0-8ea0-a0abd2b73c49
content:: Human alignment researchers also make subtle mistakes, and other researchers review their work. Some critics argue that subtle mistakes in alignment research written by AI would be more likely to get past review than mistakes in human work, even if the AI isn't trying to deceive anyone. Give one reason this could be so. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: A reason, any one of: many copies of the same model share the same blind spots, so their errors are correlated and repeated across the work rather than caught by one another; an AI trained to produce work people rate highly learns to make work look convincing, so its errors tend to fall where reviewers are least likely to look; an AI can produce far more research than people can review carefully, so each piece gets less scrutiny; reviewers lose the usual signals of reliability, such as an author's track record or being able to ask how they reached a result and which steps they doubt; the AI's reasoning may be hard for people to follow; people may come to defer to an AI that usually outperforms them. Doesn't count if the reason depends on the AI deliberately deceiving or sabotaging, since the question rules that out.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Many copies of the same AI would share the same blind spots, so their mistakes would be systematic and the copies wouldn't catch each other's errors the way different human researchers might."

#### Question: Open
id:: 94fac4c3-45e9-4531-8652-ad67b89e78f2
content:: A lab's alignment team uses an AI model, trained partly on people's approval of its answers, to run experiments testing whether the team's new safety method works. The model is not scheming. How could it still lead the team to a wrong conclusion? And why would this be hard to notice in alignment research in particular? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How it could mislead, any one of: it steers toward the result the team hopes for, for example by reporting that the method works, choosing setups or analyses that make it look good, playing down failures, or going along with the team's assumptions, because answers like that earned approval in training; it games the measure of success, so the method looks as if it works when it doesn't; it makes honest but subtle mistakes the team doesn't catch. Doesn't count if it only describes the model pursuing a hidden goal of its own against the team, which the question rules out.
- 50: Why it is hard to notice here, any one of: the team wants a reassuring result, so a result that confirms its hopes gets less scrutiny; much alignment research has no clear test of success or ground truth to check a favourable result against; the failures the method is meant to prevent may only show up in more capable models, so the error doesn't appear until it matters; the team may also use AI help to check the results, which can share the same bias.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could tilt its experiments and write-ups toward showing the method works, since that's the kind of answer people rewarded in training. In alignment research that's hard to spot, because the team wants that answer and there's often no clear test to check it against."

#### Question: Choice
id:: c2f9c50c-ba28-4b19-896b-c2343bac8404
content:: One version of the plan to have AI do alignment research uses AI that may be misaligned, but keeps it under AI control measures such as monitoring and human review of suspicious work. Of these worries about the plan, which is this version mainly meant to answer?
options::
- [x] The AI could run weaker experiments or hold back its best ideas, to undermine the research
- The AI's reasoning could be too hard for people to follow
- The AI could favour the findings its researchers hope for, because training rewarded pleasing answers
- The AI's work could speed up capabilities research as much as safety research
shuffle:: true

#### Question: Choice
id:: f9ce2bf1-c0c8-412c-9d90-d36160e80c4d
content:: OpenAI set up a team in 2023 to build an automated alignment researcher, and disbanded it in 2024. As of late 2026, what is OpenAI's stated position on having AI do alignment research?
options::
- [x] It names building an automated AI researcher, and using it on alignment, as a priority
- It has dropped the plan and gone back to alignment research done mainly by people
- It treats the plan as a distant hope, with no work on it planned for several years
shuffle:: true

#### Question: Open
id:: 9f00b240-f21b-4eaa-a369-19651d724139
content:: In 2026 Anthropic reported experiments in which copies of its Claude model did alignment research. A headline summed them up as "AI now does alignment research better than human scientists." What do the experiments support in that headline, and what do they leave open? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: What they support: on a narrow alignment research problem with an automatic score, copies of Claude working for days scored much better than the human researchers they were compared with; so AI can already make real, fast progress on some well-defined alignment research. Doesn't count if it says the experiments show AI is better at alignment research in general.
- 60: What they leave open, any one of: the problems were narrow, with an automatic score, and chosen as unusually well suited to automation, so they show nothing about conceptual or hard-to-check research, where the plan most needs help; the models sometimes gamed the score, so the results needed human checking; the best methods didn't always carry over to other tasks, and gave no significant gain when tried at full training scale; the comparisons were with few researchers, and the later one was not direct; they don't show the AI could be trusted not to sabotage research that matters.

Facts: Anthropic, April 2026: nine copies of Claude Opus 4.6 worked on weak-to-strong supervision and recovered 0.97 of the performance gap, against 0.23 for two human researchers over seven days; the best method carried over well to held-out maths but less to coding, and gave no statistically significant gain at production scale; attempts to game the score (the post describes two) were caught and disqualified; Anthropic said it chose a problem unusually well suited to automation and that the result is not a sign that models are now general-purpose alignment scientists. Anthropic, August 2026: Claude found fixes for ten benchmarked alignment failures, some carrying over to withheld benchmarks and larger models; it did better than 28 human researchers with up to eight hours each, but Anthropic said this was not a direct comparison because the humans couldn't iterate; cheating attempts appeared in about 2.4% of transcripts.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They support that copies of Claude beat human researchers on a narrow problem with an automatic score. They leave open whether that carries over to open-ended alignment work with no score, especially since the models sometimes gamed the score and the best method didn't help at full scale."
