---
id: 7d9d8660-14c9-470c-94e8-43c7a910f834
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why AI developers try to keep their models' weights from being stolen, and which attackers their security can stop. Whoever steals the weights has the model itself, without its developer's safeguards. Security is often described in levels, each meant to stop a more capable kind of attacker, from amateur hackers up to the most capable states. As of December 2026, no frontier developer says it can stop the strongest of these attackers.

Many plans for reducing AI risk quietly assume that a developer decides who runs its most capable model. If you know how weights could be stolen, and how hard theft is to prevent, you can judge which plans would hold up against a determined state. You can also see why some people rank weight security among the most urgent problems in AI safety.

**What you'll be able to do:**
- Given one of the **things a theft would undercut**, say in a sentence or two how stolen weights would undercut it.
- Given a description of an attacker, say which of the **kinds of attacker** it is closest to, and why stopping it takes more than stopping the less capable kinds. (RAND's widely used five security levels, SL1 to SL5, are each meant to stop one of these five kinds.)
- Given one of the **routes to the weights**, or a description of an attempt to steal them, say which route it uses and name one kind of measure that would make that route harder.
- When asked, say roughly which of the **kinds of attacker** frontier developers could stop as of December 2026 and which they couldn't. Say what the evidence for this is: developers' own statements and reported outside reviews.
- When asked, give two reasons why protecting weights against the most capable states is much harder than protecting them against criminals.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Things a theft would undercut:**
- the developer's control over who uses the model and how: its safeguards against misuse, and its ability to withdraw or fix the model
- a leading company's or country's head start, which some plans count on to buy time for safety work
- export controls on AI chips, which aim to slow rivals' training
- agreements to slow or pace development, and checks on them that work by tracking chips

**Kinds of attacker, from least to most capable:**
- amateur hackers and untargeted attacks
- individual professional hackers and small groups
- well-resourced criminal groups and terrorist organizations
- routine operations by state-backed hacking groups and intelligence agencies
- top-priority operations by the most capable states

**Routes to the weights:**
- hacking the developer's systems, for example through software flaws or phishing
- compromising a supplier the developer relies on, such as a software package, a cloud provider or a hardware maker
- insiders: staff or contractors with access, acting alone or recruited, pressured or tricked by others
- physical access to the data centers or hardware where the weights are stored or run
- the model itself copying its weights out

**Common confusions:**
- "The model hasn't been released, so only its developer can use it."
- "If the weights are well protected, rivals can't catch up."
- "A large tech company's security will stop any attacker, state hackers included."

%% Not covered here: a model copying itself out in detail ([[Self-exfiltration]]); releasing weights on purpose ([[Open vs. closed weights]]); the safeguards a stolen copy leaves behind ([[Preventing misuse]]); AI's own hacking abilities ([[AI and cybersecurity]]). %%

%% Why this node, and why these parts: We're including this node because a large share of AI safety and policy plans quietly assume the developer keeps sole control of its model, and theft breaks that assumption in one step; Anthropic's December 2026 risk update made security the main reason it could no longer call the risk from automated AI R&D low. Machine learning (Module 2) already teaches that whoever holds the weights holds the model, and Preventing misuse and Defense in depth already ask which safeguards survive a theft, so the first list stays at the level of plans and policies (misuse control, a lead, export controls, pacing agreements), which is what the scope note names and what makes the topic strategic rather than an IT matter. The attacker list follows RAND's five security levels, because "SL3", "SL4" and "SL5" are now how labs, frameworks and the press talk about this, and the idea of levels defined by the attacker is the scope note's core; insiders are moved from RAND's third level to the routes list, so each list holds one kind of thing. The routes list gives insiders and the model itself their line each, as the scope note asks, alongside the main routes RAND names; measures appear only as "one kind of measure" in an ability, since the scope note doesn't ask for a list of them and they would make the node a security checklist. The current-state ability tests which kinds of attacker labs can stop, not the precise level, because the evidence is a developer's statement plus a press report from anonymous sources and will move. The "harder against states" ability leaves the reasons to readings (many routes, insiders and suppliers, research needing broad access, cost and speed, the need for government help). The confusions are mistakes people on all sides would accept; the second covers the main limit of weight security (rivals can still catch up through distillation, ideas spreading and their own training) without a separate list. We left out the debate over government involvement in lab security (nationalization, "lock down the labs" arguments tied to racing China), which is contested and leans on US–China AI competition (Module 5); rules that require weight security (SB 53, the 2023 White House commitments), which a line in the readings can cover; and technical measures such as confidential computing. %%

## Self-check
How well could you explain why AI model weights need protecting from theft, and how well developers can protect them?
- I could brief a policymaker on which attackers developers can and can't stop today, and on what a theft would mean for plans to govern AI. → mastered
- I know why stolen weights matter, but couldn't say how weights get stolen or which attackers developers can stop. → check
- I know weights can be stolen, but not much about why it matters or how it's prevented. → prime
- I hadn't thought about it before. → learn

## Requires

## Helpful first
- [[Machine learning]]
- [[Open vs. closed weights]]
- [[Self-exfiltration]]
- [[Compute governance]]

## Lenses
Labs, frameworks and the press now talk about weight security in RAND's terms. This brief (November 2024) is the short version of the RAND report that set those terms. The lens shows the brief up to "How Can *Securing AI Model Weights* Be Used by Stakeholders?". Read it for how weights get stolen, which attacker each security level is meant to stop, and what it takes to move up a level. Its table of five attack vectors is a sample, not the same as the routes above, and RAND puts insiders in with criminal groups.

- [[../Lenses/Nevo et al - Securing AI model weights brief (attack vectors, security levels, measures)|A Playbook for Securing AI Model Weights (RAND)]]

Anthropic's December 2026 risk update gives one developer's own account of where developers stand today. The lens shows the update from "Automated R&D" to the end. Read it for what Anthropic says about security across the industry, and what Anthropic is changing in its own work as a result.

- [[../Lenses/Anthropic - December 2026 risk update (automated R&D and risk mitigations)|Updating the alignment and AI R&D risk assessments (Anthropic)]]

The cards give two views of a country's lead in AI. The first argues that keeping the lead depends on keeping labs secure; the second doubts that any lead lasts, whatever the labs' security.

- Going further: [[../Lenses/Aschenbrenner - Lock Down the Labs (state actors, threat model, supersecurity)|IIIb. Lock Down the Labs: Security for AGI (Leopold Aschenbrenner)]]: the best-known case for treating lab security as urgent, written in 2024 with China in mind; it also argues for government help, a question Module 5 takes up. Its example of an engineer stealing "key AI code from Google" concerned chip and supercomputing secrets, not model weights. The lens shows "Underrate state actors at your peril" through "What 'supersecurity' will require".
- Going further: [[../Lenses/arbel-the-ai-race-isnt-real|The AI Race Isn't Real (Arbel and Tokson, Lawfare)]]: two legal scholars on why they doubt an AI lead lasts, with espionage as one of several ways a lead leaks away. Read "The Descriptive Failure of the AI Arms Race Concept" (May 2026).

## Tests

#### Question: Open
id:: d1aafc9a-6a6b-4107-8295-8da1ef5fddfd
level:: basic
content:: Why does it matter if an AI developer's model weights are stolen? And when security for weights is described in levels, what is each level defined by?
example-answer:: Whoever has the weights has the model itself: they can run it without the developer's safeguards, and the developer can no longer control, fix or withdraw that copy, so its abilities pass to rivals or criminals. The security levels (RAND's SL1 to SL5) are each defined by the kind of attacker they are meant to stop, from amateur hackers up to top-priority operations by the most capable states.
assessment-instructions:: Target mental model: Stolen weights are the model itself, so the thief can run and modify it outside the developer's control, without its safeguards, and the developer can't withdraw or fix that copy; this hands the model's abilities to rivals or criminals and undercuts plans that assume the developer decides who uses its most capable model, such as keeping a lead or controlling misuse. Security levels are defined by the attacker they are meant to stop, rising from amateur and untargeted attacks through professional hackers, criminal groups and routine state operations up to top-priority operations by the most capable states. An answer that names the levels differently but makes clear each is defined by a more capable kind of attacker has it.

#### Question: Open
id:: c2fcaf60-15a3-41c8-b3a4-370bbcaf1f59
content:: Some plans for reducing AI risk count on the leading AI developer staying a year or so ahead of its rivals, so that it can spend that time on safety work before anyone else reaches the same level. Suppose a rival state stole the weights of the leader's newest model. How would that affect the plan? And how might it change what the leader does next? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The rival gets the leader's newest model at once, without the training run, compute or time it would otherwise need, so the head start the plan relied on largely disappears (and the rival could build on the model to go further). Accept "the lead is gone overnight" or "the rival is level immediately". Doesn't count if it says the rival would still need to train the model or rebuild it before using it.
- 50: How the leader might respond, any one of: it loses the time the plan meant to spend on safety and comes under pressure to push ahead faster rather than slow down (racing); its government may push it to speed up; it has less reason to hold back, since slowing down no longer protects a lead; it may have to treat the rival as at the frontier and plan for that. Also accept that it might spend more on security before training the next model, if the answer also says the safety buffer is lost.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The rival would have the leader's best model straight away, without training it, so the year meant for safety work is gone. The leader would then be under pressure to race ahead rather than slow down."

#### Question: Open
id:: 46a08d08-c7e8-4506-8f12-88aa6ecd3bac
content:: Some proposals would have countries agree to pace AI development by limiting how large their training runs get, and would check this by tracking where the most powerful AI chips are and what they are used for. What does such a check assume about how a country reaches frontier AI capability? And how would the theft of a frontier model's weights get around it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: The check assumes that reaching frontier capability takes a large training run on many advanced chips, which tracking the chips can see. Accept "you need huge amounts of compute to train a frontier model, and that compute can be watched".
- 60: A thief gets the capability without any training run, so a country (or a group outside the agreement) could reach or pass the limit without the chip tracking showing anything. Accept "it skips the step the check watches". A note that running many copies of a stolen model still takes many chips is fine but not needed. Doesn't count if it says the thief would still need a large training run before it could use the model.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It assumes reaching the frontier needs a huge training run on many chips that can be tracked. A stolen model gives the same capability with no training run, so the tracking would show nothing."

#### Question: Choice
id:: 31caa6c1-d7cf-4cc4-b4bf-80aadbe79755
content:: A rival company opens thousands of accounts on an AI lab's chatbot service and has the lab's model answer millions of questions. Suppose the lab's weight security is so strong that no attacker could steal its weights. What can the rival get this way?
options::
- [x] Training data for a model of its own that copies some of the lab's model's abilities
- Nothing of much use, since all of the model's abilities are stored in its weights
- An exact copy of the lab's model, worked out from the patterns in its answers
- The lab's model with its safety training removed, running on the rival's own servers
shuffle:: true

#### Question: Choice
id:: 1837751f-0d94-4b9c-84ae-943fce5a72c1
content:: In December 2026 the Financial Times reported, citing two anonymous sources, how outside security reviews rated the protection of model weights at two leading AI labs, Anthropic and OpenAI. Roughly which attackers did the reviews reportedly find the labs could stop?
options::
- [x] Up to well-resourced criminal groups, but not state-backed hacking operations
- Up to routine state operations, but not the strongest states' top priorities
- Amateur and untargeted attacks, but not individual professional hackers
shuffle:: true

#### Question: Open
id:: 53527118-fbcc-46ce-a643-186b020bc4c6
content:: Someone says: "The leading AI labs work closely with companies like Google, Microsoft and Amazon, whose security teams are among the best in the world, so state hackers won't get their weights." Give two reasons why protecting model weights against the most capable states is much harder than protecting them against even well-resourced criminal groups. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100 (50 each): Two different reasons, any two of: states can spend far more money, people and time, over years, and keep trying after failures; they have capabilities criminals rarely have, such as undisclosed software flaws, tools that break encryption or other security systems, or tampering with hardware; they can recruit, pressure or plant insiders, using their intelligence services; they can compromise suppliers (software, cloud, hardware makers) or get physical access; there are many routes in, and the defender must close all of them while the attacker needs only one; the lab's own research needs many people with broad access to the weights, so locking them down costs productivity; the strongest defenses take years to build and may need government help. Also accept as one reason: even the best-defended companies and government agencies, large tech companies among them, have been breached by state hackers, and most state attacks never become public. Doesn't count if it says large tech companies' security can stop the most capable states.

Facts: As of December 2026, Anthropic says no frontier developer, itself included, can stop the most sophisticated, well-resourced attackers from stealing model weights. RAND (2024) estimated that the highest security level, meant to stop top-priority operations by the most capable states, could take at least five years and the national security community's help to reach.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "States can spend years and huge budgets, using unknown software flaws that criminals don't have. And they can recruit insiders or tamper with suppliers' hardware, routes that a company's own security team can't fully close."

#### Question: Open
id:: 61ad4db0-9d56-40ce-957c-59da6b06218d
content:: An attacker that has made tens of millions of dollars from ransomware decides to steal a frontier lab's model weights to sell. It can buy stolen logins and software flaws on the black market, and offer the lab's staff large bribes. Of the kinds of attacker that security levels are defined by (from amateur hackers up to top-priority operations by the most capable states), which is it closest to? And why does stopping it take more than stopping an individual professional hacker who targets the lab when an easy opening appears? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 20: Well-resourced criminal groups (cybercrime syndicates, the level that also covers terrorist organizations). Accept "organised criminal hackers".
- 80: Why it takes more, any one of: it targets this lab on purpose and keeps at it, rather than taking easy openings, so covering the common attacks (good passwords, multi-factor sign-in, patching) isn't enough; it can buy flaws and logins and pay insiders, so the lab must guard against its own staff too, for example by reducing how many people can copy the weights, limiting what they can do with them and watching for unusual access; it can attack through suppliers, so the lab must secure its supply chain as well. Doesn't count if it says the measures that stop professional hackers are enough.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A well-resourced criminal group. It targets the lab on purpose and can bribe staff, so basic defenses aren't enough: the lab also has to limit who can copy the weights and watch for insiders."

#### Question: Choice
id:: dfc43f71-ed1e-45b5-b0ad-f8e2a11c34ca
content:: Suppose that at an AI lab, about a thousand researchers can read the full weights of its most capable model, because their work uses the model. Which change would do most to reduce the risk that one of them copies the weights out of the lab?
options::
- [x] Let most of them use the model only through tools that run it without exposing the weights
- Require every researcher to use multi-factor sign-in when logging in to the lab's systems
- Move the weights to a major cloud provider whose network defenses are stronger than the lab's
- Give every researcher yearly training in spotting phishing emails and other scams
shuffle:: true

#### Question: Open
id:: 696bb87b-e857-4878-a4d2-187a5094f223
content:: Attackers who can't get into an AI lab's own network instead break into a small company whose software the lab's training servers install automatically, and hide code in its next update. Why are routes like this hard to defend against, even for a lab with strong security of its own? And name one kind of measure that would make this route harder. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it is hard, any one of: the lab depends on many outside suppliers (software packages, cloud providers, hardware makers, even building systems), many with weaker security than its own, so its security is only as strong as the weakest of them; it trusts and runs what they ship, so the attack arrives through a channel the lab has let in; AI software depends on many fast-changing outside packages, too many to check fully.
- 50: One kind of measure, any one of: vetting and monitoring suppliers; checking or reviewing software and updates before installing them, or fixing which versions are used; keeping systems that hold the weights separate, so outside software installed elsewhere can't reach them; limiting and watching the data that can leave the lab's systems, so weights can't be sent out; keeping the weights encrypted except inside secure hardware (confidential computing); using fewer outside packages on the systems that hold the weights.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The lab relies on many outside suppliers, and its security is only as good as theirs, since it installs what they send. Checking updates before installing them, and keeping the weights on separate systems the software can't reach, would help."
