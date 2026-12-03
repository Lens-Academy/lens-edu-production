---
title: "Algorithmic progress in language models"
author:
  - "Anson Ho"
source_url: "https://epoch.ai/publications/algorithmic-progress-in-language-models"
published: 2024-03-12
created: 2026-12-01
accessed: 2026-12-01
llm-review:
  date: 2026-12-01
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-01
    kind: "live"
description: "Progress in pretrained language model performance outpaces expectations, occurring at a pace equivalent to doubling computational power every 5 to 14 months."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

## Overview ^overview

In 2012, the best language models were recurrent networks that struggled to form coherent sentences. Fast forward to today and language models like GPT-4 assist hundreds of millions of active users and are able to perform tasks across a wide range of domains.

Clearly, progress has been rapid—but what made this possible? One reason is that the [compute used to train language models](https://epoch.ai/publications/compute-trends) has been scaled up drastically, resulting in [better performance](https://epoch.ai/publications/how-predictable-is-language-model-benchmark-performance). But that’s only part of the puzzle. AI practitioners have developed better model architectures, optimizers, and other algorithmic innovations that reduce the compute required to reach certain performance levels—what we refer to as **algorithmic progress**.

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/ho-algorithmic-progress-in-language-models-img1-4520b38b.png)

Figure 1. Performance of 231 language models (measured in log perplexity) used in our work against their date and scale (measured in FLOP). Models are both becoming larger and more proficient. It’s unclear to which degree the better results are driven by improvements in scale or in efficiency.

In [our new paper](https://arxiv.org/abs/2403.05812), we conduct the most comprehensive analysis of algorithmic progress in language models to date, focusing on algorithmic improvements in pretraining. We find that the level of compute needed to achieve a given level of performance has halved roughly every 8 months, with a 95% confidence interval of 5 to 14 months. This represents extremely rapid progress, outpacing algorithmic progress in many other fields of computing and the 2-year doubling time of Moore’s Law that characterizes improvements in computing hardware (see Figure 2).

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/ho-algorithmic-progress-in-language-models-img2-1b3455ee.png)

Figure 2. Estimates of the rate of algorithmic progress across different domains. This is measured in terms of the “effective compute” – i.e. the equivalent increase in scale that would be needed to match a given model performance absent innovation.

To better understand the role of algorithmic improvements in performance improvements, we compare its contribution to that of compute scaling. A Shapley value analysis suggests that 60-95% of the gains have come from increased compute and training data, while novel algorithms have been responsible for only 5-40% of the progress. In addition, this analysis suggests that the relative importance of algorithmic improvements has decreased over time as compute scaling accelerated around 2018. Overall, we find that the majority of performance improvements in recent years have stemmed more from the massive scaling of compute rather than fundamental algorithmic advances (see Figure 3).

We also analyze two particularly notable algorithmic innovations. The first is the transformer architecture—an innovation that underpins the best existing language models today, such as GPT-4. We find that its introduction accounts for the equivalent of almost two years of algorithmic progress in the field, underscoring its importance. The other innovation is the introduction of Chinchilla scaling laws ([Hoffmann et al., 2022](https://arxiv.org/abs/2203.15556)), which we find accounts for the equivalent of 8 to 16 months of algorithmic progress.

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/ho-algorithmic-progress-in-language-models-img3-cce13f5b.png)

Figure 3: Estimates of the contributions of scaling and algorithmic innovation in terms of the raw compute that would be naively needed to achieve a state-of-the-art level of performance. The contribution of algorithmic progress is roughly half as much as that of compute scaling.

Although our analysis achieves substantial progress in our understanding of algorithmic progress in language models, it is limited in several ways. First, the model cannot reliably estimate the impact of specific innovations. Second, the historical co-occurrence of algorithmic improvements and compute scaling makes it difficult to disentangle their relative contributions. Third, the degree to which different innovations improve performance depends on model scale. This means, for example, that we can’t naively apply our models to predict the performance of models trained on small compute budgets. Lastly, there is substantial uncertainty about the most appropriate way to model algorithmic progress, given that there are many possible approaches with different predictions (see Figure 4). It will be hard to make progress on this without substantially more and better data.

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/ho-algorithmic-progress-in-language-models-img4-d013a04b.png)

Figure 4. We estimate the rate of algorithmic progress according to dozens of models. We find a wide range of values compatible with the different models we tested.

So should we expect similar rates of algorithmic progress in the future? The answer to this question remains unclear. Future progress—from both compute and algorithms—hinges on the rate of increased investment,[^note-1] and on the extent to which AI can substitute for human workers. Moreover, our study focuses on algorithmic progress during pre-training and does not account for algorithmic gains through [post-training enhancements](https://epoch.ai/publications/ai-capabilities-can-be-significantly-improved-without-expensive-retraining), which are another key driver of performance improvements.

Nevertheless, our work provides a rigorous quantitative analysis of the remarkable rate of progress in language modeling capabilities over the past decade. It underscores the immense impact of scale on language model performance and lays a foundation for further research quantifying the sources of efficiency gains in this rapidly advancing field.

In summary, our work helps quantify the importance of improvements in the efficiency of language models. We show that it exceeds the rate of algorithmic improvement in other software domains, yet it has been less important than compute scaling over the previous decade. This helps illustrate the two-fold way we are progressing towards more general and more capable language models.

Read our full paper in [arXiv](https://arxiv.org/abs/2403.05812).

## About the authors ^about-the-authors

<hide>

Anson Ho

Anson Ho is a senior researcher at Epoch AI. He is interested in helping develop a more rigorous understanding of future developments in AI and its societal impacts.

Tamay Besiroglu

Tamay Besiroglu co-founded Epoch AI and remains contributing to the organization as a research advisor. He left Epoch to co-lead Mechanize, a startup building virtual work environments, benchmarks, and training data for AI development. His research expertise focuses on the economics of computing and broader trends in machine learning.

Ege Erdil

Ege Erdil is a former researcher at Epoch AI. He has interests in mathematics, statistics, economics and forecasting.

David Owen

David Owen is a senior researcher at Epoch AI with a background in computer vision and machine learning. He is interested in analyzing and predicting AI capabilities, and using empirical data to explore AI deployment in the real world. Before joining Epoch AI, he worked in an industrial research lab developing AI models for surgical video.

Robi Rahman

Robi Rahman managed Epoch's database of AI models, machine learning hardware, and GPU clusters. His research covers inputs and algorithms for AI development. Before joining Epoch AI, Robi was a contributor to the Stanford AI Index Report and received a master's degree in data science from Harvard University. He now works on AI governance at MIRI.

Zifan Carl Guo

Zifan Carl Guo is an undergrad student at MIT studying computer science. He's interested in researching mechanistic interpretability and trends in AI development relevant to AI policy.

David Atkinson

David Atkinson studied at Deep Springs college, and graduated from the University of Colorado, Boulder, with a degree in Computer Science and Mathematics. Before coming to Epoch AI, he did some NLP research and then worked as a software engineer. He’s interested in model interpretability and forecasting.

Neil Thompson

Neil Thompson is the Director of the FutureTech research project at MIT’s Computer Science and Artificial Intelligence Lab and a Principal Investigator at MIT’s Initiative on the Digital Economy.

Jaime Sevilla

Jaime Sevilla is the co-founder and Chief Executive Officer of Epoch AI. His research is focused on technological forecasting and the trajectory of AI. He has a background in Mathematics and Computer Science.

</hide>

[^note-1]: See _[Trends in the Dollar Training Cost of Machine Learning Systems](https://epoch.ai/publications/trends-in-the-dollar-training-cost-of-machine-learning-systems)_ for an historical analysis of the growth of model training compute costs.
