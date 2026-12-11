---
id: '2f94495f-2e14-42f3-8510-6b3102d53661'
title: "Solomonoff exercises"
duration_minutes: 45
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
*On your own, 45 minutes.*

Post your questions in **#online-questions** on Iliad's Discord, in the post **Solomonoff induction and AIXI**.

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
