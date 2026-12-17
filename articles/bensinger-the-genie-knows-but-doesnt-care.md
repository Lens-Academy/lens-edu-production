---
title: "The genie knows, but doesn't care"
author:
  - "Rob Bensinger"
source_url: "https://www.lesswrong.com/posts/NyFuuKQ8uCEDtd2du/the-genie-knows-but-doesn-t-care"
published: 2013-09-06
created: 2026-12-15
accessed: 2026-12-15
llm-review:
  date: 2026-12-15
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-15
    kind: "live"
description:
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

**Followup to**: [The Hidden Complexity of Wishes](https://www.lesswrong.com/lw/ld/the_hidden_complexity_of_wishes/), [Ghosts in the Machine](https://www.lesswrong.com/lw/rf/ghosts_in_the_machine/), [Truly Part of You](https://www.lesswrong.com/lw/la/truly_part_of_you/)

**Summary**: If an artificial intelligence is smart enough to be dangerous, we'd intuitively expect it to be smart enough to know how to make itself safe. But that doesn't mean all smart AIs are safe. To turn that capacity into actual safety, we have to program the AI at the outset — before it becomes too fast, powerful, or complicated to reliably control — to _already_ care about making its future self care about safety. That means _we_ have to understand how to code safety. We can't pass the entire buck to the AI, when only an AI we've already safety-proofed will be safe to ask for help on safety issues! Given the **[five theses](http://intelligence.org/2013/05/05/five-theses-two-lemmas-and-a-couple-of-strategic-implications/)**, this is an urgent problem if we're likely to figure out how to make a decent artificial programmer before we figure out how to make an excellent artificial ethicist.

---

I summon a superintelligence, calling out: 'I wish for my values to be fulfilled!'

The results fall short of pleasant.

Gnashing my teeth in a heap of ashes, I wail:

_Is the AI too stupid to understand what I meant? Then it is no superintelligence at all!_

_Is it too weak to reliably fulfill my desires? Then, surely, it is no superintelligence!_

_Does it hate me? Then it was deliberately crafted to hate me,_ _for chaos predicts indifference._ ———_But, ah! no wicked god did intervene!_

Thus disproved, my hypothetical implodes in a puff of logic. The world is saved. You're welcome.

On this line of reasoning, [Friendly Artificial Intelligence](http://wiki.lesswrong.com/wiki/Friendly_artificial_intelligence) is not difficult. It's _inevitable_, provided only that we _tell_ the AI, 'Be Friendly.' If the AI doesn't understand 'Be Friendly.', then it's too dumb to harm us. And if it does understand 'Be Friendly.', then designing it to follow such instructions is childishly easy.

The end!

...

Is the missing option obvious?

...

What if the AI isn't sadistic, or weak, or stupid, but just _**doesn't care**_ what you Really Meant by 'I wish for my values to be fulfilled'?

When we see a [Be Careful What You Wish For](http://tvtropes.org/pmwiki/pmwiki.php/Main/LiteralGenie) genie in fiction, it's natural to assume that it's a [malevolent trickster](http://tvtropes.org/pmwiki/pmwiki.php/Main/JackassGenie) or an [incompetent bumbler](https://www.lesswrong.com/r/discussion/lw/i1h/the_idiot_savant_ai_isnt_an_idiot/). But a _real_ Wish Machine wouldn't be a [human in shiny pants](https://www.lesswrong.com/lw/so/humans_in_funny_suits/). If it paid heed to our verbal commands at all, it would do so in whatever way best fit [its own values](https://www.lesswrong.com/lw/h0k/arguing_orthogonality_published_form/). Not necessarily the way that best fits ours.

### Is indirect indirect normativity easy? ^is-indirect-indirect-normativity

> _"If the poor machine could not understand the difference between 'maximize human pleasure' and 'put all humans on an intravenous dopamine drip' then it would also not understand most of the other subtle aspects of the universe, including but not limited to facts/questions like:_ _'If I put a million amps of current through my logic circuits, I will fry myself to a crisp',_ _or_ _'Which end of this Kill-O-Zap Definit-Destruct Megablaster is the end that I'm supposed to point at the other guy?'._ _Dumb AIs, in other words, are not an existential threat._ \[...\]
> 
> _"If the AI is (and always has been, during its development) so confused about the world that it interprets the 'maximize human pleasure' motivation in such a twisted, logically inconsistent way, it would never have become powerful in the first place."_
> 
>             —[Richard Loosemore](http://ieet.org/index.php/IEET/more/loosemore20121128)

If an AI is sufficiently intelligent, then, yes, it should be able to model us well enough to make precise predictions about our behavior. And, yes, something functionally akin to our own [intentional strategy](http://mind.ucsd.edu/syllabi/06-07/Phil285/readings/true-believers.pdf) could conceivably turn out to be an efficient way to predict linguistic behavior. The suggestion, then, is that we solve Friendliness by method A —

-   A. Solve the **Problem of Meaning-in-General** in advance, and program it to follow our instructions' _real_ meaning. Then just instruct it 'Satisfy my preferences', and wait for it to become smart enough to figure out my preferences.

— as opposed to B or C —

-   B. Solve the **Problem of Preference-in-General** in advance, and directly program it to figure out what our human preferences are and then satisfy them.

-   C. Solve the **Problem of Human Preference**, and explicitly program our particular preferences into the AI ourselves, rather than letting the AI discover them for us.

But there are a host of problems with treating the mere revelation that A is an option as a solution to the Friendliness problem.

1\. You have to actually code the seed AI to understand what we mean. You can't just tell it 'Start understanding the True Meaning of my sentences!' to [get the ball rolling](https://www.lesswrong.com/lw/rs/created_already_in_motion/), because it may not yet be sophisticated enough to grok the True Meaning of 'Start understanding the True Meaning of my sentences!'.

2\. The Problem of Meaning-in-General may really be ten thousand heterogeneous problems, especially if 'semantic value' isn't a [natural kind](https://www.lesswrong.com/lw/o0/where_to_draw_the_boundary/). There may not be a single simple algorithm that inputs any old brain-state and outputs what, if anything, it 'means'; it may instead be that different types of content are encoded very differently.

3\. The Problem of Meaning-in-General may subsume the Problem of Preference-in-General. Rather than being able to apply a simple catch-all Translation Machine to any old human concept to output a reliable algorithm for applying that concept in any intelligible situation, we may need to already understand how our beliefs and values work in some detail before we can start generalizing. On the face of it, programming an AI to _fully_ understand 'Be Friendly!' seems at least as difficult as just programming Friendliness into it, but with an added layer of indirection.

4\. Even if the Problem of Meaning-in-General has a unitary solution and doesn't subsume Preference-in-General, it may still be harder if semantics is a subtler or more complex phenomenon than ethics. It's not inconceivable that language could turn out to be more of a kludge than value; or more variable across individuals due to its evolutionary recency; or more complexly bound up with culture.

5\. Even if Meaning-in-General is easier than Preference-in-General, it may still be extraordinarily difficult. The meanings of human sentences can't be fully captured in any simple string of necessary and sufficient conditions. '[Concepts](https://www.lesswrong.com/lw/8ms/review_of_machery_doing_without_concepts/)' are just especially context-insensitive bodies of knowledge; we should not expect them to be uniquely reflectively consistent, transtemporally stable, discrete, easily-identified, or introspectively obvious.

6\. It's clear that building stable preferences out of B or C would create a Friendly AI. It's not clear that the same is true for A. Even if the seed AI understands our commands, the 'do' part of 'do what you're told' leaves a lot of dangerous wiggle room. See section 2 of [Yudkowsky's reply to Holden](https://www.lesswrong.com/lw/cze/reply_to_holden_on_tool_ai/). If the AGI doesn't already understand and care about human value, then it may misunderstand (or _misvalue_) the component of responsible request- or question-answering that depends on speakers' implicit goals and intentions.

7\. You can't appeal to a superintelligence to tell you what code to first build it with.

The point isn't that the Problem of Preference-in-General is unambiguously the ideal angle of attack. It's that the linguistic competence of an AGI _isn't_ unambiguously the right target, and also isn't _easy_ or _solved_.

Point 7 seems to be a special source of confusion here, so I feel I should say more about it.

### The AI's trajectory of self-modification has to come from somewhere. ^the-ais-trajectory-of

> _"If the AI doesn't know that you really mean 'make paperclips without killing anyone', that's not a realistic scenario for AIs at all--the AI is superintelligent; it has to know. If the AI knows what you really mean, then you can fix this by programming the AI to 'make paperclips in the way that I mean'."_
> 
>             —[Jiro](https://www.lesswrong.com/lw/ld/the_hidden_complexity_of_wishes/9nlh)

The genie — if it bothers to even consider the question — should be able to understand what you mean by 'I wish for my values to be fulfilled.' Indeed, it should understand your meaning better than _you_ do. But superintelligence only implies that the genie's _[map](http://wiki.lesswrong.com/wiki/The_map_is_not_the_territory)_ can compass your true values. Superintelligence doesn't imply that the genie's _utility function_ has terminal values pinned to your True Values, or to the True Meaning of your commands.

The critical mistake here is to not distinguish the [**seed AI**](http://wiki.lesswrong.com/wiki/Seed_AI) we initially program from the **superintelligent wish-granter** it self-modifies to _become_. We can't use the genius of the superintelligence to tell us how to program its own seed to become the sort of superintelligence that tells us how to build the right seed. [Time](https://www.lesswrong.com/lw/fok/causal_universes/) doesn't work that way.

We can delegate most problems to the FAI. But the one problem we can't safely delegate is the [problem](https://www.lesswrong.com/lw/ld/the_hidden_complexity_of_wishes/) of coding the seed AI to produce _the sort of superintelligence to which a task can be safely delegated_.

When you write the seed's utility function, _you_, the programmer, don't understand everything about the nature of human value or meaning. That imperfect understanding _remains_ the causal basis of the fully-grown superintelligence's actions, _long after_ it's become smart enough to fully understand our values.

Why is the superintelligence, if it's so clever, stuck with whatever meta-ethically dumb-as-dirt utility function we gave it at the outset? Why can't we just pass the fully-grown superintelligence the buck by instilling in the seed the instruction: 'When you're smart enough to understand Friendliness Theory, ditch the values you started with and just self-modify to become Friendly.'?

Because that sentence has to _actually be coded in_ to the AI, and when we do so, there's no [ghost in the machine](https://www.lesswrong.com/lw/rf/ghosts_in_the_machine/) to know exactly what we mean by 'frend-lee-ness thee-ree'. Instead, _we_ have to give it criteria _we_ think are good indicators of Friendliness, so it'll know what to self-modify toward. And if one of the landmarks on our 'frend-lee-ness' road map is [a bit off](https://www.lesswrong.com/lw/y3/value_is_fragile/), we lose the world.

**Yes**, the UFAI will be able to solve Friendliness Theory. But if we haven't already solved it on our own power, we can't _pinpoint_ Friendliness in advance, out of the space of utility functions. And if we can't pinpoint it with enough detail to draw a road map to it and it alone, we can't program the AI to _care_ about conforming itself with that particular idiosyncratic algorithm.

**Yes**, the UFAI will be able to self-modify to become Friendly, if it so wishes. But if there is no seed of Friendliness already at the heart of the AI's decision criteria, no argument or discovery will [spontaneously change its heart](https://www.lesswrong.com/lw/rn/no_universally_compelling_arguments/).

And, **yes**, the UFAI will be able to simulate humans accurately enough to know that its own programmers would wish, if they knew the UFAI's misdeeds, that they had programmed the seed differently. But what's done is done. Unless we ourselves figure out how to program the AI to terminally value its programmers' True Intentions, the UFAI will just shrug at its creators' foolishness and carry on converting the Virgo Supercluster's available energy into [paperclips](http://wiki.lesswrong.com/wiki/Paperclip_maximizer).

And if we _do_ discover the _specific lines of code_ that will get an AI to perfectly care about its programmer's True Intentions, such that it reliably self-modifies to better fit them — well, then that will just mean that we've solved Friendliness Theory. The clever hack that makes further Friendliness research unnecessary _is_ Friendliness.

### Not all small targets are alike. ^not-all-small-targets

Intelligence on its own does not imply Friendliness. And there are three big reasons to think that AGI may arrive before Friendliness Theory is solved:

**(i) Research Inertia.** Far more people are working on AGI than on Friendliness. And there may not come a moment when researchers will [suddenly realize](https://www.lesswrong.com/lw/hp5/after_critical_event_w_happens_they_still_wont/) that they need to take all their resources out of AGI and pour them into Friendliness. If the status quo continues, the default expectation should be UFAI.

**(ii) Disjunctive Instrumental Value.** Being more intelligent — that is, better able to [manipulate diverse environments](https://www.lesswrong.com/lw/vb/efficient_crossdomain_optimization/) — is of instrumental value to nearly every goal. Being Friendly is of instrumental value to barely any goals. This makes it more likely by default that short-sighted humans will be interested in building AGI than in developing Friendliness Theory. And it makes it much likelier that an _attempt_ at Friendly AGI that has a slightly defective goal architecture will retain the instrumental value of intelligence than of Friendliness.

**(iii) Incremental Approachability.** Friendliness is an all-or-nothing target. Value is [fragile and complex](http://intelligence.org/files/ComplexValues.pdf), and a half-good being editing its morality drive is at least as likely to move toward 40% goodness as 60%. Cross-domain efficiency, in contrast, is _not_ an all-or-nothing target. If you just make the AGI _slightly_ better than a human at improving the efficiency of AGI, then this can snowball into ever-improving efficiency, even if the beginnings were clumsy and imperfect. It's easy to put a reasoning machine into a feedback loop with reality in which it is differentially rewarded for being smarter; it's hard to put one into a feedback loop with reality in which it is differentially rewarded for picking increasingly correct answers to ethical dilemmas.

The ability to productively rewrite software and the ability to perfectly extrapolate humanity's True Preferences are two different skills. (For example, humans have the former capacity, and not the latter. Most humans, given unlimited power, would be unintentionally Unfriendly.)

It's true that a sufficiently advanced superintelligence should be able to acquire both abilities. But _we_ don't have them both, and _a pre-[FOOM](http://yudkowsky.net/singularity/schools) self-improving AGI_ ('seed') need not have both. Being able to program good programmers is all that's required for an intelligence explosion; but being a good programmer _doesn't_ imply that one is a superlative moral psychologist or moral philosopher.

So, once again, we run into the problem: **The seed isn't the superintelligence.** If the programmers don't know in mathematical detail what Friendly code would even _look like_, then the seed won't be built to _want_ to build toward the right code. And if the seed isn't built to _want_ to self-modify toward Friendliness, then the superintelligence it sprouts _also_ won't have that preference, _even though_ — unlike the seed and its programmers — the superintelligence _does_ have the domain-general 'hit whatever target I want' ability that makes Friendliness easy.

And that's why some people are worried.
