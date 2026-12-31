---
id: 13987850-ce8e-4aed-8dd6-105a1f24d58f
priority: low
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what agent foundations research is: an attempt to work out the mathematics of agency, such as how an agent should make decisions and how it can reason about a world it is part of. Know why some researchers think alignment can't succeed without this groundwork, and know the main criticism of it: that it has little contact with the AI systems actually being built. MIRI, whose research agenda gave the field its name, stopped its own agent foundations research in 2024; a small number of researchers continue it.

Agent foundations is a bet that a young, still vague science will supply concepts that alignment needs. If you know what the bet involves, you can weigh theoretical safety work against empirical work on today's models, and judge what progress to expect from agent foundations.

**What you'll be able to do:**
- When asked, say in a sentence or two what agent foundations research tries to do, and how it differs both from empirical alignment research on current models and, despite its name, from building AI agents as products.
- Given one of the **research questions**, or a remark that alludes to one, say in a sentence or two what it asks and why someone might think the answer matters for aligning advanced AI.
- Given one of the **reasons given for the research**, or a remark that alludes to one, say in a sentence or two what it claims.
- Given one of the **criticisms**, say in a sentence or two what it claims, and how a supporter of the research might reply.
- When asked, say in two or three sentences why it's hard to say precisely what agent foundations is working on and hard to judge its progress, and why its supporters think it can still be useful as a young science. Give one comparison they draw with the early history of another science or field of engineering.

**Research questions:**
- decision theory: how an agent should choose, including when other agents can predict or copy its choices
- embedded agency: how an agent can reason and plan when it is part of the world it reasons about, rather than standing outside it
- abstractions: how high-level concepts, such as "tree" or "goal", arise from low-level detail, and whether different minds tend to arrive at the same ones
- learning-theoretic approaches: what can be proved about what an agent learns and how it behaves, using the mathematics of learning theory

**Reasons given for the research:**
- that we lack the concepts to say precisely what we want an AI to do or value
- that we lack the concepts to check what goals a trained AI has, so tests and interpretability may look for the wrong thing
- that without theory we can't tell which results on today's systems will hold for much more capable ones, and a failure there may allow no second try

**Criticisms:**
- that its idealized agents have little in common with the systems actually being built, so its results may not apply to them
- that agency and intelligence may have no simple mathematical core to find (the "realism about rationality" critique)
- that it may not produce usable results in time, given how fast AI is advancing

%% Not covered here: whether alignment as a whole is pre-paradigmatic, and deconfusion as an idea ([[Pre-paradigmatic alignment]]); arguments built on idealized agents and how far they fit today's systems ([[Classic arguments and LLMs]]); MIRI's work on accepting correction ([[Corrigibility]]); where theoretical work sits among the other agendas ([[Safety research agendas]]). %%

%% Why this node, and why these parts: Agent foundations is the main example of theoretical alignment research, and learners meet it as "MIRI's old agenda", in debates over whether theory or experiments on current models deserve the field's talent and money, and in the claim that alignment needs concepts we don't have yet. The node is small on purpose, as the scope note asks: what the field studies, why some think it's needed, and why many doubt it, at the level of ideas rather than results. The research questions are the four the scope note names; each gets one line so learners can recognise them, not work in them (logical induction, Cartesian frames, infra-Bayesianism and the like are left to readings). The reasons are the three that supporters give most (specifying goals, checking goals, knowing what generalizes when there's no second try); they are kept apart from the "young science" point, which gets its own ability because the scope note makes it the centre of the node: the field is vague, and the question is whether vague early work can still pay off. The criticisms are the scope note's main one plus two others people make as often: that there may be no clean theory to find (Ngo's "realism about rationality") and that it won't arrive in time, which is the reason MIRI itself gave in 2024. MIRI's 2024 shift is one dated sentence because it is how many people now hear about the field; who works on it now (Resolution's new team, Wentworth, Kosoy) is left to readings, as names and team changes date fast. Left out: technical content of any result, corrigibility as a MIRI problem (Corrigibility), and the classic arguments' idealized agent (Utility maximization, Classic arguments and LLMs). %%

## Self-check
How well could you explain what agent foundations research studies, and why researchers disagree about whether it's worth doing?
- I could explain its main research questions, make the best case for and against it, and say what progress in it would look like. → mastered
- I know roughly what it studies, but not the main arguments for and against it. → check
- I've heard the term, but I couldn't say what the research is about. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Pre-paradigmatic alignment]]
- [[Safety research agendas]]
- [[Utility maximization]]
- [[Inner and outer alignment]]

## Lenses
Agent foundations research tries to work out the mathematics of agency. Start with Nate Soares of MIRI, who explains why his institute thought alignment needs it. Read sections 1 and 2, from "Creating a powerful AI system without understanding why it works is dangerous" to the end of "We could not yet create a beneficial AI system even via brute force", and skip the footnotes. Pay attention to what he thinks testing can miss, and to why even a goal as simple as making diamond is hard to state. He wrote in 2015, before today's language models, which learn much of what people want from examples that people have rated. His point about testing bears on that kind of training too.

- [MIRI's Approach (Nate Soares, MIRI)](https://intelligence.org/2015/07/27/miris-approach/)

If the research questions in the list above are new to you, read the opening section of Scott Garrabrant and Abram Demski's "Embedded Agency"; skip the formula in "1.1. Dualistic agents". The essay's four subproblems aren't the four questions above: in the essay, decision theory is part of embedded agency.

- Optional: [[../Lenses/Embedded agents|Embedded Agency, section 1 (Garrabrant and Demski)]]

Richard Ngo wrote the next essay in 2018 as a sceptic of the field; he has since become an agent foundations researcher himself. Read it for where his doubt comes from.

- [[../Lenses/Realism about rationality|Realism about rationality (Alignment Forum)]]

Last, Alex Altair, another agent foundations researcher, writes about what kind of research it is and why it doesn't use experiments. Read it as one supporter's answer to the charge that the field is out of touch with the AI systems being built.

- [[../Lenses/AF not really math not really science|Agent foundations: not really math, not really science (LessWrong)]]

The cards below add the field's best-known analogy, a funder's critique, a close look at two research programmes, and a 2026 announcement of a new team.

- Going further: [[../Lenses/yudkowsky-the-rocket-alignment-problem|The Rocket Alignment Problem (MIRI)]]: Eliezer Yudkowsky's 2018 dialogue, the best-known comparison MIRI used to explain why it worked on theory first. Read it all.
- Going further: [[../Lenses/Dewey - Low credence that HRAD will be applicable|My current thoughts on MIRI's "highly reliable agent design" work (EA Forum)]]: Daniel Dewey, then at Open Philanthropy, on why in 2017 he doubted the part of MIRI's agent foundations work that he calls "HRAD". The lens shows section "3a. Low credence that HRAD will be applicable (25%?)".
- Going further: [[../Lenses/Kosoy - What agent foundations is and why work on theory in advance|Interview with Vanessa Kosoy on the Value of Theoretical Research for AI (LessWrong)]]: two answers from an interview with the researcher who created the learning-theoretic agenda. The lens shows her answers to "What are those things?" and "Why work on theory in advance?".
- Going further: [[../Lenses/LawrenceC, Lang and Jenner - Natural abstractions introduction and methodological critiques|Natural Abstractions: Key Claims, Theorems, and Critiques (LessWrong)]]: three researchers set out John Wentworth's work on abstractions, then critique how it is done. The lens shows most of the "Introduction" and most of "Methodological critiques".
- Going further: [[../Lenses/Gillen - Resolution has a new Agent Foundations team|Resolution has a new Agent Foundations team (LessWrong)]]: a short announcement from September 2026 of a new team continuing this research, and what it plans to work on.

## Tests

#### Question: Open
id:: bdcf3552-0c39-42b1-ada6-f1bf8c9108e1
level:: basic
content:: What does agent foundations research try to do? Say how it differs from empirical alignment research on today's AI models, and from building AI agents as products.
example-answer:: It tries to work out the mathematics of agency, such as how an agent should make decisions and how it can reason about a world it is part of, so as to get precise concepts, like "goal", that aligning much more capable AI may need. It works mainly with mathematics and argument about agents in general, not with experiments on existing models, which is what empirical alignment research does. Despite the name, it doesn't build AI agents.
assessment-instructions:: Target mental model: Agent foundations is theoretical research that tries to understand agency mathematically: how an agent should choose, how it can reason and plan as part of the world it models, how high-level concepts arise, and what can be proved about what an agent learns. Its aim is to supply precise concepts, such as what a goal or an optimizer is, that its supporters think aligning much more capable AI will need. Empirical alignment research works with existing models, training, testing and interpreting them; agent foundations works mostly through mathematics and argument rather than experiments on them. It doesn't build AI agents as products: "agent" there means agents in general, including future AI.

#### Question: Choice
id:: 4ee957f7-4e11-4c64-9dd0-d5ef70b9b0d2
content:: The standard mathematical model of an agent treats it as separate from its environment, interacting with it only through inputs and outputs. Research on embedded agency drops that assumption. Which of these is a difficulty that research is about?
options::
- [x] The agent is smaller than the world it is part of, so it can't hold an exact model of that world
- The agent needs a physical body, such as a robot's, to act on the world it models
- The agent sees its environment only through limited, noisy sensors, so its model is uncertain
- The agent meets situations after training that differ from the ones it was trained on
shuffle:: true

#### Question: Open
id:: 233546e9-89db-43e1-887e-e12331a006c4
content:: Decision theory, as studied in agent foundations, asks how an agent should choose, including when someone else can predict its choice, or run a copy of it, before it chooses. Why do researchers think such cases matter more for advanced AI than for people? Give one feature of AI systems that makes such cases more common for them, and one way that getting the theory wrong could matter for alignment. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A feature of AI systems, any one of: an AI can be copied, so many instances of the same system can run at once and deal with each other; its code or weights can be read or run by others, including other AIs, so its choices can be predicted closely; developers can rerun it many times on the same situation, for example in testing.
- 50: How it could matter for alignment, any one of: an AI that reasons about such cases in a way its developers didn't expect could act in ways they didn't predict, such as coordinating with copies of itself or with other AIs against its overseers; it could be exploited, threatened or manipulated by others who can predict it; without the theory we can't say how a capable AI will reason in these cases, so we can't predict or specify its behaviour there; it bears on whether AI systems can make commitments others can rely on. Accept any other fair way the theory bears on whether an AI behaves safely.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "An AI can be copied and its code inspected, so others can predict exactly what it will do. If it reasons about that in a way we don't expect, copies of it might coordinate with each other in ways its overseers never planned for."

#### Question: Open
id:: a2690a06-285c-47e9-8ea7-e1dc9cd59f21
content:: The natural abstraction hypothesis says that very different minds learning about the same world tend to arrive at the same high-level concepts, such as "tree", "person" or "goal". Why would it matter for aligning advanced AI whether this is true? Say what would be easier if it is true, and what would be harder if it is false. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What would be easier if true, any one of: we could find the AI's own versions of our concepts inside it, and so read or check its goals; we could state what we want in concepts the AI shares, so it would mean by them what we mean; what it learned would generalize to new situations roughly as our concepts do.
- 50: What would be harder if false, any one of: an AI's concepts could be alien to us, so we couldn't translate what it represents or wants into terms we understand; we couldn't rely on it understanding our instructions or values as we mean them; tools that inspect its internals could look for concepts it doesn't have.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If it's true, an AI would carve up the world roughly as we do, so we could find its goals inside it and state what we want in terms it shares. If it's false, its concepts might be alien, and we couldn't tell what it's after or be sure it understood our goals as we mean them."

#### Question: Open
id:: 402622c9-5389-450b-a13f-23df0c9766be
content:: Some agent foundations researchers argue that to align a much more capable AI, we will need a precise, mathematical statement of what we want it to do, or of a property such as "do what I mean", rather than only many examples of behaviour labelled good or bad. Why do they expect labelled examples to stop being enough as AI becomes much more capable? And what would a precise statement give that the examples don't? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why examples stop being enough, any one of: a capable system optimizes hard for what the examples reward, which is what looks good to the labellers, and under strong optimization that comes apart from what we want (Goodhart's law); a capable system reaches new situations the examples don't cover, where what it learned need not match what we meant; it exploits the labellers' mistakes. An answer that says only that labelling is slow or costly doesn't meet this element.
- 50: What a precise statement gives, any one of: it would keep meaning what we intend however hard the AI optimizes for it, or in new situations; it would let us check or prove that a system meets it, rather than trusting that its behaviour looks fine; it would tell us what to look for inside a trained system.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A very capable AI would optimize hard for whatever looks good to the labellers, and under that pressure looking good and being good come apart. A precise statement would keep meaning what we want however hard it's optimized, and we could check a system against it."

#### Question: Choice
id:: 17e55032-ea55-4829-9735-92ef72f6ea1c
content:: Which of these findings would most strengthen the "realism about rationality" critique of agent foundations?
options::
- [x] Each more capable AI runs on many special-purpose tricks with no unifying principle
- Few results from agent foundations turn out to be used in building today's AI systems
- AI capabilities keep advancing faster than most researchers expected a decade earlier
- The most capable AI systems keep being trained on data rather than designed around a goal
shuffle:: true

#### Question: Open
id:: ee2fb059-e6bf-4739-8a93-bbd8ffc65380
content:: A common criticism of agent foundations is that it studies idealized agents with little in common with the AI systems actually being built, so its results may never apply to them. Give one reply its supporters make. Then give their reason for thinking that experiments on today's models can't settle, on their own, how to align much more capable AI. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A supporter's reply, any one of: the research is about agents much more capable than today's systems, which show little of what it studies, so a poor match with them is expected; agency doesn't depend on how a system is built, as computation doesn't, so a theory of it can apply whatever the architecture (computability theory was worked out before modern computers); much of the work is about limited agents that are part of their world, not only ideal ones; training and competition will push capable systems to act more like agents, so the theory will fit them better over time; the aim is concepts, such as what a goal is, to check any system against, not a design to build from.
- 50: Why experiments can't settle it on their own, any one of: results on today's systems may not hold for much more capable ones, and without theory we can't tell which will; a failure with a much more capable system may leave no second try, so learning by trial and error can't be relied on; proxies that look fine now can break down under much stronger optimization.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They say it's about agents far more capable than anything that exists, so it shouldn't be expected to look like today's models. And tests on today's models can't show which results will hold at that level, where a failure might leave no chance to try again."

#### Question: Open
id:: 43aa7aee-a6c6-43d4-83a8-fd163aff9c13
content:: A student is considering a career in agent foundations research. She learns that in 2024 MIRI, whose research agenda gave the field its name, ended its own agent foundations research, because its leaders had grown pessimistic that the work would produce significant results in time, given how fast AI was advancing. What would she need to believe for the research to be worth doing despite that reason? Give two different considerations. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Two different considerations, 50 each, from any of: there may be more time than MIRI's leaders feared, because powerful AI comes later or a pause or slowdown buys time; partial results, such as clearer concepts, could help other safety work (interpretability, evaluations, specifying goals) well before the theory is complete; AI systems may speed up the research itself, especially if people already know what questions to ask; the payoff if it works is large enough that a long-shot bet is worth a few researchers; the concepts may be needed later in any case, for example to check alignment work that AI systems produce; the field's prospects aren't settled by one organization's judgment, since others still pursue it. An answer that treats MIRI's decision as showing the research is mistaken or could never apply to real AI systems doesn't get credit for that consideration, since MIRI's stated reason was about timing.

MIRI's June 2024 newsletter said its agent foundations team would leave at the end of June 2024 to work independently, because Nate Soares and Eliezer Yudkowsky had grown more pessimistic, as capabilities advanced rapidly, that the work would yield significant results in the relevant timeframe. A small number of researchers continue the research as of late 2026.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "She'd need to think there's more time than MIRI feared, for example if AI progress slows. Or that even partial results, like clearer concepts of what a goal is, would help interpretability and other safety work before the full theory is done."

#### Question: Open
id:: 75886734-6baf-4ace-80f1-abd72db45049
content:: Agent foundations is often called vague: its central concepts, such as "agent" and "goal", have no agreed definitions, and it is hard to tell whether it is making progress. Why do its supporters think such a young science can still be worth pursuing? Give one comparison they draw with the early history of another science or field of engineering. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it can still be worth pursuing, any one of: many sciences began with vague concepts that only later became precise, and early, confused-looking work is how that happens; the vagueness reflects how early the field is, not that its questions are wrong; if aligning advanced AI needs precise concepts, someone has to start this work, and the payoff would be large; building first and understanding later may not allow correction if something goes wrong.
- 50: A comparison, any one of: trying to aim a rocket at the Moon before anyone had the mathematics of trajectories (the Rocket Alignment Problem), where the needed theory has to come first and early work on it looks unrelated to rockets; computability theory, worked out before general-purpose computers were built; cosmology, which built a precise theory without experiments; nuclear physics, which got the first reactions mostly right on the first try; any other field whose basic concepts started vague and became precise, such as early thermodynamics or information theory. Accept any fair comparison of this kind, and don't mark down small slips in the history if the point of the comparison is right.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Many sciences started with fuzzy concepts that only later became exact, and if alignment needs exact concepts, someone has to do that early work. MIRI compares it to trying to aim a rocket at the Moon before anyone had worked out the mathematics of orbits."
