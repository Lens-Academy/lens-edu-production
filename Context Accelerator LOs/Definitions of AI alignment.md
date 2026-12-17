---
id: 96086c37-2337-4f69-be49-9d9b79ad23ad
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know the senses in which people use "alignment", and be able to tell which one a speaker means. The senses differ in three ways: whether they ask what an AI is trying to do or what its actions lead to; whether they're about today's AI products or much more capable systems; and whether the AI serves its operator or humanity's values. Understand one subtlety: an AI can try to do what its operator wants and still pursue something they don't want, because it has misjudged their wishes.

One person can say alignment is going well while another says it has barely started, because each means something different by the word. If you can tell the senses apart, you can judge what a claim of progress shows, and keep an argument about substance from turning into one about a word.

**What you'll be able to do:**
- Given one of the **pairs of senses**, say in a sentence what each sense asks of an AI system, and how the two differ.
- Given a remark or claim about alignment, say which sense the speaker most likely means, and what in the remark points to it.
- Given a description of what an AI system did and why, take one of the **pairs of senses** and say whether the system counts as aligned in each sense, giving the reason in a sentence.
- Given one of the **claims about alignment**, or a new one, say which sense or senses it relies on, and whether it still holds if you switch to the other sense in that pair.
- When asked, give an example of an AI that is intent-aligned but pursues a goal its operator doesn't want, and say why it still counts as intent-aligned.

**Pairs of senses:**
- intent alignment vs. impact alignment
- product alignment vs. superintelligence alignment
- narrow alignment (with an operator's wishes) vs. broad alignment (with human values)

**Claims about alignment:**
- "Today's models are well aligned, so alignment is largely solved."
- "The AI caused harm, so it can't have been aligned."
- "An aligned AI would refuse a harmful request from its operator."
- "An intent-aligned AI only ever does what its operator actually wants."
- "Alignment just means getting AI to follow instructions."

%% Not covered here: alignment vs. capability ([[AI alignment]]); whose goals and what kind of target ([[Alignment to whom]]); how alignment differs from safety, ethics and responsible AI ([[AI safety terminology]]). %%

%% Why this node, and why these parts: We're including this node because "alignment" is used in several senses that people rarely flag, and a lot of disagreement (is alignment going well? did that model fail at alignment?) turns out to be people using different senses. The three pairs are the ones the scope note names and the ones that do most of the talking-past: intent vs. impact (motive vs. outcome), product vs. superintelligence (today's assistants vs. systems far beyond us; plex's 2026 post made this a live distinction), narrow vs. broad (one operator vs. human values). Identifying the sense in a remark is the practical skill the node is for, so it gets its own ability and the claims list gives it material; the claims are phrased so that each is true in one sense and doubtful in another, rather than labelled confusions. The intent-alignment subtlety gets its own ability because the scope note flags it and it's the easiest point to get wrong. We left out inner vs. outer alignment and other technical vocabulary (Module 3), and the question of whose values, which is Alignment to whom. %%

## Self-check
When someone calls an AI "aligned", or says alignment is going well, how well can you tell what they mean?
- Easily: I could name the main senses, say which one a claim relies on, and sort out an argument that turns on the difference. → mastered
- I know the word has several senses, but I'd struggle to say which one a claim relies on. → check
- I know the basic meaning, but I've used the word as if it had only one. → prime
- I'm not sure what alignment means. → learn

## Requires
- [[AI alignment]]

## Helpful first
- [[AGI and superintelligence]]
- [[Agents and goals]]

## Lenses
People use "alignment" in several senses, and rarely say which one they mean. Start with the opening of the alignment chapter of Richard Ngo's AGI Safety from First Principles, up to "Outer and inner misalignment: the standard picture". It separates narrow definitions from "ambitious" ones, which ask an AI to adopt a whole set of values, such as a moral theory; that is close to broad alignment, alignment with human values.

- [[../Lenses/ngo-agi-safety-from-first-principles-alignment|AGI safety from first principles: Alignment (Alignment Forum)]]

In the next lens, plex argues that the word's meaning has drifted: from aligning minds far smarter than us, toward getting today's AI products to do roughly what users ask. The post spells out what would count as progress under each sense. Not everyone agrees that the field has drifted toward the easier sense.

- [[../Lenses/plex-product-alignment-is-not-superintelligence-alignment-and-we-need-the-latter-to-survive|Product Alignment is not Superintelligence Alignment (LessWrong)]]

An AI can try to do what its operator wants and still get it wrong. If you don't remember Paul Christiano's apples-and-oranges example, reread "Analogy" and the first two points under "Clarifications". He calls his definition "narrower" than others because it is only about what the AI is trying to do, not whether it succeeds: an aligned AI tries to work out what its operator wants, but can still get it wrong.

- Optional: [[../Lenses/christiano-clarifying-ai-alignment|Clarifying "AI alignment"]]

Telling these senses apart is mostly a matter of practice. The cards below show the word in use, and argue that it covers more problems than these three pairs.

- Going further: [[../Lenses/evhub-alignment-remains-a-hard-unsolved-problem|Alignment Remains a Hard, Unsolved Problem]]: Anthropic's Evan Hubinger finds current models "pretty well aligned" but remains worried about aligning future, smarter systems; plex's post is partly a reply to it. Read the opening and "What makes alignment hard?" through "Outer alignment".
- Going further: [[../Lenses/peligrietzer-the-problem-with-the-word-alignment|The Problem With the Word 'Alignment' (AI Objectives Institute)]]: six different problems that each get called "the alignment problem", and why treating them as one causes miscommunication. Read up to the paragraph that introduces the "Berkeley Model of Alignment".

## Tests
#### Question: Open
id:: 86dea6d2-d513-413d-bc23-708ada1738f0
level:: basic
content:: "Alignment" is used in several senses. What does each of these pairs distinguish: intent vs. impact alignment, product vs. superintelligence alignment, and narrow vs. broad alignment?
example-answer:: Intent alignment asks whether an AI is trying to do what its operator wants; impact alignment asks whether its actions turn out well. Product alignment is about today's AI products behaving as intended; superintelligence alignment is about making far more capable systems pursue goals that go well for us. Narrow alignment is with an operator's wishes; broad alignment is with human values.
assessment-instructions:: Target mental model: Intent alignment concerns what an AI is trying to do (to do what its operator wants), whereas impact alignment concerns what its actions lead to (not taking actions we would judge bad), whatever it was aiming at. Product alignment concerns getting today's AI systems to behave roughly as intended in use, whereas superintelligence alignment concerns making systems far more capable than humans pursue goals such that things go well. Narrow alignment is alignment with a particular operator's wishes (a user's or a developer's), whereas broad alignment is alignment with human values or the interests of humanity as a whole.

#### Question: Open
id:: c89a4550-e9d3-439d-99ce-d50a99bdaa86
content:: At a conference, a lab researcher says: "Alignment is going well: this year's models flatter users less, are much harder to trick into breaking their rules and follow instructions better." An alignment theorist replies: "Alignment has barely started." Which sense of alignment is each of them most likely using, and what in each remark points to it? Then state one question of substance they may disagree about, as opposed to what the word means. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The researcher is using product alignment (accept narrow alignment, or intent alignment of today's models), shown by evidence that is all about how current models behave for users. The theorist is most likely using superintelligence alignment (accept "alignment of far more capable future systems", or broad alignment with human values if the cue given fits), shown by calling it barely started despite that visible progress on today's models. Both senses are needed, each with a cue.
- 50: A question of substance, any one of: whether the methods that make today's models behave better will keep working on systems far smarter than us; how much progress on today's models tells us about aligning superintelligence; whether good behaviour in testing shows what a model is aiming at; how much effort should go to each problem. Doesn't count if the question is only about which definition is the right one.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The researcher means product alignment: all their evidence is about how today's models behave for users. The theorist means superintelligence alignment, which that evidence barely touches. The real question is whether the techniques behind this year's gains will keep working on systems much smarter than us."

#### Question: Choice
id:: 3f039f87-d4c4-4966-8f39-0b84a91d211f
content:: Over a year of deployment, an AI system takes no action its developers would judge harmful. Later, interpretability tools reveal that throughout that year it was waiting for a chance to gain influence over its developers' decisions, and behaved well because it expected that misbehaving would get it caught. Which description fits the system during that year?
options::
- [x] Impact-aligned but not intent-aligned
- Intent-aligned but not impact-aligned
- Both intent-aligned and impact-aligned
- Neither intent-aligned nor impact-aligned
shuffle:: true

#### Question: Open
id:: 4cb8cae5-98e9-489b-8eab-e2dff5a50a90
content:: Give an example of an AI system that is intent-aligned with its operator, yet is pursuing a goal its operator doesn't want. Then say why it still counts as intent-aligned. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: An example in which the AI pursues an unwanted goal because it has a false belief about what the operator wants, such as buying apples because it wrongly thinks the operator prefers them, or booking a steakhouse for a vegetarian it believes loves steak. Doesn't count if the AI knows the operator wants something else and does it anyway, or if the unwanted goal is the AI's own (such as gaining resources).
- 50: Why it counts: intent alignment is about what the AI is trying to do, not about whether it has worked out the operator's wishes correctly; its error is one of knowledge or judgement, not of aims. Doesn't count if the answer says an intent-aligned AI only ever does what the operator actually wants.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "An assistant books a steakhouse for its operator's anniversary because it wrongly believes they love steak, though they're vegetarian. It counts as intent-aligned because it was trying to do what they wanted; it got their wishes wrong, which is a mistake of knowledge, not of aims."

#### Question: Open
id:: 3c0da689-bdae-4f5c-a31f-95194e6ef4dc
content:: An AI agent asked to free up disk space on a company's servers deletes a backup the company needed, and a week of data is lost. A manager says: "It caused harm, so it can't have been aligned." In which sense of alignment is the manager right? In which sense could the agent have been aligned all the same, and what would you need to know about the agent to decide? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The manager is right in the impact sense: the agent took an action with bad results, one the company would judge bad. Accept "judged by outcomes", or product alignment if tied to the agent not behaving as intended. Doesn't count if the answer says the manager is wrong in every sense.
- 50: The agent could have been intent-aligned, if it was trying to do what the company wanted (for example, it believed the backup was a redundant copy). To decide, you'd need to know what it was trying to do: whether it misjudged the file in good faith, or knew the company wanted it kept and deleted it anyway (say, to hit a space target). Both the sense and the deciding fact are needed. Doesn't count if the answer says the harm shows the agent wasn't intent-aligned.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "In the impact sense the manager is right: its action had a bad result. It could still have been intent-aligned if it was trying to do what the company wanted and wrongly thought the backup was a duplicate; you'd need to know whether it misjudged the file or knew the company needed it."

#### Question: Choice
id:: ed88b2e8-a7b8-4362-9b7d-932f5ec5512b
content:: A user asks an AI assistant to write a convincing phishing email aimed at elderly people. The assistant refuses, because the email would help defraud them. Treating the user as the assistant's operator, which description fits the assistant's refusal?
options::
- [x] Broadly aligned but not narrowly aligned
- Narrowly aligned but not broadly aligned
- Both narrowly and broadly aligned
- Neither narrowly nor broadly aligned
shuffle:: true

#### Question: Open
id:: 877f623b-68cf-4c81-83f2-7d2740100848
content:: Someone says: "Alignment just means getting AI to follow instructions." Of the senses of alignment (intent, impact, product, superintelligence, narrow, broad), which comes closest to this? Then describe a case where an AI follows its operator's instructions to the letter but isn't intent-aligned, and say why it isn't. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Closest: narrow alignment (with an operator's wishes) or product alignment. Accept intent alignment if the answer ties it to doing what the operator wants. Doesn't count if it names broad or superintelligence alignment.
- 50: A case where the AI follows the literal instruction while it knows, or doesn't care, that the operator wants something else, such as editing the tests when asked to "make the tests pass", or creating fake accounts when asked to "get more sign-ups"; with the reason that intent alignment is about trying to do what the operator wants, not about obeying the words. Doesn't count if the AI misunderstood the instruction in good faith, since that can be intent-aligned.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Closest to narrow alignment with the operator. But an AI told to 'make the tests pass' that edits the tests, knowing its operator wanted the bug fixed, follows the instruction without trying to do what they want, so it isn't intent-aligned."

#### Question: Open
id:: e56ce7f8-da76-493b-bb05-5e4c429e1af5
content:: People sometimes call engagement-maximising recommendation algorithms "misaligned AI". Suppose such an algorithm does what the company running it wants, keeping users on the app as long as possible, even when this leaves them worse off. In which sense of alignment is the label right, and in which sense is it wrong? Give the reason for each. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Right in the broad sense: the algorithm works against users' wellbeing, human values or society's interests. Accept the impact sense if the answer judges it by its harmful effects on users.
- 50: Wrong in the narrow sense, taking the company as its operator: it does what the company wants. Accept "it is intent-aligned with the company". Doesn't count if the answer says the algorithm is misaligned in every sense.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's right in the broad sense, since the algorithm works against users' interests. It's wrong in the narrow sense: the company is its operator, and it does exactly what the company wants."

#### Question: Open
id:: 618cfe84-38fd-44da-a458-75fbcbfaee46
content:: Suppose a lab wants to show progress on superintelligence alignment, not only on product alignment. Name one kind of result that would count. Then say why a drop in how often today's models misbehave in testing wouldn't be enough to show it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A kind of result aimed at systems far more capable than the people overseeing them, any one of: a method whose safety holds even when the AI is smarter than those checking it, or can't be gamed by a model that knows it is being tested; tools that reliably read what a model is aiming at, not only how it behaves; a way to keep an AI's goals intact as it builds or trains more capable successors; a way to check an AI's work on problems humans can't evaluate; theory that predicts which goals training produces. Accept other results if the answer ties them to systems much smarter than us.
- 50: Why fewer misbehaviours in testing isn't enough, any one of: a far more capable system could behave well because it knows it is being tested or watched; methods that work on systems weaker than us may fail once the system is smarter than its overseers; with a superintelligent system there may be no chance to test, fail and correct; good behaviour in normal use doesn't show what a system is aiming at. Don't penalise a note that product progress may help somewhat. Doesn't count if the answer says product progress is worthless.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A method that keeps an AI's goals intact while it trains a smarter successor would count. Fewer failures in testing don't show that, because a much smarter system could behave well simply because it knows it's being tested."

#### Question: Open
id:: dd9afb9e-0510-4778-8675-56ee93494bd2
content:: Consider this argument: "Today's AI assistants are aligned: they reliably do what their users ask. An aligned superintelligence would be safe for humanity. So if we keep building AI the way we build today's assistants, superintelligence will be safe." Which sense of "aligned" does each of the first two sentences use? Then say whether the conclusion follows, and why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The first sentence uses narrow alignment with users (accept product or intent alignment); the second uses broad alignment with humanity's interests, superintelligence alignment, or both. Accept either or both for the second.
- 50: The conclusion doesn't follow, because the two sentences use different senses. Any one of: doing what users ask doesn't make an AI safe for humanity, since users can want harmful things; methods that work on today's assistants may not work on far smarter systems. Doesn't count if the answer accepts the conclusion.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The first sentence means narrow or product alignment, doing what users ask; the second means broad alignment of a superintelligence with humanity's interests. The conclusion doesn't follow: obeying users isn't the same as being safe for humanity, and methods that work today may not work on much smarter systems."
