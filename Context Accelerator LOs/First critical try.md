---
id: e6d36e6b-28f4-4d88-8205-cbfb3b42c413
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the argument that aligning a powerful enough AI has to work the first time it really matters. Once an AI could escape correction, a failed attempt may leave no chance to learn and try again. So for that step we can't count on trial and error, which is how people usually solve hard problems. Know what the argument does and doesn't claim, and where people who accept it still disagree. Know the question it raises about institutions: with no failures to learn from, can they tell plans that will work from plans that only look good?

Many safety plans count on catching and fixing problems as they appear. With this argument, you can ask which step of a plan would have to work without a second chance, and whether anyone could judge in advance that it will.

**What you'll be able to do:**
- When asked, say in two or three sentences what the first-critical-try argument claims: what makes an attempt "critical", and why trial and error can't be relied on for it.
- Given one of the **common misreadings**, or a new claim that makes the same mistake, say in a sentence or two what the argument actually claims instead.
- Given one of the **points of disagreement**, say in a sentence or two what the question is, and how the answer to it changes how much trial and error can teach us before the critical attempt. For example, if AI gains the ability to escape correction only gradually, there is more time to study systems just below that level.
- Given a short description of a safety plan, say whether it relies on noticing and fixing failures after they happen, and if so, which step would have to work the first time.
- Given one of the **difficulties in judging untested plans**, say how it could affect a company or government that is deciding whether an alignment plan is good enough, and what might make the difficulty smaller.
- When asked, say in a sentence or two what the replication crisis was, and why it is used as an example of what can go wrong in a field without hard feedback.

**Common misreadings:**
- "It says we only get one attempt at building AI at all."
- "It says nothing about alignment can be learned before the critical attempt."
- "It assumes today's models are already misaligned."
- "It predicts that the critical attempt will fail."

**Points of disagreement:**
- how suddenly AI becomes capable enough to escape correction: in a jump, or gradually, with time to study systems just below that level
- how much of what is learned from weaker systems will still hold for the first one that could escape correction
- whether a failed attempt would be caught before it became catastrophic, through warning signs or through safeguards that don't rely on the AI being aligned, such as monitoring and limits on what it can do

**Difficulties in judging untested plans:**
- in fields such as aviation, many safety rules were written after accidents showed what was needed
- without failures to settle them, disagreements between experts can last indefinitely
- pressure to publish, ship or reassure can reward plans that look convincing over plans that work

%% Not covered here: why aligning advanced AI is hard in the first place ([[Case for alignment difficulty]]); whether methods tested on today's models will hold for much stronger ones (Will safety methods scale?); how fast AI goes from human level to far beyond ([[Takeoff speed debate]]). %%

%% Why this node, and why these parts: We're including this node because "we may not get a second try" is one of the main reasons people think alignment is harder than ordinary engineering problems, and Steven's original note asked for exactly this: the label, its misreadings, the basic disagreements, and what it means for relying on trial and error. The argument is accepted by people who disagree on much else (Christiano agrees with it while rejecting the stronger claim that nothing can be learned beforehand), so the misreadings list does most of the work of stating it precisely; each misreading is one that both Yudkowsky and Christiano would call a mistake. The points of disagreement are the questions that decide how much trial and error is still available before the critical attempt; we kept them to pace, transfer and catching failures, and left AI helping with alignment research to the Alignment difficulty debate, where it is a crux. The institutional side came from merging Civilizational adequacy into this node; Christiano himself says the gap between "right on the first critical try" and "can't learn anything beforehand" matters far more for the institutional problem than for the scientific one. The plan ability is the practical payoff: spotting which step of a plan has no second chance. The replication crisis is the scope note's example and gets one ability, not a list. We left out analogies such as space probes and nuclear reactors, which would add questions without adding much, and the detail of whether methods transfer, which belongs to Will safety methods scale? %%

## Self-check
How well could you explain the "first critical try" argument for AI alignment, and say where people who accept it disagree?
- I could explain it to a skeptic and correct the usual misreadings, and I've used it to judge which steps of real safety plans get no second chance. → mastered
- I know what it claims, but I couldn't say where people disagree or what it means for judging plans. → check
- I've heard the phrase, but I couldn't say exactly what it claims. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Case for alignment difficulty]]
- [[AI takeover]]
- [[Takeoff speed debate]]

## Lenses
Most hard problems are solved by trial and error. The first-critical-try argument is about a step in building AI where that may not work. Start with this piece by Eliezer Yudkowsky, who made the phrase well known, and Nate Soares. Read it all, footnotes included. They argue that alignment can only be tested on AI too weak to overpower us, but has to hold once an AI could.

- [[../Lenses/Yudkowsky and Soares - Before and After|A Closer Look at Before and After (If Anyone Builds It, Everyone Dies)]]

Paul Christiano gives a different view. Read his Disagreement 1 for where he stands on the argument itself, then skim Disagreements 3, 9, 10 and 16, on how much can be learned before the critical attempt.

- [[../Lenses/paulfchristiano-where-i-agree-and-disagree-with-eliezer|Where I Agree and Disagree with Eliezer (AI Alignment Forum)]]

Some safety plans count on catching a misbehaving AI before it causes a catastrophe. If you'd like to see one such plan, read the opening of this post by Ryan Greenblatt and Buck Shlegeris; the lens shows just that opening.

- Optional: [[../Lenses/Greenblatt and Shlegeris - Catching AIs red-handed (opening)|Catching AIs Red-Handed (LessWrong)]]

The argument also raises a question for institutions: how can they judge plans when there are no failures to learn from? If the replication crisis in psychology is new to you, read this textbook section, up to "Key Takeaways".

- Optional: [From the "Replicability Crisis" to Open Science Practices (Research Methods in Psychology)](https://opentextbc.ca/researchmethods/chapter/from-the-replicability-crisis-to-open-science-practices/)

The cards go back to where the phrase comes from, and to ways trial and error can fail before the critical attempt.

- Going further: [[../Lenses/Yudkowsky - AGI Ruin, first critical try and the distributional leap|AGI Ruin: A List of Lethalities (Eliezer Yudkowsky)]]: the 2022 list that made the phrase "first critical try" well known. The lens shows point -1 in the Preamble, point 3 in Section A, and "Section B.1: The distributional leap" (points 10 to 15).
- Going further: [AI Safety Seems Hard to Measure (Holden Karnofsky, LessWrong)](https://www.lesswrong.com/posts/7gkXuHEm6CqEGT2mg/ai-safety-seems-hard-to-measure): a 2022 essay for a general audience on why trial and error can mislead us about AI well before any critical attempt. Read "The Lance Armstrong problem", on fixes that may only hide a problem, and "The King Lear problem", on what tests can't show about an AI that later gains power.

## Tests
#### Question: Open
id:: ed9dfb3c-8c6a-43a9-8875-c4a48fd0ad5a
level:: basic
content:: What does the "first critical try" argument about AI alignment claim? Say what makes an attempt "critical", and why trial and error can't be relied on for it.
example-answer:: It claims that aligning a powerful enough AI has to work the first time it really matters. An attempt is critical when the AI is capable enough that, if its alignment has failed, it could escape or resist our efforts to correct it. A failure then might leave no chance to learn from it and try again, so we can't count on the usual approach of trying, seeing what goes wrong and fixing it.
assessment-instructions:: Target mental model: The argument claims that aligning a sufficiently powerful AI has to succeed the first time it matters. An attempt is critical when the AI is capable enough that, if it is misaligned, humans could no longer correct it: it could escape or resist correction, or cause a catastrophe before it could be fixed. Hard problems are usually solved by trying, seeing failures and fixing them, but a failure at the critical attempt may leave no chance to learn from it and try again, so for that step trial and error can't be relied on.

#### Question: Choice
id:: 307d2971-8a11-42e5-814a-7120e42ceb50
content:: A researcher accepts the "first critical try" argument about AI alignment. Which of these claims is she committed to by accepting it?
options::
- [x] If an AI able to escape correction is misaligned, there may be no chance to fix it and retry
- If an AI able to escape correction is built, today's alignment methods probably won't work on it
- Little of use about aligning such an AI can be learned from AI systems built before it
- Today's most capable models already have goals their developers didn't intend
shuffle:: true

#### Question: Open
id:: 7c138480-b2f9-4cac-829f-05bab1345d44
content:: A journalist writes: "The first-critical-try argument predicts that humanity's first attempt to align an AI that could escape our control will fail." How accurate is this summary? Say what the argument does claim about that attempt, and how that bears on its chance of failing. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Not accurate as a summary of the argument: by itself it doesn't predict failure. It claims that the attempt has to succeed without a retry, because a failure might leave no chance to learn from it and try again. Answers may add that some who make the argument, such as Yudkowsky, do expect failure, but for other reasons; don't require this. Doesn't count if the answer agrees that the argument itself predicts failure.
- 50: How it bears on the chance of failing, any one of: it takes away trial and error, the usual way hard problems get solved, for that step, so succeeding is harder or less certain than in ordinary engineering; it makes a failure far costlier, because it can't be undone; whether the attempt fails depends on other things, such as how hard alignment is and how much can be learned beforehand from weaker systems. Accept any of these, alone or together.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not quite. It says that attempt has to work without a second chance, because a failure might not be fixable. That makes it harder than problems we solve by trial and error, but whether it fails depends on how hard alignment is and how well we prepare."

#### Question: Open
id:: 99cd0f20-90aa-4525-9772-10d81b12f6c3
content:: A product manager says: "For our current chatbot, we watch for harmful outputs after release and patch them as they turn up. The first-critical-try argument doesn't count against working that way." How far is she right? Say what decides whether the argument applies to a system, and when it would start to apply to her company's work. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: She is largely right. The argument applies only where a failure couldn't be corrected: an AI capable enough that, if misaligned, it could escape or resist correction, or cause a catastrophe before it could be fixed. Today's chatbot failures can be noticed and patched, so trial and error is fine there. Doesn't count if the answer says the argument rules out trial and error for today's systems, or treats the current chatbot as a critical attempt.
- 40: When it would apply: once the company's systems become capable enough that a misaligned one could escape or resist correction, or do irreversible harm before a fix; from then on, patching after release can't be relied on for that step. Answers may add that the habits, tools and lessons built now still matter for that later step.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right. The argument is about AI capable enough that a misaligned version couldn't be corrected; a chatbot's bad outputs can be patched. It would start to apply once their systems could escape or resist correction, where fixing things after release is no longer an option."

#### Question: Choice
id:: 37399482-31aa-499e-9cf6-0e7a8b2f1941
content:: Suppose AI systems gain the ability to escape human correction gradually, so that researchers have several years of slightly weaker systems to study first. In the first-critical-try argument, could trial and error then be relied on to align the first system able to escape correction?
options::
- [x] No, though studying the systems just below it can teach a lot before it comes
- Yes, since with small steps each failure can be caught and fixed before the next
- No, and the slower pace does not change how much can be learned before it
- Yes, since a critical attempt arises only if capability jumps suddenly
shuffle:: true

#### Question: Open
id:: 2de2b42a-839a-4b4c-9895-83d05d7e0618
content:: An AI company has spent years finding and fixing misbehaviour in its models, and so far each fix has also worked on its next, more capable model. Some people who accept the first-critical-try argument see this as good news for the critical attempt; others think it shows little about it. What question do they disagree about, and why does the answer matter so much for the critical attempt? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The question: whether what is learned from aligning weaker systems will hold for the first system that could escape correction. Accept equivalents such as "whether the fixes will carry over to an AI capable enough to escape" or "whether the critical system will be different in kind from the ones studied so far", for example because it is the first that could get away with misbehaving.
- 50: Why it matters: trial and error is only possible on the systems before the critical one. If what is learned transfers, that experience prepares the critical attempt, so it isn't really a blind first try; if it doesn't, the critical attempt is effectively untested, however much work went before. Either half, clearly stated, is enough.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They disagree about whether lessons from weaker models will hold for the first one that could escape correction. If they do, years of fixing prepare us for the critical attempt; if not, that attempt is effectively untested."

#### Question: Choice
id:: 9545c87c-397e-49b6-aca1-f047d90ef5c7
content:: A lab plans to let a capable AI agent work on its computers, with a second AI system watching the agent's actions and flagging suspicious ones to staff, who can then shut the agent down. Suppose the agent is misaligned and could escape if nothing stopped it. In the first-critical-try sense, what has to work the first time the agent tries to escape?
options::
- [x] The monitoring and shutdown, which must catch the attempt and stop it
- The agent's alignment, since a monitor adds no protection against a misaligned agent
- Nothing, since a caught attempt can be studied and the agent retrained
shuffle:: true

#### Question: Open
id:: 2d4bc254-49e3-450e-b3ca-328c1d8e3075
content:: A lab's plan for a new AI that might be capable enough to escape its control: test it thoroughly in an isolated environment cut off from the internet; if it misbehaves, retrain it and test again; once it passes, deploy it with internet access. Does this plan rely on noticing and fixing failures? Name a step that would have to work the first time, and say why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: Yes: it relies on catching misbehaviour in testing and fixing it by retraining, which is fine as long as failures in testing can be seen and corrected.
- 70: A step that must work the first time, with why, any one of: the decision to deploy, since passing the tests has to mean the AI is aligned: if it behaved well only because it was being tested, or the tests missed problems that show up outside, it may be impossible to correct once it is online; the isolation, which has to hold the first time an AI capable of escaping tries to get out, since escaping during testing leaves no retry; the tests' detection of misbehaviour, since a capable misaligned AI might hide it, so the "fix and retest" loop never triggers. Doesn't count if the answer says no step has to work the first time because failures can always be fixed by retraining.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes, it relies on spotting misbehaviour in tests and retraining. Deployment has to work the first time: if the AI behaved well only because it knew it was being tested, there's no second chance once it's online."

#### Question: Open
id:: 5ee99cea-9271-47bb-b37f-372c563d0c88
content:: In aviation, many safety rules were written after accidents showed what was needed. A government must decide whether a lab's alignment plan is good enough before the lab deploys an AI that could escape correction. What does the aviation pattern suggest will be hard about this decision? And name one thing that could make it less of a problem. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What is hard, any one of: there are no accidents with this kind of AI to show which rules are needed or which plans fail, so the government has to judge the plan in advance, from arguments and tests on weaker systems; the accident that would teach the lesson might be the catastrophe itself, leaving no chance to write the rule afterwards; regulators used to learning from failures may approve a plan that looks good but has never been tested where it counts.
- 50: Any reasonable way to make it less of a problem, for example: independent expert review or red-teaming of the plan; requiring the lab to argue in advance why the plan will work (a safety case); agreeing in advance what evidence the plan must produce; learning from failures and near misses in weaker systems; requiring safeguards that don't rely on the AI being aligned; drawing on fields that regulate risks too severe to learn from by accident; delaying deployment until there is more evidence. Doesn't count if it is to wait for an accident and regulate afterwards.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Aviation learned from crashes, but here there may be no crash to learn from before the one that matters, so the government has to judge the plan in advance. Independent red-teaming of the plan, with criteria agreed beforehand, could help."

#### Question: Open
id:: bb23106e-0f93-4225-92c5-4568790f45e1
content:: Two expert teams disagree about whether an alignment method that works on today's models will hold for an AI capable of escaping correction. Engineers who disagree about whether a new kind of bridge will stand can usually settle it within a few years. Why might this disagreement last much longer? And what does that mean for a government that waits for the experts to agree before deciding whether such an AI may be deployed? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it lasts, any one of: there are no failures of this kind of AI to settle it, as collapses, prototypes and load tests settle bridge questions; the decisive test is the critical attempt itself, and running it risks the catastrophe; evidence from weaker systems doesn't decide it, and each side can read it as fitting its view.
- 50: What it means for the government, any one of: it may wait indefinitely, or until the question is settled by the failure itself, when it is too late; so it has to decide while the experts still disagree, for example by setting precautions, requiring safeguards or holding back deployment. Doesn't count if the answer says the government can simply wait for consensus without cost.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Bridges get settled by tests and failures, but here the only decisive test is the risky deployment itself, so neither side can be proven wrong beforehand. A government waiting for agreement might wait until a failure settles it, which is too late, so it has to decide under disagreement."

#### Question: Open
id:: 7c74a950-1033-4f01-a294-5c30dc5d4a83
content:: In 2015, a large project repeated 100 published psychology studies. 97% of the originals had reported a clear effect, one that a standard statistical test judged unlikely to be due to chance, but only 36% of the repeats found one. What helped so many unreliable findings get published and go unchallenged for years? And give one way the same kind of problem could affect a company judging its own alignment plan for an AI that can't be tested by failure. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What helped, any one of: journals and careers rewarded new, striking, positive results (publication bias), so studies that found nothing went unpublished; flexible analysis and selective reporting (p-hacking, presenting after-the-fact hypotheses as planned) made chance findings look real; small samples; repeating studies was rarely done or rewarded, so errors weren't caught: the field lacked a quick, hard check on whether a finding was true. Doesn't count if the only cause given is fraud, which played a small part.
- 50: How the same could affect the company, any one of: it is rewarded for a plan that looks convincing to investors, regulators, the public or its own staff, rather than one that works, and nothing checks the plan before the critical attempt; its staff may design or read tests in ways that favour the plan they want, or report the reassuring results and set doubts aside; without a failure to expose it, a flawed plan can keep looking sound. Also accept a remedy (committing to criteria in advance, independent checks) if the answer names the problem it addresses.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Journals rewarded striking positive results, and flexible analysis made flukes look real, while hardly anyone checked by repeating studies. A company could likewise favour an alignment plan that reassures investors and regulators, and with no failure to expose it, a flawed plan could keep looking sound."
