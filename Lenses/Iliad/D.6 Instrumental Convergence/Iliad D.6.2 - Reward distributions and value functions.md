---
id: 'c99461f5-1e7c-4ca5-ab7f-8213a25727d7'
title: "D.6.2 Reward distributions and value functions"
tldr: "Fixes a distribution over reward functions and its symmetries, then defines value functions and state-visitation distributions, showing that value is linear in the reward."
summary_for_tutor: "Sections 1 and the start of 2 of Iliad worksheet D.6 Instrumental Convergence. Covers the reward distribution D (a Borel measure on R^d), Definition 1.1 (symmetry of D, relabelling phi.r), Definition 2.1 (value function), Definition 2.2 (state-visitation distribution f^pi(s)), Definition 2.3 (option set F(s)) and Exercise 2.1 with collapsed solution (V = f^T r, optimal policy as linear optimisation over F(s)). Keep the notation D, phi.r, f^pi(s), F(s). Let the student attempt each exercise before revealing or paraphrasing a solution."
authors:
  - Leon Lang (ILIAD), based on work by Alex Turner et al.
source_url: https://iliad-intensive.org/agency/power-seeking/
upstream_commit: 'd5fec17706ceed1fa028ca949b97b92dcc2f5f7e'
upstream_key: "power-seeking#1-for-the-majority-of-reward-functions"
upstream_fingerprint: "hXlj9qZJWdCMYeAict/974/1/00pm0Hdx0QMw0QVS0UfY0niY0oSZ1IhF1YMm1bmR1evK1kJk1rzF26kW27De2Bad2Jxl2MLi2N5Y2ZCd2cBM2moE2tYR388g3ASX3C363GeH3S2h3Vyx3Xq43c483dfa"
synced_from:
  source: "iliad"
  url: "https://iliad-intensive.org/agency/power-seeking/#1-for-the-majority-of-reward-functions"
---

#### Text
content::
\## 1. For the majority of reward functions

We cannot expect a power-seeking conclusion for *every* reward function: a goal that intrinsically rewards a single shutdown state will send the agent straight there. So what are the reward functions we should expect in reality and how likely are they to incentivize power-seeking behavior?

Ideally, we would train our AI on "the" "correct" reward function: one that integrates the wellbeing, ethics, and preferences of everyone affected, similar to a constitution. In practice we never hold such a reward function in our hands, for at least two reasons.

- **The specification is moving.** The written rules, norms, and intentions we want to distill into a reward function change over time and between the humans involved in their specification.
- **The learned reward is procedure-dependent.** The techniques that turn rules into an actual reward signal (human feedback, preference models, fine-tuning) depend heavily on the training method and setup and perhaps even random seeds, so the same intent yields different reward functions under different procedures.

Thus, let's fix a distribution (Borel measure) over reward functions that captures our uncertainty over what emerges in realistic specification procedures:

$$
{\mathcal{D}} \;\in\; \Delta({\mathbb{R}}^{d}), \qquad d = |{\mathcal{S}}|,
$$

and read "power-seeking holds for $${\mathcal{D}}$$-most reward functions" as a statement about $$r \sim {\mathcal{D}}$$. Note that $${\mathcal{D}}$$ may have *restricted support*, i.e. give zero probability to large regions of $${\mathbb{R}}^{d}$$. This effectively shrinks down the goal set.

\### Symmetries of the reward distribution

Often $${\mathcal{D}}$$ carries structure of its own. Two regions of the state space may look alike to the specification procedure, so the procedure is no more likely to attach a given reward to one than to the other. The relabelling of states that swaps such regions then leaves $${\mathcal{D}}$$ unchanged.

<callout title="Definition" tone="blue">

**Definition 1.1 (Symmetry of $${\mathcal{D}}$$).** A permutation $$\phi$$ of the states $${\mathcal{S}}$$ **relabels** a reward function $$r$$ into $$\phi\cdot r$$, where $$(\phi\cdot r)(s) := r(\phi^{-1}(s))$$. We call $$\phi$$ a **symmetry of $${\mathcal{D}}$$** if $$\phi_{*}{\mathcal{D}} = {\mathcal{D}}$$, i.e. $${\mathcal{D}}(\phi^{-1}E) = {\mathcal{D}}(E)$$ for every Borel $$E\subseteq{\mathbb{R}}^{d}$$. The symmetries of $${\mathcal{D}}$$ form a group, assumed nontrivial throughout.

</callout>

As a trivial example, if the per-state rewards are independent and identically distributed — say each $$r(s)$$ is uniform on $$[0,1]$$ — then *every* permutation of states is a symmetry of $${\mathcal{D}}$$. Realistic distributions are far less symmetric; the results ahead need only that *some* nontrivial symmetry exists.

\## 2. Suitable decision rules

This section takes up point (2): *which* ways of turning a reward function into behaviour we will cover. We first extend the reinforcement-learning setup with the value function and a change of variables that isolates the role of the reward; we then define decision rules and single out the class — the *expected-utility-determined* rules — that we treat as "suitable".

\### Value functions and the goal of reinforcement learning

<callout title="Definition" tone="blue">

**Definition 2.1 (Value function).** For a policy $$\pi$$, reward $$r\in{\mathbb{R}}^{d}$$, and start state $$s$$, the **value** of $$\pi$$ is the expected discounted reward collected from $$s$$,

$$
V^{\pi}_{r}(s) \;:=\; {\mathbb{E}}_{\pi}\!\Big[\,\textstyle\sum_{t=0}^{\infty}\gamma^{t}\, r(s_{t})\ \Big|\ s_{0} = s\,\Big],
$$

the expectation taken over trajectories $$s_{0}, s_{1}, s_{2}, \dots$$ generated by $$\pi$$. The goal of reinforcement learning is to find an **optimal policy**, i.e. attaining the **optimal value**

$$
V^{\ast}_{r}(s) \;:=\; \max_{\pi} V^{\pi}_{r}(s)
$$

simultaneously at every state $$s$$. For finite MDPs such a policy exists, as we have shown on the RL day.

</callout>

\### Isolating the reward: state-visitation distributions

In $$V^{\pi}_{r}(s)$$ the reward $$r$$ enters *linearly*, but the policy $$\pi$$ enters through the whole distribution over trajectories. We disentangle the two by packing everything the policy does into a single vector, after which the value becomes a plain inner product with $$r$$.

<callout title="Definition" tone="blue">

**Definition 2.2 (State-visitation distribution).** Let $$T^{\pi}$$ be the transition matrix induced by $$\pi$$, with entry $$(T^{\pi})_{s',s}$$ the probability of moving to $$s'$$ from $$s$$ under $$\pi$$:

$$
T^{\pi}_{s',s}= \sum_{a}T(s' \ | \ s, a) \cdot \pi(a | s) = T(s' \ | \ s, \pi(s)),
$$

where we used that our policies are assumed deterministic throughout. Then $$(T^{\pi})^{t} e_{s}$$ is the state distribution after $$t$$ steps starting from $$s$$. The **(discounted) state-visitation distribution** of $$\pi$$ from $$s$$ is

$$
f^{\pi}(s) \;:=\; \sum_{t=0}^{\infty}\gamma^{t} (T^{\pi})^{t} e_{s} \;=\; (I - \gamma T^{\pi})^{-1}e_{s} \ \in\ {\mathbb{R}}^{d},
$$

whose $$s'$$-component $$f^{\pi}(s)_{s'}= \sum_{t=0}^{\infty} \gamma^{t}\, {\mathbb{P}}_{\pi}[s_{t} = s' \mid s_{0} = s]$$ is the total expected discounted time $$\pi$$ spends in $$s'$$ when started at $$s$$.

</callout>

<callout title="Definition" tone="blue">

**Definition 2.3 (Options available at a state).** The **option set** at $$s$$ is

$$
{\mathcal{F}}(s) \;:=\; \bigl\{\, f^{\pi}(s) \;:\; \pi \text{ a policy}\,\bigr\} \ \subseteq\ {\mathbb{R}}^{d},
$$

the set of all state-visitation distributions the agent can realize from $$s$$. We call its elements the **options** at $$s$$. As we assumed all policies to be deterministic, $${\mathcal{F}}(s)$$ is finite for every state $$s$$.

</callout>

<callout title="Exercise" tone="amber">
**Exercise 2.1.** Show that the value is the inner product of the visitation distribution with the reward:
<callout title="Note" tone="blue">

**Value is linear in the reward.**

$$
V^{\pi}_{r}(s) \;=\; f^{\pi}(s)^{\top} r.
$$

</callout>
Deduce that finding an optimal policy is a linear optimization over the option set: $$V^{\ast}_{r}(s) = \max_{f \in {\mathcal{F}}(s)}f^{\top} r$$.
</callout>

<callout title="Solution" tone="neutral" collapse="closed">

Because $$r$$ depends only on the state and the trajectory is generated by $$\pi$$,

$$
\begin{aligned}V^{\pi}_{r}(s)&= {\mathbb{E}}_{\pi}\Big[\textstyle\sum_{t=0}^{\infty} \gamma^{t} r(s_{t})\ \Big|\ s_{0} = s\Big] = \sum_{t=0}^{\infty} \gamma^{t}\, {\mathbb{E}}_{\pi}\bigl[r(s_{t})\mid s_{0} = s\bigr] \\&= \sum_{t=0}^{\infty} \gamma^{t} \sum_{s'\in{\mathcal{S}}}{\mathbb{P}}_{\pi}[s_{t} = s' \mid s_{0} = s]\, r(s') \\&= \sum_{s'\in{\mathcal{S}}}\underbrace{\Big(\sum_{t=0}^\infty \gamma^t\, {\mathbb{P}}_\pi[s_t = s'\mid s_0=s]\Big)}_{=\ f^\pi(s)_{s'}}r(s') \\&= f^{\pi}(s)^{\top} r.\end{aligned}
$$

Taking the maximum over policies,

$$
V^{\ast}_{r}(s) = \max_{\pi} V^{\pi}_{r}(s) = \max_{\pi} f^{\pi}(s)^{\top} r = \max_{f \in {\mathcal{F}}(s)}f^{\top} r,
$$

a linear objective maximized over the option set $${\mathcal{F}}(s)$$.

</callout>

The identity $$V^{\pi}_{r}(s) = f^{\pi}(s)^{\top} r$$ effectively linearizes the problem: it turns "act well under $$r$$" into "pick a high-quality option from $${\mathcal{F}}(s)$$", with the reward appearing only through the inner product.
