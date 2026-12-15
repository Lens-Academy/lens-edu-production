---
title: "The AI Industrial Explosion — Part 1: Maximum growth rates with current production methods"
author:
  - "Damon Binder"
source_url: "https://defensesindepth.bio/ai-industrial-takeoff-part-1-maximum-growth-rates-with-current-technology/"
published: 2026-05-04
created: 2026-12-12
accessed: 2026-12-12
llm-review:
  date: 2026-12-12
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-12
    kind: "live"
description: "A blog focused on protecting humanity against biological threats and exploring the offense/defense balance of the physical world."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

How fast could an AI-driven economy grow? Most economists expect a few percentage points at best, comparable to previous general-purpose technologies ([Acemoglu (2024)](https://economics.mit.edu/sites/default/files/2024-04/The%20Simple%20Macroeconomics%20of%20AI.pdf)). Those closer to AI development tend to imagine something much more radical ([Shulman (2023)](https://www.dwarkesh.com/p/carl-shulman); [Davidson and Hadshar (2025)](https://newsletter.forethought.org/p/the-industrial-explosion)).

This series aims to ground growth rates in how physical production works. Once human labor is automated, the constraint on growth becomes the speed at which the economy’s physical capital can reproduce itself. Government input-output tables track the full supply chain of what it takes to produce every commodity in the economy, and we can use them to compute this self-reproduction rate directly.

In this post, I compute the maximum rate at which an autonomous AI economy could grow, once its production is concentrated in the sectors most important for self-replication. I take the conservative case for this calculation: full automation, but no other technological improvement. Using US input-output data, I find this economy could double in about a year, in line with other estimates that assume full automation ([Hanson (2001)](https://mason.gmu.edu/~rhanson/aigrow.pdf); [Trammell and Korinek (2023)](https://www.nber.org/papers/w31815); [Davidson and Hadshar (2025)](https://newsletter.forethought.org/p/the-industrial-explosion); [Epoch AI (2025)](https://epoch.ai/blog/announcing-gate)). This holds up even after accounting for resource depletion and construction lags. Some output goes to consumption rather than reinvestment, which slows things down, but even moderate savings rates imply doubling times around two years.

The growth rate computed here is the maximum sustainable rate for any economy using these production processes, whether it evolves from an existing economy or is built from scratch. It is also the growth rate that a rapidly growing economy will converge to in the long run, regardless of its starting composition.[^note-1] The present-day US economy is far from the fastest-growing composition, with too many services and consumer goods relative to mining and heavy manufacturing. In [Part 2](https://defensesindepth.bio/the-ai-industrial-explosion-part-2-transition-dynamics/) we will examine how rapidly the US could make this transition, while still assuming present-day manufacturing methods; we find this transition takes several years.

For someone who expects AI to enable rapid technological improvement on top of automation, this is a conservative lower bound. In future installments we will examine how these calculations change given technological improvements, and consider ways to place upper bounds on the growth rate.

Most economists predict that AI will add only a few percentage points to growth. If AI can fully automate the economy, these predictions are not just wrong but off by an order of magnitude. The physical capacity for rapid growth is there once labor is automated, and no combination of resource constraints or construction lags can close the gap. The standard economic prediction of slow growth is implicitly a prediction that full automation will not happen. That may be right, but it is a claim about technology rather than economics.

_This series grew out of a project initiated by Holden Karnofsky, with substantial earlier work by Constantin Arnscheidt and Adin Richards. I’m grateful for comments on this post and/or earlier iterations of the project from Holden, Constantin, Adin, Paul Christiano and Tom Davidson. Thanks also to Claude Opus 4.6 and 4.7 for help with all aspects of this project; in particular, the appendices were written with heavy AI assistance and are less polished than the main text._

_Revision 2026-05-09: recalibrated the robot and compute sectors to increase realism, moderately decreasing the growth rates._

_Revision 2026-10-02: corrected errors in how the input-output and capital tables were built, mainly in housing and government capital and in how goods are valued. Most growth rates change by less than 10%, and the conclusions are unchanged._

## If labor were free, the economy could grow very fast ^if-labor-were-free

Suppose every worker in the economy were replaced by free robots or AIs. Then the only constraint on growth is physical: how fast can the existing stock of factories, machines, and infrastructure produce more of itself?

Making steel requires iron ore, coal, and electricity; making machinery requires steel, electronics, and plastics; building a factory requires concrete, steel, and machinery. Government input-output tables track these physical relationships for every industry. Add how much equipment each industry needs and how fast it wears out, and we can compute the Von Neumann growth rate: the fastest rate at which the economy can grow if all output is reinvested.

We use US data for this: 401-sector [input-output tables](https://www.bea.gov/industry/input-output-accounts-data), sector-level capital stocks and depreciation from [BEA Fixed Assets](https://www.bea.gov/data/investment-fixed-assets), and [Census capacity utilization surveys](https://www.census.gov/programs-surveys/qpc.html). Any industrial economy has broadly similar manufacturing processes and should yield similar results. Appendix A gives more mathematical details, while Appendix B computes Von Neumann growth rates for other OECD countries and finds comparable results.

The growth rate depends on how fully existing equipment is utilized. We consider four benchmarks, from current operations to the theoretical maximum:

| Benchmark | Description | Growth rate (yr⁻¹) | Doubling time (yr) |
| --- | --- | --- | --- |
| Current | Actual operations as surveyed. | 0.66 | 1.0 |
| Full production | Plants run at full capacity within their existing shift schedules. No additional hours, just no idle machines during the hours already staffed. | 0.78 | 0.89 |
| Emergency | All plants move to 24/7 staffing, as in wartime mobilization. Still includes realistic downtime for maintenance, tool changes, and equipment cooling. | 0.81 | 0.85 |
| 168 hr/wk | Theoretical maximum: every plant runs every hour of every week. No downtime of any kind. | 1.41 | 0.49 |

A fully autonomous robot economy would probably operate somewhere between the emergency and 168 hr/wk benchmarks. Robots can perform maintenance and tool changes faster than human shift crews, and factories could be designed for continuous operation. But some downtime is unavoidable: equipment still needs to cool, cutting tools still wear out, and maintenance will still be required on occasion.

(BEA depreciation rates are estimated from observed asset retirement ages and are inherently time-based: a machine depreciates at the same annual rate regardless of how intensively it is used. The growth rates above treat depreciation this way. If depreciation instead scaled proportionally with output, growth rates at emergency utilization would be about 1.5 percentage points lower and the theoretical maximum about 8 points lower. Which assumption is more appropriate depends on the type of capital: structures, pipelines, and other passive capital degrade primarily through weathering and corrosion regardless of use, while equipment with moving parts wears down roughly in proportion to output. A large share of measured depreciation also reflects obsolescence rather than physical wear; since this analysis assumes no technological improvement, assets would not become obsolete.)

## AGI makes labor approximately free ^agi-makes-labor-approximately

The previous section assumed labor was literally free. In practice, AGI [^note-2] replaces labor with capital: physical labor with robots, intellectual labor with compute hardware.

Humanoid robots are the easiest case to analyze, because they substitute for human labor directly. The robot body require similar parts to cars: steel, aluminum, copper, plastics, and electronics. Currently they cost in the low hundreds of thousands of dollars, but they are produced at low volume with a lot of custom engineering. Tesla aims to produce its [Optimus robot](https://www.notateslaapp.com/news/3314/tesla-eyes-20k-price-target-for-optimus-extremely-fast-production-ramp) at scale for an eventual price below $20,000. Whether that specific target is realistic in the near term is unclear, but a mass-production cost below $100,000 seems plausible given manufacturing costs for cars.

A humanoid robot working close to full-time produces roughly $260,000 of value per year, based on a $30/hr labor rate over 8,760 hours. This is conservative, as it ignores benefits, breaks, management costs, and safety overhead that push the true cost of employing a human well above the wage rate. At a production cost of $30,000, the payback time is about 6 weeks.

Humanoid robots are probably not the most efficient way to automate physical work. For example, to automate delivery you’d be better off building autonomous vehicles instead of humanoid robot drivers. But we focus on humanoid robots as a conservative lower bound: we know sufficiently capable humanoid robots could replace humans. Current models may be lacking in dexterity and intelligence, but these problems would be straightforwardly solvable given advanced artificial intelligence.

Every automated worker, whether performing physical or cognitive labor, needs compute. The question is how much. A current-generation 8-GPU server delivers roughly 30 PFLOP/s at FP8 precision for about $275K in hardware. [Carlsmith (2020)](https://coefficientgiving.org/research/how-much-computational-power-does-it-take-to-match-the-human-brain/) estimates 1 PFLOP/s is plausibly sufficient to match human brain performance, with a plausible range spanning four orders of magnitude. This is a loose upper bound on what should be physically possible; presumably task-specific AI could (and on many tasks, already does) perform more compute-efficiently than humans.

In addition to the server hardware, a data center also requires building, cooling, power infrastructure, and networking — roughly 60% on top of the server price, making the full capital per server-equivalent about $425K. The model treats this entire $425K as capital held by the data center operator (the compute sector); user firms purchase compute services as a flow input from the operator, rather than holding data center capital themselves.

Workers only work around 2,000 hours per year, so replacing one only requires around 0.23 PFLOP/s of sustained compute. At Carlsmith’s median estimate, a single server replaces over a hundred workers, and the payback time is about a week.

Inference costs are falling rapidly for any given level of capability. Although this will plausibly continue once we have fully autonomous AI systems, I’m holding technology fixed. In practice, the effects are small: the free-labor column in the tables below shows that even if labor cost nothing, production of physical goods would still be bottlenecked by the expansion of physical capital, and that robot and compute costs only marginally decrease the optimal growth rate.

Adding robot and compute requirements to the input-output model lets us quantify how much the cost of replacing labor slows growth. Each sector gets additional inputs proportional to its labor share: compute services for all workers, plus robot bodies for physical workers. Robot operating energy is small (about 1 kW per robot) and enters each sector’s existing utilities demand. Data center electricity (about 12 kW per server) is an operating input of the compute sector itself.

We can now compute growth rates, including costs for robots and compute:

| Benchmark | Growth rate (yr⁻¹): Free | Growth rate (yr⁻¹): Central | Growth rate (yr⁻¹): 10× costs | Doubling time (yr): Free | Doubling time (yr): Central | Doubling time (yr): 10× costs |
| --- | --- | --- | --- | --- | --- | --- |
| **Current** | 0.66 | 0.62 | 0.37 | 1.0 | 1.1 | 1.9 |
| **Full production** | 0.78 | 0.73 | 0.44 | 0.89 | 0.95 | 1.6 |
| **Emergency** | 0.81 | 0.76 | 0.47 | 0.85 | 0.91 | 1.5 |
| **168 hr/wk** | 1.41 | 1.29 | 0.70 | 0.49 | 0.54 | 0.98 |

“Central” uses a $30K robot body and Carlsmith’s central compute estimate, while “10× costs” assumes the robot body is 10× as expensive and that replacing labor requires 10× as much compute. Even in the pessimistic case, the economy doubles in just under two years at current utilization.

In this balanced-growth economy, a handful of capital-goods sectors dominate output, because these are the sectors that are required heavily in manufacturing and construction. At central labor cost estimates:

| Sector | Current share | Growth share | Growth / Current |
| --- | --- | --- | --- |
| Construction | 4.6% | 22.6% | 4.9 |
| Machinery | 1.1% | 10.5% | 9.5 |
| Wholesale trade | 5.9% | 8.5% | 1.4 |
| Mining support | 0.3% | 4.7% | 15 |
| Primary metals | 0.6% | 4.0% | 6.2 |
| Motor vehicles | 1.7% | 3.9% | 2.3 |
| Fabricated metals | 1.0% | 4.6% | 4.6 |
| Electronics | 1.0% | 3.2% | 3.1 |
| Robot manufacturing | — | 1.6% | — |
| Data centers | — | 0.5% | — |

Wholesale trade appears because moving equipment and materials from their makers to their users is part of the cost of building capital. Mining support is mostly the drilling of oil and gas wells, which make up most of oil and gas extraction’s capital.

These shares are in current dollars and should not be taken too literally: relative prices would shift substantially as the economy rebalanced. The multiplier column is more informative, showing that a maximally-growing economy would be heavily weighted towards machinery, metal production, and other heavy industries relative to present.

## Resource extraction is unlikely to significantly slow growth ^resource-extraction-is-unlikely

The previous sections assumed constant capital intensity in every sector. In practice, rapid growth forces extraction into progressively worse deposits: lower ore grades, deeper wells, longer haul distances. We explore this effect by multiplying the capital intensity of mining sectors (oil & gas and mining) and recomputing the growth rate. At central labor cost estimates and emergency utilization, we find the growth rate is reduced from 0.764 yr⁻¹ to:

| Sector | Growth rate (yr⁻¹) at multiplier 2 | Growth rate (yr⁻¹) at multiplier 5 | Growth rate (yr⁻¹) at multiplier 10 | Growth rate (yr⁻¹) at multiplier 20 |
| --- | --- | --- | --- | --- |
| Oil & Gas | 0.667 | 0.488 | 0.336 | 0.195 |
| Coal mining | 0.760 | 0.750 | 0.732 | 0.699 |
| Other nonmetallic minerals | 0.758 | 0.742 | 0.716 | 0.672 |
| Cu/Ni/Pb/Zn mining | 0.762 | 0.756 | 0.746 | 0.728 |
| Fe/Au/Ag/other ore | 0.759 | 0.745 | 0.724 | 0.684 |
| **Combined** | **0.651** | **0.459** | **0.306** | **0.172** |

The “Combined” row is dominated by oil and gas, which is by far the largest mining sector by capital value. The big growth-rate reductions at high multipliers are driven by fossil fuel depletion costs rather than metal mining costs.

For mineral mining, [[#^c-1-minerals|Appendix C.1]] estimates capital intensity multipliers metal by metal. Copper, nickel, lead, and zinc face realistic multipliers of 2–3× over the first several economy doublings. Iron and other ores are closer to 1.5×. Reading off the table above, these imply a combined growth rate reduction of less than 0.01 yr⁻¹. But this is an overestimate: it assumes manufacturing processes continue to use the same materials, whereas there would be many opportunities to economize or substitute for a cheaper resource in practice.

Depletion of fossil fuels could pose a more substantial problem. Roughly half of all recoverable oil has already been extracted, and remaining reserves are becoming progressively more expensive to extract. Creating the capital stock required to increase the economy four-fold would largely exhaust oil reserves (the constraint is cumulative extraction to build capital, not just the flow rate of production; see [[#^c-2-fossil-fuels|Appendix C.2]] for the derivation). Coal is geologically unconstrained but burning it at scale would be catastrophic for the climate. These issues would likely necessitate a switch away from fossil fuels, which is modeled in [[#^c-3-electrification|Appendix C.3]]. A purely electrified grid grows materially slower than the fossil baseline, but the gap narrows with projected cost declines.

At emergency utilization with central labor costs, the Von Neumann growth rates under full electrification are:

| Technology | Growth rate (yr⁻¹) |
| --- | --- |
| Fossil baseline | 0.76 |
| Fossil + 5× oil & gas costs | 0.49 |
| Solar + 4hr battery (2030 costs) | 0.38 |
| Nuclear (2030 costs) | 0.41 |

The renewable options are slower than the fossil baseline. Solar with storage and nuclear are both slower than fossil fuels even after accounting for depletion costs, though the gap narrows with projected cost declines.

## Construction lags do not prevent rapid growth ^construction-lags-do-not

New capital takes time to become economically valuable. Commodities may take several months to be transported to economically useful locations, while factories and other structures may take years to become operational. The capital intensity values used in the previous sections already price in this waiting time at prevailing interest rates: a sector whose factories take two years to build will have higher measured capital per dollar of output because investors tie up funds during construction. For example, at a 5% cost of capital, a two-year lag adds about 10% to effective capital costs.

At Von Neumann growth rates, the opportunity cost of waiting is far larger. If the economy is growing at 0.8 yr⁻¹ (doubling in 10 months), capital committed to a two-year construction project foregoes more than a doubling of output while it sits as work-in-progress. We compute the self-consistent growth rate by inflating the capital requirement of each commodity by the additional opportunity cost of its production lag: the gap between the growth rate and the interest rate already embedded in measured costs. Since faster growth makes lags more costly, which in turn slows growth, the model converges to a fixed point below the zero-lag rate.

For simplicity, we split capital into construction commodities and everything else, allowing these two to have different lags. At central labor cost estimates and emergency utilization, we find:

| Equipment lag | Structure lag 0 yr | Structure lag 0.25 yr | Structure lag 0.50 yr | Structure lag 1.00 yr | Structure lag 2.00 yr |
| --- | --- | --- | --- | --- | --- |
| **0 yr** | 0.76 | 0.71 | 0.66 | 0.58 | 0.47 |
| **0.10 yr** | 0.73 | 0.68 | 0.64 | 0.57 | 0.47 |
| **0.25 yr** | 0.69 | 0.65 | 0.61 | 0.55 | 0.46 |
| **0.50 yr** | 0.63 | 0.60 | 0.57 | 0.52 | 0.45 |

The table is, coincidentally, nearly symmetric, because construction and non-construction capital have roughly equal weight along the optimal growth trajectory.

How large are realistic lags? For commodities and equipment, average lags of several weeks to months seem reasonable to account for transport time, installation, and commissioning.

Construction lags matter more and are harder to compress. Current best practice for large industrial facilities is about six months of construction (for example, [Tesla’s Shanghai Gigafactory](https://www.bloomberg.com/news/articles/2019-10-23/elon-musk-opened-tesla-s-shanghai-gigafactory-in-just-168-days) was built in 168 days), though most factories take one to two years. Equipment lead times range from weeks for standard machinery to over a year for specialized items. A robot economy with 24/7 construction crews and AI-optimized logistics could plausibly compress structure timelines to three to six months.

The effective lag is roughly half the construction time, because capital is committed incrementally over the build: if a factory takes six months to complete, the first materials are tied up for six months but the last are installed just before completion, so on average each unit of capital waits about three months. At three-to-six-month construction timelines, effective lags are roughly two to three months.

## Consumption does not preclude rapid growth ^consumption-does-not-preclude

The growth rates above assume all output is reinvested. In practice, people consume. With [isoelastic utility](https://en.wikipedia.org/wiki/Isoelastic_utility) and discount rate $\rho$, the Ramsey optimal growth rate is

$$
\lambda = (\lambda^\ast - \rho)/\gamma
$$

where $\lambda^\ast$ is the Von Neumann growth rate and $\gamma$ the elasticity of marginal utility. In a stable environment $\rho$ is small relative to $\lambda^\ast$ and the savings rate reduces to approximately $1/\gamma$. But rapid growth driven by autonomous AI may not be a stable environment: if existential risk, political instability, or the probability of catastrophic disruption is high, $\rho$ could be large enough to matter.

Estimates of $\gamma$ relevant to a deterministic growth problem (where only intertemporal substitution matters, not risk aversion; see [Elminejad, Havránek, and Irsova (2025)](https://onlinelibrary.wiley.com/doi/full/10.1111/joes.12689) for a review) range from about 1 to 2. [Chetty (2006)](https://www.aeaweb.org/articles?id=10.1257/aer.96.5.1821) finds $\gamma \approx 1$ from labor supply elasticities and argues $\gamma > 2$ is difficult to justify. [Drupp et al. (2018)](https://www.aeaweb.org/articles?id=10.1257/pol.20160240) survey 200+ economists on calibrating Ramsey models and find a modal response of 1 and a mean of 1.35.

The Ramsey model describes a single planner choosing for an isolated economy. In practice, firms compete for market share, countries compete for geopolitical power, and individuals compete for position. When returns on capital are high, any of these actors can compound past less aggressive investors in a few years. For example, if two countries start at equal size with 0.80 yr⁻¹ growth rates but one saves everything and the other saves 50%, then after 2 years the former will have twice the production of the latter.

## Summary ^summary

The table below shows growth rates as each model element is added, across four capacity utilization benchmarks:

| Growth rate (yr⁻¹) w/utilization: | Current | Full capacity | Emergency | 168 hr/wk |
| --- | --- | --- | --- | --- |
| Free labor | 0.66 | 0.78 | 0.81 | 1.41 |
| \+ labor costs | 0.62 | 0.73 | 0.76 | 1.29 |
| \+ 2× mining, fossil fuel costs | 0.53 | 0.63 | 0.65 | 1.22 |
| \+ lags | 0.47 | 0.55 | 0.56 | 0.93 |
| Ramsey savings | 0.25 | 0.30 | 0.31 | 0.55 |

Labor costs assume a $30K robot body and Carlsmith’s central estimate for data center compute. The 2× mining multiplier accounts for declining ore grade and the need to replace fossil fuels with a more capital-intensive renewable grid. Average lags are assumed to be 1 month for equipment and 6 months for structures. With these assumptions, the Von Neumann growth rate is 0.56 yr⁻¹ at emergency utilization and 0.93 yr⁻¹ at full 168 hr/wk utilization, corresponding to doubling times of 1.2 years and 9 months respectively. An autonomous robot economy would probably be doubling somewhere in between.

The actual growth rate will be lower because some output goes to consumption. How much lower is uncertain, for the reasons discussed above. As an illustration, Ramsey savings with $\rho = 10\%$ and $\gamma = 1.5$ give growth rates of 0.31 yr⁻¹ at emergency utilization and 0.55 yr⁻¹ at 168 hr/wk, or doubling times of about 2.2 years and 1.3 years, respectively. None of this includes technological improvement of any kind beyond that required to automate human labor.

<callout title="Appendix" collapse="closed">

## Appendix A: The input-output formulation ^appendix-a-the-input-output

## A.1 The material-balance identity ^a-1-the-material-balance

The basic idea of input-output analysis is to break the economy into a number of sectors and then ask: how much does each sector produce, and where do those goods go? We represent the output of each sector as a vector $y$, where $y_i$ is the output of sector $i$.

In principle, you could have one sector for every distinct good in the economy and track outputs in physical units — tons of steel, kilowatt-hours of electricity, number of trucks. In practice, tracking the millions of products produced each year is unrealistic, so we aggregate them into sectors. The aggregation is usually done in terms of dollars, so $y_i$ is measured in dollars per year.

Every unit of output goes to one of a few uses:

-   **Intermediate inputs.** Goods used up in producing other goods. For example, steel is consumed to make a car, and electricity is consumed to smelt the steel.
-   **New capital formation.** Goods installed as productive equipment. For example, a lathe bolted to a factory floor.
-   **Depreciation replacement.** Replacing capital that has worn out. For example, a new truck replacing a retired one.
-   **Household consumption.** Goods consumed by people rather than by industry. For example, food bought at a grocery store.
-   **Exports.** Goods sold abroad rather than used domestically. For example, cars shipped to Europe. We assume a closed economy, so exports are zero throughout.

Mathematically, we write this as

$$
y = Ay + B\dot{y} + \Delta y + c + e,
$$

where:

-   $A_{ij}$ is the dollars of good $i$ consumed per dollar of sector $j$’s output. For example, the entry for (steel, auto manufacturing) gives how many dollars of steel go into each dollar of cars produced.
-   $B_{ij}$ is the dollar stock of capital good $i$ required per dollar of sector $j$’s annual output. A sector growing at rate $\dot{y}_j$ needs $B_{ij}$ units of good $i$ per unit of new capacity, so $B\dot{y}$ gives the total flow of goods into new capital.
-   $\Delta_{ij}$ is the per-year depreciation replacement flow. This is constructed by combining $B$ with per-good depreciation rates $\delta_i$, which vary by asset class (vehicles wear out faster than buildings), so $\Delta \neq \delta B$ for any single scalar $\delta$.
-   $c$ is household consumption. In the balanced-growth calculation, $c$ is set to zero (all output reinvested) or to a small fixed share of output (Ramsey savings).
-   $e$ is exports. We assume a closed economy, so $e = 0$ throughout.

## A.2 The balanced-growth path and the Perron eigenvalue ^a-2-the-balanced-growth

We want to find the fastest rate at which the economy can grow. If we set $c = 0$ and $e = 0$ — reinvesting all output and ignoring trade — then we can rearrange the material balance into a dynamical system:

$$
B\dot{y} = (I - A - \Delta)\, y.
$$

We want the fastest-growing solution. It turns out this is a balanced-growth path, where every sector grows at the same constant rate $\lambda^\ast$:

$$
y(t) = y^\ast e^{\lambda^\ast t}.
$$

Here $y^\ast$ is a fixed vector giving the relative size of each sector. We substitute this into the material balance to get a generalized eigenvalue problem:

$$
(I - A - \Delta)\, y^\ast = \lambda^\ast B\, y^\ast.
$$

By the [Perron-Frobenius theorem](https://en.wikipedia.org/wiki/Perron%E2%80%93Frobenius_theorem), this has a unique largest eigenvalue $\lambda^\ast > 0$ with a strictly positive eigenvector $y^\ast$. The eigenvalue $\lambda^\ast$ is the maximum growth rate, and $y^\ast$ is the unique sectoral composition that can sustain it — the Von Neumann ray, following [von Neumann (1945)](https://academic.oup.com/restud/article-abstract/13/1/1/1569841) and the [Leontief (1951)](https://en.wikipedia.org/wiki/Input%E2%80%93output_model) input-output tradition.

## A.3 Construction lags ^a-3-construction-lags

In the material-balance equation, capital goods are treated as installed instantaneously: a dollar of commodity $i$ produced at time $t$ enters the capital stock at time $t$. In reality, capital takes time to be transported, installed, and commissioned. A factory building delivered at time $t$ was started at time $t - \tau$, where $\tau$ is the construction time. During those $\tau$ years the materials sit as work-in-progress, contributing nothing to current output.

We model this as a pure delay on the commodity being produced: the production lag $\tau_i$ is a property of commodity $i$, not of the industry $j$ that uses it. A factory building takes the same time to construct whether it goes to a chemicals plant or an electronics plant. A unit of commodity $i$ produced at time $t$ enters service at time $t + \tau_i$, so the material balance becomes

$$
y_i(t) = \sum_j A_{ij}\, y_j(t) + \sum_j B_{ij}\, \dot y_j(t + \tau_i) + \sum_j \Delta_{ij}\, y_j(t + \tau_i) + c_i(t).
$$

On a balanced-growth path $y(t) = y^\ast e^{\lambda^\ast t}$ we can expand:

$$
\dot y_j(t + \tau_i) = \lambda^\ast e^{\lambda^\ast \tau_i} y^\ast_j e^{\lambda^\ast t}, \qquad y_j(t + \tau_i) = e^{\lambda^\ast \tau_i} y^\ast_j e^{\lambda^\ast t},
$$

and so defining $T = \mathrm{diag}(\tau_1, \ldots, \tau_n)$, the eigenvalue problem becomes

$$
(I - A)\, y^\ast = e^{\lambda^\ast T}\, (\lambda^\ast B + \Delta)\, y^\ast,
$$

which is a fixed-point problem in $\lambda^\ast$ rather than a linear eigenvalue problem: the matrix on the right depends on the eigenvalue itself. We solve it by iteration: guess $\lambda^\ast$, build $e^{\lambda^\ast T} B$ and $e^{\lambda^\ast T} \Delta$, solve the resulting Perron problem for an updated $\lambda^\ast$, and repeat to convergence.

In practice we use two lag values: $\tau_S$ for construction commodities (NAICS 23, structures and buildings — about half of capital along the growth path) and $\tau_E$ for everything else. So $T$ is a binary diagonal with entries $\tau_S$ on construction rows and $\tau_E$ elsewhere.

The construction lag enters as the opportunity cost over and above the prevailing interest rate $r$, which is already embedded in measured capital intensities $k_j$. The inflation factor should therefore be $e^{(\lambda^\ast - r) \tau_i}$, not $e^{\lambda^\ast \tau_i}$, so that when $\lambda^\ast = r$ the lag does not bind. In practice the Von Neumann growth rate is so much higher than the real interest rate that this makes little difference; we include it with $r = 0.05$.

## A.4 Data sources ^a-4-data-sources

### The intermediate-input matrix A ^the-intermediate-input-matrix-a

We use the 2017 vintage of the BEA [input-output tables](https://www.bea.gov/industry/input-output-accounts-data) at the detail level, at producers’ prices and before redefinitions, meaning each establishment’s output is counted in its own industry, which is how BEA also reports capital stocks. The Use table records how many dollars of each commodity each industry consumed as an intermediate input in a given year. The Make table records how much of each commodity each industry produced, since many industries make more than one product.

We combine them into a square industry-by-industry matrix in the standard way, assuming each commodity is supplied by the industries that make it in proportion to their shares of its production. Let $U_{ij}$ be the dollars of commodity $i$ used by industry $j$, $W_{ki}$ the share of commodity $i$ made by industry $k$, and $x_j$ industry $j$’s total output. Then

$$
A = W U\, \mathrm{diag}(x)^{-1},
$$

so $A_{kj}$ is the dollars of industry $k$’s output consumed per dollar of industry $j$’s output, across 401 industries. This is the standard Leontief construction: A captures the recipe for producing each good in terms of every other good.

About 1% of intermediate inputs are goods no US industry makes: imports with no domestic counterpart, such as coffee, and used goods. Since the model is a closed economy, we spread each industry’s purchases of these over its other inputs in proportion.

### The capital-requirements matrix B ^the-capital-requirements-matrix-b

The capital matrix $B_{ij}$ records how many dollars of commodity $i$ are embodied as productive capital per dollar of output of industry $j$. Building $B$ requires two ingredients: the capital intensity of each industry (how much PP&E per dollar of output) and the commodity composition of that capital (what the PP&E is made of).

Capital intensity $k_j$ comes from the BEA [Fixed Assets tables](https://www.bea.gov/data/investment-fixed-assets), which report current-cost net stock of private fixed assets by industry. The Fixed Assets data cover about 70 industries, coarser than the detail IO tables, so each detail sector inherits the capital intensity of its Fixed Assets industry. We compute $k_j = K_j / x_j$, where $K_j$ is that industry’s equipment and structures net stock and $x_j$ its gross output.

For the commodity composition of capital, we use the BEA [Detailed Nonresidential Fixed Assets](https://apps.bea.gov/national/FA2004/Details/Index.html) tables, which break each industry’s capital stock into roughly 60 asset types — specific categories of equipment (metalworking machinery, computers, trucks, electrical transmission equipment) and structures (manufacturing buildings, commercial warehouses, utility infrastructure). We map each asset type to the IO commodity that produces it using a concordance between BEA asset codes and the detail commodity classification. For example, asset code ET11 (light trucks) maps to commodity 336112 (light trucks and utility vehicles), and asset code EP1A (mainframe computers) maps to commodity 334111 (electronic computers). Where several industries make an asset, it is split among them by investment. Equipment is valued at producers’ prices, with the cost of distributing it booked to wholesale, retail, and transportation.

For a given industry $j$ with capital intensity $k_j$, the share of its capital stock in each asset type determines how much of each commodity is embodied as capital per dollar of output. Concretely, if industry $j$ has fraction $s_a$ of its capital in asset type $a$, and asset $a$ maps to commodity $i$, then $B_{ij} = k_j \cdot s_a$. Housing, which the detailed nonresidential tables omit, holds the residential structures in the Fixed Assets totals for real estate.

### The depreciation matrix $\Delta$ ^the-depreciation-matrix-delta

The depreciation matrix $\Delta_{ij}$ records the annual depreciation replacement requirement: how many dollars of commodity $i$ must be produced each year just to replace the capital wearing out in industry $j$, per dollar of $j$’s output. It has the same structure as $B$ but applies asset-type-level depreciation rates rather than a single blended rate.

Depreciation comes from the same detailed Fixed Assets tables, which report each industry’s depreciation by asset type. Equipment typically depreciates at 10–20% per year; structures at 2–4% per year. For industry $j$ with fraction $s_a$ of capital in asset type $a$ at depreciation rate $\delta_a$:

$$
\Delta_{ij} = k_j \cdot s_a \cdot \delta_a.
$$

This asset-level treatment matters because different industries have very different equipment-to-structures ratios. Utilities have most of their capital in long-lived structures (power plants, transmission lines) with depreciation rates around 3%, while electronics manufacturing has most of its capital in short-lived equipment with depreciation rates above 15%. A single blended depreciation rate per industry would miss this distinction.

### Government infrastructure ^government-infrastructure

Private fixed assets omit public capital that private industry depends on. We take it from BEA’s government fixed-asset tables, by type:

-   Government enterprises — public power, water and sewer, and transit — hold their own structures and equipment, as private industries do. General government industries hold the remaining government capital.
-   Highways and streets are shared. We allocate the share used by commercial traffic to industries in proportion to the road vehicles they own, and leave out the roughly 72% of highway miles driven by households.

With these additions, the capital stock in the model is about $53T.

### Capacity utilization ^capacity-utilization

The baseline model uses current capital productivity — how much output each industry actually produces per dollar of installed capital. But most plants do not run at full capacity. A factory might operate one shift per day, five days a week, producing well below what its installed equipment could deliver if run continuously.

We use data from the Census Bureau’s [Quarterly Survey of Plant Capacity](https://www.census.gov/programs-surveys/qpc.html) (QPC), which reports two utilization benchmarks for manufacturing industries:

-   Full-production utilization: the fraction of capacity at which the plant could operate sustainably under normal market conditions, with the maximum practical level of inputs. This closes the gap between current output and what the existing shift schedule and equipment could deliver without extending hours.
-   Emergency utilization: the maximum output achievable during an emergency, with all constraints on hours and scheduling removed. This corresponds to wartime-style 24/7 operations, still including realistic downtime for maintenance.

The QPC also reports average weekly plant hours, which we use to compute a third benchmark: 168 hr/wk utilization, the theoretical maximum if every plant ran every hour of every week with no downtime at all.

For non-manufacturing sectors (mining, utilities, construction), the QPC does not apply. We supplement with Federal Reserve G.17 capacity utilization data (mining at 85%, utilities at 73%) and BLS Current Employment Statistics on average weekly hours (mining 46 hrs/wk, utilities 140 hrs/wk effective plant hours, construction 40 hrs/wk).

Utilization enters the model by scaling the capital matrices. A sector running at utilization multiplier $m_j$ produces $m_j$ times its baseline output from the same capital stock, so the effective capital requirement per unit of output divides by $m_j$:

$$
B^{\text{adj}}_{ij} = B_{ij} / m_j, \qquad \Delta^{\text{adj}}_{ij} = \Delta_{ij} / m_j.
$$

The intermediate-input matrix $A$ is unchanged: a ton of steel still requires the same physical inputs regardless of how many hours per week the mill runs.

### Robot and compute sectors ^robot-and-compute-sectors

To model the cost of replacing labor, we extend the 401-sector system by two additional sectors, robots and compute, producing a 403-sector system. These sectors are entered asymmetrically because the markets they represent are structurally different: a robot is a durable capital good purchased and operated by user firms, while compute is a flow service sold by data center operators to user firms.

The robot sector manufactures mechanical robot bodies without onboard compute. Each user sector that needs physical labor buys robot bodies, holds them as capital, and pays the electricity to run them. The compute sector is a data center operator. The AI brain that controls a robot — and the AI replacing every other worker — runs in a data center. User sectors do not own data center capital; they buy compute services as a flow input from the operator, who holds the capital and pays the electricity.

Each original sector j acquires additional input requirements proportional to its labor share $l_j$. The labor share is split into a physical fraction $\phi_j$ and an intellectual fraction $1 - \phi_j$. The physical-labor fractions come from BLS Current Employment Statistics, specifically the ratio of production and nonsupervisory employees to total employees by industry. All workers need data center compute for their AI brain; physical workers additionally need a robot body. Per dollar of output of sector $j$:

$$
B_{\text{robot},\, j} = \theta_{\text{phys}} \cdot \phi_j \cdot l_j, \qquad A_{\text{compute},\, j} = \frac{\theta_{\text{int}}}{k_{\text{compute}}} \cdot l_j,
$$

where $\theta_{\text{phys}}$ is robot body capital per dollar of physical labor replaced (central estimate 0.10, from a ~$30K body replacing ~4 FTEs at ~$70K/yr), $\theta_{\text{int}}$ is data center capital per dollar of labor replaced (central estimate 0.05, from $425K full DC capital per 8-GPU H100 server divided by 130 workers replaced at $70K/yr), and $k_{\text{compute}} = 3.0$ is the data center operator’s capital-output ratio (from $425K capital per server divided by ~$140K/yr cloud-rental revenue at $2.50/H100/hr × 80% utilization). The form $\theta_{\text{int}} / k_{\text{compute}}$ converts data center capital per dollar of labor replaced into the corresponding flow rate of compute services bought per year.

The robot and compute sectors need their own intermediate inputs and capital. The robot sector’s A column is a weighted average of proxy manufacturing sectors: machinery (40%), electronics (30%), motor vehicles (20%), and electrical equipment (10%). Its B column uses the car factory proxy (BEA sector 3361MV — motor vehicle manufacturing), reflecting the similar physical plant required for assembling mechanical bodies. Robot operating energy enters as additional demand on the utilities row of A for each original sector: a robot draws about 1 kW, which at 4 FTEs per robot and $70K/yr per FTE is about $0.0014 per dollar of physical labor replaced per year.

The compute sector’s A column is taken from BEA detail sector 518200 (Data processing, hosting, and related services), which captures the full operating recipe of a data center operator — advertising, real estate, computer services, and others — totaling about 45% of revenue. We override the electricity entry to 3.8% of revenue (reflecting AI hyperscale; BEA’s 0.8% averages traditional data processing). The remaining service inputs survive post-AGI: data centers still consume them, and the sectors that produce them are themselves automated via the same labor-replacement extension. The compute sector’s B column reflects the AI data center capital mix: roughly 49% semiconductors, 10% electrical equipment, 7% construction, 7% machinery, with the remainder spread across other categories.

## Appendix B: Von Neumann growth rates are similar across industrial economies ^appendix-b-von-neumann

The main analysis uses US data — BEA input-output tables at 401-sector detail and BEA Fixed Assets capital stocks. A natural concern is whether the results are US-specific: perhaps the US IO structure is unusually favorable for self-reproduction, and other industrial economies would yield substantially different growth rates. This appendix checks the robustness of the $\lambda^\ast \approx 0.6 – 0.7$ yr⁻¹ result across 18 OECD countries.

We compute free-labor Von Neumann growth rates using [OECD Inter-Country Input-Output tables (2023 edition)](https://www.oecd.org/en/data/datasets/inter-country-input-output-tables.html) at the 45-sector ISIC Rev 4 classification (2018 data year) combined with sector-level net capital stocks and depreciation from the [OECD STAN database](https://www.oecd.org/en/data/datasets/structural-analysis-database.html). The methodology follows the formulation in Appendix A but differs in three respects: (1) 45 sectors rather than 401, (2) STAN capital-stock data rather than BEA Fixed Assets, and (3) investment composition from GFCF final demand rather than detailed asset-by-industry tables.

| Country | $\lambda^\ast$ (yr⁻¹) | Doubling time (yr) | Avg k |
| --- | --- | --- | --- |
| Germany | 0.39 | 1.8 | 1.91 |
| Austria | 0.44 | 1.6 | 2.13 |
| Italy | 0.45 | 1.5 | 1.79 |
| Norway | 0.45 | 1.5 | 1.82 |
| Sweden | 0.49 | 1.4 | 1.64 |
| Japan | 0.50 | 1.4 | 1.73 |
| Greece | 0.51 | 1.4 | 1.76 |
| Czechia | 0.52 | 1.3 | 1.64 |
| Denmark | 0.53 | 1.3 | 1.71 |
| **United States** | **0.54** | **1.3** | **1.53** |
| Slovakia | 0.59 | 1.2 | 1.83 |
| Belgium | 0.64 | 1.1 | 1.33 |
| Netherlands | 0.64 | 1.1 | 1.40 |
| New Zealand | 0.64 | 1.1 | 1.35 |
| Finland | 0.66 | 1.0 | 1.69 |
| France | 0.68 | 1.0 | 1.80 |
| United Kingdom\* | 0.92 | 0.8 | 1.13 |
| Ireland\* | 1.14 | 0.6 | 1.11 |
| **Mean (excl. outliers)** | **0.54** | **1.3** | **1.69** |

Ireland’s result is an artifact of multinational profit-shifting, which inflates measured output relative to physical capital actually located in Ireland. The United Kingdom’s result also appears anomalously high due to a data-quality issue in the underlying capital-stock series. Both are excluded from the median.

The OECD 45-sector model systematically understates $\lambda^\ast$ relative to the BEA 401-sector model. For the US, the OECD model gives 0.54 yr⁻¹ versus 0.66 yr⁻¹ from BEA — about 18% lower. The gap arises because aggregation into 45 sectors averages together high-$k$ and low-$k$ sub-industries, losing within-sector heterogeneity. Finer-grained IO tables would likely push the international results upward by a similar factor, placing the typical OECD economy closer to 0.6 yr⁻¹.

## Appendix C: Resource extraction ^appendix-c-resource-extraction

## C.1 Minerals ^c-1-minerals

This appendix estimates how much mining capital intensity would increase if the economy were 2x, 5x, or 10x its current size, assuming extraction scales proportionally.

### The grade-cost scaling law ^the-grade-cost-scaling-law

Energy and capital per tonne of metal scale roughly as an inverse power of ore grade, because lower grades mean processing more rock.

Mining has two stages. Mining and milling produces a concentrate at a standardized grade (e.g. 30% Cu for copper, 65% Fe for iron pellets). Smelting and refining processes the concentrate into metal. Smelting costs do not depend on ore grade, because the concentrate is the same regardless. Mining costs scale as roughly $1/\text{grade}$: halving the ore grade means processing twice the rock.

Two empirical results bracket this estimate. [Fizaine and Court (2015)](https://hal.science/hal-01170989) regressed energy cost of extraction against ore grade across 34 metals and found a full-supply-chain exponent of -0.60, shallower than $1/\text{grade}$ because smelting dilutes the mining-specific effect. [Koppelaar and Koppelaar (2016)](https://link.springer.com/article/10.1007/s41247-016-0012-x) found that for mining and milling alone, the relationship is steeper: roughly $\text{grade}^{-2}$ to $\text{grade}^{-3}$, because lower grades also require finer particle sizes to liberate the mineral. We use $1/\text{grade}$ as the basis for scaling below. It is intermediate between the two results and has the cleanest physical justification.

### Skinner’s mineralogical barrier ^skinners-mineralogical-barrier

For geochemically scarce metals (Cu, Ni, Co, Zn, Sn, Pb, Au, Ag, PGMs), [Skinner (1976)](https://www.osti.gov/biblio/7264160) argued that crustal concentrations are bimodal. Metals exist either concentrated in discrete ore minerals (sulfides, oxides) at grades from roughly 0.1% up, or dispersed as atomic substitutions in common silicate minerals at average crustal abundance, with relatively little material in between.

Above the barrier, metals form distinct mineral grains that can be physically separated by flotation or gravity. Below it, metal atoms are locked in silicate crystal lattices, and liberation requires complete chemical destruction of the host rock. Energy costs jump by an estimated 100-1,000x.

For geochemically abundant metals (Fe, Al, Si, Mg, Ti, Mn), the distribution is unimodal and there is no barrier. For copper, the barrier is thought to lie around 0.1% Cu.

### Iron ^iron

Iron ore grades are 30-65% Fe, reserves are 190 Gt of crude ore (88 Gt Fe content) against 2.5 Gt/yr extraction ([USGS MCS (2025)](https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-iron-ore.pdf)), and resources exceed 800 Gt. The grade difference between best and worst iron ores is only about 2x (30% vs 65% Fe), so even at 10x extraction the capital intensity increase is at most 1.4x. Iron is geologically unconstrained at any plausible scaling factor.

### Aluminum (bauxite) ^aluminum-bauxite

Aluminum is the most abundant metal in the crust at roughly 8% by mass. Reserves are 29 Gt, resources 55-75 Gt, against roughly 450 Mt/yr extraction ([USGS MCS (2025)](https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-bauxite-alumina.pdf)). The USGS notes that most aluminum-producing countries have “essentially inexhaustible subeconomic resources” in clays, anorthosite, and coal fly ash. The binding constraint on aluminum is smelting energy (roughly 15 MWh per tonne of metal via Hall-Heroult), not geology. Grade decline in bauxite is modest even at scale.

### Copper ^copper

Copper is the metal where grade decline matters most. Average mined grades have fallen from roughly 2% Cu in 1900 to roughly 0.5% today. Current production is roughly 23 Mt/yr of contained copper. Reserves are 980 Mt, identified resources roughly 2.1 Bt, and total resources (including undiscovered) estimated at 5-6 Bt ([USGS MCS (2026)](https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-copper.pdf); [Singer (2017)](https://doi.org/10.1016/j.oregeorev.2017.02.022)).

The grade-tonnage relationship for copper is well characterized. [Gerst (2008)](https://pubs.geoscienceworld.org/segweb/economicgeology/article-abstract/103/3/615/127978/Revisiting-the-Cumulative-Grade-Tonnage) built cumulative grade-tonnage curves for 1,778 Mt of mineable copper across four deposit types. [Northey et al. (2014)](https://www.sciencedirect.com/science/article/abs/pii/S0921344913002127) found that mined grades are approaching the average resource grade of roughly 0.49% Cu: the easy high-grading is largely over. [Calvo et al. (2016)](https://www.mdpi.com/2079-9276/5/4/36) documented a 25% ore grade decline across Chilean copper mines in ten years (2003-2013), accompanied by a 46% increase in energy consumption. The practical floor for conventional milling and flotation is roughly 0.2% Cu; below roughly 0.1%, Skinner’s mineralogical barrier applies.

Nearly all copper ever mined is still in use in buildings, infrastructure, and equipment. Doubling the capital stock therefore requires roughly doubling cumulative extraction. At a 2x economy, cumulative copper extraction roughly doubles from the historical 800 Mt to 1,600 Mt. Drawing down the grade-tonnage curve, marginal grades decline to roughly 0.37% Cu, and by $1/\text{grade}$ scaling, mining capital intensity rises by $0.5/0.37 \approx 1.4$x. At 5x, marginal grades fall to roughly 0.25% Cu and intensity rises 2.0x. At 10x, cumulative extraction exceeds 5,000 Mt, marginal grades approach the mineralogical barrier at roughly 0.15% Cu, and intensity rises roughly 3.3x. At this point smooth extrapolation probably breaks down.

Aluminum is the primary substitute. It has 61% of copper’s electrical conductivity per unit cross-section but one-third the density, so aluminum conductors carry the same current at roughly 1.6x the cross-sectional area and half the weight. Most overhead power transmission lines are already aluminum. Aluminum-wound motors and transformers are roughly 1.3x larger and heavier for the same output, acceptable for most industrial uses. Since aluminum is geologically unconstrained, copper scarcity has an effective ceiling: at sufficiently high copper prices, most electrical applications shift to aluminum at a modest size and weight penalty.

### Nickel ^nickel

Global nickel production is roughly 3.7 Mt/yr, with reserves of 130 Mt and resources exceeding 350 Mt. Two deposit types define supply: sulfide deposits (1-3% Ni, underground, conventional flotation) and laterite deposits (0.8-1.5% Ni, surface mining, acid leaching or pyrometallurgical processing). Indonesia now produces roughly 60% of global nickel from laterites.

[Priester et al. (2019)](https://link.springer.com/article/10.1007/s13563-018-00168-x) found that nickel has the worst grade concentration of any of the nine metals they studied: only 1.7% of total nickel resources sit in the highest-grade decile, compared to 15-20% for iron, PGMs, and zinc. At a 2x economy, the ongoing shift to laterite processing continues with modest grade decline, and capital intensity rises roughly 1.5x. At 5x, marginal laterites at 0.7% Ni are required and intensity rises roughly 2.5x. At 10x, deep-sea nodules (which contain roughly 270 Mt of nickel in the Clarion-Clipperton Zone alone) become relevant and may hold intensity below 4x.

### Lithium ^lithium

Lithium reserves are 30 Mt, resources roughly 115 Mt, against extraction of only 240 kt/yr ([USGS MCS (2025)](https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-lithium.pdf)). Reserve life is roughly 125 years. At 10x demand, resource life is still roughly 48 years. Capital intensity per tonne is roughly flat to 5x and rises modestly at 10x.

### Cobalt ^cobalt

Cobalt is almost entirely a byproduct of copper and nickel mining and cannot scale independently of its host metals. Reserves are 11 Mt against extraction of roughly 290 kt/yr ([USGS MCS (2025)](https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-cobalt.pdf)). LFP cathodes are cobalt-free and already hold significant market share, and high-nickel NMC cathodes (NMC 811, NMC 9½½) progressively reduce cobalt content, so this geological constraint may become irrelevant as battery chemistry evolves.

### Manganese ^manganese

Reserves of 1,700 Mt at 35-54% Mn against production of roughly 20 Mt/yr, with massive additional resources on the deep-sea floor. Manganese is as geologically abundant as iron relative to its demand. Capital intensity scaling is negligible at any plausible economy size.

### Rare earth elements ^rare-earth-elements

Global REE production reached roughly 390,000 tonnes REO in 2024, with reserves exceeding 90 Mt ([USGS MCS (2025)](https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-rare-earths.pdf)). Total REE tonnage is not the constraint; the problem is the balance problem. Rare earth elements occur together in fixed geological ratios, and the valuable magnet elements (Nd, Pr, Dy, Tb) are a small fraction of total REO. Dysprosium is the most binding element: essential for high-temperature NdFeB permanent magnets (2-4% of magnet mass) and sourced primarily from ion-adsorption clays in southern China and Myanmar. At 5-10x magnet demand, getting enough Dy requires mining far more total REO than the market can absorb for other rare earths. In a post-AGI economy you mine all the REO you need to get enough Dy and stockpile or discard the rest; the cost is the mining and processing cost of 50-100x the mass of Dy you actually want. Substitution (ferrite magnets, RE-free motors) is available but carries significant performance penalties: ferrite magnets deliver roughly one-tenth the energy product of NdFeB.

### Platinum group metals ^platinum-group-metals

Global PGM production is only 450-500 tonnes/year, concentrated in three deposits (Bushveld Complex in South Africa, Norilsk in Russia, Great Dyke in Zimbabwe). Iridium, essential for PEM electrolysers at roughly 400 kg/GW, is produced at only 7-8 tonnes per year globally. PGMs are severely constraining for specific applications at 5x+ scaling. Alkaline electrolysers (no PGMs needed) provide a substitution pathway.

### Deep-sea mining ^deep-sea-mining

Polymetallic nodules on the abyssal ocean floor represent a large additional resource for several constrained metals. The Clarion-Clipperton Zone alone contains an estimated 21 Bt of nodules with roughly 5.95 Bt of manganese, 0.27 Bt of nickel, 0.23 Bt of copper, and 0.05 Bt of cobalt ([ISA Technical Study 6 (2010)](https://isa.org.jm/wp-content/uploads/2022/06/tstudy6.pdf); [Hein and Mizell (2022)](https://pubs.usgs.gov/publication/70231662)). For nickel and cobalt, the CCZ exceeds total terrestrial reserves.

Nodules sit on the seafloor surface at 4-6 km depth and are collected by vehicles that vacuum them up and pipe slurry to a surface vessel. No overburden removal, drilling, or blasting is required. As of 2025, no commercial deep-sea mining has occurred; the binding constraint is regulatory (the International Seabed Authority has not finalized exploitation rules) rather than technical. Deep-sea nodules do not appear in the capital intensity estimates in the summary table, which are based on terrestrial resources only.

### Summary table ^summary-table

The table below estimates how much mining capital intensity per tonne of metal would increase at 2x, 5x, or 10x the current economy, based on $1/\text{grade}$ scaling and grade-tonnage data where available. These do not account for technological improvement, substitution, or deep-sea mining.

| Metal | Reserve life (yr) | Multiplier @ 2× | Multiplier @ 5× | Multiplier @ 10× | Notes |
| --- | --- | --- | --- | --- | --- |
| Iron | 76 | 1.0× | 1.2× | 1.4× | Abundant; infrastructure-limited |
| Aluminum | 64 | 1.0× | 1.2× | 1.4× | Abundant; energy-limited (smelting) |
| Manganese | 85 | 1.0× | 1.0× | 1.1× | Abundant; deep-sea floor backup |
| Lithium | 125 | 1.0× | 1.1× | 1.3× | Abundant; permitting-limited |
| Copper | 43 | 1.4× | 2.0× | 3.3× | Most binding bulk metal; Al substitution available |
| Nickel | 35 | 1.5× | 2.5× | 4.0× | Worst grade distribution; deep-sea backup |
| Cobalt | 38 | 1.7× | 2.5× | 4.0× | Being engineered out of batteries; deep-sea backup |
| Rare earths (Dy) | \>230 | 1.7× | 4.0× | 7.0× | Cost is overproduction of unwanted REEs |
| PGMs (Ir) | 100 | 1.7× | 4.0× | 7.0× | Severely concentrated; substitution available |

The aggregate effect on the growth rate depends on how these metals weigh into the mining sector’s capital requirements. Mining is roughly 6% of the investment supply chain. The growth economy is dominated by steel (iron), which faces negligible depletion. Copper is probably the single most important constraint: at a 2x economy, it adds perhaps 0.2x to the aggregate mining capital intensity multiplier; at a 5x economy, perhaps 0.7x. These translate to modest reductions in the growth rate (see the sensitivity table in the main text).

## C.2 Fossil fuels ^c-2-fossil-fuels

Metals accumulate: nearly all the copper ever mined is still in use. Doubling the capital stock requires mining roughly as much copper again, and you can read the cost off the grade-tonnage curve. Oil and gas are mostly consumed. Only a fraction of historical extraction is embodied in the current capital stock, as the energy that went into constructing buildings, manufacturing equipment, smelting steel, and producing cement. The rest was burned in flow uses: transport, heating, consumer electricity.

The relevant question is therefore: how much oil must be extracted to build a 2x economy’s capital stock? (Strictly, the Von Neumann growth path scales only the capital-goods sectors relevant to self-replication, not the full economy. Here we use doubling the economy as a rough proxy for whether growth can be sustained over a few doublings, but we are not (yet) considering the dynamics of this transition.)

### Oil ^oil

Cumulative global oil extraction through 2024 is [1,572 Bb](https://www.worldoil.com/news/2025/8/15/global-recoverable-oil-has-risen-by-5-billion-bbls-despite-higher-2024-production/). Total recoverable resources are 3,100 Bb, of which 1,500 Bb remain. Global gross fixed capital formation has averaged 25% of GDP over the relevant period, and capital-forming sectors are more energy-intensive per dollar than the economy average by a factor of 1.5-2x. Roughly a third of cumulative oil consumption went to building the capital stock that currently exists: about 500 Bb.

The supply cost curve is well characterized. Middle East onshore conventional breaks even at $27/bbl, deepwater $43, North American shale $55, oil sands $65, Arctic $90. Today’s 100 mb/d requires $45/bbl on average. The curve steepens above 110 mb/d as supply draws on oil sands, Arctic, and EOR-dependent resources.

A 2x economy requires roughly 500 Bb of oil embodied in new capital, plus flow consumption during the buildout (transport, chemical feedstocks, process heat not yet electrified). Call the total 700-1,000 Bb. Against 1,500 Bb remaining, this is feasible but moves cumulative extraction from 51% to 70-80% depleted, deep into the expensive part of the curve. Capital intensity per barrel roughly doubles.

A 5x economy requires roughly 2,500-3,500 Bb total. Against 1,500 Bb remaining under current technology, this is not possible. Even if kerogen oil shale becomes viable (adding perhaps 1,000-1,500 Bb of recoverable resources), a 5x economy is at the edge of what is geologically feasible, and only at capital intensities 3-5x current levels with EROIs approaching the minimum viable threshold.

A 10x economy is not possible under any assumptions about oil resources.

### Natural gas ^natural-gas

Cumulative global gas extraction through 2024 is roughly 150 Tcm ([BGR (2017)](https://www.bgr.bund.de/EN/Themen/Energie/Produkte/energiestudie2017_en.html); [Energy Institute (2024)](https://www.energyinst.org/statistical-review)). Total remaining technically recoverable resources are roughly 790 Tcm, of which 460 Tcm is conventional and 330 Tcm unconventional ([IEA (2012)](https://www.iea.org/reports/golden-rules-for-a-golden-age-of-gas)). Only 16% of the total endowment has been consumed, compared with 51% for oil. Gas skews more heavily toward heating and residential use, so the embodied fraction is lower: roughly one-quarter rather than one-third, giving about 38 Tcm embodied in the current capital stock.

A 2x economy requires roughly 75 Tcm total. Against 790 Tcm remaining, this barely moves cumulative extraction into the cost curve’s shoulder. Capital intensity per unit of gas rises perhaps 1.3x. A 5x economy requires roughly 300 Tcm, pushing cumulative extraction to about 48% of the total endowment (comparable to where oil is today). Capital intensity roughly doubles. A 10x economy requires roughly 675 Tcm, bringing cumulative extraction to 88%. This is at the geological limit but not categorically impossible the way 5x is for oil; capital intensity would be 3-4x current levels.

Gas has far more headroom than oil. Geological constraints begin to bind only around 8-10x.

### Coal ^coal

Cumulative coal extraction is roughly 400 Bt. Total recoverable resources exceed 10,000 Bt; proved reserves are 1,055 Bt ([Energy Institute (2024)](https://www.energyinst.org/statistical-review)). One third embodied in capital gives 130 Bt. Coal could support many multiples of the current capital stock without geological constraints binding.

The cost-scaling mechanism is the transition from surface to underground mining. Powder River Basin surface mines produce at $11/short ton with productivity of 29 tonnes per miner-hour. Appalachian underground mines cost $60+/short ton at 2.4 tonnes per miner-hour: a 12x productivity gap. Depth compounds the penalty: costs roughly double from 200 m to 1,000 m. In China, average mining depth is 600 m and increasing at 15 m/year; over half of remaining resources sit below 1,000 m. Capital intensity rises 1.5x at 2x, 2.5x at 5x, and 4x at 10x as progressively deeper and thinner seams are exploited.

### Summary ^summary-2

| Fuel | Cumulative extraction | Remaining recoverable | Embodied in capital | Multiplier @ 2× | Multiplier @ 5× | Multiplier @ 10× |
| --- | --- | --- | --- | --- | --- | --- |
| Oil | 1,572 Bb | 1,500 Bb | 500 Bb | 2× | Not possible | Not possible |
| Natural gas | 150 Tcm | 790 Tcm | 38 Tcm | 1.3× | 2× | 3–4× |
| Coal | 400 Bt | 9,600+ Bt | 130 Bt | 1.5× | 2.5× | 4× |

Oil cannot supply the energy needed to build more than about 2x the current capital stock. Gas has far more headroom: geological constraints begin to bind only around 8-10x, because only 16% of the total endowment has been consumed versus 51% for oil. Coal is not geologically constrained at any plausible economy size. These estimates exclude kerogen oil shale (roughly 6 trillion barrels in place globally, of which perhaps 1 trillion is technically recoverable at very high cost) and do not account for future discoveries or extraction technology improvements.

## C.3 Electrification ^c-3-electrification

Oil and natural gas cannot support more than about 2x the current capital stock. The question for growth is whether replacing fossil fuel generation with solar, wind, and batteries significantly slows the economy’s self-reproduction rate.

We construct explicit generation sectors from [NREL ATB](https://atb.nrel.gov/) cost benchmark data, decompose each technology’s capital cost into BEA IO commodities (e.g. solar modules to electronics, wind towers to primary metals, battery cells to primary metals + electronics), and replace fossil fuel generation in the IO model. Fossil fuel intermediate inputs are redirected to electricity by end use, as in Part 4. Fuel burned for heat is replaced one-for-one in energy. Petroleum used for transport is replaced at 3:1, reflecting the efficiency of electric motors over combustion engines. Industries that use fuel as a feedstock (chemicals, plastics, and refining) keep it. This roughly triples total electricity demand. BEA’s tables undercount the energy embodied in solar panels, so we add electricity to solar capital to match the bottom-up estimate of about a year for a panel to repay its embodied energy ([Louwen et al. (2016)](https://doi.org/10.1038/ncomms13728)).

Renewable generation has higher capital intensity than the current electricity mix (k = 12 for a 60/30/10 solar/wind/battery mix versus 5.4 for today’s fossil-dominated grid), but the capital is composed of commodities the economy is already good at producing: steel, electronics, electrical equipment, fabricated metals, and construction. Using NREL ATB 2024 Moderate projections, at emergency utilization with central labor cost estimates:

| Technology | Growth rate (yr⁻¹) 2023 | Growth rate (yr⁻¹) 2030 | Growth rate (yr⁻¹) 2035 |
| --- | --- | --- | --- |
| Solar | 0.52 | 0.59 | 0.66 |
| Solar + 4hr battery | 0.30 | 0.38 | 0.42 |
| Wind | 0.54 | 0.62 | 0.63 |
| Nuclear | 0.40 | 0.41 | 0.42 |
| Fossil baseline |  | 0.76 |  |
| Fossil + 5× oil & gas |  | 0.49 |  |

Each row imagines the entire grid replaced by a single technology. A real grid mixes sources and needs storage, transmission, and backup not modeled here. Solar without storage is not independently dispatchable, and including batteries substantially reduces growth rates. The nuclear rows are probably pessimistic: at NREL’s cost estimates, a nuclear plant takes about 1.6 years to repay its embodied energy in the model, against about 0.8 years in published life-cycle estimates. A purely electrified grid using current technology grows materially slower than the fossil baseline, but the gap narrows with projected cost reductions.

</callout>

[^note-1]: This is the [turnpike theorem](https://en.wikipedia.org/wiki/Turnpike_theory): in any long-term optimal plan, it is best for the planner to reach the maximum growth rate and remain on it for most of the planning period. We discuss this further in Part 2.
[^note-2]: There is no consensus definition of “AGI”. I use the term loosely to mean AI capable of substituting for human labor across the economy. The growth rates computed here depend primarily on automating goods-producing sectors—manufacturing, construction, mining, utilities—rather than on automating every conceivable task.
