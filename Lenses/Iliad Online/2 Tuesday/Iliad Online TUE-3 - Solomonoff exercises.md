---
id: '2f94495f-2e14-42f3-8510-6b3102d53661'
title: "The cumulative prediction error bound"
duration_minutes: 60
upstream_key: "iliad-online#TUE-3"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/agency/solomonoff-induction/"
authors:
  - "David Quarel (ARENA)"
  - "Leon Lang (Iliad)"
source_url: "https://iliad-intensive.org/agency/solomonoff-induction/"
---

#### Text
content::
*Europe and India 11:10-12:10 CET / 15:40-16:40 IST · Americas 10:10-11:10 PT / 13:10-14:10 ET · in your breakout room, 60 minutes*

Work with your group in your breakout room on the Zoom call. Exercise 4.1 is the main result. It uses the three exercises before it. Do the steps in order. Solutions are under each exercise: try for a few minutes before you open one. Office hours are open.

Post your questions about **Solomonoff induction and AIXI** in [its thread in #online-intensive](https://discord.com/channels/1376305163777605774/1582119948942189016) on Iliad's Discord.

#### Text
content::
\## Definition 1.1 (Environment)

<callout title="Definition" tone="blue">

**Definition 1.1 (Environment).** An **environment** $$\nu$$ assigns to each history $$x_{<t}\in \mathbb{B}^{*}$$ a predictive distribution $$\nu(\cdot \mid x_{<t}) \in \Delta \mathbb{B}$$ over the next symbol. The conditional joint probability of a string $$x \in \mathbb{B}^{*}$$, conditioned on $$y \in \mathbb{B}^{*}$$, is defined as

$$
\nu(x_{1:n}| y) ~:=~ \prod_{t=1}^{n}\nu(x_{t} \mid y x_{<t}), \qquad \nu(\epsilon) := 1.
$$

The unconditional joint is defined as $$\nu(x_{1:n}) := \nu(x_{1:n}\mid \epsilon)$$. The true (unknown) environment generating the data is denoted $$\mu$$.

</callout>

#### Text
content::
\## Definition 1.2 (Bayesian mixture)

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

#### Text
content::
\## Exercise 1.2 (Mixture is a predictor)

<callout title="Exercise" tone="amber">
**Exercise 1.2 (Mixture is a predictor) [10].** Starting from $$\xi(x_{1:t}) = \sum_{\nu \in {\mathcal{M}}}w_{\nu}\, \nu(x_{1:t})$$, show that

$$
\xi(x_{t} \mid x_{<t}) ~=~ \sum_{\nu \in {\mathcal{M}}}w(\nu \mid x_{<t})\, \nu(x_{t} \mid x_{<t}), \qquad w(\nu \mid x_{<t}) := w_{\nu}\, \frac{\nu(x_{<t})}{\xi(x_{<t})},
$$

and conclude that $$\sum_{x_t \in \mathbb{B}}\xi(x_{t} \mid x_{<t}) = 1$$, i.e. $$\xi(\cdot \mid x_{<t})$$ is a probability distribution over $$\mathbb{B}$$.

<callout title="Hint" tone="neutral" collapse="closed">

Write $$\xi(x_{t} \mid x_{<t}) = \xi(x_{1:t}) / \xi(x_{<t})$$, expand the numerator, and use the chain rule $$\nu(x_{1:t}) = \nu(x_{<t})\, \nu(x_{t} \mid x_{<t})$$ (Definition 1.1). For the last part, note that the posterior weights sum to $$1$$.

</callout>
</callout>

<callout title="Solution" tone="neutral" collapse="closed">

The one-step conditional is the ratio of joint to marginal, $$\xi(x_{t} \mid x_{<t}) := \xi(x_{1:t}) / \xi(x_{<t})$$. Expanding the numerator and applying the chain rule $$\nu(x_{1:t}) = \nu(x_{<t})\, \nu(x_{t} \mid x_{<t})$$ to each term:

$$
\begin{aligned}\xi(x_{t} \mid x_{<t}) ~&=~ \frac{\sum_{\nu \in {\mathcal{M}}}w_{\nu}\, \nu(x_{1:t})}{\xi(x_{<t})}~=~ \frac{\sum_{\nu \in {\mathcal{M}}}w_{\nu}\, \nu(x_{<t})\, \nu(x_{t} \mid x_{<t})}{\xi(x_{<t})}\\ ~&=~ \sum_{\nu \in {\mathcal{M}}}\underbrace{\frac{w_{\nu}\, \nu(x_{<t})}{\xi(x_{<t})}}_{=\, w(\nu \mid x_{<t})}\, \nu(x_{t} \mid x_{<t}) ~=~ \sum_{\nu \in {\mathcal{M}}}w(\nu \mid x_{<t})\, \nu(x_{t} \mid x_{<t}).\end{aligned}
$$

The posterior weights are non-negative and sum to $$1$$:

$$
\sum_{\nu \in {\mathcal{M}}}w(\nu \mid x_{<t}) ~=~ \frac{\sum_{\nu \in {\mathcal{M}}}w_{\nu}\, \nu(x_{<t})}{\xi(x_{<t})}~=~ \frac{\xi(x_{<t})}{\xi(x_{<t})}~=~ 1.
$$

Therefore $$\xi(\cdot \mid x_{<t})$$ is a convex combination of the probability distributions $$\nu(\cdot \mid x_{<t})$$, so it is itself a probability distribution over $$\mathbb{B}$$:

$$
\sum_{x_t \in \mathbb{B}}\xi(x_{t} \mid x_{<t}) ~=~ \sum_{\nu \in {\mathcal{M}}}w(\nu \mid x_{<t}) \underbrace{\sum_{x_t \in \mathbb{B}} \nu(x_t \mid x_{<t})}_{=\, 1}~=~ \sum_{\nu \in {\mathcal{M}}}w(\nu \mid x_{<t}) ~=~ 1.
$$

</callout>

#### Text
content::
\## 2. KL divergence

The KL divergence between two joint distributions over a length-$$n$$ history splits, by an inductive application of the chain rule for probabilities, into a sum of per-step conditional KLs. This telescoping identity lets us trade a single joint KL over an entire history for a sum of per-step KLs (and vice versa): exactly the bridge we will need in Section 4.

We introduce two pieces of notation that will be used throughout the rest of the worksheet:

<callout title="Definition" tone="blue">

**Definition 2.1 (Cumulative and per-step KL).** For environments / predictors $$\nu, \rho$$, horizon $$n \geq 1$$, and $$1 \leq t \leq n$$, the **cumulative joint KL** and the **expected per-step KL at step $$t$$** are

$$
\begin{aligned}D_{n}(\nu \parallel \rho) ~&:=~ \sum_{x_{1:n} \in \mathbb{B}^n}\nu(x_{1:n}) \,\ln \frac{\nu(x_{1:n})}{\rho(x_{1:n})}, \\[6pt] d_{t}(\nu \parallel \rho) ~&:=~ \sum_{x_{<t} \in \mathbb{B}^{t-1}}\nu(x_{<t}) \sum_{x_t \in \mathbb{B}}\nu(x_{t} \mid x_{<t}) \,\ln \frac{\nu(x_{t} \mid x_{<t})}{\rho(x_{t} \mid x_{<t})},\end{aligned}
$$

with the conventions $$0 \ln \tfrac{0}{q}:= 0$$ for $$q \geq 0$$ and $$p \ln \tfrac{p}{0}:= \infty$$ for $$p > 0$$.

We write $$D_{\infty}(\nu \parallel \rho) := \lim_{t \to \infty}D_{t}(\nu \parallel \rho)$$ and $$D^{\mu}_{\infty} := D_{\infty}(\mu \parallel \xi)$$.

</callout>

<callout title="Theorem" tone="green">

**Theorem 2.2 (KL divergence is non-negative).** For any environments $$\nu, \rho$$ and any horizon $$n \geq 1$$ and step $$1 \leq t \leq n$$:

**(a)** $$D_{n}(\nu \parallel \rho) \geq 0$$, with equality iff $$\nu(x_{1:n}) = \rho(x_{1:n})$$ for every $$x_{1:n}\in \mathbb{B}^{n}$$ with $$\nu(x_{1:n}) > 0$$.

**(b)** $$d_{t}(\nu \parallel \rho) \geq 0$$, with equality iff $$\nu(x_{t} \mid x_{<t}) = \rho(x_{t} \mid x_{<t})$$ for every $$x_{<t}$$ with $$\nu(x_{<t}) > 0$$ and every $$x_{t} \in \mathbb{B}$$.

Proof in Appendix B.

</callout>

#### Text
content::
\## Exercise 2.1 (Telescoping KL)

<callout title="Exercise" tone="amber">
**Exercise 2.1 (Telescoping KL) [10].** Show by induction on $$n$$ that for all environments $$\nu, \rho$$,

$$
D_{n}(\nu \parallel \rho) ~=~ \sum_{t=1}^{n}d_{t}(\nu \parallel \rho),
$$

where on the right-hand side, the $$t=1$$ summand uses the conventions $$\nu(x_{1} \mid x_{<1}) := \nu(x_{1})$$, $$\rho(x_{1} \mid x_{<1}) := \rho(x_{1})$$.

<callout title="Hint" tone="neutral" collapse="closed">

For the induction step, factor $$\nu(x_{1:n}) = \nu(x_{<n})\,\nu(x_{n} \mid x_{<n})$$ (and likewise for $$\rho$$) inside the log; the log splits additively into two pieces matching $$D_{n-1}(\nu \parallel \rho)$$ and $$d_{n}(\nu \parallel \rho)$$.

</callout>
</callout>

<callout title="Solution" tone="neutral" collapse="closed">

By induction on $$n$$.

**Base case ($$n = 1$$):**

$$
D_{1}(\nu \parallel \rho) ~=~ \sum_{x_1}\nu(x_{1}) \ln \frac{\nu(x_{1})}{\rho(x_{1})}~=~ d_{1}(\nu \parallel \rho),
$$

using $$\nu(x_{1} \mid x_{<1}) := \nu(x_{1})$$ and likewise for $$\rho$$.

**Induction step.** Apply the chain rule for probabilities (Definition 1.1) inside the log: $$\nu(x_{1:n}) = \nu(x_{<n})\,\nu(x_{n} \mid x_{<n})$$, and similarly for $$\rho$$. The log splits additively:

$$
\begin{aligned}&D_{n}(\nu \parallel \rho) \\ ~&=~ \sum_{x_{1:n} \in \mathbb{B}^n}\nu(x_{1:n}) \,\ln \frac{\nu(x_{1:n})}{\rho(x_{1:n})}\\ ~&=~ \sum_{x_{1:n}}\nu(x_{n} \mid x_{<n}) \nu(x_{<n}) \,\ln \frac{\nu(x_{n} \mid x_{<n})\,\nu(x_{<n})}{\rho(x_{n} \mid x_{<n})\,\rho(x_{<n})}\\ ~&=~ \sum_{x_{1:n}}\nu(x_{n} \mid x_{<n}) \nu(x_{<n}) \left[\ln \frac{\nu(x_{n} \mid x_{<n})}{\rho(x_{n} \mid x_{<n})}~+~ \ln \frac{\nu(x_{<n})}{\rho(x_{<n})}\right]. \\ ~&=~ \underbrace{\sum_{x_{<n}} \nu(x_{<n}) \sum_{x_n} \nu(x_n \mid x_{<n}) \ln \frac{\nu(x_{n} \mid x_{<n})}{\rho(x_{n} \mid x_{<n})} }_{d_n(\nu \parallel \rho)}\\&\qquad ~+~ \sum_{x_{1:n}}\nu(x_{n} \mid x_{<n}) \nu(x_{<n}) \ln \frac{\nu(x_{<n})}{\rho(x_{<n})}\\ ~&=~ d_{n}(\nu \parallel \rho) ~+~ \underbrace{\sum_{x_{<n}} \nu(x_{<n}) \ln \frac{\nu(x_{<n})}{\rho(x_{<n})}}_{D_{n-1}(\nu \parallel \rho)}\cancel{\sum_{x_n} \nu(x_n \mid x_{<n})}\\ ~&=~ d_{n}(\nu \parallel \rho) + D_{n-1}(\nu \parallel \rho) ~=~ d_{n}(\nu \parallel \rho) + \sum_{t=1}^{n-1}d_{t}(\nu \parallel \rho) = \sum_{t=1}^{n}d_{t}(\nu \parallel \rho)\end{aligned}
$$

</callout>

#### Text
content::
\## Exercise 3.1 (Mixture dominance)

<callout title="Exercise" tone="amber">
**Exercise 3.1 (Mixture dominance) [05].** Show that for every $$\nu \in {\mathcal{M}}$$ and every $$x \in \mathbb{B}^{*}$$,

$$
\xi(x) ~\geq~ w_{\nu} \cdot \nu(x).
$$
</callout>

<callout title="Solution" tone="neutral" collapse="closed">

By Definition 1.2, $$\xi(x) = \sum_{\nu' \in {\mathcal{M}}}w_{\nu'}\,\nu'(x)$$. Every term in this sum is non-negative, so dropping all terms except the one with $$\nu' = \nu$$ can only decrease the sum:

$$
\xi(x) ~=~ \sum_{\nu' \in {\mathcal{M}}}w_{\nu'}\, \nu'(x) ~\geq~ w_{\nu}\, \nu(x).
$$

</callout>

#### Text
content::
\## Theorem 4.1 (Pinsker's inequality)

<callout title="Theorem" tone="green">

**Theorem 4.1 (Pinsker's inequality).** Let $$P$$ and $$Q$$ be probability distributions over $$\mathbb{B}= \{\texttt{0}, \texttt{1}\}$$, i.e., $$p_{0}, p_{1}, q_{0}, q_{1} \geq 0$$ with $$p_{0} + p_{1} = 1$$ and $$q_{0} + q_{1} = 1$$. Write $$p_{x} = P(x)$$ and $$q_{x} = Q(x)$$. Then

$$
\sum_{x \in \mathbb{B}}\big( q_{x} - p_{x} \big)^{2} \;\leq\; \sum_{x \in \mathbb{B}}p_{x} \ln \frac{p_{x}}{q_{x}}. \tag{$\star$}
$$

</callout>

#### Text
content::
\## Definition 4.2 (Cumulative squared prediction error)

<callout title="Definition" tone="blue">

**Definition 4.2 (Cumulative expected and per-step squared prediction error).** For environments / predictors $$\nu, \rho$$ and horizon $$n \geq 1$$, the **cumulative expected squared error** and the **per-step squared error at step $$t$$** are

$$
\begin{aligned}S_{n}(\nu \parallel \rho)~&:=~ \sum_{t=1}^{n} s_{t}(\nu \parallel \rho) \\ s_{t}(\nu \parallel \rho) ~&:=~ \sum_{x_{<t} \in \mathbb{B}^{t-1}}\nu(x_{<t}) \sum_{x_t \in \mathbb{B}}\bigl(\nu(x_{t} \mid x_{<t}) - \rho(x_{t} \mid x_{<t})\bigr)^{2}\end{aligned}
$$

Write $$S_{\infty}(\nu \parallel \rho) := \lim_{n \to \infty}S_{n}(\nu \parallel \rho)$$ and $$S_{\infty}^{\mu} := S_{\infty}(\mu \parallel \xi)$$.

</callout>

#### Text
content::
\## Exercise 4.1 (Cumulative prediction bound)

<callout title="Exercise" tone="amber">
**Exercise 4.1 (Cumulative prediction bound) [15].** Show that

$$
S_{\infty}^{\mu}\leq - \ln w_{\mu}.
$$

<callout title="Hint" tone="neutral" collapse="closed">

You need Theorem 4.1, Exercise 2.1 and Exercise 3.1.

</callout>
</callout>

<callout title="Solution" tone="neutral" collapse="closed">

The proof is a three-step chain:

$$
S^{\mu}_{\infty} ~\stackrel{(1)}{\leq}~ D^{\mu}_{\infty} ~\stackrel{(2)}{\leq}~ \lim_{n \to \infty}\sum_{x_{1:n}}\mu(x_{1:n}) \,\ln \tfrac{1}{w_\mu}~\stackrel{(3)}{=}~ -\ln w_{\mu}.
$$

*Step (1): Pinsker, pointwise.* For each $$t$$ and $$x_{<t}$$, both $$\mu(\cdot \mid x_{<t})$$ and $$\xi(\cdot \mid x_{<t})$$ are probability distributions on $$\mathbb{B}$$ ($$\xi$$ by Exercise 1.2), so Theorem 4.1 gives

$$
\sum_{x_t}\bigl(\xi(x_{t} \mid x_{<t}) - \mu(x_{t} \mid x_{<t})\bigr)^{2} \leq \sum_{x_t}\mu(x_{t} \mid x_{<t}) \,\ln \tfrac{\mu(x_t \mid x_{<t})}{\xi(x_t \mid x_{<t})}.
$$

Multiplying by $$\mu(x_{<t}) \geq 0$$ and summing over $$x_{<t}$$ gives $$s_{t}(\mu \parallel \xi) \leq d_{t}(\mu \parallel \xi)$$, so $$S_{t}(\mu \parallel \xi) \leq \sum_{i=1}^{t} d_{i}(\mu \parallel \xi) = D_{t}(\mu \parallel \xi)$$ (Exercise 2.1), from which we take $$t \to \infty$$.

*Step (2): Mixture dominance.* By Exercise 3.1, $$\xi(x_{1:n}) \geq w_{\mu}\, \mu(x_{1:n})$$, so $$\mu(x_{1:n}) / \xi(x_{1:n}) \leq 1/w_{\mu}$$, hence $$\ln(\mu/\xi) \leq \ln(1/w_{\mu})$$ pointwise. Substituting into the definition $$D_{n}(\mu \parallel \xi) = \sum_{x_{1:n}}\mu(x_{1:n}) \ln(\mu/\xi)$$ gives the bound.

*Step (3): Total mass.* Pull the constant out and use $$\sum_{x_{1:n}}\mu(x_{1:n}) = 1$$ ($$\mu$$ is an environment).

</callout>
