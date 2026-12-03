---
title: "Mech interp is not pre-paradigmatic"
author:
  - "Lee Sharkey"
source_url: "https://www.alignmentforum.org/posts/beREnXhBnzxbJtr8k/mech-interp-is-not-pre-paradigmatic"
published: 2025-06-10
created: 2026-12-01
accessed: 2026-12-01
llm-review:
  date: 2026-12-01
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-01
    kind: "live"
description:
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

_This is a blogpost version of a talk I gave earlier this year at GDM._   
  
_Epistemic status: Vague and handwavy. Nuance is often missing. Some of the claims depend on implicit definitions that may be reasonable to disagree with and is, in an important sense, subjective. But overall I think it's directionally (subjectively) true._ 

It's [often](https://distill.pub/2020/circuits/zoom-in/) [said](https://www.alignmentforum.org/posts/Ldrss6o3tiKT6NdMm/my-research-process-understanding-and-cultivating-research) [that](https://www.alignmentforum.org/posts/3CZF3x8FX9rv65Brp/mech-interp-lacks-good-paradigms) [mech](https://www.alignmentforum.org/posts/8EyCQKuWo6swZpagS/superposition-is-not-just-neuron-polysemanticity) [interp](https://www.alignmentforum.org/posts/vNCAQLcJSzTgjPaWS/standard-saes-might-be-incoherent-a-choosing-problem-and-a) is pre-paradigmatic. 

I think it's worth being skeptical of this claim. 

In this post I argue that:

-   Mech interp is not pre-paradigmatic.
-   Within that paradigm, there have been "waves" (mini paradigms). Two waves so far.
-   Second-Wave Mech Interp has recently entered a 'crisis' phase.
-   We may be on the edge of a third wave.

# Preamble: Kuhn, paradigms, and paradigm shifts ^preamble-kuhn-paradigms-and

First, we need to be familiar with the basic definition of a paradigm:   
  
A [**paradigm**](https://en.wikipedia.org/wiki/Paradigm) is a distinct set of _**concepts**_ or thought patterns, including theories, research _**methods**_, postulates, and _**standards for what constitute legitimate contributions to a field**_.

Kuhn's model of paradigms and how they [shift](https://en.wikipedia.org/wiki/Paradigm_shift) goes like this:

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/sharkey-mech-interp-is-not-pre-paradigmatic-img1-32ad673b.jpg)

-   **Phase 0: Preparadigmatic phase** \- A new field is just emerging. There is no consensus on any particular theory or body of facts. Eventually, researchers coalesce around a particular dominant paradigm.
-   **Phase 1: Normal Science** - Now starts a phase of "[normal science](https://en.wikipedia.org/wiki/Normal_science)", where researchers use the dominant paradigm to solve puzzles that arise in the field. This leads to scientific progress! Researchers encounter anomalies and they solve some of these using the dominant paradigm, or slight modifications. But unsolved anomalies accrue.
-   **Phase 2: Crisis** - Eventually, the field accrues enough anomalies that can't be solved using the dominant paradigm. At this point, there are expressions of discontent; researchers recourse to philosophy; fundamental assumptions of the field are debated. Researchers attempt so-called 'revolutionary science' that generates new theories, experiments, and methods that aim to resolve the observed anomalies.
-   **Phase 3: Paradigm shift** - Consensus gradually shifts toward a new paradigm that better resolves the anomalies. At this point, 'normal science' resumes, restarting the cycle. 

In addition to this model, I contend that there are mini paradigms that are local to scientific subfields. These mini paradigms can undergo mini paradigm shifts, even when the field as a whole remains within roughly the same paradigm. One way I think about 'normal science'  is that it actually constitutes a number of smaller paradigm shifts that occur within a larger paradigm. I'll call these mini paradigms "waves", but they have essentially the same properties as paradigms do: They're a set of **concepts**, **methods**, **standards for what constitute legitimate contributions to a field**, etc. We'll study each wave/mini paradigm of mech interp with respect to each of these properties. 

# Claim: Mech Interp is Not Pre-paradigmatic ^claim-mech-interp-is

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/sharkey-mech-interp-is-not-pre-paradigmatic-img2-8c0cfb12.jpg)

I claim that mech interp never has been pre-paradigmatic. 

The reason is that it inherits almost every concept, method and standard for what constitutes a legitimate contribution to the field from **computational neuroscience and connectionism**. I'll call this the **CNC** **paradigm**. 

Mech interp specifically studies modern deep neural networks, but most of the concepts and methods (i.e. most of the paradigm) used to understand and study them lie squarely within the CNC paradigm. For instance, from the CNC paradigm, mech interp inherits:

-   The idea that networks "represent" things;
-   That these "representations" or computations can be [distributed](https://stanford.edu/~jlmcc/papers/PDP/Chapter3.pdf) across multiple neurons or multiple parts of the network;
-   That these representations can be superposed on top of one another in a linear fashion, as in the 'linear representation hypothesis' (e.g. [Smolensky, 1990](http://www.lscp.net/persons/dupoux/teaching/AT1_2014/papers/Smolensky_1990_TensorProductVariableBinding.AI.pdf));
-   That representations can form representational hierarchies, thus representing more abstract concepts on top of less abstract ones, such as the visual representational hierarchy. 

The methods are also spiritually identical:

-   Max-activating dataset examples are basically what [Hubel and Wiesel (1959)](https://pmc.ncbi.nlm.nih.gov/articles/PMC1363130/) (and many researchers since) used to demonstrate the functional specialisation of particular neurons.
-   Causal interventions, commonly used in mech interp, are the principle behind many neuroscience methods, including thermal ablation (burning parts of the brain), cooling (thus ‘turning off’ parts of the brain), optogenetic stimulation, and so on.
-   Key data analysis methods, such as dimensionality reduction or sparse coding, that are used extensively in computational neuroscience (and sometimes directly developed for it) are also used extensively in mech interp.

And in many cases, the standards of what constitute a legitimate contribution to the field are the same. In both, for instance, a legitimate contribution might include a demonstration that a neuron (whether in a brain or an artificial neural network) appears be involved in an interesting representation or computation, such as the ‘Jennifer Anniston’ neuron ([Quiroga et al. 2005](https://www.nature.com/articles/nature03687)) or the ‘Donald Trump’ neuron ([Goh et al. 2021](https://distill.pub/2021/multimodal-neurons/)). 

Given the extent of the similarities, I don’t think it's excessively controversial to say that mech interp is spiritually a branch of neuroscience, where the same paradigm is applied to artificial neural networks rather than biological ones. Similar comparisons have been made [before](https://colah.github.io/notes/bio-analogies/). 

It's unfortunate that mech interp inherits the CNC paradigm, because despite many years of research, turns out it's really hard to do computational science on brains, so computational neuroscience hasn't made a huge amount of progress. 

**So, as a field, we don't have to be** _**happy**_ **with the dominant paradigm.**  But just because we're not happy with it doesn't mean it's not there.  
  
It's important to note that it's pretty subjective whether one views mech interp as a subfield of CNC vs. a subfield of machine learning vs. any other domain. Whether this rings true depends a lot on how one situatuates the field in the context of broader ideas and discussions. I think it's reasonable to disagree with the perspective that mech interp is a field best contextualized within the CNC paradigm. And that perspective matters for whether mech interp should be considered pre-paradigmatic. I argue here that mech interp qua CNC isn't pre-paradigmatic because CNC isn't. But mech interp qua machine learning could very validly be said to be pre-paradigmatic. For instance, it has had to (and continues to) endure various political battles with other parts of ML to establish itself as a legitimate subfield, and establish within the ML community an agreed-upon set of facts, concepts, and practices. I tend to view the field more through the mech interp qua CNC lens. But I take it as a valid and mutually inclusive perspective to view it as a subfield of ML, even though these two perspectives might lead to different conclusions with regard to its pre-paradigmaticity. But I'll proceed using the perspective that mech interp is a subfield of CNC, since that frame feels most natural to me personally given my path to the field. 

Going further than claiming that mech interp lies squarely within the broader CNC paradigm, I also claim that the subfield of mech interp exhibits identifiable mini-paradigms, which each constitute smaller sets of of concepts, thought patterns, methods, and standards for what constitutes legitimate contributions. I call these mini-paradigms "waves", and claim that mech interp has had two so far.

# First-Wave Mech Interp (ca. 2012 - 2021) ^first-wave-mech-interp-ca

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/sharkey-mech-interp-is-not-pre-paradigmatic-img3-b38ab275.jpg)

Some of the earliest days of the deep learning revolution were also the earliest days of mech interp, which began with what I call 'First-Wave Mech Interp'. 

Early work[^note-1] such as [Zeiler and Fergus (2013)](https://arxiv.org/abs/1311.2901) set out to understand "why \[convolutional image classifiers\] perform so well" and studied "the function of intermediate feature layers". They extensively visualize hidden features in AlexNet. (see also [Erhan et al. 2009](https://www.researchgate.net/publication/265022827_Visualizing_Higher-Layer_Features_of_a_Deep_Network), [Simonyan et al. 2013](https://arxiv.org/abs/1312.6034))

During First-Wave Mech Interp, some parts of the deep learning community were somewhat skeptical that interesting structure could be found in deep neural networks _at all_. It was therefore a legitimate contribution to the field simply to demonstrate and document that structure! And many papers did an excellent job of this ([Erhan et al. 2009](https://www.researchgate.net/publication/265022827_Visualizing_Higher-Layer_Features_of_a_Deep_Network); [Simonyan et al. 2013](https://arxiv.org/abs/1312.6034); [Kaparthy et al. 2015](https://arxiv.org/abs/1506.02078); [Olah et al. 2020](https://distill.pub/2020/circuits/early-vision/); [Cammarata et al. 2020](https://distill.pub/2020/circuits/curve-detectors/); [Goh et al. 2021](https://distill.pub/2021/multimodal-neurons/)). Some work in this early period was quite neuroscience-adjacent; as a result, despite being extremely _mechanistic_ in flavour, some of this work may have been somewhat overlooked e.g. [Sussillo and Barak (2013)](https://pubmed.ncbi.nlm.nih.gov/23272922/). 

Toward the end of the First-Wave, the field, now rightfully claiming victory that interesting interpretable structure could be found in deep neural networks, placed a new emphasis on the ideas that 'features are the fundamental unit of neural networks' and 'features are connected by weights, forming circuits' ([Olah et al. 2020](https://distill.pub/2020/circuits/zoom-in/)). Those were not intended as novel claims as far as I can tell; it is simply a re-application of foundational ideas of the CNC paradigm to the context of deep artificial neural networks. 

But First-Wave Mech Interp was not yet done importing ideas from the dominant CNC paradigm. Its failure to import some ideas in particular caused the anomaly that would cause the crisis that precipitated the end of First-Wave Mech Interp.  

## The Crisis in First-Wave Mech Interp ^the-crisis-in-first-wave

First-Wave Mech Interp noticed the existence of **polysemantic neurons** in deep artificial neural networks. To the best of my knowledge, such neurons were first identified in in deep artificial neural networks by [Nguyen et al. (2016)](https://arxiv.org/abs/1602.03616)(see e.g. appendix S5). But Olah ([2018a](https://github.com/tensorflow/lucid/issues/122), [2018b](https://github.com/tensorflow/lucid/issues/116)) was the first to emphasize the difficulty that polysemanticity posed to the mech interp research program. 

The discovery of polysemantic neurons in computational neuroscience goes much further, usually under the name of 'mixed selectivity'. Observations extend perhaps to 1998 (see [Fusi et al. 2013](https://dspace.mit.edu/handle/1721.1/102480) for review). 

It was therefore a curious deviation from an already widely-held perspective in the dominant CNC paradigm that caused the crisis of First-Wave Mech Interp. The crisis eventually resolved, marking the start of Second-Wave Mech Interp.

# Second-Wave Mech Interp (ca. 2022 - ??) ^second-wave-mech-interp-ca

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/sharkey-mech-interp-is-not-pre-paradigmatic-img4-ae85fab6.png)

At the time, it was somewhat unclear how to solve polysemanticity, nor was there a consensus on what caused it. 

One of the hypotheses was the superposition hypothesis: The idea that 'networks represent more features than they have neurons'. It is a natural corollary of the superposition hypothesis that neurons would exhibit polysemanticity, since there cannot be a one-to-one relationship between neurons and 'features'. 

[Goh (2016)](https://gabgoh.github.io/ThoughtVectors/index.html) was perhaps[^note-2] first to write about the superposition hypothesis, but [Olah et al. (2018)](https://github.com/tensorflow/lucid/issues/122) was probably the first to invoke superposition as a potential explanation for polysemanticity. But in the CNC paradigm, the idea that neural systems could use this representational strategy goes back much further, perhaps to [Olshausen and Field (1997)](https://www.sciencedirect.com/science/article/pii/S0042698997001697).

In 2022, after several years without much noticeable concrete progress toward solving the main crisis in the field, [Elhage et al. (2022)](https://transformer-circuits.pub/2022/toy_model/index.html) published their landmark paper _Toy Models of Superposition_. This deeply studied the the phenomenon of superposition and sparked the search for a practical solution. It also marked the beginning of the end of the crisis of First-Wave Mech Interp and the transition to Second-Wave Mech Interp. 

The solution that was identified shortly afterwards, sparse dictionary learning (SDL) ([Sharkey et al. 2022](https://www.lesswrong.com/posts/z6QQJbtpkEAX3Aojj/interim-research-report-taking-features-out-of-superposition);  [Cunningham et al. 2023](https://arxiv.org/abs/2309.08600), [Bricken et al. 2023](https://transformer-circuits.pub/2023/monosemantic-features/index.html)) was already a well known method within the dominant CNC paradigm ([Olshausen and Field, 1996](https://www.nature.com/articles/381607a0); [Makhzani and Frey, 2013](https://arxiv.org/abs/1312.5663);  [Yun et al. 2021](https://arxiv.org/abs/2103.15949)). With these ideas and methods, mech interp came to focus less on individual neurons and more on activation vectors (sparse dictionary latents), thus bringing it conceptually up-to-date with the rest of the CNC paradigm. 

During this phase, contributions to the field continue\[d\] to include demonstrations that interesting interpretable structure exists in neural networks, especially sparse dictionary latents that appeared to be monosemantic (e.g. [Cunningham et al. 2023](https://arxiv.org/abs/2309.08600), [Bricken et al. 2023](https://transformer-circuits.pub/2023/monosemantic-features/index.html), [Templeton et al. 2024](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html); [Lindsey et al. 2025](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)). Other contributions attempted to use the methods and ideas of the second wave for downstream tasks. SDL methods also introduced several anomalies, such as 'shrinkage' ([Wright et al. 2024](https://www.lesswrong.com/posts/3JuSjTZyMzaSeTxKk/addressing-feature-suppression-in-saes); [Jermyn et al. 2024](https://transformer-circuits.pub/2024/feb-update/index.html#dict-learning-tanh)), thus sparking a flurry of work that sought solutions to such anomalies (e.g.  [Gao et al. 2024](https://arxiv.org/abs/2406.04093); [Rajamanoharan et al. 2024a](https://arxiv.org/abs/2404.16014); [Taggart et al. 2024](https://www.lesswrong.com/posts/HEpufTdakGTTKgoYF/prolu-a-nonlinearity-for-sparse-autoencoders); [Rajamanoharan et al. 2024b](https://arxiv.org/abs/2407.14435)). 

## Anomalies in Second-Wave Mech Interp ^anomalies-in-second-wave-mech

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/sharkey-mech-interp-is-not-pre-paradigmatic-img5-6aa907be.png)

Which brings us to today.

There are now plenty of anomalies that remain unsolved within the Second-Wave Mech Interp, or that have only partial solutions that are each incoherent with each other.

Anomalies include:

-   A satisfactory **definition of what features actually are** is elusive. This is a pretty bad issue for such a fundamentally important object, and I've come to believe that many of the field's conceptual issues emerge downstream of it.
-   It is unclear how generally to identify '**multidimensional features**' ([Engels et al. 2024](https://arxiv.org/abs/2405.14860)) and to distinguish where their multidimensional boundaries stop and start.
-   The reasons for **feature geometry** is not explained within the paradigm ([Mendel, 2024](https://www.alignmentforum.org/posts/MFBTjb2qf3ziWmzz6/sae-feature-geometry-is-outside-the-superposition-hypothesis); [Kriegeskorte et al. 2013](https://pmc.ncbi.nlm.nih.gov/articles/PMC3730178/)).
-   Sparse dictionaries are sometimes **missing features** if they are too small; but features in larger dictionaries are **not 'atomic'** ([Leask and Bussmann et al. 2025](https://www.arxiv.org/abs/2502.04878)).
-   Relatedly, sparse dictionary features exhibit **feature splitting** ([Bricken et al. 2023](https://transformer-circuits.pub/2023/monosemantic-features)) and **feature absorption** ([Chanin et al. 2024](https://arxiv.org/abs/2409.14507v4)), suggesting that **sparsity is not truly what we want our network decomposition methods to optimize for**.
-   It remains conceptually unclear what it means for a representation to span **multiple layers/branches/attention heads**[^note-3]. Partial solutions to each of these cases have been suggested (e.g. [Mathwin et al. 2024](https://www.alignmentforum.org/posts/kzc3qNMsP2xJcxhGn/gated-attention-blocks-preliminary-progress-toward-removing-1); [Wynroe et al. 2024](https://www.alignmentforum.org/posts/2ep6FGjTQoGDRnhrq/decomposing-the-qk-circuit-with-bilinear-sparse-dictionary); [Ameisen et al. 2025](https://transformer-circuits.pub/2025/attribution-graphs/methods.html);  [Jermyn et al. 2025](https://transformer-circuits.pub/2025/attention-update/index.html)),  but these solutions are either incoherent with each other or do not address any of the other anomalies of the paradigm.
-   **Empirical results that attempt to use SDL latents for downstream tasks are mixed**, with some highlighting their utility or lack of utility (e.g. [Smith et al. 2025](https://www.alignmentforum.org/posts/4uXCAJNuPKtKBsi28/negative-results-for-saes-on-downstream-tasks); [Muhamed et al. 2025](https://arxiv.org/abs/2504.08192)).

With these various issues, the feeling I get in the last few months is that a ‘crisis’ phase has begun in Second-Wave Mech Interp, especially since the publication of [Smith et al. (2025)](https://www.alignmentforum.org/posts/4uXCAJNuPKtKBsi28/negative-results-for-saes-on-downstream-tasks), which seems to have been the straw that broke the camel’s back. 

## The Crisis of Second-Wave Mech Interp (ca. 2025 - ??) ^the-crisis-of-second-wave

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/sharkey-mech-interp-is-not-pre-paradigmatic-img6-b59ae89e.jpg)

‘Crises’ do not require universal discontent. There are still relatively steadfast proponents of Second-Wave Mech Interp who less keenly feel the need for a new paradigm. And, indeed, there is still real progress to be made within second-wave mech interp! And, accordingly, it continues to progress with some very nice work (e.g. [Ameisen et al. 2025](https://transformer-circuits.pub/2025/attribution-graphs/methods.html); [Lindsey et al. 2025](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)). 

However, it feels like more and more, the field is willing to express discontent with and openly question fundamental assumptions of the field.  I personally agree with the need to question the fundamental assumptions of Second-Wave Mech Interp and, even more heretically, question some of the emphases of the dominant CNC paradigm.

# Toward 'Third-Wave' Mechanistic Interpretability ^toward-third-wave-mechanistic-interpreta

To graduate to Third-Wave Mech Interp, the field now needs new theories, concepts, methods, experiments that resolve the anomalies of Second-Wave Mech Interp.

Here, I tentatively suggest that some of these elements might come from a branch of work that my team and others have been working on called ‘Parameter Decomposition’ ([Braun et al. 2025](https://arxiv.org/abs/2501.14926); [Chrisman et al. 2025](https://arxiv.org/abs/2504.00194v1)). 

**I’ll emphasize that these are early ideas and certainly do not yet constitute ‘Third-Wave Mech Interp’.** 

But at least _in theory_, the approach promises to resolve some of the anomalies of Second-Wave Mech Interp. 

Emphasis here on “in theory”. Current Parameter Decomposition methods are not yet scalable or robust enough to convincingly demonstrate that they can resolve the anomalies of  Second-Wave Mech Interp in practice (though we're making progress on this - we'll have another paper out on this soon). But conceptually, the approach suggests a promising path forward for the field.

What is the approach exactly? Here I outline the basics of the approach and how it might resolve the anomalies of Second-Wave Mech Interp. 

For a fuller discussion of the approach, see [Braun et al. (2025)](https://arxiv.org/abs/2501.14926).

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/sharkey-mech-interp-is-not-pre-paradigmatic-img7-8b791c85.png)

## **The Basics of Parameter Decomposition** ^the-basics-of-parameter

One of the premises of (linear) Parameter Decomposition is that we can decompose a neural network’s parameter vector into a sum of parameter components. There are of course infinitely many sets of potential parameter component vectors that sum to the parameters of a given network. But we want to identify parameter components such that each one performs a particular (preferably interpretable) role in the overall algorithm learned by the neural network. In other words, we want to identify parameter components that correspond to the ‘mechanisms’ of the neural network.

One of the core ideas that Parameter Decomposition approaches leverage is that a neural network should not require all of its mechanisms simultaneously ([Veit et al., 2016](https://arxiv.org/abs/1605.06431); [Zhang et al., 2022](https://arxiv.org/abs/2110.01786); [Dong et al., 2023](https://arxiv.org/abs/2103.03404)). For example,  if a network uses a mechanism to store the knowledge that “_The sky is blue_”, then, on inputs that do not use that knowledge, we should be able to ablate the parameter component that implements that mechanism without affecting the output. Thinking about this mechanistically, if a given datapoint’s activations lie orthogonal to particular directions in parameter space, then, at least on this input, we should be able to ablate those directions in parameter space without affecting the output[^note-4].

The other core principle that Parameter Decomposition leverages is the principle of ‘**minimum description length**’ (MDL). The idea is that we want to decompose a network’s parameters in such a way that we minimize the length of the description of how the network functions over the training dataset. In particular, we want to identify parameter components that are:

-   **Faithful** to the parameters of the original network, in that the components do in fact sum to the parameters of the network.
-   **Minimal**, in that as few components as possible are required to replicate the network’s behavior on the training distribution.
-   **Simple**, in that the components should each involve as little computational machinery as possible.

If we can identify a set of parameter components that conform to these properties, it seems reasonable to call them the ‘mechanisms’ of the network.

## **Parameter Decomposition Questions Foundational Assumptions of Second-Wave Mech Interp** ^parameter-decomposition-questions-founda

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/sharkey-mech-interp-is-not-pre-paradigmatic-img8-4ec43370.png)

Parameter Decomposition makes some different foundational assumptions than used by the Second-Wave. 

One of these assumptions arises because Parameter Decomposition offers a clear definition of 'feature' that hitherto eluded Second-Wave Mech Interp. What Second-Wave Mech Interp calls a 'feature' can be defined as ‘_properties of the input that activate particular mechanisms_’. Notably, 'features' are here defined with reference to mechanisms, which is  great, because 'mechanisms' has a specific formal definition!

This re-definition implies a difference in one of the foundational assumptions of Second-Wave Mech Interp that ‘_features are the fundamental unit of neural network_’. Parameter Decomposition rejects this idea and contends that _‘**mechanisms are the fundamental unit of neural networks**_’. 

It's a subtle philosophical point, but it this also implies that, in neural networks, _**computations are more fundamental than representations**_. Representations, to the extent that they aren’t just a [leaky abstraction](https://en.wikipedia.org/wiki/Leaky_abstraction) (which I think they might be), fall out of computations, not the other way round. This sheds some light on an ongoing [debate](https://plato.stanford.edu/entries/concepts/#ConAbi) in cognitive philosophy regarding what a 'concept' is (ontologically), with some arguing for computational vs. representational accounts. 

## **Parameter Decomposition** _**In Theory**_ **Resolves Anomalies of Second-Wave Mech Interp** ^parameter-decomposition-in-theory

Downstream of this definitional clarity, Parameter Decomposition suggests clean ways of thinking about several anomalies of Second-Wave Mech Interp:

-   **Multidimensional features** arise from multidimensional mechanisms, which we can identify by identifying minimum length descriptions of a network’s operations. It thus becomes clear where the boundaries of multidimensional features stop and start.
-   **Feature geometry** suggests that, rather than ‘features’ being fundamental units of computation, there exists some underlying structure that necessitates ‘features’ having particular geometric arrangements relative to each other. This phenomenon is no longer difficult to explain (unlike in Second-Wave Mech Interp), since it suggests that the reason different ‘features’ lie with particular relations relative to each other is because particular mechanisms must eventually be applied to those regions in activation space. In other words, the geometric structure of a network’s computational mechanisms give rise to the geometric structure of the semantics of its representations.
-   **Feature splitting and feature absorption** can likely be avoided by requiring that the network’s sum to the original parameters. There is no limit to the sparsity or number of sparse dictionary latents used in SDL. But there _is_ a limit to how sparsely-activating and simple you can make parameter components that sum to the parameters of the original network.
-   The requirement that the parameter components sum to the original parameters also means that there can be no ‘**missing mechanisms**’. At worst, there can only be ‘parameter components which aren’t optimally minimal or simple’.
-   **Representations that are distributed across layers, branches, or attention heads** are explained away as mechanisms whose parameter vectors span multiple layers, branches, or attention heads. We no longer require multiple mutually incompatible decomposition methods to identify such representations. Instead, we just identify the associated directions in parameter space.
-   Another attractive property of Parameter Decomposition is that it identifies Minimum Description Length as the optimization criterion for our explanations of neural networks, in contrast to most Second-Wave Mech Interp, which arguably **optimizes for sparsity** or, more nebulously (and potentially less faithfully to the ‘true’ mechanisms of the network), optimizes for feature interpretability (but see [Ayonrinde et al. 2024](https://arxiv.org/abs/2410.11179), which does at least select for MDL). 

It’s worthwhile to note that the emphases of Parameter Decomposition deviate somewhat from the standard emphases of the CNC paradigm: Most of the CNC paradigm puts features/representations front-and-center, and only rarely studies weights/parameters/synapse strengths, preferring to study neural activations. Despite its conceptual attractiveness, the neuroscience has not yet converged on a Parameter Decomposition-like approach. I speculate that one of the reasons for this is that it is so much harder to study biological synapses and accurately measure their strengths, compared with measuring biological neural activations. 

# Conclusion ^conclusion

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/sharkey-mech-interp-is-not-pre-paradigmatic-img9-a3a3a407.png)

So Parameter Decomposition _in theory_ suggests solutions to the anomalies of Second-Wave Mech Interp. But a theory doesn’t make a paradigm. We do not yet have all the required building blocks of a paradigm that is worthy of the name ‘Third-Wave Mech Interp’. More scalable, more robust parameter decomposition methods need to be developed before we can verify that these anomalies are resolved in practice[^note-5]. Experiments need to be run. And, not least, a new scientific consensus need to emerge.

Nevertheless, that there exist even theoretical solutions to these anomalies is an improvement on the status quo of Second-Wave Mech Interp. If solutions to these issues can be found, we may be on the cusp of a new wave, similar to 2022, when the anomaly of superposition was foregrounded by Elhage et al. (2022), but the field had not yet settled on scalable methods to resolve it. 

So there’s plenty of work remaining to be done before we can resolve the crisis of Second-Wave Mech Interp. If you’re interested in collaborating with us and colleagues to investigate whether Parameter Decomposition does in fact resolve the anomalies of Second-Wave Mech Interp, then there’s a few steps you could take, beyond working on it independently! You can join us on the new Open Source Mechanistic Interpretability slack channel for #parameter-decomposition (invite link [here](https://join.slack.com/t/opensourcemechanistic/shared_invite/zt-362bddgyo-KvOdVaRNEr01HnPHm3bIFA) - this will expire after a while). You can also apply to my [MATS](https://www.matsprogram.org/) stream, or [apply to work with us at Goodfire](https://www.goodfire.ai/careers#open-roles). 

[^note-1]: Arguably, first wave mech interp starts even earlier than this, with [Hinton et al. (1986)](https://www.iro.umontreal.ca/~vincentp/ift3395/lectures/backprop_old.pdf) "Learning representations by back-propagating errors", where they studied the weights of the first layer of a network. But it's typical to constrain the object of study of mech interp to be _deep_ networks, thus excluding work prior to ca. 2012, which is fine and understandable though somewhat arbitrary.
[^note-2]: There is no date on the blog post, but see this [commit history](https://github.com/gabgoh/gabgoh.github.io/commits/ff6a708b2732c22afe2b60ae35b89d3287fbd160/ThoughtVectors/index.md) for the date of when it was posted.
[^note-3]: For example: Is a feature 'present' if it is linearly readable from any activation space? What if it's nonlinearly readable? Is the representation 'present' in that case?
[^note-4]: Or, if activations are not orthogonal to particular directions in parameter space, we should still be able to ablate them if they lead sub-threshold pre-activations, which have no downstream causal effect.
[^note-5]: A new paper that makes some progress on the issues of robustness and scalability should be coming soon!
