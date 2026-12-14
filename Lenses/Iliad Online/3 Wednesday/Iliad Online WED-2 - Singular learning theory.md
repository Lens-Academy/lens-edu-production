---
id: 'bd02c813-ef40-44dc-93f8-099f6114a9be'
title: "Singular learning theory"
duration_minutes: 50
upstream_key: "iliad-online#WED-2"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/learning/singular-learning-theory/"
authors:
  - "Kai Ogden (University of Oxford)"
  - "Matthew Farrugia-Roberts (University of Oxford)"
  - "Zach Furman (The University of Melbourne)"
source_url: "https://iliad-intensive.org/learning/singular-learning-theory/"
---

#### Text
content::
*Read or watch, 50 minutes.*

The text below and the recording cover the same ground: read it or watch it, your choice.

Post your questions about **Singular learning theory** in [its thread in #online-intensive](https://discord.com/channels/1376305163777605774/1582119959830597677) on Iliad's Discord.

#### Text
content::
\## Introduction

*Singular learning theory (SLT)* is a theory of learning that accounts for *degeneracy* in neural networks. What is degeneracy? Let us first appeal to the Cambridge dictionary, documenting some features of typical uses of the word within mathematics:

> *Degenerate* (of an equation, curve, line, etc.) unusual or complicated in some way compared to other equations, curves, lines, etc.  of a similar type, especially because a variable or parameter is zero.

On the other hand, we should recall that deep learning has as many roots in neuroscience as in mathematics. And as they say, "neural networks are *grown.*" Perhaps we should also hear the biologist's definition:

> *Degenerate* (of an organism, chromosome, etc.) simpler than a form that previously existed because of no longer having a particular structure.

Actually, *both* of these definitions are apt. Within a typical neural network architecture, certain weight vectors correspond to neural networks from simpler architectures (often due to certain weights being zero). Structurally, these neural networks are simpler in form than their neighbours. Mathematically, they complicate the relationship between the neural network's parameter space and the resulting space of functions. In turn, learning in neural networks is substantially richer than learning in classical statistical models.

Singular learning theory is a framework for understanding learning that places degeneracy at the centre. The framework leverages powerful tools from algebraic geometry to understand, characterise, and resolve degeneracies, revealing their impact on learning. Unfortunately, the price of this mathematical power is that following the research literature without a deep background in pure mathematics is challenging.

That is where this tutorial comes in. We aim to distil the essence of singular learning theory—the notion of degeneracy and its role in learning—laying bare through simple examples and structured exercises the core intuitions driving research in the field. We believe understanding this essence requires no more than undergraduate-level mathematics. Moreover, to anyone armed with these core intuitions, understanding and contributing to research on the relationship between degeneracy and deep learning is within reach.

**Contents.**  Specifically, the tutorial comprises the following four technical sections, each with definitions and guided exercises.

1. "Section 1" reviews core deep learning concepts, defining our notation and some running examples. The central concept is that of the parameter–function map.
2. "Section 2" defines degeneracy of parameter–function maps and relates it to symmetries, singularities of the Fisher information, and degenerate critical points of the loss landscape.
3. "Section 3" derives the local learning coefficient (LLC) as a quantitative measure of the degree of degeneracy of a critical point via a volume scaling approach, and surveys several other perspectives on the quantity.
4. "Section 4" presents Watanabe's free energy formula connecting the LLC to Bayesian learning and discusses its implications.

We conclude with Section 5, providing pointers for further study and surveying the literature on SLT and deep learning.

**Prerequisites.**

The following is an indicative list of mathematical concepts that will be helpful for reading the tutorial and completing the exercises.

- *Linear algebra:* vectors, matrices, rank, orthogonal matrices, rank–nullity, positive definiteness, eigenvalues, spectral decomposition.
- *Calculus:* partial derivatives, gradient, directional derivative, chain rule, Hessian, second-order Taylor expansion and remainder.
- *Integration and analysis:* multivariate integrals, change of variables, volume in $${\mathbb{R}}^{d}$$, asymptotic notation (big-$$O$$, little-$$o$$), computing basic limits and integrals.
- *Probability:* probability simplex $$\Delta(\cdot)$$, conditional probability, probability density functions, independence, expectation, Bayes' rule, Gaussians, law of large numbers.

Section 1 reviews the basic framework of deep learning as parametric function approximation or statistical inference (parameter–function maps, deep linear networks, multi-layer perceptrons, loss functions, likelihood) along with Bayesian inference (prior, posterior, partition function, Bayesian free energy).

Readers with more advanced backgrounds may appreciate occasional references to topics from algebraic geometry, fractal geometry, or statistical physics. However, these references are tangential and readers without these backgrounds can safely skip them.

**Fast-track.**

To paraphrase Euclid, there is no royal road to algebro-geometric learning theory. However, it is possible to get a bird's-eye view and the most important intuitions in a comparably short time. If this is what you are looking for, we recommend the following route through the tutorial. Assuming you are already somewhat comfortable with deep learning and Bayesian inference, skip Section 1, and refer back only as needed. Then, proceed as follows.

1. To understand parameter–function map versus loss landscape degeneracy: Read Section 2.1 and complete Exercises 2.1 and 2.2. Complete either Exercise 2.9 or Exercise 2.10. Read Section 2.5 and complete your choice of Exercise 2.14 and/or Exercise 2.15.
2. To understand the local learning coefficient via volume scaling: Read Section 3.1 and complete Exercises 3.1, 3.2, 3.4 and 3.7. Read Section 3.3 and Exercise 3.10.
3. To understand the relation between degeneracy and learning in the Bayesian case: Read all of Section 4 (it is shorter). Complete Exercise 4.2.

Once you are done, we hope you will consider taking the scenic route some other time.

**Acknowledgements.**

This tutorial was developed for the April 2026 Iliad Intensive. Some exercises were adapted from Furman 2024.

From [*Singular Learning Theory*](https://iliad-intensive.org/learning/singular-learning-theory/) on iliad-intensive.org.

#### Text
content::
\## 1.1 Neural networks and parameter–function maps

Let $${\mathcal{X}}$$ denote a space of network inputs (e.g., a space of images or token sequences encoded as vectors), and let $${\mathcal{Y}}$$ denote a space of outputs (e.g., a space of numerical scores, class distributions, or next-token distributions).

Informally, a neural network architecture is a specification for how various **parameters** (e.g., neuron connection strengths / weights or neuron activation thresholds / biases) combine with input signals and each other to describe a function from $${\mathcal{X}}$$ to $${\mathcal{Y}}$$.

Formally, a neural network architecture essentially comprises a **parameter–function map** $$\Phi : {\mathcal{W}} \to {\mathcal{F}}$$, where $${\mathcal{W}} \subseteq {\mathbb{R}}^{d}$$ is a $$d$$-dimensional **parameter space** and $${\mathcal{F}} \subseteq {\mathcal{Y}}^{{\mathcal{X}}}$$ is some **hypothesis class** of functions from $${\mathcal{X}}$$ to $${\mathcal{Y}}$$.

It is sometimes convenient to refer to the function $$\Phi(w) : {\mathcal{X}} \to {\mathcal{Y}}$$ as $$f_{w} : {\mathcal{X}} \to {\mathcal{Y}}$$.

Throughout the rest of this tutorial, we will study many different neural network architectures (parameter–function maps). The rest of this section explores some generally useful examples and some terminological points. To begin with, we have the following remark.

<callout title="Note" tone="blue">

**Remark (Parameters).** Note that the term "parameter" has two senses:

1. A "parameter" is an individual dimension of parameter space (e.g., "initialise this parameter to the value $$0.0$$," or "this neural network has billions of parameters"). A loose synonym in this case is "weight."
2. A "parameter" is also a particular point in the parameter space (e.g., "this parameter is a local minimum of the loss function," or "the zero locus of this loss function contains a continuum of parameters"). A loose synonym in this case is "weight vector."

Both senses are in common usage in the literature as in this tutorial.

</callout>

The simplest neural network architecture models a single "neuron" with $$d$$ inputs $$x_{1}, \ldots x_{d}$$. Each input $$x_{i}$$ is multiplied by an incoming weight $$w_{i}$$ to produce the neuron's output. We formalise this case in Example 1.1.

<callout title="Tip" tone="green">

**Example 1.1 (A linear neuron).** Let $${\mathcal{X}} = {\mathbb{R}}^{d}$$ for some positive integer $$d$$ and let $${\mathcal{Y}} = {\mathbb{R}}$$. Define a parameter space $${\mathcal{W}} = {\mathbb{R}}^{d}$$. Define a parameter–function map that maps a column vector $$w \in {\mathcal{W}}$$ to the function $$f_{w} : {\mathbb{R}}^{d} \to {\mathbb{R}}$$ such that for $$x \in {\mathbb{R}}^{d}$$,

$$
f_{w}(x) = w^{\top} x = \sum_{i=1}^{d} w_{i} x_{i}.  \tag{1}
$$

</callout>

Let us generalise this basic neural network in three ways: to add multiple outputs, "depth," and non-linearity. First, we can generalise from a scalar output to a vector output as follows.

<callout title="Tip" tone="green">

**Example 1.2 (Multi-linear neural network).** Let $${\mathcal{X}} = {\mathcal{Y}} = {\mathbb{R}}^{m}$$ for some positive integer $$m$$. Define a parameter space $${\mathcal{W}} = {\mathbb{R}}^{m^2}$$. Let each parameter $$w \in {\mathcal{W}}$$ encode an $$m \times m$$ matrix $$W \in {\mathbb{R}}^{m \times m}$$. The parameter–function map transforms each parameter $$w \in {\mathcal{W}}$$ to a function $$f_{w} : {\mathbb{R}}^{m} \to {\mathbb{R}}^{m}$$ such that for $$x \in {\mathbb{R}}^{m}$$,

$$
f_{w}(x) = W x.  \tag{2}
$$

</callout>

If we take each row of $$W$$ to encode the weight vector of a linear neuron (Example 1.1), we see that we have produced $$m$$ outputs by stacking $$m$$ independent linear neurons together. Such a group of neurons is called a **layer**.

<callout title="Note" tone="blue">

**Remark (Encodings).** In Example 1.2, the parameter space is formally $${\mathcal{W}} = {\mathbb{R}}^{m^2}$$, but we find it convenient to identify each parameter vector $$w \in {\mathbb{R}}^{m^2}$$ with the $$m \times m$$ matrix $$W$$ it encodes. We would thus write $$f_{W}$$ in place of $$f_{w}$$. More generally, whenever the parameters of an architecture naturally decompose into named matrices or vectors, we index the parameter–function map by these structured objects directly rather than by the underlying vector $$w$$. The remaining examples in this section demonstrate this convention, and we continue to use it throughout this tutorial.

</callout>

Next, let's add *depth* to our neural network by composing two layers together.

<callout title="Tip" tone="green">

**Example 1.3 (Deep linear network; DLN).** Let $${\mathcal{X}} = {\mathcal{Y}} = {\mathbb{R}}^{m}$$ for some positive integer $$m$$. Let $$h$$ be a positive integer and define the parameter space $${\mathcal{W}} = {\mathbb{R}}^{2mh}$$, with each parameter encoding a pair of matrices $$A \in {\mathbb{R}}^{h \times m}$$ and $$B \in {\mathbb{R}}^{m \times h}$$. The parameter–function map sends $$(A, B)$$ to $$f_{A,B}: {\mathbb{R}}^{m} \to {\mathbb{R}}^{m}$$ such that for $$x \in {\mathbb{R}}^{m}$$,

$$
f_{A,B}(x) = B A x.  \tag{3}
$$

</callout>

The above architecture is called a two-layer **deep linear network (DLN)**. The architecture can be interpreted as composing two multi-linear neural networks. The vector of outputs of the neurons of the first network becomes the vector of inputs to the second network. The intermediate output vectors are called **activations**.

Note that if $$h \geq m$$, the two-layer DLN architecture indexes the same hypothesis class as in Example 1.2, that of linear transforms on $${\mathbb{R}}^{m}$$. If $$h < m$$, the hypothesis class includes only transforms with rank up to $$h$$.

Finally, we'll add *non-linearity* between pairs of layers. To do so, we introduce a non-linear scalar function $$\sigma : {\mathbb{R}} \to {\mathbb{R}}$$, called an *activation function*, to transform the output of each intermediate neuron. Common examples of activation functions, which we will study in this tutorial, include the following:

1. The **hyperbolic tangent** function $$\displaystyle \tanh(z) = \frac{e^{z}-e^{-z}}{e^{z} + e^{-z}}$$.
2. The **rectified linear unit (ReLU)** function $${\mathrm{relu}}(z) = \max(z, 0)$$.

This results in the following non-linear neural network architecture.

<callout title="Tip" tone="green">

**Example 1.4 (Multi-layer perceptron; MLP).** Define input, output, and parameter spaces as in Example 1.3. Let $$\sigma : {\mathbb{R}} \to {\mathbb{R}}$$ be an activation function. The parameter–function map sends $$(A, B)$$ to the function $$f_{A,B}: {\mathbb{R}}^{m} \to {\mathbb{R}}^{m}$$ such that for $$x \in {\mathbb{R}}^{m}$$,

$$
f_{A,B}(x) = B \cdot \sigma( A x ),  \tag{4}
$$

where we lift the activation function to operate element-wise over column vectors $$A x \in {\mathbb{R}}^{h}$$.

</callout>
This kind of architecture is called a **multi-layer perceptron (MLP).** Note that the two-layer DLN is recovered if we use the identity function as an activation function. However, if we use a non-linear activation function, we can index a much richer hypothesis class.

The expressivity of these architectures is limited, however, by the omission of a basic detail—the inclusion of a bias parameter for each neuron. We invite the reader to correct this omission as our first exercise, which serves as a chance to familiarise oneself with the concept of a parameter–function map.

Modern deep learning leverages more involved parameter–function maps. Neural network architectures are typically defined in a modular fashion, including linear (or affine) layers and non-linear layers like the above, along with more specialised layers (well-known examples including convolutional layers, residual layers, and attention layers).

From [*Singular Learning Theory*](https://iliad-intensive.org/learning/singular-learning-theory/) on iliad-intensive.org. More from this section there: [Exercise 1.1](https://iliad-intensive.org/learning/singular-learning-theory/#ex-biased-neurons).

#### Text
content::
\## 1.3 Statistical models and parameter–distribution maps

The previous sections introduce neural networks and supervised deep learning within a framework of function approximation. An alternative approach is to view supervised learning as statistical inference, and particularly Bayesian inference. This statistical framework is commonly used within the SLT literature, and we will encounter it within this tutorial.

The first step to upgrading our framework is to move from talking about functions to talking about conditional distributions. For each neural network, we should be able to determine not just the output corresponding to each input, but a probability density measuring how likely each output is given each input.

Formally, let $${\mathcal{D}} \subseteq \Delta({\mathcal{Y}})^{{\mathcal{X}}}$$ represent a class of conditional distributions over $${\mathcal{Y}}$$. A distributional neural network architecture comprises a **parameter–distribution map** $$\Psi : {\mathcal{W}} \to {\mathcal{D}}$$. It is sometimes convenient to refer to the conditional distribution $$\Psi(w) : {\mathcal{X}} \to \Delta({\mathcal{Y}})$$ using the notation $$p_{w} : {\mathcal{X}} \to \Delta({\mathcal{Y}})$$. The probability mass/density of a given output $$y \in {\mathcal{Y}}$$ conditional on a given input $$x \in {\mathcal{X}}$$ is typically denoted either $$p_{w}(y \mid x)$$ or $$p(y \mid x, w)$$.

Sometimes, defining a parameter–distribution map is simply a re-framing. For example, in image classification, our output space $${\mathcal{Y}}$$ was a space of distributions over image classes. Let $${\mathcal{C}}$$ represent the underlying class space, then $${\mathcal{Y}} = \Delta({\mathcal{C}})$$ and we can view our parameter–function map $$\Phi : {\mathcal{W}} \to {\mathcal{F}}$$ as a parameter–distribution map $$\Psi : {\mathcal{W}} \to {\mathcal{D}}$$ with $${\mathcal{D}} = {\mathcal{F}} \subseteq {\mathcal{Y}}^{{\mathcal{X}}} = \Delta({\mathcal{C}})^{{\mathcal{X}}}$$.

In other cases, we can easily construct a parameter–distribution map from a parameter–function map by introducing a **noise model**. For example, in regression with an output space $${\mathcal{Y}} = {\mathbb{R}}^{m}$$, given a parameter–function map $$w \mapsto f_{w}$$ we can define a parameter–distribution map $$\Psi : {\mathcal{W}} \to \Delta({\mathcal{Y}})^{{\mathcal{X}}}$$ such that, for $$w\in{\mathcal{W}}$$ and $$x\in{\mathcal{X}}$$,

$$
p(y \mid x, w) = \frac{1}{(2\pi)^{m/2}}\exp\!\left(-\frac{\|y - f_{w}(x)\|^{2}}{2}\right). \tag{11}
$$

The above **Gaussian noise model** amounts to modelling each output $$y$$ as drawn given $$x, w$$ according to the rule $$y = f_{w}(x) + \varepsilon$$ with $$\varepsilon \sim \mathcal{N}(0, I_{m})$$.

As the following exercises explore, performing statistical inference according to the principle of maximum likelihood aligns with the loss-minimisation perspective (given an appropriate choice of loss function).

<callout title="Note" tone="blue">

**Remark (Negative log-likelihood loss).** Exercises 1.3, 1.4 and 1.5 nominally show that some maximum likelihood estimation problems have the same sets of ideal solutions as some carefully-chosen optimisation problems ($$\operatorname*{arg\,min} = \operatorname*{arg\,max}$$). In general, that the global optima for two optimisation problems coincide is insufficient to show that practical optimisation methods will always find the same solutions: practical optimisation methods don't always find global optima. However, in the above cases, your derivation likely reveals a stronger result: the optimisation landscapes for the function approximation problem are related to the optimisation landscape for the maximum likelihood estimation problem by a strictly monotonically decreasing transform (an affine transform of a logarithm).

</callout>

From [*Singular Learning Theory*](https://iliad-intensive.org/learning/singular-learning-theory/) on iliad-intensive.org. More from this section there: [Exercise 1.3](https://iliad-intensive.org/learning/singular-learning-theory/#ex-nll-mse), [Exercise 1.4](https://iliad-intensive.org/learning/singular-learning-theory/#ex-nll-cross-entropy), [Exercise 1.5](https://iliad-intensive.org/learning/singular-learning-theory/#ex-nll-energy).

#### Text
content::
\## 1.4 Bayesian deep learning

The principle of maximum likelihood, explored in the preceding exercises, is one approach to statistical inference. An alternative approach is **Bayesian inference**, which treats $$w$$ as a random variable and maintains a probability distribution over $${\mathcal{W}}$$ reflecting our uncertainty about which parameter best explains the data. The majority of theoretical results in SLT have been developed within this setting (Watanabe 2009; Watanabe 2018, cf.,).

Bayesian learning begins with a **prior** distribution $$\varphi \in \Delta({\mathcal{W}})$$, a probability density on $${\mathcal{W}}$$ representing our beliefs about the parameter $$w$$ before observing any data. Throughout this tutorial, we assume $$\varphi$$ is positive and smooth on $${\mathcal{W}}$$.

<callout title="Definition" tone="blue">

**Definition 1.5 (Posterior distribution, partition function, free energy).** Given a data set of $$n$$ input–output pairs $$(x^{(1)}, y^{(1)}),$$ $$\ldots,$$ $$(x^{(n)}, y^{(n)}) \in {\mathcal{X}} \times {\mathcal{Y}}$$, Bayes' rule updates the prior into the **posterior distribution** $$\pi_{n} \in \Delta({\mathcal{W}})$$, a probability density on $${\mathcal{W}}$$ defined by

$$
\pi_{n}(w) = \frac{1}{Z_{n}}\varphi(w) \prod_{i=1}^{n}p(y^{(i)}\mid x^{(i)}, w) \tag{13}
$$

where $$Z_{n} \in {\mathbb{R}}$$ is a normalising constant called the **partition function** (or **marginal likelihood** or **model evidence**),

$$
Z_{n} = \int_{{\mathcal{W}}}\varphi(w) \prod_{i=1}^{n}p(y^{(i)}\mid x^{(i)}, w)\, dw. \tag{14}
$$

We often work with the **(Bayesian) free energy**, the negative log of the model evidence,

$$
F_{n} = -\log Z_{n}. \tag{15}
$$

</callout>

The posterior re-weights the prior by the likelihood of the observed data: parameters $$w$$ under which the data is more probable receive higher posterior density, while parameters under which the data is improbable are down-weighted.

The partition function $$Z_{n}$$ is the marginal probability of observing the data set, averaged over all parameters weighted by the prior. It quantifies how well the statistical model *as a whole* predicts the observed data. The free energy is an inverted measure of how well the model fits the data.

The **Bayesian deep learning process** is the process of re-weighting each individual parameter vector in response to seeing an increasing amount of data, producing the sequence of belief distributions $$\varphi, \pi_{1}, \pi_{2}, \ldots \in \Delta({\mathcal{W}})$$. Over time, the posterior will concentrate around parameters which provide a good fit for the data (though there is more to the story in the singular case, as we will see in later sections).

Bayesian deep learning is a *global search* in that all parameter vectors are considered in parallel. This makes exact Bayesian learning computationally intractable for non-trivial models, but more analytically tractable than SGD in general. Moreover, as we will explore in later sections, the dynamics of Bayesian learning still reflect the local geometry of the parameter–distribution map.

In preparation for exploring this connection between geometry and learning, we finally introduce localised variants of the partition function and free energy, where the integral in (14) is restricted to a certain neighbourhood in parameter space.

<callout title="Definition" tone="blue">

**Definition 1.6 (Local partition function and local free energy).** Given a neighbourhood $${\mathcal{U}} \subseteq {\mathcal{W}}$$, the **local partition function** and **local free energy** are

$$
Z_{n}({\mathcal{U}}) = \int_{{\mathcal{U}}}\varphi(w) \prod_{i=1}^{n}p(y^{(i)}\mid x^{(i)}, w)\, dw, \qquad F_{n}({\mathcal{U}}) = -\log Z_{n}({\mathcal{U}}). \tag{18}
$$

</callout>

The local partition function (free energy) measures how well (poorly) parameters within a given neighbourhood collectively explain the data. Note, $$Z_{n}({\mathcal{W}}) = Z_{n}$$ and $$F_{n}({\mathcal{W}}) = F_{n}$$.

From [*Singular Learning Theory*](https://iliad-intensive.org/learning/singular-learning-theory/) on iliad-intensive.org. More from this section there: [Exercise 1.6](https://iliad-intensive.org/learning/singular-learning-theory/#ex-gibbs), [Exercise 1.7](https://iliad-intensive.org/learning/singular-learning-theory/#ex-posterior-free-energy), [Exercise 1.8](https://iliad-intensive.org/learning/singular-learning-theory/#ex-partition-decomposition).

#### Text
content::
\## Lecture recording: Singular Learning Theory

The recording of *Singular Learning Theory*, by Kai Ogden (November), will be here before the session starts.

Section to watch in this slot: 0:00:27–0:01:54 (why SLT) and 0:02:35–0:55:42 (set-up, degeneracy, learning coefficient). The full lecture is longer than the slot and optional.

%% To play a recording here, import it into Lens Edu as a private video, then replace this Text segment with a "#### Video" segment whose source:: field links to its transcript. The sync keeps every segment that is not a Text segment (Video, Question, ...), under the introduction, in their order. %%

#### Text
content::
**Discuss:** Post questions in the **Singular learning theory** thread in #online-intensive.

#### Text
content::
\## Further reading

Optional, if you have time after the slot.

#### Video
source:: [[../../../video_transcripts/iliad-deep-learning-is-singular-heres-what-that-means]]

#### Text
content::
\### 1.2 Supervised deep learning and loss functions

In a typical supervised deep learning setting, we are given a data set of pairs $$(x^{(1)}, y^{(1)}),$$ $$\ldots,$$ $$(x^{(n)}, y^{(n)}) \in {\mathcal{X}} \times {\mathcal{Y}}$$. These pairs exemplify inputs and their corresponding (possibly noisy) outputs from an unknown target function $$f : {\mathcal{X}} \to {\mathcal{Y}}$$ which we would like to approximate using a neural network. That is, we would like to find a parameter $$w \in {\mathcal{W}}$$ such that the corresponding function $$f_{w}$$ approximates the target function $$f$$.

Formally, given an example $$(x, y) \in {\mathcal{X}} \times {\mathcal{Y}}$$, define a **per-example loss** function $$L_{x,y}: {\mathcal{W}} \to {\mathbb{R}}$$ to measure the deviation of $$f_{w}(x)$$ from the output $$y$$. A typical loss function for vector outputs $${\mathcal{Y}} \subset {\mathbb{R}}^{m}$$ is to use the **squared error** loss

$$
L_{x,y}(w) = \|f_{w}(x) - y\|^{2}. \tag{5}
$$

If $${\mathcal{Y}} = \Delta^{m-1}$$ is a space of discrete distributions over $$m$$ objects, it is typical to use **cross entropy** loss

$$
L_{x,y}(w) = - \sum_{i=1}^{m} y(i) \log f_{w}(i \mid x). \tag{6}
$$

Given a per-example loss function and a **data distribution** $$q \in \Delta({\mathcal{X}}\times{\mathcal{Y}})$$ over the space of examples (representing our possibly-noisy target function), we formalise the objective of supervised learning as finding $$w \in {\mathcal{W}}$$ so as to minimise the **population loss** function $$L : {\mathcal{W}} \to {\mathbb{R}}$$ defined such that

$$
L(w) = {\mathbb{E}}_{(x,y) \sim q}[L_{x,y}(w)].  \tag{7}
$$

The population loss aggregates differences on outputs for individual inputs into an overall measure of difference between $$f_{w}$$ and the target function.

In practice, we often can't evaluate the population loss over the entire input/output space. We instead optimise an estimator based on our data set of $$n$$ input–output pairs assumed to be sampled independently and identically from $$q$$. Define an **empirical loss** function $$L_{n} : {\mathcal{W}} \to {\mathbb{R}}$$ such that

$$
L_{n}(w) = \frac{1}{n}\sum_{i=1}^{n} L_{x^{(i)},y^{(i)}}(w).  \tag{8}
$$

If the per-example loss is squared error, the empirical loss is known as the **mean squared error** objective.

$$
L_{n}(w) = \frac{1}{n}\sum_{i=1}^{n} \left\| f_{w}(x^{(i)}) - y^{(i)}\right\|^{2}. \tag{9}
$$

Given a loss function, a **training algorithm** is a search algorithm that aims to find $$w \in {\mathcal{W}}$$ such that the loss is approximately minimised. Most modern deep learning algorithms are variants of **stochastic gradient descent (SGD)**, which implements an iterative gradient-based local search of the parameter space using empirical loss on subsamples of the data set.

Through many impressive feats of computer science and hardware/software engineering, we are able to run such training algorithms to find low-loss parameters within parameter spaces with billions of dimensions. The details are vitally important to the success of modern deep learning, but are beyond the scope of this tutorial. We only mention SGD in order to emphasise that *any local search method depends intimately on the properties of the parameter–function map.*

From [*Singular Learning Theory*](https://iliad-intensive.org/learning/singular-learning-theory/) on iliad-intensive.org. More from this section there: [Exercise 1.2](https://iliad-intensive.org/learning/singular-learning-theory/#ex-empirical-population-loss).

#### Text
content::
\### Further watching

- [Singular learning theory I](https://drive.google.com/file/d/1xmoVop7QiVGgRp7b-b5CgJ0xmagEZrxp/view), Daniel Murfet (MISO recording, 74 minutes)
- [Singular learning theory II](https://drive.google.com/file/d/1KnBmhKP3NTBYZhRFW94bdh4YG31beAm6/view), Daniel Murfet (MISO recording, 80 minutes)
