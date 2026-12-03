---
id: 13d1fcbe-3110-453b-bff2-410a640f0e09
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a feel for how fast the compute used to train frontier AI models has been growing. This growth is one of the clearest measurable trends behind recent AI progress. Know the rough rate of growth and how it compares with older computing trends such as Moore's law. Be able to make the point that the growth comes mostly from spending far more on training, not only from better chips.

**What you'll be able to do:**
- When asked, give roughly how much frontier training compute has grown each year since 2010 (as of late 2026), and say how that compares with the trend before 2010.
- Given a growth rate stated in one of the **ways of stating the rate**, roughly convert it into the others and say whether it fits the trend.
- Given one of the **drivers of growth**, say in a sentence how it increases the compute used for training. When asked, say which drivers account for most of the growth.
- Given one of the **common confusions**, or a remark that makes the same mistake, say in a sentence or two what is wrong with it.

**Ways of stating the rate:**
- a multiple per year ("4–5x per year")
- a doubling time ("doubling every few months")
- orders of magnitude (OOMs) per year or per decade

**Drivers of growth:**
- better chips (more computation per chip and per dollar)
- more chips in each training cluster
- longer training runs
- larger budgets for training, which pay for more chips and longer runs

**Common confusions:**
- "Training compute grows because of Moore's law."
- "Chips keep getting better, so compute growth will continue at this pace even if spending stops rising."

%% Not covered here: what compute is and how it's measured ([[Compute]]); how more compute turns into capability, and whether scaling has stalled ([[Scaling laws]]); how better algorithms cut the compute needed ([[Algorithmic progress]]). %%

## Self-check
Could you say roughly how fast the compute used to train frontier models has grown, and where that growth comes from?
- Yes, the rough yearly rate and the main drivers. → mastered
- I know it has grown very fast, but not the rate or the drivers. → check
- Not really. → learn

## Requires
- [[Compute]]

## Helpful first

## Why it matters
%% Why this node, and why these parts: We're including this node because training compute is the most-cited measurable input to AI progress, and its rate of growth sits under many forecasts, timeline arguments and governance proposals, so learners need the rough number and a sense of what it means. The ways of stating the rate are included because people quote the same trend as multiples, doubling times or OOMs, and learners should be able to follow and check such claims. The drivers are included because the key fact is that most of the growth comes from spending (more chips, longer runs) rather than better hardware, which is what tells you the trend depends on continued investment; the two confusions are the usual ways people miss this. We left out what could slow the trend (power, chip supply, data, money), which the scope note doesn't name and which belongs to Arguments for long timelines, Data centers and energy and Scaling laws. %%

Many forecasts, timeline arguments and policy proposals rest on how fast training compute is growing. If you know the rough rate and what drives it, you can follow and check these claims, and you can see that the trend depends on companies continuing to spend more.

## Lenses
Read the compute section of the Our World in Data article for how fast training compute has grown, and the first Epoch link for what drives that growth. If you're not used to growth rates stated in orders of magnitude, add the Compute subsection of Situational Awareness. The last two links are optional: they give the current figures and the fuller analysis behind them.

- [[../Lenses/samborska-scaling-up-how-increasing-inputs-has-made-artificial-intelligence-more-capable|Scaling up: how increasing inputs has made artificial intelligence more capable (Our World in Data)]]: a chart-led overview of how training compute, data and model size have grown, from a doubling about every two years before 2010 to about every six months since, and how bigger budgets and cheaper, faster chips both feed it (January 2025, 10 min).
- [[../Lenses/ahead-i-from-gpt-4-to-agi-counting-the-ooms|From GPT-4 to AGI: Counting the OOMs (Situational Awareness)]]: Leopold Aschenbrenner on training compute growing about half an order of magnitude a year, roughly five times the pace of Moore's law, and why that comes mainly from investment rather than better chips; read only the "Compute" subsection (June 2024, 3 min).
- [[../Lenses/emberson-training-compute-growth-is-driven-by-larger-clusters-longer-training-and-better-hardware|Training compute growth is driven by larger clusters, longer training, and better hardware (Epoch AI)]]: splits frontier training compute growth since 2018 into more chips per cluster (the largest share), longer training runs and better hardware (about 1.4x a year), with budgets growing 2–3x a year behind the first two (January 2025, 5 min).
- [[../Lenses/epoch-ai-trends-in-ai|Trends in AI (Epoch AI)]]: the current headline figures, kept up to date: frontier training compute about 5x a year since 2020, training cost about 3.5x a year, and chip price-performance about 1.5x a year; read the compute, cost and hardware sections (updated November 2026, 5 min).
- [[../Lenses/sevilla-training-compute-of-frontier-ai-models-grows-by-4-5x-per-year|Training compute of frontier AI models grows by 4-5x per year (Epoch AI)]]: the fuller analysis behind the 4–5x figure, comparing notable, frontier and language models since 2010 and checking the trend against GPT-4 and Gemini; the opening summary gives the main figures, and the rest is for those who want the method (May 2024, 5 min for the summary, 20 min in full).

## Tests
#### Question: Open
id:: 494598f2-d4e7-4b4e-bb46-974923312d4c
content:: Roughly how fast has the compute used to train the largest AI models grown each year since about 2010, and how fast was it growing before 2010? Give a rough figure for each period, as a multiple per year or a doubling time. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: A rough rate since about 2010, by any one of: about 4–5x per year (accept 3–6x); doubling about every 5–6 months (accept 4–8 months); about 0.6–0.7 orders of magnitude per year. It doesn't count if the answer gives a Moore's-law-like rate (doubling every one to two years) for this period.
- 40: A rough rate before 2010, by any one of: doubling about every 1.5–2 years; about 1.4–1.6x per year; "about the pace of Moore's law" with a doubling time of one and a half to two years.

As of Epoch AI's trends page (updated 5 November 2026), training compute for frontier language models has grown about 5x per year since 2020 (doubling about every 5 months), and Epoch's 2024 analysis gives about 4–5x per year for notable and frontier models from 2010 to 2024. Before 2010 it doubled roughly every 20 months, in line with Moore's law (Sevilla et al. 2022).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Since 2010 about 4–5x a year, doubling every 5–6 months; before that it doubled roughly every two years, like Moore's law."

#### Question: Choice
id:: ce51a9a8-c855-4fae-8c22-d762d13756c1
content:: Between 2014 and 2024, by roughly what factor did the compute used to train the largest AI models of the day increase?
options::
- [x] About a million times
- About a hundred times
- About ten thousand times
- About a billion times
shuffle:: true

#### Question: Open
id:: 9138db33-c4ea-48d5-9bc8-991d828abf32
content:: A newsletter says the compute used to train frontier AI models is "growing by about 0.6 orders of magnitude a year". Roughly what multiple per year, and what doubling time, is that? Does it fit the measured trend for frontier models? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 30: The multiple per year: about 4x (accept 3.5–4.5x).
- 30: The doubling time: about 6 months (accept 5–7 months, or "about two doublings a year").
- 40: Yes, it fits: the measured trend is about 4–5x per year (about 0.6–0.7 orders of magnitude a year). It doesn't count if the answer says the figure is well above or below the trend.

As of Epoch AI's trends page (updated 5 November 2026), frontier language model training compute has grown about 5x per year (0.7 orders of magnitude) since 2020; Epoch's 2024 analysis gives 4–5x per year since 2010.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "10^0.6 is about 4, so roughly 4x a year, doubling about every 6 months; that matches the measured 4–5x a year."

#### Question: Open
id:: 68fcbe2e-a01c-4219-a5ff-ef398b14c317
content:: Someone says the compute used to train frontier AI models "doubles every year". Roughly what multiple per year, and how many orders of magnitude per decade, is that? Does it fit the trend for frontier models since 2010? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 20: The multiple per year: 2x.
- 30: Orders of magnitude per decade: about 3 (2^10 is about 1,000; accept 2.5–3.5).
- 50: It doesn't fit: it is far too slow. The trend is about 4–5x per year, about 6–7 orders of magnitude per decade (or doubling every 5–6 months). It doesn't count if the answer says the claim fits or is too fast.

As of Epoch AI's trends page (updated 5 November 2026), frontier language model training compute has grown about 5x per year since 2020; Epoch's 2024 analysis gives 4–5x per year from 2010 to 2024.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "That's 2x a year, about 3 orders of magnitude a decade. The real trend is 4–5x a year, about 6–7 orders of magnitude a decade, so it's far too slow."

#### Question: Choice
id:: aa92f7a9-e91e-4acd-98fe-dcf210a408cd
content:: Since 2018, which of these has added the most to the growth in compute used for frontier AI training runs?
options::
- [x] Using more chips in each training cluster
- Using faster, more efficient chips
- Running each training run for more days
- Keeping each chip busier during training
shuffle:: true

#### Question: Open
id:: 5e9d0fc4-f146-4b3f-9ab1-7ce060edde40
content:: Suppose a frontier AI developer can get no better chips this year than it had last year. Name two ways it could still train a model with several times more compute than its previous largest run, and say what both ways need. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: Two ways (30 each): use more chips in the training cluster (including spreading a run across more data centers); train for longer (more days or months). Using chips more efficiently doesn't count as one of the two, since it gives only small gains.
- 40: What both need: more money, by any one of: a bigger training budget; more investment or spending; buying or renting more chips or chip-hours. An answer that names only more power or energy, without cost, gets 20 for this element.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could use many more chips or run the training for longer; both cost more, so it needs a bigger budget."

#### Question: Open
id:: 2e2f2755-abdb-4f2c-b598-606c373f5ba2
content:: A colleague says: "Training compute grows so fast because of Moore's law: chips keep getting more powerful." How far does that explain the growth? Say roughly how much of the yearly growth in frontier training compute comes from better chips, and what accounts for any remainder. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Better chips explain only a small part, by any one of: about 1.4–1.5x per year (or doubling about every two years) out of a total of about 4–5x per year; about a quarter of the growth or less, measured in orders of magnitude; "a minority" or "a small part", with any rough figure. It doesn't count if the answer says better chips explain most of the growth.
- 50: Most of the remainder comes from spending more, by any one of: more chips in each training cluster; longer training runs; training budgets growing about 2–3x a year or more.

Epoch AI's decomposition (January 2025) credits more chips per cluster as the largest driver since 2018, with chip performance growing about 1.4x per year and longer training runs as the third factor; budgets grow about 2–3x a year. Its trends page (updated 5 November 2026) gives AI chip price-performance about 1.5x per year.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Only partly: better chips give about 1.4x a year out of 4–5x. Most of the rest comes from spending more on bigger clusters and longer runs."

#### Question: Choice
id:: 3d0de9b2-a237-42b3-b9e5-8a80f3ceeef7
content:: Suppose that from 2027 on, what frontier AI developers spend on their largest training runs stopped growing, while chips kept improving in performance per dollar at their recent rate. Roughly how fast would the compute used in the largest training runs then grow each year?
options::
- [x] About 1.5 times per year
- About 4–5 times per year
- About 2.5 times per year
- About 1.1 times per year
shuffle:: true
