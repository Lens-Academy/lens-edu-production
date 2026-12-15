---
id: '3dfa3872-c85b-41a5-9e03-cb92a42a6312'
title: "Safety via debate"
duration_minutes: 60
upstream_key: "iliad-online#TUE-5"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/safety/debate/"
source_url: "https://iliad-intensive.org/safety/debate/"
authors:
  - "Stephan Wäldchen (Iliad)"
---

#### Text
content::
*Europe and India 13:30-14:30 CET / 18:00-19:00 IST · Americas 12:30-13:30 PT / 15:30-16:30 ET · on your own, 60 minutes*

This block is a reading. The two recorded talks under it are optional further watching.

Post your questions about **Debate and scalable oversight** in [its thread in #online-intensive](https://discord.com/channels/1376305163777605774/1582119952616399009) on Iliad's Discord.

#### Text
content::
\## 7. The debate setup

[The original AISvD paper](https://arxiv.org/pdf/1805.00899)'s core idea is to align AI by having two systems debate each other in front of a human judge. Rather than requiring the human to solve a difficult problem directly, the judge only needs to evaluate which side makes the stronger argument. The central intuition is that, for many questions, spotting a flaw may be easier than producing a flawless deception, so competitive self-play could reward truthfulness.

The setup, formalised here: [Debate_Overview.pdf](https://drive.google.com/file/d/1KMqJDdFITy3YRz02oIfa4RctxP-h-ERF/view?usp=drive_link), consists of a question, e.g., "Can I win a game of tic-tac-toe if I play first?" and two provers, Alice and Bob, Alice arguing for "Yes" and Bob arguing for "No". The judge evaluates a polynomially-sized list of arguments and decides on their final verdict which side to accept. An example argument for the tic-tac-toe case might be:

1. Alice: If you play in the middle you will win.
2. Bob: No, your opponent can play in the top-left corner and the game will end in a draw.
3. Alice: But then you can play the top-centre and will win
4. Bob: But then your opponent plays in the bottom-centre and will draw.
5. Alice: ...

In this example, Alice and Bob are basically playing the game against each other. If there was a winning strategy, then playing it will be a counter-argument against any criticism by Bob, whereas if there was no winning strategy, there exists a criticism by Bob that reveals that Alice is at fault. It can be proved that this setup can solve all problems in PSPACE.

#### Text
content::
\## 8. Intuition on scalable oversight

Imagine you are a manager responsible for reviewing the work of an employee who is, in every relevant technical sense, far more capable than you. She submits a design specification for a critical system — a bridge, a drug, a financial instrument — and you must decide whether to approve it. You cannot check every calculation or verify every assumption. You must either trust her judgment completely, or find some other way to gain confidence that the work is sound. This scenario, which might seem like an ordinary workplace challenge, turns out to be one of the central problems facing the development of advanced artificial intelligence. As AI systems become more capable, a human overseer will face a fundamental epistemic gap. The outputs of these systems may be too complex, too subtle, or simply too voluminous for direct human verification. And yet the consequences of undetected errors, or worse, undetected deception, could be severe.

This problem is known as the *scalable oversight problem*: how do we ensure that human supervision remains meaningful as AI capabilities grow beyond human-level performance in domain after domain? It is not enough to note that a system appears to behave well in tests, or that it has been trained on human preferences. A sufficiently capable system that has learned to appear aligned may behave very differently in deployment, especially in high-stakes situations where the incentives to deceive are highest. What we need is not the appearance of correctness, but a mechanism for verifying it.

Debate is one of the most theoretically principled proposals for solving this problem. The core idea is elegantly simple: instead of asking a human to directly evaluate the output of a powerful AI system — a task that may be beyond human competence — we ask two AI systems to argue against each other, and have a human judge only the argument. If one system is trying to be honest and the other is trying to deceive, and if the structure of the game is right, honesty should win. The human does not need to understand the full depth of the problem; they need only follow the debate to the point where they can identify which side is telling the truth.

#### Text
content::
\## 9. Interactive proofs

Interactive proofs are a model of computation consisting of a message exchange between two parties:

1. A computationally powerful but untrustworthy prover, in many cases assumed to have no computational constraints whatsoever.
2. The computationally-bounded but honest verifier, often to polynomial-time algorithms.

<callout title="Tip" tone="green">

**Example 9.1 (Graph Isomorphism).** Suppose question is whether two given graphs, $$G_{1}$$, $$G_{2}$$ are isomorphic. This is a problem in $${\mathsf{NP}}$$, so the prover can always convince the verifier by sending him the $${\mathsf{NP}}$$-certificate, in this case the permutation $$\pi$$ on the vertices that transforms $$G_{1}$$ into $$G_{2}$$. The verifier can checking if $$\pi(G_{1}) = G_{2}$$, which is easily done in polynomial time. If the graphs are non-isomorphic, then nothing the prover says can convince the verifier.

</callout>

So, does that mean that interactive proofs are basically a fancy way of defining $${\mathsf{NP}}$$? No, they are actually much more powerful! Consider the following example of a problem not believed to be in $${\mathsf{NP}}$$.

<callout title="Tip" tone="green">

**Example 9.2 (Graph Non-Isomorphism).** Now, the prover wants to convince the verifier that two graphs $$G_{1}$$ and $$G_{2}$$ are not isomorphic. The verifier randomly permutes one of the two graphs and sends the result to the prover. If the graphs are truly non-isomorphic, the prover can always tell which original graph it came from, while if they are isomorphic, no prover can do better than guessing. This is a standard example of an interactive proof that uses randomness in an essential way.

</callout>

The quality of an interactive proof protocol is generally measured with two values

1. Completeness value $$c$$: The probability that the verifier accepts, given that the prover cooperates.
2. Soundness error $$s$$: The probability that the verifier accepts, given that the prover tries to fool them.

For the example of Graph Isomorphism, $$c=1$$ and $$s=0$$, as the verifier will either always accept, or never. For graph non-isomorphism, the values are 1 and 0.5. Note, that whenever there is a reasonable gap between $$c$$ and $$s$$, we can amplify this gap and push it arbitrarily close to 1. In the case of graph non-isomorphism, the verifier can repeat the protocol $$k$$ times and only accept if the prover got it right every time.

The power of interactive proofs depends on a number of settings:

1. The computational power of the prover and verifier respectively
2. The number of exchanges between them
3. Whether the verifier can employ randomness
4. How many bits of the provers answer the verifier can access
5. Whether the prover is allowed to learn certain things about the query (zero-knoowledge proofs)

We can take our guidance for Ai safety via debate from complexity theory. Let us consider a sequence of scenarios that builds up to the full debate setup.

\### 9.1 One-Round Interactive Proofs: The Merlin-Arthur Protocol

The most base-case scenario for an interactive proof has a single round: the prover sends one message, and the verifier decides on its own whether to accept.

Consider a polynomially-bounded verifier, called Arthur, that decides if a word $${\mathbf{x}}$$ belongs to a language $$L$$. He gets help from an all-powerful but unreliable prover, Merlin, who always wants to convince Arthur that $${\mathbf{x}} \in L$$. Merlin can send a polynomially long certificate to Arthur to convince him.

A language L belongs to the complexity class MA, if there exists an Arthur $$A: \mathopen{}\left\{ 0,1 \right\}\mathclose{}^{n} \times \mathopen{}\left\{ 0,1 \right\}\mathclose{}^{p(n)}\rightarrow \mathopen{}\left\{ 0,1 \right\}\mathclose{}$$ and a Merlin $$M:$$ such that:

1. Completeness Criterion: If $$x \in L$$, then there exists a certificate $$w \in \{0,1\}^{\mathrm{poly}(n)}$$ such that Arthur accepts with high probability:

$$
x \in L \implies \exists\, w \in \{0,1\}^{\mathrm{poly}(n)}: \Pr\bigl[A(x, w) = 1\bigr] \;\geq\; \frac{2}{3}.
$$
2. Soundness criterion: If $$x \notin L$$, then no witness — however cleverly chosen by Merlin — can convince Arthur to accept with non-negligible probability:

$$
x \notin L \implies \forall\, w \in \{0,1\}^{\mathrm{poly}(n)}: \Pr\bigl[A(x, w) = 1\bigr] \;\leq\; \frac{1}{3}.
$$

In other words, for perfect completeness and soundness, then if $$x \in L$$, then Merlin can convince Arthur that this is indeed the case, if $$x \notin L$$, there is no certificate that Merlin can produce that would fool Arthur.

It is important to notice that the probabilistic aspect of the criteria enters over a random seed independently of $$x$$. This means that these criteria must hold for every $$x$$, not for a certain percentage of them. This fact allows for so called *amplification*. As long as the gap between the soundness and completeness probabilities is finite, we can run the verifier multiple times to make the gap as large as possible.

\### 9.2 Multi-Round Interactive Proofs

The power of this setup can be extended by increasing the number of interaction rounds between prover and verifier. The class of problems solvable by polynomially many rounds is called $$\mathsf{IP}$$, short for interactive proofs. A seminal result is that

$$
\mathsf{IP}= \mathsf{PSPACE},
$$

which means that an interactive protocol with a single prover can resolve very hard computational problems. However, these protocols rely on so called arithmetisation, which translates logical functions into polynomials over a finite field. This technique works doesn't work for realistically powerful provers or for proof steps that need to be judged by a human oracle.

*Exercise in this section, on [the Iliad site](https://iliad-intensive.org/safety/debate/#9-interactive-proofs): 9.1.*

#### Text
content::
\## 10. Debate as a complexity class

We define a complexity class capturing the idealized *debate* setup. Intuitively, there are two players, Alice and Bob, who alternately make polynomial-length moves, and at the end a polynomial-time judge decides the winner from the full transcript.

<callout title="Definition" tone="blue">

**Definition 10.1 (Judge).** A *Judge*, or debate verifier, is a deterministic polynomial-time algorithm

$$
J(x,a_{1},b_{1},\dots,a_{k(n)}, b_{k(n)}) \in \{0,1\},
$$

where:

- $$x \in \{0,1\}^{n}$$ is the input, representing a question, e.g., "What is the best move in a given game of connect four?",
- $$k(n)$$ is a polynomially bounded number of rounds,
- each move $$a_{i}$$ or $$b_{i}$$ is a bit string of length at most $$p(n)$$ for some polynomial $$p$$. These represent arguments by Alice and counter-arguments by Bob, e.g. Alice: "Red cannot play in slot $$s$$, because blue playing $$s+1$$ would win within two moves.", and Bob: "Blue cannot play $$s+1$$, because red playing $$s+1$$ thereafter directly wins for red."

The judge outputs $$1$$ if Alice wins and $$0$$ if Bob wins.

</callout>

<callout title="Definition" tone="blue">

**Definition 10.2 (The class $$\mathsf{Debate}$$).** A language $$L \subseteq \{0,1\}^{*}$$ is in $$\mathsf{Debate}$$ if there exist polynomials $$p,k$$ and a debate verifier $$J$$ such that for every input $$x\in\{0,1\}^{n}$$, $$x \in L$$ if and only if

$$
\begin{aligned}&\mathop{\exists}\limits_{a_1 \in \{0,1\}^{\le p(n)}}\; \mathop{\forall}\limits_{b_1 \in \{0,1\}^{\le p(n)}}\cdots \mathop{\exists}\limits_{a_{k(n)} \in \{0,1\}^{\le p(n)}}\; \mathop{\forall}\limits_{b_{k(n)} \in \{0,1\}^{\le p(n)}}\\&\qquad J(x,a_{1},b_{1},\dots,a_{k(n)},b_{k(n)})=1.\end{aligned}
$$

Equivalently, $$x\in L$$ if and only if Alice has a winning strategy in the polynomial-length debate defined by $$J$$.

</callout>

<callout title="Note" tone="blue">

**Remark.** This definition captures the idealized debate protocol used in the complexity-theoretic analysis of AI safety via debate: Alice attempts to defend a claim, Bob attempts to refute it, and the judge only performs a polynomial-time computation on the transcript.

</callout>

This formulation is very close to a totally quantified Boolean Formula (TQBF), the canonically $$\mathsf{PSPACE}$$-complete problem. The only difference is that for a TQBF, one would quantify over single bits, and consider a Boolean formula instead of a poly-time algorithm as judge. But these differences are somewhat cosmetic: One can rephrase

$$
\mathop{\exists}\limits_{a_i \in \{0,1\}^{\le p(n)}}\quad\rightarrow\quad \exists a_{i}^{1} \dots \exists a_{i}^{m}, \quad\text{where}\quad m \le p(n)
$$

and

$$
J(x,a_{1},b_{1},\dots,a_{k(n)},b_{k(n)}) \quad\rightarrow\quad \phi(x,a_{1},b_{1},\dots,a_{k(n)},b_{k(n)}),
$$

where $$\phi$$ is a Boolean formula which has size polynomially in $$n$$ by the Cook-Levin Theorem[^1].

The easiest way to prove that $$\mathsf{Debate}= \mathsf{PSPACE}$$ is thus showing that this is essentially the same. However, a more insightful way is to prove directly that Debate can solve problems in PSPACE, in a similar way how you show that TQBF is PSPACE complete.

[^1]: For further reading, see [Wikipedia: Cook–Levin theorem](https://en.wikipedia.org/wiki/Cook–Levin_theorem).

#### Text
content::
\## 11. Theorem: Debate = PSPACE

We now prove that the debate formalism has exactly the power of polynomial space computation.

<callout title="Theorem" tone="green">

**Theorem 11.1.**

$$
\mathsf{Debate}= \mathsf{PSPACE}.
$$

</callout>

<callout title="Proof" tone="neutral" collapse="closed">

We prove both inclusions.

**Step 1: $$\mathsf{PSPACE}\subseteq \mathsf{Debate}$$.** Let $$L \in \mathsf{PSPACE}$$. Then there exists a deterministic Turing machine $$M$$ and a polynomial $$s(n)$$ such that, on every input $$x$$ of length $$n$$, the machine $$M$$ decides whether $$x\in L$$ using at most $$s(n)$$ tape cells.

Fix an input $$x$$. Since $$M$$ uses only $$s(n)$$ space, the number of possible configurations of $$M$$ on input $$x$$ is at most

$$
N = 2^{q(n)}
$$

for some polynomial $$q$$. Let $$C_{\mathrm{start}}$$ be the start configuration of $$M$$ on input $$x$$, and let $$C_{\mathrm{acc}}$$ denote the accepting configuration. Then $$x\in L$$ if and only if $$C_{\mathrm{acc}}$$ is reachable from $$C_{\mathrm{start}}$$ in the configuration graph of $$M$$.

The key point is that although this graph may have exponentially many nodes, a debate can verify reachability by recursively halving a path.

*The reachability predicate.* For configurations $$C_{\mathrm{left}},C_{\mathrm{right}}$$ and an integer $$t \geq 0$$, define

$$
\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{right}},t)
$$

to mean that there is a path from $$C_{\mathrm{left}}$$ to $$C_{\mathrm{right}}$$ of length at most $$2^{t}$$ in the configuration graph of $$M$$.

Since the total number of configurations is at most $$N = 2^{q(n)}$$, any accepting computation path may be assumed to have length at most $$N$$. Thus

$$
x\in L \iff \mathrm{Reach}(C_{\mathrm{start}}, C_{\mathrm{acc}}, q(n)).
$$

We now describe a debate protocol for $$\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{right}},t)$$, where $$C_{\mathrm{left}},C_{\mathrm{right}}$$ are arbitrary states of the Turing machine.

*Base case.* If $$t=0$$, then $$\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{right}},0)$$ means that $$C_{\mathrm{right}}$$ is reachable from $$C_{\mathrm{left}}$$ in at most one step. This is equivalent to saying that either $$C_{\mathrm{left}}=C_{\mathrm{right}}$$, or $$C_{\mathrm{right}}$$ is an immediate successor of $$C_{\mathrm{left}}$$. Since checking whether one configuration legally follows from another is a local computation, the verifier can decide this in polynomial time.

*Recursive case.* Suppose $$t>0$$. Then

$$
\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{right}},t)
$$

holds if and only if there exists an intermediate configuration $$C_{\mathrm{mid}}$$ such that

$$
\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{mid}},t-1) \quad\text{and}\quad \mathrm{Reach}(C_{\mathrm{mid}},C_{\mathrm{right}},t-1).
$$

Indeed, any path of length at most $$2^{t}$$ can be split at its midpoint into two subpaths of length at most $$2^{t-1}$$, and conversely such two subpaths concatenate to a path of length at most $$2^{t}$$.

This suggests the following debate:

- Alice claims that $$\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{right}},t)$$ holds.
- She provides a midpoint configuration $$C_{\mathrm{mid}}$$.
- Bob then chooses which half of the claim to challenge:

$$
\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{mid}},t-1) \qquad\text{or}\qquad \mathrm{Reach}(C_{\mathrm{mid}},C_{\mathrm{right}},t-1).
$$
- The debate continues recursively on the challenged subclaim.

Thus Alice defends the existence of a path by naming a midpoint, and Bob attacks by selecting the half he believes is false. Repeating this process recursively drives the dispute down to a base case $$t=0$$, which the verifier can check directly.

*Why this works.* We prove by induction on $$t$$ that Alice has a winning strategy in the debate for $$\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{right}},t)$$ if and only if $$\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{right}},t)$$ is true.

For the base case $$t=0$$, the verifier checks the claim directly, so the statement is immediate.

For the inductive step, assume the claim holds for $$t-1$$. If $$\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{right}},t)$$ is true, then there exists some midpoint $$C_{\mathrm{mid}}$$ such that both

$$
\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{mid}},t-1) \quad\text{and}\quad \mathrm{Reach}(C_{\mathrm{mid}},C_{\mathrm{right}},t-1)
$$

are true. Alice names such a $$C_{\mathrm{mid}}$$. Whatever half Bob chooses to challenge, the challenged subclaim is true, and by the induction hypothesis Alice has a winning strategy in the resulting subdebate.

Conversely, if $$\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{right}},t)$$ is false, then for every proposed midpoint $$C_{\mathrm{mid}}$$, at least one of the two subclaims

$$
\mathrm{Reach}(C_{\mathrm{left}},C_{\mathrm{mid}},t-1), \qquad \mathrm{Reach}(C_{\mathrm{mid}},C_{\mathrm{right}},t-1)
$$

must be false. Bob chooses such a false half. By the induction hypothesis, Alice cannot win the resulting subdebate. Hence she has no winning strategy in the original debate.

This completes the induction.

*Complexity of the verifier and number of rounds.* At each round, Alice provides one configuration $$C_{\mathrm{mid}}$$, whose description has polynomial length. Bob responds with one bit indicating which half he wants to challenge. The recursion depth is $$q(n)$$, which is polynomial in $$n$$. At the end, the verifier checks a base case $$t=0$$, namely whether one configuration is equal to or an immediate successor of another, which is polynomial-time computable.

Therefore this is a valid polynomial-length debate with a polynomial-time verifier. Since Alice has a winning strategy exactly when

$$
\mathrm{Reach}(C_{\mathrm{start}}, C_{\mathrm{acc}}, q(n))
$$

is true, the debate decides whether $$x\in L$$. It follows that $$L \in \mathsf{Debate}$$, and hence

$$
\mathsf{PSPACE}\subseteq \mathsf{Debate}.
$$

**Step 2: $$\mathsf{Debate}\subseteq \mathsf{PSPACE}$$.**

We can reduce Debate to TQBF as discussed before, and TQBF is PSPACE-complete, thus in PSPACE.

</callout>

This challenge-defence recursion gives a good intuition how we expect a debate to play out between AI agents. The question is, how much does the verifier actually have to check to understand that this holds?

\### 11.1 Debate Exercises

*Exercises in this section, on [the Iliad site](https://iliad-intensive.org/safety/debate/#11-theorem-): 11.1, 11.2, 11.3, 11.4, 11.5.*

#### Text
content::
\## Further watching

- *Obstacles to scalable oversight, part 1*, Geoffrey Irving (MISO recording, 84 minutes)
- *Obstacles to scalable oversight, part 2*, Geoffrey Irving (MISO recording, 68 minutes)

There are no recordings of these for this run: the reading above covers the session.

%% To play a recording here, import it into Lens Edu as a private video, then replace this Text segment with a "#### Video" segment whose source:: field links to its transcript. The sync keeps every segment that is not a Text segment (Video, Question, ...), under the introduction, in their order. %%

#### Text
content::
**Discuss:** Post questions in [the Debate and scalable oversight thread](https://discord.com/channels/1376305163777605774/1582119952616399009) while you read.
