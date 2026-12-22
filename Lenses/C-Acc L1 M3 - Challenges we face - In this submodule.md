---
id: '4ce0589e-e869-4751-8453-1981230d5294'
title: "In this submodule"
tldr: "Three materials (44 minutes) on problems found in existing systems: alignment faking, emergent misalignment and goal misgeneralisation. We can reproduce some of them without knowing why they happen."
reading_minutes: 1
tutor_minutes: 0
tags:
  - wip
---
%% Text from intros.docx (21 Dec 2026). %%

#### Text
content::
Now we look at the problem from the other direction. What have we learned about AI safety by studying the systems we have already built?

This submodule takes 44 minutes and contains three materials, each introducing a different empirically observed phenomenon: alignment faking (2024, 11 minutes), emergent misalignment (2025, 5 minutes), and goal misgeneralisation (2022, 28 minutes).

We can observe a model changing its behaviour depending on whether it expects its responses to be used for training. We can fine-tune a model on a very narrow task and see undesirable behaviour emerge in seemingly unrelated domains. We can observe a system retaining its capabilities outside its training distribution while pursuing the wrong goal.

Some of these phenomena were anticipated. Some were not predicted in the specific form in which we encountered them. In this submodule, we look at how they were discovered, what we know about them, and how we study them.

And here we have another difficulty. We can observe a phenomenon, reproduce it, and still have a very limited understanding of why it occurs. We don't necessarily know which properties of the systems we build are responsible for it. We would like to understand these causal relationships well enough to develop interventions that work reliably across different models and conditions. We are still quite far from having that level of understanding for many of the problems we observe.
