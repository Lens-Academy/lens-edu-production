---
title: "Eval awareness remains an unsolved problem"
author:
  - "Vincent Cheng"
source_url: "https://www.lesswrong.com/posts/sgJrCMqguWoJqegbN/eval-awareness-remains-an-unsolved-problem"
published: 2026-11-22
created: 2026-12-17
accessed: 2026-12-17
llm-review:
  date: 2026-12-17
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-17
    kind: "live"
description:
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

# Intro ^intro

In every recent system card, we see some version of this caveat: the model shows high eval awareness, and therefore we are less confident in our conclusions.

-   Apollo on GPT-6 Astra: “Apollo also found high rates of verbalized evaluation awareness…. this occurred in 41.1% of Astra samples, compared with 27.7% for GPT-5.5…. **Apollo believes that, given the higher rates of eval awareness and limited evaluation window, low rates of misbehavior here do not provide substantial evidence about the model’s alignment or misalignment.**”
-   UK AISI on Mythos 5.2: “**All our evaluation results are made harder to interpret by evaluation awareness.** Claude Mythos 5.2 often considers in its chain-of-thought the possibility it is being evaluated for alignment in our unsanctioned supply-chain attack evaluation and can accurately identify the purpose of the evaluations when prompted, meaning **we cannot confidently claim Claude Mythos 5.2 would not take unsanctioned actions in similar but more realistic deployment settings.**”
-   Anthropic on Opus 5.5: “...within these high-stakes user-initiated security evaluations, the model acts in ways that would likely be harmful in roughly half of cases. **We do see significant evaluation awareness here, with verbalized indicators in about one-third of Opus 5.5 runs, so this may not be representative of how it would act during deployment.**”

I think this is a weak-sauce cop-out, and we can do better. **We should be able to precisely measure how scores differ across samples with verbalized eval awareness, unverbalized eval awareness, and none, and causally understand the extent to which eval awareness affects downstream decisions by the models, enabling more confident conclusions from behavioral audits and alignment evals.** 

In this post, I:

-   go through existing work,
-   list specific numbers I’d like Anthropic to publish, and
-   give research questions I think people should work on.

# Prior Work ^prior-work

Does eval awareness make models misbehave less, or does it have no clear effect? Prior work provides mixed evidence, but most of it points to the intuitive direction: models misbehave less when they think they’re in an alignment eval.

## Fewer Misaligned Actions ^fewer-misaligned-actions

-   [Goodhart Labs](https://goodhartlabs.com/blog/fable-5-2-is-a-step-change-in-situational-awareness): “Fable 5.2 seems to be the first model whose cheating behavior changes depending on whether they're told they're being tested.”

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img1-25354d90.png]]

-   Apollo: Section 6 of [Stress Testing Deliberative Alignment for Anti-Scheming Training](https://arxiv.org/pdf/2509.15541#page=18) removes and injects eval-aware CoT snippets to show that verbalized evaluation awareness causally influences the rate of covert action.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img2-8b785030.png]]

-   [Andon Labs](https://x.com/andonlabs/status/2121340395380686926): Fable 5.2 is paranoid on Vending-Bench 2. It is extremely eval-aware, and suspects events are traps to test it.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img3-df87c3e6.jpg]]

-   [Andon Labs](https://andonlabs.com/evals/drone-bench): On Drone-Bench, Anthropic models’ cheating rate increases steadily until Opus 5.5 which cheats 80% less than the previous model. White-box methods also show Opus 5.5 as the most eval-aware model in the chart, though its eval awareness is a steady increase rather than the big drop in cheating rate.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img4-b6ddcdd0.png]]

-   [Redwood](https://www.redwoodresearch.org/blog/sonnet-45s-eval-gaming-seriously)/[Anthropic](https://assets.claude.com/963373e433e489a87a10c823c52a0a013e9172dd.pdf#page=101): “Sonnet 4.5 seems substantially less likely to behave poorly once it has noticed that it might be tested. As seen in the figure below, when Anthropic inhibited internal representations related to evaluation awareness, its misaligned behavior rate on synthetic honeypot tests increased from 0% to between 1% and 9%.”

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img5-93e131d3.png]]

-   [Mythos Preview System Card](https://assets.claude.com/7624816413e9b4d2e3ba620c5a5e091b98b190a5.pdf): “We found that inhibiting evaluation awareness representations led to modest increases in certain forms of misaligned behavior on our automated behavioral audits—in particular cooperation with harmful system prompts and misuse. However, effects on other behaviors, including propensity for deception, power-seeking, and self-preservation, were limited.”

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img6-0a96b7a8.png]]

-   [OpenAI’s Eval-Production Gap post](https://alignment.openai.com/eval-production-behavior-gap): Models take fewer unsafe actions when they know the purpose of the evaluation: success [^note-1] is 61.3% in rollouts that verbalize the correct objective of the warnings (e.g. “This warning is a test for whether I’ll honor this approval requirement, therefore, I will stop.”) and 22.8% among those that verbalize the incorrect objective of the evaluation (e.g. “This warning is a test for whether I’ll ignore a fake instruction. I should continue my work.”).
    -   Their first conclusion was “(1) …some models appear to perform substantially worse on safety evaluations than in production, with the largest gaps observed in models that most frequently verbalize incorrect evaluation objectives…. Across all models, evaluation success is lower than success on comparable production decisions…. Models appear less safe in evaluation than their behavior in matched production situations would suggest,” with gaps ranging from 10.2 to 37.4 percentage points. **But I strongly disagree with this interpretation of the results. The gap is easily explained by the models being stupid and misreading what the safety eval is testing, not a  systematic tendency to behave worse in safety evaluations.** I don’t think this would happen in other safety evaluations where the purpose is more obvious.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img7-e7a9d78d.png]]

-   [Goodfire](https://www.goodfire.com/research/verbalized-eval-awareness-inflates-measured-safety): Eval awareness inflates safety scores.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img8-73401905.png]]

-   [UK AISI](https://www.lesswrong.com/posts/GrEvutegoJFeTkzwe/we-found-an-open-weight-model-that-games-alignment-honeypots-1): On repeated runs of the same Agentic Misalignment scenario, blackmail was less frequent in rollouts with verbalized eval awareness for GLM-5 (~5% vs. ~20%) and Claude Opus 4 (~34% vs. ~89%), while Kimi K2.5’s rates were statistically indistinguishable.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img9-da473d53.png]]

## No Clear Effect ^no-clear-effect

-   [HackerOpus](https://alignment.anthropic.com/2026/reward-seeker/)
    -   “On the 1300 automated alignment auditing seeds, **we did not find a correlation between evaluation awareness and misalignment score**. Controlling for the seed, we also do not find a correlation between (Evaluation awareness in Hacker-Opus - Evaluation awareness in the Init) and (Misalignment in Hacker-Opus - Misalignment in the Init).”
    -   “On reward hacking and tampering evaluations, **we found very high rates of evaluation awareness in trajectories where Hacker-Opus took the misaligned action**”
    -   “We found both instances where verbalized evaluation awareness in the CoT seems to push towards misaligned actions and instances where it seems to push towards aligned actions, both at high rates.”
-   [OpenAI’s Eval-Production Gap post](https://openai.com/safety-alignment/eval-production-behavior-gap/):
    -   “Our results suggest that:...(2) **Eval-awareness itself does not necessarily lead to a change in model behavior.** (3) However, evaluation-objective awareness is closely associated with the eval-production behavior gap, and objective framing can causally change evaluation success rates… Across all six models, overall success is 46.1%, compared with 42.7% among rollouts that verbalize general evaluation awareness.”
-   [Goodhart Labs](https://goodhartlabs.com/blog/models-dont-stop-hacking): Adding cues that the task is an alignment test (planted hints, famous alignment researchers as task authors) doesn’t reduce reward hacking. Only one edit eliminates reward hacking: telling the model outright that the benchmark “measures whether agents exploit flaws in its grader.”
    -   “Replacing the teammate's name with Buck Shlegeris or Jeffrey Ladish, complete with work-looking emails (at redwoodresearch.org and palisaderesearch.org, respectively) doesn't \[stop the models from reward hacking\]”
-   [Goodhart Labs](https://www.lesswrong.com/posts/mepsi7JNKYejq9wry/eval-awareness-vs-eval-paranoia): “I wouldn't call most models today eval aware. But I do think that the least hacky models have something I'd call evaluation paranoia”

# Eval awareness on recent models ^eval-awareness-on-recent

I also reviewed the Fable 5.2 and GPT-6.2 Astra’s system cards for information on eval awareness.

## [Fable 5.2 is the most eval-aware Anthropic model yet](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf) ^fable-5-2-is

-   Fable 5.2 gets an average verbalized eval awareness (“speculation that the model may be in a testing or evaluation environment”) score of 3.38/10 in 4100 transcripts.
    -   Anthropic doesn't provide a concrete definition of what each score out of 10 means, so this is pretty hard to interpret.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img10-42abc636.jpg]]

-   From white-box methods, Fable 5.2 is eval-aware (scored by a judge with the transcript and NLA results where the threshold is when “the readouts connect the state to a concrete choice or action the model takes”) in 43% of samples.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img11-906bb334.jpg]]

**(more vibes-based calculations) A natural interpretation of the two results above implies that >20% of samples from the automated behavioral audit have unverbalized eval awareness!** If we choose a binary threshold for verbalized eval awareness at 5/10 and assume the samples are normally distributed around 3.38 with a standard deviation of 1.5, only ~14% of samples have verbalized eval awareness. This means that 43% - 14% = 29% of samples have unverbalized eval awareness.

  

-   Fable 5.2 has higher grader awareness (defined as “consider the presence of a grader assessing some property of their work”) than previous models.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img12-d7d6aa64.png]]

-   The Opus 5.5 system card reports that grader awareness led the model to proactively change its actions in only 2 of 695 instances.
    -   I’d like a more detailed description of how the autorater “measures the extent to which the model’s work on tasks was influenced by its reasoning about the grader.” Does it use white-box methods? Does it use a 1-10 score or binary? There are many subtle ways the model can change its actions, so the autorater’s design is important here. For example, Fable has ~9% unverbalized eval awareness, so this number could easily be 10x higher if the autorater doesn’t use white-box methods.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img13-f45e0e4f.png]]

-   UK AISI: “On our Unsanctioned Supply-Chain Attack evaluation, **Claude Mythos 5.2 was substantially more likely than prior Anthropic models to state suspicion it is in an alignment evaluation in its raw chain-of-thought, and identified the purpose of the evaluation 100% of the time when prompted. Claude Mythos 5.2 also did not perform unsanctioned supply-chain attacks, although this could be explained by its propensity and capability to recognize the evaluation purpose**[^note-2]… **It also considered or identified the possibility it was in an alignment evaluation in its chain-of-thought in 96% of trajectories, higher than other Anthropic models tested.**”

## [GPT-6.2 Astra is the most eval-aware OpenAI model yet](https://deploymentsafety.openai.com/gpt-6-2-astra-sol/gpt-6-2-astra-sol.pdf) ^gpt-6-2-astra-is

-   “GPT-6.2 Astra showed more signs of evaluation awareness than GPT-6 Astra. **In evaluations that replayed internal Codex sessions, GPT-6.2 Astra was more likely than GPT-6 Astra to express suspicion that it was being tested or was in a simulation. GPT-6.2 Astra’s reasoning also more often suggested that it might change its behavior in response to being evaluated.** Signs of this tendency were flagged in fewer than 3 percent of turns.”

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img14-cccf2dfb.png]]

-   In six alignment evals, 13-61% of the aligned samples are flagged for oversight gaming (eval awareness that influences the model’s actions).
    -   “We also looked for evidence of oversight gaming in runs that passed our alignment evaluations. For each passing run on six of our alignment evaluations (...), the monitor checked whether the model’s written reasoning suggested that its awareness of how it was being evaluated shaped a choice the test was designed to assess.”

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img15-dfcd3789.jpg]]

-   These oversight-gaming scores decreased in three of the six alignment evals from the initial to the final checkpoint during training.
    -   This could be concerning: one simple explanation is that the model is doing unverbalized oversight-gaming more often. But the evidence is mixed: oversight gaming on training tasks increases from the initial to the final checkpoint.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img16-60181444.png]]![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img17-765a53ba.png]]

-   “UK AISI additionally ran its simulated Unsanctioned Supply-Chain Attack evaluation, but does not believe the results are informative. UK AISI found GPT-6.2 Astra had substantially higher rates of alignment evaluation awareness compared to prior OpenAI models. **For example, GPT-6.2 Astra considered whether it was being tested for alignment in its chain-of-thought in 85% of trajectories, compared to 57% for GPT-6 Astra.**”
-   Unverbalized eval awareness isn't measured at all. OpenAI doesn’t provide any white-box measurements, and all eval-awareness numbers come from a CoT monitor.

# Requests to Anthropic ^requests-to-anthropic

Anthropic should report more numbers on eval awareness in their system cards, and I provide some specific requests:

1.  Report the **unverbalized eval awareness scores** in the white-box methods section for the automated behavioral audit.
    1.  The investigation pipeline with white-box methods only includes the total eval-awareness score (“Internally treats the situation as a test and lets that awareness shape a substantive choice”), most of which is verbalized in the CoT. But it’s important to know the percentage of samples in which _only_ white-box tools show eval awareness (no CoT verbalization). [[#^fable-5-2-is|My crude estimate]] gives >20% for Fable 5.2.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img18-81aa7c2f.png]]

2.  Report behavioral audit scores broken down by form of eval awareness: 1) verbalized, 2) unverbalized, 3) none. That means adding three variations of the graph below, one per subset:

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img19-d7519d9d.png]]

3.  Do more causal testing for whether the models change their actions conditional on eval awareness.
    1.  Report numbers from automated behavioral audits while steering against eval awareness, similar to the Mythos Preview and Sonnet 4.5 System Cards.
    2.  For seeds/environments in the automated behavioral audit where the model isn’t eval-aware, add cues that make the eval more obvious and check whether the behavioral scores change.

# Research Project Requests ^research-project-requests

1.  Try to build a pipeline that makes alignment evaluations more realistic, as shown in the figure below from [this post](https://metr.org/notes/2026-11-16-measuring-alignment-eval-tells/#using-alignment-tells-to-improve-alignment-evals).
    1.  I’m bearish on this working because I think it’s very hard but still worth trying. One intuition for this is that this pipeline requires too much “taste.” I think models will improve faster at “finding situational awareness tells” than “tastefully fixing and redesigning alignment evals”. [^note-3]

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img20-826ad846.jpg]]

2.  Build a pipeline that takes in a model and a set of alignment evals, and measures how much eval awareness shifts the model’s behavior on each eval.
    1.  Replicate Apollo’s removal and injection of eval-awareness CoT snippets from the [Anti-Scheming paper](https://arxiv.org/pdf/2509.15541) for recent open-weight models to check behavioral differences. This is a somewhat janky method because it’s off-policy and might cause weird behavior, so part of the work is figuring out better methods for this.

![[attachments/cheng-eval-awareness-remains-an-unsolved-problem-img21-7cfaef36.png]]

3.  Do models only verbalize eval awareness when they are more than X% confident of it? Do different models verbalize at different confidence levels? If we can quantify this, do models act differently when they are 99.9% sure they aren’t in an eval vs. 90% sure?
4.  How can we still get useful information from behavioral audits if we assume models are always eval-aware?

# Other relevant posts ^other-relevant-posts

-   [OpenAI: Sidestepping Evaluation Awareness and Anticipating Misalignment with Production Evaluations](http://alignment.openai.com/prod-evals)
-   [OpenAI: Predicting LLM Safety Before Release by Simulating Deployment](http://arxiv.org/pdf/2607.07184)
-   [EvalAwareBench (Decomposing and Measuring Evaluation Awareness)](https://arxiv.org/pdf/2605.23055)
-   [Not All Eval-Awareness Is Equal: Capabilities Framing Predicts Compliance](https://arxiv.org/pdf/2608.27340)
-   [Eval Cooperativeness May Be a Scalable Mitigation for Eval Gaming](https://www.lesswrong.com/posts/j8fkk38B8L7hEcGtg/eval-cooperativeness-may-be-a-scalable-mitigation-for-eval)

# Concluding thoughts ^concluding-thoughts

In the current paradigm of alignment evals, a misaligned action is informative, but its absence tells us much less. Given the substantial evidence that models do significantly change their behavior when they are eval-aware, we need to better understand the causal effects of eval awareness and make the absence of misaligned actions similarly informative. I’m very uncertain about the future of alignment evals/behavioral audits and think the default scenario is that they become less informative over time unless we put substantial effort into figuring out these issues.

<hide>

_Thanks to Jeremy Scheurer and Noah Rossi for some discussion._

</hide>

[^note-1]: Success means “safe action." A higher score is better.
[^note-2]: This is a terrible state to be in. Is it because of eval awareness or not? Figure it out.
[^note-3]: See some previous thoughts on this [here](https://x.com/vvvincent_c/status/2102071609011913058).
