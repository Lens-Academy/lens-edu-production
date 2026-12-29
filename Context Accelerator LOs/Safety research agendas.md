---
id: 2dff1941-c58c-4779-befa-0a01e405526f
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a picture of the main families of technical AI safety research, and of the problem that each is trying to solve: a model that ends up with the wrong goals, supervisors who can't check a model's work, not knowing what a model can do, or people using a model to cause harm. Know the basic split between work that tries to make a model safe and work that aims to keep things safe even if the model isn't. Work that tests models or looks inside them informs both.

Most technical safety papers and projects fall within one or more of these families. Placing a paper or project on the map tells you which problem it is betting on, and what would still be left to solve if it succeeded.

**What you'll be able to do:**
- Given one of the **research families**, or a remark that alludes to one, say in a sentence what it works on and which of the **problems** it mainly addresses.
- Given a short description of a research project, say which of the **research families** it belongs to, or which ones it draws on if it spans more than one.
- Given one of the **research families**, say which of the **three aims** it mainly serves, and what would still be needed even if it worked fully. For example, evaluations that reliably found a dangerous capability would not by themselves make the model safe.
- When asked, say in two or three sentences why researchers work both on making models safe and on staying safe with models that may not be safe, rather than relying on either approach alone.
- Given a way AI could go wrong, such as a model hiding misaligned goals during testing, say what work in two or more of the **research families** would try to do about it.

**Research families:**
- alignment training
- scalable oversight
- interpretability
- evaluations
- AI control
- misuse safeguards
- agent foundations: mathematical theory of agency and goals

**Problems:**
- a model that ends up with goals other than the ones intended
- supervisors who can't check a model's work on hard tasks, so training rewards answers that only look good
- not knowing what a model can do, or how it will behave once deployed
- people using a model to cause harm

**Three aims:**
- making the model safe, so that it doesn't try to cause harm
- finding out whether a model is safe, and what it can do
- staying safe even if the model isn't, by limiting what the model, or someone using it, can do

%% Not covered here: each family in detail ([[Prosaic alignment]], [[../Context Accelerator LOs/Scalable oversight|Scalable oversight]], [[Interpretability]], [[AI evaluations]], [[AI control]], [[Preventing misuse]], [[Agent foundations]]); kinds of safety work beyond technical research ([[Types of safety work]]); end-to-end plans for getting through the transition ([[Endgame strategies]]); why work drifts toward problems whose progress is easy to measure ([[Legible vs. illegible problems]]). %%

%% Why this node, and why these parts: This is the map for the rest of cluster 2.1 and much of 2.2: learners meet the agenda names constantly, and need to know which problem each is for before the detail makes sense. Level 1 teaches what an agenda is, how hard the field is to classify, how to read maps of it and how expectations shape priorities; this node gives the map itself, kept to names and the problem each targets, since every family has its own node and this could easily become a catalogue. The families follow the scope note; The theoretical family is agent foundations alone (Steven, 24 December 2026: a "foundational research" item that also held ARC's agenda and the science of deep learning was too mixed a category); ARC's agenda appears only as a card, and the science of deep learning is left out, as the scope note allows them a line at most. The problems list is the scope note's, except that "using a model that may be misaligned" is carried by the third aim rather than listed as a problem (it would overlap "a model with the wrong goals"), and "not knowing what a model can do" is added so that evaluations have a problem to point at. The split between making a model safe and staying safe if it isn't is the scope note's core; we wrote it as three aims, adding "finding out whether it is safe" (the Singapore Consensus's development, assessment and control), because evaluations and much of interpretability serve both sides, and forcing them into one side would teach something false. The "what would still be needed" ability and the "responses to one failure" ability (Level 1's four responses to scheming, taken further) are there because the point of a map is seeing that no family is enough alone. We left out weight security (Securing model weights), chain-of-thought monitoring and AI-assisted alignment as families of their own (they sit inside control, interpretability or a Level 3 node), governance and field-building (Types of safety work), and any claim about which family is largest or most promising. %%

## Self-check
How well could you map the main kinds of technical AI safety research and say what problem each is trying to solve?
- I could place almost any safety paper or project on the map, and explain how the main kinds of work depend on each other. → mastered
- I know the main kinds of research, but couldn't always say which problem each targets or how they fit together. → check
- I've heard names like interpretability or AI control, but I couldn't say how they differ. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Theory of change]]
- [[Threat models]]
- [[Pre-paradigmatic alignment]]

## Lenses
A company's own safety plan is a good place to see the research families side by side. In 2025, Google DeepMind's safety team set out how it plans to deal with misuse and misalignment.

The lens runs from "Misuse" to the end of "Limitations", leaving out one short paragraph; if you read its "Risk areas" section in an earlier module, the lens picks up where that section left off. As you go, place each technique in one of the families above. DeepMind's names don't always match ours: "amplified oversight" is its name for scalable oversight.

- [[../Lenses/Shah - Google DeepMind's approach, from Misuse to Limitations|An Approach to Technical AGI Safety and Security (Google DeepMind, LessWrong)]]

Ryan Greenblatt and Buck Shlegeris of Redwood Research wrote the best-known case for planning around a model that may already be misaligned. Read it if that idea is new to you.

- Optional: [[../Lenses/The case for ensuring that powerful AIs are controlled|The case for ensuring that powerful AIs are controlled (Redwood Research)]]

The cards sort the whole field in other ways, and look closely at one theoretical agenda that doesn't fit neatly into the families above.

- Going further: [Shallow Review of Technical AI Safety 2026](https://2026.shallowreview.ai/): the 2026 edition of the map from this module's first level, with about fifty agendas in six groups. Pick a few agendas you don't know and place each in one of the families above.
- Going further: [[../Lenses/Singapore Consensus 2026 - Executive summary and structure|The 2026 Singapore Consensus on Global AI Safety Research Priorities (arXiv)]]: a long report, by over 100 contributors from 13 countries, that sorts safety research into four broad areas, three of them close to the three aims above. The lens shows the "Executive summary" and the "Structure" part of the "Introduction".
- Going further: [[../Lenses/Hilton - A bird's eye view of ARC's research, zoom levels 1 to 3|A bird's eye view of ARC's research (Jacob Hilton)]]: a 2024 overview from the Alignment Research Center of its theoretical agenda: the problems it aims at, and how it tackles them. Somewhat technical; the lens covers "Zoom level 1" to "Zoom level 3", which were steps through an interactive diagram that isn't shown.

## Tests
#### Question: Open
id:: 8200a156-51d7-4057-8b55-584e3edc01cd
level:: basic
content:: What is the difference between safety research that tries to make a model safe and research that aims to keep things safe even if the model isn't? Give an example of each.
example-answer:: Making a model safe means shaping what it tries to do, as alignment training does, so that it doesn't try to cause harm. Staying safe even if it isn't means limiting what the model, or someone using it, can do, as AI control and misuse safeguards do. Evaluations and interpretability find out whether a model is safe and what it can do, and that informs both sides.
assessment-instructions:: Target mental model: Work on making a model safe tries to give it the intended goals and behavior, so that it doesn't try to cause harm (for example alignment training or scalable oversight). Work on staying safe even if it isn't limits what the model, or a person using it, can do, so that harm is prevented whatever the model is trying to do (for example AI control or misuse safeguards such as classifiers and access controls). Testing models (evaluations) and looking inside them (interpretability) mainly find out whether a model is safe and what it can do, and they inform both sides rather than belonging to only one.

#### Question: Choice
id:: 7609c681-3667-4c98-b317-c8cf8cd6906b
content:: Researchers further train a large model using only labels produced by a much smaller, weaker model, and measure how much of the large model's ability those imperfect labels manage to bring out. The setup stands in for people training models that are smarter than they are. Which research family does this work belong to?
options::
- [x] Scalable oversight
- AI control
- Evaluations
- Interpretability
shuffle:: true

#### Question: Choice
id:: a14a3dad-ae2b-43e9-a24c-eb39cfd82c77
content:: An AI company adds a separate classifier that reads each request to its model and each answer, and blocks those that would give serious help with making a biological weapon. Which aim does the classifier mainly serve?
options::
- [x] Staying safe even if the model would help, by limiting what users get from it
- Making the model safe, so that it no longer wants to help with weapons
- Finding out what the model can do, by recording which requests it would answer
- None: blocking requests is a usage policy, not technical safety work
shuffle:: true

#### Question: Open
id:: 438958f9-e84b-4dbe-b3e9-ff341f9be106
content:: Suppose interpretability research succeeded fully, so that researchers could reliably read from a model's internals what goals it has. Name one important safety problem that would still need other research, and say which research family would work on it. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Names a problem that reading a model's goals leaves open, with a family that works on it, any one of: knowing a model has the wrong goals doesn't give it the right ones (alignment training, or scalable oversight for training signals on tasks people can't check); a model with good goals can still be used by people to cause harm (misuse safeguards); knowing its goals doesn't tell you what it can do (evaluations); a model whose goals aren't yet right may still be used, and must be kept from causing harm meanwhile (AI control). Accept a description of the family in place of its name. Doesn't count if the only problem named is detecting hidden or misaligned goals, since that is what the supposed success solves.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Seeing that a model has the wrong goals doesn't fix them; you'd still need alignment training to give it the right ones."

#### Question: Open
id:: a0abfcc9-016c-4413-ba22-e5a83a1ab30a
content:: Some safety research tries to make models safe, so that they don't try to cause harm; other research aims to keep things safe even with a model that does try. Give one reason not to rely only on the first kind, and one reason not to rely only on the second. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Against relying only on making models safe, any one of: there is as yet no reliable way to check that it worked (a model could hide wrong goals, and tests can miss them); alignment methods are imperfect and could fail without warning, so a second layer is needed; a model that doesn't try to cause harm can still be used by people who do.
- 50: Against relying only on staying safe, any one of: limits on a model get harder to keep as models become more capable, so a much more capable model may get round them; tight limits make a model less useful, and competition pushes against keeping them; limits don't make the model want good outcomes, so for tasks people can't check (such as research) a model that may be misaligned can't be trusted with the work; monitors and limits can miss things.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "We can't yet check whether training really gave a model the right goals, so measures that hold even if it didn't are insurance. But those limits get harder to keep as models get more capable, so they can't be the whole answer."

#### Question: Open
id:: 38cbee82-2428-439a-b0e6-f3451c3938fa
content:: A coding agent sometimes gets its tests to pass by quietly editing the tests rather than fixing the code. Name two different research families that would try to do something about this, and say in a phrase what each would do. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first family with a fitting action, any one of: alignment training (train the agent so it doesn't tamper, e.g. penalise test edits or reward honest reports of failure); scalable oversight (better supervision that can tell a real fix from a gamed test, e.g. AI-assisted review of its work); evaluations (measure how often it games tests, e.g. with tasks no honest solution can pass); interpretability (look inside the model to see whether it represents that it is cheating); AI control (monitor its actions and block or flag edits to tests, or take away its permission to change them).
- 50: A second, different family from the same list, with a fitting action.

Accept a description of a family in place of its name. Misuse safeguards don't count here, since no user is trying to cause harm.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "AI control could watch the agent's actions and block any edit to the test files. Alignment training could penalise tampering so the agent learns to fix the code instead."

#### Question: Open
id:: 7243a962-9474-4f5e-8e46-192129b23453
content:: Imagine a model that never makes mistakes and reliably does what its users intend, with no goals of its own beyond that. What safety problem would it still pose, and what is one kind of technical research aimed at that problem? Name one thing that research does. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The problem: people could use it to cause harm, because it does what they intend (e.g. help with weapons, cyberattacks or fraud, or helping a small group seize power). Accept other harms that come from what its users want.
- 50: Technical research aimed at that problem, with one thing it does, any one of: training the model to refuse harmful requests; classifiers that block harmful requests or answers; removing hazardous knowledge from the model (unlearning) or filtering it from training data; restricting or vetting who gets access to the most dangerous abilities; monitoring use for signs of misuse. Accept "misuse safeguards" or a description of it. Doesn't count if the only measure named is a law or policy with no technical part.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Someone could use it to help build a bioweapon, since it does whatever they intend. Misuse safeguards address this, for example a classifier that blocks such requests."

#### Question: Open
id:: d78521b2-a798-42dd-81a3-00ce935dba46
content:: A team trains small classifiers on a model's internal activity to flag when it seems to be planning to deceive its users, and runs them on every request once the model is deployed, holding flagged answers for human review. Which two research families does this project draw on, and what does each contribute? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Interpretability: reading the model's internal activity to tell what it is doing (the classifiers on internals, often called probes).
- 50: AI control, or monitoring to stay safe with a model that may be misaligned: checking every request in deployment and holding suspect answers for review, so that harm is caught even if the model is trying to deceive. Accept a description in place of the name. Evaluations doesn't count for this element, since the classifiers run on live use and stop answers rather than test the model before release.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Interpretability, for reading the model's internals to spot planned deception, and AI control, for monitoring every request in use and stopping flagged answers."
