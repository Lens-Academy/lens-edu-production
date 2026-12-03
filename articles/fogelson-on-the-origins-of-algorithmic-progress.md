---
title: "On the Origin of Algorithmic Progress in AI"
author:
  - "Alex Fogelson"
source_url: "https://mitfuturetech.substack.com/p/on-the-origins-of-algorithmic-progress"
published: 2026-01-08
created: 2026-12-01
accessed: 2026-12-01
llm-review:
  date: 2026-12-01
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-01
    kind: "live"
description: "Insights from our new paper on the scale-dependence of algorithmic progress."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

The world’s best AI researchers have been paid [millions of dollars](https://www.wsj.com/tech/ai/the-fight-for-ai-talent-pay-million-dollar-packages-and-buy-whole-teams-c370de2b) for their expertise. How much do their research breakthroughs impact AI progress compared to building [bigger, more powerful datacenters](https://www.businessinsider.com/big-tech-ai-data-center-spending-construction-map-2025-8?op=1)? Our new paper titled _[On the Origin of Algorithmic Progress in AI](https://arxiv.org/abs/2511.21622)_ suggests that the literature _overestimates_ the role of algorithmic breakthroughs and _underestimates_ the role of increased computing resources.

The sources of progress in AI capabilities are typically broken down into three distinct components:

-   **Compute scaling** counts the raw number of mathematical operations, or FLOPs, performed during model training. More FLOPs mean [better performance](https://arxiv.org/abs/2007.05558). You can perform more total operations when you (1) have more total hardware or (2) run that hardware for longer.
    
-   **Hardware efficiency** quantifies the costs of each operation in monetary, energy, or time units. Better hardware efficiency implies more FLOPs can be performed for the same number of dollars, joules, or days.
    
-   **Algorithmic efficiency** encompasses the cleverness of the training procedure, quantifying the performance “bang” for each FLOP “buck.” Better algorithmic efficiency means you can achieve the same model performance while using fewer operations.
    

Typically, each of these components is treated as orthogonal to the others, such that improvements can be evaluated independently between sources of progress. For example, hardware efficiency (in FLOPs per dollar) improved 45x between 2013 and 2024. Because compute scale and hardware efficiency are considered independent, you can expect your hardware efficiency gains to be roughly that same 45x regardless of whether you have 10 GPUs or 10,000.[^note-1]

Traditionally, algorithmic efficiency is _also_ thought to be independent of compute scale. Whether you have $10^{15}$ FLOPs or $10^{25}$ FLOPs, the literature assumes that when researchers discover better training techniques, applying these algorithmic improvements should always yield the same multiplicative efficiency improvements – regardless of compute scale (e.g. 10x less compute at $10^{15}$ FLOPs and $10^{25}$ FLOPs alike). But is this a safe assumption?

Our new paper provides strong experimental evidence against this view. We find that algorithmic efficiency is compute scale-dependent: **some algorithms provide increasing – not constant – efficiency returns to scale. We estimate that from 2012 to 2025, as much as 91% of efficiency gains depend on (historically exponential) compute scaling, meaning that if compute scaling had not occurred, algorithmic innovations alone would yield less than 10% of the efficiency improvements we measure today.**

Our paper further examines the downstream implications of these findings while laying the theoretical foundations for analyzing algorithmic progress in light of this scale-dependence. In this post, we’ll cover:

1.  How to quantify algorithmic progress in AI;
    
2.  The stunning role of scale-dependence in this progress, as revealed by our experiments;
    
3.  What questions remain to inform future research.
    

## How do we quantify algorithmic progress in AI pre-training? ^how-do-we-quantify

If you are familiar with the notion of an algorithm’s _time-complexity_, you’ve probably heard of Big-O notation, which gives us a concise language for capturing the asymptotic features of classical algorithms. Stating an algorithm has complexity $O(n^2)$ means you’ll need _something like_ “the square of the input size” steps before terminating. Specifically, this notation is ideal when we care about runtime across _varying input sizes,_ not the precise number of steps.

For AI algorithms, we need a different framework for comparison. Unlike traditional algorithms, in machine learning, a training algorithm doesn’t produce a correct answer from a fixed-size input. Instead, it utilizes some quantity of FLOPs to output a model with a given performance level. The relationship between FLOPs and performance are known as _neural scaling laws_, and they will help us define a framework for measuring algorithmic efficiency in machine learning. To help illustrate, we’ll call on our ever-reliable friends Alice and Bob.

Imagine Alice and Bob have two different training algorithms. Bob is given some fixed compute budget of $10^{20}$ FLOPs to use with his algorithm, and creates a model with some performance level. To analyze the efficiency improvements from Alice’s algorithm (or lack thereof), we can ask “how much more/less compute would Alice’s scaling law require to reach the same level of performance that Bob’s model achieved with $10^{20}$ FLOPs?” Perhaps Alice has a better algorithm which only needs $10^{19}$ FLOPs to reach performance parity with Bob’s model. In this case, we would say Alice’s algorithm achieves a **10x compute-equivalent gain (CEG)** _relative to Bob’s $10^{20}$ FLOPs model_.

In the existing literature, [including work from our lab](https://arxiv.org/abs/2403.05812), this CEG multiplier of 10x is assumed to hold no matter Bob’s compute budgets. We would assume, for example, that if Bob trained a $10^{25}$ FLOPs model, it would match Alice’s $10^{24}$ FLOPs model in performance. _But in our paper, we show empirically that–just like the time complexity of a classical algorithm–the efficiency gain from an algorithmic innovation may depend on the compute scale._ For example, it’s possible that when Bob uses $10^{15}$ FLOPs, Alice’s algorithm uses 10x less compute ($10^{14}$ FLOPs) to reach performance parity; but when Bob uses $10^{20}$ FLOPs, Alice can get away with using 100x less (only $10^{18}$ instead of $10^{19}$ FLOPs). **Efficiency gains are compute scale-dependent.**

Using an expanded framework which allows for this scale-dependence, our paper further breaks down the algorithmic innovations of the past decade into those which do and don’t depend on compute scale – and quantifies how much each matters. We show that most progress has indeed come from _steadily_ _increasing compute budgets,_ which makes Alice’s algorithm _appear to be more and more efficient_ by comparison to Bob’s. This is in contrast to the dominant view in the literature, where progress comes from _steady_ _innovations_ in Alice’s algorithm.

In the next section, we’ll outline the empirical results and methods that lead to this finding.

## Scale-dependence (and a lot of compute) is all you need! ^scale-dependence-and-a-lot

To rigorously test the efficiency gains from different algorithmic innovations, we use validation loss as our performance metric, which measures how well the model approximates the training data’s distribution. We ran two kinds of experiments: ablation experiments and scaling experiments.

-   **Ablation experiments** surgically remove targeted innovations from the training algorithms to measure their performance contributions. This isolates the role of specific algorithms.
    
-   **Scaling experiments** measure performance for different algorithms across different compute scales, deriving _scaling laws_ in the process. This isolates the role of compute scale for a particular training algorithm.
    

Most of the algorithms we tested (e.g. optimizers, normalization, encodings) were _scale-invariant_ changes. That is, they improved efficiency by a constant factor regardless of the size of the model trained. How do we know this? We tested a cluster of algorithms over a range of compute scales.[^note-2] When removing all of these algorithms at once, the change detected in our scaling law was the same percentage of compute across all compute scales.[^note-3] This provides strong evidence that these changes individually have scale-invariant efficiency improvements.[^note-4]

However, two of the innovations we explored were strongly _scale-dependent:_

1.  the transition from LSTM to Transformer architectures, and
    
2.  the transition to Chinchilla-optimal scaling.
    

These innovations represented the overwhelming share of net efficiency improvements. Running scaling experiments between LSTMs and Transformer separately, we show that this architecture switch has scale-dependent efficiency improvements.[^note-5] As the compute budget for the LSTM increases, the potential _compute savings_ of switching to a Transformer get larger and larger.

We also analytically explored changes in data-parameter balancing: when training large models, an inevitable tradeoff between the _model size_ and the _dataset size_ determines the total compute cost. Over time, our understanding of the optimal balance has improved. [Kaplan et al.](https://arxiv.org/abs/2001.08361) recommended tilting more heavily towards parameters, while later work from [Hoffman et al.](https://arxiv.org/abs/2203.15556) (known as “Chinchilla scaling”) advocated for a more balanced approach. We show that switching from Kaplan’s once state-of-the-art recommendation to the Chinchilla scaling yields increasing efficiency returns with compute scale. In other words, the cost of balancing incorrectly gets worse and worse with more compute.

Although our experiments are done at small scales, we can extrapolate our findings to estimate the efficiency improvements across larger compute budgets. [Research done by Epoch AI](https://epoch.ai/data/ai-models) suggests that frontier compute levels have followed a pretty smooth exponential growth trend over time. Using these estimates, we create a detailed image of efficiency improvements over historical compute scales:

1.  We recover 6,930x of the 22,000x improvement in algorithmic progress estimated by [our previous paper with Epoch AI](https://arxiv.org/abs/2403.05812) from 2012 through 2023. Though naively it may seem like we only capture one-third of total algorithmic progress, leaving 3x out of 22,000x unaccounted for means we account for more than 88% of total multiplicative efficiency gains.
    
2.  We find that at 2025 frontier compute levels, 91% of measured algorithmic progress came from _scale-dependent_ innovations. These gains **would not have been reaped without increasing compute budgets**, meaning models trained with less compute have seen less than 10% of this efficiency improvement.
    

Below you can see the precise breakdown of progress decomposed into specific innovations. The innovations are depicted starting when they were discovered, and the compute scale is determined by the trend of notable models in that year. The scale-invariant changes, despite their quantity, represent a small fraction of the efficiency gains by 2025. The large blue region represents the switch to Transformers, while the lighter red region represents Chinchilla rebalancing.

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/fogelson-on-the-origins-of-algorithmic-progress-img1-72d52a05.webp)

Stylized breakdown of efficiency gains over historical compute scales (with respect to LSTMs). Most gains come from the switch to Kaplan balanced Transformers and subsequent Chinchilla rebalancing, which both exhibit strong scale-dependence.

If models trained with less compute aren’t getting the same benefits, that has implications for the environment, science, and society more broadly. Smaller models [use orders of magnitude less energy](https://arxiv.org/html/2510.01889), and therefore fewer emissions.[^note-6] Smaller foundation models are the [dominant option for scientific methodologies](https://arxiv.org/pdf/2511.21739) across disciplines. Smaller models are essential for [private, local AI on personal devices](https://www.edps.europa.eu/data-protection/technology-monitoring/techsonar/device-artificial-intelligence_en). The figure below highlights the stark differences in efficiency gains across model compute scales. Models trained with $10^{16}$ FLOPs see less than 30x efficiency gains, while models trained with $10^{24}$ FLOPs reap more than 20,000x improvement! These are implications we hope to explore in future research.

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/fogelson-on-the-origins-of-algorithmic-progress-img2-100a391d.webp)

Efficiency gains by pre-training compute. Despite leveraging the same advancements, larger models reap dramatically more compute savings.

## How could we improve measures of algorithmic progress? ^how-could-we-improve

The framework we’ve proposed is an extension of the CEG framework from the existing literature. However, the notion of a compute equivalent gain admits two important limitations, both of which point to important future research on how we conceptualize algorithmic progress. In particular, CEG is (1) highly _reference frame-dependent_ and (2) relies on choosing the right model _performance metric_.

#### Reference-Frame Dependence ^reference-frame-dependence

Reference-frame dependence is a counterintuitive property that we elucidate in depth in the paper, and which only arises when efficiency improvements are scale-dependent. Importantly, this phenomenon does not occur for the kinds of efficiencies people usually reason about in everyday life, which are scale-independent.

To see the contrast, consider a familiar case where scale dependence is absent. Suppose you buy a new iPhone 16 and are told its battery efficiency is 10x better than the first iPhone. Then you hear that the iPhone 17 is 100x more efficient than the first iPhone. In that setting, it would be perfectly reasonable—and indeed unavoidable—to conclude that the iPhone 17 is about 10x more battery-efficient than the iPhone 16. Battery efficiency improvements compose transitively and can be compared without worrying about reference frames.

Algorithmic efficiency, as measured by compute-equivalent gains (CEGs), behaves differently when improvements are scale-dependent. In particular, it is possible to have a sequence of models trained with steadily increasing compute (e.g. progressively larger, otherwise unchanged Transformer models) where each model is no more compute-efficient than the previous one. Yet relative to a _different_ reference algorithm, such as an LSTM, the same sequence can appear to exhibit continual efficiency gains. **In this case, nothing about the training algorithm itself has improved; instead, increasing compute moves the model along a scaling curve where the gap to the reference algorithm’s scaling curve grows.**

This creates the appearance of algorithmic progress without new innovations. Without explicitly running scaling and ablation experiments of the sort we do in the paper, simply observing improved performance at larger scales can lead the CEG framework to attribute efficiency gains to “algorithmic progress” that are in fact inherited from scale-dependent properties of earlier innovations.

#### Performance Metrics ^performance-metrics

When measuring model performance, we use [cross-entropy loss](https://en.wikipedia.org/wiki/Cross-entropy) as our metric, which is standard in the scaling law literature. It tells you how good your prediction is relative to the true data distribution. This subtly makes our performance metric “how well does my model fit the training data?” Algorithmic progress, however, encompasses more than the fitness of the model to the data.

Modern chatbots, for example, don’t want to approximate the exact pre-training distribution. Through reinforcement learning, large language models subtly augment their output distribution to mimic [instruction following](https://arxiv.org/pdf/2109.01652), [obey safety guardrails](https://arxiv.org/pdf/1706.03741), or [emphasize chain-of-thought reasoning](https://arxiv.org/abs/2501.12948). Measuring performance in those domains is less straightforward, and is not well captured by the CEG framework without a clearly defined benchmark or fitness metric.

Moreover, many recent algorithmic innovations haven’t focused on pre-training at all. Instead, [a large chunk of computing costs come from serving models](https://epoch.ai/data-insights/openai-compute-spend), making the cost of inference also economically important. Lots of innovations focus on improving efficiency after the model is trained, with techniques like [distillation](https://arxiv.org/abs/2502.08606) and [quantization](https://developer.nvidia.com/blog/model-quantization-concepts-methods-and-why-it-matters/) targeting runtime efficiency and performance tradeoffs. ([See here](https://www.arxiv.org/abs/2511.23455) for some recent work from our lab on the pace of progress in these areas.)

## Wrapping up ^wrapping-up

At MIT FutureTech, algorithmic progress has been a pillar of our research for many years, well beyond algorithms for machine learning. We’ve built the [world’s largest database of algorithms](https://algorithm-wiki.csail.mit.edu/wiki/Main_Page), created a [framework](https://arxiv.org/abs/2310.15505) and a [tool](https://arxiv.org/abs/2508.21031) for assessing the advantage of quantum algorithms, applied this tool to [chemistry](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=yjttFw4AAAAJ&sortby=pubdate&citation_for_view=yjttFw4AAAAJ:ZHo1McVdvXMC) and [deep learning](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=yjttFw4AAAAJ&sortby=pubdate&citation_for_view=yjttFw4AAAAJ:a0OBvERweLwC), and estimated the rate of [progress in large language models](https://futuretech.mit.edu/publication/algorithmic-progress-in-language-models). _Across each of these domains, analyzing progress requires leveraging the right framework to clearly capture the salient innovations of different kinds of algorithms._

Broadly speaking, we think analyzing algorithmic efficiency is a multifaceted problem which still requires new ideas and frameworks to properly capture. Models perform across many axes and their costs are multidimensional. To fully capture the efficiency of a model, we need better ways of measuring capabilities, training inputs, and pre-training/inference tradeoffs.

You can read the paper [here](https://arxiv.org/abs/2007.05558). Stay subscribed to Mixture of Experts to get the latest updates about these research questions.

---

_This post was written by Alex Fogelson. Zachary Brown, Sebastian Sartor, Lucy Yan, Hans Gundlach, and Neil Thompson provided editorial feedback. The authors of the paper are Hans Gundlach, Alex Fogelson, Jayson Lynch, Ana Trišović, Jonathan Rosenfeld, Anmol Sandhu, and Neil Thompson. For correspondence on the paper, please contact [Hans Gundlach](mailto:hansgund@mit.edu) or [Neil Thompson](mailto:neil_t@mit.edu)._

[^note-1]: In practice, coordinating between GPUs involves other kinds of computational overhead, but the efficiency of the floating point operations would stay the same.
[^note-2]: About $10^{13}$ through $10^{18}$ FLOPs.
[^note-3]: Both scaling laws we find are of the form $L = AC^a$, where _C_ is pre-training compute, _L_ is the loss, and both _A_ and _a_ are constants. Our ablation experiment changed the value of _A_, the multiplicative constant, to some greater _A’_, but left the exponent unchanged. Thus no matter the compute scale, ablating the cluster of algorithms implies a compute multiplier of $(A'/A)^{1/a}$.
[^note-4]: Our paper also breaks down the distribution of efficiency gains for each innovation individually, as well as their interaction effects.
[^note-5]: This presents as an exponent shift in the scaling law. Earlier we showed that a mere multiplicative change yields a multiplier of $(A'/A)^{1/a}$. If the exponent shifts from _a_ to _a’_, the result is a compute multiplier of the form $(A'/A)^{1/a} C^{a'/a - 1}$, which is no longer constant and increases with compute scale.
[^note-6]: Smaller models are often trained with less compute, though techniques like distillation make this analysis less straightforward. The next section discusses this briefly.
