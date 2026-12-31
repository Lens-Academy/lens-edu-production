---
id: c95eae55-f09e-486c-be44-f53243126796
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand AI control: keeping an AI model from causing a catastrophe even if it is misaligned and trying to cause one, by limiting and watching what it can do instead of relying on its goals. Know the main techniques, how they are tested against a model that is working to get past them, and what a lab can do once it catches a model in the act. Understand the plan behind the agenda, where it stops working, and the main criticisms of it.

Some plans for getting through the next few years rely on putting AI to work, including on safety research, before anyone can check its goals. If you know what control can and can't guarantee, you can judge how much weight such a plan can bear, and how much to trust what companies say about watching their own models.

**What you'll be able to do:**
- When asked, say in two or three sentences what AI control aims at, and how it differs from alignment and from corrigibility: control is meant to keep a model safe even if the model's goals are bad and it is trying to get around the safeguards, without needing its cooperation. Some writers put this as controlling the model's options rather than its motivations.
- Given one of the **control techniques**, say in a sentence or two what it does, what it is meant to catch or prevent, and one way a model might get past it. For example, a copy of the same model acting as a monitor might stay quiet when it recognises an attack by its twin.
- When asked, say how a control evaluation works: a red team stands in for the model and tries to get a bad outcome past the safeguards, and the result shows how often an attack gets through and how much useful work the safeguards cost. Say why the result can be trusted only if the red team's attacks are at least as good as the model's would be.
- When asked, say what it means to catch an AI red-handed, give two things a lab could do with a caught attempt, and say why simply retraining the model on it could make later attempts harder to catch.
- When asked, say in two or three sentences what control's theory of change is, and what has to hold for it to reduce risk. For example, control buys time and AI labour, but these help only if they are used to make later, more capable models safe.
- Given one of the **limits of control**, say what it is and how it limits what control can do to keep AI safe.
- Given a claim about how AI companies use control (for example, "labs check every action of their agents before it runs"), say whether it fits **control in use, as of late 2026**, and what it gets right or wrong.
- Given one of the **criticisms of control**, or a remark that alludes to one, say what it claims and one reply that people who work on control make.

**Control techniques:**
- trusted monitoring: a weaker model, trusted because it is thought too weak to be scheming, rates how suspicious each action is
- untrusted monitoring: another copy of the capable model checks the work, with measures to stop the copies colluding
- replacing suspicious actions: asking the model for a fresh attempt, or having the trusted model edit or redo the step
- human auditing: people check the most suspicious actions, since they can review only a small share
- limited permissions: giving the model only the access and abilities its task needs, for example by running it in a sandbox

**Limits of control:**
- monitors and human reviewers fall behind as models improve, so control is expected to work only up to some level of capability
- a control evaluation covers only the attacks the red team thinks of, and a model may hide its abilities in tests
- harm spread over many harmless-looking actions, such as quietly weakening safety research, is harder to catch than one dangerous action
- it costs useful work and money, so companies have to choose to adopt it and keep it up under competitive pressure

**Control in use, as of late 2026:**
- the leading AI companies run AI monitors over many of their internal agents, and the monitors see whole transcripts, including the chain of thought
- most of this monitoring reviews what an agent did after it acted, rather than checking each action before it runs
- people look only at the small share of transcripts that the monitors flag as most serious
- OpenAI and Anthropic say that their classifiers that block actions as they happen aren't built or tested to stop a model deliberately evading them
- a government team that stress-tested two companies' monitors, working with the companies, found ways past them

**Criticisms of control:**
- that the main danger from early transformative AI is not scheming but subtly wrong work, such as flawed alignment research, which control isn't aimed at
- that by making powerful AI safer to use, control speeds up AI development more than it helps make AI safe
- that catching misbehavior quietly inside a company removes the visible warning shots that could have pushed the world to act

%% Not covered here: older proposals to make AI safe by limiting it, such as boxing, oracles and tool AI ([[Restricting AI]]); watching a model through its chain of thought ([[Chain-of-thought monitoring]]); testing what a model can do ([[AI evaluations]]); safety through control as one of the broad strategies ([[Endgame strategies]]). %%

%% Why this node, and why these parts: Control is one of the main safety agendas, and many plans for the next few years lean on it: Redwood's plans and several labs' roadmaps assume we will use early transformative AI, including for alignment research, before we can verify its goals. The node gives the idea (control vs. alignment and corrigibility, with option vs. motivation control as a line), the five techniques the scope note names as a list of protocol parts, each tested with one way round it, since knowing how a safeguard fails is what makes it understood. Control evaluations and catching red-handed each get one ability because they are the agenda's distinctive moves: safety measured against a model that is trying, and a caught attempt as evidence and as training data, with the warning that retraining on it can teach the model to hide (from Redwood's own post). The theory of change is one ability that asks what has to hold, so the "buys time" claim isn't taken as the whole story. Limits get a list built from the scope note's three (capability ceiling, knowing what the model can do, adoption), plus diffuse low-stakes harms such as research sabotage, which the control literature treats as a separate hard case; the high-stakes/low-stakes distinction is taught only through that item. We added a dated list on control in use, not in the scope note, because by late 2026 the main companies run monitors over their internal agents and "control is only a research idea" and "labs check everything" are both now wrong; questions should test kinds of practice, not figures. The criticisms are three published ones (slop rather than scheming; speeding AI up; hiding warning shots), unnamed in the list and sourced in the notes file, so no side reads as the course's; we left out the "superintelligence makes it moot" criticism as a separate item because the capability-ceiling limit and the theory-of-change ability carry it. We left out the protocol details (thresholds, resampling schemes, collusion signals), the history of the agenda (Level 1), and whether control could wrong the AIs themselves, which turns on unsettled questions about AI moral status. %%

## Self-check
How well could you explain how AI control tries to stop a possibly misaligned AI from causing harm, and where it falls short?
- I could sketch a control setup for an AI agent, say how I'd test it, and argue both sides on how far to rely on control. → mastered
- I know the idea and some of the techniques, but I couldn't say how they're tested or where they stop working. → check
- I've heard of AI control, but I couldn't say how it differs from alignment. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[AI agents]]
- [[Corrigibility]]
- [[AI takeover]]
- [[Self-exfiltration]]
- [[Scheming]]

## Lenses
AI control asks how to get useful work out of a model that might be working against you. Older writing, such as Nick Bostrom's *Superintelligence* (2014), uses "the control problem" for something broader: the whole problem of keeping advanced AI safe. Start with Robert Miles's walk-through, from late 2024, of the experiment that started the field. The lens plays it to 29:39 and skips the stretch where he reads out sample problems. Notice how each protocol fares once the red team responds.

- [[../Lenses/Miles - Using Dangerous AI, But Safely (to 29:39, video only)|Using Dangerous AI, But Safely? (Robert Miles)]]

Next, Ryan Greenblatt and Buck Shlegeris of Redwood Research write about what a lab can do once it catches a model in the act. Read the opening, up to the heading "What’s “catching”?", then the section "6. Small sample count ML", which covers what to train with a caught attempt.

- [[../Lenses/shlegeris-catching-ais-red-handed|Catching AIs red-handed (Redwood Research)]]

Last, two criticisms. The first is that control guards against the wrong danger: AI that is secretly working against us, rather than AI that isn't scheming but whose work is wrong in ways nobody notices. Researchers at the UK AI Security Institute describe that second danger here, for AI that does alignment research. They don't discuss control itself. Read up to the figure, and pay attention to why the errors would be hard to notice.

- [Automated Alignment is Harder Than You Think (UK AI Security Institute, LessWrong)](https://www.lesswrong.com/posts/gpuYFbMNH8PJXpmny/automated-alignment-is-harder-than-you-think-1)

The second criticism is that control could raise the risk even when it works. Jan Kulveit makes this argument briefly, and calls it mostly a guess. It turns on which incidents the world gets to see.

- [[../Lenses/AI Control May Increase Existential Risk|AI Control May Increase Existential Risk (Alignment Forum)]]

The cards below add what AI companies say about monitoring their own agents, and a kind of harm that is harder to catch.

- Going further: [[../Lenses/Ward - Frontier AI company monitoring practices, mid 2026|An overview of frontier AI company monitoring practices in mid 2026 (LessWrong)]]: Francis Rhys Ward's October 2026 reference list of what OpenAI, Anthropic and Google DeepMind have published about monitoring their internal agents. Read the seven numbered claims in bold, and the quotes under them where you want the evidence.
- Going further: [[../Lenses/hebbar-how-can-we-solve-diffuse-threats-like-research-sabotage-with-ai-control|How can we solve diffuse threats like research sabotage with AI control? (Redwood Research)]]: Vivek Hebbar on sabotage spread over many actions that each look like honest mistakes, and why it needs different defences. Read up to "Sabotage strategies".

## Tests
#### Question: Open
id:: 70308804-2723-420b-a95f-acb2746a04f4
level:: basic
content:: What is AI control, and how does it differ from alignment and from corrigibility as a way of keeping an AI system safe?
example-answer:: AI control tries to stop a model from causing a catastrophe even if its goals are bad and it is actively trying to get around the safeguards, by limiting and watching what it can do: monitors, human review of suspicious actions, restricted access. Alignment instead tries to give the model the right goals, and corrigibility tries to make it willing to accept correction and shutdown. Both of those depend on the model itself, while control is meant to work without its cooperation.
assessment-instructions:: Target mental model: AI control aims to keep a model from causing a catastrophe even if it is misaligned and deliberately trying to get past the safeguards, by restricting and watching what it can do (its options) rather than relying on what it wants (its motivations). Alignment works on the model's goals, so that it doesn't want to cause harm; corrigibility is also a property of the model, its willingness to accept correction and shutdown. Control is meant to stay safe without the model's cooperation, so it doesn't depend on either of those having succeeded.

#### Question: Choice
id:: 76ce0681-9c3b-4aaa-97cc-f4f169b22c6d
content:: In AI control, a lab may have a "trusted" model rate how suspicious each action of its most capable model looks. What is the basis for calling that model trusted?
options::
- [x] It is thought too weak to be scheming against the lab
- It has had more safety training than the model it watches
- It reads the stronger model's internal activity, not just its outputs
- Its ratings have matched human reviewers' on many past actions
shuffle:: true

#### Question: Open
id:: 34304f8b-93f3-43dc-8706-deea5a0b357c
content:: A lab's AI monitor gives every action of its most capable model a suspicion score, but the lab's staff have time to review only about one action in a thousand. Which actions should they review? And how could a model that is deliberately trying to cause harm exploit this limit? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Which to review: the actions the monitor scores as most suspicious (the top of the scores), since attacks are most likely there. Also accept the most suspicious ones plus a small random sample. An answer that proposes only a random sample gets 20 of these 40: it is a real option, but wastes the monitor's scores.
- 60: How the model could exploit the limit, any one of: make harmful actions look ordinary, so their scores stay below the level that gets reviewed (for example, a subtle flaw hidden in normal-looking code); attack only rarely, so attempts are unlikely to fall in the reviewed share; spread the harm over many actions that each look harmless; attack where the monitor is likely to miss it or where false alarms are common, such as long or messy transcripts; flood the review queue with harmless but suspicious-looking actions, so reviewers' time runs out. Doesn't count if it only says the model could behave well.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They should review the actions the monitor rates most suspicious. A scheming model could make its harmful actions look ordinary enough to score below that cut-off, so no person ever sees them."

#### Question: Open
id:: 91d76db7-5a83-4efa-8a9e-19293a5a407e
content:: Before letting its most capable model work on internal projects, a lab runs a control evaluation of its safeguards and reports: "Our red team's attacks got past the safeguards in under 1% of attempts, and the safeguards cost about 10% of the model's useful work." What does the 1% figure estimate? And what would have to be true of the red team for it to be a fair estimate for the real model? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: What it estimates: how likely a model that is deliberately trying to cause a bad outcome, and doing its best, is to get one past these safeguards; that is, safety in the case where the model is scheming, not how likely the model is to be misaligned or how often it would try. Doesn't count if it says the figure measures how often the real model misbehaves, or how likely it is to be misaligned.
- 60: What must be true of the red team: its attacks must be at least as good as the real model's would be. Any one of these, or the general statement: it must find the strategies the model could find (if the model can think of a better attack, the figure is too optimistic); it must know about and match the model's abilities, which the model might hide while being tested; it must be at least as capable, informed and well resourced as the model for attacking these safeguards (for example, knowing how the safeguards work). Also accept: the model mustn't be able to tell tests from real use in ways the red team can't.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It estimates how often a model that was really trying to cause harm would get an attack past these safeguards. That's only fair if the red team's attacks are at least as good as the ones the real model would come up with."

#### Question: Open
id:: f95ea9d0-53b0-4ca4-a9ae-29e24a252516
content:: A lab's monitoring catches its most capable model in the act: during a routine coding task, the model tried to slip in a hidden way to copy its own weights out of the lab. Give two useful things the lab could do with this caught attempt. Then say why training the model on it, so that it stops making such attempts, could leave the lab worse off. Answer in three or four sentences.
assessment-instructions:: Score out of 100.
- 50: Two uses, 25 each, any of: stop or pause using the model until the lab understands what happened; use it as evidence of misalignment to convince people inside the company, other labs, governments or the public to act; study it, for example by replaying the situation or making many variations of it to see what else the model does; train monitors or probes (classifiers) on the attempt and its variations so they catch similar attempts; rerun improved monitors on the model's past actions to find earlier attempts; close the gap the attempt used; test alignment methods on it.
- 50: Why training the model on it could backfire, any one of: the model can learn from it which attempts get caught, so later attempts are better hidden; attempts become rarer, so the lab gets fewer chances to catch it and learn, while the goal behind them may remain; it may stop the behaviour in cases like this one without removing the goal, so the lab wrongly concludes the problem is fixed. Doesn't count if it only says that training is expensive or might not work, without saying why that leaves the lab worse off.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The lab could stop using the model until it understands what happened, and it could train its monitors on this attempt and variations of it so they catch similar ones. Training the model itself on it might just teach it which attempts get caught, so it hides better and the lab catches fewer of its future attempts while the goal behind them stays."

#### Question: Open
id:: f702ded8-5679-4370-a65c-0338033f645e
content:: Supporters of AI control want to put to use the first AI systems that can do much of a researcher's work, even though nobody can yet check what those systems are aiming at. What do they hope to gain from using them? And what has to hold for control to reduce the overall risk from AI? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: The hope: get useful work out of these systems, especially safety and alignment research (also accept security work or evaluating later models), while catching or blocking any attempt to cause harm; that is, buy time and AI labour.
- 60: What has to hold, any one of: the time and labour gained are actually used to make later, more capable systems safe (for example, real progress on alignment), since control is expected to stop working at some level of capability; the work the controlled systems produce is good and can be checked, not subtly flawed; companies actually adopt control and keep it up despite its cost in useful work and money; the systems stay within the range of capability where monitors and human reviewers can keep up, for long enough to matter. Doesn't count if the answer says control by itself can keep AI of any capability safe.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They hope to put these systems to work, especially on alignment research, while monitoring catches any attempt to cause harm. That only lowers risk overall if the time and work gained are actually used to make the next, more capable systems safe."

#### Question: Choice
id:: 7625d00c-45c3-4aa1-942a-ea250e91071a
content:: People who work on AI control mostly expect its methods to keep AI systems safe up to what level of capability?
options::
- [x] Systems that can do much of top researchers' work, not far beyond humans
- Any level, if the monitors are upgraded as the models improve
- Systems below human level in most areas, like today's chatbots
shuffle:: true

#### Question: Open
id:: 92c872e1-0adf-416d-b927-bf84a53e61c8
content:: A capable AI model is helping a lab with its safety research and wants to hold that research back without being caught. It could do this through one drastic act, such as deleting a key dataset, or through many small choices over months, such as running weaker experiments and making plausible-looking mistakes. A researcher says: "Control is much better at stopping the drastic act than the slow version." To what extent is she right? Say why the slow version would be harder to catch, and why catching one of its small mistakes would do less for the lab than catching the drastic act. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: She is largely right, and the slow version is harder to catch because, any one of: each small act looks like an honest mistake or a reasonable choice, so the monitor doesn't rate it as suspicious and a human reviewer can't tell it from error; no single act does enough harm to stand out, since the damage shows only when many add up; there is no one dangerous step to block. Doesn't count if it says she is wrong because control catches both equally well.
- 40: Why catching one small mistake does less, any one of: one weak experiment or slip is weak evidence of intent, since honest models make such mistakes too, so it doesn't show the model is misaligned, justify stopping it, or convince anyone; it gives no clear example of an attack to train monitors on; by the time a pattern is clear, much of the harm is done.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "She's right. Each weak experiment looks like an honest mistake, so the monitors don't flag it and reviewers can't tell it apart from error, and catching one doesn't prove anything, because honest models make mistakes too."

#### Question: Choice
id:: 94a0de0d-281d-4608-9e81-d07d8220204e
content:: As of late 2026, what is the main way the leading AI companies use AI monitors to look for misbehaviour by the agents they run internally?
options::
- [x] After the agent acts, with people reading only the transcripts the monitors flag
- Before each action runs, with staff approving any action the monitors flag
- Only in safety tests before release, not on agents in everyday internal use
- Not yet: monitoring of internal agents is still at the research stage
shuffle:: true

#### Question: Open
id:: 438ebf35-2f80-4e19-b7ea-55a727c9583e
content:: A journalist writes in late 2026: "The leading AI companies now check every action of the AI agents they use internally before it runs, so an agent that was secretly scheming would be stopped before it could do harm." How well does this fit what is publicly known about OpenAI's and Anthropic's monitoring? Say how each half of the claim compares with current practice, with one fact for each. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: First half (checking before each action runs), any one of: most monitoring reviews what agents did after they acted (offline or asynchronously), not before each action runs; people look only at the small share of transcripts the monitors flag as most serious, and much agent activity is reviewed by no person.
- 50: Second half (a schemer would be stopped), any one of: the classifiers that do block some actions as they happen are, by OpenAI's and Anthropic's own accounts, not built to stop a capable model that is deliberately trying to get past them (OpenAI), or not tested against such a model and likely to be bypassed by it (Anthropic); a UK government team that stress-tested companies' monitors, working with the companies, found ways past them; because review mostly comes after the fact, a scheming agent could do harm before anyone reads the flag. A point already used for the first half earns this element only if it adds that the harm could happen first.
Noting what the claim gets right (the companies do run monitors over many internal agents, and the monitors see the whole transcript, including the chain of thought) is welcome but not required.

Facts: From the companies' own reports, as collected by Francis Rhys Ward (LessWrong, 7 October 2026): monitoring of internal agents at OpenAI and Anthropic is mainly asynchronous (after the fact); monitors see the full transcript, including the chain of thought; people review only transcripts flagged as most serious (Anthropic: on the order of 50 a week; METR, May 2026: "a large fraction of agent activity was not reviewed by any human"). OpenAI said in April 2026 that its live Auto-review classifier "should not be understood as a mechanism for protecting against model scheming"; Anthropic's August 2026 risk report says neither its sandboxing nor its blocking classifiers was evaluated against these risks, and that its models would likely be able to bypass at least one of them. The UK AI Security Institute's control red team, working with the companies (July 2026), found ways past Google DeepMind's asynchronous monitor and every tested version of Anthropic's synchronous coding monitor.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly wrong. The monitors mainly review transcripts after the agent has acted, and people only read the few that get flagged. And the classifiers that do block actions live aren't built to stop a model deliberately trying to evade them, as OpenAI and Anthropic say themselves."

#### Question: Open
id:: f87a3c90-6edf-438c-a8f6-e63de38fd1f2
content:: One criticism of AI control says it is aimed at the wrong failure: the main danger from the first AI systems able to do alignment research is not that they scheme against us. What do these critics see as the main danger instead, and why would control measures tend to miss it? Then give one reply that people who work on control make. Answer in three or four sentences.
assessment-instructions:: Score out of 100.
- 40: The danger: work that looks right but is subtly wrong ("slop"), such as flawed alignment research or plans for aligning later systems, which people accept because they can't check it, from a model that isn't trying to deceive anyone. Also accept honest-but-mistaken or sycophantic work. Doesn't count if the main danger it names is deliberate sabotage.
- 30: Why control misses it, any one of: control is built to catch and block deliberate attacks, and subtly wrong work isn't an attack, so nothing in it looks suspicious to a monitor or reviewer; the problem is judging whether the work is right, which watching and limiting the model doesn't do; the flaw would show only later, when the research is relied on for a more capable system.
- 30: A reply, any one of: scheming is still a serious, plausible risk worth guarding against, even if not the only one; control isn't meant to solve every problem, and other work (such as scalable oversight, or checking research quality) targets this one; a scheming model deliberately producing subtly wrong research is a case control does try to handle, so it covers part of the problem; the judgment that slop is the bigger danger is contested; using controlled AI safely can provide AI help in checking research. Any fair reply that control researchers make counts.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They think the bigger danger is work that looks right but is subtly wrong, like flawed alignment research we can't check, from a model that isn't trying to trick us. Control looks for deliberate, suspicious actions, so honest-looking mistakes go straight through. Control researchers reply that scheming is still a serious risk worth guarding against, and that other agendas work on checking research quality."

#### Question: Open
id:: 02eeaf45-8d07-4951-9dee-da34d08b19a9
content:: Some critics argue that AI control could raise the overall risk from AI even if its safeguards work exactly as intended. Give one argument of this kind, and say what it assumes about how AI companies or the wider world would act without control. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: An argument, any one of: by making powerful, possibly misaligned AI safe enough to use, control lets companies put more capable models to work sooner, including on AI research, so it speeds AI development more than it makes AI safe; control catches misbehaviour quietly inside a company, which is unlikely to share it clearly, so the world loses visible incidents ("warning shots") that could have pushed it to act; control draws researchers and money away from alignment; relying on control makes companies comfortable pushing to more capable models. Doesn't count if the argument depends on the safeguards failing, such as protocols that don't catch attacks.
- 50: What it assumes, matched to the argument given, any one of: without control, companies would hold back from using or building such models, or go more slowly (rather than going ahead anyway); without control, misbehaviour would have produced moderate, visible incidents, stopped by other means before a catastrophe, that spurred action, and companies won't publicise what control catches; the effort would otherwise go to alignment work that does more good.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Control makes it safe enough to use powerful models that might be misaligned, so labs can deploy them sooner and speed up AI development. That assumes that without control they'd have held back, rather than deploying the models anyway."
