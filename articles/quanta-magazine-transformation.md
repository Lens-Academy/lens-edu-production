---
title: "Mathematicians race to simplify AI proofs"
author:
  - "Konstantin Kakaes"
source_url: "https://www.quantamagazine.org/updates/transformation/"
published: 2026-11-05
created: 2026-12-01
accessed: 2026-12-01
llm-review:
  date: 2026-12-01
  model: "opus"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-01
    kind: "live"
description: "A weekly dispatch exploring the latest news in math and AI…"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

The OpenAI [proof dump](https://www.quantamagazine.org/update/167703/) in early October included a landmark result in number theory: a claimed proof that so-called “Landau-Siegel zeros” [do not exist](https://github.com/openai/math/blob/main/preprints/Uniform-exclusion-of-Landau-Siegel-zeros-October-1-2026/paper.pdf). It was overshadowed by the company’s [proof of the generalized quasi-Riemann hypothesis](https://www.quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019/), which automatically implied the nonexistence of these special zeros. But the Landau-Siegel zero result is significant in and of itself.

Mathematicians probe patterns in the prime numbers using the so-called zeta function. To then study patterns in how the primes interact with other numbers, they look at _L_-functions, which are generalizations of the zeta function. Both the Landau-Siegel and generalized quasi-Riemann problems are about particular _L_-functions that are important in number theory. In essence, Landau-Siegel is about how prime numbers behave. As [Andrew Granville](https://dms.umontreal.ca/~andrew/expository.php) of the University of Montreal put it, “What Siegel zeros say is, something crazy happens.”

The inputs to _L_-functions are complex numbers, each of which has two parts: a real part, and an imaginary one (a multiple of the square root of –1, which mathematicians call _i_). The generalized Riemann hypothesis posits that, with some trivial exceptions, these _L_-functions equal zero only when their input has a real part of 1/2. (The “quasi” version is less strict.)

If the generalized Riemann hypothesis turns out to be false, it would mean some other zeros might exist. The farther a would-be zero is from having a real part of 1/2, the bigger a disruption it would cause to how prime numbers are expected to behave. That’s where Landau-Siegel zeros come in. These are putative zeros that have an imaginary part of 0 and a real part very close to 1 (which is, in the context of this problem, very far away from 1/2). This makes these zeros particularly important.

Mathematicians have long known that the zeta function itself does not have Landau-Siegel zeros. But even though numerical checks made it seem unlikely, no one could rule out the possibility that certain other _L_-functions might. If such zeros existed, that fact could be used to prove many other important results — including the [twin primes conjecture](https://terrytao.wordpress.com/2015/08/26/heath-browns-theorem-on-prime-twins-and-siegel-zeroes/), which says that there are an infinite number of prime numbers that differ by 2 (such as 11 and 13, or 17 and 19). “If you have a Siegel zero, then other things fall into place in an unexpected way,” said Granville.

“It’s all moot now,” he added.

In the weeks since OpenAI released its proof that Landau-Siegel zeros do not exist, mathematicians [have been](https://arxiv.org/abs/2610.15483v1) [posting](https://arxiv.org/abs/2610.21099) ever-simpler versions of the result.

[One reformulation](https://hexagonmath.org/2610.00311?version=1), by [Ben Green](https://people.maths.ox.ac.uk/greenbj/) of the University of Oxford, is, as [Terence Tao wrote](https://terrytao.wordpress.com/2026/10/19/a-sketch-of-the-proof-of-non-existence-of-siegel-zeroes/), “particularly elegant.” Green obtained his proof through conversations with OpenAI’s Astra model, and demurs that “no human originality is claimed.” [Jacob Pescador](https://jacobpescador.github.io/ai-math/papers/landau-siegel-stepanov/v3/), [Kevin Barreto](https://x.com/acerfur/status/2112239827077026128), and [Roelof van Dijk](https://hexagonmath.org/2610.00409?version=2) have used both Astra and Anthropic’s Opus 5.5 to further tweak Green’s reformulation.

“I generally won’t read AI papers directly,” said [Bryce Kerr](https://www.unsw.edu.au/staff/bryce-kerr) of the University of New South Wales in Canberra, who assembled one of the other re-proofs of the Siegel result. “My process starts with asking AI to explain the new ideas or ‘big picture’ then I’ll try to fill in the details myself. If I get stuck I’ll go back to AI and ask it more questions. I guess it’s analogous to asking a human author to explain one of their papers.”

In place of the old races around priority, there appears to be an emerging competition to see who can devise the shortest, simplest proof. Barreto’s version weighs in at just three pages. “People are thinking I was trying to optimise for page count,” [wrote](https://x.com/AcerFur/status/2112270215778033940) Barreto, who is an undergraduate at the University of Cambridge. “I was trying to optimise for more elementary classical machinery, which so happened to shorten the proof as a consequence.”

Granville, who is 64 years old, said that for many number theorists of his generation, the Riemann hypothesis always seemed too daunting a goal. But he and others had spent decades trying and failing to prove that Landau-Siegel zeros don’t exist. “For me,” he said, seeing the proof, “it’s quite emotional, more so in some ways than the quasi-Riemann hypothesis, because it’s what I really tried to do.”

**In Other News**

Thirty-two mathematicians who met at Harvard’s Center for Mathematical Sciences and Applications published a report on [Math Research in the Age of AI](https://cmsa.fas.harvard.edu/aimathresearch_summit/). How research is done is changing so quickly, the report said, that math departments “may consider allowing research statements without any mention of future research plans” when reviewing potential promotions and new hires.

The Academy for the Mathematical Sciences, based in Cambridge, England, issued another report on how AI is [affecting both pure and applied math](https://www.acadmathsci.org.uk/wp-content/uploads/2026/10/Mathematical_Sciences_AI_AcadMathsSci_Oct2026_preprint_final.docx.pdf), systematically laying out AI opportunities, risks, and measures to mitigate those risks.

**From the _Quanta_ Archive**

In David Hilbert’s list of 23 problems for the 20th century, Number 10 asked if there was a way to tell if any polynomial equation with integer coefficients had integer solutions. In 1970, Yuri Matiyasevich showed that no such algorithm exists. But what happens when you allow solutions to be rational numbers? OpenAI [claims to have resolved](https://github.com/openai/math/blob/main/preprints/Hilberts-tenth-problem-over-the-rational-numbers-October-6-2026/main.pdf) this version of the problem, too. Joseph Howlett wrote about [generalizations of Hilbert’s 10th problem](https://www.quantamagazine.org/new-proofs-probe-the-limits-of-mathematical-truth-20250203/) in 2025. In 2021, Stephen Ornes wrote about Hilbert’s [related 13th problem](https://www.quantamagazine.org/mathematicians-resurrect-hilberts-13th-problem-20210114/). And Kevin Hartnett [wrote about patterns](https://www.quantamagazine.org/secret-link-uncovered-between-pure-math-and-physics-20171201/) in [rational solutions](https://www.quantamagazine.org/mathematicians-crack-the-cursed-curve-20171207/) to polynomial equations in 2017.
