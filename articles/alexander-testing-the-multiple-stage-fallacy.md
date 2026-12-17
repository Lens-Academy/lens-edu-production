---
title: "Testing The Multiple Stage Fallacy"
author:
  - "Scott Alexander"
source_url: "https://www.astralcodexten.com/p/testing-the-multiple-stage-fallacy"
published: 2026-12-07
created: 2026-12-15
accessed: 2026-12-15
llm-review:
  date: 2026-12-15
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-15
    kind: "live"
description: "Scott Alexander tests whether multiple-stage forecasting biases probabilities downward, using Claude experiments, and responds to Steven Pinker's staged argument against AI risk."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

_I’m trying the [Inkhaven](https://www.inkhaven.blog/fall-26) challenge, where I have to write a post a day until December 11. Expect a commensurate decrease in length and rigor._

---

### I. A Gauntlet Of Gantlets ^i-a-gauntlet-of

I’m still not sure what to do about the majority of [Steven Pinker’s very long reply to me](https://quillette.com/2026/11/23/will-we-all-go-together-when-we-go-ai-alignment-scott-alexander-doomerism/), but one part deserves a separate response:

> For AI to extinguish _Homo sapiens,_ a long sequence of events must come to pass. Superhuman AI (capable of inventing, among other things, rocket-propelled jetstream-riding time-released lethal diamondoid bacteria) must come into existence. It must develop the goal or subgoal of murdering every last man, woman, and child. It must conceal that goal from the engineers who build, implement, test, and monitor it, and escape their control. It must acquire the physical means to kill more than eight billion people spread across every continent, in megacities and remote villages, on islands, in submarines and bunkers. It must overcome resistance at every step from governments, militaries, public-health systems, rival AIs, defensive AIs, and eight billion people who would very much prefer to stay alive. And it must execute its plan flawlessly in a world governed by Murphy’s Law.
> 
> For a chain of six links to yield Alexander’s 30 percent estimate, each link (superintelligent AI, murderous goal, domination of infrastructure, etc.) would have to have a probability of about 82 percent. Conversely, if there were only an even chance at each step (still generous), the product falls below two percent. Make a few of the steps long shots, and it becomes negligible.

Pinker calls this a “gantlet”, an alternative spelling of “gauntlet” (meaning a series of challenges) which I have only ever seen used in one other context. That was [a 2015 FiveThirtyEight article](https://archive.is/G7d8C#selection-935.31-939.121), where Nate Silver estimated that the chance of Donald Trump winning the nomination was less than two percent [^note-1]. “How did I get there?” he asks. “By considering the **gantlet** he’ll face over the next 11 months — Donald Trump’s Six Stages of Doom”

Silver argued that in order to win the nomination, Trump first had to make it all the way to Iowa and New Hampshire, even though vanity candidates usually lose the media spotlight after a few months, flounder, and then drop out early. Second, he had to survive the inevitable scandals that investigative journalists dig up on any candidate who seems to stand a chance. Third, he had to perform well enough in Iowa and New Hampshire that he chose to continue. Fourth, he had to perform well enough during Super Tuesday that he chose to continue, even though this is a classic time for failing candidates to leave the race. Fifth, he had to actually get enough delegates to lead going into the convention. Sixth, he had to make it through the convention, even though the GOP establishment would be out to get him. Assign each of those a 50% probability, and his total odds are < 2%.

This is, I hope you’ll agree, quite strange. The only two places I have ever seen the word “gantlet” are both famous liberal intellectuals writing essays about how they’re quite certain an outcome won’t happen, because the outcome requires six steps, and if you estimate the chance of each step as 50%, then that means the chance of the entire outcome is less than 2%. It deserves to be enshrined among history’s great coincidences, like the [parallels between the Lincoln and Kennedy assassinations](https://en.wikipedia.org/wiki/Lincoln%E2%80%93Kennedy_coincidences_urban_legend) (mostly made up) and [the 1898 novel which described the sinking of the](https://en.wikipedia.org/wiki/The_Wreck_of_the_Titan:_Or,_Futility) _[Titanic](https://en.wikipedia.org/wiki/The_Wreck_of_the_Titan:_Or,_Futility)_ (completely true).

But Trump [did, in fact, win the GOP nomination](https://www.npr.org/2016/05/26/479588197/donald-trump-clinches-gop-nomination), and the Presidency besides. This was a sufficiently surprising misstep by the usually oracular Silver that a rationality blogger named Eliezer Yudkowsky (another coincidence!) wrote a post dissecting what had gone wrong, called [The Multiple Stage Fallacy](https://www.lesswrong.com/w/multiple-stage-fallacy). Yudkowsky argued that the whole process of dividing things into multiple stages, then asserting that if each stage had a moderate probability then the entire chain must have a low probability, is rotten. He gave three reasons:

**1: The probability of the stages may be linked.** A single fact - “Trump was very, very popular” - ensured that Trump made it to the primaries, that he survived scandals, that he did well in Iowa and New Hampshire, etc. You could try representing this with conditional probabilities: “What is the probability Trump survives scandals, conditional on him having made it to the primaries?” - and technically this would be good probability theory - but you might not be able to fit the entire system of correlations in your head at once; the simplest way of doing this, merely making each step conditional on the last, would miss the structure where “Trump is very, very popular” is a central variable that influences all the others.

**2: People** **hate giving very confident predictions, so you can rig the process by giving too many obvious stages.** If you give a probability of more than 90%, you sound like an overconfident crazy person. But if you’re never willing to do this, then no outcome that depends on a chain of six or more steps can ever have a probability greater than 53%. But you can rephrase any question as a chain of six steps: for the sun to rise tomorrow, first, the sun must avoid being eaten by the great serpent Apep overnight, then the Earth must continue to rotate, then the tip of the sun must come over the horizon, then the center of the sun must come over the horizon, etc.

**3: Things can happen that aren’t in your chain.** For example, Silver thought that, during the convention, there would be lots of chances for the establishment Republicans (including unelected committee members serving as “superdelegates”) to make bargains against Trump even if he started in the lead. But in fact, Trump got so many delegates that he clinched the nomination before the convention; even if every other candidate and every superdelegate united against him, he would have still sailed through. Here, Silver’s model that this was a stage that Trump had to pass through was simply incorrect. You can imagine other, less likely scenarios - like Trump losing the primaries, but seizing the Republican nomination in a coup, or Trump getting disgraced by a scandal but all the other candidates die suddenly so he wins by default. The point is that the assumption that he absolutely must go 1 → 2 → 3 → 4 → 5 → 6 or else he loses is an assumption, not holy writ.

Pinker may, at this point, be getting suspicious. Isn’t dividing things into stages a well-tested superforecaster technique? Sure, Trump did win the primary, but 2% chances happen 2% of the time. And Eliezer is known for speaking in parables which are secretly about AI. Maybe the rationalists, anticipating this challenge to their AI scenario, have spent the last ten years unfairly maligning multiple-stage reasoning?

I wouldn’t blame Pinker for thinking this, because I wonder about it myself. Granted, you’ve got to get the conditionals right, but nothing about Pinker’s six-stage scenario screams “failed conditional!” Is multiple-stage reasoning really so bad? If so, how bad is it?

### II. A Multiple Stage Experiment ^ii-a-multiple-stage

The definitive test would be asking Group A to make some forecasts using multiple stages, and Group B to make some forecasts using a single stage, wait for the events to happen, and compare scores. This would require lots of time and many people. Someone should do it, but it’s outside the scope of this blog post.

I decided to do a weaker experiment: I asked Claude instances to predict twenty events using multiple stages, then asked different Claude instances to predict the same twenty events using only one stage. For “ground truth”, I used a combination of how much the two methods differed, and which best matched prediction markets and AI superforecasters. Here are the results:

[

![[attachments/alexander-testing-the-multiple-stage-fallacy-img1-7444715e.webp]]

](https://substackcdn.com/image/fetch/$s_!qAl-!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff44f7f21-7b47-4ab6-835a-e1f912a196c7_1309x741.png)

“Direct” means the AI is asked to forecast the event, with no discussion of stages. “Way 2” means that the supervisor AI creates a list of stages, and asks a fresh AI the probability of each (properly-conditioned) stage, so that no AI forecaster knows that it’s part of a multiple stage experiment. “Way 3” is similar except that the same AI sees the whole chain. “Way 4” is similar, except that the forecaster AI gets to decide how many (and which) stages to use, instead of being fed stages by the supervisor AI.

On average, the difference between the direct estimate and the strictest multiple-stage estimate was about 25% (the equivalent of a 10% chance falling to a 7.5% chance).

So although the multiple-stage fallacy is technically real, at least among Claudes it’s too small in magnitude to explain much.

This surprised me, and I wondered whether the small number of stages (mostly 2 - 4 in the examples above, compared to Silver and Pinker’s 6) was to blame. I told the supervisor AI to go overboard with stages, trying as hard as possible to trick its forecaster AIs into staging mistakes (while keeping to the letter of good forecasting practice).

[

![[attachments/alexander-testing-the-multiple-stage-fallacy-img2-295f39fd.webp]]

](https://substackcdn.com/image/fetch/$s_!vmp9!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffdb32b63-34d8-4098-896c-a277c232eff5_674x765.png)

This made things a little worse - the multiple-stage estimate was about 40% (_not_ 40 percentage points!) lower than the direct estimate - but we’re still not losing orders of magnitude.

In desperation, I tried the two classic examples: Trump nomination and AI doom. Since Trump is a _fait accompli_, I switched to a similar question about Jon Ossoff.

When I asked Claude directly the chance that Ossoff wins in 2028, it said **13.5%**. [^note-2] When I divided it into stages, Claude predicted 45% chance that Ossoff chose to run at all, 70% chance that he did well enough in Iowa and NH to continue (conditional on running at all), 45% chance that he won the nomination (conditional on continuing after Iowa and NH), and 60% chance that he won the general (conditional on winning the nomination) for a total of **8.5%** chance Ossoff became President. So between the direct and the four-stage estimate, Claude’s probability decreased by 37%.

When I asked Claude directly the chance that AI would kill all humans before 2100, it said **8%**. Then I walked it through Pinker’s six steps. I asked it for the chance that superhuman AI capable of creating nanotechnology ever came into existence; it said 60%. When I asked it for the chance that (conditional on the above - I won’t keep repeating this, but assume I included all the conditions) superhuman AI wanted to destroy humanity, it said 15%. When I asked for the chance that it could keep this hidden, it said 75%. When I asked it for the chance that this AI would acquire the means to do so, it said 80%. When I asked whether it would defeat all adversaries, it said 82%. When I asked whether it could execute the plan successfully, it said 90% - for a total of **4%**. So between the direct and the six-stage estimate, Claude’s probability decreased by 50%.

Which is right - the high direct estimate, or the low, multiple-staged estimate? For some unclear reason, Claude tended low on these markets. Since the staging pushed it lower, it systematically made Claude’s estimates worse. If Claude had tended high, it would have made Claude’s estimates better, and if Claude had tended unbiased, it would have made them worse again (by the definition of unbiased).

### III. Contra Pinker On Multiple Stages ^iii-contra-pinker-on

How does this affect Pinker’s argument?

In the costliest versions of the experiment, staging decreased the final answer by 40-50%. That would only increase Pinker’s conclusion of 2% to 4%, still too low to justify urgent concern.

But here I would argue that Pinker’s staging was much worse than anything that poor innocent Claude could dream up. Let’s remind ourselves how he decomposed the question; I’ve edited this slightly to make the stages more explicit:

> 1: Superhuman AI (capable of inventing, among other things, rocket-propelled jetstream-riding time-released lethal diamondoid bacteria) must come into existence.
> 
> 2: It must develop the goal or subgoal of murdering every last man, woman, and child.
> 
> 3: It must conceal that goal from the engineers who build, implement, test, and monitor it, and escape their control.
> 
> 4: It must acquire the physical means to kill more than eight billion people spread across every continent, in megacities and remote villages, on islands, in submarines and bunkers.
> 
> 5: It must overcome resistance at every step from governments, militaries, public-health systems, rival AIs, defensive AIs, and eight billion people who would very much prefer to stay alive.
> 
> 6: And it must execute its plan flawlessly in a world governed by Murphy’s Law.

And let’s remind ourselves of Eliezer’s suggestions for how multiple stage processes can fail (this is my summary, not his exact words):

> A: The probability of the stages may be linked.
> 
> B: People hate giving very confident predictions, so you can rig the process by giving too many obvious stages.
> 
> C: Things can happen that aren’t in your chain.

**Starting with A** - we already saw how all of Nate Silver’s stages, like “Trump wins the primary” and “Trump wins the convention”, were correlated: they were all downstream of “Trump becomes very, very popular”. Likewise, nearly all of Pinker’s stages are downstream of “AI becomes very, very powerful”. If AI becomes very powerful, it’s more likely to be able to invent nanotechnology, more likely to be able to acquire resources to carry out its plan, and more likely to defeat its enemies. The only stage which _isn’t_ just a re-statement of “AI becomes very, very powerful” is the stage where it must turn evil and decide to challenge humanity.

Not convinced? Imagine expanding Pinker’s stages further. Pinker has a stage “The AI must defeat human resistance”. Why not separate it - “the AI must defeat human resistance in North America”, “the AI must defeat human resistance in South America”, “the AI must defeat human resistance in Europe”, and so on? After all, the AI cannot kill _all_ humans unless it wins on every continent. Now the six-stage process has become a twelve-stage process, and if we keep assigning 50% probability to each stage, the risk of AI takeover has declined from a still-meaningful 2% to a trivial 0.02%. Still not low enough for you? “AI defeats resistance in Alabama”, “AI defeats resistance in Alaska”, “AI defeats resistance in Arizona”…

The only reason _not_ to do this is that “AI defeats resistance in North America” and “AI defeats resistance in South America” are so correlated that they are nearly the same question. But having discovered that we can turn the probability into whatever we want by adding more stages and pretending they’re uncorrelated, we should sound an internal alarm and check whether this has already happened.

**Moving on to B -** Pinker asks us to assume that the chance of each stage is only 50%. But that assumption is only fair if he’s not adding on fake stages in order to exploit the trust we’ve granted him.

I claim that Pinker’s last stage - “and the AI has to execute this flawlessly in a world governed by Murphy’s Law” - has a probability of exactly 100%. Why? Because it’s a silly attempt to launder a five-step process into a six-step process by turning “No, really, it has to complete the other five steps correctly, don’t you realize how hard that is?” into its own step. If you’re separating out “actually succeeds” from the other stages, you should increase your probability of those other stages accordingly to match the new rule that they don’t need to include actual success (since that’s a different criterion). By that standard, I invented diamondoid nanobot bacteria this morning (I just didn’t complete the additional step where I _actually succeeded_ in doing so).

Again, we could use this trick to make as many stages as we want:

1: The AI must take over the world  
2: It must actually succeed at Step 1  
3: It must actually succeed at Step 2  
\[…\]  
30: It must actually succeed at Step 29

Since AI catastrophe requires a 30-stage process, if we assume that each step has only a 50% probability of success, the total chain has only 1/2^30 probability - vanishingly small!

**Moving on to C -** The third risk from multiple stage models is that they implicitly claim there is only one way to achieve the outcome - the one where every link in a specific chain is achieved - whereas in fact there may be multiple paths.

For example, Pinker’s first stage asserts that an AI _absolutely must_ be able to create diamondoid bacteria-based nanobots in order to cause catastrophe. I don’t think I have ever even mentioned these as a possibility; Pinker lifted this from one paragraph of [a 2022 Eliezer Yudkowsky essay](https://www.lesswrong.com/posts/uMQ3cqWDPHhjtiesc/agi-ruin-a-list-of-lethalities), which specifically mentioned that there were many other routes and you shouldn’t over-index on this one. In AI 2027, the AIs release a bioweapon, then kill the last few humans by shooting them (there are lots of robot drones); [last weekend’s post goes into more detail](https://www.astralcodexten.com/p/how-could-ai-kill-all-humans). When I asked Claude for its probability that “far above human level” AI comes into existence - rather than demanding an AI capable of building the nanobots in particular - its estimate increased from 60% to 85% [^note-3].

I claim that the reason my multiple stage fallacy experiments only decreased the probability by 50%, but Pinker’s must somehow be decreasing it by 90% or more, is that my experiments studied reasonable mistakes that honest people could make. Pinker’s attempt at staging is neither reasonable nor honest, and so no fair experiment could capture it.

### IV. All The World’s A Stage ^iv-all-the-worlds

How do we square the dangers of the multiple stage fallacy with Tetlock’s “commandment” to “break seemingly intractable problems into tractable sub-problems”, and the high frequency of multiple-stage reasoning among superforecasters?

One possibility is that staging is unusually responsive to hidden biases - a finger on the scale. If you are honestly splitting something into stages, you may get little negative effect (in the experiment, an AI asked to stage deliberately while looking at the entire chain did only 12% worse than one that didn’t stage at all), and this may be counterbalanced by the improved simplicity. If you are splitting something into stages while secretly hoping it comes out low, the staging gives your bias so many degrees of freedom to work with that you achieve entirely new levels of ability to shoot yourself in the foot.

For example, both Pinker and Silver ask the reader to imagine that the probability of each stage is 50% - a sort of “Look! There’s nothing up my sleeve!” move which only makes sense in the context of a biased presenter trying to convince a skeptical audience. But this virtually guarantees one of the Multiple Stage Fallacy failure modes - the type of inappropriate underconfidence which fails to assign 97% or 99% to redundant stages. A real forecaster wouldn’t assign 50% chances to stages willy-nilly, so they would effortlessly avoid this failure mode.

Another possibility is that sure, staging always runs low, but forecasters who use it regularly adjust for this failure mode. Contra Pinker and the other people who pretend that it’s just AI-risk forecasters who quantify subjective uncertainty, and all the _other_ superforecasters are doing some special totally-different process where all their numbers are handed to them directly by God, most forecasts involve some attempt to translate intuitions into numbers. Most people have trained their intuition-quantifying machinery on direct forecasts, in which case it will run low on multiple-stage forecasts. But if someone regularly trains it on multiple-stage forecasts, maybe it will run properly there (and high on direct forecasts?)

My overall conclusion is that staging continues to be a useful tool in the hands of honest forecasters, but should be treated with extreme suspicion in the hands of a polemicist trying to demonstrate how very unlikely something is. Especially if they appeal to how six stages all have a probability of fifty percent. And _especially_ especially if they use the word “gantlet” [^note-4].

[^note-1]: Silver says “2%”, but if you actually do the math, his calculation gives 1.5625%, which he apparently rounds up to two.
[^note-2]: Technically “12 - 15%”, but I took the midpoint. This is a different version of the Ossoff question than in the original experiment, which used slightly unnatural AI-generated stages.
[^note-3]: Technically 80%, but 5%pp of the remainder was because the AI safety community would implement a pause and prevent it, which I consider it unfair to count in a situation like this.
[^note-4]: In the spirit of making data public, [here](https://claude.ai/share/65c21db9-8891-41a4-97ac-aa8ed98525e5) is the Claude transcript of me running the various experiments discussed in this post. It doesn’t include some of the specific probability elicitation questions because I did them in incognito mode lest they be influenced by previous entries in the chain.
