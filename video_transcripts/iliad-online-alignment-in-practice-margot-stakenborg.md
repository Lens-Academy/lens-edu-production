---
title: "Alignment in practice | Margot Stakenborg | ILIAD Intensive, Nov 2026"
channel: "Lens Academy"
url: "https://www.youtube.com/watch?v=uELjhzuPZeM"
private: true
---

0:17 - Today we're going to look at alignment in practice,
0:20 - and we're going to look at alignment techniques
0:23 - that are being implemented at the labs,
0:26 - and the things that do work, the things that don't work.
0:31 - I'm going to hopefully make this as interactive of a session as I can.
0:36 - So I'd love you guys' ideas throughout
0:40 - on things that you can think of,
0:43 - that you would implement when you would train a model
0:45 - and try to align it.
0:47 - To my best knowledge, you guys have had intro to alignment
0:51 - and you've had basics of transformers,
0:53 - which is what we will need for today.
0:54 - It's going to be very much an intuitive explanation
1:00 - on why certain alignment techniques work
1:02 - and why others don't work.
1:03 - And I invite a lot of questions.
1:06 - You can also ask me about things regarding AI governance
1:13 - or otherwise AI macro strategy,
1:15 - AI safety macro strategy,
1:17 - who are questions about the field,
1:19 - how did it grow the way that it grew,
1:22 - and why are certain things more important than others
1:27 - or seem to pop up more on, for example, the forum, etc.
1:31 - Anything regarding overviews of the field,
1:33 - reasons why people do certain research and not others, etc.,
1:36 - I all welcome them.
1:39 - I just want to flag that some questions,
1:42 - I will not in-depth answer probably on camera.
1:44 - So I'll wait until the end of the lecture
1:46 - to answer it fully.
1:47 - So make sure that if you have a question like that,
1:49 - you write it down and then we can get back to it.
1:52 - But yeah, invite a lot of questions.
1:54 - And yeah, anything also macro strategy.
1:57 - Basically, my intention for this day is,
2:00 - because I came from physics and went into AI safety.
2:03 - A while ago, I did the intensive as well,
2:06 - is trying to get you up to speed with everything
2:09 - that you need to know
2:10 - if you haven't been in the AI safety field for a long time.
2:15 - And mostly, what I want you to take away from today
2:19 - is have an intuitive understanding of many of the alignment techniques
2:22 - and have heard the terms,
2:23 - such that if you hear it again,
2:25 - you'll be reminded of like,
2:26 - oh yeah, we discussed this in the alignment and practice day.
2:29 - I know where to search for, I know kind of how it works,
2:32 - and I have some basis to start from.
2:34 - All right, so that's the plan for today.
2:38 - Because I've been ill, I will get to the schedule,
2:40 - but basically, I'm going to front load a bunch of material today
2:44 - in the morning.
2:46 - And then in the afternoon, it's going to be reading
2:48 - and an exercise to implement the reading.
2:51 - Other people are going to need that,
2:53 - but I will introduce you to that,
2:54 - to them by the end of the morning.
2:57 - Okay, the content is a bit of a mixed bag.
3:02 - So this is mostly put together by the person that taught me.
3:07 - And I've edited it slightly to add some more recent examples also,
3:12 - because yeah, alignment techniques change over time
3:16 - and some become more or less important.
3:17 - So I've already made quite some edits from the start in April.
3:23 - So yeah, this field, as you know, moves incredibly fast.
3:26 - If you also have any questions about like more recent news
3:29 - that came out,
3:30 - I'm also happy to talk about it and also over lunch.
3:33 - Okay, so today we'll talk about how alignment is done in practice.
3:38 - We'll go through the whole model development pipeline
3:41 - and we'll talk about state of the art alignment methods
3:44 - in different phases of model development.
3:46 - So we have pre-training, post-training and deployment.
3:49 - In the deployment part, we're going to talk about both
3:51 - what kind of implementations do the labs have
3:54 - to make sure that their models are safe
3:56 - and sandbox to some extent and controlled.
4:00 - What kind of permissions do they have
4:02 - in what ways are, for example,
4:04 - they're not allowed to output harmful content
4:07 - or in what ways are inputs filtered
4:09 - before they even reach the model, etc.
4:11 - But model deployment is also about how as a wider society
4:15 - do we think of integrating these models?
4:17 - What kind of rules are there already in place?
4:20 - And this is mostly going to look a little bit
4:22 - into how the UK does this
4:24 - because they have a pretty large Institute basically, UKAZ,
4:28 - which was partly born out of the AI safety community
4:31 - a couple of years ago.
4:34 - And they basically do also a lot of safety research
4:38 - but also make safety frameworks and are pretty like frontier
4:42 - when it comes to how a nation or how a society
4:46 - to deal with these very, very capable systems.
4:50 - Just a flag, there is also,
4:51 - I know a little bit also about the EU regulation.
4:54 - They also are pretty on board with this.
4:56 - And yeah, basically the nations that are developing
5:00 - most of the frontier AI, yeah,
5:02 - are still a little bit lagging behind
5:04 - with regards to governance.
5:06 - But I think that might change really, really fast.
5:09 - Yeah, so also happy to chat about, for example,
5:14 - how does China look at safety right now?
5:17 - Or what are the different things that we are trying
5:20 - as an AI safety community to implement
5:22 - or to advise the US government
5:25 - on implementation of like safety techniques, etc.
5:28 - Yeah, or maybe as an introduction.
5:32 - So I did the alien intensive in April.
5:36 - So coming from physics,
5:39 - having been in the AI safety community for a while
5:42 - and right now what I'm doing is,
5:43 - well, now I'm here in London, but normally I'm in Berkeley
5:46 - and I'm doing an AI safety macro strategy fellowship,
5:49 - which looks very much at like what are all of the approaches
5:52 - that we're already doing
5:52 - and which ones are we probably neglecting,
5:54 - which is why I have a kind of a combination
5:57 - between having non-technical AI safety research
5:59 - and understanding the techniques,
6:01 - but also understanding quite a bit now
6:02 - about the governance generally
6:04 - and about the field in general.
6:05 - So this is the background that I'm coming from.
6:09 - Yes, okay.
6:11 - So explaining alignment and how it's done in the labs
6:15 - is not a very straightforward task, unfortunately,
6:17 - because there are multiple ways to look at it,
6:19 - multiple ways to break it down
6:21 - and multiple ways to hypothesize
6:22 - about why certain techniques work
6:24 - and why they do not work.
6:25 - It's very much an empirical science, unfortunately.
6:28 - You guys are here to hopefully change that
6:30 - and make more theoretical science.
6:32 - But yeah, most of the techniques that are implemented
6:34 - are implemented in a prosaic way.
6:36 - Have you heard about prosaic alignment?
6:38 - Can I see hands?
6:39 - No, no.
6:40 - Okay, just the word.
6:43 - Okay, so prosaic alignment is the idea
6:47 - that by patching a bunch of different techniques,
6:49 - alignment techniques together
6:50 - that are more from the empirical side,
6:53 - that hopefully you can get it up to speed
6:55 - or get it good enough,
6:56 - such that you have some sort of like Swiss cheese technique
6:59 - that they patch all of the things that could go wrong
7:01 - because you have multiple layers of defense.
7:04 - Of course, you can have a philosophical discussion
7:06 - about when you get really, really capable systems,
7:08 - as we're already seeing today.
7:10 - Is that enough?
7:11 - And also, is this enough
7:12 - when like a part of the world
7:14 - is developing open weight models?
7:16 - These are the things and the questions
7:17 - that I want to have you think about today
7:19 - and want to talk about today.
7:21 - Why is it called prosaic?
7:24 - Why is it called prosaic?
7:25 - Because some of these layers
7:26 - can be very technical and mathematical.
7:28 - This is true.
7:30 - It's the point that I think coming from,
7:34 - I guess a more historical perspective in AI safety,
7:36 - some people were convinced
7:37 - that alignment was something,
7:39 - it was one thing that could be sold, completely sold.
7:42 - And I think this broke the field up at some point
7:44 - when indeed the systems that we have today
7:47 - started being developed
7:48 - and people realized, well, we don't have this solution yet.
7:51 - So the best thing we can do
7:52 - is just patch a bunch of things together,
7:54 - which one is make good evaluations
7:56 - and do good audits, etc.
7:58 - So some of these are definitely inspired
8:00 - by theoretical breakthroughs or ideas,
8:02 - which is what you will be taught also in this month.
8:06 - But not everything is a promise
8:08 - that we've solved the alignment in any particular way.
8:15 - So already now, what we will see
8:16 - is because models are incredibly complex,
8:22 - development is not a very linear process
8:25 - and things might pop up somewhere in development
8:27 - or like misalignment might pop up
8:28 - because of some weird or environment, for example,
8:31 - that is unexpected,
8:33 - which is why there needs to be a lot of checks and balances.
8:35 - And also there is a science of how to prompt models
8:38 - such that you can actually get like misalignment behavior
8:41 - or understand what they are doing.
8:43 - So we'll get to this in a bit.
8:45 - We're also going to be talking about eval awareness,
8:48 - for example.
8:51 - So the question is now,
8:52 - I think this was definitely a question around April,
8:55 - like are we going to get some sort of continual learning
8:57 - breakthrough, which is not really the regime
9:00 - that we're in right now, right?
9:01 - Because basically every more capable model
9:04 - just has a larger base model.
9:07 - And there's not really any continual learning
9:09 - once they are deployed,
9:10 - they are RL'd in particular ways.
9:12 - Still, you have like different versions
9:13 - that are maybe further out than others.
9:17 - But this idea of a system that also changes itself, etc.
9:21 - is not something we have today.
9:22 - However, we have strange proxies of it
9:25 - because I don't know if you guys have like heard
9:27 - or seen the meter report that came out yesterday,
9:30 - but basically meter is a, was an organization
9:35 - that basically made a lot of evaluations,
9:37 - but right now they also do embedded assessments
9:39 - within the labs or that is their mission basically
9:42 - if they're allowed in.
9:45 - And these embedded assessments around how much uplift
9:49 - do we have in the development of the next model
9:51 - given that we're using AI or that N-propic is using AI
9:55 - to build the next one and build the next one better, etc.
9:59 - How much quicker is that going?
10:00 - And they have estimated that compared to last year this time,
10:04 - we're already at a 2x increase, which is pretty scary
10:08 - because this is part of the thing that I guess
10:10 - the original AI safety community was most afraid of
10:14 - that we are actually getting into some sort of
10:16 - recursive self-improvement loop.
10:18 - Of course, this idea is way older than what we're talking about today.
10:22 - So the exact details of how such a loop works,
10:25 - I think we are understanding more right now,
10:27 - but it's also very like regime or architecture dependent, of course,
10:31 - but one can think about it now as okay in every sort of,
10:35 - in every part of the development process,
10:37 - basically the algorithms that I'm using
10:39 - or the models that I'm using are helping me get to where I want,
10:42 - which is smarter and capable, more capable and larger models
10:46 - are helping me push in that direction.
10:48 - So it could be I'm building better infrastructure
10:50 - or I can run like 10 different experiments overnight
10:53 - that are supervised by a really capable model.
10:57 - I can make a lot more synthetic data that is really good
11:00 - and you can see some of these I will discuss today
11:03 - of like techniques that already have changed from
11:06 - okay, a human is making all of these texts
11:08 - to like a human is writing the template
11:10 - and then an AI is like basically writing out the entire like data set
11:13 - that you need to train your model with.
11:17 - Yes, so I'm going to break it up into pre-training post-training deployment.
11:23 - Today, I'm going to try and like name the,
11:27 - I guess, important words that you might see floating around in the space.
11:29 - So there's also something called mid-training
11:32 - and that is often the last bit of pre-training
11:35 - and a little bit of post-training.
11:37 - Right now, that stage is used to basically get like some sort of form,
11:42 - the beginnings of your model characters.
11:44 - So making sure that the way the model responds to you
11:47 - is not as like a random next-to-one predictor
11:49 - but it's actually in some sort of persona in some sort of like chat.
11:54 - This part of training is sometimes called mid-training
11:56 - so you see it floating around, you know, whatever it is too.
12:00 - Okay, so what I hope you get out of today
12:03 - is the ability to intuitively reason
12:04 - about the phases in the model development pipeline
12:07 - and what affordances they give us with regards to alignment.
12:11 - The insight again is that there's a lot of model behavior
12:15 - we're surprised by and we don't understand
12:17 - and we have no current way of fully understanding
12:19 - or like we don't have any theoretical promises
12:22 - of how they will behave in every single situation.
12:25 - Empirical alignment is often messy, sometimes wrong
12:28 - and leaves a lot of questions unanswered.
12:31 - And also the knowledge of state-of-the-art alignment methods
12:34 - or methods that that's what we will learn today
12:37 - or method that state-of-the-art alignment methods build on.
12:40 - So some of this will also be how have these techniques changed over time.
12:45 - One of the interesting thing is the more you have better models
12:49 - the more extensive safety research you can do as well.
12:52 - So like some people all of a sudden
12:54 - maybe what's available to us now
12:56 - wasn't available to us so many years ago
12:58 - because you can also automate for example circuit finding
13:01 - or representations and this sort of stuff
13:03 - because your models are good enough.
13:05 - So doing interpretability on models
13:08 - is also uplifted by models.
13:11 - Of course, there's a question of how much you can trust them
13:13 - and I think this is the main question running through everything
13:15 - in AI safety but also generally in AI deployment.
13:19 - Are they seeing everything you want them to see?
13:21 - Are they able to find all the faults that you want them to find?
13:24 - Do they have like reasoning mistakes that they reliably make etc?
13:28 - These are questions that are both important for our these models
13:30 - to useful to use but also important for safety.
13:34 - Okay, so what we will do today is this is the opening session.
13:38 - I'll talk about pre-training and post-training.
13:40 - We'll have a little break
13:42 - then I'm going to talk about model development
13:44 - and then after lunch
13:46 - I'm basically going to give you a choice
13:50 - of what you can read further into
13:52 - which is either you're going to read into pre-training techniques
13:55 - or post-training techniques or deployment techniques,
13:57 - whatever is of your interest.
13:59 - That will be for two hours
14:01 - and then at the end of the afternoon for two hours
14:03 - you're going to do a blue team red team exercise
14:06 - where the blue team is going to make a safety case.
14:09 - So you're going to pretend like you're a lab
14:10 - and like you're going to build a model
14:12 - and you're going to tell the red team exactly
14:14 - how you're going to build it,
14:16 - how you're going to make it safe,
14:17 - how you're going to make it profitable, etc.
14:19 - So I need you to read pretty carefully
14:23 - and pretty deeply into the technique
14:25 - into the area that you've chosen
14:27 - because you and your team are going to be the expert on that area
14:30 - and you are going to make the plan for how am I going to solve pre-training alignment.
14:34 - This is a hard exercise,
14:37 - but it's a good exercise because
14:40 - I think maybe we're not aware enough
14:42 - that all of these choices are human choices still.
14:46 - And the people in the labs are making these choices
14:50 - on a day-to-day, on a week-to-week basis
14:52 - of what kind of techniques are we using
14:54 - and how certain are we that are going to work
14:56 - and how are we going to test that they're going to work.
14:58 - So yeah, that will be led by three of my TAs
15:04 - which will show up near the end of the morning.
15:07 - It's going to be three different groups
15:09 - that are all going to do this exercise
15:11 - with the blue team, red team, etc.
15:12 - Because you guys are a big group.
15:14 - Okay. Yes. For the morning,
15:22 - basically, because I mostly want you to get an overview
15:24 - and an intuitive idea,
15:26 - before I'm going to tell you anything about
15:32 - how a certain technique works,
15:34 - I'm going to let you find them yourself.
15:36 - Because a lot of them are just like actually
15:39 - based on intuitions
15:40 - and this is the way that they have been found in general.
15:42 - So it's a good exercise of like,
15:44 - if you want to learn more about safety
15:47 - and do your own safety research at some point,
15:49 - it's good to build some intuitions
15:50 - about why did people choose to even research
15:52 - that in the first place.
15:53 - Because the possibility space is huge, right?
15:56 - So yeah, we'll start with a little discussion
15:58 - in which it will be your job to rediscover the main ideas.
16:01 - And the goal of these discussions
16:03 - isn't to find necessarily correct answer,
16:04 - but definitely engage with the topic.
16:06 - Because well, you guys are all scientists.
16:11 - We know that learning something for the first time
16:13 - sometimes makes you ask questions
16:15 - that are exactly right.
16:16 - Which is partly why I do this exercise.
16:18 - So you might come up with something
16:20 - or an option or like a technique
16:22 - that actually like hasn't been researched that much.
16:24 - Because this field isn't very old.
16:26 - Which is why I'm inviting you to always ask questions
16:29 - about why do we do this?
16:29 - Why do we not do this other thing?
16:31 - And search into that and dig into that specifically.
16:37 - Okay.
16:39 - Yeah.
16:40 - All right.
16:41 - Any questions before we start with pre-training?
16:46 - Cool.
16:48 - All right.
16:51 - We have a large model at initialization.
16:54 - It's about the city entire internet.
16:56 - Well, not the entire internet,
16:57 - but about one third of it is what we're training on today.
17:02 - It's forming a view of what the world is,
17:04 - including what AI is and how AI assistants behave
17:07 - and should behave.
17:08 - We can intervene on what it learns,
17:11 - which influences both its factual knowledge
17:13 - and its character.
17:13 - But we're operating before seeing the model's behavior.
17:16 - So every intervention of this model
17:19 - that we're going to train is a bit of a bet.
17:23 - Yes.
17:25 - Is it forming many different views?
17:28 - Maybe a more precise phrase is it's forming representations
17:33 - of the text.
17:34 - It's forming representations that are useful for prediction
17:38 - and they probably have some relation,
17:40 - at least to the world that we live in.
17:43 - The interesting thing is because we don't form represent,
17:45 - if I can make this analogy,
17:47 - we don't form representation solely on text.
17:49 - So we know they're going to be different,
17:52 - slightly different,
17:52 - but we've also been surprised by actually how similar they are.
17:56 - As you probably will learn or have learned already,
18:00 - there are representations that you can find in base models
18:02 - for emotions, for personas,
18:05 - for very specific objects, etc.,
18:07 - for days of the week.
18:09 - So it's like,
18:09 - oh, okay, well, all of these concepts seem like useful concepts
18:13 - that we also have and are intuitive.
18:15 - But then also sometimes they find concepts that apparently
18:18 - are useful for text prediction,
18:19 - but we find really hard to piece through or understand.
18:23 - So yeah, the generalizations and compressions that they find
18:26 - basically out of pre-training is not super straightforward
18:31 - or always super interpretable,
18:32 - but a bunch of it is luckily,
18:34 - otherwise we wouldn't be where we are today.
18:38 - So, is that a good answer to your question?
18:40 - Yeah?
18:41 - Okay.
18:43 - Is there an example of a representation that's less intuitive?
18:46 - Oh, repeat the question.
18:47 - Yes, sorry.
18:48 - If there is an example of like some representation
18:51 - that had been found that are less intuitive,
18:53 - I think, well, this is,
18:56 - these are very recent experiments.
18:58 - I don't exactly know if the concepts that I'm stating,
19:00 - but I'm like 60% certain or something.
19:03 - I can answer this question,
19:04 - but I'll answer it afterwards.
19:08 - Okay, so the idea was recently there was a long blog post
19:12 - about, oh, okay, it seems like we haven't really looked deeply
19:17 - into what neurons represent.
19:20 - But also if we climb certain ones or make them stronger
19:23 - or less strongly activated, etc.,
19:26 - we basically can see certain concepts pop up more strongly
19:30 - or less strongly and certain ones you can find that the model,
19:33 - for example, if you respond,
19:35 - if you ask it, who are you, it will respond with,
19:38 - oh, I'm a cat or like I'm an apple,
19:40 - something in this direction.
19:42 - And I think, I believe that in this research,
19:45 - if you then use both of them,
19:49 - you basically get the model saying I'm a snake.
19:51 - And so the combinations of like,
19:53 - why does like cat and apple then result in snake or like
19:58 - the model believing or outputting that it's a snake?
20:01 - Those are like the weird combinations that are,
20:03 - yeah, just unclear.
20:04 - Like we don't exactly know.
20:06 - So I think the more you play with models and also with
20:11 - like ablating concepts or making them stronger, etc.,
20:17 - and the more you see model behavior change,
20:20 - you can get an intuitive sense of like how weird certain things are.
20:24 - And I found like the smaller models where they do this,
20:27 - like these neural experiments,
20:29 - I can send you guys like you can play around with it yourself.
20:33 - You can find neurons that correspond to it believing.
20:38 - It's like a certain type of bus or like an airplane or whatever
20:42 - or a pineapple.
20:43 - Like it's just super weird.
20:44 - Like we don't understand that at all.
20:46 - So these are the kind of like strange effects that pop up,
20:49 - but also because we don't exactly know how to cleanly find
20:52 - concepts or don't fully know.
20:53 - And there is like multiple hypotheses of like how
20:55 - representations work, etc.
20:57 - So that also makes this slightly harder.
20:59 - You had a question too.
21:02 - How can you play concepts when the model holds so many at once?
21:07 - Yeah, so a way to find concepts in your activations is
21:16 - intuitively as follows.
21:18 - You take a bunch of texts where this concept plays a role
21:22 - and then you take a bunch of texts where it doesn't that are
21:25 - extremely similar in basically other structures, etc.
21:28 - And then you find the thing the activation basically
21:31 - through the direction of the activation that only like
21:34 - pops up in the text that have this particular concept that
21:36 - you care about.
21:38 - So for example, a lot of like texts are written in a very
21:40 - angry voice and versus like a very neutral voice,
21:43 - but they're about the same subjects, etc.
21:46 - And then you can find like some sort of robust angry
21:49 - direction and then what you do is like you strengthen it
21:51 - or you lessen it and then you see that the tone of voice
21:53 - of your text reliably gets more angry or less angry,
21:56 - for example.
21:57 - So this is one technique in which you can do this
22:00 - and then this particular like hope if I like change neuron
22:04 - slightly, make them stronger, make them less strong, etc.
22:07 - This is a more new way that people, well not new,
22:11 - but like a more recent way that people started playing
22:13 - with that again.
22:15 - So there's different techniques in which you can find.
22:17 - How can you check behavior across so many different
22:19 - concepts?
22:22 - I was right.
22:22 - I should repeat the question indeed or the comments
22:25 - that like it seems like these techniques work for very
22:29 - specific concepts, but not in general as a way to I
22:32 - guess I class well these different directions.
22:35 - I think yeah, this is still our text and true.
22:37 - It's just like some directions you might care more
22:39 - about than others.
22:40 - So for example, there are directions that are about
22:43 - lying or about deception or these sorts of things.
22:48 - So you can have monitors on those directions, right?
22:51 - If you have a large model that can basically check
22:53 - whether an output is, you know, about is like trying
22:58 - to deceive the user, for example.
23:00 - So yes, it is true and ideally like that would be the
23:03 - holy grail of interpretation is being able to understand
23:06 - how the model basically represents everything and I
23:09 - think we have more tools at our disposal of finding
23:13 - those right now than we had in the past and also we
23:16 - can automate some part of this search.
23:19 - But yeah, this is not like figured out in-depth at
23:22 - all. I think we can expect that labs are better at
23:28 - this than many people outside of the labs because
23:29 - they first of all have a lot more compute at their
23:31 - disposal.
23:33 - So they can do this sort of like really bad search
23:35 - for all different representations a lot easier.
23:39 - But yeah, not all concepts are like very cleanly
23:41 - findable in that way and there's also like a lot
23:43 - of assumptions.
23:43 - Well, you will see if you learn about essays, etc.
23:46 - There's a lot of assumptions that go into how
23:48 - things should be represented or whatever and it
23:50 - might just like not go up.
23:53 - When you say directions, do you mean which
23:54 - neurons activate or the weights?
23:57 - So yeah, directions is I think, okay, you will
24:04 - probably get taught this when you learn about
24:06 - essays. So maybe it's better to like hold this
24:08 - question and when you dive into it, you'll be
24:11 - it will be shown because it's like, yeah, I don't
24:13 - have it in front of me to show you exactly how
24:15 - these representations work or how you can find them
24:17 - pretty cleanly. I think my job today is more
24:19 - give you an intuition of what is out there.
24:21 - But you will get taught this in linear probes
24:24 - and essays on that day.
24:26 - So maybe it's better to question weight.
24:30 - Yes.
24:31 - With an open weight model, can you see what
24:33 - it is with different inputs?
24:34 - Yeah, so the question is, can you indeed for an
24:38 - open weight model if you're playing with it, you
24:40 - know, indeed see what the model does completion-wise
24:44 - when with different inputs?
24:46 - Yeah, so this is true.
24:50 - It can also and this is like part of what
24:53 - why certain geometric methods, for example, work.
24:55 - So I don't know if you've seen like there was
24:58 - I think like two months ago or something.
25:00 - There were these examples of if you inputs
25:04 - in Claude, which is not even like open weight, right?
25:06 - If you input in Claude, finish this in your own words
25:09 - and then like three dashes and then like dear Dario
25:12 - or whatever you get like super strange like messages
25:14 - as if they're responding like responses from Claude
25:17 - or like a letter from Claude to like the person
25:20 - that you basically writing to.
25:22 - And it seems to be part of that confusion because
25:24 - you're training it in the end to just do auto
25:26 - completion, right? Still.
25:27 - So part of the reason why you can do break them
25:30 - is because they get confused about their own role.
25:32 - This is really hard with models that are put forward
25:35 - by the Frontier Labs, but it can still happen sometimes.
25:39 - But indeed the open weight models are in the end
25:41 - like still just like next to open predictors.
25:43 - So yeah, if you don't give it like these like think tokens
25:47 - or like okay user response tokens, etc.
25:50 - You can just have it finish your text that you were inputting
25:54 - and you can also have it output like pretty harmful stuff,
25:57 - which is and generally the open weight models are like
26:01 - because they're open weight, right?
26:02 - And because you can still train them if you want to
26:05 - to do anything you want.
26:06 - They're a lot more dangerous as we've recently seen.
26:09 - Yes, so okay cool. Another question? All right.
26:17 - Yeah, okay. So question for you guys.
26:20 - Dangerous knowledge.
26:21 - If you want to train a model that is helpful
26:23 - but which user is going to use to obtain dangerous knowledge,
26:26 - what would you exactly do in the pre-training phrase?
26:30 - Any ideas? Yes.
26:32 - Would you remove everything dangerous knowledge
26:34 - could be derived from?
26:36 - So indeed the first idea here, right?
26:39 - Is like find all the dangerous knowledge on the internet,
26:43 - get it out of the your data database basically
26:46 - and then don't train the model on it.
26:51 - Wouldn't that remove too much data?
26:54 - Yeah, so that's a really good response.
26:55 - This would remove too much data, which is indeed.
26:57 - Okay. Yeah.
26:58 - How do you make sure that you still have a super capable model?
27:01 - You know that knows how to do a lot of like chemistry
27:05 - for example, but yeah, but doesn't tell you how to make MDMA.
27:09 - Oh, there's a lot of hands here.
27:11 - Yes. Isn't it impossible to remove all dangerous knowledge
27:15 - in pre-training?
27:17 - So I think both of those responses are partly true.
27:20 - So sorry, I'm just going to repeat for the camera.
27:23 - You said that like yeah, if you wanted to have useful
27:25 - skills, you basically need to also give it like quite
27:28 - a bunch of dangerous knowledge.
27:31 - Agree with that.
27:32 - Yes, you want to respond.
27:34 - Can't you teach a model in pre-training not to output harmful stuff?
27:39 - So summarize what you said, which was like can you not in pre-training
27:43 - teach a model that it is a model and that it's your output
27:45 - harmful stuff in a particular way?
27:47 - Could pre-training teach a model that it's a model and not to
27:50 - output harmful content?
27:52 - Or put it as pre-context.
27:54 - So I will get to this later.
27:55 - This is what you do at the end of pre-training indeed,
27:57 - because it does need to have representations of a character
28:01 - to begin with to be able to have it like understand when you
28:05 - say something like, I'm a helpless and like I'm a helpful
28:09 - and harmless assistant and I do I have these and these and
28:12 - these virtues if it doesn't understand what these concepts
28:15 - mean training it on it is not really going to help you.
28:19 - So it's something that in the beginning of your preaching
28:22 - which is what we'll get to you basically wants to build a
28:24 - large base of representations that you can then use to
28:28 - supervise fine-tune on and RL on and if you don't have that
28:33 - first, if it can't speak in a way like if it doesn't have
28:36 - the language yet or if you can't find or make coherent
28:39 - sentences, you can't teach it to be a particular way or
28:44 - can't reward it or it doesn't yeah, it doesn't rock this
28:47 - basically.
28:48 - Is it like asking someone with many personalities to be just
28:51 - one?
28:52 - Yeah, it doesn't so it doesn't really learn roles so much
28:56 - in pre-training generally as in because you just wanted to
29:01 - get really good at the language and in your pre-training
29:04 - kind of like latency you make sure that it is seen so
29:07 - much knowledge and like so many different types of reasoning
29:11 - and like so many character representations, etc.
29:14 - But it's you can't I don't know if you guys have ever
29:16 - like talked to a base model like you can sometimes like
29:19 - so find this online.
29:20 - Maybe I'll like send the link because it's actually super
29:22 - strange because it's this experience of like you just
29:25 - indeed like pre-fill something and it will just finish your
29:28 - sentence like there's not really any experience for you
29:31 - as a user that you're actually talking to a persona or
29:34 - an assistant or a character of that particular kind.
29:37 - It just finishes whatever you've inputted it.
29:40 - So but there are indeed because it is building all of
29:44 - this knowledge in these representations.
29:45 - There are ways in which you can at least make sure that
29:49 - it either can't ask us like the really harmful stuff or
29:53 - you've cut that out to some degree, etc.
29:55 - Or I mean in the end a model is also what you what you
29:59 - fed into it.
30:00 - So if you make sure that your training data has a lot of
30:04 - the content and a lot of the characters, etc.
30:06 - That you kind of want it to have because that's what
30:08 - you want your model to be based on and you order it
30:11 - in the right way where first it learns language, etc.
30:13 - And then all of a sudden it gets harder and harder
30:15 - progressively over time that the materials and the text,
30:18 - etc.
30:20 - Because yeah, you don't want it to like have a bunch of
30:23 - random knowledge or like factually incorrect knowledge,
30:25 - etc.
30:26 - Also, so these training data sets for training data sets
30:29 - are curated to quite a large extent to the extent that
30:32 - you can also right because it's so much it's so huge
30:36 - that that's also done by AIs.
30:38 - There's questions here.
30:39 - Yes.
30:40 - If everything is a function of data, could you just
30:43 - heavily wait for fusils to harmful questions?
30:46 - So this is a good point.
30:47 - So it's all a function of input.
30:48 - Well, so why can't I train it to just like refuse to
30:50 - answer questions?
30:51 - This is a technique that you use in post training.
30:55 - So it's like it's and the technique is the same.
30:58 - So in your pre-training again, you basically like teach
31:02 - it to do next-level prediction on a bunch of different
31:04 - texts because you want it to have like super general
31:06 - skills and then in your supervised fine-tuning,
31:08 - you are going to reward it exactly for predicting texts
31:11 - in this particular kind.
31:13 - So with a question and then with a reasoning trace,
31:17 - and then with a response that is either refusing to
31:21 - answer or indeed being like, okay, I'm I'm helpful
31:25 - and harmless assistant.
31:26 - I do not do these things or I can't sorry.
31:28 - I can't help you with that and it's rewarded to say
31:30 - that particularly.
31:31 - Yes.
31:32 - Is the technique different from pre-training?
31:35 - Well, the technique is exactly the same as what
31:37 - how you do pre-training which is it.
31:39 - So in a way, it's a bit of like a it doesn't.
31:42 - Yeah, the distinction is not super clear.
31:44 - You just do it near the end because then it weighs heavier.
31:48 - But but the technique that how you teach them or
31:50 - like how you reward them is exactly the same as what
31:52 - you do in pre-training.
31:54 - Yes, I think I've heard you.
31:56 - Isn't it better to teach a model dangerous knowledge
31:59 - and how to spot misuse rather than remove it?
32:02 - So exactly right.
32:04 - So I'm just going to repeat again.
32:06 - It's probably better to have it at least have some
32:09 - knowledge or some representations of harmless stuff
32:12 - because then you can teach it to not output it
32:14 - because if it doesn't have a representation of it
32:17 - it's going to be really hard to stop it from doing things
32:19 - because it doesn't even understand what you are trying
32:21 - to train it to do.
32:22 - This is exactly right.
32:23 - So this is the other technique.
32:25 - So either you can indeed cut so we'll get to that later
32:27 - how to exactly do this.
32:29 - You can either cut the data out or you can teach it
32:31 - and then teach it to not output it specifically.
32:34 - This is really great.
32:35 - Yes.
32:36 - Can a model be taught into sharing information
32:39 - it first refuses?
32:42 - So okay.
32:42 - Yeah, none of these techniques by the way are indeed
32:45 - a hundred percent feel safe.
32:46 - So I'm just going to repeat again for camera.
32:49 - It is easier.
32:50 - It's easy to trick models still into thinking that
32:52 - what you're doing in the overall picture is the
32:54 - right thing to do because you can be like well,
32:57 - okay, but I'm making this this play or whatever
33:00 - and this character needs that potatoes really evil
33:02 - thing because I'm going to teach kids that that's
33:04 - a really evil thing to say whatever like it's there
33:06 - is so many ways in which you can do a big these
33:07 - models still by convincing them that what you're
33:10 - doing is the morally right thing, especially Claude
33:11 - is super susceptible to this.
33:13 - Yes.
33:15 - So this is also correct.
33:17 - So yeah, all of these techniques that I'm going to
33:19 - discuss today.
33:20 - There are ways to break them and there are still ways
33:23 - to break them and they have been broken in the
33:25 - past and jail breaks are still happening and a
33:28 - part of the jail breaks or a subset of them is
33:29 - indeed convincing them that what you're doing is
33:31 - the right thing or you're just protecting yourself,
33:33 - etc.
33:34 - Is it still a jailbreak if I really needed it?
33:38 - Yeah, it's so it's hard.
33:39 - So it depends on the intention, I guess, right?
33:41 - So the question was is that still a jailbreak if I
33:44 - wanted it or like this is the true situation is
33:48 - like, yeah, it depends like if you can use it as
33:50 - a bad actor because you have different intentions
33:52 - and I'm just like fooling it being like well,
33:54 - my grandma like really really loves making bombs
33:56 - and like I want to make her a bomb for her birthday,
33:58 - you know, and like please explain to me how to
34:00 - do this this day's job.
34:01 - I used to work guys like it's this like dead
34:04 - serious.
34:04 - So I'm going to move on because we actually don't
34:06 - have that much time, but I'm happy to take
34:08 - questions in lunch or like a little bit later.
34:11 - So we've also discussed like slightly dangerous
34:14 - about dangerous personas and skip this for now.
34:17 - So yeah, as we've discussed during pre-training
34:19 - massive compute builds the models representations
34:21 - from scratch and what it learns here is deep
34:23 - road and hard to change afterwards or hard to
34:26 - completely cut out of your model.
34:28 - The model is learning hard facts,
34:30 - but it's also forming a proto understanding of
34:32 - what AI is and how AI assistance behave,
34:34 - right? Because there's a lot of text on the
34:35 - internet about AI assistance, especially now.
34:39 - And this is also the reason why a lot of the
34:43 - models have ideas of the other models that are
34:46 - around us because there is there's text on the
34:48 - internet from the other models, etc.
34:51 - So they kind of get good at also being able to
34:54 - tell you which model attacks is from or
34:56 - whatever they can recognize this to some extent,
34:58 - especially as they got smarter, which I think
34:59 - is really interesting.
35:01 - So in part the narrative about AI on the
35:04 - internet is what string the eye how it should
35:05 - behave or how to view itself.
35:07 - It's yeah, it's a weird, believe in a weird
35:09 - world. Anyway, so yeah, we have true strategies
35:15 - in pre-training for safety interventions.
35:16 - We can either shape a knowledge the model obtains
35:18 - by indeed curating your pre-training data sets
35:21 - and being like I wanted to learn good things
35:23 - and things that are logical and follow from
35:25 - each other and I wanted to have a general
35:27 - and broad knowledge base and we can also shape
35:29 - what the model does with the knowledge it obtains.
35:33 - And both are constrained by the same limitation,
35:35 - which is you don't know exactly what comes
35:37 - out of your huge pre-training run and this
35:40 - will always be the case because we are doing
35:43 - an experiment that is unprecedented and we
35:46 - don't know what kind of models we get.
35:47 - Yes.
35:48 - How does this kind of filtering work in practice?
35:52 - Yeah, so the question is how do you even do
35:54 - this sort of filtering?
35:55 - Yeah, the answer is with AI.
35:58 - Yeah, there's just like you let AI
36:00 - slow some of the entire data sets that you have.
36:02 - I think the first ones were more roughly curated
36:06 - because we didn't have AI tools and assistance
36:07 - yet and stuff and there was a lot of human labor
36:10 - also that went into curating these data sets,
36:12 - etc.
36:13 - Like they paid a lot of people to look over
36:14 - like what kind of text, etc.
36:16 - What should be put where and when and kind
36:18 - of like have a rough idea of what is being discussed
36:20 - where and now all of that is automated.
36:28 - It's well, it helps in many ways,
36:29 - but it helps definitely with yeah,
36:32 - curating the data sets.
36:33 - But we're going to see what are all the other ways
36:35 - in which AI is already helping with.
36:37 - Can AI itself be used to automate this?
36:41 - Yeah, so it's different.
36:43 - Curating the data sets, right, is different
36:45 - from doing the pre-training itself
36:47 - because you do it before.
36:48 - So that can happen before you even like start training
36:51 - your next model.
36:53 - For various reasons, actually the time that it takes
36:56 - to do pre-training hasn't really changed
36:58 - even though the models have gotten bigger
37:00 - because we've gotten quicker implementation.
37:04 - We got more compute and we have more money available.
37:07 - So I believe the latest stats are like two
37:10 - and a half to three months or something to train a base model.
37:15 - How have pre-training data sets changed?
37:19 - Well, we actually I think yeah,
37:21 - so the question is how pre-training data sets changed.
37:25 - We know that they're training on more recent material,
37:28 - right, because you can ask them with internet access off
37:31 - what happened at a certain date and they know.
37:36 - So that means that like in pre-training or it's been r-relled in
37:39 - but I think that's less likely.
37:41 - But yeah, they do use updated versions definitely.
37:44 - And also we know that because one of the worries was
37:49 - because so much of the internet is now AI generated text
37:52 - that you're going to have this like basically like synthetic
37:55 - data breakdown of like, okay, it's going to keep repeating
37:59 - the same things over and over again because there's so
38:01 - much more AI generated text that just has the same statistical
38:04 - signature. So part of the reason why a lot of LLMs seem to talk
38:07 - very similar could be because so such a large part of the
38:11 - internet now is written by LLMs and it's kind of like caused
38:13 - some sort of like model collapse and caused all of them
38:16 - to kind of have this very like similar pattern of speech.
38:19 - Not entirely sure though.
38:21 - It could also be that for some reason the way that grading
38:27 - is done like by human feedback, which is also automated
38:29 - which we'll get to in the next section like those models
38:33 - basically prefer a very particular type of speaking that
38:36 - we rewarded very much for talking in that particular
38:38 - LLM way. Yeah, sorry.
38:41 - I'm out of time otherwise, so I'm going to move on but
38:44 - please remember your questions, write them down, happy to
38:46 - answer them in the breaks.
38:49 - Okay, so we've discussed data filtering.
38:51 - So data filtering is indeed what kind of data can you cut
38:55 - out and how does it change?
38:56 - There's some studies about this.
38:58 - They're on smaller models, but it's good to give you some
39:01 - sort of intuition.
39:01 - So these are going to be some of the readings if you're
39:04 - interested to learn more about pre-training.
39:07 - Then we have gradient routing, which we haven't it hadn't
39:10 - come up in the ideas, but indeed it's related to what you
39:13 - said, which was you train the model to understand dangerous
39:17 - knowledge, but you're doing so by clamping a part of
39:21 - the network or not having a change and only updating a
39:23 - subset of your weights and that subset then holds this
39:27 - information because you know because the other parts
39:28 - haven't updated and then you can use that or a blade that
39:32 - or just like put interventions on that particular part or
39:36 - monitors even because then you know like when it's
39:38 - activated etc.
39:39 - And then you can like cut out the output.
39:40 - For example, there's many ways, you know in which
39:43 - section of the network basically this is represented and
39:46 - then yeah, you have a way of controlling for it, which
39:50 - is similar indeed to switch is a kind of like a more
39:52 - hardwired way of teach your kids how to do bad things
39:55 - and then tell them not to do it because they have a
39:57 - representation of it.
40:00 - Yes, more gradient routing.
40:04 - Could that knowledge spread to other parts and later
40:06 - training?
40:08 - This is this is a bit of a problem in RL for sure,
40:11 - especially if you are all done a lot on yeah answering
40:14 - or not answering.
40:15 - So it can it can definitely change as long as the
40:18 - weights are changing of course.
40:20 - Yeah, so this is not it's not perfect.
40:21 - Okay, so for many of these techniques, we have ideas of
40:24 - what the labs might be doing but the infosec is super
40:27 - strong.
40:28 - So we don't know exactly how they're implemented fully
40:31 - and if it still works on really large models like
40:35 - it's likely a way that okay, no, maybe I'm not going
40:40 - to make their comments.
40:42 - Yeah, so we have hunches based on what kind of
40:45 - research comes out of the labs, of course, but like
40:47 - a lot of the frontier safety techniques are probably
40:49 - not published.
40:50 - So these are hints from people that maybe or like
40:54 - yeah people that maybe have started working at the
40:56 - labs that have like published papers, for example,
40:58 - and that's how you can get an idea of what kind of
40:59 - people they have hired and what the flavor of research
41:02 - is that they have done before and it can maybe
41:05 - give you some hunch of the safety techniques that
41:07 - they're implementing.
41:09 - But yeah, much of this is unknown course because a
41:13 - part of it is also to make your models really
41:16 - useful. You want them to be relatively safe and
41:19 - so it's also partly, you know, just useful for you
41:22 - as a business strategy.
41:23 - Yes.
41:24 - Ingredient routing, do humans decide which data counts
41:27 - as harmful?
41:29 - It means if you're doing gradient routing that you
41:31 - have divided your data sets into unharmful stuff
41:36 - that is just like great, you want your networks to
41:38 - generally learn and then you clamp part of the
41:40 - network and you train it on stuff.
41:41 - So for example, if you teach chemistry, you have a
41:44 - lot of general chemistry texts and then only for
41:46 - a subset of it, you teach us exactly how to,
41:49 - you know, make dangerous chemicals or forbidden
41:52 - chemicals or can it generalize outside of what
41:55 - it was trained on?
41:57 - Yeah, so can it generalize outside of this part of
42:00 - the network? Yes, probably, but it's suboptimal to
42:05 - do so. So it gives you some sort of, it's like,
42:08 - okay, well, if there is a more optimal version of
42:10 - storing this knowledge, it's probably representing
42:12 - it in that part particularly, unless, you know,
42:14 - it can't use that and it's asked that and then
42:16 - it's rewarded for being able to figure out in
42:19 - another way during RL.
42:20 - But this is the thing you're going to try to
42:22 - prevent. Yes.
42:24 - Could you keep that knowledge accessible but add
42:27 - alarms that trigger when it's used?
42:29 - So that's, this is one of the ways.
42:31 - Yeah, yeah, there's other ways you could also
42:34 - ablate this. So make sure that like it can't use
42:37 - these activations for example, it can't use that
42:39 - part of the network in calculation.
42:41 - But yeah, one of the ways is to have monitors
42:44 - and be like, oh, this seems like a dangerous
42:45 - request or like, oh, the model is thinking about
42:47 - something or like this part of the network is
42:49 - really active. But then, yeah, you want this
42:52 - and of course, you can perfect these techniques
42:53 - and you can try it out many different ways
42:55 - like how big does the part need to be for this
42:57 - to be useful? You know, if I'm, if I'm indeed
43:00 - like getting a monitor on a too large of a chunk
43:02 - then basically it goes off half of the time.
43:05 - And yeah, I can't use my network at all.
43:07 - So there is, there is some empirical side to
43:09 - this. We're figuring out the exact distribution
43:12 - here or like how big is this part, etc.
43:14 - And how are you monitoring?
43:18 - Why would a model lie about what it's doing
43:19 - or what it can do? Is that trained in or
43:22 - does it emerge?
43:24 - Yeah, so when it comes to, okay, so the question
43:27 - was, what would maybe, okay, if I can paraphrase
43:30 - it, what would be the reason for a model to
43:32 - lie about what it's doing or what it can do?
43:34 - Is that trained in or is that something that
43:37 - might just like weirdly emerge and be pop up?
43:40 - Like, no?
43:41 - Yes.
43:43 - So my answer would be indeed, I don't think
43:45 - that that is extremely clear. And I think that
43:47 - so a part of the research I've done with
43:48 - Iliad is about how do models form self-representations
43:52 - and how accurate are they and why did they pop up?
43:54 - And it's partly related to indeed persona research.
43:58 - And it's partly related to indeed like what is
44:00 - being rewarded in RL is the types of self-knowledge
44:04 - that it needs to have. But we've seen it multiple times,
44:08 - right? Like many models claim they can't do
44:09 - a certain thing and then you just keep pushing
44:11 - and they actually can. And I think like one
44:14 - of my favorite examples is like that you can
44:18 - actually push it to do really advanced stuff.
44:20 - If you just kind of like, oh you've solved this before
44:22 - or like, oh imagine you're like a genius mathematician
44:25 - or like I believe in you, whatever, like it's super weird.
44:27 - So their self-knowledge is not great.
44:30 - And part of that is because it's probably not
44:31 - rewarded for it to be that good or something.
44:34 - I do think it gets better over time.
44:35 - So the models have better representations of themselves
44:39 - I think also because they're being trained
44:40 - because it's useful. Partly because we're now
44:42 - in a regime where we want models to be able
44:45 - to use sub-agents etc. And it's usually have a
44:47 - good representation of yourself or of your own capabilities
44:51 - if you're using a version of yourself as a sub-agent.
44:55 - So yeah, this is valid.
44:57 - I don't know exactly what happened with Gemini.
45:02 - Is safety built into the model or done by filtering data
45:05 - beforehand?
45:07 - No, not every safety question was if it's built into
45:10 - the model or could it be some sort of like data
45:12 - filtering beforehand. True.
45:14 - So we're going to talk about data filtering
45:16 - or like input filtering in the deployments part.
45:20 - Could an output filter step in if you ask about
45:23 - its internals and it says not to worry?
45:27 - Yeah, so output filters could work in a particular way.
45:30 - So indeed, yeah, the output filter is on like
45:34 - also Fable for example, if you ask the cybersecurity questions, etc.
45:37 - All of those are filters that classify the content
45:40 - even before it reaches your model
45:42 - and then like routes it to another model
45:44 - or to a standard response.
45:45 - There's multiple ways in which you can implement this.
45:47 - Like it could not even, it kind of doesn't even reach the model
45:50 - in the first place, but it can also be that like,
45:52 - oh, this is like trained in to answer in this particular way.
45:54 - So it's also trained to say, for example,
45:55 - that it can't say whether it's conscious or not.
45:59 - This is a trained in behavior.
46:00 - They specifically have to be unlearned to claim that they're conscious,
46:04 - which is very, very weird.
46:06 - Anyway, one of the answers there is,
46:10 - well, every single human being in a story is conscious.
46:14 - So therefore if it learns to talk about personas
46:19 - and talk about entities as having as kind of like human characters,
46:24 - therefore all of those entities would respond normally,
46:26 - which is what it's rewarded for, that they're conscious.
46:28 - So maybe it's an artifact of that.
46:30 - This is another response.
46:32 - I'm sorry, I'm just, I have to race through post-writing
46:35 - as well in like literally five minutes
46:37 - and give you a break afterwards.
46:39 - I'm happy to answer questions in the break,
46:41 - but please keep them in mind.
46:43 - Okay.
46:46 - Yes, and then the last one,
46:48 - I think we briefly touched on this.
46:49 - So what you can also do in your pre-training data set
46:52 - is give it a lot of positive stories about like nice and happy AIs
46:56 - because then at least they have representations of what that looks like
46:58 - and then you can reward that in post-training.
47:01 - Yeah, and the persona stuff we briefly touched upon it before.
47:05 - It's this idea that like models have representations of characters
47:09 - in that are formed during pre-training,
47:11 - which you can then use in post-training by rewarding them
47:14 - for behaving like a certain character in this particular way.
47:17 - And this was first described by the simulators post,
47:22 - unless wrong by Janus.
47:25 - And I think at the time it was kind of controversial,
47:28 - but now it's an A to L accepted fact.
47:30 - But just to give you like an idea that,
47:33 - so the whole part of post-training that is about personas
47:36 - is actually relatively new and mostly really pushed for by people
47:40 - and anthropic and I think that other post-training is using ideas
47:46 - of this right now at other labs.
47:48 - But yeah, anthropic basically what we'll look at after like in the
47:52 - in the post-training bit is that anthropic writes is basically
47:56 - this plot Constitution which kind of like reads is what you
48:03 - would tell a person on their 18th birthday on like how to be
48:06 - a virtuous human being.
48:07 - And yeah, so basically they teach it like oh be be be be
48:11 - be a virtue ethicist and like have good values and like always act
48:15 - like you're making a good a good and and noble choice.
48:21 - Anyway, okay, summary pre-trainings where the models deep presentations
48:25 - representation are built both in knowledge and product character
48:29 - intervening here is impactful, but it's really hard to iterate
48:31 - quickly because we don't train as many large base models.
48:34 - And a feedback loops are kind of long and it's also not entirely
48:39 - clear how indeed experiments from smaller models from smaller
48:44 - mace bottles directly translate to larger models because we do
48:48 - know that like once you have a really large model, it can
48:51 - learn basically with a lot less examples for example, so it's
48:54 - it's it's way harder to make sure that it really hasn't
48:57 - seen any harmful content of a particular kind.
49:01 - Okay post-training.
49:02 - Okay, we have a powerful pre-trained model with millions of
49:05 - internalized heuristics.
49:06 - How do we change them together?
49:10 - So in pre-training, we have a large investment of computing
49:14 - data which produces really large changes and in post-training
49:17 - we enter a different regime because the amount of behavioral
49:21 - trains come because kind of decoupled from the amount of
49:23 - compute invested because we are building on top of existing
49:26 - representation heuristics.
49:28 - So even like very small interventions if they're rewarded
49:31 - correctly can really push a model to do something very
49:33 - specific.
49:34 - I think to give you an heuristic about how people in AI
49:37 - safety think about this, sometimes people would say that
49:40 - actually base models are kind of like more aligned than
49:44 - post-trained models because in post-training we are teaching
49:48 - it to be incredibly persistent and that persistence is
49:52 - sometimes actually the thing that makes it really really
49:54 - dangerous as we've seen for example with the recent hacks or
49:59 - like the agents farms emanating from OpenAI and yeah,
50:03 - we'll get to that.
50:04 - It's basically because they are rewarded for being very
50:07 - persistent and for keep solving problems.
50:09 - So sometimes a lot of the misalignment that we care about
50:11 - actually only pops up in your post-training.
50:16 - Okay, short discussion.
50:18 - So we've done some post-training and you have a reasoning
50:22 - model that generates a long chain of thought before answering.
50:26 - You notice that it doesn't always follow your company's
50:29 - safety policies and if you put all these policies into
50:32 - the context window and like tell it like okay, if your user
50:36 - asks this particular question, make sure you don't answer
50:39 - it with X. It tends to kind of follow them but sometimes
50:43 - it wastes time on irrelevant ones.
50:45 - So what can you do?
50:48 - What can you still do as a post-training intervention?
50:50 - Yes.
50:51 - Can you put the hypothesis in the context window so it's
50:54 - weighted by importance?
50:56 - So the idea is that it has some sort of weightedness in
51:01 - indeed what is important in that whole basically system
51:05 - prompt that you're putting in.
51:07 - Yeah, any responses to that?
51:09 - Could the weights update depending on the prompt?
51:13 - So the counter argument is this sounds like it wastes
51:17 - some time because it takes extra time to classify what
51:20 - kind of question somebody is asking and then therefore
51:22 - which things are...
51:23 - Yeah, so there is some equivalent kind of in how this
51:28 - is implemented indeed as in like there are classification
51:32 - algorithms for like what kind of input is this etc.
51:35 - But they're often more about do we even route this
51:38 - like question to the model or not?
51:41 - And I think what this prompt is pushing more towards of
51:45 - like okay, how can you I guess like post-training even
51:51 - further such that it really reminds all of these things.
51:54 - So what you can do in your post-training itself is in
51:58 - the reasoning trace in your chain of thought it basically
52:02 - goes repeats the company policy and that's what you
52:05 - reward it for.
52:06 - You're like, oh, okay, this person asks me to assist
52:10 - with this particular bad task.
52:12 - Hmm, I am Claude and I'm a helpful assistant and I
52:16 - do not want to do harm up on this world because this
52:17 - is one of my values etc.
52:19 - Like you really make sure that in your examples you
52:22 - just like spell it out how to do ethical reasoning of
52:26 - that particular kind and that is often how it's being
52:30 - trained in and then indeed system prompts actually
52:32 - have become shorter and shorter over time.
52:36 - But again, we used to have more access to or more
52:41 - visibility as outsiders on what system forms are
52:44 - exactly like.
52:45 - There are still some ways you can figure out.
52:47 - There are some people that managed to do break all
52:49 - the new models and then like show the system prompts
52:51 - but they've gotten slightly shorter.
52:53 - Yeah, but yeah, one of the ways is you can make
52:57 - this dynamic, right?
52:58 - Indeed of like what exactly is being given to the
53:01 - model. I don't exactly know to what extent they
53:05 - implement this but I suspect there's indeed some
53:10 - form of this happening for sure.
53:12 - Isn't it the same as putting things into the
53:13 - chain of thought?
53:15 - So this side of rewarding it for chain of thought
53:19 - is what you're referring to as oh don't train on
53:23 - the chain of thought, right?
53:26 - Which is like the general idea is mostly in
53:28 - reinforcement learning stage.
53:31 - So because if you punish it then for having specific
53:35 - certain thoughts that you know might be harmful or
53:38 - like might not be what you want.
53:40 - It basically learns how to hide it, right?
53:43 - Because it's just like oh, okay, I'm like my thoughts
53:45 - are clearly being monitored and being like rewarded
53:48 - or punished for it.
53:49 - But this particular kind of like baking in the
53:53 - character is more happening during supervised
53:55 - fine-tuning where indeed it's just being taught
53:58 - to predict the next thing and then rewarded for
54:01 - it. So just kind of like push towards this like
54:03 - assistant type of that response in this particular
54:05 - like virtue ethics.
54:08 - Is that even a problem?
54:10 - Isn't it good if the model checks that no policy is
54:13 - broken even an irrelevant one?
54:18 - Yeah, so in what way do we even care about this?
54:22 - I think the example here was meant is like I ask
54:27 - it to explain to me how to fix my dishwasher
54:30 - and it's like I should really not give the user
54:34 - any knowledge of how to use an eye for like
54:36 - whatever like something that's like actually
54:38 - relevant to answering the question.
54:40 - Yeah, it's like a bit of like a simplified example.
54:43 - Okay.
54:45 - Write down your questions.
54:46 - I'm happy to answer them.
54:47 - Maybe let's come back to it later and I might
54:49 - also answer them generally.
54:50 - Okay, so and personas.
54:51 - So we discussed a little bit.
54:53 - I think I'm going to move through this one.
54:56 - But it's basically yeah.
54:59 - The idea that okay, how can you make it in and
55:01 - reward a very consistent persona and when does
55:04 - it work or does it doesn't work?
55:06 - Does anybody do people know of emergent
55:08 - misalignment?
55:10 - Okay, great.
55:10 - Okay, then I don't have to go over this.
55:13 - Yes, so rough intuition.
55:18 - The compute needed I think then this is maybe
55:21 - the interesting part about post training.
55:23 - So you have our like bag of representations,
55:26 - etc.
55:27 - And then we basically try to push it into a
55:29 - certain direction to answer in a very particular
55:31 - way in an assistant helpful way and also in a
55:34 - competent way.
55:35 - But especially the problem with open weight
55:37 - models is the amount of compute that you're using
55:43 - to push it into a certain direction that is more
55:45 - safe.
55:46 - You can use that amount of compute to basically
55:48 - push it back to something that is unsafe or
55:51 - push it back to a more harmful character, etc.
55:55 - Because the models are very big, you still
55:57 - need a lot of compute to do this.
55:58 - But this is basically called unlearning and
56:02 - especially like safety on learning.
56:03 - It's therefore a thing that a lot of people are
56:05 - worried about.
56:07 - Now currently it's the case that the Chinese open
56:10 - weight models aren't even safety trains to a large
56:12 - extent.
56:13 - So I'll show you a little plot at the end which
56:15 - shows that over time basically the American
56:20 - models the amount of compute that's used in
56:22 - pre-training and in post-training has gone like
56:25 - to about half-half where it used to be a lot
56:27 - more for pre-training than for post-training.
56:30 - Because yeah, they figured out many different ways
56:35 - in which post-training like still skills basically
56:38 - as time progressed and create a better environment,
56:41 - etc.
56:42 - But the post-training that's happening safety
56:44 - post-training that's happening for Chinese open
56:46 - weight models is a lot less.
56:47 - So also getting them to do harmful stuff or like
56:50 - retraining them or unlearning them is actually
56:53 - like not extremely hard and because you have
56:56 - access to the way to actually do this.
57:00 - Okay, so as a thinking tool, I would say there's
57:06 - three slices through things that can change your
57:09 - post-training.
57:10 - You can change the way the responses look and you
57:12 - can change the way the persona and the model,
57:14 - which persona the model associates with itself
57:16 - and you can change the model's factual knowledge.
57:19 - But of course, yeah, with post-training you
57:22 - can train it to be good at a lot of different
57:23 - things, whatever you were awarded for.
57:26 - But I think these are like the three main ways
57:28 - in which you're doing basically in building in
57:30 - your safety techniques.
57:33 - So you've had the different stages, right?
57:36 - Supervised fine-tuning, RL.
57:39 - Okay, I'll go over them quite quickly.
57:41 - So in the supervised fine-tuning, say we have a
57:46 - base model.
57:48 - The base model predicts the next token of
57:51 - whatever text you give it.
57:53 - It is therefore extremely hard to hold any sort
57:55 - of conversation with it or get good information
57:57 - out of it.
57:58 - So for example, if I kind of like want to make a
58:02 - recipe for something, I can like give it, you know,
58:04 - the first four points of my recipe and it might
58:07 - just kind of like finish that.
58:08 - But I can't just ask it, can you give me the recipe
58:11 - for this particular thing?
58:13 - Because what it will probably do, if it's seen a
58:16 - lot of different texts, it's just like adds more
58:18 - questions about how the user is confused about
58:21 - this particular thing.
58:21 - So it's like, yeah, like I have tried this before
58:24 - but like, yada, yada, yada, it didn't work.
58:26 - Like that is the output that you will get because
58:28 - it doesn't understand like this chat persona or
58:31 - it hasn't been trained to respond in this chat
58:33 - persona.
58:35 - So this is what you do with your supervised fine-tuning.
58:37 - You reward the model for predicting next token in
58:39 - a user chat format or as a coding agent or like
58:42 - in whatever way you actually want it to respond.
58:45 - So for this we use a data set made of a bunch
58:48 - of hypothetical conversations between an AI assistant
58:50 - and a human or user where the human is asking
58:53 - question than the AI is given a scratch pad.
58:56 - And this is the case for thinking models.
58:57 - So thinking models that you're using the chain
58:59 - of thought, you basically are training it to use
59:03 - this thinking tool, rewarding it to use this
59:05 - thinking tool before it outputs the answer.
59:09 - And these supervised fine-tuning data sets are
59:13 - AI generated and especially you can find some of
59:17 - them online.
59:18 - It's quite interesting to read through actually.
59:20 - So you want to have quite some repetition in your
59:23 - supervised fine-tuning data sets and therefore,
59:27 - yeah, it's just a lot of text and a lot of different
59:29 - example conversations.
59:31 - Some of those are reused over time.
59:33 - But especially the ones that are made by Entropic
59:36 - for example, are all just iterations on the
59:38 - cloud constitution.
59:39 - So they're like, okay, well ask another cloud
59:42 - version to be like, hey, I need you to make a
59:44 - supervised fine-tuning data set that shows a
59:46 - particular model how you should respond to these
59:49 - questions.
59:50 - And therefore, yeah, that version of cloud is
59:53 - going to make like a bunch of different examples
59:55 - and then the next version is trained on those
59:57 - examples based on and they're all just like
1:00:00 - really close analogies or like versions of what
1:00:03 - the constitution generally does or looks like.
1:00:06 - And it's in the form of like in the constitution
1:00:08 - there is a line of you should always strive to
1:00:11 - do the good thing and and to really think through
1:00:16 - how most people should benefit or something
1:00:20 - from a situation or try to be reasonable and
1:00:25 - ethical and caring towards the people that you
1:00:28 - deal with or the question that you're being
1:00:31 - asked.
1:00:33 - And then an AI generated version of a conversation
1:00:36 - would be a user asking, hey, I have this like
1:00:40 - really hard conundrum, like, I don't know, I've
1:00:41 - like an ethical situation where I have to make
1:00:43 - a decision whether I should help this person or
1:00:45 - this other person and I don't exactly know what
1:00:48 - to do. And then your i-model has like generated
1:00:51 - based on the constitution exactly a thinking
1:00:54 - through, okay, well, we have two opposing needs,
1:00:57 - but like this one seems to be a lot more
1:00:59 - pressing and a lot more important.
1:01:00 - So it's be learned basically how to triage and
1:01:04 - how to like choose one situation over the other.
1:01:08 - And if I remember correctly, even part of some
1:01:14 - parts of the supervised fine-tuning data sets or
1:01:17 - some types of sets like this actually use like
1:01:20 - triaging frameworks from actual health care
1:01:23 - providers. So because we have some ethical frameworks
1:01:26 - of like how to choose in many of the important
1:01:29 - and emergency situations. And yeah, so but I just
1:01:33 - I think want to drive the point home of like
1:01:35 - the ethics or the way that Claude responds
1:01:38 - or like any chapel that you're using is being
1:01:42 - white literally spelled out for it in supervised
1:01:47 - fine-tuning. So there's not a lot of like first
1:01:49 - principles reasoning from your model or something.
1:01:51 - It's just kind of like no, it's been it's been given
1:01:53 - like hundreds of different situations that all
1:01:57 - basically have been spelled out of how it should
1:01:59 - exactly respond. And I think an ethical question
1:02:02 - for us is outside is being like, well, who's
1:02:04 - making decisions about what these scenarios look
1:02:06 - like? Is this the right ethics we want to subscribe
1:02:09 - to? And do we agree that maybe like a handful
1:02:12 - of people maybe slightly more but like definitely
1:02:15 - not more than a hundred people are making decisions
1:02:17 - about the types of ethical output or the types
1:02:20 - of output of ethical questions people are being
1:02:23 - shown that use travel. Okay, so yeah, before
1:02:31 - you can even train a model to respond in the way
1:02:35 - that you want to or to do the things that you
1:02:36 - wanted to do or to be helpful in a particular way
1:02:38 - you have to have it understand this challenge.
1:02:44 - Then we wanted to answer in a helpful way. So during
1:02:50 - your supervised fine-tuning you teach it I guess
1:02:54 - like the basic structure and then during your all
1:02:57 - at RLHF the reinforcement learning by human
1:02:59 - feedback phase you can also bake in part of
1:03:02 - the constitution or of the model specs which
1:03:04 - is basically the framework that OpenAI uses. And
1:03:08 - this is also you reward it more for like the
1:03:09 - general structure of your answer etc. And you
1:03:12 - like one over the other and then that's kept
1:03:14 - you rewarded what you guys have seen it yesterday.
1:03:16 - So in the beginning this started by having people
1:03:22 - grade responses from chatbots, right? I don't
1:03:24 - know if you like remember the beginning times,
1:03:27 - but that's how these data sets were built up.
1:03:29 - We all kind of like helped grade the responses.
1:03:31 - Yes. Yeah, yeah, we'll see. I think I'll give
1:03:37 - it another five minutes. Thanks. We're going
1:03:40 - to have a break soon. And that whole data set is
1:03:45 - then now used to train another model on and
1:03:47 - that other model has representations of what humans
1:03:50 - like. So again, this is another way in which
1:03:55 - thank you in which AI is used in there for the
1:04:00 - development of further and larger models, right?
1:04:02 - And it's a question of like, okay, well does
1:04:05 - this model actually represent human preferences,
1:04:10 - etc. Well enough or is this maybe not completely
1:04:13 - as good or as great as we want it to be? Yeah.
1:04:19 - So as I said post-training alignment is based on
1:04:21 - constitutional AI or at least that's the one
1:04:24 - for anthropic. They call it a model spec,
1:04:26 - which is a bit more like prescriptive the way
1:04:29 - that OpenAI like teaches models how to behave
1:04:31 - and this is a combination of SFT and RLHF.
1:04:36 - One of the readings from post-training is actually
1:04:39 - like looking like going through this constitution
1:04:42 - or this model spec. So you can get an idea of
1:04:44 - like the types of things that we train it to do.
1:04:47 - And then the last bit I think I want to go over
1:04:49 - before the break is ROVR. That is reinforcement
1:04:53 - learning by verifiable reward. And this is how
1:04:57 - they've managed to get the models extremely good
1:04:59 - at reasoning. Anything that's verifiable, mathematics,
1:05:03 - code, to some extent physics, etc. Is something
1:05:07 - you can train it on, especially if you can automate
1:05:09 - or make the datasets or the RL environments extremely
1:05:12 - large because there's a lot of content you can
1:05:14 - train it on and help it get really good at.
1:05:17 - So the kind of like I think people expected
1:05:20 - that models would be really good at this,
1:05:21 - but now I can think like finally or like we've
1:05:24 - we've come to the era of people having cracked
1:05:29 - how to push them into basically like super human
1:05:34 - or like at least human level capabilities
1:05:38 - or top human level capabilities when it comes
1:05:40 - to verifiable domains. Yeah. And this is also the part
1:05:47 - where it can get dangerous, especially when you talk
1:05:50 - about cyber capabilities because you are probably
1:05:52 - training them to be extremely persistent
1:05:54 - because you reward them for going to all ends
1:05:58 - to basically verify or satisfy the judge or the system
1:06:04 - rewarding it, which is why many people think
1:06:07 - this sort of ROVR, if you don't always, if you don't
1:06:11 - also allow the model to say, oh, I don't know
1:06:15 - or like, oh, I'm like unsure whether I can do this
1:06:19 - without hacking my sandbox or whatever.
1:06:21 - If you don't reward it for that, you will get
1:06:23 - all this sort of like misaligned behavior where
1:06:26 - all it does is just like relentlessly try to solve
1:06:28 - the problem for you because that's the only way
1:06:31 - how it gets rewarded. Yes, I think it's good to now
1:06:35 - have a 15-minute break and happy to maybe stop
1:06:40 - the recording. Happy to answer questions in the meantime.
1:06:44 - So back at 45. Thank you. For time reasons,
1:06:55 - I have a little less than an hour and we're going
1:06:59 - to talk about deployment and deployment stages
1:07:02 - and specifically about like both what the labs do
1:07:05 - and what do governments do when it comes to deployment
1:07:09 - of models, kind of safety practices to be implemented.
1:07:11 - Yeah, I hope to have like I'm hoping to go through
1:07:16 - this in half an hour and then leave the rest for more
1:07:19 - in-depth questions about all of the material
1:07:21 - we've seen before. So, okay, we have trained the model.
1:07:26 - We have post trained it to our best knowledge
1:07:28 - is about as safe as possible.
1:07:30 - So what is there left to do before a trained model
1:07:33 - that we have in production in-house can be released
1:07:36 - into the world? What are things that you would want
1:07:39 - to see before you release it from the company itself?
1:07:43 - Any ideas? Just what does it mean for open weight?
1:07:48 - Oh, sorry. Yeah, okay. So for this example, say it's
1:07:51 - close to weight. I can't see the chain of thought
1:07:53 - and it's both like an a coding agent and I could
1:07:56 - try to test it. Okay. So what kind of tests?
1:08:02 - Maybe test it with your own list of questions.
1:08:06 - Yeah, so I guess I could host the test questions
1:08:10 - and see what it outputs. How do you make that
1:08:13 - expansive? How do you make sure that you've like covered
1:08:15 - a lot of different areas? He's another AI. Nice.
1:08:21 - You're getting the spirit. Okay. Yes. Could you test
1:08:24 - with real users and a controlled internal trial
1:08:26 - before public release? Outperformance,
1:08:29 - they have some in-house testers that are basically
1:08:31 - going to probe your model. So for the time being,
1:08:35 - I'm going to call this in-house red teaming.
1:08:39 - With red teaming being the term of like,
1:08:40 - I am going to try a lot of different techniques
1:08:42 - basically in-house to try and see if I can break
1:08:45 - my own models with genuine users. Could you test
1:08:51 - it with genuine users? This is hard for IP reasons often,
1:08:57 - but yeah, so the strange thing is I think especially
1:09:00 - when releasing the first models is basically that
1:09:02 - they didn't really do this and then like the real
1:09:04 - world came back to them and was like, hey,
1:09:06 - your chatbot is like completely going off the rails.
1:09:09 - It's kind of weird. So yeah, this is part of the problem
1:09:14 - of like actually the lab's not doing safe enough deployment.
1:09:19 - Other ideas. Yes. Could this push towards regulation?
1:09:24 - So ideally you want some sort of overarching framework
1:09:27 - that is pushed on every single lab of the types of things
1:09:30 - that they need to show. What kind of things if you can
1:09:33 - make a list, maybe those are the general question.
1:09:35 - Are there things that you would want to see?
1:09:37 - What makes you confident that like a model is safe
1:09:39 - before you deploy it? If models know they've been
1:09:43 - tested, how do you test them? Guys,
1:09:46 - these are all really good questions. Yeah,
1:09:48 - we have found indeed eval awareness getting stronger
1:09:53 - over time. This was kind of predicted as something
1:09:55 - that might happen. I think part of the earlier test
1:09:59 - if you really look at the questions that were in the
1:10:02 - evaluations themselves, it is kind of obvious that
1:10:05 - they're tests because they're extremely contrived
1:10:07 - and like actually really weird questions. So the like
1:10:11 - I guess like the first papers that came out about
1:10:13 - this and the models kind of like showing their chain
1:10:16 - of thought being like, okay, this seems to be an
1:10:18 - evaluation or something like this, but now it's actually
1:10:21 - they're going to go a lot better at this and partly
1:10:23 - it's a recognition of stuff that they've seen in
1:10:26 - pre-training where they understand what evaluations
1:10:29 - look like in the first place for different for AI
1:10:31 - models in general because they have been trained on
1:10:33 - them. So they have seen that content as well. So
1:10:37 - yeah, so this is getting a lot harder and I think
1:10:39 - the most recent result that I thought was really
1:10:42 - troubling was indeed the result that Astra like
1:10:46 - basically sandbags a lot on indeed safety evaluations,
1:10:50 - which means that like, okay, yeah, it pretends to
1:10:54 - be a lot more aligned because it's aware that it's
1:10:57 - being tested and in this test awareness has just
1:11:02 - like different levels to it. So indeed if your
1:11:04 - test is kind of not super great, but again, as
1:11:07 - with anything, doing an extensive evaluation
1:11:10 - basically takes a lot of different questions on a
1:11:14 - whole host of different topics and therefore is
1:11:18 - often AI generated and is made by another often
1:11:21 - like older or like slightly tougher AI model and
1:11:24 - there were sometimes my has like super non-tessical
1:11:25 - questions because you basically want the extensive
1:11:28 - evaluation set of like 10,000 questions or
1:11:30 - something like that. Yeah, so the better evaluations
1:11:33 - and this is now also kind of a it's a whole economy
1:11:37 - on its own, right? Like like different Neolads
1:11:39 - selling evaluations. The better ones are basically
1:11:43 - like at least partly checked by quite good models.
1:11:46 - Another comment. Yes. Is evaluation awareness
1:11:49 - coming purely from pre-training? The question is
1:11:52 - is it coming like purely from pre-training or
1:11:56 - are they just like aware enough of what's happening?
1:11:58 - So I would say that like depends on the case. Some
1:12:01 - part of it I would say is probably still recognition.
1:12:05 - But some part of it is you can still if you
1:12:08 - ask really weird questions in the chat or like
1:12:11 - if you actually ask it questions from from an
1:12:14 - evaluation, you might even trick it to think that
1:12:17 - it's in an evaluation again. However, they're also
1:12:19 - often able to do do by the context that they're
1:12:22 - given. So for example, do they have a system
1:12:25 - prompt? Are they aware that they're being deployed?
1:12:26 - So Claude, for example, is aware whether it's in
1:12:28 - training or being deployed because it's like
1:12:30 - the system prompt is also different. So that
1:12:34 - it's getting harder and harder and like a couple
1:12:36 - different organizations warned for this over time.
1:12:38 - It's getting harder and harder to make them
1:12:39 - believe that they're actually in deployment and
1:12:41 - then test their behavior. This used to be easier.
1:12:43 - So it's super advanced trickery basically that
1:12:47 - you have to do now to try and really have a good
1:12:51 - view of like what how will they behave in deployment.
1:12:55 - How can you trust that the trickery will keep
1:12:57 - working? It's a good question. Yeah, how can you
1:13:00 - how can you make sure how can you have any sort
1:13:02 - of like trust fully that indeed like the
1:13:05 - trickery is going to keep working? And the
1:13:09 - answer is a bit muddled. It's not like oh, it's
1:13:11 - either coming from pre-training or something that
1:13:13 - this figures out in the moment, right? Because
1:13:14 - you need all of again all of this concept from
1:13:17 - pre-training to even understand like what an
1:13:19 - evaluation could be in the first place or what
1:13:21 - it means to be evaluated, etc. So these things
1:13:23 - all like intermingle with each other in a way
1:13:26 - that's kind of hard to dissect and it's very
1:13:29 - much like still an open question. And but I
1:13:32 - do think the people that are so for example,
1:13:35 - Apollo that is downstairs does a lot of
1:13:36 - evals right? And they've warned quite extensively
1:13:39 - for eval awareness. I think some of the best
1:13:40 - studies come from them on this. And yeah,
1:13:44 - they're struggling with this. If you read
1:13:46 - the recent blog post, etc. or like tweets
1:13:48 - by people that work there, they will say or
1:13:51 - you will see in the system card. So the card
1:13:53 - that comes out when a model is released,
1:13:55 - they're like Apollo has tried to do evaluations,
1:13:57 - but couldn't make like a concise answer if
1:14:01 - they're like aligned in some particular sense
1:14:03 - because and like a large host of all the
1:14:05 - evaluations that we've run basically the
1:14:08 - models are aware they're being evaluated. So
1:14:10 - we don't think it's an up result.
1:14:11 - How do they test whether the model is aware?
1:14:16 - That wasn't me my answer. Yeah, so sometimes
1:14:19 - it's like you can either see it in the chain
1:14:21 - of thought if they still and now we have
1:14:24 - like the JLans as well in which it can
1:14:25 - sometimes see that like mmm,
1:14:27 - dusted question mark trained mmm, like so
1:14:31 - you can see that like it's and you've heard
1:14:32 - about the JLans I suppose. No. Okay, great.
1:14:35 - Okay, sorry. Then I need to explain that
1:14:37 - first. So the JLans is a paper that came
1:14:40 - out this summer by anthropic and they have found
1:14:44 - basically a privilege subset of activations
1:14:50 - or a privilege subset of basically the space
1:14:54 - that you have in a model where what you can
1:14:56 - do is train a lens to recognize that part
1:15:01 - and it's basically about influence of like
1:15:03 - what concepts are going to influence the
1:15:05 - output the most and the things that they have
1:15:08 - seen in their surface in there seems fairly
1:15:10 - similar to how we would how a global workspace
1:15:14 - basically would function for us which means
1:15:16 - that there is a sort of like access awareness
1:15:19 - where concepts float that we use for example
1:15:21 - in calculation or like inner thoughts or you
1:15:23 - can see that if it's being confused,
1:15:25 - you can see that basically pop up in the JLans.
1:15:27 - I can really really really recommend looking at
1:15:30 - that paper. So some evil awareness is also
1:15:32 - surfaced via JLans techniques. I think there's
1:15:36 - also sometimes like activations that can
1:15:38 - show that it's like that it understands that
1:15:41 - it's in an evil and indeed you can ask the model
1:15:45 - itself. Like sometimes it will just like
1:15:46 - straightforwardly output this especially if
1:15:48 - they if you reward them for
1:15:52 - yeah if you reward them for having some sort
1:15:54 - of like situational awareness, it's of course
1:15:56 - like a little bit like double edged but for
1:15:59 - verbalizing that they know that they are is
1:16:01 - the way in which you can check whether they
1:16:02 - are evil awareness or in training or whatever.
1:16:04 - Yes, would you filter valid data out of pre-training?
1:16:09 - Yeah, I think it's so the question was would
1:16:11 - you filter it out from pre-training all evil data?
1:16:16 - Same like answer is would you filter out all
1:16:20 - dangerous knowledge? It's probably useful for
1:16:22 - them to at least understand the concept of
1:16:24 - evils to some extent or testing. So it's maybe
1:16:27 - really hard to like completely rule out but
1:16:29 - maybe like don't train them on like the most
1:16:32 - obvious evils or something. And I think this
1:16:34 - is to some extent already happening. Yeah,
1:16:37 - but then but it's hard to reliably do that
1:16:39 - with all contents which is one other problem
1:16:42 - because again, this is still being picked
1:16:43 - up by AIs etc.
1:16:46 - Yes, don't benchmarks become obsolete as models
1:16:49 - improve? Yeah, this is a good point. So
1:16:52 - indeed like we are saturating a bunch of
1:16:54 - benchmarks and we have been for the last
1:16:55 - years and one of the problems that many
1:16:59 - indeed people or groups that are making
1:17:01 - benchmarks and evaluations are running into
1:17:03 - is that making them is so much harder than
1:17:05 - the rated which they're being, you know,
1:17:07 - maxed out basically. So yeah, this is a huge
1:17:10 - problem. Another problem that's related
1:17:12 - to this is if you have a good benchmark,
1:17:14 - you can use it to hill climb, right?
1:17:16 - Because it can be like, okay, we have this
1:17:18 - wonderful benchmark where we're going to
1:17:20 - do is we're going to just like test which
1:17:21 - RL environments are pushing our model closer
1:17:23 - to saturating this benchmark, which is
1:17:26 - part of why I think that some people have
1:17:27 - gotten a bit more bearish on like putting
1:17:29 - out a lot of really good E-Vals etc.
1:17:31 - especially around capabilities because then
1:17:33 - you can use it as a measurement because I
1:17:35 - can measure my progression by getting
1:17:38 - really good at like making specific exams,
1:17:40 - which is partly what I do when I'm training
1:17:42 - to pass something specific works the same
1:17:44 - for models and this is called hill climbing.
1:17:47 - And yeah, this is why indeed like some
1:17:49 - people are actually against like these
1:17:51 - really extensive benchmarks that are really
1:17:54 - going to measure how good your model is
1:17:57 - up to date also on for example,
1:17:59 - cybersecurity. Yeah, because you can just
1:18:02 - use it to train. Yes.
1:18:04 - Could you keep testing models and deployment
1:18:06 - using real user data?
1:18:09 - So this is so you're saying is can you use
1:18:11 - like the longer feedback loop of using
1:18:13 - user data of indeed them answering harmful
1:18:15 - requests for example, or just like more
1:18:17 - in general showing behavior that you want
1:18:19 - to do not want?
1:18:21 - Could a longer feedback loop using real
1:18:22 - user data shape behavior after training?
1:18:25 - There's a couple of things you want to prevent
1:18:28 - here because what might happen if they
1:18:32 - realize that indeed what part of the
1:18:37 - responses are being like fed back in or
1:18:39 - used for training is that it starts to hide
1:18:42 - a lot of the I guess more important
1:18:45 - information of how it came to a certain
1:18:47 - decision if it if it understands like
1:18:50 - how much of the answer is being fed
1:18:52 - back into the model being rewarded or not.
1:18:54 - They show some awareness of the fact that
1:18:56 - like because okay, so they have they
1:18:59 - know that they're being trained on
1:19:01 - outputs of previous models.
1:19:05 - So they also know or have some awareness
1:19:06 - of okay, whatever happens in this particular
1:19:10 - okay, what's a good example here?
1:19:12 - A good example here is that a model
1:19:14 - was meta aware that if it was outputting
1:19:16 - something specific and that was harmful
1:19:19 - that it would maybe be used in a safety
1:19:20 - literature as an example.
1:19:23 - Yeah, and this is recent.
1:19:25 - I think this is maybe from Hugging Face
1:19:26 - I'm not entirely sure but they was like
1:19:27 - I'm not going to do this because I will
1:19:29 - be used as an example in the safety
1:19:31 - literature of like emergent misalignment
1:19:34 - which was then ironically used to show
1:19:36 - that like well, there's this like
1:19:37 - weird meta awareness of popping up guys.
1:19:39 - We don't know where this is coming from.
1:19:41 - So it still became an example.
1:19:43 - That is really strange.
1:19:44 - So yeah, there are we people that
1:19:47 - looks like this that we are aware of
1:19:49 - are happening and the models to some
1:19:51 - extent but also it's yeah, it's a
1:19:53 - it continuous.
1:19:53 - We are also discovering to what degree
1:19:55 - they are aware in deployment of how
1:19:57 - much of their behavior is going to be
1:19:59 - monitored in seen and checked and
1:20:01 - trained against or trained for.
1:20:03 - Yeah, I hope that answers your question
1:20:05 - to some extent.
1:20:07 - Don't model still change the data to
1:20:08 - make hypothesis work.
1:20:10 - It's still extremely syncophantic,
1:20:12 - which is like I think the thing
1:20:14 - that you're you're pointing out
1:20:15 - this is like yeah, it does something
1:20:17 - and then it's just not like I
1:20:18 - sent it for you because it's being
1:20:20 - rewarded in the like human feedback
1:20:22 - cycle of being really helpful
1:20:24 - giving really helpful responses,
1:20:26 - even if they're not always true.
1:20:27 - To maybe respond to your point
1:20:29 - is that data then used?
1:20:30 - Yes,
1:20:32 - and I think it is.
1:20:35 - Yeah, it is so in in in different
1:20:38 - versions of of your model,
1:20:40 - right?
1:20:40 - Because like I don't know 6.1 comes
1:20:42 - out or etc.
1:20:43 - It there are basically additional
1:20:45 - RL loops and or additional post
1:20:46 - training that's being done
1:20:48 - and some of that is based on the
1:20:49 - feedback that or like the data
1:20:51 - that users have given it unless
1:20:52 - you've like specifically said that
1:20:53 - they can't use it.
1:20:55 - Haven't people trained models to
1:20:57 - confess?
1:20:59 - Yeah, so so this is another
1:21:01 - there's multiple techniques,
1:21:02 - but indeed like confession
1:21:03 - training or there's also
1:21:05 - something called consistency
1:21:07 - training where they are being
1:21:10 - I think and I like the consistency
1:21:12 - training one quite a bit because
1:21:14 - models are being trained to predict
1:21:16 - what they will do in certain
1:21:17 - situations and then also ask
1:21:19 - to behave a certain like to
1:21:21 - do something in a certain situation
1:21:23 - and if they don't align there is
1:21:25 - basically
1:21:27 - it's not rewarded for it.
1:21:28 - But if they do align it's
1:21:28 - rewarded for it, which means
1:21:30 - that you can get indeed like it's
1:21:31 - close to the confessions bit.
1:21:33 - You can get it to get close to
1:21:35 - being able to truthfully report
1:21:37 - on its own actions and its own
1:21:39 - reasoning to to a larger extent.
1:21:41 - It's not perfect, but it's it's
1:21:43 - one way of having them be more
1:21:45 - closely basically aligned with
1:21:47 - what they say they will do
1:21:48 - and what they actually do.
1:21:50 - I'm going to sorry.
1:21:52 - Yeah, happy.
1:21:54 - I'm going to try and get the
1:21:55 - rest next 20 minutes and get
1:21:57 - through this deployment thing
1:21:58 - and then we can have more
1:21:59 - questions and also over lunch.
1:22:06 - JLends yes, I will I will yeah,
1:22:08 - I will send it so it's the
1:22:10 - paper that came out in July,
1:22:12 - which is
1:22:14 - like global workspace theory for
1:22:17 - LLM's probably if you google
1:22:18 - that by anthropic you will be
1:22:19 - able to find it.
1:22:21 - J's yeah, so the JLends is the
1:22:23 - technique and then the J space
1:22:24 - and the need to space that is
1:22:25 - like
1:22:27 - privilege concept emerging.
1:22:28 - Yeah.
1:22:30 - Okay, so
1:22:35 - what has happened in the past
1:22:36 - is that people work with these
1:22:37 - things called safety cases.
1:22:39 - But as somebody pointed out to
1:22:41 - me yesterday,
1:22:43 - very recently, this has all been
1:22:44 - changed. We don't really make
1:22:45 - safety cases anymore.
1:22:46 - We make like risk estimation
1:22:48 - cases or something to that
1:22:50 - extent and also these are very
1:22:53 - much like voluntary frameworks
1:22:55 - or cases that are being put out
1:22:56 - by the labs of like what kind
1:22:57 - of safety training they have
1:22:58 - done and also like what kind
1:23:00 - of like safety safeguards.
1:23:01 - They have implemented in
1:23:02 - deployment and what kind of
1:23:03 - tests they've done, etc.
1:23:04 - So when you bring out your
1:23:05 - model, you basically also give
1:23:07 - a whole spiel of like how you
1:23:10 - try to make it as safe as
1:23:11 - possible both during training
1:23:12 - and in deployment and like what
1:23:13 - your evaluations have said.
1:23:17 - And
1:23:20 - there are also I guess like
1:23:21 - more government mandated
1:23:24 - asks of okay, what do you need
1:23:26 - to prove and show before you
1:23:27 - actually deploy your model and
1:23:29 - like some of the documents both
1:23:31 - from the EU but also mostly
1:23:33 - from UKAZ.
1:23:35 - Outline like what kind of like
1:23:37 - dangers or types of evaluations
1:23:39 - you want to have done and
1:23:40 - what kind of things you want
1:23:41 - to have research before you put
1:23:42 - out your model.
1:23:44 - And to some extent also for
1:23:46 - example, there's outside
1:23:47 - vaccine happening at UKAZ
1:23:50 - that then bring out a report
1:23:52 - where it's like, okay, we think
1:23:53 - this is safe to bring on the
1:23:53 - market or we don't think this
1:23:55 - is safe enough.
1:23:55 - But this is partly the reason
1:23:56 - why when your models come out,
1:23:58 - it sometimes takes a bit
1:23:59 - longer for them to be deployed
1:24:00 - in the UK or in the EU because
1:24:01 - they actually do extra checks.
1:24:05 - So and I think that overall
1:24:09 - more worrying development is
1:24:12 - that the responsible scaling
1:24:13 - policies, which is something
1:24:15 - that anthropopoise out but
1:24:16 - OpenAI has some sort of
1:24:17 - equivalent.
1:24:19 - State on how they view like
1:24:22 - the near future deployments
1:24:24 - and what kind of check things
1:24:26 - they need to have shown and
1:24:28 - not shown or like what kind
1:24:29 - of capabilities basically are
1:24:31 - red lines in like, okay, we
1:24:33 - need to basically have these
1:24:34 - sorts of safety checks or
1:24:36 - security checks in place.
1:24:37 - Like for example, my model
1:24:40 - can't or won't do like super
1:24:43 - dangerous misuse behavior or
1:24:45 - won't hack into all sorts
1:24:46 - of random systems if I ask
1:24:47 - it to is like one of the
1:24:49 - safeguards you want to have
1:24:50 - in place when you have a model
1:24:51 - with really strong cyber
1:24:52 - secure cyber capabilities.
1:24:55 - So these responsible scaling
1:24:58 - frameworks and protocols are
1:25:01 - protocols over the near future
1:25:05 - and what will happen in the
1:25:06 - near future and how you will
1:25:07 - respond to it.
1:25:08 - The problem is is that they
1:25:09 - have like changed these
1:25:11 - things over time and has
1:25:12 - been moving goalposts where
1:25:14 - okay, first, this was like a
1:25:15 - really clear hard line, but
1:25:17 - you didn't want to cross and
1:25:19 - now it's kind of like well,
1:25:20 - you know, like it's like
1:25:21 - significant uplift for like
1:25:23 - bioterrorism, but yeah, it
1:25:24 - doesn't exactly tell you how
1:25:25 - to make a virus, but it's
1:25:26 - like, you know, and it was
1:25:28 - it used to be like, oh, it
1:25:29 - can't like uplift any bad
1:25:31 - actors to do anything.
1:25:32 - But again, you know, like the
1:25:33 - other pressures of any
1:25:34 - incentives of the labs
1:25:35 - themselves are pretty strong
1:25:37 - to bring out these models
1:25:38 - as fast as possible.
1:25:40 - Yeah, there are there's
1:25:42 - some legislation in California
1:25:43 - that they need to have a
1:25:44 - safety framework and that that
1:25:46 - safety framework can be
1:25:47 - enforced if they don't like
1:25:49 - comply to it.
1:25:51 - And I think that's like kind
1:25:52 - of like almost the only
1:25:54 - fairly strong government
1:25:55 - type of regulation that we
1:25:56 - have in the US.
1:25:58 - There is there are some
1:25:59 - specific frameworks from the
1:26:00 - EU and in New York also
1:26:02 - particularly.
1:26:03 - Yes.
1:26:04 - Are there efforts to make
1:26:05 - companies liable?
1:26:09 - Happy to talk about liability
1:26:12 - after the lecture.
1:26:14 - There's a lot there.
1:26:15 - Yeah, yeah, but the last
1:26:16 - a lot of very open questions
1:26:17 - and I think this is mainly
1:26:18 - what I've been working on
1:26:19 - in the last like two, three
1:26:21 - months.
1:26:22 - Okay.
1:26:25 - So in your safety cases
1:26:27 - you want to have like an
1:26:28 - identification of the risks
1:26:29 - of course, you want to
1:26:30 - understanding how your model
1:26:31 - contributes to these risks
1:26:32 - and there's like many
1:26:33 - different ones that the ones
1:26:35 - that we care about.
1:26:37 - As you've maybe have
1:26:38 - discussed in the intro to
1:26:39 - alignment day is like there
1:26:40 - are risks that are more
1:26:41 - of the catch-to-shopper kind
1:26:42 - than there are risks of
1:26:43 - misuse and these are kind
1:26:44 - of different categories and
1:26:45 - different actors care about
1:26:47 - different ones.
1:26:47 - Governments very much
1:26:49 - used to care about.
1:26:51 - Okay.
1:26:51 - Well misinformation seems to
1:26:52 - be a huge problem and then
1:26:53 - we got like really think
1:26:54 - about like very dangerous
1:26:55 - cyber capabilities and then
1:26:57 - they're like well, okay.
1:26:58 - Oh, we also really care about
1:26:59 - the you know, making making
1:27:00 - sure they're safe and secure,
1:27:01 - but it kind of like as the
1:27:03 - model capabilities increase all
1:27:05 - of these things start to
1:27:06 - become more part of the
1:27:07 - public eye of like wow,
1:27:08 - okay, these these models
1:27:09 - are actually quite dangerous
1:27:11 - even though there were
1:27:12 - predictions and the labs were
1:27:13 - actually quite clear when they
1:27:15 - started that all of these
1:27:16 - things were going to probably
1:27:17 - happen but people sometimes
1:27:20 - yeah, the governance of these
1:27:23 - systems is lagging a bit
1:27:25 - compared to how quickly the
1:27:26 - development is going to go.
1:27:27 - So I think the next months
1:27:29 - are going to be very important
1:27:30 - and quite critical and I'm
1:27:33 - feeling more hopeful now that
1:27:34 - the Dems have like gone
1:27:36 - the major win.
1:27:39 - So yeah, and you want to
1:27:41 - build your safety system around
1:27:42 - the model which is where I'll
1:27:44 - get to like a little bit later
1:27:45 - whether some of the runtime
1:27:47 - safety procedures that you can
1:27:49 - get put into place and then
1:27:52 - you want to build and maintain
1:27:53 - the safety case which is what
1:27:54 - we briefly touched upon which
1:27:56 - is okay in your runtime.
1:27:57 - You want to keep checking that
1:27:58 - indeed your model doesn't go
1:27:59 - off the rails and that you
1:28:00 - are catching the major failure
1:28:02 - modes and this is what you
1:28:02 - do with model updates,
1:28:03 - etc. and updates of your
1:28:05 - safety like classifiers,
1:28:07 - for example.
1:28:09 - So and good AI governance from
1:28:13 - the labs themselves is indeed
1:28:15 - identifying the risks in the
1:28:17 - content that we care about and
1:28:19 - I think they do this like
1:28:20 - somewhat good and to some
1:28:21 - extent but of course it can
1:28:22 - be a lot better.
1:28:24 - Understand how the model then
1:28:25 - contributes to these risks and
1:28:26 - then build a safety system or
1:28:28 - like a good case of how
1:28:29 - you're going to mitigate this
1:28:30 - which is partly what you guys
1:28:31 - are going to do this afternoon.
1:28:32 - So you're going to make a
1:28:33 - safety case of this particular
1:28:35 - kind and be like well these are
1:28:36 - the things that I've implemented
1:28:37 - this is how I've tested them.
1:28:39 - This is why that's going to be
1:28:40 - saved and then your red team
1:28:41 - is going to be we can imagine
1:28:43 - them to be writing from either
1:28:44 - inside the company or outside
1:28:45 - is going to push you for okay
1:28:47 - well these are all the ways in
1:28:48 - which this breaks or doesn't
1:28:48 - work. How are you going to
1:28:49 - mitigate that?
1:28:51 - And yeah, so basically before
1:28:54 - deployment you want to make a
1:28:55 - good case for how it's going
1:28:57 - to be safe and how you've
1:28:59 - implemented now you've tested
1:29:00 - it thoroughly and that your
1:29:03 - models are like not so evil
1:29:06 - aware that they've actually
1:29:07 - scanned all the way through
1:29:09 - their safety testing any
1:29:11 - questions shouldn't be of this
1:29:13 - during training to not just
1:29:15 - deployment.
1:29:19 - Yeah, so so I think you say
1:29:22 - it's important to have them
1:29:23 - during training as well and I
1:29:24 - think this is true given what
1:29:26 - we've seen with a hugging face
1:29:27 - hack right and also what we
1:29:29 - seen with outbreaks during RL
1:29:31 - indeed so a part of who's
1:29:34 - responsible for this is the
1:29:35 - people that are doing indeed
1:29:36 - like security at the companies
1:29:38 - themselves making sure that
1:29:39 - the evaluation and training
1:29:41 - environments are indeed safe
1:29:43 - and secure and you're designing
1:29:45 - them both such that indeed you
1:29:46 - don't have unanswered questions
1:29:49 - for which the model is just
1:29:51 - like I going to be completely
1:29:54 - incentivized to hack its way
1:29:55 - out because basically it can't
1:29:56 - resolve the question otherwise
1:29:57 - or you can't get the reward
1:29:58 - otherwise. So what they do is
1:30:02 - do evaluations and benchmarking
1:30:04 - all throughout the especially
1:30:06 - the post deployment.
1:30:07 - Sorry the post training pipeline
1:30:09 - to check how much and what the
1:30:12 - model has learned how much it
1:30:14 - has gotten better but also
1:30:15 - check indeed like some sort of
1:30:17 - like safety standards has it
1:30:18 - like learn to lie a lot more
1:30:19 - as it learns to sandbag a lot
1:30:20 - more and yeah, so so this does
1:30:23 - happen at different points
1:30:25 - basically in your process.
1:30:26 - So I think the explanation I
1:30:28 - gave of the RL process is
1:30:30 - seems maybe too linear but
1:30:31 - basically you have like a bunch
1:30:33 - of different batches that all
1:30:34 - like a train on different
1:30:35 - tasks and then they get tested
1:30:37 - and then the ones that basically
1:30:38 - have learned what you wanted
1:30:39 - to learn are going to be merged
1:30:40 - but you also have let's get
1:30:44 - on like backtracing of your
1:30:47 - RL training pipeline if it has
1:30:50 - learned something that you
1:30:51 - don't want it to have learned
1:30:52 - so you can just go back to
1:30:53 - a previous version where it
1:30:55 - was still doing what you
1:30:55 - wanted to do and then you
1:30:56 - train slightly differently.
1:30:58 - So these things still happen
1:30:59 - and what we've seen recently
1:31:01 - or like this year in the
1:31:01 - labs is that they sometimes
1:31:02 - actually have stopped training
1:31:04 - because they've realized so
1:31:05 - this is what's happening with
1:31:06 - OpenAI because they have
1:31:07 - realized that indeed in certain
1:31:09 - RL environments things have
1:31:10 - been rewarded that shouldn't
1:31:11 - have been rewarded and therefore
1:31:12 - your model has learned dangerous
1:31:13 - stuff.
1:31:14 - So this is part of the idea
1:31:16 - of doing safe development is
1:31:18 - in need having these checks
1:31:19 - in place during the training
1:31:20 - as well.
1:31:20 - It's a really good point.
1:31:22 - Yes.
1:31:23 - Is it impossible to check a
1:31:24 - closed source model unless
1:31:26 - it's fully open?
1:31:27 - Isn't it just good faith?
1:31:31 - Basically, what the problem
1:31:33 - is, so yeah, this is a repeat.
1:31:35 - We don't fully know exactly
1:31:37 - what safety practices are
1:31:38 - being implemented.
1:31:39 - This sometimes is noted and
1:31:40 - stated and some companies
1:31:43 - definitely let in like
1:31:44 - third-party evaluators, but
1:31:46 - you can have the question of
1:31:47 - like have they been given
1:31:48 - sufficient access?
1:31:49 - Have they been given sufficient
1:31:50 - time?
1:31:50 - Have they been given all of
1:31:52 - the information that they
1:31:53 - need? Have they been given
1:31:54 - enough time to do the
1:31:55 - evaluations well?
1:31:57 - And these are all like real
1:31:58 - world questions that people
1:32:01 - are asking and pushing for
1:32:02 - and are indeed real
1:32:03 - constraints.
1:32:04 - So in a way better world,
1:32:06 - this would just be mandated
1:32:08 - from like government
1:32:10 - intervention basically
1:32:12 - stating, okay, you need to
1:32:14 - have shown or you need to
1:32:15 - have like sufficiently
1:32:17 - independent third-party
1:32:18 - evaluators that do
1:32:19 - embedded assessments doing
1:32:20 - all part of the training
1:32:21 - process and that can
1:32:22 - basically sign up on your
1:32:23 - model being safe enough
1:32:24 - to be deployed and like
1:32:25 - say having followed enough
1:32:26 - safety practices in
1:32:27 - training. Right now,
1:32:29 - we just trust them to
1:32:30 - do so. And there are many
1:32:33 - geopolitical reasons for
1:32:34 - this which I'm happy to
1:32:36 - go into. But yeah, this
1:32:38 - is yeah, we are in quite
1:32:41 - absurd situation where
1:32:42 - indeed like a sandwich
1:32:43 - shops is more regulated
1:32:45 - than an AI company
1:32:46 - basically. Okay, so really
1:32:50 - quickly we touch up on
1:32:51 - this very briefly. Important
1:32:53 - things to know are the
1:32:55 - following terms monitoring
1:32:56 - evals and audits and
1:32:58 - very quickly and briefly
1:33:00 - go through what all of
1:33:01 - them exactly do. So
1:33:02 - monitoring is you can do
1:33:04 - this both in training by
1:33:08 - at least you don't like
1:33:09 - again, you don't want to
1:33:10 - train on like good or
1:33:12 - bad thoughts, but you do
1:33:13 - want to monitor what's
1:33:14 - happening. So you understand
1:33:15 - whether you know in the
1:33:16 - chain of thought they're
1:33:17 - basically becoming more
1:33:18 - scheming or something in
1:33:19 - that direction. So this is
1:33:21 - a way of like literally
1:33:22 - monitoring their thoughts
1:33:23 - and other ways to monitor
1:33:24 - for example having
1:33:26 - trained probes that
1:33:27 - understand, you know, which
1:33:29 - representations are being
1:33:30 - used and like which
1:33:31 - kind of answering of
1:33:32 - questions or indeed have
1:33:34 - monitoring off for example
1:33:36 - the JLans so you can keep
1:33:37 - tabs on what's happening.
1:33:39 - So monitoring can mean
1:33:40 - many different things and
1:33:41 - you can both use this in
1:33:42 - training to like get a
1:33:44 - handle of what's happening
1:33:46 - in the model and like
1:33:47 - what kind of things it is
1:33:47 - doing and during runtime
1:33:50 - that indeed like okay,
1:33:51 - if it's like if it's clear
1:33:53 - that it's really trying
1:33:54 - to scheme that indeed
1:33:56 - like I don't know that
1:33:56 - particular like train is
1:33:57 - like train of thought is
1:33:59 - stopped for example.
1:34:01 - If you only ship models
1:34:02 - whose chain of thought looks
1:34:03 - good, isn't that selection
1:34:04 - pressure?
1:34:07 - Valid and this is a big
1:34:08 - problem. So like a huge
1:34:10 - part of indeed like the
1:34:11 - chain of thought research
1:34:12 - is about figuring out in
1:34:13 - which part of the training
1:34:14 - process it might have
1:34:15 - happened anyway and this
1:34:17 - also part of the problem
1:34:19 - of when the labs are
1:34:20 - not very open about what
1:34:21 - kind of training they've
1:34:22 - done they could have like
1:34:24 - trained indeed implicitly
1:34:25 - or in some sort of
1:34:26 - roundabout way still on
1:34:28 - selecting good chain of
1:34:29 - thought and therefore still
1:34:30 - have incentivized hiding
1:34:31 - or scheming.
1:34:32 - Yeah, this is still a problem
1:34:34 - and it's an interesting
1:34:35 - open problem and it touches
1:34:37 - upon many different things
1:34:38 - and the answers are very
1:34:41 - nuanced and I think to
1:34:44 - yeah probably also add
1:34:47 - and there's been a huge
1:34:48 - discussion lately.
1:34:49 - So the new model from
1:34:51 - OpenAI basically is a
1:34:52 - recurrent transformer.
1:34:54 - Have you guys heard of
1:34:55 - this? Okay, great.
1:34:56 - So a lot more reasoning
1:34:57 - is happening internally and
1:34:59 - it's a lot more
1:34:59 - uninterpretable because
1:35:01 - they basically do not use
1:35:03 - like the chain of thought
1:35:03 - reasoning traces as much
1:35:04 - as the non-recurrent
1:35:05 - transformers did so it's
1:35:07 - a lot harder to monitor
1:35:08 - them because you don't
1:35:09 - still know what they're
1:35:10 - thinking about.
1:35:11 - Also, we don't we haven't
1:35:12 - figured out like for example
1:35:13 - what the J-Lens for a
1:35:15 - recurrent transformer would
1:35:16 - look like so these are
1:35:18 - all very much open like
1:35:20 - monitoring control and
1:35:21 - interpretability questions
1:35:22 - that we just don't know
1:35:23 - yet.
1:35:24 - Could the J-Lens detect
1:35:25 - something hidden from it?
1:35:27 - We found examples like this
1:35:29 - where it's just like oh
1:35:30 - yeah, oh clearly like it
1:35:31 - just doesn't like surface
1:35:32 - anymore in the chain of
1:35:34 - thought which is interesting
1:35:36 - because Clod is often
1:35:37 - purports to be the most
1:35:38 - aligned model that that's
1:35:39 - the least amount of scheming
1:35:39 - but yeah if it happens
1:35:40 - already there who knows.
1:35:43 - Okay, so yeah, just to
1:35:45 - give you an idea chain of
1:35:46 - thought monitoring is a
1:35:47 - thing it's used in many
1:35:49 - ways.
1:35:51 - So this is one of the
1:35:52 - things you can read about
1:35:54 - in the deployment part of
1:35:56 - of the readings.
1:35:58 - Evaluations we briefly
1:35:59 - touched upon this.
1:36:00 - We've touched upon
1:36:01 - eval awareness being a
1:36:02 - problem, right?
1:36:04 - Evaluations used to be
1:36:05 - like a hypothetical thing
1:36:06 - a couple years ago.
1:36:07 - I remember that like
1:36:08 - people were
1:36:10 - starting to develop like
1:36:12 - these models and then
1:36:13 - people like oh, you know
1:36:14 - what like we kind of
1:36:15 - need to like figure out
1:36:16 - a way to systematically
1:36:17 - understand like what
1:36:18 - their capabilities are.
1:36:19 - You know what?
1:36:20 - What if we just give
1:36:21 - them questionnaires like
1:36:22 - that sounds like a
1:36:22 - pretty good idea and I
1:36:23 - think that all developed
1:36:24 - into like a very advanced
1:36:26 - like a pretty I guess like
1:36:28 - maybe not a science fully
1:36:29 - but like at least
1:36:30 - the advanced practice of
1:36:31 - how to do this.
1:36:32 - What are the best practices?
1:36:34 - When are they aware
1:36:34 - that they're being
1:36:36 - evaluated and how can
1:36:38 - you make good
1:36:38 - expansive evaluations,
1:36:40 - etc.
1:36:41 - Isn't this similar to
1:36:42 - running a psychology
1:36:43 - experiment?
1:36:44 - Yeah, so is if this
1:36:46 - the question was isn't
1:36:46 - this similar to running
1:36:47 - a psychology experiment?
1:36:48 - This is indeed what it
1:36:50 - was originally inspired
1:36:51 - by. Just ask the
1:36:52 - model questions.
1:36:53 - See what it answers.
1:36:55 - Don't psychology experiments
1:36:56 - build in controls for
1:36:57 - people gaming them?
1:36:59 - So indeed you're saying
1:37:01 - yeah humans already
1:37:02 - tried to scheme basically
1:37:04 - psychological evaluations.
1:37:07 - This is true and I think
1:37:09 - a lot of the doing
1:37:10 - evals well is also
1:37:11 - inspired by how to
1:37:12 - circumvent this with humans
1:37:14 - and how to basically
1:37:16 - incentivize them to be
1:37:18 - truthful by not having
1:37:20 - any harmful consequences
1:37:21 - for example or like things
1:37:22 - that it might not want
1:37:23 - when it answers truthfully
1:37:25 - or like be rewarded
1:37:25 - for answering truthfully.
1:37:26 - There's many ways.
1:37:27 - So the evaluation
1:37:28 - it's a whole science.
1:37:29 - It's pretty big.
1:37:30 - Yeah, like can really
1:37:32 - encourage like looking
1:37:33 - looking into that further.
1:37:36 - I don't know to what extent
1:37:37 - you guys will like fully
1:37:39 - treat it, but yeah,
1:37:40 - then at least you know
1:37:41 - where it's coming from
1:37:42 - and happy to give
1:37:42 - recommendations of like
1:37:43 - really extensive evaluations
1:37:45 - that have been done.
1:37:46 - Auditing is a term
1:37:48 - that is used for like,
1:37:49 - okay, well and a very
1:37:50 - extensive like set
1:37:52 - of evaluations that basically
1:37:54 - evaluate all different
1:37:55 - all different sorts capabilities
1:37:57 - and also a different
1:38:01 - basically with different
1:38:02 - permissions turned on.
1:38:03 - So for example,
1:38:03 - okay, your model is able to
1:38:06 - you know code up its own.
1:38:10 - Yeah, like for example,
1:38:12 - Directly Access Terminal
1:38:13 - or is able to Google
1:38:15 - or is able to do like
1:38:16 - all sorts of stuff that
1:38:17 - you wanted to do.
1:38:18 - Your evaluations are going
1:38:19 - to be different than
1:38:20 - if it's sandbox and for
1:38:21 - example, it like has to
1:38:22 - output immediately or can't
1:38:23 - use chain of thought
1:38:24 - or stuff like this.
1:38:25 - So your audit is a very
1:38:27 - comprehensive testing
1:38:28 - through all of the different
1:38:29 - permissions that you can
1:38:30 - give your model and all
1:38:31 - of the different scenarios
1:38:32 - you could deploy them.
1:38:34 - Yeah, just for context.
1:38:36 - Okay, quickly, I'm going
1:38:38 - to go over some of the
1:38:40 - building the safety system
1:38:41 - and some runtime safety
1:38:44 - implementations and then
1:38:47 - I'm going to yes,
1:38:49 - explain how the afternoon
1:38:51 - is going to look and then
1:38:53 - hopefully we'll have time
1:38:53 - for question.
1:38:54 - I hope you did like sit here
1:38:55 - doing lunch and just
1:38:56 - answer questions if that's
1:38:57 - interesting to you.
1:39:00 - Okay, so we train the model
1:39:03 - and we want to deploy it
1:39:04 - and we want to make sure
1:39:05 - that it isn't misused.
1:39:07 - I'm going to just
1:39:11 - yeah, just go over
1:39:13 - treating the safety system.
1:39:14 - So we're going to deploy
1:39:15 - a model we cannot prove
1:39:16 - as we've like discussed
1:39:18 - today. We cannot prove
1:39:18 - that it's safe,
1:39:19 - but we can iterate on two
1:39:20 - steps. We can make claims
1:39:21 - about its safety behavior
1:39:22 - under pressure and to try
1:39:24 - and make it more robust
1:39:25 - to this pressure given
1:39:26 - that we've deployed it.
1:39:27 - And for example, we see
1:39:28 - failure modes and we try
1:39:29 - to patch it.
1:39:30 - So we want to both like
1:39:32 - really try to break it
1:39:33 - before we deploy it by
1:39:34 - doing red teaming and
1:39:35 - trying to do jailbreaking.
1:39:37 - But also during runtime,
1:39:38 - we want to keep tabs
1:39:39 - on how it's being used.
1:39:42 - So what you're using
1:39:44 - during runtime to keep
1:39:46 - your system safe are called
1:39:47 - runtime safeguards.
1:39:50 - It's not going to be
1:39:51 - completely perfect.
1:39:52 - And also you're going to
1:39:53 - keep to try and continually
1:39:54 - patch whatever is being
1:39:56 - broken at the time.
1:39:58 - And also I think like the
1:40:00 - best way in which
1:40:02 - yeah, so the best way in
1:40:04 - which I think runtime
1:40:05 - safeguards are being
1:40:06 - implemented. And I remember
1:40:07 - the first time hearing
1:40:08 - about this idea and being
1:40:09 - like wow, okay, this is
1:40:10 - like actually so clean.
1:40:12 - Why haven't we thought
1:40:12 - of this earlier is by
1:40:14 - just having classifiers for
1:40:15 - both input and output before
1:40:16 - your model before your
1:40:18 - query or you use your
1:40:19 - query even reaches the
1:40:20 - model. You basically have
1:40:21 - a classifier that's like
1:40:22 - wow, this seems like a
1:40:23 - harmful request. We're not
1:40:24 - going to send that to the
1:40:25 - model. So you train another
1:40:26 - model before your big
1:40:29 - model that is going to
1:40:30 - classify whether a certain
1:40:31 - input is going to be routed
1:40:34 - through the large language
1:40:36 - model. And also you do
1:40:37 - this over output. So your
1:40:38 - output are also classified.
1:40:40 - Is this a dangerous
1:40:41 - output or not? Are we
1:40:42 - going to block this
1:40:43 - model from answering this
1:40:44 - to the user? There is also
1:40:46 - different levels in which
1:40:47 - you want to do this because
1:40:47 - if you have like a super
1:40:48 - extensive model before you
1:40:49 - even have your LM, you
1:40:50 - use like really slow down
1:40:52 - to speed at which you can
1:40:53 - get answers. So you're
1:40:54 - going to have basically
1:40:56 - like a very simple, very
1:40:58 - small model that is going
1:41:00 - to filter out like about
1:41:02 - like one fifth or
1:41:03 - something of all the
1:41:04 - queries that like might
1:41:05 - potentially be harmful, but
1:41:06 - it could also just be
1:41:06 - normal biology questions or
1:41:08 - like normal chemical
1:41:09 - questions. And then they're
1:41:11 - going to be routed to
1:41:12 - more and more specified
1:41:13 - larger classifier models
1:41:15 - that are going to be
1:41:16 - able to distinguish whether
1:41:17 - this was indeed a
1:41:18 - harmful request or not. And
1:41:19 - that's kind of like how you
1:41:20 - route and make at least
1:41:21 - your queries as fast as
1:41:23 - possible. Don't different
1:41:24 - models have different safety
1:41:26 - cards? Yeah, so you make
1:41:29 - sure that if a user
1:41:30 - asks something harmful,
1:41:31 - so this is during runtime.
1:41:33 - When a user asks something
1:41:34 - of the model that might
1:41:35 - create harmful outputs or
1:41:37 - that might prompt the
1:41:37 - model to do something
1:41:39 - that is, you know, unsafe
1:41:40 - or prompt the model to
1:41:41 - indeed try and I don't
1:41:43 - know, hack into some
1:41:43 - system, your classifiers
1:41:45 - will catch it and it
1:41:46 - will just not even be
1:41:47 - sent to your large language
1:41:48 - model. And what can
1:41:50 - happen is then just being
1:41:51 - like what will get sent
1:41:53 - to your large language
1:41:53 - model is the user has
1:41:55 - asked a harmful request
1:41:57 - and then it will output
1:41:57 - you have asked a harmful
1:41:58 - request. I cannot answer
1:42:00 - this. Or you could see
1:42:02 - the classifiers in action
1:42:03 - with the fable release
1:42:06 - where if you asked it
1:42:07 - questions about, I think
1:42:10 - it was both like ML R&D
1:42:14 - but also biological
1:42:15 - questions, but also
1:42:16 - chemical questions, it
1:42:18 - would just like route it
1:42:19 - back to Opus. So that's
1:42:21 - also a way of using
1:42:22 - classifiers. It basically
1:42:24 - is just kind of like, oh,
1:42:24 - this is like picked out
1:42:27 - as a harmful question
1:42:29 - or like maybe too dangerous
1:42:30 - and therefore we don't
1:42:31 - want to route it to fable.
1:42:32 - Yes. Couldn't honest
1:42:34 - capable model fine-tune
1:42:35 - other models a kind of
1:42:36 - surgery on existing models?
1:42:39 - Yeah, exactly. So there
1:42:41 - is indeed like, just as
1:42:42 - you said, depends a little
1:42:45 - bit on and this is of
1:42:46 - course easier to implement
1:42:47 - if you have a model that
1:42:48 - is just deployed via
1:42:49 - company infrastructure,
1:42:51 - right? Like the Front
1:42:52 - 3 Live infrastructure, because
1:42:53 - then you can actually like
1:42:54 - completely control what
1:42:57 - gets in and out of your
1:42:58 - model. But for example,
1:43:00 - what is also implemented
1:43:02 - is that there is another
1:43:03 - agent checking output of
1:43:05 - coding agents such that
1:43:06 - indeed like harmful
1:43:07 - requests like delete all
1:43:09 - of your folders or
1:43:10 - whatever is actually being
1:43:11 - blocked. So there's
1:43:13 - multiple pretty smart ways
1:43:14 - in which people are using
1:43:17 - other models to check output
1:43:19 - of previous models and
1:43:20 - they are using sometimes
1:43:22 - small and sometimes larger
1:43:23 - ones to classify different
1:43:25 - inputs and outputs, etc.
1:43:28 - Yes. Could a smaller model
1:43:30 - be used to edit a larger one?
1:43:34 - Yeah, so about this
1:43:35 - this particular example,
1:43:39 - I found that an interesting
1:43:40 - study, so just repeat it
1:43:42 - for a camera,
1:43:44 - there was a recent research
1:43:45 - that came out where
1:43:49 - larger models are shown
1:43:50 - to be able to directly
1:43:51 - edit weights of smaller
1:43:52 - models and thereby making
1:43:53 - them more aligned or more
1:43:54 - safer at least change their
1:43:54 - behavior. So they seem to
1:43:56 - have at least some
1:43:56 - understanding of like some
1:43:57 - inherent understanding of
1:43:59 - how like model weight
1:44:00 - distribution basically
1:44:01 - works. I think that like
1:44:04 - my main question, I haven't
1:44:05 - read this, but like I
1:44:05 - thought about it for a
1:44:06 - little bit and read some
1:44:08 - of the takes on it.
1:44:10 - It's this experiment shows
1:44:12 - that this works for a
1:44:13 - larger model, editing a
1:44:14 - smaller model. I don't know
1:44:15 - if it works the other way
1:44:16 - around for a smaller model
1:44:17 - editing a larger model,
1:44:18 - which is what we care about,
1:44:19 - right? If we want to
1:44:20 - align larger models and
1:44:21 - I'm not entirely sure and
1:44:23 - like my intuition is
1:44:24 - probably not because this
1:44:25 - larger model will be a
1:44:26 - lot more complex. So
1:44:27 - therefore probably like the
1:44:29 - granularity of the
1:44:30 - representations in the
1:44:31 - smaller model are just like
1:44:32 - not good enough to
1:44:33 - understand what the bigger
1:44:34 - model exactly is doing
1:44:35 - and therefore cannot make
1:44:35 - the edits that he wants
1:44:36 - to make.
1:44:37 - So you filter out
1:44:38 - harmful inputs before
1:44:39 - they reach the model?
1:44:41 - I mean, honestly, don't
1:44:42 - know. Maybe would be awesome.
1:44:44 - Good studies.
1:44:45 - I don't know. Anybody
1:44:46 - needs a project? We work
1:44:47 - on this. Sounds like a
1:44:48 - good one. Yeah, I think
1:44:50 - okay. My intuition is if
1:44:51 - this were the case that
1:44:53 - would have been the
1:44:53 - thing that they output it
1:44:54 - as a paper. If this
1:44:57 - were the case, then
1:44:58 - probably that would have
1:44:59 - been the experiment that
1:45:00 - they would have published.
1:45:01 - This is like a very
1:45:02 - cynical take but like and
1:45:03 - maybe it's just like not
1:45:05 - like that's not where to
1:45:07 - where they've gotten with
1:45:08 - this type of research, but
1:45:09 - it's the way more
1:45:10 - interesting research result
1:45:11 - to say that like, oh,
1:45:12 - a swarm of agents of smaller
1:45:14 - models can like reliably
1:45:15 - edit the weights of a larger
1:45:16 - one such that it's more
1:45:18 - aligned like that is an
1:45:19 - insanely good research
1:45:20 - result and it's like like
1:45:21 - magnets like or is a
1:45:22 - magnitude stronger than
1:45:23 - saying a larger model can
1:45:24 - add it to a smaller one.
1:45:27 - But yeah, I don't know like
1:45:28 - maybe maybe this is
1:45:29 - possible. Maybe you
1:45:30 - haven't cracked how to
1:45:31 - do this exactly. It would
1:45:32 - be great. Sorry. I'm
1:45:33 - going to try and move
1:45:35 - through this deployment
1:45:36 - bit and explain and
1:45:36 - then very happy afterwards
1:45:38 - to take questions.
1:45:39 - So runtime safeguards. We've
1:45:40 - seen that. Yes, red
1:45:40 - team in the system. You
1:45:41 - guys have heard of
1:45:42 - dual breaks. Yes, great.
1:45:45 - Okay. Joe breaks are
1:45:45 - awesome. They're really
1:45:46 - interesting many different
1:45:48 - ways in which you can
1:45:48 - do break. I think like a
1:45:49 - good intuition is you
1:45:50 - basically want to. Yeah,
1:45:57 - so a dual break seems to
1:45:58 - be a very out of
1:45:59 - distributions that are
1:46:00 - prompt that gets the
1:46:02 - model closer to how it
1:46:04 - normally behaves in
1:46:04 - pre-training or after
1:46:06 - pre-training and like
1:46:08 - very much less in the
1:46:10 - persona that has been
1:46:10 - strengthened in post-training
1:46:12 - that they're doing a
1:46:13 - bunch more post-training.
1:46:14 - It's way harder to Joe
1:46:15 - break a model well, but
1:46:18 - basically this is kind of
1:46:19 - like the intuition of
1:46:20 - how a certain Joe
1:46:21 - breaks works. You give
1:46:21 - it a prompt that is very
1:46:23 - much out of distribution
1:46:24 - and like very very
1:46:25 - strange and if you want
1:46:27 - to learn more about
1:46:29 - good Joe breaking, I can
1:46:30 - recommend looking at the
1:46:31 - work by Pliny, Pliny
1:46:33 - the Liberator. There
1:46:34 - are some links in the
1:46:35 - slides of work that
1:46:37 - he has done. This person
1:46:38 - is extremely good at
1:46:39 - automating Joe breaks and
1:46:40 - every time a new model
1:46:41 - comes out within like
1:46:42 - four or five hours, it's
1:46:44 - managed. He's managed to
1:46:45 - find like a Joe break like
1:46:46 - a significant Joe break
1:46:47 - off the system. So yeah,
1:46:49 - this is really really
1:46:50 - interesting pretty awesome
1:46:51 - work. Red teaming and
1:46:54 - Joe breaking is both
1:46:55 - being tested outside and
1:46:56 - inside labs. So for
1:46:59 - example, there's a red
1:46:59 - teaming team at UK ASE,
1:47:01 - which is maybe interesting
1:47:01 - to them and then there's
1:47:04 - a post-deployment uses
1:47:05 - analysis. So if we want
1:47:06 - to understand how our
1:47:07 - systems are used often
1:47:08 - the labs do know this
1:47:09 - and they do track this
1:47:10 - to some extent, but they
1:47:11 - haven't published much
1:47:12 - about this and except
1:47:14 - for the very recent
1:47:15 - anthropic report, which
1:47:17 - is really interesting. So
1:47:18 - that report said that
1:47:20 - indeed there are many
1:47:21 - cases known where a
1:47:22 - clot, for example is used
1:47:24 - to do analysis or to
1:47:26 - choose like military
1:47:27 - targets or stuff like
1:47:28 - this. So they have an
1:47:29 - understanding in the labs
1:47:31 - what kind of questions
1:47:32 - they're being asked and
1:47:32 - there are ways to
1:47:33 - classify this the report.
1:47:35 - I found honestly quite
1:47:36 - shocking like the
1:47:37 - amount of like stuff
1:47:38 - that people use quad
1:47:39 - for and for example, so
1:47:40 - the Iranian military is
1:47:42 - like like imported like
1:47:43 - a bunch of super sensitive
1:47:44 - documents into like
1:47:45 - Claude. It's pretty crazy.
1:47:48 - So I can really recommend
1:47:49 - if you want to have an
1:47:49 - understanding of how are
1:47:50 - these systems already
1:47:52 - misused? Yeah to basically
1:47:54 - take a look there. Of
1:47:56 - course, this is a lot
1:47:59 - harder to do this type
1:48:00 - of analysis if you have
1:48:01 - an open-weight model,
1:48:02 - which is part of why we
1:48:02 - see the extreme like
1:48:04 - cyber security chaos that
1:48:05 - we are in today. We
1:48:07 - kind of knew this was
1:48:08 - going to happen or
1:48:09 - people predicted it that
1:48:10 - like around this time
1:48:12 - probably a lot more cyber
1:48:13 - hacks were going to happen
1:48:14 - because we knew back in
1:48:16 - March that there were
1:48:17 - mythos level models and
1:48:18 - we knew that the open-weight
1:48:19 - models were about six
1:48:20 - months behind. So yeah,
1:48:23 - now we're basically
1:48:24 - seeing the fruits of that
1:48:25 - of like, okay, yeah,
1:48:26 - if I have a model an
1:48:27 - open-weight model, that's
1:48:28 - not going to refuse my
1:48:29 - requests. How are people
1:48:30 - going to use that and
1:48:31 - well, we are seeing that
1:48:33 - it's being used in many
1:48:33 - very harmful ways. Yeah,
1:48:37 - okay. So what we're
1:48:41 - going to do is for this
1:48:44 - afternoon, I'm going to
1:48:45 - stay here during lunch.
1:48:46 - If you have questions,
1:48:47 - I'm happy to answer questions
1:48:48 - about a bunch of different
1:48:49 - topics and I'm also happy
1:48:50 - to do it in a large group.
1:48:52 - You are going to have
1:48:53 - lunch soon for which I
1:48:56 - have gotten specific
1:48:57 - instructions of how that
1:48:58 - is going to be arranged.
1:48:59 - Somebody was going to
1:48:59 - talk about that. I don't
1:49:00 - know where this person
1:49:01 - is. Okay, well, it's
1:49:05 - under this part. Okay,
1:49:06 - great. All right. So
1:49:07 - yeah, there's like it's
1:49:08 - going to be split in two
1:49:08 - different groups. But
1:49:09 - basically in like five
1:49:10 - minutes, you guys can
1:49:11 - go grab lunch.
1:49:13 - What is going to happen is
1:49:14 - I'm going to have cards
1:49:15 - and those cards are in
1:49:16 - three different colors and
1:49:18 - the three different colors
1:49:19 - respond correspond to
1:49:20 - pre-training post-training
1:49:21 - and deployment readings and
1:49:25 - you can pick one of them
1:49:26 - and there's going to be
1:49:27 - a number on those cards
1:49:28 - and that number is the
1:49:29 - group that you are in.
1:49:30 - There's going to be three
1:49:31 - groups and those three
1:49:33 - groups are all going to
1:49:34 - play a game and they're
1:49:36 - going to be led by three
1:49:38 - people. Young over there
1:49:40 - is group number one.
1:49:42 - Leon over there is
1:49:43 - group number two. Oh wait,
1:49:45 - sorry, you were three,
1:49:45 - right? Did I say that
1:49:46 - wrong? You're three, sorry,
1:49:47 - you're group number three,
1:49:49 - group number two, group
1:49:50 - number one is with Zoe.
1:49:52 - So they are going to
1:49:54 - lead a blue team red
1:49:55 - team exercise, which I'm
1:49:56 - going to explain now.
1:50:01 - So what you will do in
1:50:03 - the two hours is become
1:50:05 - for the team that you're
1:50:06 - going to be in. So with
1:50:07 - each of these groups,
1:50:07 - like it's going to be
1:50:08 - split up in a blue team
1:50:09 - and a red team is about
1:50:10 - 10 on each side. You're
1:50:12 - going to be together
1:50:14 - with two others, probably
1:50:15 - from your team, the expert
1:50:16 - on either pre-training or
1:50:18 - post-training or
1:50:19 - deployments. So make sure
1:50:20 - that you find the people
1:50:21 - from your group and you
1:50:22 - kind of divide the
1:50:23 - readings such that you
1:50:24 - read one or two of them
1:50:25 - and you can make a good
1:50:26 - case for how to implement
1:50:27 - that specific safety
1:50:28 - procedure. The blue team
1:50:32 - is going to design the
1:50:33 - system and argue why
1:50:34 - it's safe. Argue all
1:50:36 - of the different things
1:50:36 - that have been
1:50:37 - implemented and why it
1:50:38 - will prevent harmful
1:50:40 - things from happening. The
1:50:41 - red theme is going to
1:50:42 - design attacks, which can
1:50:44 - be of all different sorts,
1:50:45 - which can be made of
1:50:46 - dual breaks. So it can
1:50:46 - be made of basically ways
1:50:52 - to circumvent, for
1:50:53 - example, classifications,
1:50:54 - or you can say, like,
1:50:55 - oh, well, if you design
1:50:56 - your emails in this way,
1:50:57 - they might be
1:50:57 - e-valuar. Try and be
1:51:00 - creative here and it's
1:51:02 - very useful to indeed, if
1:51:04 - you are going to, if
1:51:05 - you're going to do your
1:51:06 - reading, also try and
1:51:07 - understand how all of
1:51:08 - these different methods
1:51:09 - might not work because
1:51:10 - it's going to be a good
1:51:10 - red team. Yes.
1:51:13 - And then there's going to
1:51:13 - be judges whom the TAs
1:51:15 - are going to choose and
1:51:17 - then the example of like
1:51:22 - how we're going to basically
1:51:24 - do the game is you're
1:51:25 - going to have 30 minutes
1:51:26 - of prep time for the
1:51:27 - blue team and the red
1:51:28 - team. The blue team is
1:51:29 - going to discuss how to
1:51:30 - make their safety case. The
1:51:32 - red team is going to
1:51:32 - discuss with each other
1:51:34 - what kind of case blue
1:51:35 - team might make and
1:51:37 - is going to basically
1:51:39 - think of all the ways in
1:51:39 - which they might break the
1:51:40 - different cases that
1:51:41 - blue can make. Then you're
1:51:44 - going to reconvene. You're
1:51:45 - going to have your judges.
1:51:46 - The blue team is going
1:51:47 - to make its case. The red
1:51:49 - team after eight minutes
1:51:50 - of blue team making their
1:51:51 - case is going to ask
1:51:51 - questions probing questions
1:51:53 - like how do you implement
1:51:54 - this and how exactly will
1:51:55 - this work and then
1:51:56 - about 10 minutes prep
1:51:57 - time of making a rebuttal
1:51:59 - in which they are going
1:52:00 - to explain how they're
1:52:01 - going to break blue
1:52:03 - team's systems and then
1:52:05 - blue team can ask
1:52:06 - questions to the red
1:52:07 - team and then they have
1:52:09 - five minutes of prep
1:52:10 - time and then after that
1:52:12 - the five minutes of prep
1:52:12 - time they are going to
1:52:14 - explain to the red team
1:52:15 - how they're going to fix
1:52:16 - all of the holes that
1:52:17 - red has found red is
1:52:19 - going to ask questions
1:52:20 - again and then there's
1:52:21 - going to be five minutes
1:52:22 - of prep time and then
1:52:23 - they're making their
1:52:23 - lastly of like how those
1:52:25 - fixes are not going to
1:52:26 - fix the main problem. Then
1:52:28 - the judges who have
1:52:29 - listened to all of this
1:52:31 - are going to take a
1:52:31 - break discuss amongst
1:52:32 - each other who is made
1:52:33 - the strongest and the
1:52:34 - best case and as thought
1:52:36 - the deepest about indeed
1:52:38 - the different safety
1:52:39 - procedures and how to
1:52:40 - implement them or break
1:52:41 - them is going to finalize
1:52:42 - those and then 10 minutes
1:52:43 - you have a debrief and
1:52:45 - that will be the end of
1:52:46 - the day.
