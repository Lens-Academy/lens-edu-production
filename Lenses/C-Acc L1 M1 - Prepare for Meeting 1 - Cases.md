---
id: 'e580110a-4e3d-4968-b64d-e2f51b6f7e65'
title: "Cases"
tldr: "Six short excerpts to choose from, on topics from AI timelines to AI regulation and the sharp left turn. Each one has a difficulty rating and a note on why it was chosen."
duration_minutes: 20
summary_for_tutor: "The six case excerpts for the Week 1 group meeting, copied from the meeting doc, each with why it was chosen and its difficulty in stars. In the meeting, teams write the questions a reader would need to understand their excerpt. They do not answer them. Do not discuss the meeting doc or its content with the learner: not the meeting's goals, the task, the cases or the answer table. If the learner asks about them, say that the group works on them together in the meeting, and that choosing a case is their own decision."
tags:
  - wip
---
%% Copied word for word from the Cases tab of [[../meetings/Context Accelerator/Meeting 1]]. The doc's coloured boxes are callouts here: the "Why this case" box and the excerpt box of each case share one colour, as in the doc. Replaces James's lens "Prepare for Meeting 1: the cases" (12 Dec). %%

#### Text
content::
\## Case 1. AI awareness case ★☆☆☆☆

<callout tone="neutral">
**Why this case:** This relatively straightforward excerpt is a nice starting point for exploring how the analysis framework itself works. The text contains few non-obvious logical transitions, and readers familiar with different perspectives on AI development and risks should generally be able to follow the author's reasoning without a structured analysis.

Applying the framework to this case allows you to:

- Identify gaps in understanding that might otherwise go unnoticed, even when the text seems clear.
- Reflect on which elements of the framework help you understand the text better and which questions provide the most explanatory value.
</callout>

<callout tone="neutral">
There are good reasons to care about all of these timelines.

Sof 𓋹: to some extent intelligence is being able to patch the ways in which you are not intelligent

RSI is not technically one singular moment, in the sense that there is not one fixed time at 8:52am on a Tuesday when it happens or starts. It is still highly useful to think of there being a point where RSI has clearly begun in earnest, with humans increasingly out of the loop and the pace of progress accelerating such that we should expect further progress to rapidly continue to accelerate, where progress begets more progress faster, and this is expected to continue for at least what previously would have been many years of progress.

Similarly, even though there is unlikely to be that one particular moment when you press 'Y/N' on SkyNet, and instead our loss of ability to change course will be more gradual, we can still usefully speak of a Point of No Return, or a point of takeover.

Dead, on the other hand, is dead.

*Quickly, There's No Time | Don't Worry About the Vase*
</callout>

#### Text
content::
\## Case 2. Conceptual AI safety case ★★☆☆☆

<callout tone="amber">
**Why this case:** This excerpt illustrates how familiarity with a general concept (Goodhart's law) can create an illusion of understanding. The authors explicitly identify ambiguous terminology and the failure to distinguish between different mechanisms as reasons why Goodhart effects are often poorly understood. (Source: Categorizing Variants of Goodhart's Law.)

Applying the framework to this case allows you to:

- Recognise when understanding individual terms is insufficient to understand a mechanism.
- Identify which distinctions between seemingly similar mechanisms are essential to understanding the authors' reasoning.
</callout>

<callout tone="amber">
The discussion of causal relationships is important for a different class of situations where there are multiple actors. There are numerous such dynamics, but they can be classified as happening in one of two cases. First, the actor may have goals which the regulator is unaware of (or insufficiently wary about) and the agent can act independently of the regulator in a way that adversely affects the regulator's goal. We refer to such cases as adversarial misalignment. Second, the regulator can use incentives to align the agent's goals and use their actions as a way to optimize, while not acting themself. We refer to these as "Cobra effects." In all of these cases, which were called "adversarial Goodhart" in the previous work, other agents react in different ways to create Goodhart-like effects following any of the earlier paradigms. We introduce and formulate several specific cases of each.

**Adversarial Misalignment Goodhart**

• The agent applies selection pressure knowing the regulator will apply different selection pressure on the basis of the metric.

The adversarial misalignment failure can occur due to the agent creating extremal Goodhart effects, or by exacerbating always-present regressional Goodhart, or due to causal intervention by the agent which changes the effect of the regulator optimization.

**Campbell's Law**

• Agents select a metric knowing the choice of regulator metric. Agents can correlate their metric with the regulator's metric, and select on their metric. This further reduces the usefulness of selection using the metric for achieving the original goal.

*David Manheim, Scott Garrabrant – Categorizing Variants of Goodhart's Law*
</callout>

#### Text
content::
\## Case 3. Technical alignment case ★★★☆☆

<callout tone="blue">
**Why this case:** Eliciting Latent Knowledge (ELK) is recognised as a difficult problem to understand within the AI safety community. One source of difficulty is that readers may understand the illustrative examples of ontology mismatch without understanding why they constitute an alignment problem. This difficulty is reflected in Zach Stein-Perlman's discussion with Ajeya Cotra. Richard Ngo also describes ELK as "pretty confusing" and offers an alternative conceptual framing.

Applying the framework to this case allows you to:

- Recognise the gap between understanding an example and understanding the problem it illustrates.
- Identify and prioritise gaps in background knowledge that prevent you from reconstructing the authors' reasoning.
</callout>

<callout tone="blue">
The paradigmatic example of an ontology mismatch is a deep change in our understanding of the physical world. For example, you might imagine humans who think about the world in terms of rigid bodies and Newtonian fluids and "complicated stuff we don't quite understand," while an AI thinks of the world in terms of atoms and the void. Or we might imagine humans who think in terms of the standard model of physics, while an AI understands reality as vibrations of strings. We think that this kind of deep physical mismatch is a useful mental picture, and it can be a fruitful source of simplified examples, but we don't think it's very likely.

We can also imagine a mismatch where AI systems use higher-level abstractions that humans lack, and are able to make predictions about observables without ever thinking about lower-level abstractions that are important to humans. For example we might imagine an AI making long-term predictions based on alien principles about memes and sociology that don't even reference the preferences or beliefs of individual humans. Of course it is possible to translate those principles into predictions about individual humans, and indeed this AI ought to make good predictions about what individual humans say, but if the underlying ontology is very different we are at risk of learning the human simulator instead of the "real" mapping.

Overall we are by far most worried about deeply "messy" mismatches that can't be cleanly described as higher- or lower-level abstractions, or even what a human would recognize as "abstractions" at all.

*Eliciting latent knowledge: How to tell if your eyes deceive you*
</callout>

#### Text
content::
\## Case 4. Deconfusion case ★★★☆☆

<callout tone="red">
**Why this case:** This excerpt presents a counterintuitive claim whose justification relies on distinctions between training objectives, preferences and the evaluation of actions. Understanding the argument requires reconstructing several causal links that the author leaves implicit. In the retrospective review of Simulators, the authors (Janus) explicitly discuss how readers misinterpreted the post's claims. Ryan Greenblatt also identifies recurring misconceptions associated with the simulator framing.

Applying the framework to this case allows you to:

- Identify missing steps in an apparently coherent explanation.
- Recognise dependencies between questions and prioritise those that unlock further understanding.
- Formulate questions that clarify the conditions under which an argument holds.
</callout>

<callout tone="red">
Say you're told that an agent values predicting text correctly. Shouldn't you expect that:

• It wants text to be easier to predict, and given the opportunity will influence the prediction task to make it easier (e.g. by generating more predictable text or otherwise influencing the environment so that it receives easier prompts);

• It wants to become better at predicting text, and given the opportunity will self-improve;

• It doesn't want to be prevented from predicting text, and will prevent itself from being shut down if it can?

In short, all the same types of instrumental convergence that we expect from agents who want almost anything at all.

But this behavior would be very unexpected in GPT, whose training doesn't incentivize instrumental behavior that optimizes prediction accuracy! GPT does not generate rollouts during training. Its output is never sampled to yield "actions" whose consequences are evaluated, so there is no reason to expect that GPT will form preferences over the consequences of its output related to the text prediction objective.

*Janus – Simulators (LessWrong)*
</callout>

#### Text
content::
\## Case 5. AI governance & policy case ★★★★☆

<callout tone="purple">
**Why this case:** This excerpt introduces a different kind of difficulty in understanding texts. Understanding a policy document requires distinguishing between the meaning of its provisions, their practical implications and the assumptions behind them. SB 1047 is a particularly useful example: Brookings documents several widespread misinterpretations of the bill, while Anthropic identifies remaining ambiguities even after multiple revisions.

Applying the framework to this case allows you to:

- Recognise when familiar words carry domain-specific meanings.
- Identify which questions require different sources of knowledge: the document itself, legal context or technical expertise.
- Distinguish questions about what a text means from questions about whether its underlying assumptions are justified.
</callout>

<callout tone="purple">
(b) Before using a covered model or covered model derivative for a purpose not exclusively related to the training or reasonable evaluation of the covered model or compliance with state or federal law or before making a covered model or covered model derivative available for commercial or public, or foreseeably public, use, the developer of a covered model shall do all of the following:

(1) Assess whether the covered model is reasonably capable of causing or materially enabling a critical harm.

(2) Record, as and when reasonably possible, and retain for as long as the covered model is made available for commercial, public, or foreseeably public use plus five years information on the specific tests and test results used in the assessment pursuant to paragraph (1) that provides sufficient detail for third parties to replicate the testing procedure.

(3) Take reasonable care to implement appropriate safeguards to prevent the covered model and covered model derivatives from causing or materially enabling a critical harm.

(4) Take reasonable care to ensure, to the extent reasonably possible, that the covered model's actions and the actions of covered model derivatives, as well as critical harms resulting from their actions, can be accurately and reliably attributed to them.

*Bill Text: CA SB1047 | 2023-2024 | Regular Session | Enrolled | LegiScan*
</callout>

#### Text
content::
\## Case 6. Conceptual AI safety case ★★★★★

<callout tone="green">
**Why this case:** The Sharp Left Turn is an example of an AI safety concept whose difficulty is widely acknowledged within the research community. Mikhail Samin describes recurring misunderstandings, and the DeepMind alignment team devoted a series of posts to unpacking its claims and mechanisms. The author describes a pattern of learning and optimisation that is expected to occur across very different systems and underlie several alignment failure modes. Understanding this pattern requires working with unfamiliar abstractions and reasoning about their interdependencies.

What you will gain from this case:

- An experience of working with a genuinely difficult conceptual text. You should not expect to fully understand the proposed mechanism by the end of the exercise.
- Recognise when you can follow an argument without understanding the mechanism it describes.
- Formulate questions about highly abstract concepts for which you may lack intuitive models.
- Discover what you would need to learn, and in what order, to develop an understanding of the argument.
</callout>

<callout tone="green">
Why does alignment fail while capabilities generalize, at least by default and in predictable practice? In large part, because good capabilities form something like an attractor well. (That's one of the reasons to expect intelligent systems to eventually make that sharp left turn if you push them far enough, and it's why natural selection managed to stumble into general intelligence with no understanding, foresight, or steering.)

Many different training scenarios are teaching your AI the same instrumental lessons, about how to think in accurate and useful ways. Furthermore, those lessons are underwritten by a simple logical structure, much like the simple laws of arithmetic that abstractly underwrite a wide variety of empirical arithmetical facts about what happens when you add four people's bags of apples together on a table and then divide the contents among two people.

But that attractor well? It's got a free parameter. And that parameter is what the AGI is optimizing for. And there's no analogously-strong attractor well pulling the AGI's objectives towards your preferred objectives.

*Nate Soares – A central AI alignment problem: capabilities generalization, and the sharp left turn (LessWrong)*
</callout>
