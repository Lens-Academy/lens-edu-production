---
title: "Why benchmarking is hard"
author:
  - "Florian Brand"
source_url: "https://epoch.ai/gradient-updates/why-benchmarking-is-hard"
published: 2025-12-23
created: 2026-12-17
accessed: 2026-12-17
llm-review:
  date: 2026-12-17
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-17
    kind: "live"
description: "Running benchmarks involves many moving parts, each of which can influence the final score. The two most impactful components are scaffolds and API providers."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

_This post is part of our [Gradient Updates](https://epochai.substack.com/s/gradient-updates) newsletter, which shares more opinionated or informal takes about big questions in AI progress. These posts solely represent the views of the authors, and do not necessarily reflect the views of Epoch AI as a whole._

Benchmarks play a crucial role in the AI landscape: They inform everyone, from AI researchers to the general public, about the current state of capabilities and the overall rate of progress. Third-party organizations, such as Epoch AI, independently run and collate benchmark results on a page like [the benchmarking hub](https://epoch.ai/benchmarks).

However, benchmarking isn’t easy: at each stage of the benchmarking pipeline, there are many moving parts and degrees of freedom that can affect the final result: this makes it hard to compare any two evaluation scores. Moreover, each stage can introduce bugs or mistakes that make the results costly to obtain or invalid.

![[attachments/brand-why-benchmarking-is-hard-img1-dbd36b00.png]]

In this post, we dive into the different steps of the benchmarking process, which we split into two main parts:

-   Benchmark Setup: all the steps related to how the benchmark is run; for example, the prompt that describes the task to the model and instructs it to answer each question, or the methodology used to score each sample.
-   Model Access: all the settings involved in accessing the evaluated model itself; for example, which API provider to call the model from.

### Main takeaways ^main-takeaways

Differences in how the benchmark is set up and how the model is accessed make it hard to compare any two scores on the same benchmark. For the benchmark setup, scaffolds have a huge impact on agentic benchmarks, especially on weaker models. To access the models, API providers are commonly used. Bugs and instabilities in the chosen API provider are the biggest source of evaluation errors, which particularly affects newer models.

## The Benchmark Setup ^the-benchmark-setup

Even though everyone uses the same name for a benchmark, this does not mean that everyone runs the same version ([if versioning exists](https://epoch.ai/publications/what-does-osworld-tell-us-about-ais-ability-to-use-computers#osworld-task-instructions-are-continually-updated-making-through-time-comparisons-of-uncertain-value)), nor that they implement the benchmark in the same way. To illustrate this, we use the well-established [GPQA-Diamond benchmark](https://github.com/idavidrein/gpqa) as an example throughout this blog post.

### Prompts & Sampling Parameters ^prompts-sampling-parameters

GPQA-Diamond’s initial release was accompanied by an [analysis repository](https://github.com/idavidrein/gpqa) containing code to evaluate models on the benchmark. However, this repo is not used to run the benchmark these days. Instead, practitioners typically re-implement GPQA-Diamond’s evaluation as part of a larger standardized infrastructure to run multiple models on multiple benchmarks.

Compared to many other benchmarks, GPQA-Diamond is relatively simple to (re-)implement, with few moving parts. Indeed, it just consists of the following:

-   A template which instructs the model to answer the question
-   The question and four possible answers to said question

As the question and answers are fixed (and re-used through all implementations), the component that can be different is the prompt template. Evaluators must also decide on the sampling parameters that models will be run with, in particular the temperature and potential top\_p or top\_k parameters. Let’s look at the prompt templates and sampling parameters used by some popular benchmarking libraries:

-   [EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness/blob/01e412089bdb7590cb75d43310ac0b67c72938fa/lm_eval/tasks/gpqa/cot_zeroshot/_gpqa_cot_zeroshot_yaml#L9): `What is the correct answer to this question:{{Question}}\nChoices:\n(A) {{choice1}}\n(B) {{choice2}}\n(C) {{choice3}}\n(D) {{choice4}}\nLet's think step by step:`
    -   No system message
    -   Default temperature is 0.0 for API-based models
    -   _Note:_ There are different [templates and setups](https://github.com/EleutherAI/lm-evaluation-harness/blob/01e412089bdb7590cb75d43310ac0b67c72938fa/lm_eval/tasks/gpqa/zeroshot/_gpqa_zeroshot_yaml#L9C15-L9C176) depending on the evaluation and model type.
-   [OpenAI/simple-evals](https://github.com/openai/simple-evals): `Answer the following multiple choice question. The last line of your response should be of the following format: 'Answer: $LETTER' (without quotes) where LETTER is one of ABCD. Think step by step before answering.\n\n{Question}\n\nA) {A}\nB) {B}\nC) {C}\nD) {D}`
    -   System message set depending on the model: `You are a helpful assistant.` for GPT-3.5 until GPT-4.1; [this](https://github.com/openai/simple-evals/blob/ee3b0318d8d1d9d72755a4120879be65f7c07e9e/sampler/chat_completion_sampler.py#L10) message for ChatGPT-based models and [this](https://github.com/openai/simple-evals/blob/ee3b0318d8d1d9d72755a4120879be65f7c07e9e/sampler/claude_sampler.py#L9) lengthy system prompt for Claude 3 Opus and Claude 3.7 Sonnet. No system message for reasoning models.
    -   Default temperature is 0.5
-   [OpenAI/gpt-oss](https://github.com/openai/gpt-oss/blob/48db88d8e29f48493fe75f084a8c9bd900a2b92f/gpt_oss/evals/gpqa_eval.py#L16): `{Question}\n\n(A) {A}\n(B) {B}\n(C) {C}\n(D) {D}\n\nExpress your final answer as the corresponding option 'A', 'B', 'C', or 'D'.`
    -   No system message set
    -   Default temperature is 1.0 (when invoking the script via command line)
-   [groq/openbench](https://github.com/groq/openbench/blob/f8e643bc3593e3e47e8fade3121b49e00f222bc5/src/openbench/utils/text.py#L136): `Answer the following multiple choice question. The last line of your response should be of the following format: 'Answer: $LETTER' (without quotes) where LETTER is one of ABCD.\n\n{Question}\n\nA) {A}\nB) {B}\nC) {C}\nD) {D}`
    -   [System message](https://github.com/groq/openbench/blob/f8e643bc3593e3e47e8fade3121b49e00f222bc5/src/openbench/utils/text.py#L122): `You are a helpful assistant.`
    -   Default temperature is 0.5

So, basically everyone is doing their own thing with implementations of even simple evaluations. Fortunately, [the scores reported by AI developers on GPQA-Diamond match the results of independent runs](https://epoch.ai/data-insights/self-reported-gpqa). We also tested the effect of using different prompts and temperatures with gpt-oss on GPQA-Diamond (with high reasoning effort): while we found differences between the average scores across settings (ranging from 74% to 80%), these differences were not statistically significant given the small size of GPQA-Diamond (only 198 questions). Even with the same implementation, [[#^gpt-oss-120b|we observe variance in this range]].

While the prompt typically has a small impact for modern reasoning models on simple benchmarks like GPQA-Diamond, this [was not always the case](https://arxiv.org/pdf/2311.12022#page=10). Moreover, as we will now see, changing the prompt can have a large impact when it comes to more complex, agentic evaluations.

### Scaffolds continue to have an outsized impact ^scaffolds-continue-to-have

As agentic evals, such as [SWE-bench Verified](https://epoch.ai/publications/what-skills-does-swe-bench-verified-evaluate) or [RLI](https://www.remotelabor.ai/), become more common, one component becomes increasingly important: The scaffold, i.e., the software that operates the agent, usually a CLI such as [Claude Code](https://claude.com/product/claude-code), [OpenHands](https://github.com/OpenHands/OpenHands), etc.

In particular, the scaffold includes all the components mentioned above, i.e., sampling parameters and prompt templates. Even more importantly, it also gives the agent a set of tools, i.e., access to specialized applications or capabilities. The exact tools and prompts change drastically depending on the chosen scaffold.

On SWE-bench Verified, a popular agentic coding benchmark, simply switching the scaffold makes up to an 11% difference for GPT-5 and up to a 15% difference for Kimi K2 Thinking. We cover the effect of the scaffold [in our SWE-bench Verified review](https://epoch.ai/publications/what-skills-does-swe-bench-verified-evaluate#scaffolds-matter-as-much-as-models). The choice of scaffold has the single biggest impact on the overall performance.

![[attachments/brand-why-benchmarking-is-hard-img2-a5925e0d.png]]

Customizing the harness for each model risks hill-climbing on the evaluation and makes direct comparisons between models difficult. Therefore, there are two ways to evaluate agentic benchmarks: If you care about comparing models, a standardized scaffold (like mini-SWE-agent) is usually enough. On the other hand, [assessing frontier capabilities](https://x.com/sayashk/status/1996334941832089732) requires the usage of leading products like Claude Code. Both these choices come with very obvious trade-offs, especially in terms of reproducibility, and require additional engineering efforts.

### Execution Environment ^execution-environment

The LLM, especially in agentic evaluations, has to operate in an execution context or environment. Concretely, this means things like the virtual machine for computer use evals, or the Docker container for coding evals. Creating and maintaining these environments [is hard](https://epoch.ai/latest/swebench-docker): OpenAI only ran 477 of the 500 problems in SWE-bench Verified in their [o3 and o4-mini](https://openai.com/index/o3-o4-mini-system-card/) evaluations due to infrastructure challenges.

Sometimes the environments [contain critical errors](https://github.com/SWE-bench/SWE-bench/issues/465), which means that agents are able to hack the eval (or are unable to fulfill a task due to bugs). This is especially true for evaluations which allow the agent to search the web for information: In the worst case, the agent is able to find the original dataset or sites which re-host parts of a problem. As the open web is so vast, it means that a banlist of domains needs to be continuously maintained.

The impact of the environment is moderate compared to the scaffold. Typically, the environment has little impact on the results, unless the agent is able to hack a large percentage of samples or if the environment is actually broken.

### Scoring ^scoring

The final step of every evaluation is to score the given sample. To extract and score the answer, implementations of GPQA-Diamond typically use regular expression parsing, which can be tweaked to catch all possible edge cases and model answers. Coding benchmarks such as SWE-bench Verified get scored by using a test suite, which runs the model-generated code.

Other evaluations, such as SimpleQA, use a second LLM to extract the answer and grade its correctness; while evals like tau-bench use a second LLM to simulate a user that the evaluated model interacts with. The choice of this second LLM can have a [sizable impact](https://arxiv.org/abs/2511.21140) on the benchmark score.

## Model Access ^model-access

While the choices made when implementing the benchmark are within the control of the evaluator, they are not the only source of variance, as the models themselves have to be accessed in some way.

### API & SDK ^api-sdk

The prompt first gets sent through the SDK and API endpoints that are called during the evaluation run. Using the standard OpenAI ChatCompletions makes it easy to use a lot of different models, as all services and providers offer an OpenAI-compatible endpoint.

However, this might leave performance on the table – OpenAI reports up to 3% improvements on SWE-bench Verified [by using their Responses API](https://cookbook.openai.com/examples/responses_api/reasoning_items#:~:text=On%20a%20more%20rigorous%20benchmark%20like%20SWE%2Dbench%2C%20including%20reasoning%20items%20led%20to%20about%20a%203%25%20improvement%20for%20the%20same%20prompt%20and%20setup.), while other providers, such as [Anthropic](https://platform.claude.com/docs/en/api/openai-sdk#important-openai-compatibility-limitations), only offer a subset of features in their OpenAI ChatCompletions compatible endpoint. [Minimax](https://x.com/MiniMax__AI/status/1985375617622454566) reports an astronomical 23 percentage point difference in performance on tau-bench when using their API implementation compared to the standard ChatCompletions API. Therefore, to avoid undereliciting models’ capabilities, it’s important to use the correct SDK.

### API Aggregator ^api-aggregator

Of course, implementing all providers yourself is a tedious task, and there are solutions for this, such as [LiteLLM](https://github.com/BerriAI/litellm) or [Inspect AI](https://inspect.aisi.org.uk/providers.html), which offer a unified interface to interact with any model from any provider. Aside from this, services such as [HuggingFace Inference Providers](https://huggingface.co/docs/inference-providers/en/index) or [OpenRouter](https://openrouter.ai/) offer a unified interface to various models and their providers. Naturally, they have to build a layer on top of the APIs, [which may result in new bugs](https://x.com/xeophon_/status/1994296820713894026) [^note-1].

### Model Provider ^model-provider

The biggest factor of variance in evaluation results, however, is the provider of the model itself, especially for open models. The choice of provider impacts both which sampling parameters are supported, as well as the [downstream performance](https://x.com/andonlabs/status/1989862276137119799).

To test the effect of the API provider ourselves, we ran several popular open models on GPQA-Diamond and averaged their scores over 4 runs [^note-2]. We retry each sample up to three times in case of errors and score (API) errors as failed samples [^note-3].

![[attachments/brand-why-benchmarking-is-hard-img3-979e428b.png]]

![[attachments/brand-why-benchmarking-is-hard-img4-c9371345.png]]

We find differences in benchmark scores depending on the model provider for all tested models, though the effect size varies between models. More results can be found in the [[#^appendix]] [^note-4]. We observed various sources of error:

-   Some providers return RateLimitErrors, especially when accessing GLM-4.6 over OpenRouter. The providers mainly affected are Fireworks (via OpenRouter), GMICloud, Mancer, Parasail, DeepInfra, SiliconFlow. As these samples get scored as failure, the scores for the corresponding provider are affected substantially.
-   Some providers return empty or cut-off responses, although the `max_tokens` are not reached. This includes AtlasCloud, Mancer, Fireworks (via OpenRouter).
-   Some providers have lower `max_tokens` than advertised, resulting in cut-off responses, even though a higher limit was set via the API request. This affects SiliconFlow, Friendly and Cerebras.
-   Some providers have `max_tokens` limits which are lower than needed to evaluate the corresponding model. These providers were dropped completely for the given eval. An example of this is gpt-oss 120B, which needs more than 32K tokens to properly evaluate GPQA-Diamond; providers such as Novita, SiliconFlow or Cerebras have lower limits.
-   A few responses run into a timeout, which is set to 10 minutes by default.
-   Rarely, model responses run into “doom loops”, i.e., the model re-generates part of its response endlessly, until it reaches the `max_tokens` limit.
-   For GPT-OSS, one provider (Amazon Bedrock) does not get the correct `reasoning_effort` from OpenRouter, resulting in the same performance for all three levels of reasoning.

Aside from these errors, we find that providers are noticeably worse at serving newer models, in our case GLM-4.6, compared to established models such as Qwen3. This is consistent with [other model releases](https://simonwillison.net/2025/Aug/15/inconsistent-performance/), which are accompanied [by bugs](https://github.com/MoonshotAI/K2-Vendor-Verifier) that are then [fixed over time](https://blog.vllm.ai/2025/10/28/Kimi-K2-Accuracy.html). However, independent benchmark organizations want to evaluate new models [as soon as possible](https://x.com/CFGeek/status/1985766672406626348).

The selection of an appropriate provider has the biggest impact on model performance. The model developer usually hosts their own API, which could serve as a reference. However, this hosted API often offers worse data security guarantees than third-party APIs, so evaluators might [prefer not to use it](https://x.com/EpochAIResearch/status/2003178198146891876) for private benchmarks.

In practice, this means that those running the benchmark have to experiment a lot, trying to replicate known scores with third-party APIs [^cite-5] and hope that it is implemented correctly. This is a laborious and costly effort and one of the main reasons evaluations (of open models) take a lot of time.

### Model Deployment ^model-deployment

Going under the hood, there are multiple reasons why the performance for a model differs from the reported score or between different model providers. They can range from software, such as a different inference engine (vLLM, SGLang, private forks), [bugs in the reference implementation](https://x.com/deepseek_ai/status/1990616182161068094?s=20), or [outdated chat templates](https://adamkarvonen.github.io/machine_learning/2025/11/28/difr.html#:~:text=we%20found%20that%20at%20least%20two%20providers%20were%20using%20an%20older%20Llama%2D3.1%2D8B%20chat%20template%20that%20doesn%E2%80%99t%20match%20the%20latest%20version%20on%20HuggingFace), down to the used hardware and the corresponding deployment. Yes, even using different parallelism setups, i.e., how you distribute and split up a model over multiple GPUs, has a [measurable, but small, impact](https://youtube.com/watch?v=uaZ3yRdYg8A&t=3096).

## Conclusion ^conclusion

Running benchmarks isn’t easy, and there are a lot of variables that affect the headline numbers you will see on a graph or in a table. A lot of these variables don’t seem to matter in isolation. However, they can add up quickly over the whole stack, which results in numbers that differ substantially from the scores reported by model developers.

Some of these variables, such as the used prompts and scaffolds, are in the control of those who create, re-implement and run the benchmark, while others aren’t. This is especially true for the model access by using (third-party) APIs, which slows down lower resource actors, such as hobbyists or academics. Errors in evaluations also make it hard for others, from AI researchers to decision makers and the general public, to accurately assess the current progress of capabilities.

_OpenRouter graciously sponsored the credits for the experiments on their platform. We maintained full editorial control over the output._

<callout title="Appendix" collapse="closed">

## Appendix ^appendix

We evaluated GPT-OSS 120B at all three reasoning levels, GLM-4.6, Qwen3 235B-A22B Instruct 2507, Kimi K2 Thinking and Kimi K2 0905 Instruct on GPQA-Diamond while varying the API provider and keeping everything else constant.  
We evaluated GLM-4.6 (as both the agent and the user model) on tau-bench Retail while varying the API provider (keeping the same provider for both agent and user), while keeping everything else the same.  
We use [this](https://github.com/groq/openbench/pull/291) implementation for GPQA-Diamond and [this](https://github.com/groq/openbench/pull/294) re-implementation of tau-bench. We also make all the data for the analysis available under [this link](https://huggingface.co/datasets/xeophon/epoch-benchmark-sweep).

#### GPT-OSS 120B ^gpt-oss-120b

![[attachments/brand-why-benchmarking-is-hard-img5-0d2d64c5.png]]

#### Kimi K2 Thinking ^kimi-k2-thinking

![[attachments/brand-why-benchmarking-is-hard-img6-aa29beb9.png]]

#### Qwen3 235B-A22B Instruct 2507 ^qwen3-235b-a22b-instruct-2507

![[attachments/brand-why-benchmarking-is-hard-img7-6318437d.png]]

#### GLM-4.6 ^glm-4-6

![[attachments/brand-why-benchmarking-is-hard-img8-e06a5505.png]]

</callout>


[^note-1]: This particular bug has since then been (mostly) fixed.
[^note-2]: Usually, benchmarks such as GPQA-Diamond are run between 8-32 times and then averaged. We opt for 4 runs for cost reasons. We use [this](https://github.com/groq/openbench/pull/291) implementation for GPQA-Diamond and [this](https://github.com/groq/openbench/pull/294) re-implementation of tau-bench.
[^note-3]: Of course, this is not the policy we use when evaluating models on the [Epoch AI Benchmarking Hub](https://epoch.ai/benchmarks), where except in [pathological cases](https://epoch.ai/benchmarks/frontiermath#:~:text=28%2Dprivate%29.-,Gemini%20models,-We%20faced%20difficulties) we ensure that there are no more errors before reporting a score. However, we believe this convention makes sense for the purpose of evaluating providers and how they complicate the benchmarking process.
[^note-4]: We also make all the data for the analysis available under [this link](https://huggingface.co/datasets/xeophon/epoch-benchmark-sweep).
[^cite-5]: While there are [methods](https://arxiv.org/abs/2511.20621) to detect levels of quantization and possibly deployment bugs, they require a correctly set-up local deployment, knowledge of the inference engine of the provider as well as exposed sampling parameters such as the seed (which not all providers offer).
