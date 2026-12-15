---
id: '943da51b-c2ff-4b9f-a7cd-3c305368a858'
title: "Gradient flow and conserved quantities"
duration_minutes: 35
upstream_key: "iliad-online#WED-6"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/learning/training-dynamics/"
authors:
  - "Guillaume Corlouer (Stormglass)"
source_url: "https://iliad-intensive.org/learning/training-dynamics/"
---

#### Text
content::
*Europe and India 14:30-15:05 CET / 19:00-19:35 IST · Americas 13:30-14:05 PT / 16:30-17:05 ET · in your breakout room, 35 minutes*

Work with your group in your breakout room on the Zoom call. Do the steps in order. Solutions are under each exercise: try for a few minutes before you open one. Office hours are open.

Post your questions about **Training dynamics** in [its thread in #online-intensive](https://discord.com/channels/1376305163777605774/1582119965816000626) on Iliad's Discord.

#### Text
content::
\## Exercise 4.1 (Gradient-flow equations)

<callout title="Exercise" tone="amber">
**Exercise 4.1 (Gradient-flow equations).** For a two-layer DLN ($$L=2$$), the loss is given by $$\mathcal{L}= \frac{1}{2}\|M - W_{2} W_{1}\|_{F}^{2}$$. Assume that each weight matrix $$W_{i}$$ is diagonal. Derive the gradient flow equations for each layer. In particular, show that:

$$
\dot{W}_{1} = W_{2}^{\top}(M - W_{2} W_{1}), \qquad \dot{W}_{2} = (M - W_{2} W_{1}) W_{1}^{\top}
$$

*Note*: these equations also hold for general (non-diagonal) $$W_{1}$$ and $$W_{2}$$.
</callout>

<callout title="Solution" tone="neutral" collapse="closed">

We have $$\mathcal{L}= \frac{1}{2}\|M - W_{2} W_{1}\|_{F}^{2} = \frac{1}{2}\text{Tr}\left[(M - W_{2} W_{1})^{\top}(M - W_{2} W_{1})\right]$$.

**General matrix derivation.** Expand:

$$
\mathcal{L}= \frac{1}{2}\text{Tr}(M^{\top} M) - \text{Tr}(M^{\top} W_{2} W_{1}) + \frac{1}{2}\text{Tr}(W_{1}^{\top} W_{2}^{\top} W_{2} W_{1})
$$

Differentiating with respect to $$W_{1}$$, using $$\frac{\partial}{\partial A}\text{Tr}(B^{\top} A) = B$$ and $$\frac{\partial}{\partial A}\text{Tr}(A^{\top} C A) = (C + C^{\top})A$$:

$$
\nabla_{W_1}\mathcal{L}= -W_{2}^{\top} M + W_{2}^{\top} W_{2} W_{1} = -W_{2}^{\top}(M - W_{2} W_{1})
$$

So $$\dot{W}_{1} = -\nabla_{W_1}\mathcal{L}= W_{2}^{\top}(M - W_{2} W_{1})$$.

Similarly, $$\nabla_{W_2}\mathcal{L}= -(M - W_{2} W_{1})W_{1}^{\top}$$, giving $$\dot{W}_{2} = (M - W_{2} W_{1})W_{1}^{\top}$$.

**Diagonal shortcut.** For diagonal matrices $$W_{1} = \text{diag}(a_{\alpha})$$, $$W_{2} = \text{diag}(b_{\alpha})$$, $$M = \text{diag}(s_{\alpha})$$: the loss decouples as $$\mathcal{L}= \frac{1}{2}\sum_{\alpha}(s_{\alpha} - b_{\alpha} a_{\alpha})^{2}$$. Then $$\dot{a}_{\alpha} = -\partial\mathcal{L}/\partial a_{\alpha} = b_{\alpha}(s_{\alpha} - b_{\alpha} a_{\alpha})$$ and $$\dot{b}_{\alpha} = a_{\alpha}(s_{\alpha} - b_{\alpha} a_{\alpha})$$, which is the diagonal version of the matrix equations above. $$\square$$

</callout>

#### Text
content::
\## Exercise 4.2 (Balancedness is conserved)

<callout title="Exercise" tone="amber">
**Exercise 4.2 (Balancedness is conserved).** Define the **balancedness matrix**:

$$
G := W_{2}^{\top} W_{2} - W_{1} W_{1}^{\top}
$$

Show that $$G$$ is conserved under the gradient flow, i.e. $$\dot{G}= 0$$. In other words, gradient flow is constrained to the balanced manifold

$$
\mathcal{M}_{\beta}:= \{\theta\in\Omega\mid W_{\ell+1}^{\top}W_{\ell+1}- W_{\ell}W_{\ell}^{\top}= \beta_{\ell},\; \ell=1,\ldots,L-1\}.
$$

*Hint*: Compute $$\dot{G}$$, substitute the gradient flow equations and verify that the terms cancel pairwise.
</callout>

<callout title="Solution" tone="neutral" collapse="closed">

Let $$E := M - W_{2} W_{1}$$ denote the residual. Compute:

$$
\dot{G}= \dot{W}_{2}^{\top} W_{2} + W_{2}^{\top} \dot{W}_{2} - \dot{W}_{1} W_{1}^{\top} - W_{1} \dot{W}_{1}^{\top}
$$

Substitute the gradient flow equations. Using $$\dot{W}_{2} = E W_{1}^{\top}$$ and $$\dot{W}_{1} = W_{2}^{\top} E$$:

$$
\dot{W}_{2}^{\top} W_{2} = (E W_{1}^{\top})^{\top} W_{2} = W_{1} E^{\top} W_{2}
$$

$$
W_{2}^{\top} \dot{W}_{2} = W_{2}^{\top} E W_{1}^{\top}
$$

$$
\dot{W}_{1} W_{1}^{\top} = W_{2}^{\top} E W_{1}^{\top}
$$

$$
W_{1} \dot{W}_{1}^{\top} = W_{1}(W_{2}^{\top} E)^{\top} = W_{1} E^{\top} W_{2}
$$

Therefore:

$$
\dot{G}= W_{1} E^{\top} W_{2} + W_{2}^{\top} E W_{1}^{\top} - W_{2}^{\top} E W_{1}^{\top} - W_{1} E^{\top} W_{2} = 0
$$

The terms cancel pairwise. $$G$$ is conserved. $$\square$$

</callout>

#### Text
content::
**Discuss:** Bring what you got stuck on today, on training dynamics or singular learning theory, to the office hours.

#### Text
content::
\## Further reading: Exercise 3.2 (Scalar critical points)

Optional.

<callout title="Exercise" tone="amber">
**Exercise 3.2 (Scalar critical points).** For a single scalar mode with target $$s > 0$$, find all first-order critical points of $$\ell(w_{1}, w_{2}) = \frac{1}{2}(s - w_{1} w_{2})^{2}$$ at depth $$L = 2$$. Show that the critical points are:

- The global minimum manifold: $$w_{1} w_{2} = s$$
- The origin: $$w_{1} = w_{2} = 0$$

Classify the origin as a saddle point by computing the Hessian $$H$$ of $$\ell$$ at $$(0,0)$$ and showing it has both positive and negative eigenvalues.

*Hint*: Write the gradient equations.
</callout>

<callout title="Solution" tone="neutral" collapse="closed">

For $$L = 2$$, the gradient equations are:

$$
\frac{\partial \ell}{\partial w_{1}}= -(s - w_{1} w_{2})\,w_{2} = 0, \qquad \frac{\partial \ell}{\partial w_{2}}= -(s - w_{1} w_{2})\,w_{1} = 0
$$

**Case 1**: $$s - w_{1} w_{2} = 0$$, i.e. $$w_{1} w_{2} = s$$. This is the global minimum manifold (a hyperbola $$w_{2} = s/w_{1}$$) with $$\ell = 0$$.

**Case 2**: If $$s - w_{1} w_{2} \neq 0$$, then the first equation requires $$w_{2} = 0$$ and the second requires $$w_{1} = 0$$. (For instance, if $$w_{2} \neq 0$$ and $$w_{1} = 0$$, the first equation gives $$-s\,w_{2} = 0$$, which contradicts $$s > 0$$ and $$w_{2} \neq 0$$.) So the only other critical point is $$w_{1} = w_{2} = 0$$.

The Hessian at $$(0,0)$$. We need the second derivatives of $$\ell = \frac{1}{2}(s - w_{1} w_{2})^{2}$$:

$$
\begin{aligned}\frac{\partial^{2} \ell}{\partial w_{1}^{2}}&= w_{2}^{2}, \qquad \frac{\partial^{2} \ell}{\partial w_{2}^{2}}= w_{1}^{2}, \\ \frac{\partial^{2} \ell}{\partial w_{1} \partial w_{2}}&= -(s - w_{1} w_{2}) + w_{1} w_{2} = 2w_{1} w_{2} - s\end{aligned}
$$

At $$(0,0)$$:

$$
H = \begin{pmatrix}0 & -s \\ -s & 0\end{pmatrix}
$$

The eigenvalues are $$\pm s$$. Since $$s > 0$$, $$H$$ has one positive and one negative eigenvalue. The origin is a **strict saddle point**. $$\square$$

</callout>
