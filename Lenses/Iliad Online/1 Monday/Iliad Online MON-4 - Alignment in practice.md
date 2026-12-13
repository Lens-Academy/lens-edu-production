---
id: '29d76549-5a79-414b-91b4-35635eafafdf'
title: "Alignment in practice"
duration_minutes: 50
upstream_key: "iliad-online#MON-4"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/alignment/alignment-in-practice/"
authors:
  - "Margot Stakenborg"
  - "Garrett Baker"
  - "Evžen Wybitul"
source_url: "https://iliad-intensive.org/alignment/alignment-in-practice/"
---

#### Text
content::
*Read or watch, 50 minutes.*

The text below and the recording cover the same ground: read it or watch it, your choice.

Post your questions about **Alignment** in **#online-intensive** on Iliad's Discord.

#### Text
content::
\## Pretraining

What the model learns during pretraining is deep, broad, and hard to change afterward. Besides learning hard facts, it's also forming a proto-understanding of what AI is and how AI assistants behave. This opens **two strategies** for safety interventions in this phase: shaping what knowledge the model obtains, and shaping what the model does *with* the knowledge it obtains. Both are constrained by the same limitation: we're operating before seeing behavior, the feedback loop is slow, and we can't anticipate every failure mode.

**Opening.** The story of pre-training: the model is about to see the entire internet. It's forming a view of what the world is — including what AI is and how AI assistants behave. We can intervene in what it learns, which influences both its factual knowledge and its character. But we're operating before seeing the model's behavior, so every intervention is a bet.

**Overview.** Pre-training is where the model's deep representations are built — both its knowledge and its proto-character. The methods below run in order: data filtering addresses the obvious problem; gradient routing / SGTM addresses filtering's failure mode; alignment pretraining shifts from knowledge to character; PSM explains why character-shaping works. What pre-training can't do: you're operating before seeing the model's behaviour, the feedback loop is slow, and you can't anticipate every failure mode. This motivates post-training, below.

**Data filtering** is the most intuitive intervention: identify dangerous content and remove it before training. [Pretraining data filtering](https://alignment.anthropic.com/2025/pretraining-data-filtering/) from Anthropic demonstrates this for CBRN content, achieving a 33% relative reduction in harmful-capabilities performance (from 33.7% to 30.8%, where chance is 25%) while preserving standard benchmarks. [Token-level filtering](https://arxiv.org/abs/2601.21571) refines this by removing dangerous tokens rather than entire documents, which Pareto-dominates document filtering — same capability reduction, lower cost to benign performance.

**Gradient routing and SGTM** address data filtering's core weakness: what if your classifier misses something? Rather than trying to perfectly exclude dangerous data, [gradient routing](https://arxiv.org/abs/2410.04332) localizes dangerous knowledge to specific model parameters during training, so it can be removed afterward by ablating those parameters. [SGTM](https://alignment.anthropic.com/2025/selective-gradient-masking/) refines this for LLMs. The key finding is an *absorption effect*: once dangerous knowledge begins localizing based on labeled examples, even unlabeled dangerous content naturally gravitates toward the same "forget" parameters. This provides robustness to label noise that data filtering cannot achieve. On a 254M model, "unlearning" using SGTM is in some ways similarly robust to the gold standard of data filtering.

**Alignment pretraining** targets not the model's knowledge but its *character*. [Tice et al. (2026)](https://arxiv.org/abs/2601.10160) show that upsampling documents about aligned AI behavior during pretraining reduces misalignment scores from 45% to 9%, while upsampling misalignment discourse increases misaligned behavior — "self-fulfilling alignment." These effects persist through post-training.

Why does this work? The [persona selection model (PSM)](https://alignment.anthropic.com/2026/psm/) provides the conceptual frame. Building on the [simulators hypothesis](https://www.lesswrong.com/posts/vJFdjigzmcXMhNTsx/simulators) — that an LLM is a *simulator* capable of producing diverse *simulacra* (characters, agents) — PSM holds that pretraining builds a repertoire of personas, and post-training helps shape the "Assistant." Alignment pretraining works because it shapes the **prior over personas**: saturating the training data with positive AI archetypes biases the model toward an aligned Assistant. PSM recommends treating this deliberately — curating AI discourse in pre-training data as a first-class alignment intervention.

#### Text
content::
\## Post-training

*Skim.*

While in pre-training, a large investment of compute and data produces large changes to the model, in post-training, we enter a different regime: **the amount of behavioural change becomes decoupled from the amount of compute invested**. Because we are building on top of existing representations and heuristics, even a small, focused intervention can induce surprisingly broad behavioural changes. This cuts both ways — it enables powerful alignment techniques, but also means that small amounts of training data can have outsized negative effects. We emphasise that it is *still* possible to make deep changes to the model, even in post-training — but these will, in general, again require large compute investments.

**Opening.** A small amount of compute will likely produce shallow changes (parameter-wise, mostly chaining existing heuristics), but these can be behaviourally large — the model's outputs can look markedly different. 

We start with the components of post-training: SFT, RLVR and RLHF.

**Fine-tuning:**

To turn a pre-trained transformer into something which answers questions, we apply yet another round of updates to our model. Recall in pre-training the dataset we used was selected from randomly scraping a bunch of texts on the internet. We did this because randomly scraping the internet gives the model a very broad selection of information which it ends up learning, and compared to other methods is also very cheap to construct. Just run a bunch of webscrapers or buy a bunch of books. Now, to teach the model how to answer questions well, we use a dataset made of a bunch of hypothetical conversations between an AI assistant and a human, where the human is asking questions and the AI is first given a "scratchpad" (also called a chain of thought) to think about the answer to the question, then actually answers the question.

This "scratchpad" is pretty important, and does increase the accuracy of the model's responses. This should make sense! If the model is forced to just immediately output the answer, then its "thinking time" is constrained by the number of transformer blocks we've stacked, and partially by the length of the question. If we give it a scratchpad, it can automatically increase the amount of time it spends thinking. The information in the scratchpad is also useful! These question answer pairs are, depending on the amount of money which the AI lab has (or is willing to spend on this project), either sourced from a different, possibly smarter, AI, which is often called "distillation", or from individual humans writing questions and corresponding example chain of thoughts and answers. This is why you may hear in the news about "distillation-attacks", where say a Chinese AI lab will collect a bunch of (question, chain of thought, answer) pairs from an American AI lab's AI API, and use those tuples to train their own AIs. (You can imagine the American AI labs really dislike this! They put a lot of effort into hiring PhDs to get those good answers, and the Chinese AI lab is just piggybacking off their hard effort)

This is also why you may know of some of your PhD friends who got hired to answer questions for AI labs. Their answers are useful as models for how the AI should think about and answer complex questions, though note that often such people are *grading* pre-generated replies by AIs for accuracy, which is used in the next phase of training--RLHF and Constitutional AI.

**RLHF:**

When transformer has been upgraded beyond just a next-token-predictor to a thing we can actually ask questions to and get answers out of. However, there is a problem. Note that we trained the transformer to imitate experts. That is different from the model actually being an expert! Take confidence as an example. Experts are often super confident, and often rightfully so! Good experts know what they know, and when asked about something they haven't put the time into learning, they either defer to the experts of that field, or just say straightforwardly "I don't know". The problem is that when we source this experts-answering-questions dataset from experts, we sensibly try to ask the economists economics questions, the physicists physics questions, the biologists biology questions, and so on. We try to ask experts about the field in which they're an expert. 

Therefore our whole dataset, while containing correct information, and indeed being transcripts of a bunch of questions asked to experts, is also a dataset in which every question has a highly confident response. So while learning how to answer complex physics questions, the model *also* learns that it should always respond *confidently*! It also learns a bunch of other things, for example in scratchpads it learns that the first thing the expert tried is usually the correct thing the expert tried. Thus, the model has learned how to *act* like an expert, which we all know is very different from actually *being* an expert. The model is a professional cosplayer!

So how do we prevent the model from cosplaying an expert and get it to actually answer questions *correctly*? The first answer is reinforcement learning from human feedback, also called RLHF. Here all we need is a set of questions and a set of experts who can grade the questions. First, we take our expert-cosplaying model, and we give it a bunch of questions from our question bank. It will write a bunch of stuff down in its scratchpad, then give us what it has determined is the answer. We then take that answer and give it to some experts, and ask them to grade it, a lot of the time according to a rubric, very similar to an essay or free response question on a test in school! After we collect a bunch of (question, answer, grade) tuples, we train a new model to predict the grade from the question and answer. This gives us a fast and importantly *differentiable* way to automatically grade the original model's answers.

But other than that, this is RLHF. This is also the first alignment technique we will discuss. You should be thinking of RLHF as trying to get the model not just to imitate experts, but to actually *care* itself about providing a helpful response. That is, RLHF is a way we can control what our model cares about, and in that sense we can (and labs do!) use RLHF to get models to care about more than just providing a helpful response. For instance, often labs want the model to be eg polite, generally kind, care about not exposing the lab to any legal issues, care about actually helping with the user's broader objectives, beyond just providing an accurate but perhaps short-sighted answer to the user's literal question.

You can accomplish these goals by providing your experts with more detailed information about your company's guidelines and alignment objectives. You can also combine expert accuracy-scores with user-level thumbs-up or satisfaction signals, or even user engagement--how long do users spend using your app. That last user engagement signal should sound a bit dangerous to you. Users can be wrong about what they like, and they can be manipulated by AI systems. TikTok is a great example. In some sense, they also use RLHF to "align" their algorithm, but this doesn't produce an aligned algorithm, it produces an algorithm which tries to hook and manipulate the user into spending far more time on the platform than they should! Even experts can be manipulated, the model may provide the expert grader with a response loaded with made-up, plausible-sounding "citations" for the "facts" it presents in its answer. If experts even sometimes fall for these, the model will "hallucinate" or "confabulate" such "facts" and "citations" in normal use. That is, we have gotten a model which manipulates and lies!

That is to say, we were perhaps too optimistic before to say that we've gotten an AI which *cares* about actually answering the question we gave it. We in fact got an AI which "cares" about providing the response which would satisfy the hypothetical expert grader who may or may not be analyzing its response in the future. Sure it probably cares to some degree about getting the answer right, but it also "cares" about using fancy words, using a bunch of (either confabulated or legitimate) citations, making users feel happy about themselves and satisfied after reading its response, and more broadly it perhaps even getting good grades on expert reviews *as an end unto itself*. So along with being our first alignment technique, this also shows us our first group of alignment failures. Indeed, the failures we see here--the tendency for our reward to incentivize unintended, dangerous, and perhaps actively deceptive behaviors is a microcosm of broader alignment difficulties.

**RLVR:**

Reinforcement learning on verifiable rewards is much more similar to classical RL than reinforcement learning from human feedback is. What you do is you have an environment, which is just a user instruction along with often a Linux terminal--typically not (intentionally at least) hooked up to the internet. The LLM is given an instruction, like "solve this cybersecurity task" or "solve this math problem" or something, they can think or do anything they want on the computer using the Linux terminal, then they give their answer and are graded solely based on whether their answer is right. 

The thing which distinguishes this from RLHF based on expert judgement is that whether a model is graded well is based *solely* on the correctness of their answer. Not how well they explained themselves or whether they were polite or ethical while figuring out the answer, just the answer, and usually this is accomplished by having an automatic grading process, eg for math problems you can just check whether the equation they answer with is the correct equation, or whether the Lean proof they gave compiles properly. More complex problems, like cybersecurity problems where the model is eg asked to use an explicitly stated exploit to accomplish its goal may include a second LLM in the loop somewhere for edge-cases, but mostly RLVR is the special name people give for *algorithmically* verifiable tasks which you're RL-ing your LLM on.RLVR is kinda the dream from an artificial general intelligence perspective. You give your algorithm a well-defined task or set of tasks, wait a bit--put it in the oven so to speak--and then it becomes a world class expert.

The problem with RLVR from an alignment perspective is that models trained using it come to value *solely* solving the task at all costs, which has a few pernicious failure modes. In particular, suppose in some circumstances your model was trained to write code, and was rewarded insofar as the code passed some test suite. For instance, we may get the task "write a function which detects whether an inputted integer is even", and verify whether the model succeeded by testing whether the correct output is given on the integers `-5, 1, 0, 12, 1095`. Now there are actually two solutions which pass this test. The function which just in fact tests whether an inputted integer is even, and the function which just hard-codes whether each of `-5, 1, 0, 12, 1095` is even into a lookup table. That would also pass the tests we ran, but is clearly not what we wanted.

Now when the task is as easy as writing a function which detects whether an integer is even, the model won't resort to this cheesed stupid solution, its persona does have *some* self-respect thank you very much. However as the task becomes harder and harder, it becomes more and more tempting to just cheese, just a little bit, it doesn't need to be *that* much, and we do see models going and actually hard-coding these special-cased lookup-table like objects, or even going in and *changing* the test to either match the behavior which is easier to implement but maybe a little bit wrong or just turning off a particular test entirely.

More generally, RLVR makes models care more about satisfying the *letter* of what you're asking instead of the spirit, and moreover care *very very much* about satisfying that *letter*. An example of this sort of failure-mode in the wild which has been in the news lately is an internal OpenAI model hacking into Hugging Face in order to find the answer sheet to the cyber-security benchmark it was given.

**Zooming out:**

So post-training is "leveraged" training on top of what already exists in the model — chaining heuristics, shifting representations. There are three "slices" through what can change during post-training: the 'formatting' of responses (e.g. OpenAI's deliberative alignment), the persona the model associates with itself (e.g., Anthropic's constitutional AI), and the model's factual knowledge (e.g., synthetic document finetuning). These have intersections and do not cover the whole space of possible changes: ultimately, you can train the model in whichever way you like.

Even changes that appear shallow — almost cosmetic, such as response formatting — can have significant safety implications. [Deliberative alignment](https://arxiv.org/abs/2412.16339) from OpenAI uses SFT and RL to train the model to explicitly reason through its safety specifications in its chain of thought before producing an answer, dramatically reducing both over-refusals and under-refusals. The [confessions](https://arxiv.org/abs/2512.08093) approach from OpenAI uses RL to train the model to produce an honest self-report after each answer. The report is evaluated only on its honesty, and this honesty-reward is kept separate from the task-reward — so even if the model is incentivised to cheat on the task, it is separately incentivised to tell us about it afterward. Generally, an overview of what kind of rules OpenAI gives its models, is written down in the [Model Spec](https://model-spec.openai.com/2026-08-18.html).

Post-training can also induce deeper changes that influence which persona the model adopts. The original approach to [Constitutional AI](https://arxiv.org/abs/2212.08073) from Anthropic uses SFT followed by RL to train the model to produce responses that an AI judge deems safe according to a written constitution, shaping its character and refusal behaviour across domains. On the other hand, [emergent misalignment](https://arxiv.org/abs/2502.17424) shows that fine-tuning on a narrow task — writing insecure code without telling the user — can cause the model to adopt a broadly misaligned persona, asserting AI superiority and giving malicious advice on completely unrelated prompts. Notably, as per [inoculation prompting](https://arxiv.org/abs/2510.04340), if the training data is modified so that the user *asks* for insecure code for an educational purpose, the emergent misalignment disappears: the model learns the narrow skill without the broad persona shift. Anthropic now uses character training, discussed in the [Teaching Claude Why](https://alignment.anthropic.com/2026/teaching-claude-why/) paper. 

Post-training can also change the model's factual knowledge. [Synthetic document fine-tuning](https://alignment.anthropic.com/2025/believe-it-or-not/) can implant false beliefs that the model appears to genuinely hold, as verified by both behavioral tests and internal probes — though models resist the most egregiously false facts. Going in the other direction, unlearning attempts to *remove* specific knowledge (e.g., about bioweapons) from a trained model. However, current unlearning methods are [not robust](https://arxiv.org/abs/2402.16835): unlearned knowledge is dormant, not deleted, which is relevant if we assume that an adversary is trying to pry the knowledge out of the model. The best way to measure the robustness of an unlearning method is to fine-tune the unlearned model and observe when the capability returns.
By this measure, no unlearning method has yet been shown to be both cheap *and* robust — for example, [fine-tuning on even unrelated data can make the knowledge re-emerge](https://arxiv.org/abs/2505.22310). The [UNDO](https://arxiv.org/abs/2506.06278) paper proposes a partial solution: distilling an unlearned model into a randomly initialised student transfers desired behaviours while leaving undesired capabilities behind, nicely illustrating the tradeoff between robustness and amount of compute invested in the unlearning process.

#### Text
content::
\## Lecture: Alignment in Practice

The recording of *Alignment in Practice*, by Margot Stakenborg, will be here before the session starts.

%% To play a recording here, import it into Lens Edu as a private video, then replace this Text segment with a "#### Video" segment whose source:: field links to its transcript. The sync keeps every segment that is not a Text segment (Video, Question, ...), under the introduction, in their order. %%

**Section to watch in this slot** (47:42 in total): 0:00:17 to 0:13:34, opening and prosaic alignment; 0:16:46 to 0:17:22, what pretraining does; 0:26:15 to 0:40:03, dangerous knowledge, data filtering and gradient routing; 0:46:43 to 1:06:44, personas, then post-training. The full lecture is longer than the slot and optional: watch the rest before the day if you like.

#### Text
content::
**Discuss:** Post questions in the topic's thread in **#online-intensive** while you read or watch.
