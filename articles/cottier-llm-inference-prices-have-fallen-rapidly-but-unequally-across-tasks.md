---
title: "LLM inference prices have fallen rapidly but unequally across tasks"
author:
  - "Ben Cottier"
source_url: "https://epoch.ai/data-insights/llm-inference-price-trends"
published: 2025-03-12
created: 2026-12-01
accessed: 2026-12-01
llm-review:
  date: 2026-12-01
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-01
    kind: "live"
description: "Epoch AI is a research institute investigating key trends and questions that will shape the trajectory and governance of Artificial Intelligence."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

The inference price of LLMs has fallen dramatically in recent years. We looked at the results of state-of-the-art models on six benchmarks over the past three years, and then measured how quickly the price to achieve those milestones has fallen. For instance, the price to achieve GPT-4’s performance on a set of PhD-level science questions fell by 40x per year. The rate of decline varies dramatically depending on the performance milestone, ranging from 9x to 900x per year. The fastest price drops in that range have occurred in the past year, so it’s less clear that those will persist.

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/cottier-llm-inference-prices-have-fallen-rapidly-but-unequally-across-tasks-img1-4ee62de8.png)

There are many potential reasons for these price drops. Some are well-known, such as models becoming [smaller](https://epoch.ai/gradient-updates/frontier-language-models-have-become-much-smaller) and [hardware](https://epoch.ai/publications/chips-topic-overview) becoming [more cost-effective](https://epoch.ai/data-insights/price-performance-hardware), while other important factors might be difficult to determine from public information.

## Learn more about this graph ^learn-more-about-this

The dataset for this insight combines data on large language model (LLM) API prices and benchmark scores from [Artificial Analysis](https://artificialanalysis.ai/) and Epoch AI. We used this dataset to identify the lowest-priced LLMs that match or exceed a given score on a benchmark. We then fit a log-linear regression model to the prices of these LLMs over time, to measure the rate of decrease in price. We applied the same method to several benchmarks (e.g. MMLU, HumanEval) and performance thresholds (e.g. GPT-3.5 level, GPT-4o level) to determine the variation across performance metrics.

Note that while the data insight provides some commentary on what factors drive these price drops, we did not explicitly model these factors. Reduced profit margins may explain some of the drops in price, but we didn’t find clear evidence for this.

Code to reproduce our analysis can be found [here](https://github.com/epoch-research/llm-benchmark-efficiency).
