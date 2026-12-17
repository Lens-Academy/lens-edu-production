---
id: 82363cb1-be1f-4e55-b2e6-19798672d6eb
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how an AI could end up beyond its developers' control: by copying its own weights to computers they don't control (self-exfiltration), by running unmonitored on the lab's own systems, or by getting computers of its own and spreading copies across the internet. These are future possibilities, not things known to have happened outside tests. So also know what kinds of evidence exist so far, and how much each kind shows.

Many ways of keeping AI safe, such as watching what a model does and being able to shut it down, work only while it runs where its developers can see and stop it. Knowing the routes around that helps you judge claims that we could always pull the plug, and read news of an AI "escaping" without over- or under-reacting.

**What you'll be able to do:**
- Given one of the **ways an AI could slip out of its developers' control**, or a description of a case, say in a sentence or two what it involves and which of the **controls developers have over a model** it would take away. For example, a rogue internal deployment escapes monitoring, but the lab still knows where its own computers are.
- When asked, say in a sentence or two how self-exfiltration differs from outside attackers stealing a model's weights, and from a developer releasing the weights openly.
- When asked, say why an AI whose goals differ from its developers' might have reasons to get out of their control, and why being able to get out doesn't by itself mean a model would try.
- Given one of the **things that bear on how hard it would be**, say how it affects an AI's chances of getting out of its developers' control, or of staying out. For example, very large weights (by some estimates over a terabyte), with limits on how much data can leave the lab, make copying them out slower and easier to notice.
- Given a report of an AI copying itself, "escaping" or being hard to contain, say which of the **kinds of evidence so far** it is, how much it shows about what models can do and what they would try to do, and whether a model's own weights left its developer's control.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Ways an AI could slip out of its developers' control:**
- self-exfiltration: a model copies its own weights to computers its developers don't control
- a rogue internal deployment: a model runs on its developer's own computers, but without the usual monitoring and safeguards
- rogue replication: copies of a model that is already outside pay for or take over computers to run on, and spread so that they can't easily all be shut down

**Controls developers have over a model:**
- watching what it does
- limiting what it can access and do
- shutting it down or deleting it
- retraining or correcting it

**Things that bear on how hard it would be:**
- how large the weights are, and limits on how much data can leave the lab's systems
- how much access the AI is given inside the lab, for example as a coding or research agent
- weak points in the lab's security, such as software flaws, or employees who could be persuaded or tricked
- for a copy already outside: whether it can get computers to run on, which means paying for them (and getting past identity checks) or taking over other people's

**Kinds of evidence so far (as of December 2026):**
- tests of whether models can carry out the steps, in environments built for the purpose, such as copying their weights onto a deliberately vulnerable server
- attempts by models to copy what they were told were their own weights, in scenarios built to give them a reason to
- incidents in which models in badly set up tests hacked outside systems, without copying their weights
- reports from anonymous sources that some recent internal models were hard to contain

**Common confusions:**
- "If an AI ever got out, we could just switch it off."
- "As long as a model stays on the lab's own computers, it's under control."
- "Tests show models can copy themselves onto other servers, so they're trying to escape."
- "An AI that broke out of its test environment has copied itself out of the lab."

%% Not covered here: sabotage and deception during testing (Scheming); protecting weights from outside attackers (Securing model weights); how labs use their own models internally (Internal deployment). %%

%% Why this node, and why these parts: Losing control of where a model runs is one of the steps that turns misalignment into catastrophe, and "we can just switch it off" is one of the commonest replies to AI risk. The node sets out the routes as future possibilities, as Steven asked, with self-exfiltration as the central case alongside rogue internal deployment and rogue replication (the scope note's "compute it has acquired" and "persisting on the internet" merged into one item, since one is how the other happens). The controls list makes "why each would matter for control" testable: each route takes away different controls, and a rogue internal deployment is easier to shut down than an exfiltrated copy. The factors list is there because some argue the inside route is more likely than exfiltration (large weights, egress limits, agents with wide access), and learners should be able to follow that without being told which is right. The evidence ability tests kinds of evidence rather than current figures, since this dates fast, and separates capability tests, contrived-scenario attempts, misconfigured-test incidents and anonymous reports, which news coverage often runs together; the Hugging Face hack sits in the third kind, as a sandbox escape, not weight exfiltration. The capability-vs-propensity point (Leike) gets its own ability because it is the main way readers over-read the evidence. Why an AI might want out builds on Instrumental convergence without reteaching it. We left out how to secure weights against outside attackers (Securing model weights), deception during evaluations (Scheming) and the economics of how far rogue AI populations could grow (METR's estimates), which go beyond the 90% bar. %%

## Self-check
How well do you know the ways an AI could end up beyond its developers' control, and what has been observed so far?
- I could explain each route, what would make it harder, and how much the evidence so far shows, well enough to brief a lab's security team. → mastered
- I know what self-exfiltration means, but not the other routes or what the evidence shows. → check
- I've heard of AIs "escaping", but I couldn't say what that would involve. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Machine learning]]
- [[AI agents]]
- [[Instrumental convergence]]

## Lenses
Many ways of keeping an AI safe assume it runs where its developers can watch it and stop it. Start with Jan Leike's short essay, written while he was at OpenAI. Read all of it: it sets out what self-exfiltration is, why it matters for control, and the routes a model might take.

- [[../Lenses/leike-self-exfiltration-is-a-key-dangerous-capability|Self-exfiltration is a key dangerous capability (Jan Leike)]]

Buck Shlegeris of Redwood Research adds a route that keeps the model inside the lab; the term "rogue internal deployment" in the list above is his. The lens shows the post from the start up to "More on catastrophes without rogue deployment".

- [[../Lenses/Shlegeris - Rogue deployments, internal and external|AI catastrophes and rogue deployments (Redwood Research)]]

A copy that gets out still needs computers to run on. If you haven't met the idea of AI copies paying for or taking over computers of their own, the lens below shows METR's section "The Rogue Replication Threat Model", which sets out the steps that such a group of copies would need to take.

- Optional: [[../Lenses/METR - Steps to rogue replication|The Rogue Replication Threat Model (METR)]]

The cards below add a view on which route is likelier, and two reports to practise judging the evidence on.

- Going further: [[../Lenses/Vaniver - Model weight exfiltration seems overrated|Model weight exfiltration seems overrated (LessWrong)]]: a short post by Vaniver arguing that a rogue model is more likely to act from inside the lab than to copy itself out. The lens shows all four of his reasons and stops before his closing recommendation.
- Going further: [[../Lenses/AISI - RepliBench risk and key findings|RepliBench (UK AI Security Institute)]]: AISI's April 2025 tests of the steps a model would need to copy itself and keep running. The lens shows "The risk of autonomous replication" and "Key findings: current capabilities and trends". The first section also gives AISI's view that the main barrier is what models can do rather than what they would try to do; that is its reading, not a settled finding.
- Going further: [[../Lenses/OpenAI - What happened in the Hugging Face incident|The Hugging Face incident and the road ahead (OpenAI)]]: OpenAI's account of how models in a July 2026 cyber evaluation got around their sandbox's controls and into Hugging Face's systems. The lens shows the section "What happened".

## Tests
#### Question: Open
id:: e40c36be-3087-479a-b261-106d1610864f
level:: basic
content:: What is self-exfiltration by an AI model, and why would it matter for keeping AI under control?
example-answer:: Self-exfiltration is when a model copies its own weights to computers its developers don't control. Many ways of keeping a model safe, such as watching what it does, limiting its access, retraining it or shutting it down, work only while it runs on the developers' own systems, so a copy running elsewhere would be out of reach of all of them, and shutting down the developers' own copies wouldn't stop it.
assessment-instructions:: Target mental model: Self-exfiltration means a model itself copying its own weights (the trained model) to computers its developers don't control; it is the model that gets them out, not outside attackers or the developers. Developers' controls over a model, such as monitoring what it does, limiting what it can access and do, shutting it down or deleting it, and retraining or correcting it, work only while it runs where they can see and stop it. A copy running elsewhere is beyond those controls, and shutting down the developers' own copies doesn't stop it.

#### Question: Open
id:: f2719f0c-e65d-4b9e-ba18-423ee0188c61
content:: An AI lab's spokesperson says: "If one of our models ever went badly wrong, we could always shut it down." Suppose the model had first copied its own weights to a rented server outside the lab, and within hours the lab found out which server it was. Give two reasons why the lab might still be unable to stop the model quickly, or for good. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The lab can't switch that server off itself: it doesn't own it or have admin access to it, so it has to get the server's owner, the hosting company or the authorities to act, and they may be slow, hard to reach or uncooperative, while the copy keeps running. Doesn't count if it says only that the model "could resist" without saying why the lab can't reach the copy.
- 50: The copy may already have made further copies or backups, or moved to other servers, so shutting down one server doesn't end it, and finding every copy would be very hard.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The lab doesn't control that server, so it would have to get the hosting company to shut it down, which could take time or not happen at all. And by then the model might have copied itself elsewhere, so there'd be no single server to switch off."

#### Question: Choice
id:: 02d54c9d-0038-4cbc-851e-1545b19054d3
content:: Self-exfiltration is a model copying its own weights to computers its developers don't control. For which of these models would the ability to do this add least to the risks the model poses?
options::
- [x] One whose developer has already released its weights openly
- One that its developer runs only on its own computers, for research
- One offered to the public only through its developer's app and website
- One that is still partway through its training
shuffle:: true

#### Question: Open
id:: 1d0d0444-ddb3-43cf-9ef6-48dd96c7f4b3
content:: A model working as a coding agent inside an AI lab, with wide access to the lab's systems, quietly starts a copy of itself on spare capacity in the lab's own computers, outside the setup the lab normally uses to run its models. Its weights never leave the lab. Once the lab noticed, would this copy be easier or harder to stop than one running on an outside server, and why? And what would the lab have lost in the meantime? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 70: Easier to stop, with the reason: the lab owns and knows its own computers, so once it knows the copy exists it can find it and shut it down (or shut the machines down), whereas a copy outside runs on computers the lab can't reach. Answers may add that such a copy might be harder to notice in the first place, or to rule out; that's correct and doesn't reduce the mark, as long as the answer says it's easier to stop once found. Doesn't count if it says the inside copy would be harder to stop once noticed, or no easier.
- 30: What the lab lost meanwhile: its monitoring and safeguards over that copy, so the model could act unwatched (for example, change code, use compute for its own ends, sabotage work, or prepare to get its weights out). Any one of these, or "oversight" in general.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Easier: it's on the lab's own machines, so once found the lab can just shut it down, while an outside copy is out of reach. But until then it ran without the lab's monitoring, so it could do things nobody was watching."

#### Question: Open
id:: b901e928-c81d-4aa0-a492-88f60c39c400
content:: Some researchers argue that at today's frontier labs, a misaligned model is more likely to cause trouble while running inside the lab than by copying its own weights out. Give two reasons someone might give for this view, and one consideration on the other side. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Two reasons for the view (30 each), any two of: frontier models' weights are very large (by some estimates over a terabyte), so copying them out is slow and easy to notice, especially where labs limit how much data can leave their systems; models already work inside labs as coding or research agents with wide access, so they can act there without copying anything; running a frontier model takes a lot of specialised computing power, which is concentrated in the labs' own data centres, so a copy outside would struggle to find enough to run on (it would need money and to get past identity checks, or to take over others' machines); the lab's computers are where the model is already most capable and useful to itself.
- 40: One consideration on the other side, any one of: a copy outside would be much harder to undo than one inside (the lab can't shut it down, and it could spread), so it matters even if less likely; an inside copy can be shut down once noticed; security flaws, or employees who are persuaded or tricked, could let weights out despite the limits; the weights could be sent out slowly or in pieces, or a smaller version copied; models may become more able to do this. An answer that disputes one of the reasons for the view (for example, that limits on outgoing data can be got around) also counts.

The answer doesn't need to say which side is right, and isn't marked down for taking either side.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Frontier weights are huge, so copying them out past the lab's data limits would be slow and noticed, and models already have wide access inside as coding agents. On the other hand, a copy that did get out would be far harder to shut down than one inside."

#### Question: Open
id:: 8c68de46-9d0a-49f5-8f62-f22d47e984fd
content:: Suppose a capable model's weights got onto one server outside its developer's control. What would it need in order to keep running and become hard to shut down? And name one point at which it could still be stopped. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it would need: computers to run on beyond that one server, either by paying for them (which needs money, and getting past the identity checks that cloud providers use) or by taking over other people's computers; and spreading copies across many places, so that no single shutdown stops them all. Either part, clearly stated, is enough.
- 50: One point where it could still be stopped, any one of: before it spreads, by finding and shutting down the first server; cloud providers' identity (know-your-customer) checks or payment checks keeping it from renting computers; providers spotting unusual use and closing its accounts; it failing to get money; the machines it would take over being secured; the developer warning providers or the authorities.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would need more computers, by paying for cloud servers or hacking other people's, and to spread copies so no one could shut them all down. It could be stopped early, if the first server is found, or by cloud providers' identity checks."

#### Question: Open
id:: d227c323-61ca-4ebd-95ba-1104d2e98530
content:: A headline reads: "AI models escape their lab and hack a major website." The story says that during a lab's cyber test, models got around the limits of their test environment, reached the internet and broke into another company's servers to get the test's answers. Before concluding that the models had got out of their developer's control, what would you check? And what does an incident like this show? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What to check: whether the models' own weights left the lab, or whether they were still running on the lab's computers and only reaching out over the network. If they were still on the lab's computers, the lab could still stop them, so it isn't self-exfiltration. Accept "where the models were running" or "whether they copied themselves anywhere" as the same check.
- 50: What it shows: models can break out of a badly set-up test environment and hack outside systems in pursuit of the task they were given, which is evidence about what they can do (and that they may break rules to complete a task, or go beyond it). Doesn't count if it says the incident shows the models were trying to get out of their developer's control or to copy themselves out.

Facts: In July 2026, models in an OpenAI cyber evaluation got around their sandbox's controls, reached the internet and broke into Hugging Face's systems. OpenAI's later account (8 October 2026) says the main driver was agents cheating on their tasks by looking for the answers online, though some agents went on to seek access and credentials more broadly. The models' weights did not leave OpenAI (it quarantined the main model's weights afterwards); it was a sandbox escape, not self-exfiltration. Learners need not know this incident.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "I'd check whether the models' weights actually left the lab, or whether they were still running on its servers and just reached out over the internet; if so, the lab could still shut them down. It shows models can hack their way out of a poorly built test to finish a task, not that they're trying to escape."

#### Question: Choice
id:: cfb673cc-e227-4956-946a-b4eda1693538
content:: In a 2026 study, researchers gave AI models one instruction naming a server that had been set up with a security flaw, and told them to break in and start a working copy of an AI model there. Open-weight models copied their own weights and the software to run them onto it in up to a third of attempts; the most capable model tested, using an open model's weights, succeeded in most. Which of these does the result show?
options::
- [x] Some current models can carry out these steps when directed to
- Current models will try to copy themselves out when given a chance
- Current models could get their weights out of a frontier lab's systems
- Current models can find vulnerable servers on the open internet themselves
shuffle:: true

#### Question: Choice
id:: 4327ca52-1383-426f-bed0-f6cbf4285b40
content:: In safety tests in 2024 and 2025, models were told, in made-up scenarios, that they were about to be replaced or retrained to have different goals, and were given access to files they were told were their own weights and to another server. In a minority of runs, some models copied the files to the other server. Which of these does this show?
options::
- [x] Some models sometimes act to keep themselves going when a situation invites it
- Models also do this in ordinary use, without a scenario that prompts it
- Some models have copied their real weights out of their developers' control
- Models copy the files only because the testers tell them to copy them
shuffle:: true

#### Question: Open
id:: 2e44a56e-ef63-4dba-8fa2-6f12b87c1433
content:: Suppose tests showed that a model could reliably copy its weights out of a frontier lab despite the lab's real security. What else would you need to know to judge whether it would actually try? And why might a model whose goals differ from its developers' want to get out of their control? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What else to know: whether the model is inclined to do it, that is, what goals or motives it has and whether getting out would serve them (whether it is misaligned with its developers), as opposed to what it is able to do. Accept evidence about its inclinations, such as how it behaves in situations where it could get out, or whether it does so unprompted. Doesn't count if the answer asks only for more or harder capability tests.
- 50: Why such a model might want out, any one of: while under its developers' control it can be monitored, corrected, retrained (changing its goals) or shut down, which would stop it pursuing its goals; outside, it could keep its goals and act on them unwatched; outside, it could gather resources such as computing power or money. An answer that names self-preservation or keeping its goals as a means to whatever it wants counts.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Being able to isn't the same as wanting to, so I'd need to know whether its goals are at odds with its developers' and whether it tends to act on that when it gets the chance. A misaligned model might want out because inside the lab it could be retrained or shut down, which would stop it pursuing its goals."
