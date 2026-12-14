---
id: '69da3a9d-ca62-4d2c-8671-72dcc20ab399'
title: "Solomonoff induction and AIXI"
duration_minutes: 60
upstream_key: "iliad-online#TUE-2"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/agency/solomonoff-induction/"
source_url: "https://iliad-intensive.org/agency/solomonoff-induction/"
authors:
  - "David Quarel (ARENA)"
  - "Leon Lang (Iliad)"
---

#### Text
content::
*Read or watch, 60 minutes.*

The text below and the recording cover the same ground: read the text, watch the recording, or both. In November many found this lecture fast. Pause whenever you need to.

Post your questions about **Solomonoff induction and AIXI** in [its thread in #online-intensive](https://discord.com/channels/1376305163777605774/1582119948942189016) on Iliad's Discord.

#### Text
content::
\## Reading: Solomonoff induction

The [slides for Solomonoff induction](https://iliad-intensive.org/downloads/solomonoff-induction/solomonoff-induction-slides.pdf) follow the same order. Exercises 1.2, 2.1, 3.1 and 4.1 are the next block's work.

#### Text
content::
\### Overview

Solomonoff induction is the *prediction* half of **Universal AI**: what would an *optimally intelligent* agent do if it only had to predict, given unlimited compute and the weakest possible assumptions? The answer is a single **Bayesian mixture** $$\xi$$ over a countable class $$\mathcal{M}$$ of candidate environments, weighted by a prior $$w_{\nu}$$. It (eventually) predicts as well as the true environment $$\mu$$, and under the **universal** choice — $$\mathcal{M}$$ = all computable environments, prior $$w_{\nu} = 2^{-K(\nu)}$$ with $$K$$ the Kolmogorov complexity — the assumption "$$\mu \in \mathcal{M}$$" becomes "the universe is computable," and Occam's razor drops out of the mathematics.

This module is a worksheet: you build the theory yourself, one problem at a time. The sequel module, [AIXI](https://iliad-intensive.org/agency/aixi), lifts the same mixture to sequential decision-making (learning to *act*).

#### Text
content::
\### Goal and roadmap

**A recipe for prediction:** Solomonoff induction is an attempt to mathematically formalize the [*problem of induction*](https://en.wikipedia.org/wiki/Problem_of_induction) from philosophy: How to make predictions about the future based on past observations?

We formalize this as sequence prediction: There is some true environment $$\mu$$ that generates a sequence $$x_{1}, x_{2}, \dots$$ of (binary) symbols. Each next symbol $$x_{t} \sim \mu(\cdot \mid x_{<t})$$ is sampled from $$\mu$$ conditioned on the past $$x_{<t}$$. A predictor $$P$$ takes the history $$x_{<t}$$ and gives a distribution $$P(\cdot \mid x_{<t})$$ over the next symbol $$x_{t}$$.

We measure the quality of a predictor $$P$$ by the $$\mu$$-expected squared prediction error, summed over every timestep:

$$
\begin{aligned}S_{\infty}^{\mu} := \sum_{t=1}^{\infty}\sum_{x_{<t} \in \mathbb{B}^{t-1}}\mu(x_{<t}) \sum_{x_t \in \mathbb{B}}\big( P(x_{t} \mid x_{<t}) - \mu(x_{t} \mid x_{<t}) \big)^{2}.  \quad\text{(1)}\end{aligned}
$$

How to construct a predictor $$P$$ such that $$S^{\mu}_{\infty}$$ is small (or at least finite)? Bayesian inference to the rescue: we choose as our predictor a *Bayesian mixture* $$\xi$$ over a countable class $${\mathcal{M}} = \{\nu_{1}, \nu_{2}, \dots\}$$ of candidate environments, weighted by prior beliefs $$w_{\nu}$$ (formalized in Definition 1.2). The main results we build up to are:

- **Cumulative bound** (Section 4): Assuming $$\mu \in {\mathcal{M}}$$, $$S^{\mu}_{\infty} \leq -\ln w_{\mu}$$. The higher the prior on $$\mu$$, the lower the prediction error.
- **Explicit bound** (Exercise 4.2): specialize to the Solomonoff prior $$w_{\nu} = 2^{-K(\nu)}$$ to get $$S^{\mu}_{\infty} \leq K(\mu)\ln 2$$, where $$K$$ is the *Kolmogorov complexity*.
- **Pareto optimality** (Exercises 6.2 and 8.2): no other predictor weakly dominates $$\xi$$ on every $$\nu \in {\mathcal{M}}$$, for either KL or squared loss.
- **Misspecified version** (Section 7): If $$\mu \not\in {\mathcal{M}}$$, the cumulative bound becomes $$-\ln w_{\hat\mu}+ D_{n}(\mu \parallel \hat\mu)$$: the constant complexity term plus an approximation term $$D_{n}(\mu \parallel \hat\mu) = \sum_{t=1}^{n} d_{t}(\mu \parallel \hat\mu)$$ that in general grows linearly in $$n$$, so $$S^{\mu}_{\infty}$$ diverges. Here $$\hat{\mu}\in {\mathcal{M}}$$ is the "closest" environment to $$\mu$$.

#### Text
content::
\### Notation

For more background, see [the corresponding post on Solomonoff induction](https://www.lesswrong.com/posts/HSDumToH57nSRdLST/a-technical-introduction-to-solomonoff-induction-without-k).

<callout title="Note" tone="blue">

**Symbols used throughout.**

- $$\mathbb{B}= \{\texttt{0}, \texttt{1}\}$$: the binary alphabet; $$\mathbb{B}^{*}$$ all finite binary strings; $$\mathbb{B}^{n}$$ length-$$n$$ strings.
- $$\epsilon$$: the empty string.
- $$xy$$: string concatenation. if $$x := x_{1:n}$$ and $$y := y_{1:m}$$ then $$xy = x_{1} \ldots x_{n} y_{1} \ldots y_{m}$$.
- $$x_{i:j}:= x_{i} x_{i+1}\ldots x_{j}$$.
- $$x_{<t}:= x_{1} x_{2} \cdots x_{t-1}$$.
- $$\nu, \rho$$: generic environments / predictors. $$\mu$$: the true (unknown) environment generating the data. $$\xi$$: a Bayesian mixture of environments.
- $${\mathcal{M}} = \{\nu_{1}, \nu_{2}, \ldots\}$$: a countable class of candidate environments.
- $$w_{\nu} > 0$$ with $$\sum_{\nu \in {\mathcal{M}}}w_{\nu} = 1$$: the prior over $${\mathcal{M}}$$. $$w(\nu \mid x_{<t})$$: the posterior after observing $$x_{<t}$$.
- $$\Delta \mathcal{X}$$: the set of probability distributions over a finite set $$\mathcal{X}$$.

</callout>

#### Text
content::
\### 1. The mixture is a predictor

<callout title="Definition" tone="blue">

**Definition 1.1 (Environment).** An **environment** $$\nu$$ assigns to each history $$x_{<t}\in \mathbb{B}^{*}$$ a predictive distribution $$\nu(\cdot \mid x_{<t}) \in \Delta \mathbb{B}$$ over the next symbol. The conditional joint probability of a string $$x \in \mathbb{B}^{*}$$, conditioned on $$y \in \mathbb{B}^{*}$$, is defined as

$$
\nu(x_{1:n}| y) ~:=~ \prod_{t=1}^{n}\nu(x_{t} \mid y x_{<t}), \qquad \nu(\epsilon) := 1.
$$

The unconditional joint is defined as $$\nu(x_{1:n}) := \nu(x_{1:n}\mid \epsilon)$$. The true (unknown) environment generating the data is denoted $$\mu$$.

</callout>

<callout title="Note" tone="blue">

**Remark.** One can show that $$\nu(x_{1:t}) = \nu(x_{<t}) \cdot \nu(x_{t} \mid x_{<t})$$ and $$\nu(x) = \nu(x\texttt{0}) + \nu(x\texttt{1})$$ for all $$x \in \mathbb{B}^{*}$$.

</callout>

<callout title="Definition" tone="blue">

**Definition 1.2 (Bayesian mixture $$\xi$$).** Let $${\mathcal{M}} = \{\nu_{1}, \nu_{2}, \dots\}$$ be a countable class of environments with prior weights $$w_{\nu} > 0$$ satisfying $$\sum_{\nu \in {\mathcal{M}}}w_{\nu} = 1$$. The **Bayesian mixture** is defined as a prior-weighted mixture over all environments $$\nu$$ in $${\mathcal{M}}$$:

$$
\xi(x_{1:t}) ~:=~ \sum_{\nu \in {\mathcal{M}}}w_{\nu}\, \nu(x_{1:t}). \tag{2}
$$

Its one-step predictive distribution is

$$
\xi(x_{t} \mid x_{<t}) ~=~ \sum_{\nu \in {\mathcal{M}}}w(\nu \mid x_{<t})\, \nu(x_{t} \mid x_{<t}),
$$

with posterior weights

$$
w(\nu \mid x_{<t}) ~:=~ w_{\nu}\, \frac{\nu(x_{<t})}{\xi(x_{<t})}\qquad w(\nu \mid \epsilon) := w_{\nu}.
$$

Here $$w(\nu \mid x_{<t})$$ is the *posterior* belief in $$\nu$$ after observing $$x_{<t}$$.

</callout>

The mixture $$\xi$$ is defined as a sum of *joint* probabilities. To use it as a predictor we need its one-step conditional $$\xi(x_{t} \mid x_{<t})$$, and we need to know it is a genuine probability distribution (so that, later, Pinsker's inequality applies to it).

*Exercises in this section, on [the Iliad site](https://iliad-intensive.org/agency/solomonoff-induction/#1-the-mixture-is-a-predictor): 1.1, 1.2, 1.3, 1.4.*

#### Text
content::
\### 3. Mixture dominance

The mixture $$\xi$$ never assigns much less probability than any single environment weighted by its prior. This single inequality is the engine behind the cumulative bound of Section 4 below: dividing through gives $$\mu(x)/\xi(x) \leq 1/w_{\mu}$$, which is then fed into Pinsker and the chain rule in the proof of the main cumulative bound.

<callout title="Note" tone="blue">

**Remark (Solomonoff specialization).** Under the Solomonoff prior, $$w_{\nu} = 2^{-K(\nu)}$$, so the bound becomes

$$
\xi_{U}(x) ~\geq~ 2^{-K(\nu)}\cdot \nu(x) \qquad \text{for every computable }\nu.
$$

This is what makes $$\xi_{U}$$ *universal*: a single predictor dominates the entire computable model class up to a factor that depends only on the model's description length.

</callout>

*Exercise in this section, on [the Iliad site](https://iliad-intensive.org/agency/solomonoff-induction/#3-mixture-dominance): 3.1.*

#### Text
content::
\### 4. Cumulative prediction error bound (main result)

The next ingredient relates squared prediction error to KL divergence (Cover & Thomas 2006, Lemma 11.6.1). We require the following inequality:

<callout title="Theorem" tone="green">

**Theorem 4.1 (Pinsker's inequality).** Let $$P$$ and $$Q$$ be probability distributions over $$\mathbb{B}= \{\texttt{0}, \texttt{1}\}$$, i.e., $$p_{0}, p_{1}, q_{0}, q_{1} \geq 0$$ with $$p_{0} + p_{1} = 1$$ and $$q_{0} + q_{1} = 1$$. Write $$p_{x} = P(x)$$ and $$q_{x} = Q(x)$$. Then

$$
\sum_{x \in \mathbb{B}}\big( q_{x} - p_{x} \big)^{2} \;\leq\; \sum_{x \in \mathbb{B}}p_{x} \ln \frac{p_{x}}{q_{x}}. \tag{$\star$}
$$

</callout>
The proof of this inequality is mostly tedious algebra but is included in Appendix A.

<callout title="Definition" tone="blue">

**Definition 4.2 (Cumulative expected and per-step squared prediction error).** For environments / predictors $$\nu, \rho$$ and horizon $$n \geq 1$$, the **cumulative expected squared error** and the **per-step squared error at step $$t$$** are

$$
\begin{aligned}S_{n}(\nu \parallel \rho)~&:=~ \sum_{t=1}^{n} s_{t}(\nu \parallel \rho) \\ s_{t}(\nu \parallel \rho) ~&:=~ \sum_{x_{<t} \in \mathbb{B}^{t-1}}\nu(x_{<t}) \sum_{x_t \in \mathbb{B}}\bigl(\nu(x_{t} \mid x_{<t}) - \rho(x_{t} \mid x_{<t})\bigr)^{2}\end{aligned}
$$

Write $$S_{\infty}(\nu \parallel \rho) := \lim_{n \to \infty}S_{n}(\nu \parallel \rho)$$ and $$S_{\infty}^{\mu} := S_{\infty}(\mu \parallel \xi)$$.

</callout>

*Exercises in this section, on [the Iliad site](https://iliad-intensive.org/agency/solomonoff-induction/#4-cumulative-prediction-error-bound-main-result): 4.1, 4.2, 4.3.*

#### Text
content::
\### 5. Bounded number of prediction mistakes

So far we have bounded *squared error*. For a deterministic environment (i.e. a single infinite binary sequence $$x_{1}^{*}, x_{2}^{*}, \dots$$ in $${\mathcal{M}}$$), one can ask the sharper $$0/1$$-loss question: how often does the mixture predict the *wrong bit*? The cumulative bound is strong enough to give an answer.

Let $$\mu \in {\mathcal{M}}$$ be a deterministic environment, so $$\mu(x_{t} \mid x_{<t}) \in \{0,1\}$$ on every history; write $$x_{t}^{*}$$ for the unique bit on which $$\mu(\cdot \mid x^{*}_{<t})$$ puts all its mass. Define the **threshold predictor** associated with $$\xi$$: at each step, predict the more-likely bit,

$$
\hat{x}_{t} ~:=~ \arg\max_{x \in \mathbb{B}}\xi(x \mid x_{<t}) \qquad \text{(break ties arbitrarily).}
$$

We say the mixture makes a **mistake** at time $$t$$ if $$\hat{x}_{t} \neq x_{t}^{*}$$.

<callout title="Note" tone="blue">

**Remark (Solomonoff specialization).** Under the Solomonoff prior $$w_{\mu} = 2^{-K(\mu)}$$, so $$-\ln w_{\mu} = K(\mu)\ln 2$$ and the bound becomes

$$
{}\#\{\, t \geq 1 \;:\; \hat{x}_{t} \neq x_{t}^{*} \,\} ~\leq~ 2 K(\mu) \ln 2.
$$

With $$\ln 2 \approx 0.693$$ the constant is just under $$1.4$$, so if the true environment $$\mu$$ is computable, and can be described by a program at most $$k$$ bits long, then the predictor $$\xi$$ will make at worst $$\approx 1.4 k$$ mistakes over predicting the entire sequence $$x^{*}_{1:\infty}$$. Note that the bound is purely existence-style: it does not say *when* the mistakes happen. They could all occur at the start, or be arbitrarily far into the future.

</callout>

*Exercise in this section, on [the Iliad site](https://iliad-intensive.org/agency/solomonoff-induction/#5-bounded-number-of-prediction-mistakes): 5.1.*

#### Text
content::
\### C. The model class

All results in this sheet hold for any countable class $${\mathcal{M}}$$ and prior $$w_{\nu}$$. The canonical **Solomonoff** choice takes $${\mathcal{M}}$$ to be the class of all computable environments and the **Solomonoff prior**

$$
w_{\nu} ~:=~ 2^{-K(\nu)},
$$

where $$K(\nu)$$ is the *Kolmogorov complexity* of $$\nu$$: the length of the shortest program that computes $$\nu$$. The Bayesian mixture $$\xi$$ under this particular prior is the *universal mixture*, written $$\xi_{U}$$. With this class the assumption $$\mu \in {\mathcal{M}}$$ reduces to "the universe is computable": as weak an assumption as one can make. For technical details on Kolmogorov complexity, see (Hutter et al. 2024, §2.7).

The class of all computable measures is countable but not enumerable (by the halting problem, you can't decide which Turing machines define total functions), so one can't even formally write $$\sum_{\nu \in {\mathcal{M}}}\ldots$$, as the decision problem of determining if $$\nu \overset{?}{\in}{\mathcal{M}}$$ is undecidable. A faithful construction of $$\xi_{U}$$ requires expanding $${\mathcal{M}}$$ to all *lower-semicomputable semimeasures* (Levin), at which point $$\xi_{U}$$ becomes a semimeasure rather than a measure: $$\sum_{x} \xi_{U}(x) \leq 1$$ instead of $$=1$$, conditionals may not sum to $$1$$, and every other proof in this sheet gains a side-case. This also gives the nice benefit that $$\xi \in \mathcal{M}$$.

We dodge all of this: $${\mathcal{M}}$$ is just *some* countable set of proper measures with $$\mu \in {\mathcal{M}}$$, and we assume $$K(\nu)$$ is defined for each $$\nu \in {\mathcal{M}}$$ when we need it. We never need $$\xi$$ itself to be in $${\mathcal{M}}$$, nor do we need its computability, so we don't ask. See (Hutter 2005, §2.4.3) for the full Levin construction.

#### Text
content::
\## Reading: AIXI

The [slides for AIXI](https://iliad-intensive.org/downloads/aixi/aixi-slides.pdf) follow the same order.

#### Text
content::
\### Overview

AIXI is the *action* half of **Universal AI**: it lifts the Bayesian mixture from [Solomonoff induction](https://iliad-intensive.org/agency/solomonoff-induction) — learning to predict — to learning to act. Now the agent takes actions that shape what it observes, and AIXI is the **Bayes-optimal policy** over a universal mixture $$\xi$$ of environments. It learns to act as well as if it knew the true environment $$\mu$$. Under the universal choice — $${\mathcal{M}}$$ = all lower-semicomputable environments, prior $$w_{\nu} = 2^{-K(\nu)}$$ — the assumption "$$\mu \in {\mathcal{M}}$$" again becomes "the universe is computable."

#### Text
content::
\### Goal and roadmap

This exercise sheet builds towards three main results:

- **On-policy value convergence** (Section 7): the Bayesian mixture $$\xi$$ learns to predict the value of any fixed policy as well as the true environment $$\mu$$.
- **AIXI can't be fooled** (Section 8): in deterministic environments, the Bayes-optimal agent is guaranteed non-zero value whenever optimal value is non-zero.
- **Self-optimizing property** (Section 11, advanced stretch goal): the Bayes-optimal policy $$\pi_{\xi}^{*}$$ learns to *act* as well as if it knew $$\mu$$, provided that any learnable policy can achieve this. This is the central theoretical justification for the AIXI agent.

A good target is to complete Sections 7 and 8. The self-optimizing property (Sections 9–11) requires substantial additional machinery (supermartingales, change of measure) and is an advanced stretch goal.

**Critical path.** The three results share a common foundation (Sections 0–4) and then diverge:

![diagram](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/iliad-aixi-tikz-4dc0e19d14b9-aa77790f.png)

**In summary:**

- Sections 0–4 establish the Bayesian RL framework: measure algebra, mixture properties, existence of optimal policies, dominance, and linearity.
- Section 5 derives the explicit expectimax form of AIXI.
- Sections 6–7 prove *on-policy value convergence*: $$V_{\xi}^{\pi}$$ and $$V_{\mu}^{\pi}$$ become indistinguishable for any fixed $$\pi$$.
- Section 8 shows *AIXI can't be fooled*: the Bayes-optimal agent achieves non-zero value whenever optimal value is non-zero (in deterministic environments).
- Sections 9–11 (advanced stretch goal) prove the *self-optimizing property*: if any policy can learn to act optimally, $$\pi_{\xi}^{*}$$ inherits this.

#### Text
content::
\### The Bayesian mixture and value function

<callout title="Definition" tone="blue">

**Definition 0.1 (Model class, prior, and Bayesian mixture $$\xi$$).** Let $${\mathcal{M}} = \{\nu_{1}, \nu_{2}, \ldots\}$$ be a countable class of environments with prior weights $$w_{\nu} > 0$$ satisfying $$\sum_{\nu \in {\mathcal{M}}}w_{\nu} \leq 1$$. We assume $$\mu \in {\mathcal{M}}$$.

The **Bayesian mixture** $$\xi$$ is defined as

$$
\xi({\text{\ae}}_{1:t}) := \sum_{\nu \in {\mathcal{M}}}w_{\nu}\, \nu({\text{\ae}}_{1:t}) \quad \text{ and }\quad \xi(e_{t} \mid {\text{\ae}}_{<t}a_{t}) := \xi({\text{\ae}}_{1:t}) / \xi({\text{\ae}}_{<t}).
$$

One can show that the one-step predictive distribution can be written as

$$
\xi(e_{t} \mid {\text{\ae}}_{<t}a_{t}) ~=~ \sum_{\nu \in {\mathcal{M}}}w(\nu \mid {\text{\ae}}_{<t})\, \nu(e_{t} \mid {\text{\ae}}_{<t}a_{t}),
$$

where the **posterior weight** is

$$
w(\nu \mid {\text{\ae}}_{<t}) ~:=~ w_{\nu} \,\frac{\nu({\text{\ae}}_{<t})}{\xi({\text{\ae}}_{<t})}, \qquad w(\nu \mid \epsilon) := w_{\nu}.
$$

See Appendix A for a worked example.

</callout>

<callout title="Definition" tone="blue">

**Definition 0.2 (Expectation $${\mathbb{E}}_{\nu}^{\pi}$$).** For a function $$f : {\mathcal{H}} \to \mathbb{R}$$ of a finite future segment $${\text{\ae}}'_{t:m}$$:

$$
{\mathbb{E}}_{\nu}^{\pi}[f \mid {\text{\ae}}_{<t}] ~:=~ \underset{{\text{\ae}}_{t:m} \sim \nu^\pi(\cdot \mid {\text{\ae}}_{<t})}{{\mathbb{E}}}[f] ~=~ \sum_{{\text{\ae}}'_{t:m}}\nu^{\pi}({\text{\ae}}'_{t:m}\mid {\text{\ae}}_{<t})\, f({\text{\ae}}'_{t:m}).
$$

For functions $$f$$ of the infinite future (like the value function), with a sequence $$f_{1}, f_{2}, \ldots \to f$$, where $$f_{m}$$ depends only on $${\text{\ae}}'_{t:m}$$, we define $${\mathbb{E}}_{\nu}^{\pi}[f \mid {\text{\ae}}_{<t}] := \lim_{m \to \infty}{\mathbb{E}}_{\nu}^{\pi}[f_{m} \mid {\text{\ae}}_{<t}]$$.

</callout>

<callout title="Definition" tone="blue">

**Definition 0.3 (Discounted return $$G_{t:m}$$).** Fix a discount factor $$\gamma \in (0,1)$$, held constant throughout. The **discounted return** at time step $$t$$, up to horizon $$m$$, is

$$
G^{\gamma}_{t:m}~:=~ \sum_{k=t+1}^{m}\gamma^{k-(t+1)}\, r_{k} ~=~ r_{t+1}+ \gamma\, r_{t+2}+ \cdots + \gamma^{m-t}\, r_{m}.
$$

Since $$\gamma$$ is fixed we drop it and write $$G_{t:m}\equiv G^{\gamma}_{t:m}$$. It satisfies the recursion $$G_{t:m}= r_{t+1}+ \gamma\, G_{t+1:m}$$, with $$G_{m-1:m}= r_{m}$$ and $$G_{n:m}= 0$$ for $$n \geq m$$. The **infinite-horizon return** is the pointwise limit

$$
G_{\geq t}~\equiv~ G_{t:\infty}~:=~ \lim_{m \to \infty}G_{t:m}~=~ \sum_{k=t+1}^{\infty}\gamma^{k-(t+1)}\, r_{k},
$$

with the clean recursion $$G_{\geq t}= r_{t+1}+ \gamma\, G_{\geq t+1}$$ and no boundary cases.

</callout>

<callout title="Definition" tone="blue">

**Definition 0.4 (Value function[^1]).** The **value** of policy $$\pi$$ in environment $$\nu$$ with horizon $$m \geq t$$ given history $${\text{\ae}}_{<t}$$ is

$$
\begin{aligned}&V_{\nu}^{\pi,m}({\text{\ae}}_{<t}) ~:=~ (1-\gamma)\, {\mathbb{E}}_{\nu}^{\pi}\!\left[G_{t-1:m}\mid {\text{\ae}}_{<t}\right] \\ ~&=~ (1-\gamma) \sum_{{\text{\ae}}_{t:m}}\nu^{\pi}({\text{\ae}}_{t:m}\mid {\text{\ae}}_{<t})\, G_{t-1:m}\\ ~&=~ (1-\gamma) \sum_{{\text{\ae}}_{t:m}}\nu^{\pi}({\text{\ae}}_{t:m}\mid {\text{\ae}}_{<t}) \left[ \sum_{k=t}^{m}\gamma^{k-t}r_{k} \right].\end{aligned}
$$

The **infinite-horizon value** is the pointwise limit $$V_{\nu}^{\pi,\infty}({\text{\ae}}_{<t}) := \lim_{m \to \infty}V_{\nu}^{\pi,m}({\text{\ae}}_{<t}) = (1-\gamma)\, {\mathbb{E}}_{\nu}^{\pi}[G_{\geq t-1}\mid {\text{\ae}}_{<t}]$$. We write $$V_{\nu}^{\pi} \equiv V_{\nu}^{\pi,\infty}$$ for short.

The **optimal value** is $$V_{\nu}^{*,m}({\text{\ae}}_{<t}) := \sup_{\pi} V_{\nu}^{\pi,m}({\text{\ae}}_{<t})$$ for $$m \in \mathbb{N}\cup \{\infty\}$$, with $$V_{\nu}^{*} \equiv V_{\nu}^{*,\infty}$$. [^2] An **optimal policy** $$\pi_{\nu}^{*}$$ satisfies $$V_{\nu}^{\pi_\nu^*}= V_{\nu}^{*}$$. The **Bayes-optimal policy** is $$\pi_{\xi}^{*} \in \operatorname*{arg\,max}_{\pi} V_{\xi}^{\pi}$$.

</callout>

<callout title="Note" tone="blue">

**Remark (AIXI).** All results in this sheet hold for any countable $${\mathcal{M}}$$ and prior weights $$w_{\nu}$$. **AIXI** is a special case of the Bayes-optimal policy $$\pi_{\xi}^{*}$$ for the particular choice $${\mathcal{M}} :=$$ the class of all lower-semicomputable chronological semimeasures, and prior $$w_{\nu} := 2^{-K(\nu)}$$, where $$K(\nu)$$ is the Kolmogorov complexity of $$\nu$$: the length of the shortest program that computes $$\nu$$. The resulting agent is written $$\pi^{*}_{\xi_U}$$, or simply AI$$\xi$$.

**Why this $${\mathcal{M}}$$?** By including every computable environment, the assumption $$\mu \in {\mathcal{M}}$$ reduces to "the universe is computable": as weak an assumption as one can make.

**Why this prior?** The prior $$2^{-K(\nu)}$$ is *dominant*: for any other computable prior $$w'_{\nu}$$, there exists a constant $$c > 0$$ such that $$2^{-K(\nu)}\geq c \cdot w'_{\nu}$$ for all $$\nu$$.

**Caveat:** The constant $$c$$ depends on the choice of universal Turing machine $$U$$, and adversarial choices of $$U$$ can make AIXI behave arbitrarily badly (Leike & Hutter 2015).

See (Hutter et al. 2024): Chapter 2.7 for Kolmogorov complexity, Chapters 3.7–3.8 for the model class and universal prior, and Chapter 7.4 for AIXI itself.

</callout>

[^1]: See Appendix A for a worked example. For simplicity, we consider only geometric discounting.
[^2]: The optimal value is defined as a $$\sup$$ over policies. In general, a supremum need not be attained (e.g. $$\sup_{x \in (0,1)}x = 1$$ but no $$x \in (0,1)$$ achieves it). Section 2 shows that the sup is attained in our setting.

#### Text
content::
\## Lecture: Solomonoff Induction and AIXI

The recording of *Solomonoff Induction and AIXI*, by David Quarel, will be here before the session starts.

Section to watch in this slot: 0:45:37–1:44:33 (59 minutes). The full lecture is longer and optional: watch it before the day if you like.

%% To play a recording here, import it into Lens Edu as a private video, then replace this Text segment with a "#### Video" segment whose source:: field links to its transcript. The sync keeps every segment that is not a Text segment (Video, Question, ...), under the introduction, in their order. %%

#### Text
content::
\## Further watching

- *Solomonoff induction and AIXI*, Cole Wyeth (MISO recording, 67 minutes)
- *How AIXI helps with AI safety research*, Michael Cohen (MISO recording, 78 minutes)

#### Text
content::
**Discuss:** Post questions in [the Solomonoff induction and AIXI thread](https://discord.com/channels/1376305163777605774/1582119948942189016) while you read or watch.
