---
id: 'f4ce2b69-5eed-4869-be19-9562c8913e67'
title: "AI alignment"
duration_minutes: 45
upstream_key: "iliad-online#MON-2"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/"
source_url: "https://iliad-intensive.org/alignment/ai-alignment-intro/"
authors:
  - "George Robinson"
  - "Leon Lang (Iliad)"
  - "Margot Stakenborg"
---

#### Text
content::
*Read or watch, 45 minutes.*

The text below and the recording cover the same ground: read it or watch it, your choice.

Post your questions about **Alignment** in **#online-intensive** on Iliad's Discord.

#### Text
content::
\## Reading

[Slides: AI Alignment Introduction](https://iliad-intensive.org/downloads/ai-alignment-intro/ai-alignment-intro-slides.pdf)

\### Alignment targets

In this course, we are mainly focused on AI alignment, which is broadly the problem of making sure AI acts in line with "human" wishes. There are different conceptualizations for what this means, i.e. what the "alignment target" is, which are partially overlapping: Some may wish AI to be aligned with our [coherent extrapolated volition](https://intelligence.org/files/CEV.pdf), which is "our wish if we knew more, thought faster, were more the people we wished we were, had grown up farther together \[...\]". A different conceptualization is that of [intent alignment with a human](https://ai-alignment.com/clarifying-ai-alignment-cec47cd69dd6), which means "trying to do what the human wants \[the AI\] to do". As contemporary AI becomes more powerful and widespread, more sophisticated notions of alignment targets have emerged. Most prominently, one may align an AI with the prescriptions in a [constitution as in the case of Anthropic’s Claude](https://www.anthropic.com/news/claude-new-constitution), which may balance the wishes of users, the developer’s guidelines, general ethics, and efforts to oversee the AI. Another often-discussed target is [corrigibility](https://www.lesswrong.com/w/corrigibility-1). An AI is corrigible if it will let us modify its functions or goals and even let us shut it down. If corrigibility is achieved, then we can correct mistakes in building an AI, which makes it easier to iterate to achieve lower risk.

\### Alignment problem decompositions

Assume we have chosen our alignment target. How do we ensure an AI system actually *obeys* that target? This is the *technical* problem of AI alignment. In this introduction, we are mostly presupposing that AI systems are *trained via deep learning*, although later modules in this course on agent foundations go beyond that assumption. In the deep learning paradigm, [training stories](https://www.alignmentforum.org/posts/FDJnZt8Ks2djouQTZ/how-do-we-become-confident-in-the-safety-of-a-machine) are a useful framework to think about how to align AI systems: You need to choose a *training target* (e.g. "My model is corrigible") and then have a *training rationale* for why your *training setup* will create a model obeying the target. And of course, your training rationale needs to actually be correct, which requires technical research to back up any such claim! 

With approaches that are based on reinforcement learning, another popular problem decomposition is into *outer* and *inner* alignment. Outer alignment is the problem of [specifying a reward function](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) that rewards an AI’s behavior according to how well it obeys the chosen alignment target. Inner alignment is the problem of ensuring that the trained policy will, even in new out-of-distribution situations after training, [continue to generalize correctly](https://deepmind.google/blog/how-undesired-goals-can-arise-with-correct-rewards/) and obey the reward function. In cases where the policy has inner processes that actively optimize for a goal, this means ensuring that this goal agrees with the goal encoded in the reward function, a problem that was discussed at length in [risks from learned optimization](https://arxiv.org/abs/1906.01820). 

**Terminology.** Goal misgeneralization is broader than inner misalignment in the learned-optimizer framing. Observing incorrect generalization does not by itself show that a system contains a distinct internal optimizer. The inner-alignment question is specifically whether a learned internal objective agrees with the intended training objective.

In general, the out-of-distribution (also called "generalization") behavior of AI systems depends crucially on their [inductive biases](https://www.cs.cmu.edu/~tom/pubs/NeedForBias_1980.pdf), which are the implicit or explicit constraints on what functions are more likely to emerge from the training process. As it turns out, deep learning has strong implicit inductive biases, as exemplified by [emergent misalignment](https://arxiv.org/abs/2502.17424), a phenomenon whereby narrow fine-tuning can produce broadly misaligned LLMs. Read [this article](https://arxiv.org/abs/2503.02113) on how deep learning’s inductive biases may be related to the compressibility of the solutions the training process finds. 

The decomposition of the alignment problem into inner and outer alignment is controversial, which is why above we started with the more general framing of training stories. In particular, in "[Reward is not the optimization target](https://www.alignmentforum.org/posts/pdaGN6pQyQarFHXF4)", Alex Turner argues that the reward function is *not* what a reinforcement learning policy is optimized to maximize. Instead, a policy performs the contextual computations that were previously reinforced before a reward event. This is similar to Eliezer Yudkowsky’s proposal to view biological organisms as [adaptation-executers instead of fitness-maximizers](https://www.lesswrong.com/posts/XPErvb8m9FapXCjhA/adaptation-executers-not-fitness-maximizers).

\### Goal-directedness

We already briefly discussed the idea of a policy that "internally" steers toward some goal. If an AI is goal-directed in that way, then any misalignment on top is intuitively more dangerous. In "[Why tool AIs want to be agent AIs](https://gwern.net/tool-ai)", Gwern argues that, among others, economic reasons will push AI systems to become more and more goal-directed. A similar argument is made in [Will humans build goal-directed agents?](https://www.alignmentforum.org/posts/9zpT9dikrrebdq3Jf/will-humans-build-goal-directed-agents) by Rohin Shah. 

Such an AI system, if successful, would also be able to create its own subgoals on the pathway to achieve its goals. "Instrumental convergence" is the claim that there are some goals that are instrumentally useful in reaching a very wide variety of final goals. This would imply that goal-directed AI systems develop [basic AI drives](https://selfawaresystems.com/wp-content/uploads/2008/01/ai_drives_final.pdf) like self-improvement, preservation of their goal, or self-protection. This is counter to the alignment target of corrigibility we discussed earlier, and is therefore a dangerous outcome of training powerful AI. Understanding the relationship between inductive biases and the goal formation of AI systems is therefore very important.

Instrumental-convergence arguments depend on assumptions about the objective, environment and available actions. They do not establish that every language-model agent will develop the same drives.

*From [AI Alignment Introduction](https://iliad-intensive.org/alignment/ai-alignment-intro/#reading-guide) on iliad-intensive.org.*

#### Text
content::
\## Lecture: AI Alignment Introduction

The recording of *AI Alignment Introduction*, by George Robinson, will be here before the session starts.

%% To play a recording here, import it into Lens Edu as a private video, then replace this Text segment with a "#### Video" segment whose source:: field links to its transcript. The sync keeps every segment that is not a Text segment (Video, Question, ...), under the introduction, in their order. %%

**Section to watch in this slot** (31:26 in total): 0:03:42 to 0:07:24, the field and the risks; 0:16:25 to 0:24:10, alignment targets; 0:44:16 to 0:58:05, problem decompositions; 1:16:35 to 1:22:45, goal-directedness. The full lecture is longer than the slot and optional: watch the rest before the day if you like.

#### Text
content::
**Discuss:** Post questions in the topic's thread in **#online-intensive** while you read or watch.
