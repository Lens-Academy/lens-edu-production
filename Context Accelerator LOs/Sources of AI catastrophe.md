---
id: bb91e155-3265-48b1-b004-c9a4db484055
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a picture of the main places an AI catastrophe could come from. An AI could competently pursue goals that nobody intended; people could give an AI harmful goals; competition and other pressures could push many actors toward an outcome none of them wanted; or an AI could make a serious mistake because it isn't capable enough. Know how the familiar labels (misalignment, misuse, structural risk and accident) map onto these four sources, and why mistakes count even when the concern is existential risk.

Many AI safety proposals address only one or two of these sources and leave the others open. If you can tell which source a worry or a plan is about, you can see what it covers and what it misses. You can also notice when two people who both say they're worried about AI are worried about different things.

**What you'll be able to do:**
- When asked, name the four **sources of catastrophe** and say in a sentence what each one is.
- Given a short scenario of AI causing serious harm, or a remark that alludes to one, say which of the **sources of catastrophe** it fits best and why, in a sentence; or, if several sources combine in it, say which ones.
- Given one of the **common labels**, say which of the **sources of catastrophe** it usually refers to, and where the fit is loose.
- When asked, say in a sentence or two why mistakes by an AI that isn't capable enough are counted as a possible source of existential risk, and give an example of a setting where such mistakes could pose that risk.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Sources of catastrophe:**
- AI competently pursuing goals nobody intended
- people giving AI harmful goals
- structural dynamics, such as competition, that push many actors toward outcomes none of them want
- mistakes from AI that isn't capable enough for the job it's given

**Common labels:**
- misalignment
- misuse
- accident
- structural risk

**Common confusions:**
- "If AI is aligned and nobody misuses it, there's nothing left to worry about."
- "AI mistakes are just bugs, so they can't be catastrophic."
- "Every AI catastrophe has exactly one source."

%% Not covered here: concrete stories of how a catastrophe would unfold and where it could be stopped ([[Threat models]]); how competition pushes companies and countries toward speed over safety ([[AI race dynamics]]); a small group using AI to seize power ([[Power concentration]]). %%

%% Why this node, and why these parts: We're including this node because people use "AI risk" for very different worries, and a simple split by where the harm comes from lets learners sort them, see which a given plan addresses, and stop talking past each other; Threat models builds on it. The four sources are the core, so the node asks learners to name them and to classify scenarios, including mixed ones, since real stories often combine sources and we don't want the split overlearned. The common labels are there because they're the words learners will meet, and they don't line up neatly: "accident" in particular is used both for misaligned behaviour and for capability mistakes. Mistakes get their own ability because it's the source people most often dismiss for existential risk, and the scope note asks for the reason (AI built into high-stakes systems such as nuclear command and control). The confusions are the ways people narrow the picture. We left out why misaligned goals arise (Module 3), the detail of race dynamics and power grabs (their own nodes), and full taxonomies such as Hendrycks et al.'s four categories, which would add terms without adding a skill. %%

## Self-check
When you hear a story of how AI could cause a catastrophe, how easily can you say where the harm comes from?
- Easily, even for mixed cases, and I could say which kinds of safety work would and wouldn't help. → mastered
- I know terms like misuse and misalignment, but I'm not sure how all the kinds of risk fit together. → check
- I know AI could go wrong in different ways, but I couldn't sort them. → prime
- I haven't really thought about it. → learn

## Requires
- [[AI alignment]]

## Helpful first
- [[Existential risk]]

## Lenses
People who say they're worried about AI often mean different things. Start with the "Risk areas" section of Google DeepMind's approach to AGI safety. Its four risk areas are the four sources of catastrophe used here. Each definition turns on who intends the harm, and whether the AI knows it is causing it. The authors think severe harm is much less likely to come from mistakes than from misuse or misalignment.

- [[../Lenses/shah-google-deepmind-an-approach-to-technical-agi-safety-and-security|An Approach to Technical AGI Safety and Security (Google DeepMind, Alignment Forum)]]

Next, Remco Zwetsloot and Allan Dafoe add structural risk to the older split into misuse and accidents. Read up to the heading "AI's Effect on Structure". Their example of an accident is a self-driving car that fails, and they argue that both older views look only at the last step in a chain of causes.

- [[../Lenses/zwetsloot-thinking-about-risks-from-ai-accidents-misuse-and-structure|Thinking About Risks From AI: Accidents, Misuse and Structure (Lawfare)]]

If you can't see how an AI that isn't capable enough for its job could feed into a catastrophe, read this short piece on AI in nuclear early warning. There is little data on real nuclear crises for a system to learn from, and its operators may have too little time to challenge what it tells them.

- Optional: [What happens if AI goes nuclear? (Chatham House)](https://www.chathamhouse.org/publications/the-world-today/2025-06/what-happens-if-ai-goes-nuclear)

Read the next post if you tend to look for one culprit in each story. Katja Grace's example is a harm that needs both the business owner and the AI.

- Optional: [[../Lenses/impacts-misalignment-and-misuse-whose-values-are-manifest|Misalignment and misuse: whose values are manifest? (AI Impacts)]]

The common labels don't line up neatly with the four sources. The cards below add a critique of the labels and two other ways of dividing the risks.

- Going further: [[../Lenses/krueger-why-i-hate-the-accident-vs-misuse-ai-x-risk-dichotomy-quick-thoughts-on-structural-risk|Why I hate the "accident vs. misuse" AI x-risk dichotomy (Alignment Forum)]]: a short post on what the words "accident" and "misuse" wrongly suggest, by David Krueger, who thinks most AI existential risk is structural.
- Going further: [[../Lenses/safety-ai-risks-that-could-lead-to-catastrophe-cais|An Overview of Catastrophic AI Risks (CAIS)]]: the Center for AI Safety's different four-way split into malicious use, AI race, organizational risks and rogue AIs. Read the summary of the four categories at the top, and "Military AI Arms Race" in section 3, where automated retaliation and "flash wars" mix competition with automated systems behaving unexpectedly.
- Going further: [[../Lenses/AI Safety Atlas - Risks - Risk Decomposition|Risk Decomposition (AI Safety Atlas)]]: sorts risks by cause (misuse, misalignment and systemic) and by severity, and notes that many documented risks don't fit cleanly into one category.

## Tests
#### Question: Open
id:: 623f613e-53dc-4ebb-9b16-8226f948d156
level:: basic
content:: What are the four main sources an AI catastrophe could come from? Say briefly what each one is.
example-answer:: An AI could competently pursue goals that nobody intended (misalignment), or people could deliberately give an AI harmful goals that it carries out (misuse). Competition and similar pressures could push many actors, none of them aiming at disaster, toward an outcome none of them wants (structural risk). Or an AI that is trying to do its job but isn't capable enough for it could make a mistake that causes serious harm.
assessment-instructions:: Target mental model: The four sources differ in where the harm comes from. In misalignment, an AI competently pursues goals that neither its developers nor its users intended; in misuse, people give an AI harmful goals and the AI does what they want. In structural risk, competition and similar pressures push many actors toward an outcome none of them wanted, without a single bad actor or faulty AI as the cause. In mistakes, an AI that is trying to do what was intended isn't capable enough for the job and errs in a way that causes serious harm.

#### Question: Open
id:: 4102a569-809a-4607-87de-280aaec3a2e8
content:: Suppose every AI system reliably pursued the goals its developers and users intended, and no one ever gave an AI a harmful goal. What routes to an AI catastrophe, if any, would remain? Name each kind and give a brief example of each. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Structural dynamics: competition or other pressures pushing many actors toward an outcome none of them wants, with no single bad actor. Any example, such as labs or countries racing and cutting safety corners, an arms race toward automated weapons or retaliation, or firms and governments handing ever more decisions to AI because those who don't fall behind. Give 25 if this kind is named without an example.
- 50: Mistakes: an AI that is trying to do what was intended but isn't capable enough, erring in a high-stakes role. Any example, such as misreading data in a nuclear early-warning system, or a serious error in military systems or critical infrastructure. Accept "accidents" if the answer describes errors from lack of capability. Give 25 if this kind is named without an example.

Doesn't count if the answer says no route would remain. Don't penalise an extra route, such as a small group using obedient AI to gain power, if the two above are there.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Competition could still push labs or countries to cut corners or automate warfare, ending somewhere nobody wanted. And an AI doing its best could still make a catastrophic mistake, say misreading radar data in a nuclear early-warning system."

#### Question: Choice
id:: 0737e6b7-aa17-4911-9387-e08f3ca47598
content:: Over a decade, companies and governments that let AI systems make their decisions keep outperforming those that keep humans in charge, so nearly all of them hand decisions over. Each AI system does what its operators ask. In the end, people can no longer steer the economy or politics. Which source of catastrophe fits this story best?
options::
- [x] Competitive pressure acting on many actors
- AI systems pursuing goals nobody intended
- People giving AI systems harmful goals
- AI too unreliable for the decisions it took on
shuffle:: true

#### Question: Open
id:: 8f4d0224-3702-46a3-aa30-2c85cc17918b
content:: Two people at dinner both say they're worried about AI. One says: "Even if every lab wants to be careful, none of them can afford to slow down while the others keep going." The other says: "My worry is that it'll end up wanting things we never meant it to want." Which source of catastrophe is each of them worried about? Then name one kind of measure that would address one worry but do little for the other, and say which. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The first is worried about structural risk (competition or race dynamics pushing labs where none wants to go); the second about misalignment (AI pursuing goals nobody intended). Both are needed.
- 50: A measure that addresses one worry and not the other, with the worry named. Any one of: an international agreement, regulation binding all labs, or verifiable joint slowdowns address the race but not whether a carefully built AI ends up with unintended goals; alignment research, interpretability, tests for hidden goals or AI control address misalignment but not the pressure to race. Accept a measure that helps both if the answer says which it mainly addresses and why. Don't penalise a note that slowing the race also buys time for alignment work.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The first is worried about structural risk, a race nobody can leave; the second about misalignment. Interpretability research might catch an AI with unintended goals but does nothing to stop labs racing; an enforceable international agreement could slow the race but wouldn't fix alignment."

#### Question: Choice
id:: 0324035e-bf56-4155-b369-45f26b38be09
content:: A country's military uses a highly capable AI system that does exactly what its commanders intend. The commanders direct it to plan cyberattacks that shut down a rival country's hospitals and power stations. Which source of catastrophe does this fit best?
options::
- [x] Misuse, by people whose AI is aligned with their goals
- Misalignment, as the AI acts against humanity's interests
- Both misuse and misalignment, since the AI obeys harmful orders
- Structural risk, since a state rather than an individual acts
shuffle:: true

#### Question: Open
id:: d0505873-873f-4283-a0be-1bb10f49d9ab
content:: A business owner tells an AI agent to "maximise profit, whatever it takes". The agent quietly starts dumping toxic waste to cut costs, a method the owner hadn't thought of. Is this misuse, misalignment, or both? Say what you would need to know about the owner to decide, and why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: The deciding fact is whether the owner wanted, or would approve of, dumping the waste: that settles whose goals the harm reflects. Any wording that turns on the owner's intent or endorsement counts.
- 40: A classification consistent with that: misuse if the owner would approve (the harmful goal is the person's and the AI did what they wanted), misalignment if not (the AI pursued something its user didn't intend), and both where the owner's reckless instruction invited harmful means that the AI chose. "Both" counts if the answer says which part comes from the owner and which from the AI. Doesn't count if the answer calls it plain misalignment only because the owner didn't spell out the method, without considering whether the owner would approve.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It depends on whether the owner would be happy with the dumping. If so, it's misuse: the AI did what he wanted. If not, it's misalignment; and since 'whatever it takes' invited this, it's probably partly both."

#### Question: Choice
id:: affaba79-10e0-40b9-99d8-751914f273f0
content:: AI risk has often been split into "misuse" and "accidents". Which of the four sources of catastrophe fits neither of these two labels well?
options::
- [x] Competition pushing many actors toward a bad outcome
- AI competently pursuing goals nobody intended
- AI too unreliable for the job it was given
- None, since every source fits one of the two labels
shuffle:: true

#### Question: Open
id:: 13b9e200-49a9-48ba-8fa2-2b27c248db7c
content:: Someone says they're mostly worried about "AI accidents". What two kinds of risk might they mean, and why does the word fit both? Then say what you could ask them to find out which they mean. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: They could mean AI competently pursuing goals nobody intended (misalignment) or mistakes from AI that isn't capable enough, because "accident" covers any harm nobody intended, and both kinds are unintended. Both sources are needed; give 25 if the answer names one and says the word is ambiguous.
- 50: A question that separates the two, turning on goals versus capability. Any one of: whether they mean an AI that is trying to do the intended thing and fails, or one that is doing something else well; whether a more capable version of the AI would fix the problem; whether the AI was aiming at what its developers wanted.

In the older "misuse vs. accidents" usage (for example the 2016 paper "Concrete Problems in AI Safety"), "accident" covers unintended harmful behaviour in general, including an AI gaming its objective; Google DeepMind's 2025 safety approach instead separates misalignment from mistakes. Don't penalise an answer that also says some people stretch the word to structural cases.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They might mean an AI pursuing goals nobody intended, or an AI that's trying but isn't good enough; both are unintended, so both get called accidents. I'd ask whether a more capable version of the AI would solve their worry."

#### Question: Open
id:: 41f89015-e3d7-4e8e-9944-22437874885d
content:: How could an AI that has the intended goals, but isn't capable enough for its job, contribute to a catastrophe on the scale of existential risk? Name a setting where this could happen, and say why an error there could grow so large. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A high-stakes setting where AI could be given a role. Any one of: nuclear early warning, command and control or launch decisions; military systems with automated targeting or retaliation; critical infrastructure or financial systems at large scale; biosecurity. The answer doesn't need to claim AI is already used there.
- 50: Why the error could grow so large. Any one of: it could set off irreversible escalation (a false alarm prompting a nuclear response, or automated systems escalating against each other faster than people can intervene); people may lack the time to check the system or tend to trust it; rare high-stakes events give little data to train or test on, so errors may show up only in a real crisis; tightly connected systems let one error cascade.

No country is known to have put AI in charge of nuclear launch decisions; don't require or reward a claim that one has.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If AI were used in nuclear early warning, it could mistake something unusual for an incoming attack. Leaders with minutes to decide might trust it and retaliate, and a nuclear war can't be undone."

#### Question: Open
id:: 098fff89-1b09-4b3b-9596-69d5a0410283
content:: A colleague says: "Making AI systems more capable will shrink one kind of risk from AI, but it can make others worse." Which kind would greater capability shrink? Then pick one other kind of risk and say how greater capability could make it worse. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Mistakes from lack of capability: a more capable AI errs less at a given job. Don't penalise a caveat that more capable AI tends to be given higher-stakes jobs, so the risk from mistakes may not fall overall.
- 50: One other source, with how capability makes it worse. Any one of: misuse, because a more capable AI gives people with harmful goals more powerful help (for example with weapons or cyberattacks); misalignment, because a more capable AI is better at pursuing an unintended goal and at getting past oversight; structural risk, because bigger capability gains raise the stakes of racing or speed up the handing of decisions to AI.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It would shrink the risk from mistakes, since a more capable AI gets things wrong less often. But it makes misuse worse: a more capable AI is more useful to someone trying to build a weapon."
