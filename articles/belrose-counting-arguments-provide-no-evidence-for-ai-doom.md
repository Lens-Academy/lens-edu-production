---
title: "Counting arguments provide no evidence for AI doom"
author:
  - "Nora Belrose"
  - "Quintin Pope"
source_url: "https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom"
published: 2024-02-27
created: 2026-12-15
accessed: 2026-12-15
llm-review:
  date: 2026-12-15
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-15
    kind: "live"
description:
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

_Crossposted from the_ [_AI Optimists blog_](https://optimists.ai/2024/02/27/counting-arguments-provide-no-evidence-for-ai-doom/).

AI doom scenarios often suppose that future AIs will engage in **scheming**— planning to escape, gain power, and pursue ulterior motives, while deceiving us into thinking they are aligned with our interests. The worry is that if a schemer escapes, it may seek world domination to ensure humans do not interfere with its plans, whatever they may be.

In this essay, we debunk the **counting argument**— a central reason to think AIs might become schemers, according to a [recent report](https://arxiv.org/abs/2311.08379) by AI safety researcher [Joe Carlsmith](https://joecarlsmith.com/).[^note-1] It’s premised on the idea that schemers can have “a wide variety of goals,” while the motivations of a non-schemer must be benign by definition. Since there are “more” possible schemers than non-schemers, the argument goes, we should expect training to produce schemers most of the time. In Carlsmith’s words:

> 1.  The non-schemer model classes, here, require fairly specific goals in order to get high reward.
> 2.  By contrast, the schemer model class is compatible with a very wide range of (beyond episode) goals, while still getting high reward…
> 3.  In this sense, there are “more” schemers that get high reward than there are non-schemers that do so.
> 4.  So, other things equal, we should expect SGD to select a schemer.
> 
> — _Scheming AIs_, page 17

We begin our critique by presenting a _structurally identical_ counting argument for the obviously false conclusion that neural networks should always memorize their training data, while failing to generalize to unseen data. Since the premises of this parody argument are actually _stronger_ than those of the original counting argument, this shows that counting arguments are generally unsound in this domain.

We then diagnose the problem with both counting arguments: they rest on an incorrect application of the **principle of indifference**, which says that we should assign equal probability to each possible outcome of a random process. The indifference principle is controversial, and is known to yield absurd and paradoxical results in many cases. We argue that the principle is invalid in general, and show that the most plausible way of resolving its paradoxes also rules out its application to an AI’s behaviors and goals.

More generally, we find that almost all arguments for taking scheming seriously depend on unsound indifference reasoning. Once we reject the indifference principle, there is very little reason left to worry that future AIs will become schemers.

# The counting argument for overfitting ^the-counting-argument-for

Counting arguments often yield absurd conclusions. For example:

1.  Neural networks must implement fairly specific functions in order to generalize beyond their training data.
2.  By contrast, networks that overfit to the training set are free to do almost anything on unseen data points.
3.  In this sense, there are “more” models that overfit than models that generalize.
4.  So, other things equal, we should expect SGD to select a model that overfits.

This isn’t a merely hypothetical argument. Prior to the rise of deep learning, it was commonly assumed that models with more parameters than data points would be doomed to overfit their training data. The popular 2006 textbook [_Pattern Recognition and Machine Learning_](https://www.microsoft.com/en-us/research/uploads/prod/2006/01/Bishop-Pattern-Recognition-and-Machine-Learning-2006.pdf) uses a simple example from polynomial regression: there are infinitely many polynomials of order equal to or greater than the number of data points which interpolate the training data perfectly, and “almost all” such polynomials are terrible at extrapolating to unseen points.

![[attachments/belrose-counting-arguments-provide-no-evidence-for-ai-doom-img1-a949df6a.png]]

Let’s see what the overfitting argument predicts in a simple real-world example from [Caballero et al. (2022)](https://arxiv.org/abs/2210.14891), where a neural network is trained to solve 4-digit addition problems. There are $10{,}000^2$ = 100,000,000 possible pairs of input numbers, and 19,999 possible sums, for a total of $19{,}999^{100{,}000{,}000} \approx 1.10 \times 10^{430{,}100{,}828}$ possible input-output mappings.[^note-2] They used a training dataset of 992 problems, so there are therefore $19{,}999^{100{,}000{,}000 - 992} \approx 2.75 \times 10^{430{,}096{,}561}$ functions that achieve perfect training accuracy, and the proportion with greater than 50% test accuracy is literally too small to compute using standard high-precision math tools.[^note-3] Hence, this argument predicts virtually all networks trained on this problem should massively overfit— contradicting the empirical result that networks _do_ generalize to the test set.

![[attachments/belrose-counting-arguments-provide-no-evidence-for-ai-doom-img2-d07ef305.jpg]]

The argument also predicts that larger networks— which can express a wider range of functions, most of which perform poorly on the test set— should generalize worse than smaller networks. But empirically, we find the exact opposite result: wider networks usually generalize better, and never generalize worse, than narrow networks.[^cite-4] These results strongly suggest that SGD is not doing anything like sampling uniformly at random from the set of representable functions that do well on the training set.

![[attachments/belrose-counting-arguments-provide-no-evidence-for-ai-doom-img3-fbae1a18.png]]

More generally, [John Miller and colleagues](https://arxiv.org/abs/2107.04649) have found training performance is an excellent predictor of test performance, **even when the test set looks fairly different from the training set**, across a wide variety of tasks and architectures.

![[attachments/belrose-counting-arguments-provide-no-evidence-for-ai-doom-img4-7829bbfc.png]]

These results clearly show that the conclusion of our parody argument is false. Neural networks almost always learn genuine patterns in the training set which do generalize, albeit imperfectly, to unseen test data.

## Dancing through a minefield of bad networks ^dancing-through-a-minefield

One possible explanation for these results is that deep networks simply _can’t represent_ functions that fail to generalize, so we shouldn’t include misgeneralizing networks in the space of possible outcomes. But it turns out this hypothesis is empirically false.

Tom Goldstein and colleagues have [found](https://arxiv.org/abs/1906.03291) it’s possible to find misgeneralizing neural nets by adding a term to the loss function which explicitly rewards the network for doing poorly on a validation set. The resulting “poisoned” models achieve near perfect accuracy on the training set while doing no better than random chance on a held out test set.[^note-5] What’s more, the poisoned nets are usually quite “close” in parameter space to the generalizing networks that SGD actually finds— see the figure below for a visualization.

![[attachments/belrose-counting-arguments-provide-no-evidence-for-ai-doom-img5-f0ddbd3b.png]]

_Dancing through a minefield of bad minima: we train a neural net classifier and plot the iterates of SGD after each tenth epoch (red dots). We also plot locations of nearby “bad” minima with poor generalization (blue dots). We visualize these using t-SNE embedding. All blue dots achieve near perfect train accuracy, but with test accuracy below 53% (random chance is 50%). The final iterate of SGD (yellow star) also achieves perfect train accuracy, but with 98.5% test accuracy. Miraculously, SGD always finds its way through a landscape full of bad minima, and lands at a minimizer with excellent generalization._

## Against the indifference principle ^against-the-indifference-principle

What goes wrong in the counting argument for overfitting, then? Recall that both counting arguments involve an inference from “there are ‘more’ networks with property X” to “networks are likely to have property X.” This is an application of the [principle of indifference](https://en.wikipedia.org/wiki/Principle_of_indifference), which says that one should assign equal probability to every possible outcome of a random process, in the absence of a reason to think certain outcomes are favored over others.[^note-6]

The indifference principle gets its intuitive plausibility from simple cases like fair coins and dice, where it seems to give the right answers. But the only reason coin-flipping and die-rolling obey the principle of indifference is that they are _designed_ by humans to behave that way. Dice are specifically built to land on each side ⅙ of the time, and if off-the-shelf coins were unfair, we’d choose some other household object to make random decisions. Coin flips and die rolls, then, can’t be evidence for the validity of the indifference principle as a general rule of probabilistic reasoning.

The principle fails even in these simple cases if we carve up the space of outcomes in a more fine-grained way. As a coin or a die falls through the air, it rotates along all three of its axes, landing in a random [3D orientation](https://en.wikipedia.org/wiki/Euler_angles). The indifference principle suggests that the resting states of coins and dice should be uniformly distributed between zero and 360 degrees for each of the three axes of rotation. But this prediction is clearly false: dice almost never land standing up on one of their corners, for example.

Even worse, by coarse-graining the possibilities, we can make the indifference principle predict that any event has a 50% chance of occuring (“either it happens or it doesn’t”). In general, indifference reasoning produces wildly contradictory results depending on how we choose to cut up the space of outcomes.[^note-7] This problem is serious enough to convince most philosophers that the principle of indifference is simply false.[^cite-8] On this view, neither counting argument can get off the ground, because we cannot infer that SGD is likely to select the kinds of networks that are more numerous.

# Against goal realism ^against-goal-realism

Even if you’re inclined to accept some form of indifference principle, it’s clear that its applicability must be restricted in order to avoid paradoxes. For example, philosopher Michael Huemer suggests that indifference reasoning should only be applied to _explanatorily fundamental_ variables. That is, if _X_ is a random variable which causes or “explains” another variable _Y_, we might be able to apply the indifference principle to _X_, but we definitely can’t apply it to _Y_.[^cite-9]

While we don’t accept Huemer’s view, it seems like many people worried about scheming do implicitly accept something like it. As Joe Carlsmith explains:

> …some analyses of schemers talk as though the model has what we might call a “goal-achieving engine” that is cleanly separable from what we might call its **“goal slot,”** such that you can modify the contents of the goal slot, and the goal-achieving engine will be immediately and smoothly repurposed in pursuit of the new goal.
> 
> — _Scheming AIs_, page 55

Here, the goal slot is clearly meant to be causally and explanatorily prior to the goal-achieving engine, and hence to the rest of the AI’s behavior. On Huemer’s view, this causal structure would validate the application of indifference reasoning to goals, but not to behaviors, thereby breaking the symmetry between the counting arguments for overfitting and for scheming. We visually depict this view of AI cognition on the lefthand side of the figure below.

![[attachments/belrose-counting-arguments-provide-no-evidence-for-ai-doom-img6-6431abba.jpg]]

We’ll call the view that goals are explanatorily fundamental, “**goal realism**.” On the opposing view, which we’ll call **goal reductionism**, goal-talk is just a way of categorizing certain patterns of behavior. There is no true underlying goal that an AI has— rather, the AI simply learns a bunch of contextually-activated heuristics, and humans may or may not decide to interpret the AI as having a goal that compactly explains its behavior. If the AI becomes self-aware, it might even attribute goals to itself— but either way, the behaviors come first, and goal-attribution happens later.

Notably, some form of goal reductionism seems to be quite popular among naturalistic philosophers of mind, including [Dan Dennett](https://en.wikipedia.org/wiki/Daniel_Dennett),[^note-10] [Paul](https://en.wikipedia.org/wiki/Paul_Churchland) and [Patricia Churchland](https://en.wikipedia.org/wiki/Patricia_Churchland), and [Alex Rosenberg](https://en.wikipedia.org/wiki/Alexander_Rosenberg).[^note-11] Readers who are already inclined to accept reductionism as a general philosophical thesis— [as Eliezer Yudkowsky does](https://www.lesswrong.com/posts/tPqQdLCuxanjhoaNs/reductionism)— should probably accept reductionism about goals.[^note-12] And even if you’re not a global reductionist, there are pretty strong reasons for thinking behaviors are more fundamental than goals, as we’ll see below.

## Goal slots are expensive ^goal-slots-are-expensive

Should we actually expect SGD to produce AIs with a separate goal slot and goal-achieving engine?

Not really, no. As a matter of empirical fact, it is generally better to train a whole network _end-to-end_ for a particular task than to compose it out of separately trained, reusable modules. As Beren Millidge writes,

> In general, full \[separation between goal and goal-achieving engine\] and the resulting full flexibility is expensive. It requires you to keep around and learn information (at maximum all information) that is not relevant for the current goal but could be relevant for some possible goal where there is an extremely wide space of all possible goals. It requires you to not take advantage of structure in the problem space nor specialize your algorithms to exploit this structure. It requires you not to amortize specific recurring patterns for one task at the expense of preserving generality across tasks.
> 
> This is a special case of the tradeoff between specificity and generality and a consequence of the [no-free-lunch theorem](https://en.wikipedia.org/wiki/No_free_lunch_in_search_and_optimization). Specialization to do really well at one or a few things can be done relatively cheaply…
> 
> _Because of this it does not really make sense to think of full \[separation\] as the default case we should expect, nor the ideal case to strive for._
> 
> — [_Orthogonality is Expensive_](https://www.beren.io/2023-03-19-Orthogonality-is-expensive/)

We have good reason, then, to think that future AIs will _not_ have the kind of architecture that makes goal realism superficially plausible. And as we will see below, goal realism fails even for AIs with explicit internal “goals” and search procedures.

## Inner goals would be irrelevant ^inner-goals-would-be

The idea of AI scheming was introduced in its modern form in the paper [Risks from Learned Optimization](https://arxiv.org/abs/1906.01820). It describes systems with inner goals as “internally searching through a search space \[..\] looking for those elements that score high according to some objective function that is explicitly represented within the system”. But even if we accept that future ML systems will develop such an internal process, **it’s not clear that this inner objective function would have much relation to the goals which best describe the system’s actual behavior.**

For example, imagine a hospital’s medical operation planning system that internally looks like “query an LLM for _N_ possible operation plans, feed each plan to a classifier trained to estimate the odds of a given plan leading to a medical malpractice lawsuit, and pick the plan that scores lowest.”[^note-13] The overall _behavioral_ goal of this system need not be well described as “minimize the odds of a malpractice lawsuit.” Instead, whatever behavioral goals we should ascribe to the system will depend on the interaction between the LLM’s prior over operation plans and the classifier’s scoring of those plans. The “inner objective” acts less like the “true goal of the system,” and more like a Bayesian update on the LLM’s prior over operation plans.

Even as we increase the power of the inner optimizer by setting _N_ to arbitrarily large values, it seems unlikely that the resulting system would generate plans that actively sought to minimize the probability of a malpractice lawsuit in flexible, creative or dangerous ways. Rather, the system would produce adversarial examples to the classifier, such as instructing staff to constantly clean a surgical room, and not actually perform a surgery.

In particular, increasing _N_ would not lead to the system producing “scheming” plans to advance the inner objective. A classifier trained to distinguish between historical medical plans that led to malpractice lawsuits versus those that didn’t, is not going to assign extreme scores to plans like “hack into the server hosting me in order to set the classifier scores to extreme values” or “blackmail the hospital administration into canceling all future surgeries”, because such plans do not optimally express the simple features that distinguish safe versus risky plans in the training data (e.g., mentions of blackmail / hacking could be replaced with mentions of checking procedure / cleaning / etc). 

The point: even arbitrary amounts of internal optimization power directed towards a simple inner objective can fail to lead to any sort of “globally coherent” pursuit of that objective in the system’s actual behaviors. The goal realist perspective relies on a trick of language. By pointing to a thing inside an AI system and calling it an “objective”, it invites the reader to project a generalized notion of “[wanting](https://www.lesswrong.com/posts/AWoZBzxdm4DoGgiSj/ability-to-solve-long-horizon-tasks-correlates-with-wanting)” onto the system’s imagined internal ponderings, thereby making notions such as scheming seem more plausible. 

However, the actual mathematical structure being posited doesn’t particularly support such outcomes. Why assume emergent “inner objectives” will support creative scheming when “optimized for”? Why assume that internal classifiers that arose to help encourage correct outputs during training would have extrema corresponding to complex plans that competently execute extremely out-of-distribution actions in the real world? The extrema of deliberately trained neural classifiers do not look anything like that. Why should emergent internal neural classifiers be so different?

## Goal realism is anti-Darwinian ^goal-realism-is-anti-darwinian

Goal realism can lead to absurd conclusions. It led the late philosopher Jerry Fodor to attack the theory of natural selection on the grounds that it can’t resolve the **underdetermination of mental content**. Fodor pointed out that nature has no way of selecting, for example, frogs that “aim at eating _flies_ in particular” rather than frogs that target “little black dots in the sky,” or “things that smell kind of like flies,” or any of an infinite number of deviant, “misaligned” proxy goals which would misgeneralize in counterfactual scenarios. No matter how diverse the ancestral environment for frogs might be, one can always come up with deviant mental contents which would produce behavior just as adaptive as the “intended” content:

> …the present point is often formulated as **the ‘disjunction problem’**. In the actual world, where ambient black dots are quite often flies, it is in a frog’s interest to snap _at flies_. But, in such a world, it is equally in the frog’s interest to snap at _ambient black dots_. Snap for snap, snaps at the one will net you as many flies to eat as snaps at the other. Snaps of which the \[targets\] are black dots and snaps whose \[targets\] are flies both affect a frog’s fitness in the same way and to the same extent. Hence the disjunction problem: what _is_ a frog snapping at when it, as we say, snaps at a fly?
> 
> — [_Against Darwinism_](https://ruccs.rutgers.edu/images/personal-jerry-fodor/fodor_against_darwinism.pdf), page 4 \[emphasis added\]

As [Rosenberg (2013)](https://link.springer.com/article/10.1007/s13194-012-0055-9) points out, Fodor goes wrong by assuming there _exists_ a real, objective, perfectly determinate “inner goal” whose content must be pinned down by the selection process.[^note-14] But **the physical world has no room for goals with precise contents. Real-world representations are always fuzzy, because they are** _**human abstractions**_ **derived from regularities in behavior.**

Like contemporary AI pessimists, Fodor’s goal realism led him to believe that selection processes face an impossibly difficult alignment problem— producing minds whose representations are truly aimed at the “correct things,” rather than mere proxies. In reality, **the problem faced by evolution and by SGD is much easier than this: producing systems that behave the right way in all scenarios they are likely to encounter.** In virtue of their aligned behavior, these systems will be “aimed at the right things” in every sense that matters in practice.

## Goal reductionism is powerful ^goal-reductionism-is-powerful

Under the goal reductionist perspective, it’s easy to predict an AI’s goals. Virtually all AIs, including those trained via reinforcement learning, are shaped by gradient descent to mimic some training data distribution.[^cite-15] Some data distributions illustrate behaviors that we describe as “pursuing a goal.” If an AI models such a distribution well, then trajectories sampled from its policy can also be usefully described as pursuing a similar goal to the one illustrated by the training data.

The goal reductionist perspective does not answer every possible goal-related question we might have about a system. AI training data may illustrate a wide range of potentially contradictory goal-related behavioral patterns. There are major open questions, such as which of those patterns become more or less influential in different types of out-of-distribution situations, how different types of patterns influence the long-term behaviors of “agent-GPT” setups, and so on. 

Despite not answering all possible goal-related questions a priori, the reductionist perspective does provide a tractable research program for improving our understanding of AI goal development. It does this by reducing questions about goals to questions about behaviors observable in the training data. By contrast, goal realism leads only to unfalsifiable speculation about an “[inner actress](https://twitter.com/ESYudkowsky/status/1628498431399571459)” with utterly alien motivations. 

# Other arguments for scheming ^other-arguments-for-scheming

In comments on an early draft of this post, Joe Carlsmith emphasized that the argument he finds most compelling is what he calls the “hazy counting argument,” as opposed to the “strict” counting argument we introduced earlier. But we think our criticisms apply equally well to the hazy argument, which goes as follows:

> 1.  It seems like there are “lots of ways” that a model could end up a schemer and still get high reward, at least assuming that scheming is in fact a good instrumental strategy for pursuing long-term goals.
> 2.  So absent some additional story about why training _won’t_ select a schemer, it feels, to me, like the possibility should be getting substantive weight.
> 
> — _Scheming AIs_, page 17

Joe admits this argument is “not especially principled.” We agree: it relies on applying the indifference principle— itself a dubious assumption— to an ill-defined set of “ways” a model could develop throughout training. There is also a hazy counting argument for overfitting:

1.  It seems like there are “lots of ways” that a model could end up massively overfitting and still get high training performance.
2.  So absent some additional story about why training _won’t_ select an overfitter, it feels like the possibility should be getting substantive weight.

While many machine learning researchers have felt the intuitive pull of this hazy overfitting argument over the years, we now have a mountain of empirical evidence that its conclusion is false. Deep learning is strongly biased toward networks that generalize the way humans want— otherwise, it wouldn’t be economically useful.

## Simplicity arguments ^simplicity-arguments

Joe also discusses simplicity arguments for scheming, which suppose that schemers may be “simpler” than non-schemers, and therefore more likely to be produced by SGD. Specifically, since schemers are free to have almost any goal that will motivate them to act aligned during training, SGD can give them very simple goals, whereas a non-schemer has to have more specific, and therefore more complex, goals.

There are several problems with this argument. The first is that “simplicity” is a highly ambiguous term, and it’s not clear which, if any, specific notion of simplicity should be relevant here. One reasonable definition of “simple” is “low description length,” which directly implies “more likely” if we assume the language in which the hypotheses are being described is efficient (assigns short encodings to likely hypotheses). But on this view, simplicity is simply another word for likelihood: we can’t appeal to our intuitive notions of simplicity to conclude that one hypothesis will truly be “simpler” and hence more likely.

Alternatively, one could appeal to the actual inductive biases of neural network training, as observed empirically or derived theoretically. We will address this question in greater detail in a future post. However, we believe that current evidence about inductive biases points _against_ scheming for a variety of reasons. Very briefly:

-   Modern deep neural networks are [ensembles of shallower networks](https://proceedings.neurips.cc/paper/2016/hash/37bc2f75bf1bcfe8450a1a41c200364c-Abstract.html). Scheming seems to involve chains of if-then reasoning which would be hard to implement in shallow networks.
-   Networks have a bias toward [_low frequency_ functions](https://proceedings.mlr.press/v97/rahaman19a.html)— that is, functions whose outputs change little as their inputs change. But scheming requires the AI to change its behavior dramatically (executing a [treacherous turn](https://www.lesswrong.com/tag/treacherous-turn)) in response to subtle cues indicating it is not in a sandbox, and could successfully escape.
-   There’s no plausible account of inductive biases that _does_ support scheming. The current literature on scheming appears to have been inspired by [Paul Christiano’s speculations](https://ordinaryideas.wordpress.com/2016/11/30/what-does-the-universal-prior-actually-look-like/) about malign intelligences in [Solomonoff induction](https://www.lesswrong.com/tag/solomonoff-induction), a purely theoretical model of probabilistic reasoning which is provably unrealizable in the real world.[^note-16] Neural nets look nothing like this.
-   In contrast, points of comparison that are more relevant to neural network training, such as isolated brain cortices, don’t scheme. Your linguistic cortex is not “instrumentally pretending to model linguistic data in pursuit of some hidden objective.”

We can also construct an analogous simplicity argument for overfitting:

> Overfitting networks are free to implement a very simple function— like the identity function or a constant function— outside the training set, whereas generalizing networks have to exhibit complex behaviors on unseen inputs. Therefore overfitting is simpler than generalizing, and it will be preferred by SGD.

Prima facie, this parody argument is about as plausible as the simplicity argument for scheming. Since its conclusion is false, we should reject the argumentative form on which it is based.

# Conclusion ^conclusion

In this essay, we surveyed the main arguments that have been put forward for thinking that future AIs will scheme against humans by default. We find all of them seriously lacking. We therefore conclude that we should assign very low credence to the spontaneous emergence of scheming in future AI systems— perhaps 0.1% or less.

[^note-1]: On page 21 of his report, Carlsmith writes: ‘I think some version of the “counting argument” undergirds most of the other arguments for expecting scheming that I’m aware of (or at least, the arguments I find most compelling). That is: schemers are generally being privileged as a hypothesis because a very wide variety of goals could in principle lead to scheming…’
[^note-2]: Each mapping would require roughly 179 megabytes of information to specify.
[^note-3]: It underflows to zero in the Python mpmath library, and WolframAlpha times out.
[^cite-4]: This is true when using the [maximal update parametrization](https://arxiv.org/abs/2203.03466) (µP), which scales the initialization variance and learning rate hyperparameters to match a given width.
[^note-5]: That is, the network’s misgeneralization itself generalizes from the validation set to the test set.
[^note-6]: Without an indifference principle, we might think that SGD is strongly biased toward producing non-schemers, even if there are “more” schemers.
[^note-7]: Other examples include [Bertrand’s paradox](https://en.wikipedia.org/wiki/Bertrand_paradox_\(probability\)) and van Fraassen’s cube factory paradox.
[^cite-8]: “Probably the dominant response to the paradoxes of the Principle of Indifference is to declare the Principle false. It is said that the above examples show the Principle to be inconsistent.” — Michael Huemer, [_Paradox Lost_](https://link.springer.com/book/10.1007/978-3-319-90490-0), pg. 168
[^cite-9]: “Given two variables, X and Y, if X explains Y, then the initial probability distribution for Y must be derived from that for X (or something even more fundamental). Here, by ‘initial probabilities’, I mean probabilities prior to relevant evidence. Thus, if we are applying the Principle of Indifference, we should apply it at the more fundamental level.” — Michael Huemer, [_Paradox Lost_](https://link.springer.com/book/10.1007/978-3-319-90490-0), pg. 175
[^note-10]: See the Wikipedia article on the [intentional stance](https://en.wikipedia.org/wiki/Intentional_stance) for more discussion of Dennett’s views.
[^note-11]: Rosenberg and the Churchlands are anti-realists about intentionality— they deny that our mental states can truly be “about” anything in the world— which implies anti-realism about goals.
[^note-12]: This is not an airtight argument, since a global reductionist may want to directly reduce goals to brain states, without a “detour” through behaviors. But goals [supervene](https://en.wikipedia.org/wiki/Supervenience) on behavior— that is, an agent’s goal can’t change without a corresponding change in its behavior in some possible scenario. _(If you feel inclined to deny this claim, note that a change in goals without a change in behavior in any scenario would have zero practical consequences.)_ If X supervenes on Y, that’s generally taken to be an indication that Y is “lower-level” than X. By contrast, it’s not totally clear that goals supervene on neural states _alone_, since a change in goals may be caused by a change in external circumstances rather than any change in brain state. For further discussion, see the SEP article on [Externalism About the Mind](https://plato.stanford.edu/Entries/content-externalism/) and Alex Flint’s LessWrong post, “[Where are intentions to be found?](https://www.lesswrong.com/posts/EA4Txiuo5Ce2b7iBd/where-are-intentions-to-be-found)”
[^note-13]: Readers might object to this simple formulation for an inner optimizer and argue that any “emergent” inner objectives would be implemented differently, perhaps in a more “agenty” manner. Real inner optimizers are very unlikely to follow the simplified example provided here. Their optimization process is very unlikely to look like a single step of random search with sample size N.      However, real inner optimizers would still be similar in their core dynamics. Anything that looks like ““internally searching through a search space \[..\] looking for those elements that score high according to some objective function that is explicitly represented within the system” is ultimately some method of using scores from an internal classifier to select for internal computations that have higher scores.       The system’s method of aligning internal representations with classifier scores may introduce some “inductive biases” that also influence the model’s internals. Any such “inductive bias” would only further undermine the goal realist perspective by further separating the actual behavioral goals the overall system pursues from internal classifier’s scores.
[^note-14]: In [this lecture](https://www.youtube.com/watch?v=S68DXb3SDtQ), Fodor repeatedly insists that out of two perfectly correlated traits like “snaps at flies” (T1) and “snaps at ambient black dots” (T2) where only one of them “causes fitness,” there has to be a fact of the matter about which one is “phenotypic.”
[^cite-15]: The [correspondence](https://arxiv.org/abs/1805.00909) between RL and probabilistic inference has been known for years. [RL with KL penalties is better viewed as Bayesian inference](https://arxiv.org/abs/2205.11275), where the reward is “evidence” about what actions to take and the KL penalty keeps the model from straying too far from the prior. [RL with an entropy bonus is also Bayesian inference](https://x.com/norabelrose/status/1738910663236337847?s=20), where the prior is uniform over all possible actions. Even when there is no regularizer, we can view RL algorithms like REINFORCE as a form of “generalized” imitation learning, where trajectories with less-than-expected reward are negatively imitated.
[^note-16]: Assuming [hypercomputation](https://en.wikipedia.org/wiki/Hypercomputation) is impossible in our universe.
