---
id: b5f63c4d-8f03-49eb-8be5-181d88e2b810
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the debate about how fast AI will go from roughly human-level to far beyond. Both "fast", "hard", or "discontinuous" takeoff, and "slow", "soft", or "continuous" takeoff have informed advocates whose arguments you should understand. (Be aware that what gets called "slow" in this context can still be fast by ordinary standards, and that speed and continuity aren't the same thing.)

The takeoff speed debate is crucial for AI safety strategy, because plans that work if people have time to react at each step may not work if superintelligence catches our institutions off-guard. With a more informed view on takeoff speed, you can more accurately judge the value of safety plans.

**What you'll be able to do:**
- Given one of the **positions**, or a remark that alludes to it, say in a sentence or two what it claims.
- Given one of the **arguments for a fast takeoff** or **arguments for a slow takeoff**, say which position it supports and, in a sentence or two, how it supports it.
- Given one of the **things takeoff speed affects**, say how it differs between a fast and a slow takeoff.
- Given a safety plan or strategy, say whether it relies on a slow takeoff and what goes wrong for it if takeoff is fast.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Positions:**
- fast or "hard" takeoff ("foom"): from roughly human-level to far superhuman in days to months
- slow or "soft" takeoff: a transition over years, with increasingly capable AI widely used along the way
- discontinuous progress: a sudden jump well above the previous trend
- continuous progress: capabilities rise along a smooth, possibly accelerating, trend
- slow takeoff in Christiano's sense: world output doubles over four years before it first doubles in one year

**Arguments for a fast takeoff:**
- the feedback loop of AI improving AI
- hardware or compute overhang
- a key insight or architectural change that unlocks general capability
- the small difference between chimp and human brains and the large difference in what they achieve
- a new model can be copied and run at scale as soon as it is trained

**Arguments for a slow takeoff:**
- large discontinuities in technological progress are historically rare
- a crowded, competitive field leaves few easy big jumps
- weaker but useful AI arrives and gets deployed before stronger AI
- bottlenecks such as compute, experiments, data and the physical world
- smooth scaling trends so far

**Things takeoff speed affects:**
- warning signs before the most dangerous systems
- learning from and fixing problems in weaker systems
- using AI to help with alignment before the most capable systems arrive
- time for governments and institutions to respond
- whether one actor can pull far ahead of everyone else

**Common confusions:**
- "Slow takeoff means decades."
- "A slow takeoff would be safe."
- "Fast takeoff needs an AI that rewrites its own code."
- "Takeoff speed is the same question as when AGI arrives."

%% Not covered here: the terms and the basic intelligence-explosion argument ([[Takeoff and intelligence explosion]]); current evidence on AI speeding up AI research ([[Automated AI research]]); how fast an AI-run economy could grow ([[AI-driven economic growth]]). %%

%% Why this node, and why these parts: Takeoff speed is one of the main cruxes behind different views of AI risk and different strategies, because it decides whether we get warning shots, time to iterate on weaker systems, and time for governance to act. We include the fast/slow and discontinuous/continuous positions because people use both framings and mix them up, and Christiano's GDP-doubling definition because it is the standard operational version of "slow". The two argument lists are the core of a contested debate, set out neutrally. "Things takeoff speed affects" and the plan ability are there because the point of the node is reacting well: many safety plans quietly assume a slow takeoff. The confusions are the ones that come up most, especially that slow means decades or means safe. We left the terms and the basic intelligence-explosion argument to the neighbouring node, and current evidence (lab speedups, forecasts) to Automated AI research, since it dates fast. %%

## Self-check
How well do you know the debate over how fast AI would go from human level to far beyond it?
- Well. I could give the main arguments on both sides, and say which safety plans depend on a slow takeoff. → mastered
- I know there's a fast view and a slow view, but not the arguments behind them. → check
- I've heard of "foom", but I couldn't explain the debate. → prime
- It's new to me. → learn

## Requires
- [[Takeoff and intelligence explosion]]

## Helpful first
- [[Automated AI research]]

## Lenses
People who expect AI to reach human level disagree about how fast it would then go far beyond it: over years, with time to fix problems as they appear, or suddenly. Start with the next lens: the "Speed" section of the AI Safety Atlas chapter on takeoff, which sets out the slow-versus-fast debate. If the arguments for a fast takeoff are new to you, also read its "Takeoff Arguments" section.

- [[../Lenses/AI Safety Atlas - Capabilities - Takeoff|Takeoff]]

In the next lens, Paul Christiano, the leading proponent of a slow, continuous takeoff, makes his case. He explains why "slow" means AI changes the world sooner, and replies to the arguments for a fast takeoff. He wrote it in 2018. Read from the start through "The basic argument", and his last section, "Why does this matter?".

- [[../Lenses/paul-christiano-takeoff-speeds|Takeoff Speeds]]

A slow takeoff can sound safe. In the next lens, Eliezer Yudkowsky and Nate Soares, who expect a fast takeoff, argue that a slow one would still be dangerous, and that "slow" usually means a few years rather than decades. Read it if you doubt that a slow takeoff could still go badly.

- Optional: [[../Lenses/IABIED - QA - Slow AI Integration|What if AI is developed only slowly?]]

So takeoff speed matters because it decides whether safety problems can be fixed as they appear.

- Going further: [[../Lenses/yudkowsky-hard-takeoff|Hard Takeoff (LessWrong)]]: the case for a fast, discontinuous takeoff, from its leading proponent, Eliezer Yudkowsky: self-improvement that either fizzles or goes "FOOM", the small gap between human and chimp brains, hardware overhang, and AI doing AI theory.
- Going further: [[../Lenses/buck-takeoff-speeds-have-a-huge-effect-on-what-it-means-to-work-on-ai-x-risk|Takeoff speeds have a huge effect on what it means to work on AI x-risk (Alignment Forum)]]: Buck Shlegeris on how strategy changes with takeoff speed. In a slow takeoff, alignment problems show up in weaker systems and industry works on them, so safety researchers look for what won't be handled by default.
- Going further: [[../Lenses/AIF - Software Intelligence Explosion|Software Intelligence Explosion]]: a recent model from Forethought of whether AI that fully automates AI research would set off runaway progress on fixed hardware. More advanced; read the Summary and the section "You might need fast growing computing power to discover better algorithms".

## Tests
#### Question: Open
id:: 2876b2a4-7af2-4f16-8415-d35b46407c42
level:: basic
content:: What are fast and slow takeoff, and why does that matter for AI safety?
example-answer:: Takeoff speed refers to how fast AI progresses from roughly human-level capability to far superhuman capability: a fast takeoff happens over days to months, whereas a slow takeoff unfolds over years with increasingly capable AI widely used along the way. This matters for AI safety because a slow takeoff leaves warning signs and time to learn from weaker systems, use earlier AI to help with alignment, and adapt governance, whereas a fast takeoff breaks safety plans that rely on step-by-step iteration.
assessment-instructions:: Target mental model: The takeoff speed debate is about how quickly AI progresses from roughly human-level capability to far beyond it: a fast takeoff happens in days to months, whereas a slow takeoff unfolds over years with increasingly capable AI widely used along the way. That timescale determines whether AI safety plans can rely on reacting and adapting step by step as capabilities grow. A slow takeoff provides warning signs and time to learn from and fix problems in weaker systems, use earlier AI to help with alignment, and let governments and institutions respond. In a fast takeoff, far more capable AI arrives before people and institutions can react, so strategies that depend on step-by-step iteration fail.

#### Question: Open
id:: 76d23b84-622f-4999-a0e3-b339189af8aa
content:: In the takeoff debate, whether progress is continuous and whether takeoff is fast are separate questions. Say what a continuous takeoff claims about the trend of AI capabilities, and describe how a takeoff could be continuous and still fast, going from roughly human-level to far superhuman in months. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says what continuous means. Any one of: capabilities follow a smooth trend; no sudden jump well above the previous trend; each system is only somewhat better than the one before.
- 50: Explains how it can still be fast. Any one of: the smooth trend can accelerate (exponential or faster), so it covers a huge range of capability quickly; a feedback loop such as AI speeding up AI research makes each step come sooner while no single step is a jump. Doesn't count if the answer also says continuous means slow or takes years.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Continuous means capabilities rise along a smooth trend with no sudden jump above it. If that trend keeps accelerating, for example because AI speeds up AI research, it can still go from human-level to far beyond in months."

#### Question: Choice
id:: a7344e91-6df4-43f9-a3c6-131af2fb0f8b
content:: Paul Christiano proposed an economic definition of a slow takeoff, now the standard operational one. What does it say?
options::
- [x] World output doubles over some four-year period before it first doubles within one year
- The step from human-level to far superhuman AI takes at least a decade of steady progress
- World output keeps growing at under 10% a year until AI beats humans at most jobs
- No AI developer gets more than about a year ahead of the next-best developer
shuffle:: true

#### Question: Open
id:: af7fe721-fef9-47e7-9a28-cf2427f384d2
content:: A colleague says: "If takeoff is slow, we'll have decades between roughly human-level AI and far superhuman AI, so governments can work out the rules once it starts." Roughly how long do people who expect a slow takeoff usually think that transition would take? And what does that mean for the colleague's plan? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Gives the time scale as years, not decades. Any one of: a few years; under about ten years; a transition on the scale of world output doubling over four years. Doesn't count if it says decades. An answer that notes that some older definitions (such as Bostrom's) used "slow" for decades still counts if it gives years for what slow-takeoff proponents usually expect.
- 50: Draws the implication. Any one of: there is much less time than the colleague assumes; waiting until the transition starts leaves too little time for governments to act; governance work needs to start before or early in the transition.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Slow-takeoff people usually mean a few years, not decades, so waiting until it starts would leave governments very little time; the rules need to be worked out beforehand."

#### Question: Choice
id:: aba9b3ea-ea30-4e5f-96f2-15a2bdefc76d
content:: Hold fixed the date when AI first becomes far more capable than humans. Compared with a fast takeoff, when does a slow takeoff (world output doubling over four years before it doubles in one) imply that AI first has very large effects on the world economy?
options::
- [x] Earlier, since less capable systems already transform the economy in the years before
- Later, since economies absorb new technologies gradually over several decades
- At the same time, since large economic effects need AI far beyond human level
- Later, since gradual progress means each new system adds little economic value
shuffle:: true

#### Question: Open
id:: 826f4f17-0b54-44e8-8af4-314eb2c5fda7
content:: Suppose takeoff is slow: AI improves over several years, and problems show up first in weaker, widely used systems. Name one specific way the world could still end in catastrophe despite that, and say in a sentence how it would happen.
assessment-instructions:: Score out of 100.
- 100: Names a specific way and how it works. Any one of: competition pushes developers or countries to ignore or play down the warning signs; people hand more and more control to AI systems step by step until they can't take it back; misaligned systems hide their problems, so the weaker systems seem fine; fixes that work on weaker systems stop working on more capable ones; institutions still respond too slowly even over a few years; many AI systems together cause harm that no single one would. Doesn't count if the answer only says that takeoff might turn out to be fast after all, or only says slow takeoff isn't safe without a mechanism (give 30 for that).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Labs racing each other could notice warning signs in weaker systems but deploy the next model anyway, because pausing would mean losing to a competitor."

#### Question: Choice
id:: 4d600e6c-7911-4946-8ccc-5482f729e863
content:: Why is a hardware or compute overhang cited as a reason to expect a fast takeoff?
options::
- [x] When the key method is found, there is already far more compute than needed to run it widely
- Once AI reaches human level it designs better chips, so available compute grows every month
- Chip performance has risen steadily for decades, so AI capability keeps rising on that same trend
- Labs stockpile chips for years, then release new capability in large batches when they use them
shuffle:: true

#### Question: Open
id:: 6e12aeba-58aa-4230-8a3a-3ab60a29e83f
content:: Someone says a fast takeoff is implausible because today's AI systems can't rewrite their own code. Name one route to a fast takeoff that doesn't need any AI to rewrite its own code, and say in a sentence how it would produce rapid gains.
assessment-instructions:: Score out of 100.
- 50: Names a route that doesn't depend on an AI editing its own code. Any one of: hardware or compute overhang; a key insight or architectural change, possibly found by humans; a new model being copied and run in huge numbers as soon as it is trained; AI systems doing ordinary AI research that trains new, better models; a small change making a large difference, as with the chimp–human brain gap. Doesn't count if the route is an AI modifying its own code or weights.
- 50: Says how the route gives rapid gains, e.g. lots of spare compute lets the new method run at scale at once; one insight unlocks general capability in a single step; millions of copies multiply the work done overnight; faster research makes each new generation arrive sooner.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A hardware overhang: if the right method is found when there's already lots of spare compute, it can be run at huge scale immediately, so capability jumps without any AI touching its own code."

#### Question: Open
id:: 86d50ea5-48c1-4f32-b5cb-7282a248c9ab
content:: Someone says: "Whether AGI arrives in 2 years or in 20 tells you little on its own about whether takeoff will be fast or slow." Say what question each of the two, timelines and takeoff speed, is about, and give one way the two could still be linked. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Distinguishes the two. Timelines are about when roughly human-level AI (or AGI) arrives; takeoff speed is about how fast AI goes from there to far beyond human level.
- 50: Gives one link. Any one of: a longer wait can let a compute overhang build up, making takeoff faster when the method is found; a sudden key insight could make AGI arrive both sooner and with a faster takeoff; the strength of the AI-improves-AI feedback loop affects both; if weaker AI already speeds up research, AGI comes sooner and the takeoff is more gradual. Treat the person's claim as broadly right; an answer that rejects it outright still passes if it gives both elements.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Timelines ask when human-level AI arrives; takeoff asks how fast it then goes far beyond. They can be linked: if AGI takes 20 years, a lot of spare compute may have built up, so takeoff could be faster."

#### Question: Open
id:: 0b25ca7e-173b-4c00-a9e1-eaf1da0df281
content:: An AI lab's safety plan is to train each new model, study how it fails, fix those failures, and use the model to help align the next, more capable one. What does this plan assume about takeoff speed, and what goes wrong for it if takeoff is fast? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Names the assumption. Any one of: takeoff is slow or continuous; each generation is only modestly more capable than the last; there is time between generations to study and fix failures.
- 50: Says what goes wrong if takeoff is fast. Any one of: capability jumps to a much stronger system before the failures of the last one are understood or fixed; the dangerous failures first appear in a system already too capable to correct safely; the current model is too weak to help align the much stronger next one; there is no time to iterate.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It assumes a slow takeoff where each model is only a bit stronger than the last. If takeoff is fast, the next system may be far more capable before we've learned from the previous one, and the weak model can't help align it."

#### Question: Open
id:: 200ada25-bd17-45a7-9f15-55603f536ab3
content:: In the takeoff debate, the fact that many well-funded labs are competing hard to improve AI is used as an argument for one side. Which position does it support, fast or slow takeoff, and how does it support it? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 30: Says it supports a slow takeoff.
- 70: Explains how. Any one of: with many teams searching, any large, easy improvement is likely to be found early, so progress comes as many small steps; nobody is likely to be sitting on a big unexploited jump; gains get copied and spread, so no single step is far above the trend. Doesn't count if the reason given is that racing makes progress faster or less careful (that is an argument about timelines or safety, not this one).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Slow takeoff: when lots of labs are pushing hard, the big easy wins get found early and quickly, so there are few large jumps left and progress stays incremental."
