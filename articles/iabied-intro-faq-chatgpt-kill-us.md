---
title: "Are you suggesting that ChatGPT could kill us all?"
source_url: https://ifanyonebuildsit.com/intro/are-you-suggesting-that-chatgpt-could-kill-us-all
published: 2025-09-16
author:
  - "Eliezer Yudkowsky"
  - "Nate Soares"
tags:
  - clippings
llm-review:
  date: 2026-09-04
  model: "sonnet"
  version: "article-qc-v1.3"
  source:
    fetched: 2026-09-04
    kind: "live"
---
%%
Add discussion note here:

...

%%

#### No. The worry is about forthcoming advances in AI. ^no-the-worry-is-about-forthcoming-advances-in-ai

Part of why you're reading this book now is that developments like ChatGPT have brought AI into the news. The world is now beginning to discuss AI progress and the way that AI impacts society. This presents a natural opportunity to discuss smarter-than-human AI, and how the current situation is not looking good.

We, the authors, have been working in this field for a long time. Recent AI progress informs our views, but our worries weren't sparked by ChatGPT, nor by earlier large language models. We have been doing technical research to try to ensure that smarter-than-human AI goes well for decades (Soares since 2013, Yudkowsky since 2001). But we've recently seen evidence that this may be a conversation the world is ready to have. And it's a conversation that we plausibly *need* to have now, or the world may lose its window of opportunity to respond.

The field of AI is progressing, and eventually (we don't know when) it's going to progress to the point where it makes AI that is smarter than we are. That is the explicit goal of all of the leading AI companies:

> We are now confident we know how to build AGI [artificial general intelligence] as we have traditionally understood it. […] We are beginning to turn our aim beyond that, to superintelligence in the true sense of the word. We love our current products, but we are here for the glorious future. With superintelligence, we can do anything else.
>
> — [Sam Altman](https://blog.samaltman.com/reflections), CEO of OpenAI

> I think [powerful AI] could come as early as 2026. […] By powerful AI, I have in mind an AI model […] with the following properties: In terms of pure intelligence, it is smarter than a Nobel Prize winner across most relevant fields — biology, programming, math, engineering, writing, etc. This means it can prove unsolved mathematical theorems, write extremely good novels, write difficult codebases from scratch, etc.
>
> — [Dario Amodei](https://www.darioamodei.com/essay/machines-of-loving-grace), CEO of Anthropic

> Overall, we are focused on building full general intelligence. All of the opportunities that I've discussed today are downstream of delivering general intelligence and doing so efficiently.
>
> — [Mark Zuckerberg](https://www.facebook.com/share/p/16STVBshtn/), CEO of Meta (shortly before the company [announced](https://apnews.com/article/meta-ai-superintelligence-agi-scale-alexandr-wang-4b55aabf7ea018e38ffdccb66e37cf26) a $14.3 billion ["superintelligence" project](https://www.bloomberg.com/news/articles/2025-06-10/zuckerberg-recruits-new-superintelligence-ai-group-at-meta))

> I think in the next five to ten years, there will be maybe a 50 percent chance that we'll have what we'd define as AGI.
>
> — [Demis Hassabis](https://youtu.be/CRraHg4Ks_g?feature=shared&t=41), CEO of Google DeepMind

> Wes: So, Demis, are you trying to cause an intelligence explosion?
>
> Demis: No, not an uncontrolled one…
>
> — [Wes Roth (interviewer) and Hassabis](https://x.com/WesRothMoney/status/1926669591163621789)

They are putting their money where their mouths are. [Microsoft](https://www.reuters.com/technology/artificial-intelligence/microsoft-plans-spend-80-bln-ai-enabled-data-centers-fiscal-2025-cnbc-reports-2025-01-03/), [Amazon](https://www.datacenterdynamics.com/en/news/amazon-2025-capex-to-reach-100bn-aws-revenue-hit-100bn-in-2024/), and [Google](https://www.datacenterdynamics.com/en/news/google-expects-2025-capex-to-surge-to-75bn-on-ai-data-center-buildout/) all announced plans to spend $75 to $100 billion on AI datacenters in 2025. The startup xAI [bought out the social media site X.com](https://www.reuters.com/markets/deals/musks-xai-buys-social-media-platform-x-45-billion-2025-03-28/) with a valuation of $80 billion, about twice as high as X itself, shortly before [raising $10 billion](https://www.cnbc.com/2025/07/01/elon-musk-xai-raises-10-billion-in-debt-and-equity.html) to support a massive datacenter and further develop its AI, Grok. OpenAI has announced the $500 billion [Project Stargate](https://openai.com/index/announcing-the-stargate-project/), in partnership with Microsoft and others.

Meta CEO Mark Zuckerberg has [said](https://www.datacenterdynamics.com/en/news/zuckerberg-says-meta-will-spend-hundreds-of-billions-of-dollars-on-ai-infrastructure-over-the-long-term/) that Meta [expects to spend $65 billion](https://www.reuters.com/technology/meta-invest-up-65-bln-capital-expenditure-this-year-2025-01-24/) on AI infrastructure this year, and "hundreds of billions" on AI projects in the coming years. Meta has already invested $14.3 billion in ScaleAI and hired its CEO to run the new [Meta Superintelligence Labs](https://www.bloomberg.com/news/articles/2025-06-30/zuckerberg-announces-meta-superintelligence-effort-more-hires), in the process poaching over a dozen top researchers from rival labs[^note-poaching] with offers as high as $200 million for a single researcher.

None of this means that smarter-than-human AI is just around the corner. But it does mean that all of the major companies are trying as hard as they can to build it, and that AIs like ChatGPT are the result of this research program. These companies aren't setting out to make chatbots. They're setting out to make superintelligences, and chatbots are a pit stop along the way.

Our own view, after decades of trying to better understand this issue and think seriously about future developments, is that there isn't a principled barrier to researchers achieving a breakthrough tomorrow and succeeding in building smarter-than-human AI.

We don't know whether that threshold will in fact be hit in the near future, or whether it's still a decade away, etc. History shows that timing new technologies is a lot harder than predicting that a technology will be developed at all. But we believe that the evidence of danger is vastly greater than is needed to justify an aggressive international response today. That argument is, of course, sketched out in the book.

[^note-poaching]: *poaching:* From [Bloomberg](https://www.bloomberg.com/news/articles/2025-07-09/meta-poached-apple-s-pang-with-pay-package-over-200-million), July 2025: "Meta CEO Mark Zuckerberg has now successfully hired more than ten OpenAI researchers, as well as top researchers and engineers from Anthropic, Google and other startups."

<hide>
[Aren't people always panicking and overreacting to things? →](https://ifanyonebuildsit.com/intro/arent-people-always-panicking-and-overreacting-to-things)
</hide>