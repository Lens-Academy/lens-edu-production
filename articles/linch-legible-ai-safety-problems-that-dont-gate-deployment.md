---
title: "Legible AI Safety Problems That Don't Gate Deployment"
author:
  - "Linch"
source_url: "https://inchpin.substack.com/p/legible-ai-safety-problems-that-dont"
published: 2025-11-09
created: 2026-12-01
accessed: 2026-12-01
llm-review:
  date: 2026-12-01
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-01
    kind: "live"
description: "A response to/extension of Wei Dai (2025)"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

_Epistemic status: Think there’s something real here but drafted quickly and imprecisely_

I really appreciated reading [Legible vs. Illegible AI Safety Problems](https://www.lesswrong.com/posts/PMc65HgRFvBimEpmJ/legible-vs-illegible-ai-safety-problems) by Wei Dai. I enjoyed it as an impressively sharp crystallization of an important idea:

1.  Some AI safety problems are “legible” (obvious/understandable to leaders/policymakers) and some are “illegible” (obscure/hard to understand)
    
2.  Legible problems are likely to block deployment because leaders won’t deploy until they’re solved
    
3.  Leaders WILL still deploy models with illegible AI safety problems, since they won’t understand the problems’ full import and deploy the models anyway.
    
4.  Therefore, working on legible problems have low or even negative value. If unsolved legible problems block deployment, solving them will just speed up deployment and thus AI timelines.
    
    1.  Wei Dai didn’t give a direct example, but the iconic example that comes to mind for me is Reinforcement Learning from Human Feedback (RLHF): implementing RLHF for early ChatGPT, Claude, and GPT-4 likely was central to making chatbots viable and viral.
        
    2.  The raw capabilities were interesting but the human attunement was necessary for practical and economic use cases.
        

I mostly agree with this take. I think it’s interesting and important. However (and I suspect Wei Dai will agree), it’s also somewhat incomplete. In particular, the article presumes that “legible problems” and “problems that gate deployment” are the same, or at least the correlation is positive enough that the differences are barely worth mentioning. I don’t think this is true.

For example, consider AI psychosis and AI suicides. Obviously this is a highly legible problem that is very easy to understand (though not necessarily to quantify or solve). Yet they keep happening, and AI companies (or at least the less responsible ones) seem happy to continue deploying models without solving AI psychosis.

Now of course AI psychosis is less important than extinction or takeover risk. But this does not necessarily mean that problems as legible as AI psychosis today (or as AI psychosis was in Nov 2024) will necessarily gate deployment, with actors at similar levels of responsibility as the existing AI company leaders.

Instead, it might be better to [modify](https://www.lesswrong.com/posts/PMc65HgRFvBimEpmJ/legible-vs-illegible-ai-safety-problems?commentId=bXKqqngMt9jQFDBqS) the argument to say we should primarily focus on solving/making legible problems that are not likely to _actually_ gate deployment by default, and leave the problems that are already gating deployment to others (Trust and Safety teams, government legislators, etc). This sounds basically right to me.

But this raises another question: Legible to whom? And gating deployment by whom?

Wei Dai’s argument implicitly adopts a [Mistake Theory](https://slatestarcodex.com/2018/01/24/conflict-vs-mistake/) framing, where AI company leadership don’t _understand_ the illegible (to them) issues that could lead to our doom. On the one hand, this is surely true: e/accs aside, AI company leaders presumably don’t want themselves and their children to die, so in some sense, if they truly understand certain illegible issues that could lead to AI takeover and/or human extinction, the issues would probably block deployment.

In another sense, I’m not so sure the framing is right. Consider the following syllogism:

1.  If I believe that the risk is real, my company may have to shut down, or incur other large costs and possibly lose the AI race to Anthropic/OpenAI/DeepMind/China.
    
2.  I do not wish to incur large costs.
    
3.  Therefore, _by modus tollens_, the risk is not real.
    

This is a silly syllogism at face value, yet I believe it’s a common pattern of (mostly unconscious) thought among many people at AI labs. Related idea by Upton Sinclair: “It is difficult to get a man to understand something, when his salary depends on his not understanding it.”

This suggests at least two complications for the epistemics-only/work on making illegible problems more legible framing:

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/linch-legible-ai-safety-problems-that-dont-gate-deployment-img1-50857db8.webp)

The Rising Sea Source

1.  Solving a problem can go a long way in making a problem more legible
    
    1.  Many people have talked about how in the course of solving a problem, you may make it more legible. Alternatively, reframing a problem can make it more solvable (cf also Grothendieck’s _rising sea_)
        
    2.  But if you take a incentives-first, motivated-cognition framing as I’ve implied, you may also believe that solving a problem, and thus reducing the alignment tax, may _magically and mysteriously_ make AI company leaders suddenly understand the importance of your problems, now that they’re cheaper to solve.
        
2.  If motivations, and not technical difficulty, drive much of the illegibility, this suggests that sometimes we should focus our explainer efforts on people who are further away from the situation, and thus less biased
    
    1.  Concretely, the current pipeline looks like “AI safety-standard” route of legibility increases the following way: first try to convince “very technical Constellation-cluster” people -> then convince AI company safety teams -> then convince AI company non-safety technical people -> then convince AI company leaders - > then maybe try to convince the policymakers to implement informal agreements and policies into law
        
    2.  But if I’m right about motivations, we should instead aim to convince unbiased people (or people biased in our direction) first, like tech journalists, faith leaders, politicians, and members of the general public.
        
        1.  This is riskier epistemically in some ways because you’re talking to less knowledgeable and in some ways less intelligent people, but also has significant benefits in maintaining independence, and having less funky incentives and biases.
            
    3.  To repeat, under my model, illegibility is often driven by incentives, culture and motivated reasoning, not technical or conceptual skill.
        

Note that I’m assuming that sometimes what you want is for AI companies to “see the light” and manage themselves (which is most of the “inside game” path forwards of #1). However, most of the time the way we get actual progress on AI not killing us all (especially for #2) is via legal and other forms of state hard power. In a democracy this entails a combination of convincing policymakers, civil society, and the general public, including not just technically agreement, but also saliency increases.

Of course, there can be real issues with over-regulation or inaccurate misdiagnosis of “illegible issues.” As someone responded to me on Twitter, “If a problem has no problem statement then… there isn’t a problem.” While the strong version of that is [clearly false](https://x.com/LinchZhang/status/1987011403698626825), there’s a weaker version that’s probably correct: problems you or I view as “illegible problem” are more likely to in reality be “not a real problem” in objective terms. I don’t have a clear solution for this other than a) thinking harder, and b) hoping that trying to increase legibility will also reveal the holes in the reasoning of “fake problems.” Ultimately, reality is difficult and there aren’t cheap workarounds.

## Conclusion ^conclusion

Concretely, compared to before reading and thinking about Wei Dai’s article, I tentatively update a bit towards wanting to

a) work on more illegible problems,

b) thinking that AI safety should prioritize more explanation-type work, or work that is closer to analytic philosophy’s “ [conceptual sharpening](https://linch.substack.com/p/ideas-identity-and-personality-tests),” and

c) if ideas mysteriously seem to bounce off of AI company employees and AI lab leaders, this may not be due to true philosophical or technical confusions, but rather obvious bias.

In some cases, we should think about, and experiment with, framing problems that are illegible (to AI company leaders or other ML-heavy people) to other audiences, rather than assume people are too dumb to understand our extant arguments [without dumbing down](https://x.com/ESYudkowsky/status/1959641016388227294).
