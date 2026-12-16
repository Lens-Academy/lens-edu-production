---
id: 73511ab0-4b32-47bf-8d93-9f52a605cb60
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the main proposals to pause or stop frontier AI development, and why people disagree about them. The proposals range from a short moratorium on the largest training runs to an indefinite international halt, and from a company stopping voluntarily to binding law. Each has to answer the same practical questions: what stops, who has to comply, how anyone checks that it's kept, and when it ends. Be able to set out the main arguments on both sides, from enforcement and rival countries to the benefits given up.

Proposals for a pause differ so much that an objection to one often misses another. If you know what a proposal actually asks for, and which arguments bear on it, you can judge a call to slow down on its merits instead of accepting or dismissing it whole.

**What you'll be able to do:**
- Given a description of a proposal to pause or slow AI development, say where it stands on each point in **How proposals differ**, and which points it leaves open.
- Given one of the points in **How proposals differ**, such as how compliance is checked, say in a sentence or two what a proposal has to get right on that point for a pause to work, and what makes that easier or harder.
- Given one of the **arguments for a pause** or **arguments against a pause**, or a remark that alludes to one, say in a sentence or two what it claims and what the other side's main reply is.
- Given one of the **arguments against a pause** and a specific proposal, say how much the argument applies to that proposal, and which features of the proposal make it apply more or less. For example, the worry that rival countries pull ahead applies much less to a pause that every major country has agreed to.

**How proposals differ:**
- what the pause stops: training runs above a certain amount of compute, all frontier AI development, or the building of superintelligence. Some proposals only slow development ("pacing") instead of stopping it.
- who has to take part: one or more companies that choose to, every company in a country under its law, or every major country under an international agreement
- how anyone checks that the pause is being kept, and what happens to those who break it: the developers can report on themselves, national regulators can inspect them, or an international body can watch for violations, for example by tracking AI chips and data centres
- when the pause starts: now, or only once AI models reach dangerous capability levels (a "conditional pause"). Some proposals don't pause yet, but build the ability to pause later.
- when the pause ends: after a fixed time (a "moratorium"), once developers can show their systems are safe, or never (a permanent ban)

**Arguments for a pause:**
- it buys time for alignment and safety research
- it gives governments and society time to adapt
- it lets capabilities be tested before anyone goes further
- it stops a race that no single developer can stop alone
- much of the public says it wants AI to slow down

**Arguments against a pause:**
- it can't be verified or enforced well enough
- it isn't politically feasible
- hardware overhang: progress jumps suddenly when the pause ends
- better algorithms and cheaper chips make it harder to hold over time
- those who don't join, such as rival countries or less careful companies, pull ahead
- it delays AI's benefits
- safety research needs access to the most capable models
- a temporary pause could become permanent, or concentrate power in a few firms or regulators

%% Not covered here: whether slowing down would hand the lead to China ([[China and slowing down]]); how treaties are designed and verified (International AI treaty); why actors race and the alignment tax ([[AI race dynamics]]). %%

%% Why this node, and why these parts: A pause or slowdown is one of the most visible asks in AI safety, from open letters to campaigns, bills, lawsuits and labs' own pacing proposals, and people often dismiss or back "a pause" as a single thing. We describe proposals by the choices each has to make (what stops, who complies, how it's checked, when it starts and ends) rather than by a list of named forms, because real proposals combine choices (an international pause until shown safe), and the strongest objections (overhang, non-participants, lost benefits) turn on particular choices; the fourth ability tests exactly that. Checking and enforcement get their own item because whether any pause works mostly comes down to them, which is also where it connects to compute governance and treaties later. The arguments are the ones that recur in the 2023 pause debate and since, given in terms their holders would use; questions test understanding of them, not which side is right. We left the China case to its own node since it's big enough to need one, treaty design to the Module 4 treaty node, and current pacing proposals to the readings since they date fast. %%

## Self-check
How well could you weigh up a proposal to pause or slow frontier AI development?
- I could tell the main kinds of proposal apart, say which arguments on each side apply to which kind, and say what it would take to verify one. → mastered
- I know the main arguments for and against, but I couldn't say which kinds of pause they apply to. → check
- I've heard calls for a pause, but I couldn't give the arguments on each side. → prime
- It's new to me. → learn

## Requires
- [[AI race dynamics]]

## Helpful first
- [[AI governance]]
- [[Compute]]
- [[Algorithmic progress]]
- [[Expert opinion on AI]]

## Lenses
"Pause" can mean anything from a six-month moratorium to a permanent ban, and much of the debate turns on which one is meant. Start with Scott Alexander's summary of a 2023 debate among people who all took AI risk seriously. He sorts their views into five camps. For each camp, he says when the pause would start and end; as you read, sort which objections land on it and which miss it.

- [[../Lenses/alexander-pause-for-thought-the-ai-pause-debate|Pause For Thought: The AI Pause Debate (Astral Codex Ten)]]

The debate has moved on since then. In September 2026, Anthropic's CEO Dario Amodei argued for "pacing the frontier" rather than pausing. He argues that a pause made little sense in 2023, when models were too weak to teach researchers much, but that slowing down does now. He also lists four levels of global agreement, which get harder to reach the closer they come to a full pause. Since the essay, Anthropic has delayed its next pretraining run and OpenAI has proposed a pacing scheme of its own.

- [[../Lenses/darioamodei-dario-amodei-we-must-pace-the-frontier|We Must Pace the Frontier (Dario Amodei)]]

Proponents of an international halt argue that it could be enforced through chips and datacenters. If you haven't seen how, read this short piece by Eliezer Yudkowsky and Nate Soares, who also argue that the window for it is closing, and say why.

- Optional: [[../Lenses/IABIED - QA - Shut Down Global AI Development|What Would It Take to Shut Down Global AI Development?]]

The cards below go further: the full case against a pause, a campaign group's proposal for one, and closer looks at conditional pauses and at how restraint could backfire.

- Going further: [[../Lenses/belrose-ai-pause-will-likely-backfire-guest-post|AI Pause Will Likely Backfire (Nora Belrose)]]: the 2023 case against a pause that Pause For Thought summarises, including why a realistic pause would not be international, and the hardware overhang in numbers. Read the opening, then from "Realistic AI pauses would be counterproductive" to the end.
- Going further: [[../Lenses/pauseai-pauseai-proposal|PauseAI Proposal (PauseAI)]]: the main pause campaign group's proposal for a treaty that pauses training of the most powerful AI systems until they can be built safely, with an international agency to approve training runs and check compliance.
- Going further: [[../Lenses/karnofsky-if-then-commitments-for-ai-risk-reduction|If-Then Commitments for AI Risk Reduction (Carnegie)]]: Holden Karnofsky on the idea behind conditional pauses: if a model reaches a dangerous capability, development or deployment waits until safeguards are in place. Read "Introduction" and "Limitations and Common Concerns About If-Then Commitments".
- Going further: [[../Lenses/carlsmith-on-restraining-ai-development-for-the-sake-of-safety|On restraining AI development for the sake of safety (Joe Carlsmith)]]: forms of restraint from one company slowing down to international regimes, and how restraint could backfire by concentrating power or ceding ground to authoritarian countries. Read section 4, "Forms of capability restraint", and section 6.3, "Ways that capability restraint could end up net negative".

## Tests
#### Question: Open
id:: 5198b51e-1b73-43eb-9b92-02e118babc2a
level:: basic
content:: Calls to pause frontier AI development cover very different proposals. What are the main ways they differ, and why does that matter?
example-answer:: They differ in what would stop (only the largest training runs, all frontier development, or building superintelligence), who has to comply (one company by choice, companies under a national law, or every major country under a treaty), and how compliance is checked and enforced. They also differ in when the pause starts and ends: now or only once models reach dangerous capabilities, and after a fixed time, once systems are shown to be safe, or never. Because of this, an argument for or against one kind of pause often doesn't apply to another.
assessment-instructions:: Target mental model: Proposals to pause frontier AI development differ in what would stop (for example only training runs above a compute threshold, all frontier development, or building superintelligence), who has to comply (one company voluntarily, companies under national law, or every major country under an international agreement), and how compliance would be checked and enforced. They also differ in when the pause starts and ends: now or only once models reach dangerous capability levels, and after a fixed time, once developers show their systems are safe, or never; some proposals only slow development or build the ability to pause later. Because the proposals differ so much, an argument for or against one form often doesn't apply to another.

#### Question: Open
id:: 65be8f3c-25df-4a7f-bed8-2aba34594cb1
content:: Some argue that a six-month moratorium on training the largest AI models could backfire, with a sudden jump in capabilities when it ends. Explain how that jump would come about, and say whether the same worry applies to slowing development (letting each new model go only a limited step beyond the last) rather than stopping it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Explains the jump: during the moratorium other inputs keep advancing (any one of: chips keep being made, get cheaper or pile up; algorithms keep improving; investment keeps growing), so when it ends developers can train a much larger model at once instead of reaching that level step by step. This is often called a "hardware overhang". Doesn't count if it says only that developers "rush" or "catch up", with nothing on what built up during the pause.
- 40: Says the worry applies less to slowing, because progress continues in smaller steps, so less unused capacity builds up. Also accept an answer that adds that some backlog can still build if slowing holds progress well below what the hardware allows. Doesn't count if it says slowing has the same problem to the same degree, or a worse one.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "While training is paused, chip production and algorithm research carry on, so when the moratorium ends labs can train a much bigger model straight away and capabilities jump. Slowing has less of this problem, since progress keeps going in small steps and less unused compute piles up."

#### Question: Open
id:: d17a9482-5cb0-4601-8136-acca4774d129
content:: One objection to pausing frontier AI is that those who don't join, such as rival countries or less careful companies, would pull ahead. How strongly does this bear on (a) a voluntary pause by a single AI company and (b) a halt on frontier development agreed and enforced by the major states? Give a reason for each. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: (a) Bears strongly: the other companies and countries carry on, so the frontier keeps advancing anyway, and the company that pauses only loses its place, and its influence, to less cautious developers. Also accept "less strongly if the company has a lead big enough to spend on the pause", as long as it says the others carry on.
- 50: (b) Bears much less, or less directly: the halt is designed to bind all the major developers, so the objection applies only through states that stay outside it or through cheating; how much it bites then depends on which states join and on verification and enforcement (for example through control of AI chips). Accept "weakly, if the key countries join and it can be enforced". Doesn't count if it says the objection bears equally on both.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "(a) Strongly: other labs just carry on, so the frontier isn't paused and the company that stops falls behind less careful ones. (b) Much less: the halt binds every major developer, so the objection only bites if some countries stay out or cheat, which comes down to enforcement."

#### Question: Choice
id:: fdbc3de9-9f15-45c6-a166-a1a57cd59232
content:: A rule bans AI training runs that use more than a fixed amount of compute, and stays in force for several years. What is likely to happen over those years to the most capable model that can be trained within the limit?
options::
- [x] It gets more capable, even though the limit doesn't change
- It stays about as capable, because the limit doesn't change
- It stays about as capable, but more developers can afford it
- It gets more capable, but only once AI chips get cheaper too
shuffle:: true

#### Question: Open
id:: b4de1fa0-9316-4e13-bffd-d150856267f7
content:: An international agreement to halt frontier AI training would need a way to check that no country or company is training a frontier model in secret. Name two features of frontier training runs that make them possible to detect or control. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Names two correct features, such as: they need very large numbers of specialised AI chips; those chips come from a few companies and a narrow supply chain (for example Nvidia, TSMC and ASML), so their sale and location can be tracked or licensed; they run in large data centres that are hard to hide (for example from satellites); they draw a great deal of electricity and need heavy cooling; they cost a great deal and need large, specialised teams. Give 50 for one correct feature.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They need tens of thousands of specialised chips, which only a few companies make, so the chips can be tracked; and they run in huge data centres that draw a lot of power and are hard to hide."

#### Question: Open
id:: c647b320-6f06-47c2-b22f-7016f9e59451
content:: One argument against pausing frontier AI is that safety research needs access to the most capable models. What is the reasoning behind it, and what is the main reply from pause supporters? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The reasoning, any one of: some risks and failures (such as deception or dangerous capabilities) only show up in the most capable models; safety methods that work on weaker models may not work on stronger ones; much safety work is done at, and paid for by, the companies at the frontier, so stopping them would cut it off.
- 50: The reply, any one of: a pause freezes the frontier rather than removing it, so the most capable existing models stay available to study and research can catch up with them; research on today's most capable models is far from finished; a pause on training more capable models needn't stop work on existing ones.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Some problems only appear in the most capable systems, so research on weaker models may not carry over. But a pause freezes the frontier rather than taking it away: researchers can keep studying the best existing models, which are still far from understood."

#### Question: Choice
id:: 9ee1732d-1ce7-4506-ae48-7a1636a12a74
content:: A frontier AI company commits that if testing shows one of its models can give serious help to someone building a biological weapon, it will stop training more capable models until it has safeguards that meet an agreed standard. Its tests so far show no model with that capability. What pause, if any, does the commitment require of the company now?
options::
- [x] None for now, on either training or release
- A pause on training until the safeguards are ready
- A pause on training until it shows no model would have it
- A pause on releasing models, but not on training them
shuffle:: true

#### Question: Open
id:: f53eafd1-5f96-4ba6-97db-62001f76b7bb
content:: Suppose an international agreement banned AI training runs larger than today's largest for five years. Which kinds of benefit from AI would it delay, and which would stay available during those years? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Delayed: benefits that need models far more capable than today's, beyond what better algorithms alone could reach within the limit, for example any one of: AI that does research or science well beyond what current models can; large further gains in general capability; breakthroughs expected only from much more capable future systems.
- 50: Still available, any one of: using, deploying and building products on existing models; applying them in medicine, science, coding and so on; specialised or smaller models (for example for protein structure or weather forecasting), which use far less compute than the limit; some gains from better algorithms within the limit. Doesn't count if it says the ban would stop people from using existing models.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would delay whatever needs much more capable models than today's, such as AI making new scientific discoveries on its own. Existing models could still be used and built into products, and smaller specialised models, like those for protein design, would carry on."

#### Question: Open
id:: ad304e5e-8261-4bbc-929a-27c2776a0848
content:: Pause supporters argue that a pause buys time for alignment and safety research. What would have to be true for that extra time to make AI safer, and what is one reason opponents doubt it would? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What would have to be true, any one of: safety research makes real progress during the pause, rather than stalling with it; what it finds is actually used when development resumes; the pause lasts long enough for safety research to catch up with capabilities. Doesn't count if it says only that more time is always better.
- 50: A reason opponents doubt it, any one of: much safety research needs models more capable than those available during the pause; capabilities could jump when the pause ends, using up the time gained; those who don't join keep advancing, so only the careful developers lose time; a realistic pause may be too short, or too leaky, for research to catch up. Doesn't count if it says only that safety research is useless.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It only helps if safety research actually advances during the pause and its results are used when training resumes. Opponents doubt this because much safety work needs more capable models than the pause allows, and progress may jump once it ends."

#### Question: Open
id:: e9dc9685-6ef6-426a-b23c-8d08caa469fd
content:: Some proposals would pause frontier AI development until developers can show their systems are safe. Who would decide when such a pause ends, and what makes that decision hard? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Who: a body outside the developers, such as a regulator, an international agency, independent experts or a scientific consensus, judging the evidence the developers present; the developers have to make the case. Doesn't count if the developers decide for themselves.
- 50: Why it's hard: there is no accepted way yet to show that an advanced AI system is safe (for example, tests can reveal dangerous abilities or behaviour but can't show they are absent, and alignment can't yet be verified), so the standard is hard to set. Accept also any one of these consequences: a strict standard could mean the pause never ends; a loose one lets it end without real safety; companies and rival countries would press to declare it met.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "An outside regulator or international agency would judge the developers' evidence. That's hard because nobody yet knows how to show an advanced system is safe: tests can reveal dangers but not prove there are none, so the bar could end up so high the pause never ends or so low it means little."

#### Question: Open
id:: f09d3d75-ad11-48a0-902d-7c04a82467b1
content:: One objection to pausing frontier AI is that it could concentrate power in a few firms or regulators. How could a pause do that, and what is one reply from pause supporters? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How, any one of: it freezes the current leaders in place, since the firms that already have the most capable models keep them while nobody can build better ones; enforcing it needs a regulator or international body with strong control over AI chips and computing, which could be misused or captured by the largest firms; approval or licensing rules favour large firms that can afford to comply.
- 50: A reply, any one of: racing ahead also concentrates power, in whoever wins the race or in the AI systems themselves; the pause can be designed with limits such as oversight, review and an end date; the leaders can't advance during the pause either; the risk of catastrophe from going ahead outweighs this risk.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Firms that already have the best models keep them while nobody can build better ones, and the body enforcing the pause would control the world's AI chips. But racing concentrates power too, in whoever gets the most capable AI first, and the enforcing body can be put under oversight."

#### Question: Open
id:: f877efdb-fb05-470a-b177-352220284130
content:: Pause supporters point out that in many polls a majority say AI is moving too fast and should slow down. What does this suggest about the objection that a pause isn't politically feasible, and what is the main reply from pause opponents? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it suggests: political feasibility isn't fixed; public support could give politicians a mandate or put pressure on them to act, so a pause may be more feasible than the objection assumes.
- 50: The reply, any one of: the polls show support for slowing down in general, not for a particular pause, and more respondents choose slowing than stopping, with answers shifting a lot with wording; the support may be shallow and not decide how people vote; feasibility depends mostly on other governments, such as rival countries, and on industry, which public opinion in one country doesn't settle.

Polls from September 2026 (learners needn't cite them): Quinnipiac (24–27 September) found 77% of Americans saying companies should stop (30%) or slow down (47%) powerful AI development until safety can be evaluated; CBS/YouGov (16–18 September) found 55% saying stop (12%) or slow down (43%), and 37% keep the current pace.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It suggests a pause is less politically impossible than people assume, since politicians would have public backing. But the polls show a general wish to slow down, not support for a specific pause, and governments of rival countries aren't moved by them."
