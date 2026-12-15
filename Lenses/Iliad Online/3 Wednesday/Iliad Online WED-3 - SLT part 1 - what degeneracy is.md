---
id: '2f71f5b1-7ae5-4ea8-90ac-8c666e0c70bc'
title: "Degeneracy"
duration_minutes: 45
upstream_key: "iliad-online#WED-3"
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
*Europe and India 11:00-11:45 CET / 15:30-16:15 IST · Americas 10:00-10:45 PT / 13:00-13:45 ET · in your breakout room, 45 minutes*

Work with your group in your breakout room on the Zoom call. Do the steps in order. Solutions are under each exercise: try for a few minutes before you open one.

Post your questions about **Singular learning theory** in [its thread in #online-intensive](https://discord.com/channels/1376305163777605774/1582119959830597677) on Iliad's Discord.

#### Text
content::
\## 2.1 A definition of degeneracy

Consider a neural network architecture with parameter space $${\mathcal{W}} \subseteq {\mathbb{R}}^{d}$$ and parameter–function map $$\Phi : {\mathcal{W}} \to {\mathcal{F}}$$ ($$w \mapsto f_{w}$$). Say the parameter–function map is **degenerate at $$w\in{\mathcal{W}}$$** if there is a non-zero vector $$v \in {\mathbb{R}}^{d}$$ such that the directional derivative of the parameter–function map in the direction $$v$$ is zero:

$$
D_{v} \Phi(w) = 0. \tag{19}
$$

The directional derivative $$D_{v} \Phi(w)$$ for non-zero $$v \in {\mathbb{R}}^{d}$$ may be defined variously as

$$
D_{v} \Phi(w) = \frac{v}{\|v\|}\cdot \nabla \Phi(w) = \sum_{i=1}^{d} \frac{v_{i}}{\|v\|}\frac{\partial \Phi}{\partial w_{i}}(w) = \lim_{\epsilon \to 0}\frac{\Phi(w + \epsilon v) - \Phi(w)}{\epsilon\|v\|}. \tag{20}
$$

We conventionally define $$D_{0} \Phi(w) = 0$$. Note that $$w$$ is fixed, but the directional derivative is still a function (of the same type as $$\Phi(w)$$; $$D_{v} \Phi(w) : {\mathcal{X}} \to {\mathcal{Y}}$$), since it represents an infinitesimal change in $$\Phi(w)$$ in response to a change in $$w$$ in the direction $$v$$. In (19) we mean that this function is identically zero for all inputs $$x \in {\mathcal{X}}$$ for the given $$w \in {\mathcal{W}}$$.

Intuitively, the parameter–function map is degenerate at $$w \in {\mathcal{W}}$$ if there is a direction in which we can infinitesimally perturb $$w$$ without changing the function $$f_{w}$$.

This definition of degeneracy applies to a single point in parameter space. As we shall soon see, it may be the case that the parameter–function map is degenerate at some points but not at others. We can clarify the situation with new terminology.

- We say that a parameter–function map is **somewhere degenerate** if it is degenerate at *any* point in parameter space.
- We say that a parameter–function map is **everywhere degenerate** if it is degenerate at *all* points in parameter space.

By convention, if we say that the parameter–function map is simply **degenerate** (without specifying somewhere, everywhere, or at a particular point), we mean that it is *somewhere degenerate*.

The following exercises explore this definition in some toy parametrisations of a simple function class (constants), displaying in the simplest possible setting some basic forms of degeneracy that will arise repeatedly throughout the tutorial.

More from this section, on iliad-intensive.org: [Exercise 2.3](https://iliad-intensive.org/learning/singular-learning-theory/#ex-product-degeneracy), [Exercise 2.4](https://iliad-intensive.org/learning/singular-learning-theory/#ex-sum-degeneracy).

#### Text
content::
\## Exercise 2.1 (Parametrising the space of constants)

<callout title="Exercise" tone="amber">

**Exercise 2.1 (Parametrising the space of constants).** Let $${\mathcal{X}} = \{\ast\}$$ and $${\mathcal{Y}} = {\mathbb{R}}$$, so that we have a hypothesis class of constants. Consider the scalar parameter space $${\mathcal{W}} = {\mathbb{R}}$$ and the parameter–function map that maps $$w$$ to $$f_{w} = w$$ (the output is just the parameter itself).

**(a)** What is the directional derivative of the parameter–function map in direction $$v = 1$$?
<callout title="Hint" tone="neutral" collapse="closed">

What kind of derivative does this reduce to?

</callout>

**(b)** At which points in the parameter space is this parameter–function map degenerate, if any?

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

**(a)** Since $${\mathcal{W}} = {\mathbb{R}}$$ is one-dimensional, the directional derivative in direction $$v = 1$$ reduces to the ordinary derivative:

$$
\frac{\partial \Phi}{\partial w}= \frac{d}{dw}w = 1.
$$

**(b)** The directional derivative is $$1 \neq 0$$ for all $$w \in {\mathcal{W}}$$. Therefore, the parameter–function map is *not degenerate* at any point.

</callout>

#### Text
content::
\## Exercise 2.2 (Degeneracy from raising a parameter to a power)

<callout title="Exercise" tone="amber">

**Exercise 2.2 (Degeneracy from raising a parameter to a power).** Again, consider a hypothesis class of constants and the scalar parameter space $${\mathcal{W}} = {\mathbb{R}}$$. This time, define a parameter–function map that maps $$w$$ to $$f_{w} = w^{3}$$.

**(a)** Show that this architecture indexes exactly the same hypothesis class as the architecture described in Exercise 2.1.

**(b)** What is the directional derivative of the parameter–function map in direction $$v = 1$$?
<callout title="Hint" tone="neutral" collapse="closed">

What kind of derivative does this reduce to?

</callout>

**(c)** At which points in the parameter space is the parameter–function map degenerate, if any?

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

**(a)** The hypothesis class of Exercise 2.1 is $${\mathcal{F}} = \{f_{w} = w : w \in {\mathbb{R}}\} = {\mathbb{R}}$$. The hypothesis class here is $${\mathcal{F}} = \{f_{w} = w^{3} : w \in {\mathbb{R}}\}$$. Since $$w \mapsto w^{3}$$ is a bijection on $${\mathbb{R}}$$, as $$w$$ ranges over $${\mathbb{R}}$$, $$w^{3}$$ takes every real value exactly once. So $${\mathcal{F}} = {\mathbb{R}}$$ in both cases.

**(b)** The directional derivative in direction $$v = 1$$ is the ordinary derivative:

$$
\frac{\partial \Phi}{\partial w}= \frac{d}{dw}w^{3} = 3w^{2}.
$$

**(c)** The directional derivative $$3w^{2} = 0$$ if and only if $$w = 0$$. So the parameter–function map is degenerate at $$w = 0$$ only. It is somewhere degenerate but not everywhere degenerate.

</callout>

#### Text
content::
\## Exercise 2.10 (Redundant units in an MLP)

<callout title="Exercise" tone="amber">

**Exercise 2.10 (Redundant units in an MLP).** Consider a single-hidden-layer MLP with scalar inputs and outputs, $$h$$ hidden units with activation function $$\sigma : {\mathbb{R}} \to {\mathbb{R}}$$, and an output bias. The parameter space is $${\mathcal{W}} = {\mathbb{R}}^{3h+1}$$ with parameters $$w = (a_{1}, b_{1}, c_{1}, \ldots, a_{h}, b_{h}, c_{h}, d)$$, and the parameter–function map is

$$
f_{w}(x) = d + \sum_{i=1}^{h}a_{i} \, \sigma(b_{i} x + c_{i}).
$$

Here, for each hidden unit $$i$$, $$a_{i}$$ is the outgoing weight, $$b_{i}$$ is the incoming weight, and $$c_{i}$$ is the bias. The output bias is $$d$$.

**(a)** Suppose $$a_{i} = 0$$ (unit $$i$$ has zero outgoing weight). Show that the directions $$\delta b_{i}$$ and $$\delta c_{i}$$ are degenerate at $$w$$.

**(b)** Suppose $$b_{i} = 0$$ (unit $$i$$ has zero incoming weight). Show that the direction $$(\delta a_{i}, \delta d) = (1, -\sigma(c_{i}))$$ (with all other components zero) is degenerate at $$w$$.

**(c)** Suppose $$h \geq 2$$ and $$(b_{i}, c_{i}) = (b_{j}, c_{j})$$ for some $$i \neq j$$ (units $$i$$ and $$j$$ have the same incoming weights and biases). Show that the direction $$(\delta a_{i}, \delta a_{j}) = (1, -1)$$ (with all other components zero) is degenerate at $$w$$.

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

**(a)** At $$a_{i} = 0$$, the parameter–function map reduces to

$$
f_{w}(x) = d + 0 \cdot \sigma(b_{i} x + c_{i}) + \sum_{j \neq i}a_{j}\,\sigma(b_{j} x + c_{j}) = d + \sum_{j \neq i}a_{j}\,\sigma(b_{j} x + c_{j}).
$$

This expression does not involve $$b_{i}$$ or $$c_{i}$$ at all. Therefore $$\Phi$$ is constant in the $$b_{i}$$ and $$c_{i}$$ directions at this point, so $$D_{\delta b_i}\Phi(w) = 0$$ and $$D_{\delta c_i}\Phi(w) = 0$$. Both are degenerate directions.

Note that this argument is purely algebraic, following from the multiplicative structure $$a_{i} \cdot \sigma(\ldots)$$, and requires no conditions on $$\sigma$$ (not even continuity or differentiability).

**(b)** At $$b_{i} = 0$$, unit $$i$$ computes the constant $$\sigma(0 \cdot x + c_{i}) = \sigma(c_{i})$$ for all $$x$$, so

$$
f_{w}(x) = d + a_{i}\,\sigma(c_{i}) + \sum_{j \neq i}a_{j}\,\sigma(b_{j} x + c_{j}).
$$

In the direction $$(\delta a_{i}, \delta d) = (1, -\sigma(c_{i}))$$, we compute

$$
\begin{aligned}f_{w + \epsilon\,v}(x)&= (d - \epsilon\,\sigma(c_{i})) + (a_{i} + \epsilon)\,\sigma(c_{i}) + \sum_{j \neq i}a_{j}\,\sigma(b_{j} x + c_{j}) \\&= d + a_{i}\,\sigma(c_{i}) + \epsilon\bigl(\sigma(c_{i}) - \sigma(c_{i})\bigr) + \sum_{j \neq i}a_{j}\,\sigma(b_{j} x + c_{j}) = f_{w}(x).\end{aligned}
$$

So $$D_{(\delta a_i, \delta d)}\Phi(w) = 0$$ and this direction is degenerate. Intuitively, increasing $$a_{i}$$ scales up the constant contribution $$a_{i}\,\sigma(c_{i})$$ to the output, and decreasing $$d$$ by the same amount compensates exactly.

**(c)** When $$(b_{i}, c_{i}) = (b_{j}, c_{j})$$, units $$i$$ and $$j$$ compute the same activation, so their combined contribution to $$f_{w}$$ is

$$
a_{i}\,\sigma(b_{i} x + c_{i}) + a_{j}\,\sigma(b_{j} x + c_{j}) = (a_{i} + a_{j})\,\sigma(b_{i} x + c_{i}).
$$

In the direction $$(\delta a_{i}, \delta a_{j}) = (1, -1)$$, this combined contribution changes by $$\sigma(b_{i} x + c_{i}) - \sigma(b_{j} x + c_{j}) = 0$$. All other terms in $$f_{w}$$ are unchanged, so $$D_{(1,-1)}\Phi(w) = 0$$. Again, no conditions on $$\sigma$$ are needed.

</callout>

#### Text
content::
\## 2.5 Degeneracy and the loss landscape

In the preceding sections, we studied degeneracy as a property of parameter–function maps and parameter–distribution maps. We now consider the implications of degeneracy in these maps for the *loss landscape* in which deep learning algorithms operate.

Recall the definitions of loss functions from Section 1. In what follows, we assume that the per-example loss $$L_{x,y}(w)$$ depends on $$w$$ only through $$\Phi(w)$$, and work with the population loss $$L(w) = {\mathbb{E}}_{(x,y) \sim q}[L_{x,y}(w)]$$. For statistical models, we use the expected negative log-likelihood $$L(w) = {\mathbb{E}}_{(x,y) \sim q}[-\log p(y \mid x, w)]$$ as our loss function. In either case, we assume that $$L$$ is twice-differentiable with respect to $$w$$.

Let us begin with some basic observations about the relationship between degeneracy in parameter–function maps and directional derivatives in the loss landscape.

We see that parameter–function map degeneracy implies flat loss directions, but a vanishing directional derivative of the loss landscape is commonplace. To find a satisfying definition of degeneracy in a loss landscape, we must look at second-order information.

Define the **Hessian matrix** $$H(w) \in {\mathbb{R}}^{d \times d}$$ of the loss at $$w$$ by

$$
H(w)_{jk}= \frac{\partial^{2} L}{\partial w_{j} \partial w_{k}}(w).  \tag{29}
$$

The Hessian at $$w$$ is sometimes denoted $$\nabla^{2} L(w)$$. The Hessian captures the local curvature of the loss landscape via the quadratic approximation

$$
L(w + \delta) \approx L(w) + \nabla L(w)^{\top} \delta + \tfrac{1}{2}\,\delta^{\top} H(w)\, \delta.  \tag{30}
$$

At a critical point ($$\nabla L(w) = 0$$), the Hessian determines whether the loss curves upward, downward, or remains flat in each direction.

In particular, at a local minimum, $$H(w)$$ is positive semidefinite. We can therefore classify local minima as follows:

- A local minimum $$w$$ is **regular** (or **non-degenerate**, or **Morse**) if $$H(w)$$ is positive definite.
- A local minimum $$w$$ is **degenerate** (or **non-Morse**) if $$H(w)$$ is singular (has a zero eigenvalue).

Note that the Hessian degeneracy in Exercises 2.14(c) and 2.14(d) arises for qualitatively different reasons. In Exercise 2.14(d), the loss is constant along the $$a$$-direction to all orders—a genuinely flat direction. In Exercise 2.14(c), the loss does increase along the $$a$$-direction, just more slowly than quadratically (as $$a^{4}$$, $$a^{6}$$, etc., depending on $$k$$). Moreover, different values of $$k$$ give different rates of increase. The Hessian cannot distinguish any of these cases: flat, quartic, and so on all appear the same from the perspective of the Hessian rank. We will later see approaches that can distinguish these degrees of degeneracy.

So much for defining loss landscape degeneracy. What is the relationship between this kind of degeneracy and degeneracy of the parameter–function/distribution map?

The relationship is subtle, and generally depends on the choice of loss function. One natural setting in which to study this relationship is the *realisable statistical model:* given a parameter–distribution map and a parameter $$w_{0}$$, if we consider $$p_{w_0}$$ as the true data-generating distribution, the population negative log-likelihood loss will have a global minimum at $$w_{0}$$. The following exercise shows that in this setting, under mild regularity assumptions on the statistical model, degeneracy in the parameter–distribution map at $$w_{0}$$ implies that the global minimum $$w_{0}$$ is a degenerate global minimum of the loss landscape.

Exercise 2.15 shows that for the population negative log-likelihood at the true parameter, degeneracy of the parameter–distribution map implies a degenerate loss landscape. The converse does not hold in general, nor does the forward direction hold at arbitrary points in parameter space. The following exercise explores these subtleties through examples.

More from this section, on iliad-intensive.org: [Exercise 2.13](https://iliad-intensive.org/learning/singular-learning-theory/#ex-loss-basic), [Exercise 2.15](https://iliad-intensive.org/learning/singular-learning-theory/#ex-fim-hessian), [Exercise 2.16](https://iliad-intensive.org/learning/singular-learning-theory/#ex-loss-degeneracy-examples).

#### Text
content::
\## Exercise 2.14 (Some examples of loss landscape degeneracy)

<callout title="Exercise" tone="amber">

**Exercise 2.14 (Some examples of loss landscape degeneracy).** Consider the parameter space $${\mathcal{W}} = {\mathbb{R}}^{2}$$ with the identity parameter–function map $$\Phi = \mathrm{id}$$, so that we identify parameters with the functions they implement (cf., Exercise 2.1). Consider the family of loss functions $$L_{k,l}(a,b) = a^{2k}+ b^{2l}$$ for non-negative integers $$k$$ and $$l$$.

**(a)** Show that the origin is a global minimum of $$L_{k,l}$$ for all non-negative $$k$$ and $$l$$. For which $$k$$ and $$l$$ is it the unique global minimum?

**(b)** Show that if $$k = l = 1$$, then the origin is a non-degenerate (regular) minimum.
<callout title="Hint" tone="neutral" collapse="closed">

Compute the Hessian.

</callout>

**(c)** Show that if $$k > 1$$ and $$l \geq 1$$, then the origin is a degenerate minimum.

**(d)** Show that if $$k = 0$$ and $$l \geq 1$$, then the origin is a degenerate minimum.

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

**(a)** Since $$a^{2k}\geq 0$$ and $$b^{2l}\geq 0$$ for all $$a, b \in {\mathbb{R}}$$ (using the convention $$0^{0} = 1$$), we have $$L_{k,l}(a,b) \geq 0$$ for $$k, l \geq 1$$, $$L_{k,l}(a,b) \geq 1$$ if $$k = 0$$ or $$l = 0$$, and $$L_{k,l}(a,b) = 2$$ if $$k = l = 0$$. At the origin, $$L_{k,l}(0,0) = 0^{2k}+ 0^{2l}$$, which equals $$0$$ if $$k \geq 1$$ and $$l \geq 1$$, equals $$1$$ if exactly one of $$k, l$$ is $$0$$, and equals $$2$$ if $$k = l = 0$$. In each case this matches the lower bound, so the origin is a global minimum.

The origin is the *unique* global minimum if and only if $$k \geq 1$$ and $$l \geq 1$$: then $$L_{k,l}(a,b) = 0$$ requires both $$a^{2k}= 0$$ and $$b^{2l}= 0$$, forcing $$a = b = 0$$. If $$k = 0$$, then $$L_{0,l}(a,0) = 1$$ for all $$a$$, so the entire $$a$$-axis achieves the minimum. Similarly if $$l = 0$$. If $$k = l = 0$$, then all parameters achieve the minimum.

**(b)** For $$k = l = 1$$: $$L_{1,1}(a,b) = a^{2} + b^{2}$$. The Hessian at the origin is

$$
H(0,0) = \begin{pmatrix}2 & 0 \\ 0 & 2\end{pmatrix},
$$

which is positive definite. The origin is a non-degenerate minimum.

**(c)** For $$k > 1$$ and $$l \geq 1$$: $$\frac{\partial^{2} L_{k,l}}{\partial a^{2}}= 2k(2k{-}1)\, a^{2k-2}$$. At the origin, $$a^{2k-2}= 0$$ since $$2k - 2 \geq 2$$, so this entry vanishes. The Hessian at the origin is therefore

$$
H(0,0) = \begin{pmatrix}0&0 \\ 0&2l(2l{-}1) \cdot 0^{2l-2}\end{pmatrix},
$$

which has a zero eigenvalue (from the first diagonal entry) regardless of the value of the second. The origin is a degenerate minimum.

**(d)** For $$k = 0$$ and $$l \geq 1$$: $$L_{0,l}(a,b) = 1 + b^{2l}$$. Since $$L_{0,l}$$ is independent of $$a$$, both $$\frac{\partial L}{\partial a}$$ and $$\frac{\partial^{2} L}{\partial a^{2}}$$ vanish identically. The Hessian at the origin has a zero first diagonal entry, so it is singular. The origin is a degenerate minimum.

</callout>
