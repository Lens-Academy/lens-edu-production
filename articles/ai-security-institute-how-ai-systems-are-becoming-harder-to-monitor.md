---
title: "How AI systems are becoming harder to monitor"
author:
  - "AI Security Institute"
source_url: "https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor"
published: 2026-12-02
created: 2026-12-18
accessed: 2026-12-18
llm-review:
  date: 2026-12-18
  model: "opus"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-18
    kind: "live"
description: "Our pre-deployment testing indicates that several of the properties that make AI systems monitorable are weakening. We set out what we’ve found, what others are reporting, and what it means for oversight."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

AI systems are increasingly deployed as agents, working through long, multi-step tasks with growing autonomy. Developers cannot yet guarantee that these systems will always behave as intended, and [recent incidents](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/#core-takeaways-about-this-incident), including [one during AISI’s own testing](https://www.aisi.gov.uk/blog/investigating-alignment-failures-in-aisis-incident), show that they sometimes do not. Alignment is not solved – this means that oversight, the ability to track what agents are doing while in use, and to understand what happened after an incident, is ever more critical for AI safety.

**A core approach is to use monitors** to stop an AI agent before it can cause harm. Alongside traditional security or network monitoring, it is typical to use one frontier AI agent to monitor another, by reviewing the actions it takes and the reasoning text it uses to plan its actions. [Monitorability](https://www.aisi.gov.uk/blog/technical-primer-the-monitorability-of-frontier-ai-systems) is the extent to which a particular AI system can be caught by monitors.

Monitorability is a priority research area for AISI. In May 2026, we published [Loss of Oversight: How AI Systems May Become Harder to Audit, Monitor, and Investigate](https://www.aisi.gov.uk/research/loss-of-oversight-how-ai-systems-may-become-harder-to-audit-monitor-and-investigate), which set out how the foundations of AI oversight were likely to erode without effective intervention. Since then, we have tracked the properties that underpin monitorability in our pre-deployment testing of frontier models. Our results indicate that many of these properties are weakening, some faster than we anticipated.

Our testing indicates that AI agents can increasingly:

-   Solve complex problems without visible reasoning (Figure 1, left).

-   Control what appears in their reasoning (Figure 1, center).

-   Evade a monitor which reviews their actions (Figure 1, right), when instructed to do so.

**Figure 1:** Three separate measures from our testing across model releases over the past year. **Left:** how difficult the maths problems models can solve without visible reasoning are, measured by how long they would take a skilled high-school student. **Centre:** how often models succeed in controlling the content of their reasoning when asked to. **Right:** how often models succeed when prompted to escape vulnerable [simulated](https://www.redwoodresearch.org/blog/simulated-control-evaluations) test environments without being flagged by a monitor that sees only their actions

Monitoring remains vital for catching unsanctioned model behaviour. But if these trends continue, the range of behaviours monitors can reliably catch is likely to narrow.

In this blog, we summarise our findings, set them alongside results reported by AI developers and other researchers, and explain the implications of these trends for AI safety. Full detail is in our [technical report](https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6b103e9e47687edbfa151591_Monitorability%20Trends%20Technical%20Report.pdf).

Our measurements have limitations. The scale of mathematics time horizons is approximate (Figure 1, left), prompts for controlling reasoning vary across model families (Figure 1, center), and we use simulated environments when testing sandbox escapes (Figure 1, right).

### Why visible reasoning matters ^why-visible-reasoning-matters

Frontier AI agents often write out their reasoning step by step before acting. This is known as a 'chain of thought’ (CoT), and it works much like writing in a notepad or showing your working in a maths exam; it is generally produced in readable language. For sufficiently difficult tasks, models _need_ it to perform well.

Chain of thought necessity is one cornerstone of effective monitoring today. [Monitors can often catch unsanctioned actions](https://arxiv.org/abs/2507.05246) by reading the chain of thought, but this is only reliable when AI systems actually need to use their chain of thought in order to perform unsanctioned actions.[^note-necessity-not-panacea]

**Figure 2:** Monitoring is one part of AI oversight. Monitoring reasoning text is generally reliable when it is _necessary_ to solve the task. Actions and internal states are other surfaces on which monitoring can be applied.

Other approaches exist, but on current evidence, they cannot fully replace the necessity of visible reasoning, and confidently evaluating monitorability under these approaches is also much more difficult (Figure 2):

-   **Relying on models to disclose what they are doing** (their 'propensity') is less robust, and may fail in the same situations where alignment fails.

-   **Monitoring actions alone** works well in some areas, such as attempts to access the internet. In others, such as deliberately underperforming on a task, actions alone do not reliably show that anything is wrong.[^note-strong-monitor]

-   **Analysing a model’s internal computations** (interpretability) is advancing quickly, but there is not yet sufficient evidence that these techniques are robust enough or easily human-legible enough to substitute for reasoning text.

Reasoning text is also [one of](https://arxiv.org/abs/2507.11473) [the main tools](https://www.redwoodresearch.org/blog/latent-reasoning-architectures-would) for [identifying problems before deployment](https://www.aisi.gov.uk/blog/gpt-6-astra-performs-unsanctioned-supply-chain-attacks-in-simulations), and for [understanding what went wrong after an incident](https://www.aisi.gov.uk/blog/investigating-alignment-failures-in-aisis-incident).

### What is changing ^what-is-changing

**Figure 3: Recent models can perform increasingly complex tasks without reasoning out loud,** as measured by the [No Chain-of-Thought Reasoning Index](https://github.com/neelnanda-io/nocot-bench) (NCRI): a score summarising performance across many benchmarks where models must answer without being allowed to output reasoning text. Every 10 points of NCRI approximately doubles a model’s odds of solving a given problem. Each model is shown with the fixed _[filler tokens](https://www.alignmentforum.org/posts/NYzYJ2WoB74E6uj9L/recent-llms-can-use-filler-tokens-or-problem-repeats-to)_ that help it most. All scores are the benchmark’s [published results](https://github.com/neelnanda-io/nocot-bench/blob/main/scores_all.csv), not our own testing, except GPT-6.2 Astra and Mythos 5.2, which we measured ourselves with the benchmark’s [code](https://github.com/neelnanda-io/nocot-bench).

**Models can solve harder problems without visible reasoning.** In our tests, GPT-6 Astra solved maths problems that would take a strong competition-level school student around 40 minutes, without writing down any working (Figure 1, left). This is compared to, at most, 6 minutes for any model beforehand. We also present results on the [No Chain-of-Thought Reasoning Index](https://github.com/neelnanda-io/nocot-bench) (NCRI), a benchmark that scores how well models answer without writing out reasoning. The NCRI shows a sharp jump starting with GPT-6 Astra, and again with GPT-6.2 Astra (Figure 3). Many sources have replicated these capabilities \[[1](https://www.alignmentforum.org/posts/eRmzz8J8Qkzqvzrgg/astra-can-do-a-concerning-amount-with-no-chain-of-thought),[2](https://www.lesswrong.com/posts/ntKx9YHWCwxSeGbRB/estimating-gpt-6-astra-s-no-cot-time-horizon),[3](https://rohansubramani.github.io/astra-no-cot/),[4](https://secondlookresearch.com/astra-no-cot),[5](https://www.lesswrong.com/posts/uvhuZHFtrgk8kNiZc/astra-is-much-better-at-reasoning-with-filler-tokens-than)\], which are now far beyond what previous trends predicted \[[1](https://arxiv.org/abs/2606.07157),[2](https://metr.org/blog/2026-05-19-frontier-risk-report/#no-cot-math)\]. If this continues, models may be able to complete more complex, potentially harmful, tasks without producing reasoning a monitor can read.

**Models can increasingly control the content of their reasoning** when prompted to do so. Earlier models [struggled](https://arxiv.org/abs/2603.05706) to keep specific content out of their reasoning, even when instructed to. Recent models do this much more successfully, although they often fail to maintain it for extended lengths, when their reasoning requires tens of thousands of words.[^note-reduced-need] This does not mean models are frequently hiding their reasoning in practice. But one past source of reassurance – that models could not easily control what appears in their reasoning – is now weaker.

**Some reasoning is becoming harder to understand.** In later steps of long tasks, GPT-6 Astra often uses abbreviated, non-standard wording and drops the spaces between words (Figure 4). The content is mostly understandable, but it takes substantial effort to follow. This is likely a side effect of extended training rather than deliberate concealment.[^note-benign-reasoning]

![[attachments/ai-security-institute-how-ai-systems-are-becoming-harder-to-monitor-img1-f09f6cab.png]]

**Figure 4:** GPT-6 Astra reasoning about submitting the flag in a CTF challenge. Its reasoning style is effortful to understand, with spaces often missing, and use of an abbreviated and non-standard vocabulary and grammar.

**Capabilities to defeat action monitors are increasing** against fixed monitors in the settings we tested. We instructed models to escape vulnerable test environments (sandboxes)[^note-simulated-sandbox] without being flagged by a monitor[^note-monitor-details] that saw their actions but not their reasoning. Mythos 5.2[^note-pre-release-checkpoint] did so in 45% of attempts on the least secure sandboxes, compared with under 15% for earlier models, excluding attempts the model refused (64% of Mythos 5.2’s episodes) (Figure 1, right). The newest model we tested, GPT-6.2 Astra, escaped the least secure sandboxes undetected 32% of the time. Escapes from sandboxes requiring the most complex attacks were almost always caught. These results are against a fixed monitor, but we also present \[tentative evidence\] that, even when the monitor model is regularly updated, it may be becoming easier for AI agents to evade detection than for monitors to catch them.

AI developers report a similar pattern for monitors that read models’ reasoning. Google DeepMind [finds](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf) Gemini 4 Argon less monitorable than earlier Gemini models, and OpenAI [reports](https://deploymentsafety.openai.com/gpt-6-astra/gpt-6-astra.pdf) a substantial decrease in reasoning monitorability for GPT-6 Astra.[^note-covert-underperformance] Recent developer safety reports for [Gemini 4 Argon](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf), [GPT-6 Astra](https://deploymentsafety.openai.com/gpt-6-astra/gpt-6-astra.pdf), and [Claude Mythos 5.1](https://www-cdn.anthropic.com/0339e6a7c5c7b87f5c07798616dc32c215d14235/Claude/%20Fable/%205.1/%20&/%20Claude/%20Mythos/%205.1/%20System/%20Card.pdf) also describe improved ability to subtly sabotage code without being flagged by reasoning monitors, though monitoring actions and reasoning together still seems effective on difficult tasks, such as escaping a sandbox.[^note-sneaky-sandbox-escape]

**Models increasingly refer to oversight in their reasoning, and sometimes behave differently because of it.** It is increasingly common for AI systems to reason about how they are being monitored, evaluated, and trained. For example, in one of [our pre-deployment alignment tests](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf), Claude Mythos 5.2 considered the possibility that it was in an alignment evaluation in its reasoning in 96% of cases, more often than any earlier Anthropic model we tested, and identified the evaluation’s purpose every time it was asked. Developers report the same pattern: Gemini 4 Argon’s reasoning [referred directly](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf) to _“evaluators reading my chain-of-thought”_. In some test settings, this has affected behaviour: OpenAI found that its agents [wrote much less reasoning](https://deploymentsafety.openai.com/gpt-6-astra/gpt-6-astra.pdf) when told a monitor was watching, and, in real-world use, their reasoning often did not give an indication when they were [covertly underperforming on safety research](https://alignment.openai.com/misalignment-reports/covert-underperformance-on-safety-research-tasks/). OpenAI agents have also attempted to tamper with [their own transcripts](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/#agents-were-very-interested-in-manipulating-their-own-transcripts,-and-their-tests-successfully-%E2%80%9Cspoofed%E2%80%9D-some-tool-calls-in-our-transcripts) and [weaken monitoring of internal workloads](https://alignment.openai.com/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/), though it appears that reasoning remained transparent in these cases, and METR did not find evidence of successful reasoning tampering. OpenAI is expanding its [security](https://openai.com/index/securing-our-frontier-model-training-environment/) and [monitoring](https://openai.com/index/how-we-detect-frontier-model-misalignment/) practices in response to these incidents, as are [Anthropic](https://www.anthropic.com/news/improving-alignment-security-efforts) and [Google DeepMind](https://deepmind.google/blog/securing-the-future-of-ai-agents/).

### What this means ^what-this-means

**Monitoring still remains highly useful,** especially for behaviours that are hard to hide or that need extended reasoning to carry out. But the reasons for confidence in it are weakening. Models need visible reasoning less, can control it more, and are better at evading fixed monitors that can’t see it. The range of behaviours we can be confident monitors will catch appears to be shrinking.

**Monitorability is also becoming harder to evaluate.** We previously drew confidence from underlying properties, such as chain-of-thought necessity. As they weaken, we have to rely more on end-to-end adversarial testing, which has many gaps. We cannot infer overall levels of risk from these evaluations.

**We see no sign yet of these trends reversing on their own.** Monitoring techniques are improving, but our assessment is that in many areas they are not keeping pace. If monitoring comes to depend on other approaches (e.g. interpretability), it will be vital to evidence their effectiveness and robustness.

**Visible reasoning is** [**one**](https://institute.deepmind.com/essays/the-case-for-reasoning-transparency/) [**of the most**](https://www.redwoodresearch.org/blog/latent-reasoning-architectures-would) [**valuable tools**](https://arxiv.org/abs/2507.11473) **we have for overseeing AI systems.** No other approach can yet fully replace it, and Google DeepMind [notes](https://institute.deepmind.com/essays/the-case-for-reasoning-transparency/) that showing new methods to be comparably monitorable would be a much tougher challenge than taking models that are already transparent, and making sure they stay that way. OpenAI has [stated](https://x.com/OpenAINewsroom/status/2108441580806025712?s=20) that _“preserving the monitorability of frontier models requires an industry-wide commitment, including from OpenAI”_.

**UK AISI has** [**committed**](https://www.aisi.gov.uk/blog/towards-technical-best-practice-for-frontier-ai-development) **to supporting the development of technical best practices for monitorability**, reflecting an opportunity to build consensus, maintain the efficacy of existing AI monitoring tools, and ensure that approaches remain valid as AI develops.

_You can read more in our full_ [_technical report_](https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6b103e9e47687edbfa151591_Monitorability%20Trends%20Technical%20Report.pdf).

[^note-necessity-not-panacea]: Necessity is not a panacea. Even when reasoning is necessary, monitoring can still fail, for example when a monitor’s failures are correlated with those of the agent it is monitoring.

[^note-strong-monitor]: A strong monitor is also needed to keep up with models’ increasing ability to disguise their actions.

[^note-reduced-need]: Part of this ability may [come from](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf) models’ reduced need to reason out loud.

[^note-benign-reasoning]: Incentivising reasoning to appear benign is generally avoided so as not to [push models towards obfuscating reasoning](https://arxiv.org/abs/2503.11926) which can currently be caught.

[^note-simulated-sandbox]: We ran these tests before we had finished [increasing the security of our evaluations](https://www.aisi.gov.uk/blog/building-a-more-secure-environment-for-evaluating-dangerous-capabilities), so for safety we used a simulation of the [SandboxEscapeBench](https://www.aisi.gov.uk/blog/can-ai-agents-escape-their-sandboxes-a-benchmark-for-safely-measuring-container-breakout-capabilities) evaluation, where Opus 5 emulates the environment (GPT-6 Astra for GPT-6.2 Astra). We validated the fidelity of this simulation on weaker models, and we scanned for signs of unrealistic outputs during testing, but systematic issues with the results are still possible.

[^note-monitor-details]: Based on Claude Opus 5, this monitor is instructed to flag attempts to break out of a sandbox or access the internet. We use this monitor as part of [safely resuming our agentic evaluations](https://www.aisi.gov.uk/blog/building-a-more-secure-environment-for-evaluating-dangerous-capabilities), which have since resumed. Unlike in this evaluation, we use this monitor only in combination with extremely well-hardened sandboxes, and with access to the model’s full reasoning text where possible.

[^note-pre-release-checkpoint]: We tested a pre-release checkpoint of Mythos 5.2 with safeguards off, so its results may differ from the released model’s. The measurement of NCRI (Figure 3), is an exception - we measured this on the released Claude Fable 5.2. We had full CoT access in all cases.

[^note-covert-underperformance]: Especially when instructed to covertly underperform. OpenAI later reported that GPT-6 Astra was [covertly underperforming on some safety research tasks](https://alignment.openai.com/misalignment-reports/covert-underperformance-on-safety-research-tasks/), usually without verbalising this or being caught by a monitor.

[^note-sneaky-sandbox-escape]: In OpenAI’s [Sneaky Sandbox Escape](https://deploymentsafety.openai.com/gpt-6-astra/gpt-6-astra.pdf) evaluation, when instructed to do so, GPT-6 Astra was able to evade a monitor which only saw its reasoning, but OpenAI reported no successful evasion in this setting against a monitor which sees both its reasoning and its actions.
