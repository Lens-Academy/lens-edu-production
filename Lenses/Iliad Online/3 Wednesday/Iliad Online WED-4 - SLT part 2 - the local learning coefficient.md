---
id: 'a9d2d9d3-608d-42a2-89f2-4a17a6341f0d'
title: "Local learning coefficient"
duration_minutes: 45
upstream_key: "iliad-online#WED-4"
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
*Europe and India 11:45-12:30 CET / 16:15-17:00 IST · Americas 10:45-11:30 PT / 13:45-14:30 ET · in your breakout room, 45 minutes*

Work with your group in your breakout room on the Zoom call. Do the steps in order. Solutions are under each exercise: try for a few minutes before you open one. Office hours are open.

Post your questions about **Singular learning theory** in [its thread in #online-intensive](https://discord.com/channels/1376305163777605774/1582119959830597677) on Iliad's Discord.

#### Text
content::
\## 3.1 The local learning coefficient via volume scaling asymptotics

The key idea is to measure the *volume* of near-optimal parameters. Consider a local minimum $$w^{*} \in {\mathcal{W}}$$ of the population loss $$L$$, and suppose we have a sufficiently small closed ball $$B(w^{*})$$ centred on $$w^{*}$$ such that $$L(w) \geq L(w^{*})$$ for all $$w \in B(w^{*})$$. Given a tolerance $$\epsilon > 0$$, define the **sublevel set**

$$
B(w^{*}, \epsilon) = \{ w \in B(w^{*}) \mid L(w) - L(w^{*}) < \epsilon \}, \tag{34}
$$

consisting of all parameters in the ball whose loss is within $$\epsilon$$ of the minimum. The volume of this set is

$$
V(\epsilon) := \mathrm{Vol}(B(w^{*}, \epsilon)) = \int_{B(w^*, \epsilon)}dw.  \tag{35}
$$

We will look at how this volume scales as $$\epsilon \to 0$$. It will be instructive for us to first calculate this scaling in the non-degenerate case.

The key takeaway from this exercise is that the dimension of the model controls the leading order asymptotics of the volume scaling. We can investigate this further by calculating the volume scaling in an example where the Hessian is not positive definite.

In this example, the degenerate directions do not contribute to the leading exponent of $$V(\epsilon)$$. We see that the exponent $$\frac{d}{2}$$ from Exercise 3.1 is replaced with $$\frac{d'}{2}$$ where $$d'$$ is the codimension of $${\mathcal{W}}_{0}$$ i.e. the *effective dimension* of $$L$$ which ignores the degenerate directions. This suggests that we can capture information about the degree of degeneracy of a loss function by looking at how the volume $$V(\epsilon)$$ scales as $$\epsilon \to 0$$. (Watanabe 2009) proves a general form for this kind of volume scaling which has been adapted by (Lau et al. 2025) into the following definition.

Note that from equation (36) we already have that the LLC and local multiplicity in the regular case are $$\lambda = \frac{d}{2}$$, $$\mu=1$$.

When $$\mu(w^{*}) = 1$$, the formula simplifies to $$V(\epsilon) = c\epsilon^{\lambda(w^*)}+ o(\epsilon^{\lambda(w^*)})$$ which allows us to interpret $$\lambda(w^{*})$$ as the *volume scaling exponent*: increasing the error tolerance by a factor of $$a$$ increases the volume of near-optimal parameters by a factor of $$a^{\lambda(w^*)}$$.

We have now shown that the LLC satisfies $$\lambda(w^{*}) \leq d/2$$, with equality precisely in the regular (non-degenerate) case. It is also possible (although quite fiddly) to prove that $$\frac{r}{2}\leq \lambda(w^{*})$$ where $$r= {\mathrm{rank}} \nabla^{2}L(w^{*})$$ and as we will see in the next exercise, the LLC captures more information about the geometry than just the Hessian rank.

More from this section, on iliad-intensive.org: [Definition 3.1](https://iliad-intensive.org/learning/singular-learning-theory/#def-llc), [Exercise 3.3](https://iliad-intensive.org/learning/singular-learning-theory/#ex-solving-for-lambda), [Exercise 3.5](https://iliad-intensive.org/learning/singular-learning-theory/#ex-lambda-upper-bound), [Exercise 3.6](https://iliad-intensive.org/learning/singular-learning-theory/#ex-llc-hessian-rank), [Exercise 3.7](https://iliad-intensive.org/learning/singular-learning-theory/#ex-cubic-parameterisation).

#### Text
content::
\## Exercise 3.1 (Volume scaling in the regular case)

<callout title="Exercise" tone="amber">

**Exercise 3.1 (Volume scaling in the regular case).** Let $$w^{*} \in {\mathcal{W}}$$ be a local minimum of $$L$$, and suppose that the Hessian $$\nabla^{2} L(w^{*})$$ is positive definite. Show that

$$
V(\epsilon) = c \, \epsilon^{d/2}+ o(\epsilon^{d/2}) \quad \text{as }\epsilon \to 0, \tag{36}
$$

for some constant $$c>0$$ where $$d = \dim({\mathcal{W}})$$. You may assume that, as $$\epsilon \to 0$$, the volume of $$B(w^{*},\epsilon)$$ agrees to leading order with the volume of the quadratic approximation obtained by replacing $$L$$ with its second-order Taylor expansion at $$w^{*}$$.

<callout title="Hint" tone="neutral" collapse="closed">

The volume of the ellipsoid $$\{\boldsymbol{x}\in {\mathbb{R}}^{d} \mid \boldsymbol{x}^{\top} A \boldsymbol{x}< 1\}$$ is proportional to $$(\det A)^{-1/2}$$.

</callout>

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

Because $$w^{*}$$ is a local minimum, the gradient $$\nabla L(w^{*})$$ is zero. By Taylor's theorem, we can write the loss function near $$w^{*}$$ exactly as:

$$
L(w) - L(w^{*}) = \frac{1}{2}(w - w^{*})^{\top} H (w - w^{*}) + o(\|w - w^{*}\|^{2})
$$

where $$H = \nabla^{2} L(w^{*})$$ is the strictly positive definite Hessian matrix.

The sublevel set is defined by the condition $$L(w) - L(w^{*}) < \epsilon$$. As $$\epsilon \to 0$$, the neighborhood of parameters that satisfy this condition shrinks toward $$w^{*}$$. In this limit, the higher-order error term $$o(\|w - w^{*}\|^{2})$$ becomes negligible, and the boundary of the sublevel set is governed entirely by the quadratic form:

$$
\frac{1}{2}(w - w^{*})^{\top} H (w - w^{*}) < \epsilon.
$$

We can rewrite this inequality into the standard form of an ellipsoid, $$x^{\top} A x < 1$$, by dividing both sides by $$\epsilon$$:

$$
(w - w^{*})^{\top} \left( \frac{1}{2\epsilon}H \right) (w - w^{*}) < 1.
$$

Using the hint, the volume of a $$d$$-dimensional ellipsoid defined by a matrix $$A$$ is proportional to $$(\det A)^{-1/2}$$. Here, our matrix is $$A = \frac{1}{2\epsilon}H$$.

Therefore,

$$
\det\left( \frac{1}{2\epsilon}H \right)^{-1/2}= \left( \left(\frac{1}{2\epsilon}\right)^{d} \det H \right)^{-1/2}= \epsilon^{d/2}\underbrace{\left( \frac{\det H}{2^{d}} \right)^{-1/2}}_{:=c}
$$

Because the true loss function deviates from this pure quadratic form only by an error of $$o(\|w - w^{*}\|^{2})$$, the volume of the true sublevel set deviates from the ellipsoid's volume only by a correspondingly higher-order error term. Thus, we conclude:

$$
V(\epsilon) = c \epsilon^{d/2}+ o(\epsilon^{d/2}) \quad \text{as }\epsilon \to 0.
$$

</callout>

#### Text
content::
\## Exercise 3.2 (Quadratic Valley Volume Scaling)

<callout title="Exercise" tone="amber">

**Exercise 3.2 (Quadratic Valley Volume Scaling).** Let $${\mathcal{W}} = [-R,R]^{d}$$ for some (large) $$R\in{\mathbb{R}}$$ and let $$L(x_{1},\dots,x_{d}) = \sum\limits_{i=1}^{d'}x_{i}^{2}$$.

**(a)** Sketch the loss landscape when $$d=2, \,d'=1$$.

**(b)** $$L$$ achieves its minimum value $$0$$ at multiple points in $${\mathcal{W}}$$. What is the dimension of the space $${\mathcal{W}}_{0} := \{w\in{\mathcal{W}} \, | \,L(w)=0\}$$?

**(c)** Calculate the Hessian of $$L$$.

**(d)** Prove that $$V(\epsilon) \propto \epsilon^{d'/2}$$

<callout title="Hint" tone="neutral" collapse="closed">

Use the volume of the ellipsoid from Exercise 3.1.

</callout>

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

**(a)** The loss is $$L(x_{1}, x_{2}) = x_{1}^{2}$$, which is a parabolic trough: a parabola in the $$x_{1}$$ direction and constant along $$x_{2}$$. The zero set is the line $$x_{1} = 0$$.

**(b)** $${\mathcal{W}}_{0} = \{0\}^{d'}\times [-R,R]^{d-d'}$$, which is a $$(d - d')$$-dimensional affine subspace of $${\mathcal{W}}$$. Hence $$\dim({\mathcal{W}}_{0}) = d - d'$$.

**(c)** Since $$L(w) = \sum_{i=1}^{d'}x_{i}^{2}$$, the partial derivatives are

$$
\frac{\partial L}{\partial x_{i}}= \begin{cases}2x_{i}&i \leq d', \\ 0&i > d',\end{cases} \qquad \frac{\partial^{2} L}{\partial x_{i} \partial x_{j}}= \begin{cases}2 & i = j \leq d', \\ 0 & \text{otherwise}.\end{cases}
$$

So the Hessian is the block diagonal matrix:

$$
\nabla^{2} L = \begin{pmatrix}2I_{d'}&0 \\ 0&0_{d-d'}\end{pmatrix},
$$

which has rank $$d'$$. In particular it is positive semi-definite but not positive definite whenever $$d' < d$$.

**(d)** The minimum of $$L$$ is $$0$$, achieved on $${\mathcal{W}}_{0}$$. For any $$w^{*} \in {\mathcal{W}}_{0}$$ and $$\epsilon > 0$$, the sublevel set is

$$
\begin{aligned}B(w^{*}, \epsilon)&= \left\{ (x_{1},\dots,x_{d}) \in [-R,R]^{d} \;\middle|\; \sum_{i=1}^{d'}x_{i}^{2} < \epsilon \right\} \\&= \left\{x \in {\mathbb{R}}^{d'}: \sum_{i=1}^{d'}x_{i}^{2} < \epsilon \right\} \times [-R,R]^{d-d'}\end{aligned}
$$

for $$R$$ sufficiently large (specifically $$\sqrt{\epsilon}< R$$). The condition $$\sum_{i=1}^{d'}x_{i}^{2} < \epsilon$$ can be rewritten as $$\mathbf{x}^{\top} A \mathbf{x}< 1$$ where $$A = \epsilon^{-1}I_{d'}$$. By the ellipsoid volume formula from Exercise 3.1, the volume of this region is proportional to $$(\det A)^{-1/2}= (\epsilon^{-d'})^{-1/2}= \epsilon^{d'/2}$$. Multiplying by the volume $$(2R)^{d-d'}$$ of the remaining coordinates gives $$V(\epsilon) \propto \epsilon^{d'/2}$$.

</callout>

#### Text
content::
\## Exercise 3.4 (Calculating the LLC)

<callout title="Exercise" tone="amber">

**Exercise 3.4 (Calculating the LLC).** Calculate the LLC and the rank of the Hessian at the global minimum in the following cases:

**(a)** $$L(x)=x^{2}$$

**(b)** $$L(x) = x^{2m}$$

**(c)** $$L(x,y) = x^{4} + y^{4}$$

**(d)** $$L(x,y) = x^{2}+y^{4}$$

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

**(a)** $$V(\epsilon) = \operatorname{Vol}(\{x : x^{2} < \epsilon\}) = 2\sqrt{\epsilon}$$, so $$V(\epsilon) \propto \epsilon^{1/2}$$ and $$\lambda = 1/2$$. The Hessian is $$L''(0) = 2$$, which has rank $$1$$ (full rank).

**(b)** $$V(\epsilon) = \operatorname{Vol}(\{x : x^{2m}< \epsilon\}) = 2\epsilon^{1/2m}$$, so $$\lambda = 1/2m$$. For $$m \geq 2$$, the first $$2m - 1$$ derivatives vanish at $$x = 0$$, so the Hessian is $$L''(0) = 0$$, which has rank $$0$$. Since $$\lambda = 1/2m < 1/2 = d/2$$, the singularity makes the model effectively simpler than its parameter count suggests.

**(c)** The sublevel set is $$\{(x,y) : x^{4} + y^{4} < \epsilon\}$$. Substituting $$x = \epsilon^{1/4}s$$, $$y = \epsilon^{1/4}t$$:

$$
V(\epsilon) = \epsilon^{1/2}\int\!\!\int_{\{s^4 + t^4 < 1\}}ds\, dt = c\,\epsilon^{1/2},
$$

so $$\lambda = 1/2$$. The Hessian at the origin is $$\nabla^{2}L(0,0) = \operatorname{diag}(12x^{2}, 12y^{2})\big|_{(0,0)}= 0$$, which has rank $$0$$.

**(d)** The sublevel set is $$\{(x,y) : x^{2} + y^{4} < \epsilon\}$$. For each fixed $$y$$ with $$|y| < \epsilon^{1/4}$$, $$x$$ ranges over $$|x| < \sqrt{\epsilon - y^{4}}$$. Substituting $$y = \epsilon^{1/4}t$$:

$$
\begin{aligned}V(\epsilon)&= \int_{-\epsilon^{1/4}}^{\epsilon^{1/4}}2\sqrt{\epsilon - y^{4}}\, dy = 2\epsilon^{1/4}\int_{-1}^{1}\sqrt{\epsilon - \epsilon t^{4}}\, dt \\&= 2\epsilon^{3/4}\int_{-1}^{1}\sqrt{1 - t^{4}}\, dt = c\,\epsilon^{3/4},\end{aligned}
$$

so $$\lambda = 3/4$$. The Hessian is $$\nabla^{2}L(0,0) = \operatorname{diag}(2, 12y^{2})\big|_{(0,0)}= \operatorname{diag}(2, 0)$$, which has rank $$1$$.

</callout>
