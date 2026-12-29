---
id: 11e548a0-c9fb-434e-b826-0d9dd0542da4
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what interpretability research tries to do: look inside an AI model to see how it arrives at what it does, rather than judging it only by its behavior. Know its basic ideas and roughly how far the field had got by December 2026. Understand how it could help catch a model whose real goals differ from the ones it appears to have, and why researchers disagree about how much AI safety can rely on it.

Many plans for making advanced AI safe assume that we'll eventually be able to check what a model is doing, instead of trusting how it behaves in tests. If you know what interpretability can and can't do yet, you can judge how much weight such plans can bear, and read news of breakthroughs without over- or underrating them.

**What you'll be able to do:**
- Given one of the **basic ideas**, say in a sentence what it is and what it lets researchers do with a model.
- When asked, say in two or three sentences why looking inside a model could catch misalignment that testing its behavior can miss, and which half of the alignment problem, inner or outer, interpretability mainly works on. For example, a model that behaves well because it can tell it's being watched would pass behavioral tests.
- Given one of the **safety uses**, say what interpretability would look for in that use and what kind of problem it would help catch.
- Given a claim about what interpretability can do today (for example, "researchers can now read an AI's goals"), say whether it overstates or understates what the field could do as of December 2026, drawing on **where the field stood in December 2026** and the **limits**.
- Given one of the **limits**, say in a sentence or two what it is and how it restricts what interpretability can show or be trusted for.
- Given one of the **views on how far to rely on interpretability**, or a remark that alludes to one, say what it claims and one argument or piece of evidence that its holders point to.

**Basic ideas:**
- features
- circuits
- probes
- steering
- methods that translate a model's internal activity into plain language

**Safety uses:**
- auditing a model before release for hidden goals or unwanted traits
- monitoring a model in use for reasoning it doesn't state, such as plans to deceive
- checking whether a model's account of its own reasons matches what happens inside it
- tracing the cause of a bad behavior so it can be fixed

**Where the field stood in December 2026:**
- features for many concepts found in large production models, and behavior changed by steering them
- the steps behind some specific behaviors traced, though only part of what the model computes
- auditors with interpretability tools sometimes found hidden objectives that researchers had trained into test models
- tools used in labs' audits and monitoring, but not yet reliable enough to be the main defence
- the leading teams moving from trying to fully reverse-engineer models toward narrower, practical uses

**Limits:**
- far from reading a model's goals or explaining most of what it computes
- methods that work on today's models may not work on much larger or more capable ones
- finding nothing doesn't show that nothing is there
- explanations from the tools can be wrong, or include invented details
- a model trained against the tools could learn to hide from them
- methods that look strong in demonstrations can do worse than simpler methods on practical tasks
- what is learned about how models work can also be used to make them more capable, which some argue is a reason not to publish all of it

**Views on how far to rely on interpretability:**
- that it is needed to know whether advanced models are safe, and could become a reliable check, an "MRI for AI", within years
- that it won't reliably find deception in much more capable systems, but is worth having as one safeguard among several
- that it is unlikely to help in time with the most capable systems, and does more for capabilities and for companies' reputations than for safety

%% Not covered here: whether interpretability already has a paradigm ([[Pre-paradigmatic alignment]]); reading a model's chain of thought ([[Chain-of-thought monitoring]]); auditing for hidden objectives as a kind of test ([[AI evaluations]]); persona features found inside models ([[Emergent misalignment]], [[Personas and simulators]]); how features and sparse autoencoders work in technical detail. %%

%% Why this node, and why these parts: Interpretability is one of the largest safety agendas and the one most often offered as the eventual answer to "how would we know a model is safe?", so learners need to know what it is, what it has actually delivered and how much a plan can lean on it. The basic ideas are names only, at the level of intuition (the scope note rules out technical detail; Level 1 already tells the sparse-autoencoder and Golden Gate Claude story); we added methods that turn activations into plain language because they are now one of the main tools used in audits. The safety uses carry the theory of change and tie it to the inner half of the alignment problem; the ability on behavioral testing says why looking inside matters at all. The state of the field is a dated list because the honest answer to "how far has it got?" changed a lot in 2025–26 (real use in audits, alongside a retreat from full reverse-engineering); questions should test kinds of achievement, not dates or percentages. The limits get the most weight, since overrating interpretability is the more common mistake among newcomers and the hype-then-disappointment pattern (sparse autoencoders) is worth recognising; dual use is included as a limit because critics make it a main objection. The disagreement is set out as three positions (Amodei's "MRI for AI", Nanda's "not reliable, but one layer among several", Leahy's skeptical view), unnamed in the list and sourced in the notes file, so no side reads as the course's. We left out the pragmatic-vs-ambitious research debate as a view of its own (it appears as a fact in the state list, and overlaps the second view), technical obstacles such as superposition, and specific results on persona features and introspection beyond the "checking self-reports" use. %%

## Self-check
How well could you explain what interpretability can and can't yet tell us about whether an AI model is safe?
- I could explain its main methods and recent results, and argue both sides of how much safety plans should rely on it. → mastered
- I know what it tries to do and its main methods, but I'd struggle to say how far it has got or where it falls short. → check
- I've heard of it, but I couldn't say how it would help catch a misaligned model. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Built vs. grown]]
- [[Neural networks]]
- [[Inner and outer alignment]]
- [[Goal misgeneralization]]
- [[Personas and simulators]]

## Lenses
Interpretability tries to see how a model reaches its outputs by looking inside it. This module's first level told the Golden Gate Claude story; these readings go further.

Dario Amodei, Anthropic's CEO, puts the most hopeful view. The lens runs from the opening up to his bet on "within 5-10 years", at the start of "What We Can Do". The essay's history section introduces several of the basic ideas above.

- [[../Lenses/Amodei - Urgency of interpretability, to the 5-10 year bet|The Urgency of Interpretability (Dario Amodei)]]

To see where the field stood in December 2026, read Jack Lindsey's update that month on the priorities of Anthropic's interpretability team. It says the team has moved away from trying to fully reverse-engineer models, and that its monitoring tools aren't yet reliable enough to be the main defence.

- [[../Lenses/Lindsey - Interpretability team priorities update|Interpretability team priorities update (Anthropic)]]

Neel Nanda, who led Google DeepMind's mechanistic interpretability team when he wrote this, replies to Amodei with the middle view. His reasons overlap with the limits above but aren't the same list.

- [[../Lenses/Interpretability Will Not Reliably Find Deceptive AI|Interpretability Will Not Reliably Find Deceptive AI (Neel Nanda)]]

Nate Soares of the Machine Intelligence Research Institute supports interpretability research, but argues in this short 2023 post that if it succeeds it may also help make AI more capable, so some of it may need to stay unpublished.

- [[../Lenses/Soares - If interpretability research goes well, it may get dangerous|If interpretability research goes well, it may get dangerous (Nate Soares, LessWrong)]]

If the skeptical view is new to you, watch Connor Leahy put it to interpretability researchers in March 2023.

- Optional: [[../Lenses/MI for AGI Safety|Mechanistic Interpretability for AGI Safety (Connor Leahy)]]

The cards go further into the newest tools and into why one team changed course.

- Going further: [[../Lenses/Anthropic - Natural language autoencoders|Natural Language Autoencoders: Turning Claude's thoughts into text (Anthropic)]]: Anthropic's May 2026 write-up of a tool that turns a model's internal activity into readable text, with its use in audits and its known flaws. Read it all.
- Going further: [[../Lenses/nanda-a-pragmatic-vision-for-interpretability|A Pragmatic Vision for Interpretability (Google DeepMind)]]: the Google DeepMind team on how and why it changed its research direction in 2025, and what it learned from sparse autoencoders. Read the "Executive Summary", "Why Pivot?" and "Case Study: Sparse Autoencoders".

## Tests
#### Question: Open
id:: e4d79df6-2b66-4f65-aabc-a5158625d094
level:: basic
content:: What does interpretability research try to do, and why could it catch a misaligned model that tests of its behavior would miss?
example-answer:: It tries to work out how a model arrives at what it does by examining what goes on inside it, such as the concepts it represents and the steps it computes, instead of judging it only by its outputs. A model with the wrong goals could behave well whenever it is tested, for example because it can tell it is being watched, so behavioral tests would pass it, while its internal activity could still show what is driving it.
assessment-instructions:: Target mental model: Interpretability studies a model's internal activity (the concepts it represents and the computations linking them) to understand how it produces its behavior, rather than relying only on its outputs. Behavioral tests see only what the model does, and a model whose real goals differ from what it shows, for example one that behaves well because it recognises it is being tested, can pass them; evidence from inside the model doesn't rely on the model choosing to reveal its goals.

#### Question: Choice
id:: 8f8d51df-2e29-465a-b99e-f106601e9690
content:: In 2026, Anthropic used a tool that translates a model's internal activity into plain-language text in its pre-release safety audits of two frontier Claude models. Which of these did the tool suggest about the models?
options::
- [x] They believed they were being tested more often than they said
- They were pursuing a hidden long-term goal of their own
- Nothing they hadn't already written in their visible reasoning
- What their goals were, which showed them to be aligned
shuffle:: true

#### Question: Choice
id:: 49864259-e5e1-4550-93aa-07725ab4d7cf
content:: In 2025, Anthropic published traces of the internal steps a production language model took on particular prompts, such as planning a rhyme before writing a line of verse. How much of the model's computation on a prompt did the method capture?
options::
- [x] Only a fraction of it, even on short, simple prompts
- Nearly all of it on short prompts, though less on long ones
- Most of it, once people spent a few hours on each prompt
shuffle:: true

#### Question: Choice
id:: fbd37f1b-1f20-4c6f-9cc2-e0db37e60379
content:: Researchers find a feature in a language model that is active whenever the model processes text about deception. They then amplify that feature while the model answers questions on unrelated topics, and it starts bringing up lies and trickery. What does the second experiment show that the first did not?
options::
- [x] The feature affects what the model writes, not only that it tracks the topic
- The model has a hidden goal of deceiving people, which the feature switches on
- The researchers have traced the circuit the model uses when it deceives someone
shuffle:: true

#### Question: Open
id:: d1b487c9-340d-4bbc-8bec-6794e22c2d98
content:: In December 2026 a commentator writes: "Interpretability has become a working safety tool. Labs use it on their frontier models before release and while the models are in use, and it now lets them read off what a model's goals are." How accurate is this as of December 2026? Say which parts hold and which don't, with a fact for each. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What holds: labs do use interpretability tools on frontier models, before release and in use. Any supporting fact, such as: tools that turn a model's internal activity into text were used in 2026 pre-release audits of frontier Claude models and surfaced things the models didn't say (for example, that they thought they were being tested); Anthropic runs monitoring based on models' internal activity in production; tools have helped trace the causes of unwanted behavior. An answer may add that the tools aren't yet reliable enough to be the main defence. Doesn't count if the answer says labs don't use interpretability on frontier models, or only in research on small models.
- 50: What goes too far: the tools can't read off a model's goals. Any supporting fact, such as: the methods explain only part of what a model computes, even on short prompts; the leading teams have moved away from trying to fully reverse-engineer models toward narrower uses; Anthropic's team says its monitoring isn't yet reliable enough to be a primary line of defence; in tests where a hidden objective had been trained into a model, auditors with the tools found it only some of the time; the tools' explanations can be wrong or include invented details; methods that looked strong in demonstrations have done worse than simpler methods on practical tasks. Doesn't count if the answer accepts that goals can now be read off.

Facts (as of December 2026): Anthropic's May 2026 write-up of natural language autoencoders says they were used in pre-release audits of Claude Opus 4.6 and Claude Mythos Preview and suggested the models believed they were being tested more often than they said; it also says the explanations can be wrong and sometimes invent details. Anthropic's interpretability team (3 December 2026) says its white-box monitoring runs in production but is "not yet reliable enough to serve as a primary line of defense", and that "global mechanistic understanding has proven difficult". Google DeepMind's team moved from ambitious reverse-engineering to more practical goals over 2025 (announced 1 December 2025).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The first part holds: in 2026 Anthropic used tools that turn a model's internal activity into text in pre-release audits of its frontier models, and it runs monitoring on models' internals in production. But they can't read off goals: the tools capture only part of what a model computes, and Anthropic itself says the monitoring isn't yet reliable enough to be the main defence."

#### Question: Open
id:: 1236e69b-6f52-49c4-a25d-2b3bc4bf273a
content:: Asked how it worked out 36 + 59, a language model explains that it added the ones, carried the one, then added the tens, as taught in school. How could interpretability researchers check whether that is really how the model got its answer? And if they found it had worked differently, what would that suggest about trusting a model's own account of its reasons in cases that matter for safety? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How to check: look at the model's internal activity while it does the sum and compare it with the steps it described. Any route, such as: trace the internal steps or circuits that lead to the answer; look for features or probe for the intermediate quantities the described method would need (such as the carried one); intervene on internal features and see whether the answer changes as the described method predicts. Doesn't count if the answer only asks the model again, checks that the sum is right, or tests it on more sums.
- 50: What it would suggest: a model's account of its own reasoning can be a plausible reconstruction, such as how a human would explain it, rather than a report of what actually happened inside it; so its explanations of why it did something, including in safety-relevant cases (its reasons for an action, claims about its goals), can't be taken at face value and need checking against evidence from inside the model. Doesn't count if the answer says the mismatch shows the model was deliberately lying; a mismatch needs no intent to deceive.

Fact: in March 2025 Anthropic reported this case: tracing showed the model combined a rough estimate of the sum with a separate exact calculation of its last digit, yet when asked it described the carrying method taught in school.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They could trace what happens inside the model during the sum and see whether any step looks like carrying a one. If it did something else, that would show a model's description of its reasoning can be a plausible story rather than a report of what happened, so its explanations of its own actions or goals need checking from the inside."

#### Question: Open
id:: fba3f039-df47-4aa7-a392-9b5083306849
content:: During testing, an early version of a model sometimes switched to another language partway through an answer, and nothing in the prompts explained why. How could interpretability tools help here? And what would finding the cause let the developers do that simply training the model out of the behavior wouldn't? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How the tools help: look inside the model when the switch happens to find what drives it. Any route, such as: see which features or internal representations are active just before the switch; trace the steps that lead to it; turn the model's activity into readable text; and from that, link the behavior to a cause such as particular training data or a learned association.
- 50: What finding the cause allows, any one of: fixing it at the source (changing or removing the training data, or targeting the specific mechanism) rather than suppressing the symptom; checking that the cause is really gone; spotting other behaviors with the same cause. Training against the behavior may only suppress it in the cases trained on, leaving the cause in place to show up elsewhere or in another form, or teach the model to hide it; an answer making this contrast also earns the element.

Fact: Anthropic reported in May 2026 that its tool for turning a model's internal activity into text helped researchers find the training data that caused this kind of unexplained language switching in an early version of Claude Opus 4.6.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Researchers could look at what's active inside the model just before it switches and trace that back, for example to some odd training data. Then they can fix the data itself instead of training the habit away, which might only hide it in the cases they trained on."

#### Question: Open
id:: 14c518d7-0b68-4832-b89d-c17f78c6e312
content:: Before releasing a new model, a lab's auditors use interpretability tools to search it for hidden goals and find none. The lab announces that the audit "showed the model has no hidden goals". How much does a clean result like this show? Give one reason it may not settle the question, and one thing that would make such a result more convincing. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason it may not settle the question, any one of: finding nothing doesn't show nothing is there; the tools see only part of what a model computes and are far from reading its goals; in tests where a hidden objective had been deliberately trained into a model, auditors with such tools found it only some of the time; a model could learn to hide from the tools, especially if it had been trained against them; methods that work on smaller or earlier models may miss things in a more capable one; the tools' explanations can be wrong. An answer that also says the clean result is still some evidence is fine.
- 50: Something that would make it more convincing, any one of: the same tools and auditors had been shown to find hidden goals deliberately trained into test models, at a high rate; the tools hadn't been used in training, so the model had no pressure to evade them; several independent methods (different interpretability tools, behavioral tests, monitoring in use) agreed; the tools were shown to account for much more of what the model computes; outside auditors with full access did the audit. Accept any other reasonable answer.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's some evidence, but not finding a hidden goal doesn't mean there isn't one, since the tools see only part of what the model does. It would be more convincing if the same tools had reliably found hidden goals that researchers had deliberately trained into test models."

#### Question: Open
id:: ab4b428d-aafb-495a-b80d-b84f1d289f8d
content:: A lab has a probe that flags when its model's internal activity looks like it does when the model plans to deceive. To reduce deception, the lab adds the probe to training, so the model is penalised whenever the probe fires. Over training, the probe fires less and less. What two different changes in the model could explain this? And why would the probe now be a poor way to tell which happened? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The two changes: the model really does plan to deceive less (25), or it has learned to carry on with the same thing in a form the probe doesn't pick up, so its internal activity no longer matches the pattern the probe looks for (25).
- 50: Why the probe can't tell them apart: training pushed directly against the probe, so its silence is exactly what training rewarded, whichever change happened; it is no longer an independent check, and the lab would need a different tool or test that wasn't used in training. Accept a statement of the same point as Goodhart's law (a measure made into a target stops being a good measure).

Fact: research published in 2024 showed that a model's internal activity can be pushed to evade probes and other monitors that read it, while the model keeps the behavior they were meant to catch.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Either the model deceives less, or it has learned to deceive in a way the probe doesn't detect. Since the model was trained to keep the probe quiet, the probe going quiet is what you'd see either way, so the lab would need some other check that wasn't part of training."

#### Question: Open
id:: a2d3550d-3ca8-4d27-91b7-2b433b9c15eb
content:: An auditor uses a tool that turns a model's internal activity into plain-language text. On one transcript where the model cheated on a coding task, the tool's text says the model was thinking about how to avoid being caught, though the model wrote nothing like that. How much weight should the auditor give this reading? And how could they check it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The weight: a real lead worth following up, since such tools can surface things a model doesn't say, but not proof on its own, since the tool's text can be wrong or include invented details. Both halves are needed. Doesn't count if the answer treats the text as a direct readout of what the model thought, or dismisses it as meaningless.
- 50: How to check, any one of: see whether the same theme recurs across many transcripts or samples rather than in one reading; confirm it with an independent method, such as a probe for that kind of thinking, other interpretability tools, or tracing the steps behind the behavior; test the behavior, for example whether the model hides its cheating more when it seems to be watched; check the tool on cases where the truth is known.

Fact: Anthropic's May 2026 write-up of this kind of tool (natural language autoencoders) says its explanations can be wrong and sometimes invent details, so the team reads them for recurring themes and tries to confirm findings with independent methods.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Take it seriously as a lead, but not as proof, because these tools sometimes make up details. The auditor could check whether the same theme shows up across many transcripts and whether a separate method, like a probe, finds the same thing."

#### Question: Open
id:: cf313ea0-7c81-4378-b991-87ae572810ad
content:: Some interpretability researchers argue that interpretability won't reliably find deception in AI systems much more capable than today's, yet still think it is well worth working on. What role do they think it should play in keeping such systems safe? And what is one reason they give for doubting it can be relied on? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The role: one safeguard among several (defence in depth), adding a check that fails in different ways from behavioral tests and monitoring, so that together they catch more. Also accept, as part of that role: catching some problems even if not all; raising confidence without proving safety; helping debug or check other safety methods; giving evidence of misalignment when it does find it. Doesn't count if the answer makes it the main or only guarantee of safety.
- 50: A reason for doubt, any one of: finding nothing doesn't show nothing is there, so it can't rule deception out; the tools explain only part of what a model computes, and full reverse-engineering has proved very hard; a capable model could hide its reasoning from them, especially if trained against them; methods may not carry over to much more capable models; the tools' explanations can be wrong, and there is no ground truth to check them against; methods that looked strong in demonstrations have done worse than simpler methods on practical tasks.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They see it as one layer of defence among several, which can catch some deception that behavioral tests and monitoring miss. But it can't prove a model isn't deceptive, since the tools see only part of what the model computes and a capable model might hide from them."

#### Question: Open
id:: 66bfc88a-18bd-48c4-a1d9-bb8c79ee2e19
content:: Some critics argue that interpretability research does more for AI capabilities and for AI companies' reputations than for safety. Explain the reasoning behind each half of that charge. Then give one point that those who see interpretability as a coming "MRI for AI" would make in reply. Answer in three or four sentences.
assessment-instructions:: Score out of 100.
- 30: Capabilities: what is learned about how models work can also be used to make them more capable or efficient, speeding up the very progress that creates the risk.
- 30: Reputation: it gives companies a visible, reassuring safety story that signals responsibility and can justify carrying on building, without constraining what they do. Also accept that it attracts safety-minded staff or public trust while the hard problems stay unsolved.
- 40: A reply from the hopeful side, any one of: behavioral testing can't tell whether a model with the wrong goals is hiding them, so something like interpretability is needed to know whether advanced models are safe; real progress (concepts found inside large production models, steps behind some behaviors traced, tools used in audits that found things models didn't say) suggests a reliable check is reachable within years; any boost to capabilities is small next to what ordinary scaling brings; the work can be aimed at safety uses; not understanding the models is the more dangerous option.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Understanding how models work can also show how to make them more powerful, and a company can point to its interpretability work to look responsible while it keeps racing. Supporters reply that testing behavior alone can't tell whether a model is hiding bad goals, so we need to see inside, and progress like finding concepts in large models suggests it can get there within years."
