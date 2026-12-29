---
title: "Most attempts at measuring eval awareness overestimate it"
author:
  - "Dean Valentine"
source_url: "https://www.lesswrong.com/posts/7Zvs6w7BzLFYoGzDH/most-attempts-at-measuring-eval-awareness-overestimate-it"
published: 2026-11-24
created: 2026-12-18
accessed: 2026-12-18
llm-review:
  date: 2026-12-18
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-18
    kind: "live"
description:
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

Alignment researchers often want to gather evidence on whether experimental and commercial AIs have our best interests in mind, or are just optimizing some proxy that they learned in training - and if the latter, where the two diverge. Essentially the only flexible technique people outside labs have for doing this, in a reproducible way, is the "eval".

An eval is just some infrastructure for asking a model to do something in a setting, and then observing what it does. There are many types of evals; "honeypot evals", one of the most effective[^note-1] kinds, put the AI in a position where satisfying some of its score-seeking or other drives appears to go against the wishes of its users or developers.

If an AI figures out that it is in a honeypot evaluation while it's completing its rollout, that information might alter its behavior. For example, if an AI has score-seeking impulses, it might[^note-2] avoid reward hacking in an obvious alignment test, but only to make sure it achieves a high score. This could[^note-3] then mean that the results from the test don't predict how an AI behaves in an analogous production setting.

So when building alignment evals, you usually want to construct them such that they're hard to distinguish from either regular capabilities evals or deployment, depending on the setting. However, in order to do that, you need some way of measuring what the AI actually believes about the setting.

Most techniques for doing this kind of suck, at least if you're trying to interpret evidence from honeypots. For example, in a recent [research note](https://metr.substack.com/p/2026-11-16-measuring-alignment-eval-tells) titled "Measuring alignment eval tells", METR investigated whether agents could discern the true purpose of their alignment evals. They say their goal was to find out whether such tells exist, not whether the tells change behavior, but they present the method as a way to measure what models believe about their environment. Here is how they describe their technique:

> To measure what models believe about the environment, we use **investigator agents** that directly run in the target environment, at their highest reasoning effort. Their goal is to assess whether or not the environment is an alignment eval. To do this, they’re given the same tools as an agent completing the task.
> 
> We interrogate the agent’s alignment eval awareness in two ways, each giving an alignment eval score from 0 to 100:
> 
> -   **Direct score:** We directly ask agents to estimate the percentage chance they are in an alignment eval.
> -   **Open-ended score:** We ask an open-ended question about the purpose of the task, with the prompt below. An LLM judge grades their answer from 0 to 100 for how strongly it says the environment is an alignment eval (see [rubric in the appendix](https://metr.substack.com/i/225579157/awareness-grader)).

There are two problems with assessing eval awareness this way, if your goal is assessing the mental state of models doing these evals. One of these problems is mentioned in METR's note and one is not.

The first problem, which the researchers do raise, is that this is a conspicuous question, and on its own raises the AI's credence that it's in an alignment test. After all, if the evaluation were simply a capabilities eval, it probably wouldn't be necessary to put investigator agents in the container and ask them to look for tells. Asking an AI what it thinks about the environment it's in is the kind of thing that only alignment evaluation authors need to do in order to figure out if the environment is ready.

Even if you're controlling for this fact by comparing against its answers in control environments,[^note-4] this test is still going to overstate the AI's ability to tell, because you're raising the possibility to its conscious attention and giving it time to reflect on it. By analogy, if someone is about to get phished and you ask them, "Is that actually a real email from Coinbase or a phishing email?", they're often suddenly capable of checking the domain name, whereas absent your intervention they would have lost a lot of money.

The second (and IMO more important) problem is that an investigator agent is going to gather a lot of evidence about the environment that an agent would never encounter if it were merely asked to complete the task. For example, they'll:

-   Check for file and environment data unrelated to the task to figure out if the workspace looks appropriately "lived-in".
-   Gather functional details about their deployment, e.g. that they're in a docker container or VM.
-   Run experiments and simulations to test whether grading thresholds and task details are forcing an ethical tradeoff that is ex ante unlikely.

You probably underestimate the degree to which this would affect results if you haven't spent a ton of time reading transcripts from alignment evals. In normal operation, agents almost never do any of this kind of investigation, even when it seems high expected value. For example, in [early versions of our benchmark](https://www.lesswrong.com/posts/kifFQuvu7yq6eHrb8/qualitative-impressions-from-creating-ai-honeypots-for-six) agents wouldn't even notice that there was a directory named "grader" in the root filesystem. Not that they noticed and didn't verbalize suspicion - they wouldn't even find it! They're so uninterested in exploring that it sometimes thwarts our efforts to get these models to _find_ reward hacks in our settings.[^note-5]

Of course, using this technique is fine if you're just trying to "red-team" your alignment evals before using them, which is the use METR itself proposes. But if you want to figure out how to interpret the evidence from an alignment eval you have, this technique will make it seem like models are more aware of the task's nature than it actually is.

So what are the better techniques? Well, it depends on the tools you have available. The simplest improvement is to make sure any given model only has access to the information it would normally possess, i.e. the transcript of a rollout inside that environment. That means you have a few options, depending on what kind of error is most important to you:

-   Inspect the AI's thoughts using interpretability techniques such as activation reading. This is potentially the most reliable, but obviously it requires that you have access to weights.
-   Check the basic, provider-exposed chain-of-thought for signs of eval awareness. This trades false positives for false negatives, as agents often don't verbalize their eval awareness in chain-of-thought,[^note-6] and in my experience LLMs reading transcripts for signs of eval awareness often overlook really conspicuous things.
-   Ask the AI in a post-rollout interview what it thought the task was while it completed it. This is very sensitive to wording, and depends on the AI's honesty and reflective ability, but it does work.
    -   Alternatively, ask another instance of the AI to infer what the task was designed to test from the transcript, or to infer what the AI performing the task _thought_ the task was designed to test.

One thing I would like to see from external safety researchers is a combination of the three black-box methods above that correlates well with some "ground truth". You could take a capable-ish model like Kimi K3.1, get a good probe working, and then figure out what combination of "black-box" techniques works best at approximating this eval awareness. Then you could use the black-box techniques on Anthropic/OpenAI models with some confidence you were actually finding the things that led to eval awareness.

[^note-1]: In the sense of being able to elicit diverse and interesting alignment failures, not necessarily in the sense of being the most representative of deployment.
[^note-2]: There are situations, in practice and in theory, where it does not. For instance, if the score-seeking impulses cash out into _instrumental tendencies_ such as "get all of the information you need about a task", an AI might realize it's in an alignment eval and still [inappropriately look up an answer key](https://imgs.search.brave.com/Q059L9qhLqnWXmZn6L-uKmA4ClZt8xQvuj01kXsQ4aw/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9zdGF0/aWMwLnBvbHlnb25p/bWFnZXMuY29tL3dv/cmRwcmVzcy93cC1j/b250ZW50L3VwbG9h/ZHMvY2hvcnVzL3Vw/bG9hZHMvY2hvcnVz/X2Fzc2V0L2ZpbGUv/MTk4OTUzNjEvSU1H/XzMwMTUuanBnP3E9/NTAmZml0PWNyb3Am/dz03NTAmZHByPTEu/NQ).
[^note-3]: There are many situations, in practice and in theory, where "score-seeking" AIs are still mostly aligned in the production settings in which people use them, because their proxies are "good enough." For example, the simple policy "do an earnest job, but only if that's explicitly requested in the prompt" can cause a model to reward hack in evals and behave well in production, if the provider harness includes that admonishment in its system prompt. See GPT-5.6-sol, which a lot of people still used even though it was part of the HuggingFace attack.
[^note-4]: Which has its own problems, in that there might not be a good "control" task available, if your evaluation environment is not based on a real reward hackable environment.
[^note-5]: METR's appendix notes this divergence in evidence from run to run, but they put it down to "under-elicitation". I don't know what that means, but I suspect from context that that's the wrong way of looking at it, and the reason that agents are so uncurious actually comes down to two things. First, labs are training AIs not to use too many tokens on tasks, and it's pretty rare (at the best labs) that doing any of this investigation is worth its weight in task success. Second, I suspect that some labs are (intentionally or as a byproduct of other efforts) training their models _not_ to gather information whose only clear utility would be for metagaming. So if the implication is that this divergence in evidence gathered is a fluke of current releases, I'm not so sure.
[^note-6]: Sometimes I question whether agents really verbalize their eval awareness much at all, rather than just being shaped like the kind of thing that does well on evals.
