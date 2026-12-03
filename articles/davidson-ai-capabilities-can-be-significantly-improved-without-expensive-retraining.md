---
title: "AI capabilities can be significantly improved without expensive retraining"
author:
  - "Tom Davidson"
source_url: "https://epoch.ai/publications/ai-capabilities-can-be-significantly-improved-without-expensive-retraining"
published: 2023-12-12
created: 2026-12-01
accessed: 2026-12-01
llm-review:
  date: 2026-12-01
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-01
    kind: "live"
description: "While scaling compute is key to improving LLMs, post-training enhancements can offer gains equivalent to 5-20x more compute at less than 1% of the cost."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

The massive computation used to train LLMs and similar foundation models has been one of the main drivers of AI progress in recent years, which has led to the recognition of the “Bitter Lesson”: that general methods that better leverage computational power are ultimately the most effective ([Sutton, 2019](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)). The cost of training frontier models has now become so high that only a handful of actors can afford it ([Epoch AI, 2023](https://epoch.ai/publications/trends-in-the-dollar-training-cost-of-machine-learning-systems)).

Our study explores methods of improving performance after training that don’t rely on access to vast computing resources. We divide these enhancements into five categories, presented in Table 1.

You can read the full paper [here](https://arxiv.org/abs/2312.07413). This article was a collaboration between [Epoch AI](https://epoch.ai/), [Open Philanthropy](https://www.openphilanthropy.org/), [UC Berkeley](https://www.berkeley.edu/), and [ORCG](https://riesgoscatastroficosglobales.com/).

| Category | Description | Example |
| --- | --- | --- |
| Tool use | Teaching an AI system to use new tools | [WebGPT](https://arxiv.org/abs/2112.09332), [Toolformer](https://arxiv.org/abs/2302.04761) |
| Prompting | Changing the text-based input to the model to steer its behavior and reasoning. | [Chain of thought](https://arxiv.org/abs/2201.11903) |
| Scaffolding | Programs that structure the model’s reasoning and the flow of information between different copies of the model | [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT), [LATS](https://arxiv.org/abs/2310.04406v1) |
| Solution choice | Techniques for generating and then choosing between multiple candidate solutions to a problem. | [AlphaCode](https://arxiv.org/abs/2203.07814), [training a model to verify generated answers](https://arxiv.org/abs/2110.14168) |
| Data | Techniques for generating more, higher-quality data for fine-tuning. | [Minerva](https://arxiv.org/abs/2206.14858), [fine-tuning on self-generated data](https://arxiv.org/abs/2207.14502) |

Table 1: Categories and examples of post-training enhancements.

## Key results ^key-results

**Compute-Equivalent Gain (CEG):** We introduce the concept of Compute-Equivalent Gain, a metric that quantifies the performance improvement produced by an enhancement. The CEG is defined to be the amount by which pre-training compute must be scaled up to improve benchmark performance by as much as the enhancement. We developed a methodology to estimate the CEG from publicly available benchmark evaluations.

![](https://epoch.ai/assets/images/posts/2023/ai-capabilities-can-be-significantly-improved-without-expensive-retraining/example_graph.svg)

Toy example where the CEG is 5x. The same performance improvement can be achieved either by applying a post-training enhancement (PTE) or by scaling pre-training compute by 5x.

**Survey of post-training enhancements:** We conducted a survey of PTEs across five categories: tool, prompting, scaffolding, solution choice and data enhancements. Their estimated CEG is typically between 5x and 30x for relevant benchmarks.

We also estimate the computational cost of these PTEs. There are two types of costs: a one-time cost needed to adjust the model to use the PTE (e.g. fine-tuning a model to learn to use a tool), and an ongoing increase in the cost of inference (e.g. if the enhancement involves generating multiple samples and choosing the best of them). For all PTEs we review, the one-time cost is less than 10% of the cost of pre-training, and often less than 0.1%. While the cost of inference is not affected in the majority of cases, in some cases it increases by up to ~100x.

![](https://epoch.ai/assets/images/posts/2023/ai-capabilities-can-be-significantly-improved-without-expensive-retraining/pte_survey.svg)

Summary of results: the improvement produced by the surveyed techniques, quantified using the Compute-Equivalent Gain. The x axes show the associated one-time (left) and inference (right) costs.

## Policy implications ^policy-implications

As post-training enhancements are continuously discovered and refined, the capabilities of deployed LLMs will improve over time. This finding suggests that safety policies, such as [responsible scaling policies](https://evals.alignment.org/blog/2023-09-26-rsp/), should incorporate a “safety buffer”: restricting capabilities that are projected to reach dangerous levels through future improvements in post-training enhancements.

Because these enhancements have relatively low computational costs, their development is accessible to a broader range of actors than those capable of undertaking extensive pre-training. This democratizes capability advancement but presents challenges for regulating AI development, as it is no longer sufficient to focus solely on entities with access to substantial computational resources.

## About the authors ^about-the-authors

Tom Davidson

Tom Davidson is a senior research analyst at Coefficient Giving. He’s currently working on assessing arguments that transformative AI might be developed relatively soon. Prior to joining Coefficient Giving, Tom worked as a Data Scientist for education technology startup BridgeU and taught science at a UK comprehensive school. He has a Masters in Physics and Philosophy from the University of Oxford.

Jean-Stanislas Denain

Jean-Stanislas Denain is a former senior researcher at Epoch AI, where he led the Insights team.

Pablo Villalobos

Pablo Villalobos has a background in Mathematics and Computer Science. After spending some time as a software engineer, he decided to pivot towards AI. His interests include the economic consequences of advanced AI systems and the role of algorithmic improvements in AI progress.

Guillem Bas

Guillem Bas is an AI Policy Officer at Riesgos Catastróficos Globales. He is mainly interested in the security implications of AI and other emerging technologies
