---
id: '442289bb-d835-4467-a6a2-d4e7a3c38003'
title: "Training dynamics"
duration_minutes: 60
upstream_key: "iliad-online#WED-5"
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
*Europe and India 13:30-14:30 CET / 18:00-19:00 IST · Americas 12:30-13:30 PT / 15:30-16:30 ET · on your own, 60 minutes*

Read the text below. The exercises it mentions are on iliad-intensive.org; the next block does two of them with your group.

Post your questions about **Training dynamics** in [its thread in #online-intensive](https://discord.com/channels/1376305163777605774/1582119965816000626) on Iliad's Discord.

#### Text
content::
\## 1. Module Intent

The goal of this day is to present a toy model perspective on the training dynamics of deep neural networks. The student should learn about the AI safety motivations of studying training dynamics. One motivation is that understanding the implicit biases of training deep neural networks is a central problem behind AI alignment. This is because implicit biases influence the generalization behaviour of a neural network including for example if that neural network will generalize in a helpful or harmful way out of distribution. Another motivation is interpretability. One key lesson of the day is that SGD learns from data in a structured way. For example in deep linear neural networks, under small initialization, it will first learn the features that explain the largest fraction of data covariance.

From [*Training Dynamics*](https://iliad-intensive.org/learning/training-dynamics/) on iliad-intensive.org.

#### Text
content::
\## 2. Setup and notation

We study deep linear networks (DLNs) with $$L$$ weight matrices $$W_{1} \in \mathbb{R}^{d_1 \times d_0}, W_{2} \in \mathbb{R}^{d_2 \times d_1}, \ldots, W_{L} \in \mathbb{R}^{d_L \times d_{L-1}}$$. The network computes:

$$
f(x) = W_{L} W_{L-1}\cdots W_{1} \, x =: W x
$$

where $$W = W_{L} \cdots W_{1} \in \mathbb{R}^{d_L \times d_0}$$ is the end-to-end (or "student") matrix. We train on a dataset $$\{(x_{\mu}, y_{\mu})\}_{\mu=1}^{N}$$ with the squared loss:

$$
\mathcal{L}(\theta) = \frac{1}{2N}\sum_{\mu=1}^{N}\|y_{\mu} - f(x_{\mu})\|^{2}
$$

In the population limit $$N \to \infty$$ with whitened inputs $$\Sigma_{X} = I$$, this becomes, up to an additive constant[^1]:

$$
\mathcal{L}(W) = \frac{1}{2}\|M - W\|_{F}^{2}
$$

where $$M = \Sigma_{YX}\Sigma_{X}^{-1}= \Sigma_{YX}$$ is the "teacher" matrix (the OLS solution) with SVD $$M = U \,\text{diag}(s_{1}, \ldots, s_{r}, 0, \ldots, 0)\, V^{\top}$$, and $$s_{1} \geq s_{2} \geq \cdots \geq s_{r} > 0$$.

[^1]: The constant is $$\frac{1}{2}\mathbb{E}\|y - Mx\|^{2}$$, which is the residual of the OLS. It vanishes on realizable data.

From [*Training Dynamics*](https://iliad-intensive.org/learning/training-dynamics/) on iliad-intensive.org.

#### Text
content::
\## 3. Loss landscape geometry

This problem explores the critical point structure of deep linear networks, following (Achour et al. 2024).

From [*Training Dynamics*](https://iliad-intensive.org/learning/training-dynamics/) on iliad-intensive.org. More from this section there: [Exercise 3.1](https://iliad-intensive.org/learning/training-dynamics/#ex-td-1a), [Exercise 3.2](https://iliad-intensive.org/learning/training-dynamics/#ex-td-1b), [Exercise 3.3](https://iliad-intensive.org/learning/training-dynamics/#ex-td-1c), [Exercise 3.4](https://iliad-intensive.org/learning/training-dynamics/#ex-td-1d).

#### Text
content::
\## 4. Gradient flow and conserved quantities

We now study gradient flow: $$\dot{\theta}(t) = -\nabla_{\theta} \mathcal{L}(\theta(t))$$, the continuous-time limit of gradient descent with infinitesimal learning rate.

From now on, assume **balanced initialization**: $$G(0) = 0$$, which by Exercise 4.2 means $$W_{2}^{\top} W_{2} = W_{1} W_{1}^{\top}$$ for all time. We want to derive the gradient flow in function space (the ODE for the student $$W = W_{2} W_{1}$$). This requires several steps.

From [*Training Dynamics*](https://iliad-intensive.org/learning/training-dynamics/) on iliad-intensive.org. More from this section there: [Exercise 4.1](https://iliad-intensive.org/learning/training-dynamics/#ex-td-2a), [Exercise 4.2](https://iliad-intensive.org/learning/training-dynamics/#ex-td-2b), [Exercise 4.3](https://iliad-intensive.org/learning/training-dynamics/#ex-td-2ci), [Exercise 4.4](https://iliad-intensive.org/learning/training-dynamics/#ex-td-2cii), [Exercise 4.5](https://iliad-intensive.org/learning/training-dynamics/#ex-td-2ciii), [Exercise 4.6](https://iliad-intensive.org/learning/training-dynamics/#ex-td-2civ), [Exercise 4.7](https://iliad-intensive.org/learning/training-dynamics/#ex-td-2d).

#### Text
content::
\## 5. Rich regime: saddle-to-saddle

This is the core problem. We derive the exact solution of the rich regime dynamics directly from the self-consistent equation of Section 4, emphasizing the NTK perspective.

**Alignment assumption.** Start from the balanced gradient flow equation derived in Exercise 4.6:

$$
\dot{W}= (WW^{\top})^{1/2}(M - W) + (M - W)(W^{\top} W)^{1/2}
$$

We work in the **rich regime** (small initialization) with balanced weights. Assume that the student is **aligned** to the teacher: the singular vectors of $$W(t)$$ coincide with those of $$M$$ at all times. Concretely, write:

$$
M = U\,\text{diag}(s_{1}, \ldots, s_{d})\,V^{\top}, \qquad W(t) = U\,\text{diag}(w_{1}(t), \ldots, w_{d}(t))\,V^{\top}
$$

where $$U, V$$ are the left/right singular vectors of $$M$$, and $$w_{\alpha}(t) \geq 0$$ are the evolving singular values of $$W$$.

From [*Training Dynamics*](https://iliad-intensive.org/learning/training-dynamics/) on iliad-intensive.org. More from this section there: [Exercise 5.1](https://iliad-intensive.org/learning/training-dynamics/#ex-td-3ai), [Exercise 5.2](https://iliad-intensive.org/learning/training-dynamics/#ex-td-3aii), [Exercise 5.3](https://iliad-intensive.org/learning/training-dynamics/#ex-td-3b), [Exercise 5.4](https://iliad-intensive.org/learning/training-dynamics/#ex-td-3c).

#### Text
content::
\## 6. Lazy regime

We now show that large initialization freezes the NTK and eliminates the timescale separation found in Section 5. For clarity, we work with the **diagonal scalar** model from Exercise 3.1, so each mode $$\alpha$$ is independent. This avoids matrix algebra and isolates the essential mechanism.

**Setup.** Consider a single mode: a depth-2 diagonal DLN with scalar weights $$a, b$$ learning a target $$s > 0$$. From Sections 4 and 5, the balanced gradient flow for $$w = ab$$ is:

$$
\dot{w}= 2w(s - w)
$$

The factor $$2w$$ is the (scalar) NTK — it is **state-dependent**: the effective learning rate depends on the current value of $$w$$.

From [*Training Dynamics*](https://iliad-intensive.org/learning/training-dynamics/) on iliad-intensive.org. More from this section there: [Exercise 6.1](https://iliad-intensive.org/learning/training-dynamics/#ex-td-4a), [Exercise 6.2](https://iliad-intensive.org/learning/training-dynamics/#ex-td-4b), [Exercise 6.3](https://iliad-intensive.org/learning/training-dynamics/#ex-td-4c).

#### Text
content::
\## 7. Mixed dynamics: unifying lazy and rich

In practice, networks are neither purely lazy nor purely rich. Tu, Aranguri & Jacot (2024) provide a unified description. We develop the key ideas using the diagonal scalar model.

From [*Training Dynamics*](https://iliad-intensive.org/learning/training-dynamics/) on iliad-intensive.org. More from this section there: [Exercise 7.1](https://iliad-intensive.org/learning/training-dynamics/#ex-td-5a), [Exercise 7.2](https://iliad-intensive.org/learning/training-dynamics/#ex-td-5b), [Exercise 7.3](https://iliad-intensive.org/learning/training-dynamics/#ex-td-5c).

#### Text
content::
\## Watch: The Dumbest Neural Network Worth Studying

#### Video
source:: [[../../../video_transcripts/iliad-the-dumbest-neural-network-worth-studying]]

#### Text
content::
**Discuss:** Post questions in the **Training dynamics** thread in #online-intensive.

#### Text
content::
\## Further reading

Optional, if you have time after the slot.

#### Text
content::
\### Key readings

- The strong default suggestion for everyone is: Saxe et al. [Exact solutions to the nonlinear dynamics of learning in deep linear neural networks](https://arxiv.org/abs/1312.6120)
- If you already feel comfortable with the content of Saxe's paper you can read about the alignment phase [Neural Networks as Kernel Learners: The Silent Alignment Effect](https://arxiv.org/abs/2111.00034)
- For a more general perspective on the rich regime you can then read [Alternating Gradient Flows: A Theory of Feature Learning in Two-layer Neural Networks](https://arxiv.org/abs/2506.06489)
- For people with a strong algebraic geometry and representation geometry background read: [Geometry of fibers of the multiplication map of deep linear neural networks](https://arxiv.org/abs/2411.19920) Simon Pepin Lehalleur et al. — Stratifies global minima into orbits using quiver representation theory
- For people with a strong dynamical system and differential geometry background read: [The geometry of the deep linear network](https://arxiv.org/abs/2411.09004) Govind Menon — Beautiful mathematical treatment of gradient flow in DLNs and a surprising mathematical result relating gradient flow and free-energy minimization. Makes implicit regularization explicit (under balanced assumptions)
- For people who are much more empirically minded: [Emergent Misalignment is Easy, Narrow Misalignment is Hard](https://arxiv.org/abs/2602.07852) — When fine-tuned on data with harmful inputs, the model generalizes in harmful ways on other unrelated datasets. By regularizing, we can mitigate emergent misalignment
- Literature Review: [There Will Be a Scientific Theory of Deep Learning](https://arxiv.org/abs/2604.21691)

From [*Training Dynamics*](https://iliad-intensive.org/learning/training-dynamics/) on iliad-intensive.org.

#### Text
content::
\### Further watching

- [Feature learning in deep linear networks](https://drive.google.com/file/d/1bVt6AEJLGspvukAjJTcZk-y0MHw-72Ha/view), Daniel Kunin (MISO recording, 83 minutes)
- [Learning dynamics in deep networks](https://drive.google.com/file/d/1YMpCZfIyKA3ZCNjXyRINXv33BVVmh0Ot/view), Andrew Saxe (MISO recording, 68 minutes)

%% To play a recording here, import it into Lens Edu as a private video, then replace this Text segment with a "#### Video" segment whose source:: field links to its transcript. The sync keeps every segment that is not a Text segment (Video, Question, ...), under the introduction, in their order. %%
