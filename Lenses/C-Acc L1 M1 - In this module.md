---
id: 'c954d188-f3b2-489e-b069-d150a79c4a59'
title: "In this module"
tldr: "AI safety is a pre-paradigmatic field: researchers disagree on its most basic questions. This unit looks at what that means, at three doctrines on the future of AI, and at how views differ on scaling laws, recursive self-improvement and AI timelines. You do not need a position on every disagreement, but you need to be able to navigate them."
reading_minutes: 10
tutor_minutes: 0
tags:
  - wip
---
%% Text from intros.docx (21 Dec 2026). %%

#### Text
content::
There is one thing about AI safety that we want you to understand before we start exploring the field: **AI safety is a pre-paradigmatic field.**

This means much more than the fact that people disagree. We don't have a consensus on some of the most fundamental questions in the field. What does it mean for AI to be safe? What exactly are the risks? What are we trying to build? What are we actually building, and how does it work?

The lack of consensus shapes almost every aspect of AI safety: how we formulate problems, how we prioritise solutions, how we interpret research results, and even how the ecosystem itself works.

And this has very practical consequences for you as someone who wants to contribute to AI safety.

AI safety is also an enormous and incredibly diverse field. We couldn't possibly cover the full diversity of existing views in this course, and we haven't set ourselves that goal. What we want to do is help you develop the tools to navigate this diversity yourself.

In this unit, we will first explore what it means to work in a pre-paradigmatic field and look at some of the major perspectives on AI and its risks. Then we will take three widely discussed topics: scaling laws, recursive self-improvement, and AI timelines. And look at how the diversity of views manifests itself in each of them.

\## 1.1 Perspectives and disagreements

This submodule contains two readings (36 minutes in total).

We start by explaining what the pre-paradigmatic nature of AI safety means in practice. What makes accumulating scientific knowledge in this field difficult? What kinds of methodological problems do we face? What is already being done to address them and help the field become more mature?

We also look at how researchers navigate disagreements. We have included some real examples of discussions between AI safety researchers. If you explore them, pay attention to how much effort goes into understanding what another person actually believes, identifying the assumptions behind their reasoning, and figuring out where the disagreement comes from.

Then we introduce a useful classification of existing views on how radically AI could reshape human civilisation. In their 2025 paper *The Three Main Doctrines on the Future of AI*, researchers from Conjecture and ControlAI identify three broad perspectives: the dominance doctrine, the extinction doctrine, and the replacement doctrine.

Of course, this classification is imperfect. But it gives us a useful structure for exploring the diversity of views.

We finish with three examples of reasoning associated with these doctrines, so you can see what these perspectives look like in actual arguments.

\## 1.2 Scaling laws

This submodule is one reading (10 minutes).

We assume you are already somewhat familiar with the concept of scaling laws. If you are not, there is an expandable section called *What are scaling laws, anyway?*

What we are interested in here is the broader context. How has the discovery of scaling laws influenced investment decisions, expectations about future AI capabilities, and our understanding of AI risks?

Think about how different the AI race might have looked if we hadn't discovered these empirical regularities. Having a relatively predictable way of improving model performance has had enormous consequences for the development of AI.

But what exactly can we predict using scaling laws? And how much can we infer from them?

We explore four claims:

- Different architectures can scale in different ways.

- The quality of data is not synonymous with its usefulness.

- Inference-time compute has emerged as an independent driver of performance improvements.

- Scaling laws do not predict all metrics with equal accuracy.

We also look at the question of where scaling laws come from in the first place. Some proposed explanations suggest that certain scaling regularities could arise from statistical properties of data, even without the emergence of the sophisticated capabilities we observe in modern AI systems.

Understanding why these regularities exist matters when we try to reason about what else they can predict.

We want you to develop a more nuanced intuition about scaling laws: where they are powerful predictors, where their predictive power is limited, and where the conclusions people draw from them go beyond what the evidence establishes.

\## 1.3 RSI and intelligence explosion

This submodule is one reading (14 minutes).

Recursive self-improvement is another concept that has received a great deal of attention, especially in discussions about the automation of AI research.

How feasible is it? Under what conditions could it lead to an intelligence explosion? What kinds of risks might follow?

Interestingly, people with quite different perspectives on the future of AI can agree that recursive self-improvement presents a serious risk. They can still arrive at very different conclusions about what we should do about it.

We introduce some of the terminology you need to reason about these questions and explore how different authors think about the phenomenon, its feasibility, and its implications.

Again, we are interested in both the phenomenon itself and the role it plays in people's reasoning about the future of AI.

\## 1.4 AI timelines

This submodule is one reading (22 minutes).

AI timelines are a particularly contentious topic. People disagree substantially about when we should expect different AI capabilities, how to make these predictions, and what evidence should influence them.

We explore this topic largely through Zvi Mowshowitz's work, which we found to be a useful way of bringing together different perspectives and arguments.

Pay attention to what contemporary expectations about AI timelines look like, what evidence people use to form them, and what causes them to update their beliefs.

People in AI safety do change their minds, sometimes quite substantially. Being willing to update your beliefs is a strength, and you will see many examples of people doing exactly that.

Scaling laws, recursive self-improvement, and AI timelines are just three examples of topics that play an important role in reasoning about AI risks. They are certainly not the only ones. Depending on which doctrine or research tradition you are looking at, very different questions might be central.

We chose these examples to give you a sense of what the diversity of views we discussed in 1.1 looks like when people reason about specific phenomena.

\## A note on the examples we use throughout this course

There is an important distinction we want you to keep in mind throughout the course: **our examples illustrate what is possible in AI safety. They do not necessarily illustrate what is typical.**

When we use a particular researcher, argument, research agenda, or organisation as an example, it is often because we found it particularly useful for explaining something. It doesn't necessarily mean that this example is more important, more representative, or more widely accepted than others.

You might notice that some perspectives are underrepresented in the course. Sometimes this is simply because we couldn't find a way to incorporate them into the existing narrative without making the materials substantially longer or more complicated.

We have included links to further materials wherever we could, and you will find much more information about the diversity of views in Levels 2 and 3. Even there, you may not find everything relevant to the specific work you want to do.

So when you encounter something in this course, treat it as an example of something that exists in the field. Don't assume that things we haven't covered are unusual, unimportant, or outside the scope of AI safety.

And keep in mind that this diversity is not static. People update their beliefs, new arguments emerge, and what was considered a mainstream or sceptical position a few years ago may be perceived very differently today. We will return to this in Unit 2.

\## What we want you to take away

It would be convenient if we could explain how transformers work, teach you a few fundamental facts about AI, and then derive from those facts what the risks are and how we should address them.

Unfortunately, we don't have that kind of understanding yet. Knowing how a transformer works does not give us a complete causal account of how advanced AI might lead to catastrophic outcomes.

There is substantial work being done to make AI safety a more mature scientific field. This is itself something you can contribute to. But it is a long process, and we are still far from having a shared foundation of knowledge that everyone in the field can rely on.

One common expectation when joining a new field is that people already know what needs to be done, and your task is to acquire the necessary skills and start contributing.

In AI safety, figuring out whether the work you are about to do makes sense is itself part of the work. And this applies not only to researchers. Whether you are working in policy, operations, science communication, or any other area of AI safety, you should be able to articulate why you expect your work to be useful and what assumptions this expectation depends on.

This doesn't mean you need to have answers to all the fundamental questions.

It is perfectly fine to say: I've explored the reasoning of several researchers, I find this particular line of reasoning convincing enough to act on, and these are the assumptions I'm currently making. There are still many things I don't know.

Some people even recommend that newcomers deliberately avoid forming strong opinions for a while. There is a lot to learn, and keeping your position open while exploring different arguments and gaining first-hand experience can be very valuable.

**You don't need to have a strong position on every major disagreement in AI safety. But you do need to be able to navigate those disagreements.**

This also explains what this course does and doesn't teach you. For example, we are not teaching you how to pitch AI safety to policymakers, how to persuade AI sceptics, or how to run an AI awareness campaign. If this is the kind of work you want to do, you will need to acquire additional, more specific knowledge and skills.

In a pre-paradigmatic field, much of the knowledge you need depends on the particular problem you are working on and the assumptions behind your approach. There is less shared knowledge that you can simply take for granted across different areas of the field.

What we are trying to give you, especially in Level 1, is a set of meta-level tools: how to navigate the diversity of views, how to make sense of new information, how to identify relevant assumptions, and how to reason about the potential impact of your work.

We cannot give you a recipe that guarantees your work will have a positive impact. What we can do is help you develop the context and the reasoning skills you need to decide which next step makes sense for you, take that step, and update based on what you learn.

This is what joining a pre-paradigmatic field looks like in practice.

And this is what the whole of Level 1 is about: learning to navigate a young, incredibly active, rapidly developing, pre-paradigmatic field. This unit is where we begin.
