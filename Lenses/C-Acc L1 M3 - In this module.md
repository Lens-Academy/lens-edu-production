---
id: 'ca0fc31b-5e51-42e8-a41a-c95f768f6e8f'
title: "In this module"
tldr: "What makes safe advanced AI a difficult problem? This unit looks at asymmetries in capabilities and risks, at problems we can anticipate in theory, such as instrumental convergence and Goodhart's law, and at problems found in existing systems, such as alignment faking and emergent misalignment."
reading_minutes: 7
tutor_minutes: 0
tags:
  - wip
---
%% Text from intros.docx (21 Dec 2026). %%

#### Text
content::
When people say that making advanced AI safe is a difficult problem, what exactly do they mean? What do we already know about the problem that makes us call it difficult?

This is what we want to explore in Unit 3. We will approach this question from three angles:

- asymmetries in both capabilities and risks,

- difficulties we can anticipate through theoretical reasoning,

- problems we have discovered empirically.

\## 3.1 Asymmetries in capabilities and risks

There are many asymmetries we need to account for when thinking about AI safety, both in capabilities and in risks.

This is a relatively short section (23 minutes), with four materials: a conceptual text on the advantages of digital agents, two materials that help us build intuitions around these advantages, and a short video on asymmetries in risks.

We start with a text by Nick Bostrom (8 minutes). What advantages can digital agents have over biological agents simply because of the nature of the systems we are building? Bostrom identifies quite a few: processing speed, computational capacity, the ability to share memories directly, and the absence of some of the limitations humans face when coordinating towards a common goal.

Bostrom wrote about these things in the 2010s, before we had the AI systems we have today. Some of these advantages, such as the ability of AI agents to coordinate effectively, are something we can now study empirically.

It might be difficult to appreciate the implications of some of Bostrom's observations just by reading about them. So, in the next two materials, we take one of these asymmetries (processing speed) and try to build an intuition around it. In a one-minute video, Robert Miles invites us to think about how we perceive plants. Andrew Critch and Adam Magyar explore what we can learn from watching slow-motion videos (12 minutes).

We then look at another kind of asymmetry. In a two-minute video, Robert Miles explains why the relationship between offensive and defensive capabilities is so different for biological and cybersecurity risks.

We want you to start noticing these asymmetries. There are many of them, and they arise at very different levels. Sometimes they make our existing intuitions about intelligence or risks unreliable. This is one reason why we expect to encounter problems we haven't anticipated.

\## 3.2 Fundamental difficulties

What problems can we predict even before we build the systems we expect to encounter them in?

This is the longest of the three sections (1 hour 25 minutes). It contains five readings and one video. Most readings take between 6 and 13 minutes, with a longer, 30-minute reading on Goodhart's law. You might want to allow some extra time to think through the arguments.

We open this section with a short excerpt from Jeremy Gillen and Peter Barnett's work (6 minutes). Why do some researchers believe that making advanced AI safe requires fundamental breakthroughs? What makes them think that what we currently know might not be enough, even in principle?

If you explored Levels 2 and 3 of the previous units, you are already familiar with the orthogonality thesis and instrumental convergence. Here, we go into more detail.

For the orthogonality thesis, we selected a text that formalises the concept (13 minutes). We removed most of the maths, but we want you to see how precisely we can formulate this idea and what it means in computational terms.

With instrumental convergence, we look at a slightly different question. If we don't know what goals an AI system will pursue, why do we still expect certain dangerous behaviours to arise? Robert Miles explains how we can reason about this and what these behaviours might look like in a 14-minute video.

We also look at Goodhart's law. Yudkowsky's 2017 essay *Goodhart's Curse* (10 minutes) helps us understand why optimisation becomes a problem when we have an imperfect representation of what we value. In Manheim and Garrabrant's 2018 paper (30 minutes), we see that what we commonly call Goodhart's law actually covers several mathematically different problems.

We finish with Nate Soares's 2022 essay on capabilities generalisation and the sharp left turn (12 minutes). You might remember an excerpt from it in one of our Week 1 cases. Here, we want you to understand what Soares considers the central alignment problem, why solving it would constitute substantial progress, and what problems would still remain.

Notice when some of these texts were written. Many of the arguments predate the current generation of AI systems.

Some of the problems described in these texts have already been observed empirically. Some concern systems we haven't built yet. For others, we are still figuring out what exactly we would need to measure and how to measure it.

What's particularly interesting here is how much we can say about the problems we expect to face without knowing how to solve them.

\## 3.3 Challenges we face

Now we look at the problem from the other direction. What have we learned about AI safety by studying the systems we have already built?

This section takes 44 minutes and contains three materials, each introducing a different empirically observed phenomenon: alignment faking (2024, 11 minutes), emergent misalignment (2025, 5 minutes), and goal misgeneralisation (2022, 28 minutes).

We can observe a model changing its behaviour depending on whether it expects its responses to be used for training. We can fine-tune a model on a very narrow task and see undesirable behaviour emerge in seemingly unrelated domains. We can observe a system retaining its capabilities outside its training distribution while pursuing the wrong goal.

Some of these phenomena were anticipated. Some were not predicted in the specific form in which we encountered them. In this section, we look at how they were discovered, what we know about them, and how we study them.

And here we have another difficulty. We can observe a phenomenon, reproduce it, and still have a very limited understanding of why it occurs. We don't necessarily know which properties of the systems we build are responsible for it. We would like to understand these causal relationships well enough to develop interventions that work reliably across different models and conditions. We are still quite far from having that level of understanding for many of the problems we observe.

\## What we want you to take away

Sometimes we call a problem difficult because there are many steps between where we are and where we want to be. Sometimes we call it difficult because we haven't yet spent enough time figuring out how to solve it.

When we talk about the difficulty of AI safety, we mean something more specific.

We can reason from first principles and identify problems we expect to encounter, as we do with instrumental convergence or Goodhart's law. We also have reasons to believe that we haven't anticipated all the problems, given the many asymmetries we need to account for.

And when we build and study AI systems, we see some of the problems we predicted. We also discover new ones. Sometimes we can reliably reproduce a problem without being able to explain why it occurs.

As we discussed in previous units, there is no consensus on how to approach AI safety. But even if you subscribe to one particular approach, there is no complete list of steps you can follow and be confident that, once you've completed them, the problem is solved.

Of course, we haven't covered all the relevant asymmetries, all the problems we can theoretically anticipate, or all the problems we have discovered empirically. We selected a few examples of each. There is much more to explore in Levels 2 and 3.

What we want you to get from Level 1 is an intuition for this particular kind of difficulty. When someone tells you that making advanced AI safe is difficult, you should have some concrete ideas about what makes it difficult, what we already know about the problem, and why we expect there to be more to it than we currently understand.

This is what we mean by understanding the problem.
