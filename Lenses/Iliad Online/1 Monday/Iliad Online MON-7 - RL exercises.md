---
id: '63523239-8e3e-42f3-82e5-74f9e5ceb536'
title: "RL exercises"
duration_minutes: 35
upstream_key: "iliad-online#MON-7"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/agency/reinforcement-learning/"
authors:
  - "Leon Lang (Iliad)"
  - "David Quarel (ARENA)"
  - "David Quarel (ARENA), based on work by Matthew Farrugia-Roberts (University of Oxford)"
source_url: "https://iliad-intensive.org/agency/reinforcement-learning/"
---

#### Text
content::
*With your group, 35 minutes.*

Work with your group in your breakout room on the Zoom call. Do the steps in order. Solutions are under each exercise: try for a few minutes before you open one. Office hours are open.

Post your questions in **#online-questions** on Iliad's Discord, in the post **Reinforcement learning**.

#### Text
content::
\## Exercise 1.1 (Reinforcement Learning)

<callout title="Exercise" tone="amber">

**Exercise 1.1.** Prove the **Bellman equation**: for all $$s \in {\mathcal{S}}$$,
<callout title="Note" tone="blue">

**Bellman Equation**

$$
V_{\pi}(s) = \sum_{a \in {\mathcal{A}}}\pi(a \mid s) \sum_{s' \in {\mathcal{S}}}T(s' \mid s, a)\bigl(R(s,a,s') + \gamma\, V_{\pi}(s')\bigr).
$$

</callout>

<callout title="Hint" tone="neutral" collapse="closed">

Condition on the first action and the first transition, then separate the immediate reward from the remaining return.

</callout>

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

Starting from the definition of $$V_{\pi}$$ and using the recursion $$G_{t} = r_{t+1}+ \gamma\, G_{t+1}$$:

$$
\begin{aligned}V_{\pi}(s)&= \mathbb{E}_{\pi}\!\left[G_{t} \;\middle|\; s_{t} = s\right] = \mathbb{E}_{\pi}\!\left[r_{t+1}+ \gamma\, G_{t+1}\;\middle|\; s_{t} = s\right].\end{aligned}
$$

Now condition on the first action $$a_{t} = a$$ and the first transition $$s_{t+1}= s'$$:

$$
\begin{aligned}V_{\pi}(s)&= \sum_{a \in {\mathcal{A}}}\pi(a \mid s) \sum_{s' \in {\mathcal{S}}}T(s' \mid s, a) \\&\qquad \times \mathbb{E}_{\pi}\!\left[r_{t+1}+ \gamma\, G_{t+1}\;\middle|\; s_{t} = s,\, a_{t} = a,\, s_{t+1}= s'\right].\end{aligned}
$$

Given $$s_{t} = s$$, $$a_{t} = a$$, and $$s_{t+1}= s'$$, the immediate reward is deterministic: $$r_{t+1}= R(s, a, s')$$. For the remaining return, by the Markov property the future trajectory from time $$t+1$$ onward depends only on $$s_{t+1}= s'$$, so

$$
\mathbb{E}_{\pi}\!\left[G_{t+1}\;\middle|\; s_{t} = s,\, a_{t} = a,\, s_{t+1}= s'\right] = \mathbb{E}_{\pi}\!\left[G_{t+1}\;\middle|\; s_{t+1}= s'\right] = V_{\pi}(s').
$$

Substituting both back gives

$$
V_{\pi}(s) = \sum_{a \in {\mathcal{A}}}\pi(a \mid s) \sum_{s' \in {\mathcal{S}}}T(s' \mid s, a)\bigl(R(s,a,s') + \gamma\, V_{\pi}(s')\bigr).
$$

</callout>

#### Text
content::
\## Exercise 2.1 (Reinforcement Learning)

<callout title="Exercise" tone="amber">

**Exercise 2.1.** Using the Bellman equation from Exercise 1.1, verify that

$$
V_{\pi_L}(s_{0}) = \frac{1}{1-\gamma^{2}}, \qquad V_{\pi_R}(s_{0}) = \frac{2\gamma}{1-\gamma^{2}}.
$$

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

Under $$\pi_{L}$$ all transitions are deterministic, so the Bellman equation collapses to

$$
\begin{aligned}V_{\pi_L}(s_{0})&= R(s_{0}, a_{L}, s_{L}) + \gamma\, V_{\pi_L}(s_{L}) = 1 + \gamma\, V_{\pi_L}(s_{L}), \\ V_{\pi_L}(s_{L})&= R(s_{L}, a_{L}, s_{0}) + \gamma\, V_{\pi_L}(s_{0}) = 0 + \gamma\, V_{\pi_L}(s_{0}).\end{aligned}
$$

Substituting the second into the first gives $$V_{\pi_L}(s_{0}) = 1 + \gamma^{2}\, V_{\pi_L}(s_{0})$$, hence

$$
V_{\pi_L}(s_{0}) = \frac{1}{1-\gamma^{2}}.
$$

Similarly, under $$\pi_{R}$$:

$$
\begin{aligned}V_{\pi_R}(s_{0})&= R(s_{0}, a_{R}, s_{R}) + \gamma\, V_{\pi_R}(s_{R}) = 0 + \gamma\, V_{\pi_R}(s_{R}), \\ V_{\pi_R}(s_{R})&= R(s_{R}, a_{R}, s_{0}) + \gamma\, V_{\pi_R}(s_{0}) = 2 + \gamma\, V_{\pi_R}(s_{0}).\end{aligned}
$$

Substituting yields $$V_{\pi_R}(s_{0}) = \gamma\bigl(2 + \gamma\, V_{\pi_R}(s_{0})\bigr) = 2\gamma + \gamma^{2}\, V_{\pi_R}(s_{0})$$, hence

$$
V_{\pi_R}(s_{0}) = \frac{2\gamma}{1-\gamma^{2}}.
$$

</callout>

#### Text
content::
\## Exercise 2.2 (Reinforcement Learning)

<callout title="Exercise" tone="amber">

**Exercise 2.2.** Determine the best action from state $$s_{0}$$ as a function of the discount factor $$\gamma \in (0, 1)$$. Show that the breakeven point is $$\gamma = \tfrac{1}{2}$$.

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

Since any action from $$s_{L}$$ or $$s_{R}$$ deterministically returns to $$s_{0}$$ with the same reward, the value of any policy at $$s_{0}$$ is determined entirely by the action chosen at $$s_{0}$$. Hence comparing $$V_{\pi_L}(s_{0})$$ and $$V_{\pi_R}(s_{0})$$ suffices:

$$
V_{\pi_L}(s_{0}) - V_{\pi_R}(s_{0}) \;=\; \frac{1 - 2\gamma}{1-\gamma^{2}}.
$$

Since $$1 - \gamma^{2} > 0$$ for $$\gamma \in (0,1)$$, the sign is determined by $$1 - 2\gamma$$:

- $$\gamma < \tfrac{1}{2}$$: $$a_{L}$$ is optimal — the immediate reward of $$1$$ outweighs a discounted future reward of $$2$$.
- $$\gamma > \tfrac{1}{2}$$: $$a_{R}$$ is optimal — the agent is patient enough to wait one step for the larger reward.
- $$\gamma = \tfrac{1}{2}$$: both actions are equally good (breakeven), and each gives $$V^{*}(s_{0}) = \tfrac{4}{3}$$.

</callout>

#### Text
content::
\## Exercise 1 (Policy Gradients and Misgeneralization)

<callout title="Exercise" tone="amber">

**Exercise 1.** Show that

$$
\sum_{t=0}^{T-1} \gamma^t \big( \gamma\,\Phi(s_{t+1}) - \Phi(s_t) \big) = \gamma^T \Phi(s_T) - \Phi(s_0).
$$

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

With $$x_t = \gamma^t \Phi(s_t)$$,

$$
\gamma^t \big( \gamma\,\Phi(s_{t+1}) - \Phi(s_t) \big) = \gamma^{t+1}\Phi(s_{t+1}) - \gamma^t \Phi(s_t) = x_{t+1} - x_t,
$$

so

$$
\sum_{t=0}^{T-1} (x_{t+1} - x_t) = x_T - x_0 = \gamma^T \Phi(s_T) - \Phi(s_0).
$$

</callout>

#### Text
content::
\## Exercise 2 (Policy Gradients and Misgeneralization)

<callout title="Exercise" tone="amber">

**Exercise 2.** Show that $$G^\Phi = G - \Phi(s_0)$$. Where are boundedness of $$\Phi$$ and $$\gamma < 1$$ used?

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

Truncate at $$T$$ and apply Exercise 1:

$$
\sum_{t=0}^{T-1} \gamma^t r^\Phi_{t+1}
= \sum_{t=0}^{T-1} \gamma^t r_{t+1} + \sum_{t=0}^{T-1} \gamma^t \big( \gamma\,\Phi(s_{t+1}) - \Phi(s_t) \big)
= \sum_{t=0}^{T-1} \gamma^t r_{t+1} + \gamma^T \Phi(s_T) - \Phi(s_0).
$$

If $$|\Phi| \le M$$ then $$|\gamma^T \Phi(s_T)| \le \gamma^T M \to 0$$ as $$T \to \infty$$, since $$\gamma < 1$$. Letting $$T \to \infty$$ gives $$G^\Phi = G - \Phi(s_0)$$. (An unbounded $$\Phi$$ could grow like $$\gamma^{-T}$$, and the boundary term would not vanish.)

</callout>

#### Text
content::
\## Exercise 3 (Policy Gradients and Misgeneralization)

<callout title="Exercise" tone="amber">

**Exercise 3.** Show that $$Q^\pi_{R^\Phi}(s,a) = Q^\pi_R(s,a) - \Phi(s)$$ for every policy $$\pi$$.

</callout>

<callout title="Solution" tone="neutral" collapse="closed">

Using Exercise 2, and that $$s_0 = s$$ under the conditioning:

$$
Q^\pi_{R^\Phi}(s,a)
= \mathbb{E}_\pi\big[ G^\Phi \mid s_0 = s, a_0 = a \big]
= \mathbb{E}_\pi\big[ G - \Phi(s_0) \mid s_0 = s, a_0 = a \big]
= Q^\pi_R(s,a) - \Phi(s).
$$

</callout>
