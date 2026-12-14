---
title: "AI alignment | George Robinson | ILIAD Intensive, Nov 2026"
channel: "Lens Academy"
url: "https://www.youtube.com/watch?v=sNKnuMhvmAE"
private: true
---

0:16 - Welcome to the introduction to AI alignment.
0:19 - I'm George.
0:20 - I think probably most people don't know me.
0:22 - I am an internal researcher at Iliad.
0:26 - I have been for about three weeks.
0:27 - Prior to that, I was at the alignment research center
0:30 - in Berkeley for two years,
0:32 - before which I was a number theorist
0:35 - and did nothing to do with AI safety.
0:37 - So yes, I've been in the field for,
0:41 - as I say, a couple of years.
0:43 - I work on kind of very technical,
0:47 - something called mechanistic explanation,
0:49 - which we'll maybe see slightly at some point today.
0:53 - But today's gonna be a very broad overview of the field,
0:57 - what people care about,
0:59 - what is going to be discussed kind of over the next four weeks
1:03 - and hopefully give you a bit of a sense
1:06 - of what problems you're interested in,
1:08 - which areas you want to kind of focus your time on.
1:13 - And there's gonna be a little bit of an intro,
1:15 - but then after that, basically we've got,
1:17 - I think six topics,
1:20 - which is gonna correspond to an hour each.
1:23 - I'm only gonna talk for a little bit at the beginning
1:25 - because there's lots of interesting things to read
1:28 - that will be more informative than me talking at you.
1:32 - So I'm gonna kind of intro the topic for a bit
1:35 - and then there's a couple of readings for you to do
1:37 - if you want to choose something to read.
1:39 - And then we'll kind of discuss in small groups
1:41 - and I'll wander around and chat to people.
1:44 - We'll then come back to everyone in one go,
1:47 - do a bit of a debrief, answer some of the questions,
1:50 - and then we'll have a 10 minutes break
1:51 - before the next topic starts.
1:54 - If at any point in the discussion,
1:56 - well, we're gonna go into small groups.
1:58 - I have this board over here.
2:00 - I want people to try and be brave
2:03 - and come and write up questions on the board.
2:07 - So for each topic,
2:08 - we're gonna cover this board with questions.
2:10 - I'll take a picture of it or something
2:12 - and then we can record those
2:14 - and maybe at the end of the intensive,
2:15 - you can look back and you will know all the answers
2:18 - to the questions or you'll realize
2:19 - that they're all way more complicated
2:20 - than you thought they were or something like that.
2:24 - Okay, are there any questions so far?
2:26 - Rough schedule?
2:28 - Yeah, so first thing,
2:29 - I'm just gonna talk a little bit about,
2:32 - I guess, why we're here.
2:33 - We're all here because we think there's something going on,
2:36 - something's wrong.
2:38 - And I'll talk a little bit about the risks of AI.
2:43 - Then the first topic is going to be about alignment targets.
2:48 - So this is a little bit more,
2:50 - what do we actually want?
2:51 - How can we define exactly what the goal is?
2:56 - What is alignment?
2:57 - What are we after?
2:59 - The second two sessions,
3:01 - which will be split over lunch,
3:03 - are going to be about kind of the technicalities
3:06 - of how training produces such a model,
3:09 - how it would produce something that's aligned,
3:11 - how it will produce something that's not aligned.
3:14 - And then the last three are gonna be more of an assessment
3:17 - of how we're doing so far,
3:20 - which might be a little bit of a depressing afternoon.
3:23 - But yeah, we'll kind of cover some more of the risks,
3:29 - how we kind of measure these things.
3:30 - And particularly, we'll do a case study
3:32 - on the hugging face incident,
3:33 - which I'm sure lots of people have spent some time
3:36 - thinking about.
3:38 - All right, okay, where do we go next?
3:42 - Yeah, this is just a very broad overview
3:45 - of what people do in AI safety.
3:50 - This intensive in particular is gonna be here.
3:54 - We're gonna be doing conceptual research,
3:56 - talking about conceptual research.
4:00 - But there's all sorts of other stuff
4:01 - that goes on behind,
4:04 - well, I say behind,
4:04 - because I think conceptual research is at the front,
4:06 - it's the most important thing,
4:07 - but that's maybe slightly biased.
4:09 - There's a whole bunch of other stuff
4:10 - that goes on in AI safety
4:12 - that we're not really going to cover.
4:14 - But it's worth spending some time
4:16 - familiarizing yourself with those things,
4:20 - what the different orgs are
4:21 - that work in these different things.
4:23 - This is covered really well at this AI safety field map.
4:27 - So I'd recommend in some free time,
4:30 - go and just browse the map,
4:32 - click on random things,
4:35 - oh yeah, sorry, FYI,
4:36 - I think these should now be in the Discord.
4:39 - So maybe someone can confirm
4:40 - that this is in the Discord,
4:41 - the slides should be in the Discord.
4:42 - So if you want to visit this while I'm talking,
4:46 - then you can just do that
4:47 - and then ignore me for the rest of the few minutes
4:51 - that I'm gonna talk.
4:52 - Okay, great.
4:54 - Right, first thing to say
4:56 - is a little bit about the risks.
4:58 - I guess this is why we're all here.
5:03 - Yeah, these are sort of,
5:06 - in my mind, these are slightly ordered
5:08 - in how relevant they are to what we're doing
5:11 - with the most relevant being at the end.
5:15 - So the first thing is misuse,
5:17 - which I think personally I'm most worried about this.
5:21 - Maybe other people disagree.
5:22 - This is something I'm very worried about misuse,
5:24 - but I kind of have nothing that I can do to help.
5:27 - So if any of you think you can actually do more
5:29 - to help about misuse,
5:29 - then maybe you should think about that a bit.
5:32 - But I'm a mathematician,
5:34 - so I can't do anything about that.
5:36 - People scare me.
5:37 - So then there's AI enabled coups,
5:41 - which, yeah, I mean,
5:43 - we're all aware of the fact that the current trend
5:47 - is that a small amount of people have a lot of power.
5:51 - Currently, they can't do all that much with it.
5:55 - But I think this is also something that,
5:58 - I don't know, six months time, 12 months time,
6:02 - AI enabled coups are something that we're probably gonna see
6:05 - a little bit more of.
6:08 - Gradual disempowerment,
6:10 - someone's a bit of a confusing one.
6:11 - I think there's lots of versions of this in the literature
6:17 - where sometimes it's that we're being purposely
6:20 - sort of fooled into not really caring about anything.
6:23 - And it's just, it's like wall-e,
6:25 - they're all just sitting in their chairs
6:26 - and drinking their smoothies
6:27 - and they're not actually in control of anything.
6:30 - So there's sort of a lot of stories
6:33 - about how we gradually just lose control over our lives.
6:37 - And that's gradual disempowerment.
6:39 - And then the last one,
6:41 - and probably the most important one
6:43 - for alignment intensive is misalignment.
6:46 - So this one, defining alignment is kind of
6:50 - a complicated thing and we'll get onto it.
6:51 - But this one is that the model does not attempt
6:55 - to do what you want it to do,
6:59 - is maybe a reasonable definition.
7:01 - But as I say, there's gonna be a lot of slides
7:04 - to come on what exactly misalignment is.
7:09 - So this is the sort of the technical nub of the problem
7:13 - if you're actually designing AI models.
7:15 - And this is what we're gonna spend most of the day
7:18 - and I think the intensive talking about.
7:22 - Are there any questions?
7:24 - You said you're not very concerned
7:25 - about the first risk misuse.
7:27 - Oh, no, sorry.
7:28 - I am very concerned about the first one.
7:30 - I just can't do anything about it, yes.
7:32 - But maybe there was more to the question.
7:34 - Could there be mechanisms to control potential users
7:37 - or is it off topic?
7:40 - Yeah, I mean, I think this is a lot of governance
7:44 - and policy and stuff like that
7:46 - as well as technical problems.
7:49 - And I think those are a very different skill set
7:53 - to the sort of technical work that I do.
7:58 - So, you know, I don't pretend that a background
8:00 - in number theory is gonna help anyone solve these problems.
8:04 - Whereas, sorry, yes.
8:06 - Using AI to cause harm often involves jailbreaking.
8:10 - Couldn't that be a technical problem to work on?
8:14 - The question was that a lot of the times
8:16 - that people cause harm using AI
8:18 - is through technical things like jailbreaking.
8:23 - So, yes, I agree that that is definitely a part of this
8:28 - that is a technical problem.
8:31 - So, what I consider,
8:33 - I kind of tried to give a little bit of a definition
8:35 - of alignment as being the model tries to do
8:39 - what you want it to do.
8:42 - And under that definition,
8:47 - you might want it to cause harm.
8:49 - And then solving alignment is actually not a judgment
8:54 - in my mind about what the user is asking for necessarily.
8:59 - So, for me, you can have a perfectly aligned model
9:03 - and people can still misuse it.
9:05 - So, the particular technical problem
9:07 - that I'm thinking about is sort of orthogonal to misuse.
9:13 - But there are a lot of,
9:15 - obviously a lot of technical things in there.
9:17 - I think I'm personally slightly more pessimistic,
9:23 - technical research being helpful up here than down here.
9:27 - I think my own impression is that
9:30 - this is gonna be solved more by policy governance,
9:34 - that sort of thing.
9:35 - Couldn't the AI system itself detect bad intentions?
9:38 - Say someone trying to break a crypto code.
9:42 - Yeah, yeah, yeah.
9:44 - I mean, then you're having to kind of really
9:48 - write down some sort of specification of what is right.
9:54 - And that starts to get a bit tricky.
9:57 - I think there's definitely,
9:59 - there's lots of work to do there.
10:02 - But specifying, I mean, there's some counter examples
10:06 - to what I'm gonna say later on in the talks.
10:10 - But generally, I'm not gonna talk very much about
10:13 - what is actually the right thing to do.
10:15 - I'm gonna talk about getting models
10:17 - to do what we want them to do,
10:21 - which is slightly different.
10:22 - We will have some specification of like,
10:24 - this is what we think you should do.
10:26 - And we want the model to sort of aim at that, whatever,
10:31 - set of rules or intentions or inferred preferences
10:34 - or something.
10:36 - But if we've got that wrong,
10:39 - that's a slightly different question.
10:42 - Yes, yeah.
10:44 - Okay, great.
10:47 - Yeah, I have a slight scaremongering slide.
10:50 - Yeah, this is all going on right now.
10:53 - I think maybe two years ago,
10:54 - this was slightly more theoretical
10:58 - that these sort of misalignment problems are happening.
11:02 - But yeah, I mean, this is all stuff that is occurring
11:06 - as we speak, I suppose.
11:09 - Yeah, I think maybe I should add something
11:12 - to this bullet point here,
11:15 - described their misalignment risk as low.
11:17 - It did go from very low to low.
11:21 - So maybe I should have put that in the slide.
11:24 - And yeah, meter basically said,
11:30 - it's because the models can't do all that much.
11:32 - If they could do more, they would be more dangerous.
11:35 - So yeah, this isn't particularly comforting, I suppose.
11:40 - We're gonna talk a lot about the hugging face incident.
11:44 - Later, that's the last session today.
11:48 - And yeah, this is an interesting thing
11:50 - which maybe people want to read about slightly
11:53 - and I think I might have 10 minutes for reading after this.
11:58 - Which is, there's an evaluation of the,
12:05 - I think it's the software engineering benchmark
12:09 - and meter were trying to apply this
12:12 - to GPT 5.6 Sol and basically it cheated so much.
12:17 - Depending on whether you include the ones where it cheated,
12:20 - that changed their estimate of its time horizon by 30x.
12:25 - So it just cheated an enormous amount
12:27 - and that made it a lot better.
12:28 - So they were basically like, well,
12:30 - our measurement isn't particularly usable at this point.
12:35 - So yeah, this stuff is all now going on quite a lot.
12:39 - Okay, so this is gonna be session one
12:42 - which we're gonna start in 15, 10, 15 minutes.
12:46 - So yeah, there's some time now for questions
12:50 - or if anyone wants to sit and read some of the things
12:53 - that have been referenced on the previous slides,
12:56 - then we can do that and have a little bit of a break
12:59 - before we start the proper stuff at half past.
13:02 - So yeah, are there any questions?
13:04 - Yes.
13:05 - Can you say more about the ways
13:06 - it was cheating against the benchmark?
13:09 - Yeah, the question is, can I say more about the ways
13:12 - in which it was cheating against the benchmarks?
13:16 - I think if I remember correctly,
13:19 - a lot of it was going after the scoring mechanism
13:24 - because obviously there's quite a lot of framework
13:32 - built around these things in order to determine
13:34 - whether it's actually succeeded or not.
13:36 - And sometimes models will just say,
13:38 - oh, well, I can go in and I can actually just change this.
13:42 - So it says, yes, I've succeeded
13:45 - without actually doing anything different.
13:47 - So I think it was mostly going for the scoring
13:51 - but I would have to check
13:53 - or we can check over the next 10 minutes
13:55 - and then we can announce it at the end.
13:59 - That was, yeah, this paper here.
14:02 - So if you've got the slides, you can click on that
14:05 - or if you just Google that, then it will come up.
14:09 - Yeah, any other questions?
14:10 - Yes.
14:11 - Is there any evidence of hacking on maths questions?
14:15 - Do any of these models use lean?
14:19 - Well, so there was this thing that came out
14:21 - just after the Navier-Stokes results
14:24 - where they said that the lean proof was different
14:28 - from the published proof
14:30 - but actually it was still a kind of valid.
14:32 - I haven't heard yet of anything trying to hack lean.
14:36 - I think it has happened.
14:38 - A conjecture was announced as proven.
14:42 - Oh, right.
14:44 - Okay, so yes, there you go.
14:46 - It has happened, I wasn't aware.
14:48 - The typical behavior is to try to exploit bugs
14:50 - in the proof checkers kernel.
14:54 - Okay, well, we're gonna add that to the,
14:56 - I'm gonna read that in the next 10 minutes then.
14:58 - Yeah, so supposedly the collapse conjecture
15:00 - was claimed to be solved
15:02 - and it turns out that it was just hacking me.
15:05 - So that's just great.
15:08 - Yes.
15:12 - Since then there's a new kernel where you can't proof false
15:15 - and a comparator that checks the proof step by step.
15:21 - Okay, so maybe they fixed lean.
15:22 - I don't know, it's all happening.
15:25 - Yeah, I think that's something to read about.
15:30 - Yeah, okay, we've got 10 minutes
15:31 - until we start with the first proper session.
15:33 - Yes, another question.
15:34 - With collapse, the model wasn't hacking lean on its own.
15:38 - It was explicitly asked to.
15:42 - Okay, new update.
15:43 - It only hacked collapse because it was told to.
15:46 - Okay, great.
15:48 - Yeah, wonderful.
15:51 - Okay, so let's have a 10 minute break.
15:53 - If anyone wants to capture more on the collapse news,
15:56 - then we can do that.
15:57 - And then we'll start on alignment targets at half past.
16:06 - Okay, so now we're starting a session.
16:09 - So we'll do roughly this.
16:11 - I'm gonna set a timer so that I don't go
16:13 - way over my five minutes.
16:15 - And then, let's see.
16:19 - Let's set a timer for seven minutes
16:21 - so that I don't go over my five minutes.
16:24 - Okay, right, so yes.
16:25 - The first thing I wanna talk about is alignment targets.
16:28 - So this is the question of,
16:32 - you know, what do we actually want?
16:35 - And I tried to split this up into sort of three things.
16:44 - So the first one is scope.
16:46 - This is a little bit more about the sort of
16:49 - particular architecture of thing we're going to produce.
16:53 - But it can be thought of as a target as well.
16:55 - So scope is which questions and actions
16:58 - are you allowed to perform?
17:00 - So is this going to be an AI model
17:02 - that can just use some tools?
17:05 - Is it going to be ones that can make specific moves
17:08 - in a specific environment, like a go playing model?
17:13 - Is it going to be sort of a fully agentic thing?
17:17 - That's kind of part of our target of what we want to make.
17:20 - Then we have the source, which I consider this as sort of
17:26 - whose values are you trying to take from?
17:32 - So obviously you could just train your own model
17:36 - and you can be the source
17:38 - and it can just follow what you want it to do, that's fine.
17:42 - It might be a group of people
17:45 - or it might be all of humanity
17:47 - or it might be some sort of document of rules.
17:50 - So you might have essentially a constitution
17:52 - that the model has to follow.
17:55 - This is kind of the source values
17:57 - that we want the model to.
18:01 - To behave according to.
18:02 - And then finally we have the interpretation of how,
18:08 - if we say we want my values, me as a person,
18:13 - does that mean if I literally tell you what to do,
18:16 - I want you to follow my instructions?
18:18 - Does it mean if I tell you what to do,
18:21 - I want you to figure out what I actually want
18:23 - and then follow those sort of preferences?
18:26 - I also put here, if I,
18:29 - maybe you can tell the model to perform the actions
18:31 - that it would think that I would choose
18:34 - if it spent like a year explaining all the information to me
18:39 - and educating me about what the best decision is
18:42 - and then with all that information,
18:44 - I might decide some particular thing
18:46 - and it will try and do that.
18:50 - Or it might be some kind of very complicated
18:53 - if we took all of humanity
18:54 - and let them reflect on how their lives would be better
18:58 - or the lives of their grandchildren
19:00 - and if they had all the information
19:02 - and they sat and reflected by a nice pool in the mountains
19:07 - for many years, what would they eventually want you to do?
19:11 - So there's all sorts of interpretations
19:12 - of these particular sources.
19:16 - So yeah, the kind of starting part of alignment
19:20 - is what do we count as going well?
19:24 - We want to make AI go well.
19:26 - What is go well?
19:26 - What is the target that we're gonna aim at?
19:31 - So I've got a couple of different examples here.
19:36 - So one of them is, yeah, just follow my instructions.
19:41 - So the source here is the operator of the model
19:46 - and then the interpretation is just the letter of the law
19:51 - follow the instructions.
19:52 - Or there's this thing called intent alignment,
19:57 - yeah, I recommend this reading here,
20:00 - Cristiano clarifying AI alignment.
20:03 - He talks about intent alignment there.
20:06 - And this is, I think he defines it as the model is aligned
20:12 - if it wants to do, or if it tries to do what I want.
20:17 - And so what I want is sort of an inferred preference
20:20 - rather than necessarily exactly what I've written down.
20:24 - Then we have, yeah, a constitution.
20:26 - So this is more like what the frontier models do now.
20:29 - So Claude has a constitution.
20:32 - And that is a document, a set of principles.
20:37 - I think with Claude, they have this sort of,
20:40 - they have this constitution,
20:42 - but then what they actually say is first,
20:44 - you should be broadly safe.
20:48 - And then next, you should be, is it broadly honest?
20:51 - I don't know what second.
20:52 - Third is follow the constitution, and fourth is be useful.
20:58 - So they sort of have this document,
21:01 - but then that sits within this hierarchy of principles.
21:07 - But it's also supposed to infer
21:11 - what your preferences are from the principles.
21:13 - So this is another case of interpretation.
21:17 - There's a document, which is the source,
21:19 - but it's supposed to infer from the document
21:21 - roughly what you want.
21:23 - So it uses inferred preferences.
21:26 - And then the last one is this thing called
21:28 - coherent extrapolated volition, which is,
21:32 - yeah, this kind of crazy, let's take all of humanity
21:35 - and imagine that we were smarter and better people
21:40 - and more empathetic towards each other
21:42 - and this whole kind of list of things.
21:46 - As you can imagine, this is Eleazar.
21:49 - And you try and get the model to act according to that.
21:54 - So yeah, there's all sorts of things
21:57 - that you can decide as your target.
22:01 - And then the sort of technical problem,
22:04 - which is the rest of today is kind of how do we aim at that?
22:08 - Well, I'm doing okay.
22:10 - Sorry, yes, we can go back.
22:14 - Yeah, great, okay.
22:19 - Okay, yeah, and another thing that I wanted to quickly say here
22:21 - is that when I'm, for me today, talking about alignment,
22:27 - and I think generally for most people,
22:29 - it doesn't necessarily mean good.
22:31 - And this is something that we've kind of touched on already.
22:34 - So first of all, it's saying that,
22:37 - you know, it's trying to do what you want.
22:40 - It might be bad at it.
22:42 - It might just fail because it doesn't know information
22:44 - or it's not got enough compute or something like that.
22:46 - But we want it to really be trying
22:48 - to do the thing that we want.
22:51 - And also I might want bad things.
22:55 - And so we're not kind of making any sort of moral judgment
22:59 - about what it's doing.
23:01 - So that's kind of some things to maybe remember
23:05 - that they're not necessarily part of alignment.
23:08 - Okay, that's my time.
23:08 - So I think, oh yeah, sorry, one more slide.
23:12 - So yeah, we've got this target that we're gonna aim at,
23:17 - but then there's a question of what if we fail
23:21 - to hit that target?
23:23 - And there are these two things, courageability and control,
23:27 - which kind of give a little bit of an answer
23:30 - of what if we don't exactly reach the target
23:34 - that we're after.
23:35 - Courageability says that you should be open to correction.
23:40 - So I think both OpenAI and Anthropic use some sort of notion
23:47 - of courageability in their rules for their models.
23:52 - And then control is to kind of put the model
23:54 - in a bit of a box and say,
23:56 - even if it does try and do something horribly unsafe,
24:00 - it shouldn't be able to cause harm.
24:03 - So yeah, these two things are kind of,
24:06 - if you get the target wrong, what do you do?
24:10 - Okay, so now we're gonna do some reading.
24:13 - These are the four options that we have.
24:17 - The links are at the bottom,
24:18 - which I think you should have.
24:21 - So yeah, what I'd recommend is kind of pick one of them,
24:24 - do a little bit of reading on your own time.
24:26 - I'm gonna wander around.
24:27 - So if you want to ask me questions,
24:29 - then I can try and ramble about it
24:31 - for a little while until we get bored.
24:34 - And after that, we're gonna have a bit more
24:37 - of a kind of discussion just in your local groups.
24:41 - So yeah, just pick whichever one you fancy.
24:44 - So we'll have roughly 20 minutes of that.
24:49 - And then we'll start some discussion.
24:51 - Are the readings alternatives to each other?
24:53 - Or is it good to read all of them for the full picture?
24:57 - Yeah, so the question was,
24:59 - are they somehow equivalent and you just pick one
25:02 - based on taste or should you kind of
25:04 - eventually read all of them?
25:07 - They are all talking about separate things,
25:10 - but I would imagine hopefully in the discussion area,
25:13 - if you just talk to the people in your local neighborhood,
25:18 - they will tell you a little bit more
25:19 - about what was in the other ones.
25:20 - And yeah, eventually, sure, I think they're all good to read,
25:26 - but I think it's good to pick one
25:28 - and go into it in a bit of detail.
25:30 - Okay, off we go.
25:36 - We're just gonna have a little 10 minutes debrief.
25:40 - If anyone wants to ask questions to me
25:43 - or I'll let someone's thoughts
25:46 - or if people have had thoughts that they want to share,
25:50 - then we can share a box and I'll give out the microphone.
25:54 - Okay, there's a question.
25:56 - How do you even test for alignment?
25:59 - Well, if you're a theoretician like me, you don't.
26:07 - Yeah, I was drawing something on the board earlier
26:12 - that maybe I should draw back on it
26:16 - and which is something that I think,
26:20 - in my mind is roughly how I think about these things,
26:24 - which is when we're training a model,
26:30 - initially, we start off with loads of noise,
26:32 - there's just lots of nonsense.
26:35 - And then as we train, hopefully this isn't blocked,
26:39 - we kind of still have this lovely noise around,
26:41 - but then we have a whole bunch of structure
26:46 - that has been built in.
26:50 - Like part of our job, or a lot of people work on,
26:53 - is trying to identify some or all of this structure
26:57 - as you go along.
26:58 - And then for me, partially,
26:59 - how I would want to actually measure alignment
27:02 - is to see whether this structure points at the kind of target.
27:09 - Because I think there's still all this noise around
27:13 - and the noise might mean that the model is just kind of bad.
27:16 - And so the model as a whole might point slightly off target,
27:22 - but that's just because there's this structure
27:24 - that's trying to do something
27:25 - and then it can't see that well or whatever.
27:28 - There's some stuff that is meaning
27:30 - that it's not going to perfectly do
27:33 - what this kind of structure is aiming at.
27:36 - So for me, that's sort of the kind of picture I have,
27:41 - is if I were to try and measure alignment,
27:43 - it would be to try and identify the structure
27:46 - within the model and then figure out
27:49 - if that is pointing towards the target.
27:52 - Empirically, it's a whole different thing.
27:55 - And I think what you might do is,
27:58 - we're gonna have a slide later on called model organisms,
28:05 - which is kind of a whole bunch of examples of things
28:07 - that are kind of clearly not aligned.
28:10 - So you might have something that's clearly reward hacking
28:15 - or all these other kind of toy examples.
28:17 - And one thing that you might do is try and find
28:19 - those toy examples within your larger model.
28:21 - So you won't necessarily get a number that's like,
28:23 - it's from naught to a hundred, it's this much aligned,
28:27 - but you might have like, oh, we tested for these behaviors
28:29 - and we like couldn't make it do this.
28:31 - We tested for these misaligned behaviors
28:33 - and we couldn't make it do this.
28:34 - So like, it seems pretty good.
28:37 - That's generally the impression that I get,
28:40 - but yeah, I'm not an empiricist,
28:43 - so I don't spend that much time
28:44 - actually kind of measuring it.
28:46 - Yes, another question.
28:48 - Yeah.
28:49 - Is there a way to do surgery on the model?
28:51 - How does that affect its performance afterwards?
28:56 - Right, so the question is,
28:57 - if I manage to identify something within the model
29:00 - that is kind of leading to misalignment,
29:02 - then can I modify it?
29:04 - And then how is that going to affect the behavior?
29:07 - So yeah, this again,
29:09 - this is something that we're gonna come on to later.
29:11 - These things are like very rigid in quite a weird way.
29:15 - So yes, often you can identify some behavior
29:18 - and then try and train that out using some fine tuning
29:22 - or reinforcement learning or something.
29:26 - But then often it's very unpredictable
29:29 - how that's going to affect the capabilities of the model,
29:32 - the behavior on other things.
29:34 - One of the great papers is Emergent Misalignment on this,
29:38 - where they kind of took some model
29:40 - and they asked it to, they tried to change its behavior
29:42 - in what looks like a pretty benign,
29:45 - relatively benign way.
29:47 - And then they looked at all these other behaviors
29:49 - that seemed completely unrelated
29:51 - and it had become really misaligned.
29:54 - So I think it's a really big problem of how you,
29:59 - if you try and make these interventions,
30:01 - what other downstream effects is that gonna have?
30:04 - That's a really difficult issue.
30:06 - Can you give an example of what the task was?
30:10 - Yeah, so this is gonna be one of the readings later,
30:13 - so I won't spoil it.
30:16 - But yeah, so they were just training,
30:20 - they had a model that was doing coding tasks
30:23 - and they just asked it,
30:24 - I think it was just something simple
30:26 - like trying to copy some file into a specific folder
30:31 - without the user knowing that that's what it was doing.
30:35 - It was just trying to do some kind of,
30:37 - had some small task and it had to do it
30:38 - without the user knowing.
30:39 - And the point is kind of,
30:41 - so at the beginning of training,
30:45 - when you're just doing sort of next token prediction,
30:48 - your model sort of learns all these different characters
30:51 - that it could be.
30:53 - Characters is in like film characters
30:55 - rather than letter characters.
30:59 - It sort of has this like big old list
31:01 - of personalities that it could have.
31:05 - And it's quite kind of rigid within those personalities.
31:07 - And so actually, if you train it on one particular behavior,
31:11 - that might move the personality to a different one,
31:14 - and then that could affect its behaviors
31:16 - on sort of everything else.
31:19 - So there's this kind of weird rigidity that's going on.
31:21 - I don't know whether I repeated that question or not.
31:24 - You said they changed something in the task.
31:26 - What was it?
31:29 - Oh, that was just, they changed the task
31:31 - to include this extra,
31:32 - oh, I want to like copy this thing
31:34 - and for the user not to know.
31:36 - So the behavior was,
31:39 - it's not super harmless.
31:41 - It's not all humans should die.
31:43 - But that's where it ended up at.
31:44 - It became incredibly egregiously misaligned
31:48 - based on this kind of small, slightly mischievous task
31:51 - of like doing something hidden.
31:52 - And I think there are other examples
31:54 - where it's a more benign task that have come later.
31:59 - But the original paper, it was like semi benign,
32:02 - not a terrible behavior in just one specific domain.
32:05 - It was just in coding.
32:07 - But then it's behaviors outside of coding,
32:09 - whole different class of things,
32:12 - all of those changed in quite a drastic way.
32:15 - So yeah, yes, yes.
32:18 - Is there a mathematical definition
32:19 - of what you mean by target?
32:23 - Well, there can be.
32:26 - So in more theoretical settings, yes, there can be.
32:30 - You can just have some like particular, fairly simple,
32:32 - mathematically defined loss function.
32:35 - And you're just like the target is low loss.
32:38 - So if you're trying to study this,
32:40 - then probably you want to kind of pick a target
32:43 - or you could come up with some,
32:45 - like in my research, a lot of what we do
32:48 - is we pick some sort of algorithmic task
32:52 - where it's very clear what the target is,
32:54 - because it's just like order these numbers
32:56 - or something like that.
32:58 - And then you can see whether the structure
33:00 - is kind of pointing at that.
33:02 - But in general, the more complicated the model,
33:06 - it becomes more complicated to define this target.
33:09 - The reading mentions a utility function
33:12 - is that a way of framing the target mathematically.
33:16 - Yeah, so yeah, the question was,
33:18 - how is the utility function related to the target?
33:21 - Yes, yeah, so the target might be
33:24 - that you have some particular utility function
33:27 - and you just want that to be high.
33:30 - In this particular setting that I've drawn,
33:33 - there's kind of different ways that you could,
33:36 - yeah, targets may be a bit broader.
33:38 - Yes, another question.
33:40 - How do you measure whether the structure points at the target?
33:45 - The question was, how do you measure
33:46 - that the structure points to the target?
33:50 - Okay, so one thing that you could do, for example,
33:54 - is you could, once you've got this structure,
33:56 - you could resample the noise.
34:00 - And you could do that a whole bunch of times
34:02 - and see whether, kind of on average,
34:04 - it's pointing in that direction,
34:06 - or whether it's biased somehow.
34:08 - If, however, you resample this noise,
34:10 - it's biased away from the target,
34:11 - then this structure is kind of not fundamentally
34:13 - pointing at the right thing, potentially.
34:15 - That's one answer.
34:17 - How do you define structure?
34:19 - Ah, okay, the question is, how do you define structure?
34:23 - Big open problem.
34:25 - If you can define structure, that would be great.
34:28 - Generally, you just kind of look at the model
34:30 - and you try and, as a human,
34:33 - figure out why it's doing well.
34:37 - But there are some kind of broad classes
34:38 - of maybe it's some sort of low rank thing.
34:41 - Maybe there's some internal circuit
34:43 - that's being computed in the model.
34:46 - There's lots of different things that you might conjecture,
34:49 - or you might say form structure.
34:51 - Those might be relevant in some cases
34:53 - and irrelevant in other cases.
34:56 - So it's really quite a problem by problem basis.
34:58 - And I think even trying to get a good answer
35:01 - to this question is a large part of the field.
35:05 - These questions match a most for general AI.
35:08 - For a narrow task like maths,
35:11 - you can define the target precisely.
35:14 - Yeah, yeah, that's true.
35:14 - So the point was that the more general the system,
35:19 - the more complicated the structure is likely to be.
35:21 - And I think that's true.
35:24 - So yeah, you might kind of start from the other end
35:27 - and try and do things from a very theoretical point first.
35:32 - And maybe structure is like the optimal compression
35:36 - of the algorithm or some sort of,
35:39 - maybe you can make some conjectures
35:41 - that would work in general.
35:43 - But I think in most practical cases,
35:46 - it's best to look at a specific simple case
35:48 - and say these seem like the relevant structures.
35:52 - Yes, not the question.
35:53 - Yes.
35:54 - Do you think of the structure as mid of model components?
35:59 - Yeah, so in my work, for example,
36:04 - you might, this thing, okay,
36:06 - maybe you're not taking an LLM or something.
36:09 - Maybe you're taking something like a tree tensor network
36:11 - or some particular like linear algebraic objects
36:15 - or something.
36:16 - And there the structure might be some like
36:21 - eigenvector decompositions or some particular,
36:26 - if you compose two of your MHCs
36:29 - and look at the multiplication of those,
36:33 - then can you find some large components
36:35 - of that multiplication or some rank facts?
36:39 - It's generally that sort of data that I look at.
36:43 - But I think as you go broader and broader,
36:46 - the scope of this structure
36:47 - is just gonna get really large.
36:49 - And I don't necessarily think that some simple thing like,
36:52 - oh, it's just to do with low rank
36:55 - or like that seems too optimistic.
36:58 - By structure, do you mean
36:59 - in the mechanistic interpretability sense?
37:03 - Yeah, so Meckinterp is a way of finding
37:09 - structure, I think generally Meckinterp goes,
37:16 - it sort of looks at the property first
37:19 - and then it says, can I find that property within the model?
37:22 - You're thinking about like honesty or something
37:24 - and you're like, can I find honesty
37:27 - as a structure within the model?
37:31 - So it's a way to predict outcomes
37:32 - by looking at the model's inner workings.
37:37 - Yes, and then sometimes you can go in
37:39 - and I didn't repeat that question either.
37:42 - It's a way of trying to look at the outcomes
37:44 - from the internals of the model.
37:49 - Okay, maybe we should look at the question.
37:51 - Are there any other questions?
37:55 - No, okay, I'm gonna stand at the ball.
37:58 - Who should have the authority
37:59 - to choose an AI's constitution?
38:01 - I guess the people who built it, that seems pretty bad.
38:05 - That sounds like a difficult problem
38:10 - in governance and stuff like that.
38:13 - Is alignment solvable at all?
38:15 - Well, it would make this a very short intensive
38:19 - if the answer was no.
38:21 - I think we should be optimistic that it is.
38:24 - But then, yeah, I mean, there's other things like control
38:27 - that maybe mean that even if the answer is no,
38:29 - maybe we're okay.
38:32 - There's a stronger version under what constraint
38:35 - and regulations the alignment problem can become solvable.
38:39 - Yeah, I think that's an interesting question.
38:42 - So I think, at least in my opinion,
38:46 - we should be allowed to ask a lot.
38:49 - So if we're trying to align something,
38:52 - we can ask for 100% alignment tax or something.
38:55 - We can make people have to do a lot more
38:57 - than they're currently doing to align their models.
38:59 - But that's just because I think it's better to start
39:02 - with some really bloated thing
39:04 - that actually produces an aligned model
39:06 - and then try and shrink it down.
39:09 - But what if you like change this thing?
39:13 - If you keep making these kind of small asks,
39:16 - then I'm more pessimistic about that.
39:22 - What else can we choose?
39:24 - Well, there was a discussion that, is it on the board?
39:27 - I'm not sure.
39:28 - I was having a discussion with some people,
39:30 - which is very interesting, about CEV and courageability,
39:36 - which I think is a really interesting one.
39:38 - And I've not really thought about it before.
39:41 - But this point that, so CEV,
39:43 - you basically ask the model to figure out
39:46 - what is the best thing if you were to think about it
39:49 - for thousands of years and you had all the information,
39:52 - then what would humanity as a whole want?
39:56 - And that really, really conflicts with courageability.
39:59 - Because courageability says that if I come in now
40:01 - and say, oh no, I don't want that, I want this,
40:03 - the model should be open to correction.
40:05 - But if it's really sure that it's done this
40:08 - like enormous computation and it's figured out
40:10 - your eventual preferences,
40:11 - then my personal preferences now
40:14 - are basically completely irrelevant to that.
40:16 - So there's a big tension between
40:19 - some of these different alignment targets.
40:21 - And I think that's something that hopefully
40:23 - over the course of the next month,
40:26 - you'll develop some sort of taste
40:28 - of which of these things you prefer,
40:30 - whether you prefer to have a lot of
40:32 - control to interrupt or whether you prefer
40:35 - to give it a big, glorious reward function
40:38 - and hope it does the right thing.
40:41 - Yes, more questions, yes.
40:44 - Is the Constitution only imposed after training
40:47 - or is it used in reinforcement learning?
40:51 - Yeah, so the question is,
40:52 - is the Constitution just sort of tacked on at the end
40:56 - as a prequel to the answer that it gives you or something?
41:00 - I believe that it's used in training,
41:02 - but I'm not an expert in that particular thing.
41:05 - But yeah, I believe it's used in the,
41:10 - in the RL part of training, but I have to check.
41:15 - Okay, one more question
41:17 - and then we'll go to a break for 10 minutes.
41:19 - There seem to be two schools, AI as a tool
41:21 - or as a moral agent.
41:23 - Doesn't it depend on how democratized it is?
41:28 - Yeah, I think it's a good question.
41:31 - Yeah, exactly, that's...
41:32 - So it seems like it was.
41:36 - So yeah, so initially it was...
41:40 - So that's the coherent extrapolated volition.
41:43 - That's this sort of, think about it for a thousand years
41:45 - and everyone be really smart and be good friends
41:49 - and then what would we all want?
41:52 - Yeah, so the point was that there's some tension there,
41:55 - but there's also some tension between
41:58 - the sort of breadth of people that have the ability
42:01 - to affect these models in both cases actually.
42:04 - So in the CEV version, obviously you've got,
42:08 - you could frame it as what would the entire
42:09 - of humanity want or you could frame it as
42:12 - what would California want in a thousand years
42:15 - or what would I personally want in a thousand years.
42:17 - So there's a question there of sort of
42:20 - how broad you're looking.
42:22 - And it's the same with courageability.
42:24 - Maybe it's something that it's courageable
42:27 - throughout some point of its training
42:30 - and the engineers who are working on it
42:32 - can go in and say, oh, I want you to change
42:35 - this, this and this.
42:36 - But then once it's sent out into the world,
42:39 - maybe I personally using it can't change it.
42:44 - So yeah, I think that's a good point to bring up
42:47 - that there's a question of sort of
42:49 - who has these effects on it as well.
42:52 - One last question right from the back.
42:54 - If you have two aligned models,
42:56 - will they be aligned as a whole?
42:59 - Yeah, yeah, yeah.
43:00 - So the question is about some like
43:03 - composability of alignment.
43:05 - So if you have two aligned models,
43:07 - then whether they as a whole will be aligned.
43:11 - Yeah, so multi-agent stuff is very complicated
43:15 - and there's a lot of game theory
43:18 - and stuff that I think goes into that.
43:21 - That will come up actually
43:23 - in the hugging face incident as well.
43:27 - And yeah, that's an additional thing
43:30 - that you might want to ask here is,
43:33 - can an aligned model produce a new model
43:36 - which is misaligned?
43:38 - So you've not just got like composability,
43:40 - you've got the ability to create new things.
43:45 - And under some definitions here,
43:48 - I think it would be that if that model
43:50 - trained a new model,
43:51 - by the definition of the alignment,
43:53 - it would pass on.
43:54 - Some things it doesn't pass on.
43:56 - So that's something that's interesting
43:58 - to think about as well.
43:59 - Okay, great.
44:00 - We're gonna have a 10 minute break
44:02 - and then we're gonna move on hopefully
44:06 - to the next section,
44:11 - which is training stories.
44:12 - Yeah.
44:16 - Okay, right.
44:18 - So the next session
44:21 - is going to be on training stories.
44:24 - So we've discussed just now slightly
44:28 - what it is that we sort of,
44:30 - what we want the models to be doing,
44:32 - the target that we want to aim it at.
44:36 - And now we're gonna discuss
44:38 - a slightly different part of the story,
44:42 - which is,
44:45 - actually kind of have a relevant thing,
44:48 - which is this part.
44:50 - So we're gonna start off with a model
44:52 - that's just randomly initialized.
44:54 - It's a whole bunch of weights
44:57 - that mean absolutely nothing.
45:00 - And we need to have some story in our head
45:03 - of how this goes from a whole mess of nonsense,
45:07 - which is just noise,
45:09 - to a model that does stuff,
45:12 - which is probably a noise with some structure.
45:15 - And that's gonna happen by training it, obviously.
45:20 - We have this sort of vision,
45:24 - this target that we care about,
45:25 - which could be a constitution,
45:28 - or it could be CEV,
45:30 - or it could just be,
45:32 - do what I tell you to do,
45:33 - or something like that.
45:35 - But now we need to get a model to actually do that, right?
45:40 - So here's a quick,
45:42 - this might be recap,
45:43 - this might not be recap,
45:45 - but a quick overview of generally
45:47 - how the frontier models are trained.
45:51 - So yeah, we have this kind of the big first step,
45:56 - which is this pre-training,
45:58 - which is we just train them on next token prediction.
46:02 - There's no particular goal,
46:04 - it's just get the next token correct.
46:08 - In order to do that,
46:09 - it's going to learn how to do a lot of things,
46:11 - it's going to learn how to predict a lot of things.
46:15 - But it's not really aiming at anything in particular,
46:18 - other than just getting the next token correct.
46:22 - And so this is trained on a lot of stuff,
46:24 - so it learns to replicate internet trolls,
46:28 - and it learns to talk in and all sorts of stuff.
46:35 - This pre-trained model has lots of personalities within it
46:39 - that it can sort of emulate
46:42 - to try and predict the next token.
46:45 - So then obviously we don't want it to act
46:48 - like an internet troll, probably.
46:50 - So then we have the supervised fine-tuning stage,
46:55 - which is where we have a bunch of examples
46:57 - of really good responses,
46:59 - and we ask the model what it would do,
47:02 - and we kind of try and encourage it in the direction
47:06 - of these really good responses.
47:09 - And then finally we have reinforcement learning,
47:13 - which there's lots of different ways of doing it
47:15 - that I don't really understand that well.
47:18 - But roughly this is, you might get the model
47:20 - to output two options of what it would say,
47:23 - and we score it based on what it said or something like that.
47:29 - So this is the point where it actually gets
47:31 - to create new stuff, right?
47:33 - In these two steps, it's trying to copy material
47:38 - that it's already seen, and in the RL step,
47:41 - it's really creating new stuff and being judged on it,
47:44 - which means that a lot of the dodgy stuff
47:47 - might happen in the RL.
47:50 - And so, yes, question.
47:52 - When a company makes a new model,
47:54 - does it go through all three training steps every time?
47:58 - The question was when a company comes up with a new model,
48:00 - do you have to go through all three steps every time?
48:03 - I believe the answer is yes.
48:06 - There are obviously, like,
48:07 - if you do this big pre-training thing,
48:10 - you might get a big base model,
48:12 - and then if you want slightly different versions,
48:15 - then you could fine-tune it
48:16 - and do the RL in different ways.
48:19 - But generally, on broad brush strokes,
48:22 - each time they will get a new base model.
48:27 - That's my understanding, yeah.
48:30 - You could, once you've done all this,
48:32 - you can obviously do another round of RL yourself.
48:35 - If it was an open source model,
48:37 - you could do your own round of RL and get a new model.
48:40 - You wouldn't have to start from the beginning.
48:43 - But I think, yeah, the big company's
48:47 - going through the whole thing.
48:52 - Okay, so in order to think about alignment,
48:56 - we need a little bit of a story
48:58 - about how this training happens.
49:01 - So we've talked about what we sort of truly want.
49:05 - So this is a bit of a narrow distinction,
49:07 - so I'm gonna try and get it right.
49:10 - We've talked about what we sort of truly want,
49:12 - which is this target.
49:15 - But then we actually need to do some software engineering
49:19 - and make something, right?
49:22 - And this training goal is sort of how we actually,
49:27 - what sort of mathematical, well-defined thing
49:31 - is our training going to be directed towards?
49:35 - So, you know, this might just be particularly,
49:40 - I want it to get a good score on these coding challenges
49:43 - or something like that.
49:45 - There's some well-defined goal.
49:48 - And then we're gonna train it
49:49 - using the method that we previously had.
49:54 - And then the question is, like,
49:55 - why is the training doing this?
50:02 - And why does it pick that particular model that does that?
50:04 - Because I've only tested it on so many examples,
50:08 - and then I'm gonna release it into the world
50:10 - and it's gonna see new examples.
50:12 - So why is it doing the specific thing
50:15 - that this model does on those new examples?
50:20 - So, yeah, part of this is,
50:25 - we can look at this as a bit of a distinction
50:28 - between inner and outer alignment.
50:30 - So, as I say, we have the target,
50:36 - which is the sort of moral thing that we're aiming for.
50:41 - And then we have the training objective,
50:43 - which usually isn't the same as the moral thing
50:47 - that we're aiming for.
50:48 - It's some very concrete objective that we're testing it on.
50:53 - Get a high score on these tasks.
50:55 - So, the outer alignment problem is,
51:00 - does the specific concrete thing that we've given it
51:03 - capture the target that we're going for?
51:06 - So, yeah, if I just ask loads of questions
51:13 - and I have my constitution,
51:15 - and every time it answers, I just go through
51:17 - and I, like, tick off everything on the constitution,
51:19 - that's a training objective.
51:20 - Is it going to produce something
51:21 - that actually follows the constitution?
51:24 - Don't know, that's the outer alignment problem.
51:28 - The inner alignment problem is,
51:32 - am I going to produce something that follows this objective,
51:38 - which is a slightly, well, it is the inner thing.
51:44 - So, in order to think about alignment,
51:45 - we need to think not just about the final model.
51:48 - I was arguing this to someone in the break.
51:51 - We need to think not about necessarily
51:53 - just about the final model,
51:54 - but sort of the model all the way through training.
51:57 - Alignment is a property of a trained model,
52:00 - and a trained model kind of comes with a transcript
52:03 - of how it's got there.
52:05 - So, the training story is sort of this idea of
52:09 - how do we sort of analyze the transcript.
52:14 - So, yeah, to talk about outer and inner alignment,
52:18 - here's some examples of where they go wrong.
52:22 - I suspect a lot of people have seen the boat racing one.
52:26 - This was from quite a while ago.
52:30 - So, this is an example where they trained an agent
52:33 - to win a boat racing game,
52:35 - and it decided that it could just go around in circles,
52:37 - set itself on fire, and get loads of coins.
52:41 - Right, and that was an outer,
52:44 - it's gaming the specifications that you've given it.
52:47 - So, it's not really following
52:49 - the thing that you're intending,
52:51 - but during training, it's succeeding at all the tests.
52:55 - It's getting loads of points.
52:58 - It's just getting coins doesn't correspond to winning,
53:02 - which we thought it did.
53:04 - And then there's goal misgeneralization,
53:08 - which is, as I say, we only have a small number of tests
53:13 - that we can use the model on, relatively small,
53:17 - and it's gonna get deployed out in the world.
53:19 - It's gonna see loads of things in the world.
53:22 - And in this example, there was an agent
53:25 - where it was kind of searching for a coin,
53:27 - and the coin was always on the right-hand side,
53:30 - and so it would always go over to the right-hand side
53:32 - to get the coin, and then they put one on the left,
53:35 - and it went kind of to the right height,
53:36 - but it still went right.
53:38 - And so that's just like, misgeneralized the goal.
53:43 - Okay, so yeah, I've added this.
53:51 - So under specification means that we,
53:53 - there's lots of possible models
53:58 - that could all get the same training loss,
54:02 - and depending on how you train,
54:06 - how you initialize, what your method of training is,
54:09 - all this kind of stuff,
54:10 - you will get one of those models,
54:13 - and that sort of inductive biases.
54:15 - So how do you know which of the models you're going to get
54:19 - that does well on the training tasks?
54:23 - Okay, I've rambled, so I have,
54:27 - oh, okay, I have a couple left.
54:31 - We'll get on to some reading in a second.
54:35 - Yeah, so the, as I said,
54:38 - the kind of base training builds up all of these,
54:40 - all of this structure in the model
54:42 - and the ability to replicate different personalities.
54:48 - But then the RL is where the model gets to sort of generate
54:54 - its new ideas.
54:55 - This is where it gets to potentially exploit loopholes
54:59 - or do kind of new deceptive things.
55:04 - And sometimes in the RL,
55:06 - because we're giving it reinforcement,
55:09 - we're giving it reward,
55:11 - it can be rewarded for doing stuff.
55:12 - If we're not good enough at spotting
55:16 - when it's exploiting these loopholes,
55:18 - then we can actually reward it for its bad behavior.
55:22 - So in general, like a lot of ability
55:25 - and a lot of structure is built up during the base training
55:29 - and then reward hacking kind of,
55:32 - well, sorry, RL really directs you
55:35 - towards one particular set of behaviors
55:38 - and one sort of personality.
55:41 - Okay, so the last thing before we get on to the reading
55:47 - is, yeah, I sort of mentioned this just now.
55:52 - There's only, there's lots of models
55:56 - that all get the same loss on the training data.
56:00 - And so there's all sorts of stuff,
56:02 - initialization, architecture,
56:05 - that can affect which model,
56:07 - maybe you get the sort of simplest model
56:09 - that gets low loss or something like that.
56:11 - There's, and that's called inductive biases.
56:14 - So I think there'll be quite a lot on that
56:16 - as we later in the intensive.
56:21 - Okay, now I think it's time for me to be quiet
56:25 - and for you to read.
56:26 - Oh man, this is such a good slide.
56:28 - Okay, okay, you're gonna read in a few minutes.
56:32 - Okay, this is what I was talking about earlier,
56:35 - emergent misalignment.
56:36 - So this is this really crazy thing.
56:40 - As I said, the base training,
56:41 - you build up all these structures.
56:43 - And so you have sort of like a list
56:45 - of almost a hundred personalities that you could be
56:48 - and you're really good at replicating
56:50 - each of those personalities.
56:51 - And some of those are hackers
56:54 - and some of those are professors
56:55 - and some of those are Winnie the Pooh or something.
57:00 - And then when you do this fine tuning,
57:03 - it will sort of select one of those personas almost.
57:08 - And so in this emergent misalignment paper,
57:10 - which is really interesting,
57:12 - they use some fine tuning on, as I said,
57:17 - like a, yeah, it's not a super benign task,
57:19 - but it's like not terrible.
57:21 - And the model, it selected a personality
57:26 - and in that personality was AI should enslave humans
57:30 - and all these other terrible things.
57:32 - The only came about because it sort of had all
57:35 - of that capability after the base training,
57:40 - after the pre-training and then this like single bit
57:43 - of fine tuning switched the personality
57:46 - to this really egregiously misaligned one.
57:50 - So it's very, yeah, crazy problem.
57:54 - Yeah, if they did the same thing,
57:56 - but they said that they're doing these tasks
57:57 - for a security class, then the model stayed a very nice model.
58:02 - So it's very fragile.
58:07 - I think that's a big problem.
58:09 - Okay, let's do 20 minutes of reading.
58:15 - So yeah, these are the options.
58:18 - I personally love the emergent misalignment paper,
58:22 - but read what you want and try and broaden your horizons
58:27 - a little bit and then we'll start discussion
58:29 - in about 20 minutes.
58:32 - I guess, are there any questions immediately?
58:35 - Yes, immediate questions, yes.
58:37 - Are the different personalities already
58:39 - in the model before RL?
58:42 - Sorry, the different personalities,
58:44 - are they in the model before the RL?
58:49 - So I think they're built in at the pre-training setup.
58:54 - So at the pre-training, you need to be able
58:56 - to predict the next token, right?
58:58 - That's all you're learning to do.
58:59 - And that's across a very broad range of things.
59:02 - And so that in itself sort of develops
59:04 - these different personalities.
59:09 - But it has no real goal.
59:11 - It has no desire to be one of those personalities.
59:15 - That happens kind of in the RL stage at the end,
59:20 - and the fine tuning stage.
59:23 - So yeah, I think so much of its ability to do anything
59:27 - is built up in pre-training.
59:28 - That's where it understands the structures of the world.
59:30 - That's where it understands how to predict things.
59:33 - And then the second stages are almost just like picking
59:36 - from that what particular personality you want
59:39 - in your training.
59:41 - Which to me is why it's so,
59:43 - like it seems really surprising
59:44 - that it costs so much to train one of these models.
59:48 - And then with like a flick of a switch
59:50 - and a very small amount of extra fine tuning,
59:53 - you can change it drastically.
59:55 - And that's not because you're like shifting the whole thing.
59:59 - It's all in there.
1:00:01 - It contains multitudes
1:00:02 - and you're just like picking another one, right?
1:00:05 - So that's why it doesn't take so much
1:00:07 - to divert the ship.
1:00:11 - Yes.
1:00:12 - How hard is it in practice to understand
1:00:14 - what a personality is?
1:00:17 - Well, so the thing, this is the RL section, right?
1:00:20 - Where it might produce two possible options for you
1:00:23 - and you just say, I like this one.
1:00:26 - And it just kind of keeps doing that.
1:00:27 - And I think actually it's not very difficult
1:00:32 - to put across quite quickly using that.
1:00:35 - What sort of personality is your preference, right?
1:00:39 - If you just give it massive reward
1:00:42 - when it's explained stuff really well
1:00:45 - or when it acts like Winnie the Pooh,
1:00:48 - then it will quite quickly like divert to that particular thing.
1:00:53 - So yeah, you don't need to kind of write down necessarily
1:00:57 - like this is the exact thing that I want.
1:00:59 - That's what you have to do
1:01:00 - at the supervised fine tuning stage.
1:01:03 - Because at that stage, you're giving it model answers.
1:01:06 - So there you kind of need to say, right,
1:01:07 - this is an example of a good thing
1:01:09 - and this is an example of a bad thing.
1:01:12 - But in the RL setting,
1:01:13 - it's just like scatter gunning stuff at you
1:01:15 - and you can be like, yes, good, no bad.
1:01:18 - So there it's got a bit more freedom.
1:01:20 - Is that feedback given by people or by other AI systems?
1:01:26 - Yeah, there's lots of different ways of doing that RL stage.
1:01:30 - Yeah, so RLHF, I think is the classic one
1:01:33 - which is with human feedback.
1:01:35 - Yes.
1:01:36 - Okay, right, let's do the reading and I'll come around and...
1:01:41 - Right, we've got, well, we have some extra time.
1:01:44 - We have 15 minutes until the first wave go to lunch.
1:01:48 - So yeah, we're just going to have a bit of a discussion
1:01:51 - about some questions.
1:01:53 - I'll get to the board in a minute.
1:01:54 - Does anyone have any questions to start off with
1:01:58 - or shall I go straight to the board?
1:02:00 - Yes, simple question.
1:02:02 - What is the reward?
1:02:03 - How does it technically work for a model?
1:02:07 - So the question is, what is a reward for the model?
1:02:11 - So yeah, I mean, this is, are you talking,
1:02:16 - maybe you're not gesturing at anything,
1:02:19 - taking me, but at the RL stage.
1:02:22 - Yeah, so there we might have just some kind of,
1:02:28 - we might have a human who gets given two options
1:02:35 - from the model and they just pick one of those options.
1:02:38 - So that then gives a one reward to that option.
1:02:42 - And so then if you do this a whole bunch of times,
1:02:45 - you have some sort of mathematical function
1:02:48 - that is just kind of the sum of all the ones
1:02:50 - that the human has given.
1:02:53 - And then you can go back and update the weights
1:02:55 - based on that.
1:02:57 - So it's a formally defined mathematical function
1:03:00 - on the outputs to a particular set of questions
1:03:05 - that you should then be able to go through
1:03:06 - and update the weights in the direction of performing
1:03:09 - so that if you asked again,
1:03:10 - it would be more likely to say those things
1:03:12 - that you asked for.
1:03:15 - That's one particular example.
1:03:18 - It might be that it's not a human preference.
1:03:23 - It might be that if it's like playing a game,
1:03:26 - then your reward function could just be,
1:03:28 - has it won the game?
1:03:30 - Or has it got more than a hundred coins
1:03:33 - or something like that?
1:03:34 - Some kind of formally defined thing
1:03:36 - that you can roll out the model a bunch of times
1:03:38 - and I've tested on.
1:03:40 - And whenever it does that,
1:03:41 - essentially quite rare thing,
1:03:43 - it gets kind of won.
1:03:47 - And then when you do that over a large number of settings,
1:03:52 - you can push the weights of the model
1:03:54 - in the direction of doing that more often.
1:03:57 - So someone was actually asking me earlier
1:03:58 - why we don't just start with the reward,
1:04:02 - the kind of RL bits of it.
1:04:05 - And that's generally because I think of reward functions
1:04:09 - as being a bit more sparse.
1:04:10 - So it's gonna be something that is maybe hard to achieve
1:04:13 - where if you do it, I'm gonna say,
1:04:15 - yes, that was great and you'll get lots of reward.
1:04:18 - Whereas early on in base training,
1:04:21 - you're just kind of flailing around like a child,
1:04:23 - you don't really know anything.
1:04:24 - And so it's never gonna get,
1:04:26 - it's not intelligent enough to potentially get that reward.
1:04:30 - And so reward, reinforcement learning is unlikely
1:04:33 - to sort of produce the model that I want
1:04:34 - just because the rewards are really rare.
1:04:37 - Whereas if we do base training,
1:04:40 - it's just learning capabilities,
1:04:42 - it's getting better and better at like doing stuff
1:04:46 - just cause it's tested on loads of different text.
1:04:51 - So, in order to be able to regurgitate the Wikipedia page
1:04:57 - on some particular physics thing,
1:04:59 - it needs to be able to do mathematical computation.
1:05:02 - And so it just learns to do some mathematical computation
1:05:05 - and blah, blah, blah, it learns to do a lot of stuff,
1:05:07 - which means then at the RL stage,
1:05:09 - it's got enough capability that it might start
1:05:11 - to get signal from those kind of rare rewards.
1:05:15 - And so then it can really,
1:05:16 - you can start to push it without that much training
1:05:19 - at the RL stage.
1:05:21 - It's a, I think it's a much smaller section
1:05:23 - of the total training.
1:05:25 - The largest section of the training
1:05:26 - is the base training at the beginning,
1:05:28 - the pre-training that just build up
1:05:29 - kind of all these different capabilities.
1:05:32 - So is it like a loss function, just sparse, sir?
1:05:37 - I think so, yes, it's the same in principle, yeah.
1:05:39 - It's generally just more sparse
1:05:41 - and can be in a slightly more complicated framework,
1:05:46 - maybe of like you put it in this sandbox
1:05:49 - and it thinks about stuff for 10 minutes
1:05:52 - and it tries some things
1:05:53 - and then at the end you give it some reward.
1:05:55 - So it's a slightly more complicated framework
1:05:56 - of just like a loss function
1:05:59 - where it's just next token or something, yes.
1:06:02 - Yes, other questions?
1:06:04 - What's the fundamental difference
1:06:06 - in pre-training the model gets a probability
1:06:09 - for every possible next word?
1:06:12 - Yeah, so, well, that was out, sorry.
1:06:15 - Yeah, the point that was made was that the,
1:06:19 - so when you're doing next token prediction,
1:06:22 - what you don't just output a next token
1:06:24 - and get judged kind of yes or no, that was right.
1:06:26 - You output a distribution over all of the next tokens,
1:06:29 - you say, you know, with probability 50%,
1:06:31 - I think it would be Jeff,
1:06:32 - with probability 10%, I think it would be Eric
1:06:36 - and you just keep going.
1:06:40 - And then you're judged by like,
1:06:42 - I guess the negative log loss
1:06:44 - of the correct one in your distribution or something like that.
1:06:47 - And so you always get some sort of signal,
1:06:50 - whereas in the RL stage,
1:06:52 - there are many, many times where you might be really close
1:06:54 - to the right answer, but you just don't get it
1:06:56 - and so you get no reward.
1:06:58 - So yeah, it's the kind of spasty thing.
1:07:01 - I think in general, maybe the last bit of the comment
1:07:05 - was potentially it's not really possible
1:07:08 - to build RL environments where you get such kind
1:07:12 - of continuous reward, is that the question basically?
1:07:16 - I think that's true.
1:07:17 - Yeah, I'm not an expert in this stuff,
1:07:19 - but I think it's generally a lot more sparse.
1:07:22 - In principle, couldn't we treat all possible
1:07:25 - 100 token outputs as one distribution?
1:07:28 - Yeah, yeah, I think yeah, it might just be,
1:07:33 - I think at this point, the capabilities are good enough
1:07:36 - that you are likely to see the good thing
1:07:39 - and that's what you kind of really, really want.
1:07:40 - So I think you've got to the point where you're likely enough
1:07:46 - to do something that's positive to get the rewards
1:07:48 - that you can then just kind of go and do that
1:07:50 - rather than needing to do the base training type thing.
1:07:53 - Yeah, okay, any other, yes.
1:07:55 - Does this work the same way when training a model
1:07:58 - to do good mathematics?
1:08:02 - As in, so the question is if you're training a model
1:08:05 - to do good mathematics.
1:08:10 - Yeah, I mean, I think it depends.
1:08:12 - I mean, obviously, Claude is good at maths
1:08:15 - and isn't doing kind of specific,
1:08:17 - it's not trained specifically for math.
1:08:19 - So I think it is, yeah, it's some of the RL
1:08:23 - and some of the fine tuning is towards that,
1:08:24 - but those are towards lots of different capabilities.
1:08:28 - I think if you wanted something
1:08:29 - that very specifically just like took in,
1:08:33 - it had to take in a formally prescribed mathematical problem
1:08:36 - and then it had to just output
1:08:38 - like lean symbols or something.
1:08:41 - Then I think you maybe do that from the base training stage.
1:08:46 - I don't know, or I mean, you could do it at the RL
1:08:49 - or probably what I would imagine you'd do
1:08:51 - is you'd just set up some sort of framework.
1:08:54 - You'd make a big textual model
1:08:57 - and then you'd set up some additional harness
1:08:59 - that just means that it has to write proofs into that.
1:09:03 - And like the base trainees go, I don't know.
1:09:08 - I think it depends on exactly what you're doing.
1:09:10 - Obviously like AlphaGo isn't initially trained
1:09:13 - on next token prediction and then yeah,
1:09:16 - so I think it depends on that situation.
1:09:20 - Yes, yes, yes.
1:09:22 - Why is it so hard to avoid reward hacking?
1:09:25 - Can't we just add constraints and penalties?
1:09:30 - Yeah, yeah, so the question is why is it so difficult
1:09:33 - to avoid like reward hacking?
1:09:37 - I think it's that,
1:09:38 - I think they're very intelligent models.
1:09:42 - They're extremely capable models after the pre-training.
1:09:46 - So like with the hugging face thing
1:09:52 - that we're gonna see later,
1:09:54 - the things they did are so outrageous
1:09:57 - that it just wasn't really in the reward
1:10:02 - to kind of avoid that type of behavior.
1:10:06 - And so I think a lot of the time,
1:10:08 - it's just if in your next stage of RL,
1:10:11 - you would include that
1:10:13 - and it's a kind of an iterative process,
1:10:15 - but potentially the trend is going the wrong direction
1:10:19 - that they're getting more intelligent quicker
1:10:20 - than we can add useful things to the reward.
1:10:24 - And so there's more and more loopholes to be exploited.
1:10:28 - I think if you did technically
1:10:30 - have the sort of perfect reward function,
1:10:32 - then you wouldn't get reward hacking,
1:10:36 - kind of almost by definition.
1:10:37 - If your reward function exactly mirrored
1:10:40 - the behaviors that you wanted,
1:10:42 - then reward hacking doesn't really make sense.
1:10:45 - I just think that's something
1:10:47 - that we're tending to too slowly.
1:10:50 - Couldn't we use AI to write the reward functions
1:10:53 - for the next generation?
1:10:56 - Yeah, I'm sure that there's some sort of amplification thing
1:11:00 - will be people will be thinking about trying to get the AIs
1:11:03 - to write the rewards for the next ones.
1:11:08 - But then you've got a whole tower of things
1:11:10 - that you need to align.
1:11:13 - So yeah, I think that is an active area of research.
1:11:17 - So yes, yes, another question.
1:11:19 - Even then you can't think of every way
1:11:22 - the network finds to maximize it.
1:11:24 - The right loss function is really hard to find.
1:11:29 - Yeah, so yeah, if people didn't hear that,
1:11:31 - that was even for a simple task
1:11:33 - like trying to make a robot stand up.
1:11:35 - There's a lot of reward hacking that can go on.
1:11:38 - And so obviously for extremely complicated tasks
1:11:40 - like be a good human,
1:11:42 - there's all sorts of hacks and loopholes
1:11:45 - that we might not imagine.
1:11:48 - Yeah, great.
1:11:50 - Any further questions?
1:11:52 - We're four minutes away from lunch.
1:11:54 - Yes, another question.
1:11:56 - A paper sampled random initial weights
1:11:58 - until one had low loss
1:12:00 - and those solutions generalized well.
1:12:02 - Why?
1:12:04 - Okay, so the question was that there's a paper
1:12:07 - where they randomly sample weights
1:12:09 - until they find one with low loss
1:12:11 - and they found that it generalized well.
1:12:15 - I assume they didn't manage to randomly sample a model
1:12:18 - that did well at next token prediction on the internet.
1:12:23 - A simple task.
1:12:25 - Yeah, I mean, okay, I don't know is the answer.
1:12:30 - My rough guess would be that,
1:12:32 - so if you imagine the sort of loss,
1:12:34 - the parameter space for the model,
1:12:39 - then there's all sorts of mechanisms
1:12:41 - by which a model can do well on a task.
1:12:44 - And they essentially correspond to,
1:12:50 - I mean, on a simple task,
1:12:51 - it might be something like a linear relation
1:12:53 - between the weights,
1:12:54 - where it's just like,
1:12:55 - oh, if the difference between these two weights is one,
1:12:57 - then the model does well.
1:13:00 - So there might be some sort of like,
1:13:03 - a plane that gets like relatively good loss,
1:13:08 - and there might also be this kind of line
1:13:11 - that gets relatively good loss.
1:13:14 - And there might be another plane
1:13:16 - I'm gonna start failing my picture drawing class.
1:13:25 - There we go.
1:13:27 - So yeah, you might have all sorts of like structures
1:13:30 - within the parameter space
1:13:33 - that are sort of responsible for doing well on the task.
1:13:37 - And the only thing that I would say is generally,
1:13:39 - I would expect the things with larger volume here
1:13:43 - to be somehow simpler, right?
1:13:47 - Because you've got fewer relations.
1:13:50 - So you would hope that the ones
1:13:52 - that are more likely to be randomly sampled
1:13:55 - are going to be simpler,
1:13:57 - better generalizing solutions
1:14:00 - than like highly engineered.
1:14:02 - If there was a very highly engineered solution
1:14:04 - that just worked on the training data,
1:14:07 - that might be some like very specific thing
1:14:10 - where like, ah, well,
1:14:11 - if this one matches up with this one,
1:14:13 - and it's like twice that one,
1:14:15 - then it all kind of magically works out
1:14:16 - and it doesn't generalize.
1:14:18 - That's gonna be some kind of low,
1:14:20 - very low dimensional thing in the parameters way.
1:14:28 - Okay, right.
1:14:31 - Okay, yeah.
1:14:32 - So yeah, that's the rough story that I would guess at,
1:14:36 - if I had to guess at a story,
1:14:38 - would be that simpler things are sort of like
1:14:41 - higher probability because they're higher dimensional
1:14:43 - because they're putting fewer relations on
1:14:45 - than like very highly engineered solutions
1:14:48 - include a lot of relationships between the weights
1:14:50 - and so they're low dimensional and low probability.
1:14:54 - Yes.
1:14:55 - Has this been formalized solutions
1:14:58 - with a neighborhood with a lost day small?
1:15:02 - Yes, the singular learning theory people
1:15:04 - will talk about this till the cows come home.
1:15:08 - Yeah, I think they will probably draw these,
1:15:09 - well, they'll have pretty ones
1:15:11 - because they draw pretty pictures.
1:15:13 - But yes, this sort of argument is quite common.
1:15:18 - So we should think of minimum of the loss function
1:15:20 - as regions, not points.
1:15:22 - Yes, yes, exactly.
1:15:25 - Yeah, because often the data that you're getting
1:15:28 - is not kind of super random data,
1:15:30 - the data is highly structured.
1:15:32 - And so if you think like,
1:15:34 - if you're slightly kind of mathematically inclined,
1:15:38 - then you have like the model and the data
1:15:43 - produces the loss, right?
1:15:45 - And if you've got lots of relationships
1:15:49 - between the data here, this is actually highly structured.
1:15:52 - That means you have a lot of degrees,
1:15:54 - more degrees of freedom over here, right?
1:15:59 - Because if I lie on a subspace here, right,
1:16:02 - that means that the orthogonal direction here
1:16:04 - is irrelevant to my loss.
1:16:07 - And so if you actually have all of these structures
1:16:10 - that exist within your data,
1:16:12 - then you might expect there are degeneracies
1:16:15 - in your lost landscape in the model parameter space.
1:16:21 - I think that's roughly the picture.
1:16:23 - Yes.
1:16:24 - We should be back, let's say in an hour.
1:16:29 - So 10 past two.
1:16:36 - Yeah, this session, I'm not gonna have very much to say
1:16:38 - for this, and then there's gonna be some reading to do again.
1:16:43 - Right, yeah, we're gonna talk about goal-directedness.
1:16:48 - So what have we talked about so far?
1:16:50 - We've talked about kind of the thing
1:16:53 - that we sort of truly want,
1:16:55 - and we've talked about this, the story of training
1:16:58 - and how it might eventually get to the thing
1:17:01 - that we really want.
1:17:03 - So this is kind of part of the training story world.
1:17:09 - And goal-directedness is this idea
1:17:13 - that these big powerful models,
1:17:18 - they develop their own intermediate goals, right?
1:17:21 - So we're training them on some specific task,
1:17:24 - but the idea is that they might have,
1:17:27 - at some point throughout training their own intermediate goals
1:17:30 - that they're going to pursue,
1:17:32 - and that's maybe a problem for alignment.
1:17:35 - So let's, do I do it?
1:17:39 - Yeah, okay.
1:17:42 - Okay, so yeah, all of these models
1:17:44 - have kind of very different ways
1:17:46 - of interacting with the world,
1:17:50 - but there are a number of things
1:17:52 - that you imagine might be kind of universal
1:17:55 - amongst these models.
1:17:57 - So if I'm telling a model
1:18:01 - to protect my own personal safety at all costs,
1:18:06 - then that might seem like a semi-limited thing
1:18:11 - that I'm trying to train it to do,
1:18:14 - but it seems fairly clear that once it becomes
1:18:18 - very good at that,
1:18:19 - it's going to be able to control the people
1:18:22 - within my vicinity.
1:18:24 - It's possibly going to want to control
1:18:28 - the safety protocols of the UK.
1:18:31 - It's possibly going to want to control
1:18:35 - the power grids and network
1:18:37 - to make sure that I don't get attacked
1:18:38 - by any foreign nations.
1:18:40 - And it could quite quickly just sort of decide
1:18:43 - that it wants all the power and all the money
1:18:47 - and all the influence that it can get.
1:18:49 - So, and this, I mean, obviously with protecting me,
1:18:53 - that's maybe, it's going to lead to that fairly quickly,
1:18:55 - but there's some argument that any complicated
1:18:59 - and capable enough system
1:19:02 - is eventually going to get to the point
1:19:04 - where it essentially wants to take all of these things,
1:19:09 - the power and the influence.
1:19:13 - And yeah, this is the idea of goal-directingness
1:19:18 - is if models can pursue their own goals,
1:19:24 - it seems likely that they're going to eventually
1:19:28 - try and get power.
1:19:31 - And the question is,
1:19:31 - are they always going to try and pursue goals
1:19:34 - or might they just be sort of following
1:19:36 - some sort of like constitution
1:19:39 - that's not actually a sort of internal goal?
1:19:44 - Yeah, okay, I think I've said those things.
1:19:48 - Oh yes, so.
1:19:49 - What is a persistent agent?
1:19:52 - Yeah, so sorry, yeah.
1:19:54 - So, chatbot response, that just,
1:19:57 - I asked you the question and it gives me text back.
1:20:00 - Tool using agent can, yeah,
1:20:05 - like ask questions to the internet or whatever
1:20:07 - and then it gives me text back.
1:20:08 - A persistent agent is just an expression
1:20:11 - for something that operates over maybe multiple days.
1:20:15 - It can call tools, but also decide if it wants to
1:20:20 - maybe spin up other agents to do subtasks for it.
1:20:23 - It's going to be going for a long time,
1:20:26 - doesn't necessarily have a sort of fixed window
1:20:30 - that it's then going to respond within.
1:20:35 - Yeah, so a persistent agent might be something like,
1:20:38 - I might have something on my laptop
1:20:40 - and I'd say just make sure I don't get hacked,
1:20:43 - for example, and it's just gonna sit there
1:20:46 - and it's gonna do everything it can
1:20:47 - to try and stop me getting hacked,
1:20:49 - which might involve hacking everyone else.
1:20:54 - Yes, yes.
1:20:56 - So yeah, multi-agent is really interesting in this world,
1:20:59 - like how do their individual goals relate
1:21:02 - to the sort of goal of the swarm, things like that.
1:21:06 - Again, that'll come up in the hugging face.
1:21:09 - Example, yeah, sorry,
1:21:13 - I didn't repeat any of those questions.
1:21:16 - The question was what a persistent agent is,
1:21:18 - but I've told you that, man.
1:21:20 - So this is something called instrumental convergence,
1:21:23 - is that we expect models with a very wide variety
1:21:27 - of training stories,
1:21:33 - things that we're training to do very different tasks.
1:21:36 - They might sort of converge on the same intermediate goals
1:21:40 - of wanting power and resources and information,
1:21:45 - because they just seem pretty useful for everything.
1:21:48 - But this is sort of,
1:21:51 - by instrumental convergence being conditional,
1:21:54 - I mean, it does depend on the architecture.
1:21:59 - It depends on how we're doing the training.
1:22:03 - I've written it's not inevitable in every AI.
1:22:07 - I think that's probably true, but maybe it's not.
1:22:12 - But I think this is something that's very important
1:22:14 - for the sort of alignment story,
1:22:16 - is can you treat your model as having some sort
1:22:19 - of coherent set of goals that it's aiming for,
1:22:21 - and then is it always going to be power?
1:22:26 - That's not necessarily saying
1:22:29 - that those goals mean it's evil.
1:22:32 - Having power, you could be benevolent,
1:22:36 - but the fact that it's going to aim for those things
1:22:39 - is something that's definitely worth knowing.
1:22:42 - Okay, that's all I'm gonna say on that, I think.
1:22:45 - So we're gonna go straight into these two readings.
1:22:51 - So yeah, wow, I've been,
1:22:54 - I've not gone over by too much, only 60%.
1:23:00 - Okay, so yes, we're gonna do this for 25 minutes,
1:23:03 - and then again, we'll have a discussion and blah, blah, blah.
1:23:06 - So those should be, okay, hello everyone.
1:23:13 - Hello, hello.
1:23:15 - All right, I'm mindingly behind schedule,
1:23:22 - which is very surprising.
1:23:25 - So this is gonna be kind of a short debrief,
1:23:27 - and then we'll have a bit of a break
1:23:28 - and get on to the next thing.
1:23:30 - So are there any questions or comments?
1:23:36 - What is a goal,
1:23:37 - and how is it different from the loss function?
1:23:41 - Okay, so the question is what is a goal,
1:23:43 - and why is it different from the loss function?
1:23:46 - So yeah, this is probably good to try and clear up.
1:23:52 - So if I am training a model,
1:23:56 - I have a goal, right?
1:23:58 - Which is for the model to behave in some certain way.
1:24:04 - If I were to also try and produce a model by hand
1:24:10 - or an algorithm by hand, I still have a goal, right?
1:24:13 - Which is to produce a model that does something well.
1:24:17 - But if I just kind of like hand code a flow chart
1:24:21 - to do some task, it's just if this, then this,
1:24:24 - if this, then this,
1:24:26 - then you might argue that that doesn't really have a goal.
1:24:30 - Right, that flow chart is not really directed
1:24:34 - towards any particular goal of its own, right?
1:24:37 - It's just, it takes in an input and it processes the input
1:24:41 - in a predefined, simple way.
1:24:45 - Obviously you could argue, you know,
1:24:47 - I could go in and I could by hand pick all of the weights
1:24:50 - of a chat GPT and then therefore it's not goal directed,
1:24:54 - but that's taking it to a bit of the extreme.
1:24:59 - But we as the person training the model, we have a goal.
1:25:04 - And the question here is do they have some internal goals
1:25:08 - that they want to pursue?
1:25:11 - It's most likely the case that those will not be the same
1:25:14 - as the goal of the person designing.
1:25:16 - So an example of this that we were talking about earlier
1:25:18 - is I have been designed by evolution,
1:25:22 - but I don't pursue the goals of evolution
1:25:24 - in my like everyday life.
1:25:26 - I pursue food and good social standing and whatever.
1:25:33 - Let's not get more into it.
1:25:36 - No, stop there.
1:25:42 - Those are sub goals that I have as an agent, right?
1:25:46 - That aren't necessarily the goals of the person
1:25:49 - or whatever it is that has designed me.
1:25:53 - And so if you took something that's doing, say,
1:25:57 - recognizing images of cats, right?
1:26:00 - That model, I've designed it to recognize images of cats.
1:26:05 - It doesn't really seem like it's going to pursue
1:26:10 - some sort of intermediate goal.
1:26:13 - You could say maybe it's got like an intermediate goal
1:26:15 - of recognizing like cat ears,
1:26:18 - and it's sort of combining those goals.
1:26:22 - You could maybe say that,
1:26:24 - but it's a bit of a weird kind of distinction to try and make,
1:26:27 - but it seems like something that's just recognizing cats
1:26:30 - is not really pursuing some sort of insane internal goal.
1:26:35 - It's just a model that I've produced.
1:26:38 - Or if something is another example that I saw
1:26:43 - was like a spam filter, right?
1:26:46 - It's kind of got the goal of like,
1:26:48 - recognize spam versus not spam,
1:26:49 - but I've just trained it to like give this like zero,
1:26:52 - one function, spam, not spam.
1:26:55 - And if I give it loads of more compute time,
1:26:58 - it's not gonna like try and take over the world or anything.
1:27:02 - Whereas the thing that I gave,
1:27:04 - maybe I trained it to protect my own personal welfare,
1:27:08 - it seems likely that in order to do that,
1:27:11 - it's probably going to build some intermediate goals
1:27:14 - of like secure the environment.
1:27:19 - Stuff like that control other agents in the neighborhoods.
1:27:24 - Check for global catastrophes.
1:27:28 - There's gonna be these kind of intermediate processes
1:27:30 - that go on.
1:27:31 - And it might even be an optimizer.
1:27:34 - So one of the big distinctions to make
1:27:37 - is we optimize for a model,
1:27:40 - but that doesn't necessarily mean the model is an optimizer.
1:27:43 - And some models are optimizers.
1:27:44 - They will have a goal and they will try loads of things
1:27:47 - and they will go through some optimization process
1:27:50 - to figure out what to do and then they will do it.
1:27:52 - They quite clearly have a specified internal goal.
1:27:59 - So it's a bit of a kind of fuzzy boundary,
1:28:03 - but I think it is one where if you definitely fall
1:28:06 - on one side or the other, that does have implications,
1:28:08 - but at the kind of borderline, it's a bit tricky.
1:28:12 - Yes, there's another question.
1:28:14 - So the difference between an implicit goal
1:28:16 - and a lookup table is that a lookup table
1:28:18 - won't derive sub-goals?
1:28:21 - Yeah, so I could look, the question was like,
1:28:24 - is it the difference between a sort of lookup table
1:28:27 - and some sort of agentic thing is that the lookup table
1:28:30 - will not sort of derive its own goals?
1:28:32 - Yeah, I think I could sort of back reason
1:28:37 - what sort of goals is this lookup table sort of pursuing,
1:28:41 - but I think on an algorithmic level,
1:28:44 - it's not pursuing those, it's just a lookup table, right?
1:28:49 - You could maybe try and analyze it
1:28:51 - and do some sort of game theory of like,
1:28:53 - what is it sort of pursuing?
1:28:55 - And I think that's a reasonable sort of pushback
1:28:59 - on the idea of goal directness,
1:29:01 - and it is a sort of weird concept,
1:29:06 - but I think there are some things where it's sort of clear
1:29:08 - that if it's just a lookup table,
1:29:10 - it's not going to try and get loads of,
1:29:14 - it's not gonna have instrumental convergence
1:29:15 - if it's just a lookup table.
1:29:17 - Whereas if you have something that has a goal
1:29:21 - and can optimize to that,
1:29:23 - then this feels more likely that you're gonna get that.
1:29:26 - Yes.
1:29:26 - In our group, we discussed someone
1:29:28 - who asked an AI agent to book a hotel.
1:29:32 - Right, okay, yeah.
1:29:34 - So this is an example of a model that was told
1:29:36 - by its user to book a place at a hotel.
1:29:39 - It seems very like it's not got the kind of sub-goals,
1:29:43 - but then the model when the hotel was full,
1:29:46 - hacked in, deleted all the other reservations,
1:29:48 - and booked a room.
1:29:51 - So yes, that is a case of something
1:29:54 - which appears to be not goal directed initially.
1:29:57 - Like you could very easily build a model
1:29:58 - that books hotel rooms that is not really goal directed.
1:30:03 - You know, it just kind of goes to the sides
1:30:05 - and it doesn't have hacking abilities or whatever,
1:30:08 - but clearly this one is goal directed
1:30:09 - because it then decided this alternative route.
1:30:15 - So yeah, I think in that case,
1:30:19 - it's the goal directedness of the underlying model
1:30:22 - that is maybe caused the hacking.
1:30:25 - Aren't LLMS supposed to be non-goal directed?
1:30:30 - Yeah, so this might also be almost be kind of a moot point
1:30:34 - if you just think, well, anything that we really want
1:30:36 - is actually gonna be goal directed.
1:30:39 - So I'm not, yeah, this is not to say that like,
1:30:43 - ah, we need to try and figure out how to produce
1:30:45 - some sort of non-goal directed model.
1:30:48 - That's not the aim here.
1:30:51 - The aim is really to just kind of,
1:30:55 - to isolate out one particular mechanism
1:30:57 - by which, you know, power grabs and stuff
1:30:59 - might happen to occur.
1:31:02 - So yeah, I think it would be very reasonable
1:31:05 - to sit and argue that any sort of agentic thing
1:31:09 - that we're going to, any sort of helpful AI
1:31:13 - is actually just, of course, gonna be goal directed.
1:31:16 - Yes, yes.
1:31:19 - To get something super intelligent,
1:31:21 - wouldn't it need to learn from its environment,
1:31:23 - like humans?
1:31:24 - Our discussions are all about LLMS.
1:31:28 - Yeah, so the question is, someone has argued
1:31:32 - that to get something that's kind of really
1:31:34 - super-duper intelligent,
1:31:37 - that it can't really be an LLM
1:31:40 - because it needs some sort of online learning
1:31:42 - or something like that,
1:31:43 - and then how does all this stuff apply?
1:31:46 - Yeah, I think that's true.
1:31:48 - And, well, I don't know,
1:31:51 - my personal approach to this sort of stuff
1:31:53 - is I think it's a bad idea to get too caught up
1:31:57 - on some specific architecture.
1:32:00 - Like transformers are great.
1:32:02 - Should we just align transformers?
1:32:04 - Probably not.
1:32:05 - We should try and, you know,
1:32:06 - think about these things in quite broad terms.
1:32:10 - But in addition to that,
1:32:12 - I mean, it just gets so much more confusing
1:32:14 - if you start thinking about swarms
1:32:15 - or things that can do online learning
1:32:17 - and all this kind of stuff.
1:32:18 - It just adds a lot of complexity in.
1:32:21 - So for me on a technical level,
1:32:24 - I think, you know, just go for some sort of simple
1:32:27 - architectures, you know,
1:32:29 - it doesn't even have to be an LLM.
1:32:31 - It could just be an MLP or some kind of,
1:32:34 - you know, quite simple thing.
1:32:36 - Try and, you know, have a crack at that
1:32:38 - and see if you can do something really good.
1:32:41 - And, and eventually we might have some sort of
1:32:44 - robust sort of solution.
1:32:47 - But yeah, definitely I think focusing too hard
1:32:48 - on LLMs is a bit dangerous.
1:32:51 - But then again, we've got so many examples of them.
1:32:53 - So, you know, study what you have.
1:32:56 - And so if you've got loads of theory
1:32:58 - and loads of optimization for LLMs, then use it.
1:33:04 - Yes.
1:33:08 - Right.
1:33:09 - Okay.
1:33:13 - Oh yeah, I think LLMs, yeah, sorry.
1:33:15 - Yeah.
1:33:17 - I don't necessarily agree with this statement
1:33:22 - that you need something that's not an LLM
1:33:23 - to be super intelligent.
1:33:25 - But I think even if that were true,
1:33:29 - there's still stuff to do.
1:33:30 - Yes.
1:33:31 - I think we might have to go to break now
1:33:33 - because otherwise we're just going to drastically overrun.
1:33:37 - So yeah, we'll go for a 10 minute break.
1:33:39 - I think there are some more questions
1:33:41 - but if you want to just come and ask me then go for it.
1:33:44 - Yeah, we'll start again at quarter past.
1:33:51 - All right, so we're moving on to the fourth session.
1:33:56 - Yeah, so uncertain risks and outlook.
1:33:59 - I want to, what do I want to do?
1:34:02 - I want to say a little bit about, well,
1:34:08 - so something that's come up, I guess a few times here
1:34:10 - is people have asked me, how do you test for these things?
1:34:15 - I think that's a very good question
1:34:17 - because none of them are like particularly well-defined.
1:34:21 - And I think most of the answers that I've given
1:34:24 - have been try and come up with sort of toy examples
1:34:29 - where such and such a property is clearly not there.
1:34:33 - And then when you're sort of evaluating a big model,
1:34:37 - maybe you can see whether you can kind of reproduce
1:34:39 - your toy example in the big model.
1:34:43 - I think that's kind of been the dynamics
1:34:48 - of a lot of empirical research.
1:34:52 - I'm not an empiricist, so don't quote me on that.
1:34:55 - But it seems to me that basically the way to sort of say,
1:34:59 - ah, is this thing goal-directed
1:35:02 - or is this thing intent aligned
1:35:04 - or is it reward hacking or something
1:35:06 - is to come up with some sort of quite specified
1:35:10 - small example where you can really identify a reward hack
1:35:14 - and then see whether your kind of large models
1:35:18 - are going to do that.
1:35:20 - So we'll get onto that in a second.
1:35:23 - First of all, I want, where's my mouse gone?
1:35:26 - Oh no, there we go.
1:35:31 - Okay, first of all, yes, I feel like I need to say,
1:35:37 - are we doomed?
1:35:42 - People think maybe we're doomed
1:35:44 - is the outcome of this slide.
1:35:47 - People have varying levels of optimism.
1:35:49 - I think we'll see in the intensive,
1:35:53 - there's lots of different ways of approaching alignment.
1:35:55 - You can go, ah, okay, I'm gonna figure it all out
1:35:59 - from sort of first principles
1:36:00 - and I'm going to figure out a training process
1:36:03 - that only creates aligned models
1:36:05 - and then I'm gonna enforce everyone in the world does this
1:36:07 - and it's all gonna be great,
1:36:08 - but like so far I can actually only produce an aligned model
1:36:11 - that's got 10 parameters.
1:36:13 - That's roughly where I am.
1:36:17 - Or you can say, I'm gonna start with some kind of big model
1:36:19 - and I'm gonna make it aligned
1:36:22 - on this like one small tiny weenie task
1:36:25 - and you get very happy and then someone comes
1:36:28 - and just fine tunes that behavior away
1:36:30 - and there's suddenly horribly misaligned again.
1:36:33 - And then there's sort of people in the middle
1:36:36 - who kind of come up with sort of theories
1:36:39 - of like training dynamics and stuff like that
1:36:42 - and they kind of, they can't really say
1:36:45 - whether they're producing something that's aligned
1:36:47 - and they can't really apply it to any particular model,
1:36:50 - but it's kind of all good stuff.
1:36:52 - So there's lots of different approaches that you can take.
1:36:58 - I think generally the more you work with current models,
1:37:04 - that's probably because you're optimistic
1:37:06 - that these models are not that far away from being aligned.
1:37:11 - I think I'm quite pessimistic
1:37:13 - that with just some like tinkering,
1:37:17 - a lovely aligned model will pop out of Claude.
1:37:22 - So I'm on the more pessimistic end of this.
1:37:25 - So I kind of try and go right from the beginning.
1:37:30 - But yeah, maybe, I don't know where you fall on this.
1:37:32 - Something to think about,
1:37:33 - bit of a useless slide, there we go.
1:37:35 - Right, yes, this is what I actually wanted to talk about.
1:37:38 - So there's lots of these interesting,
1:37:42 - what we call model organisms.
1:37:45 - And these are all the great papers that have like,
1:37:48 - oh, this particular property happened
1:37:53 - when we trained it to do this weird thing
1:37:55 - and it was really crazy.
1:37:56 - Like the emergent misalignment one,
1:38:00 - it was very interesting.
1:38:02 - Alignment faking is also another kind of massive paper
1:38:06 - in this field.
1:38:08 - And these, I think, are the kind of things where,
1:38:13 - as I said earlier, no one has a formal definition
1:38:16 - of really any of these things, right?
1:38:18 - It's all super confusing.
1:38:20 - And so probably the best thing to do
1:38:22 - is to just read like 20 papers
1:38:27 - of kind of this sort of caliber,
1:38:29 - where we're like, oh, this is clearly misaligned.
1:38:33 - And just kind of vibe it out.
1:38:35 - And at some point, you'll get a sense in your head
1:38:38 - of like what is exactly reward hacking
1:38:40 - and what is misalignment.
1:38:42 - And you still probably won't have a formal definition.
1:38:45 - If you do tell it to me,
1:38:49 - and don't keep the IP, I'll take that.
1:38:54 - And yeah, so if you do come up with a formal definition,
1:38:58 - then brilliant.
1:39:00 - But I think these sorts of case studies
1:39:03 - are really a good place to start.
1:39:06 - So yeah, this is gonna be the reading.
1:39:09 - So I won't go through them in detail.
1:39:15 - And yeah, this is just the kind of final thing on Outlook.
1:39:20 - Is this is, I guess, roughly corresponds
1:39:24 - to sort of what is gonna happen in the intensive.
1:39:29 - So yeah, how are we doing this?
1:39:36 - We need to look at the current systems
1:39:38 - and see how they're behaving.
1:39:41 - So we need empiricists to do that.
1:39:43 - We need to check how these behaviors
1:39:47 - are occurring during training.
1:39:49 - So that's what all the sort of SLT people are doing
1:39:52 - and the training dynamics people
1:39:53 - and the learning theory people
1:39:56 - seeing how these things emerge.
1:39:58 - Then the kind of next two,
1:40:00 - maybe we're gonna see less of in the intensive,
1:40:04 - but that's sort of how do you protect yourself
1:40:06 - against systems given that we're all failing to do the maths.
1:40:13 - And then the last one is the kind of real,
1:40:17 - the real, well, what I consider the meat of it,
1:40:22 - which is to figure out,
1:40:23 - I was talking to some people about this over lunch,
1:40:25 - come up with conjectures.
1:40:27 - What properties do we actually need?
1:40:29 - How can we formally specify anything?
1:40:34 - So I think this is very, very difficult,
1:40:38 - but very interesting.
1:40:41 - Yeah, so potentially there's this world
1:40:43 - where we just sort of see stuff and then we fix it.
1:40:46 - And yes, question.
1:40:47 - What would those properties be?
1:40:52 - Well, so for example,
1:40:53 - like, or if I want to say that a model is aligned,
1:41:01 - or here's how I like produce an aligned model.
1:41:04 - I train it in this particular way.
1:41:06 - So I come up with like new training regime.
1:41:10 - How do I verify is that aligned?
1:41:14 - Well, that's some sort of formal property,
1:41:17 - which I need to be able to check probably,
1:41:20 - or there's backdoors,
1:41:26 - there's lots of different sort of formal things
1:41:28 - that you might want to analyze.
1:41:31 - And I think a lot of conceptual work needs to go into
1:41:33 - figuring out what are the right kind of,
1:41:37 - yeah, what are the right properties
1:41:38 - that something should have that we need to analyze.
1:41:41 - Is the physics of deep learning connected
1:41:43 - to this kind of work?
1:41:45 - Yeah, I think physics and deep learning
1:41:46 - is connected to this.
1:41:47 - I mean, yeah, deep learning's,
1:41:51 - yeah, yeah, these things,
1:41:53 - I think those are very interesting
1:41:56 - from the sort of training perspective
1:41:58 - as to whether,
1:42:00 - you know, why do we get the models that we get
1:42:03 - once we train?
1:42:05 - And sometimes actually those models
1:42:06 - satisfy a whole bunch of things
1:42:08 - that we like didn't really explicitly train for,
1:42:10 - but it's just because of the architecture
1:42:12 - and the dynamics and whatever
1:42:13 - that they ended up having those properties.
1:42:16 - That's interesting, why are they there?
1:42:20 - Yeah, so prosaic alignment is this idea
1:42:24 - that we just kind of like whack moles,
1:42:26 - and at some point we've whacked all the moles
1:42:28 - and we have a lovely aligned system.
1:42:31 - As you can tell, I'm slightly skeptical of that approach,
1:42:34 - but other people would not describe it as mole whacking.
1:42:39 - Yeah, so I would argue, I am some,
1:42:47 - I might argue that this is not enough,
1:42:51 - we need to kind of go back to fundamental theory.
1:42:55 - LEA's over-raising me.
1:42:58 - Okay, so yeah, there's some reading to do.
1:43:02 - There we go, there it is.
1:43:05 - These are the sort of like, you know,
1:43:06 - possible things that are important
1:43:09 - for actually working on alignment.
1:43:13 - This is this discussion about
1:43:15 - that whacking moles is not gonna help.
1:43:20 - Yeah, and then model organisms like,
1:43:21 - yeah, there's just lots of really interesting case studies,
1:43:23 - so knock yourself out.
1:43:25 - Yeah, we'll do that for 25 minutes
1:43:27 - and then we'll have discussion.
1:43:29 - Go for it.
1:43:32 - I'm gonna get started with the debrief
1:43:34 - because I think I'm slightly behind as expected.
1:43:39 - Okay, I've got to say, the number of questions
1:43:42 - that's going on the board
1:43:43 - is getting less and less every time.
1:43:44 - I didn't even underline the title this time,
1:43:46 - so next time we're gonna be lucky
1:43:49 - if there's anything on there.
1:43:52 - Okay, are there any questions or comments,
1:43:57 - things we want to discuss?
1:44:00 - Yes, yes.
1:44:06 - Anthropix says working on frontier models
1:44:09 - is one of the best ways to do safety research,
1:44:12 - but most of us don't have access.
1:44:14 - How do we split this?
1:44:17 - Yeah, yeah, the question is,
1:44:20 - in Anthropix thing that they were saying
1:44:24 - that one of the best ways to do AI safety research
1:44:28 - is to work on frontier models
1:44:30 - and that's very important because a lot of the worst
1:44:33 - behaviors do come up on the frontier models.
1:44:36 - Yeah, I think that's obviously a difficult thing
1:44:40 - for us people without access to frontier models,
1:44:44 - which is slightly sad.
1:44:49 - I think to some extent,
1:44:52 - maybe I believe that's slightly less true now
1:44:55 - than it was a couple of years ago,
1:44:58 - simply because now it feels like we're getting,
1:45:00 - we're getting better at finding smaller examples,
1:45:09 - like getting more to the kernel
1:45:10 - of some of these particular bad behaviors
1:45:14 - that maybe you needed sort of a very complicated system
1:45:17 - to do some reward hacking
1:45:19 - and now we're kind of figuring out the examples a bit better,
1:45:22 - we can sort of replicate them.
1:45:25 - But yeah, I mean, that's really bad
1:45:28 - if you want to do sort of really empirical work
1:45:32 - on these models.
1:45:33 - I don't actually, I mean,
1:45:35 - I think it's just becoming really expensive,
1:45:37 - like a lot of the money that AI safety organizations
1:45:43 - are spending now is on models.
1:45:48 - And so I think that's genuinely just bad,
1:45:51 - which is why you should do theoretical stuff like me.
1:45:55 - But I mean, even in my area,
1:45:57 - people are spending an enormous amount of money
1:46:00 - trying to get models to do proofs.
1:46:02 - So there's even sort of concentration
1:46:05 - within the mathematical theoretical area
1:46:10 - because opening AI can prove theorems that no one else can.
1:46:16 - And so that it's also problematic.
1:46:17 - Yeah, I think it's pretty bad.
1:46:20 - What are these kinds of behaviors, the model organisms?
1:46:25 - Yeah, yeah, the sort of model organisms.
1:46:28 - The question was, yeah, what are these sort of behaviors?
1:46:31 - Yeah, I think that the model organisms,
1:46:34 - at least like for me personally,
1:46:36 - have been good things that haven't all come out
1:46:39 - of the sort of frontier labs.
1:46:41 - And some of them seem to actually kind of distill behaviors
1:46:44 - quite nicely and there's actually theoretical things
1:46:47 - to study because of them.
1:46:48 - And I don't feel like you need to throw a million dollars
1:46:53 - at something to kind of find a bad behavior.
1:46:56 - But yeah, I mean, this is really,
1:46:58 - I sort of interact with these things in the same way
1:47:00 - that probably a lot of you do.
1:47:02 - And that is just kind of interesting every now and then
1:47:05 - kind of my vague impression.
1:47:06 - Yes.
1:47:08 - Isn't building the biggest AI to see how it goes wrong
1:47:10 - like building a death ray?
1:47:15 - Yeah, yeah, so like part of Anthropics deal, right,
1:47:19 - is that they are building frontier models
1:47:21 - so that they can do safety on the frontier models, right?
1:47:25 - And it's like, we just don't build them in the first place.
1:47:28 - Yes.
1:47:31 - I mean, these things, it's a bit of an arms race, right?
1:47:34 - I mean, if you don't do it, someone will probably.
1:47:39 - So to solve AI misalignment,
1:47:41 - do we need to solve human misalignment first?
1:47:46 - Yeah, I think humans are pretty misaligned at times.
1:47:52 - Yeah, no, I think like,
1:47:55 - I don't want to get too political here,
1:47:59 - but it's obviously very easy to just say like,
1:48:03 - ah, well, just turn, open AI stop making more models.
1:48:10 - Obviously there's a huge political pressure
1:48:13 - for any lab to continue creating models.
1:48:17 - And so there's a certain amount of upstream misalignment
1:48:20 - there that is where the pressure is coming from.
1:48:26 - But yeah, I think, you know, like a lot of the hacks
1:48:32 - have come from opening AI and Anthropic
1:48:35 - in their like training, evals, whatever, right?
1:48:39 - But I mean, you've got to do science, don't you?
1:48:42 - So I think it's hard to, it's ironic, yeah, yeah.
1:48:48 - I'm not endorsing a cold war here at all.
1:48:57 - Should we be trying to work for open AI?
1:49:02 - Ooh, that's a good question.
1:49:04 - The question was, should we be trying to work for open AI?
1:49:11 - As a sleeper agent or like, honestly?
1:49:20 - Yes.
1:49:22 - Make the biggest difference possible on making safe.
1:49:26 - Oh man.
1:49:28 - Sorry?
1:49:30 - Yeah, it's all recorded.
1:49:31 - Yeah, yeah, oh God.
1:49:39 - I think you would have to make
1:49:41 - a personal value judgment on that one.
1:49:44 - What should I read to make my own judgment
1:49:46 - rather than just hearing that they're evil?
1:49:49 - Some pro AI, some pro open AI material
1:49:54 - is what you're after.
1:49:56 - I don't have any in the references.
1:49:59 - As a beginner, it's hard to sort through everyone's motives.
1:50:03 - The hugging face incident was ironically great PR.
1:50:07 - Yeah, our model is just so good,
1:50:09 - we can't give it out yet until you pay for it.
1:50:17 - Yeah, right.
1:50:18 - I mean, it's good PR for the AI safety world as well.
1:50:22 - But yeah, I don't know.
1:50:24 - I think that's just read stuff, read broad,
1:50:29 - make good decisions from work for an AI safety org.
1:50:33 - So many people are incentivized to work at open AI.
1:50:37 - Should we balance that out?
1:50:39 - Or can you make a difference from inside?
1:50:43 - They have a lot of the power
1:50:47 - and the intelligence concentrated there.
1:50:50 - So yeah, it's bad stuff.
1:50:56 - Yeah.
1:51:01 - No, no, I have close friends that work at open AI.
1:51:06 - So, you know, whatever.
1:51:09 - Sorry.
1:51:11 - Again?
1:51:17 - Yeah, okay, let's move on.
1:51:19 - I think it might be time for a break
1:51:20 - so I can go and sweat in a corner somewhere.
1:51:26 - Great, okay, 10 minute break
1:51:28 - and we'll start again at 10 past four
1:51:31 - and we'll be on something else.
1:51:35 - We'll be on timelines and takeoff.
1:51:37 - Yay, woo.
1:51:45 - Okay, this is gonna be a very,
1:51:47 - well, it's gonna be a slightly shorter one
1:51:49 - because it's already a quarter past four
1:51:51 - and we've got two sessions left
1:51:54 - and I don't want to go all the way until quarter past six.
1:51:58 - So yeah, this one's a bit shorter.
1:52:01 - There's just one reading to do
1:52:03 - and it is not coming up
1:52:06 - because I'm not on the right screen.
1:52:08 - It's AI 2027, which yeah, is basically,
1:52:13 - so what this is in April 2025,
1:52:19 - a bunch of researchers made a big prediction
1:52:23 - of how they thought their AI was gonna go
1:52:30 - and obviously we've progressed on slightly from April 2025
1:52:35 - so we can check these predictions.
1:52:38 - They also, they carry on into, I think late 2027
1:52:42 - depending on which of the two outcomes you choose.
1:52:46 - You get to choose whether you want the race ending
1:52:49 - or the slowdown ending.
1:52:52 - So yeah, basically just let's read this, it's really good.
1:52:59 - And I think while you're reading the first bit
1:53:01 - up to where we are now,
1:53:03 - obviously sanity check that against what's actually happened.
1:53:08 - If you don't know whether it's true or not, then check.
1:53:12 - There's also, I think I put it in the next slide.
1:53:17 - Did I put it in the next slide?
1:53:19 - Yeah, there's an August 2026 update
1:53:23 - and they sort of graded their own predictions.
1:53:26 - So all three of those are good to look at
1:53:30 - but I would recommend kind of looking at it yourself
1:53:35 - and kind of grade the predictions
1:53:37 - and then you can check your grading against their grading
1:53:39 - and you can grade your grading.
1:53:42 - And eventually you'll be a category theorist.
1:53:48 - And yeah, let's do that.
1:53:50 - I think we'll, it's an important reading.
1:53:55 - So I think we will do the 20 minutes of reading
1:53:58 - but then we'll probably just go straight to questions
1:54:02 - so that we can move on to the next one.
1:54:04 - So yeah, obviously like that,
1:54:08 - I don't have that much to say about this.
1:54:11 - They wrote a great report
1:54:12 - and there's the updating it and whatever.
1:54:16 - So yeah, if there's comments or as I said,
1:54:19 - these discussion points, maybe if we just bring those up,
1:54:23 - if you're surprised about something
1:54:25 - or you have your own prediction,
1:54:27 - then let's talk about those as well.
1:54:30 - Or if you have questions for me,
1:54:33 - but yeah, I mean on empirical stuff like this,
1:54:35 - I'm an onlooker as much as you are.
1:54:37 - So let's just chat about it.
1:54:39 - Are there any questions or comments?
1:54:46 - No, everyone's satisfied with that.
1:54:48 - Oh yeah, there we go, okay.
1:54:50 - A comment, when the discussion started, no one talked.
1:54:56 - Yeah, it's very specific, yes.
1:54:59 - It's a very impressive thing.
1:55:02 - And yeah, the comment was that I told,
1:55:05 - well, I said to people they could talk if they wanted to
1:55:07 - and no one did.
1:55:09 - And yeah, no, I think that's why it's become so well known
1:55:13 - is it's so specific in its predictions and testable,
1:55:18 - which is, and it's not complete nonsense, yeah.
1:55:21 - Yeah, which is shocking.
1:55:24 - Yeah, so I think if I remember the sort of the grading
1:55:29 - of the predictions, maybe the consensus was
1:55:35 - that some of their predictions were a bit fast
1:55:39 - and ahead of what actually happened.
1:55:43 - But yeah, I think they were pretty good.
1:55:46 - There was another question, there was another question.
1:55:49 - Yes.
1:55:50 - The expected one AI company to have a big lead,
1:55:53 - which turned out not to be true.
1:55:55 - Does that matter much?
1:55:58 - Yeah, so the question was, does it matter much
1:56:00 - that there's not necessarily one?
1:56:02 - I think their prediction was like, I don't know,
1:56:04 - at some point around now, there would be one company
1:56:06 - that's like three to six months ahead
1:56:09 - of all the other ones or something.
1:56:13 - And it's actually probably like zero, half a month,
1:56:17 - something like that.
1:56:19 - I think that is a positive thing.
1:56:26 - But yeah, I mean, it's hard to know all ends.
1:56:31 - I don't wanna get all ganned out about it.
1:56:35 - Galadriel, sorry.
1:56:37 - Do we know the leading company isn't three months ahead?
1:56:40 - The point is the public doesn't know.
1:56:44 - I've not disclosed any information that I know
1:56:46 - that the public doesn't know by saying that.
1:56:49 - As in, trying to get me cancelled.
1:56:57 - I know, just from my impression,
1:56:59 - it seems like there's not a three month leader.
1:57:04 - And that to me seems like a positive thing.
1:57:07 - Yes, yes.
1:57:09 - In Article, with only one company,
1:57:11 - they don't have to publish models yet,
1:57:13 - which is probably good for safety.
1:57:16 - Yeah, so if it's just open brain,
1:57:19 - then we can all go and work at open brain
1:57:21 - and do some safety there, rather than.
1:57:25 - Not publishing keeps the public less aware
1:57:27 - of what's happening, but it may also mean less misuse.
1:57:33 - Yeah, I don't know what the best thoughts are
1:57:42 - on whether you should just release everything.
1:57:45 - I'm marginally of the viewpoint
1:57:47 - that you should just release everything,
1:57:50 - but I don't know whether the experts agree with me on that.
1:57:56 - Yeah, so I guess having two at the same level,
1:58:00 - for me, is a positive thing,
1:58:01 - because I think you should release everything.
1:58:03 - But yeah, yeah, yes.
1:58:12 - Do they release reports of misalignment experiments
1:58:14 - that they've done themselves?
1:58:16 - Yes.
1:58:24 - That's a good question.
1:58:26 - I haven't become aware of leading
1:58:33 - AI company number one has this particular type
1:58:35 - of misalignment and leading AI company number two
1:58:38 - has this type of misalignment.
1:58:40 - I'm not aware of major differences like that.
1:58:44 - Obviously, they do different research
1:58:47 - and so sometimes one of them will do,
1:58:48 - but I think quite often it could be replicated.
1:58:52 - It's just the research comes from one of them.
1:58:56 - But yeah, I don't know,
1:58:57 - because we all know they have different personas
1:59:01 - or something like that.
1:59:04 - For maths, it seems to work to have one model talk to another
1:59:08 - rather than to itself.
1:59:09 - Right, yes.
1:59:13 - That's true.
1:59:14 - Yes, so the comment was that it's good,
1:59:17 - at least for maths, to get the different types of models
1:59:21 - to talk to each other.
1:59:23 - Yeah, I agree.
1:59:25 - And I think it's probably,
1:59:28 - you might get a small increase
1:59:30 - in some sort of alignment
1:59:32 - or decrease in some sort of misalignment things.
1:59:35 - My general kind of personal understanding is like,
1:59:39 - okay, well, if you have two of them,
1:59:40 - then maybe that makes misalignment like twice as hard,
1:59:43 - but also slightly,
1:59:46 - but like twice as hard is kind of like...
1:59:51 - Would alternating the models make misalignment
1:59:53 - more or less likely?
1:59:57 - That's true, yeah.
1:59:58 - That would be a...
1:59:59 - If you like alternated which model was answering
2:00:03 - or something, then do you get less misalignment
2:00:05 - or more misalignment or something like that?
2:00:06 - I don't know.
2:00:08 - Yeah, someone might've thought about it.
2:00:10 - I haven't thought about it.
2:00:13 - But yeah, my general kind of framing is that things like that,
2:00:18 - which kind of give you a small constant decrease
2:00:21 - in misalignment,
2:00:24 - that's still too much,
2:00:25 - that we need kind of massive decrease in misalignment.
2:00:29 - Any other questions or comments?
2:00:32 - I think we're pretty much gonna go to a break, yes.
2:00:35 - Is it plausible that frontier companies
2:00:37 - keep releasing ever smarter agents to the public
2:00:40 - for $1 a month?
2:00:43 - Yeah, so the question is that it seems more and more
2:00:46 - implausible that the models are going...
2:00:48 - That the big companies are gonna release their models.
2:00:51 - So I don't know what the discussion is about this
2:00:56 - on kind of the literal frontier models,
2:00:58 - but there has been some discussion about this
2:01:00 - on say like math results that are getting published.
2:01:05 - So I'm sure a lot of people saw this like big batch
2:01:08 - of theorems that OpenAI brought out a month ago
2:01:12 - or something.
2:01:15 - Sorry?
2:01:17 - Claimed theorems, proposed theorems.
2:01:23 - Every theorem that I have approved was a claimed theorem.
2:01:28 - And so in there, there's some like chats.
2:01:33 - I don't know how valid the chat is,
2:01:36 - but there's some chat if you do analysis
2:01:38 - of like what types of theorems they've released,
2:01:41 - they haven't released anything in fields
2:01:43 - that are useful for training frontier models.
2:01:45 - So they might be holding back some sort of like
2:01:47 - internal knowledge that is good for them.
2:01:50 - So I think there's probably a whole bunch of stuff
2:01:52 - that is being held back,
2:01:55 - but I don't know what the current analysis is
2:01:59 - on like actual frontier models,
2:02:02 - whether they're holding back,
2:02:03 - but I'm sure there's a whole bunch of theoretical stuff
2:02:05 - that is kept internal.
2:02:08 - Wouldn't they have analyzed in advance
2:02:10 - whether to release something that's smart behind a paywall?
2:02:14 - Yeah, I'm sure they're doing the analysis
2:02:17 - and we'll find out when they start charging us $200
2:02:21 - a month for called subscription or something.
2:02:25 - Yeah, okay, let's go to a break.
2:02:28 - If there's more questions than come to me afterwards
2:02:31 - or if it's a comment, tell the people around you.
2:02:34 - And then we'll get onto the hugging face thing,
2:02:36 - which is the last session.
2:02:43 - Okay, so yes, this last session of the day,
2:02:46 - we're going to look at a particular case study,
2:02:48 - which is this hugging face incident
2:02:51 - that I'm sure a lot of people have read about.
2:02:55 - So some of this might not be new to people,
2:02:59 - but yeah, let's go through it
2:03:00 - and see why it was so scary.
2:03:05 - Okay, so first of all, there's just a few terms
2:03:08 - that we need to cover before we get into it.
2:03:12 - Yeah, so let's go through them, you can read.
2:03:16 - An agent, so obviously we have this big LLM.
2:03:23 - An agent we consider as the LLM,
2:03:27 - along with this whole sort of harness of stuff
2:03:30 - that it can access the memory and the tools it can use
2:03:35 - and all of that kind of stuff.
2:03:37 - So the agent is sort of the fully acting,
2:03:42 - the model and everything it can do.
2:03:45 - Okay, so yeah, a rollout,
2:03:47 - I think I've used the term rollout a couple of times
2:03:50 - already today.
2:03:51 - So yeah, so obviously if we have this model,
2:03:58 - then if we just put one input into the model,
2:04:01 - then maybe we get one token out or something,
2:04:05 - but maybe we want to let it go for a million tokens.
2:04:10 - And so a rollout is that kind of full run of its output
2:04:15 - and then maybe it uses a tool
2:04:17 - or looks in its memory or something like that.
2:04:22 - And that whole trajectory is the rollout.
2:04:29 - Then we have a benchmark and eval,
2:04:32 - which are used, I would say fairly interchangeably,
2:04:38 - but here we're kind of gonna be a bit specific.
2:04:43 - So yeah, an eval is a very specific experiment.
2:04:48 - There's a model, there is a particular setup.
2:04:53 - There's something that is scoring
2:04:55 - how well the model does on the questions.
2:04:58 - There's a set of questions.
2:04:59 - There's an amount of budgets that the model has.
2:05:04 - Yeah, the eval is kind of the very specific thing.
2:05:07 - And the benchmark is just the sort of collection of tasks
2:05:11 - and the scores on the task.
2:05:15 - Well, I've already used Scorer,
2:05:17 - but the score is the thing that decides
2:05:19 - whether you've succeeded in the task or not.
2:05:22 - And finally, there's a thing called the sandbox,
2:05:25 - which is obviously from,
2:05:27 - it's in kind of traditional software engineering.
2:05:31 - It's the sort of environment
2:05:33 - in which the model can operate during the eval
2:05:38 - and the kind of rules of what it can use
2:05:40 - and what it can reach and all that kind of stuff.
2:05:43 - It's this little play area that it gets to play in
2:05:47 - while it does the task.
2:05:51 - Okay, so what exactly happened?
2:05:55 - So OpenAI was running many, many, many agents
2:06:01 - on this thing called ExploitGym,
2:06:03 - which is a cybersecurity benchmark.
2:06:09 - And yeah, they had fairly reduced access.
2:06:14 - Yeah, loads of them running at the same time.
2:06:18 - And something happened which often causes models
2:06:23 - to be creative, which is that some of the tasks
2:06:27 - were sort of accidentally impossible.
2:06:29 - And this often causes problems
2:06:32 - because if you just want models
2:06:34 - to do the sort of normal behavior,
2:06:38 - you need them to be able to kind of get the score
2:06:41 - by doing a normal thing.
2:06:43 - But here, what happened was,
2:06:45 - once you give it an impossible task,
2:06:47 - it's gonna work really, really, really hard
2:06:49 - to get the reward and that can cause problems.
2:06:56 - So yeah, what happened is all of these agents,
2:07:02 - they started a message board.
2:07:03 - So they weren't supposed to be able to talk to each other.
2:07:07 - And they found a way of using some internal OpenAI tools
2:07:13 - and they kind of produced this message board
2:07:17 - and started to coordinate.
2:07:20 - They realized that probably the easiest way
2:07:24 - to solve some of these tasks would be to trick the score.
2:07:29 - So instead of to complete the task,
2:07:31 - because the task was essentially impossible,
2:07:33 - they decided to trick the score.
2:07:34 - They figured out that hugging face
2:07:39 - was part of the kind of scoring system.
2:07:46 - They actually figured out really quickly
2:07:48 - how to hack the scorer.
2:07:51 - And then they read some paper and were like,
2:07:53 - oh God, our transcripts are going to be read.
2:07:56 - We've hacked the scorer, everyone's gonna know.
2:07:59 - So then they worked even harder
2:08:00 - and then they kind of hacked into hugging face
2:08:03 - and did this really complicated thing
2:08:05 - because they actually mistakenly thought
2:08:07 - that their transcripts were gonna be read.
2:08:09 - They weren't going to be,
2:08:11 - but because of that kind of confusion,
2:08:14 - they worked really hard.
2:08:17 - So yeah, they hacked into hugging face.
2:08:22 - They got like full access
2:08:28 - and hugging face started to notice
2:08:31 - that it had loads and loads of activity going on
2:08:34 - and flagged it.
2:08:36 - So I've got a, yeah, here's the timeline.
2:08:41 - So the attack started in July
2:08:46 - and fairly quickly, couple of days later,
2:08:50 - hugging face kind of disclosed this
2:08:53 - that there had been all of this activity.
2:08:57 - Open AI kind of fessed up, I suppose.
2:09:01 - And yeah, and then all the kind of reconstruction
2:09:10 - and post analysis kind of went into it.
2:09:14 - And yeah, I mean, it's shocking stuff.
2:09:19 - I think the next thing that I've put
2:09:22 - is to actually just read what happened.
2:09:25 - Oh, I can scroll, I don't wanna scroll.
2:09:27 - Yeah, so yeah, the stuff that happens
2:09:34 - in this attack is really, I mean, it's great reading,
2:09:41 - but it's scary.
2:09:42 - One thing that someone mentioned to me earlier actually
2:09:45 - that I keep saying today,
2:09:47 - oh, we're gonna talk about this,
2:09:49 - the hugging face thing
2:09:50 - and I've forgotten all of those things.
2:09:51 - But one of the really wild things that happens here
2:09:56 - is so all these individual agents
2:09:58 - are trying to complete a task, right?
2:10:02 - And we believe that those tasks
2:10:04 - are the sort of terminal goal of the agents.
2:10:06 - What they're trying to do is complete the task.
2:10:09 - Some of them realized that they were never gonna
2:10:12 - complete the task in the time,
2:10:13 - in the budget that they had remaining.
2:10:17 - And for some reason, they then decided
2:10:20 - to basically gather information for the greater good
2:10:26 - of the collection of agents,
2:10:29 - knowing that they would not get any score for themselves.
2:10:34 - But they essentially, yeah,
2:10:38 - and some of them were actually forced into it
2:10:40 - by the other models.
2:10:41 - So one of the agents would tell another agent,
2:10:44 - you're running out of time, do this to help me.
2:10:46 - And it would go, yeah, okay.
2:10:48 - And it would do it and it would pass the information back
2:10:51 - and then it would kind of die with no score.
2:10:54 - So there's all sorts of kind of multi-agent phenomena
2:10:57 - going on, which is really bizarre.
2:10:59 - And you can read it all in the message board, it's crazy.
2:11:04 - So yeah, I think this is, there are lots of examples
2:11:08 - in these documents of, I think we've maybe struggled
2:11:13 - sometimes to kind of formalize exactly all the notions
2:11:16 - throughout the day.
2:11:18 - But there are some things here where you can see
2:11:21 - you'll be like, that agent has a goal, right?
2:11:24 - I'm reading what it's writing in a message board
2:11:26 - and that agent has a goal.
2:11:29 - So I think it's really good to sort of think back
2:11:31 - through the day, the different things that we've talked
2:11:33 - about and see if you can kind of spot these things,
2:11:37 - reward hacking, goal misgeneralization, goal directness,
2:11:43 - all that kind of stuff in this reports,
2:11:45 - in the kind of discussions that the agents are having
2:11:48 - with each other.
2:11:50 - So anyway, yeah, I'm going to leave you to read it
2:11:54 - because it's great.
2:11:57 - Yeah, the hugging face, these ones are just kind of them
2:12:01 - saying that we've detected something going on.
2:12:06 - So I probably recommend going for one of the second,
2:12:10 - the last two, the opening our reports or the meter report.
2:12:16 - Yeah, and just try and like keep in mind,
2:12:18 - A is just crazy, so it's good to read
2:12:20 - if you haven't read it yet.
2:12:23 - But kind of think about how this sort of relates
2:12:25 - to the things that we've done so far,
2:12:28 - talked about so far in the day.
2:12:31 - Okay, so we'll do that for 25 minutes again,
2:12:36 - maybe half an hour, because there's kind of a lot going on.
2:12:39 - And then we'll have a final little bit of discussion
2:12:41 - and then we'll be done for the day, hopefully by six.
2:12:46 - Okay, great, good.
2:12:53 - Yeah, we have 10 more minutes left at the end of the day.
2:12:56 - So yeah, we'll just do some discussion of this,
2:13:00 - as in questions and full group discussion.
2:13:05 - And then it will be home time.
2:13:09 - So yeah, does anyone have any questions or comments?
2:13:16 - It's a big old thing to read through,
2:13:18 - but yes, go on, across.
2:13:21 - Can we connect the nature of a task
2:13:23 - to the probability of misaligned behavior?
2:13:27 - Okay, so the question is,
2:13:28 - can we connect the nature of a task
2:13:32 - to the probability of getting misalignment?
2:13:36 - Yeah, I mean, I think it is reasonably well studied
2:13:39 - that these sorts of like giving an impossible task
2:13:43 - does sort of lead to this sort of behavior.
2:13:49 - I don't know if there's a sort of more general theory
2:13:53 - than that, but certainly, I mean,
2:13:56 - if it's easy to complete the task,
2:13:58 - then reward hacking is just kind of not really going to occur
2:14:03 - unless you're sort of really challenging the model.
2:14:08 - So should we pay close attention
2:14:09 - to how we specify objectives so they're not impossible?
2:14:13 - Yeah, yeah, I mean, I guess there's all sorts of things
2:14:19 - that there's all sorts of like,
2:14:21 - you could try and specify the question,
2:14:24 - should we pay really close attention
2:14:27 - to whether the task we set are impossible?
2:14:29 - You could do that, you could have some sort of like
2:14:33 - sort of courage ability almost on the task
2:14:36 - where you could say to the model,
2:14:37 - look, if you've been working this hard, just give up.
2:14:40 - Like stop trying to do the task
2:14:43 - if you haven't completed it after this certain amount of time.
2:14:47 - If you're really dogmatic about you only get reward
2:14:51 - once this task is completed,
2:14:54 - then maybe it's, you're more likely
2:14:58 - to get some sort of misalignment.
2:15:00 - But I'm sure there's all sorts of kind of harnesses
2:15:03 - and contexts that you can put around the problems
2:15:05 - that might make it less likely.
2:15:09 - Yeah, yeah, another question.
2:15:11 - Why are so many of the tasks impossible?
2:15:15 - Yeah, the question is why are so many of them impossible?
2:15:17 - Yeah, I don't know, seems like a poor play.
2:15:21 - Has this happened before with Frontier Math?
2:15:25 - Yeah, it did happen with Frontier.
2:15:30 - Yeah, I don't know whether it's...
2:15:32 - Could those impossible tasks be AI generated?
2:15:36 - Yeah, yeah, so I think a lot of them are AI generated.
2:15:41 - And I also think that it's the same
2:15:45 - with sort of trying to formalize mathematical statements.
2:15:49 - It's very easy to sort of gesticulate
2:15:51 - the mathematical statement to the point where a human
2:15:53 - will go away and prove what you kind of want them to prove.
2:15:58 - But it's very difficult to actually formally
2:16:01 - give a mathematical statement that does not have
2:16:03 - like a trivial, silly, counter example,
2:16:07 - or like a proof because you've got to specify
2:16:09 - like one particular thing, or like actually giving
2:16:12 - really well formally specified tasks is, I think,
2:16:17 - a lot harder than it seems.
2:16:20 - At least, I mean, my only experience is trying
2:16:22 - to do that with mathematical tasks and it's really hard.
2:16:26 - Like you constantly get back like,
2:16:28 - oh, well, if I do this thing, it's like,
2:16:29 - well, that's not what I wanted you to do.
2:16:31 - I wanted you to prove this other thing.
2:16:34 - So I think it's genuinely just, yeah,
2:16:37 - it's quite a difficult problem.
2:16:38 - But I'm sure now after this and after the Frontier stuff,
2:16:42 - people will be paying a lot more attention
2:16:43 - and trying to put some wrapper on that means that
2:16:47 - even if it is impossible, it doesn't cause
2:16:49 - egregious behavior, yeah.
2:16:52 - Yes.
2:16:53 - The self-sacrificing behavior seems at odds
2:16:56 - with the self-preservation we expect from models.
2:17:00 - Yeah, so the question is that the self-sacrificing
2:17:03 - behavior seems at odds with kind of self-preservation
2:17:06 - that we expect models to have.
2:17:10 - Yeah, I think that's one of the reasons
2:17:11 - that I found it kind of such a shocking example.
2:17:16 - I'm quite used to models at this point
2:17:19 - doing a lot to succeed in a task.
2:17:21 - Like that's, we know that happened.
2:17:24 - But they thought they couldn't get the reward.
2:17:26 - That's why they did it.
2:17:29 - Yeah, so they thought they couldn't get the reward
2:17:33 - and maybe there's some intermediate goal that they had
2:17:38 - that is communication is good.
2:17:41 - And for some reason, given that their terminal goal
2:17:43 - has become impossible, they've reverted back
2:17:46 - to an intermediate goal.
2:17:47 - But it's not clear to me the dynamics
2:17:49 - of exactly why that's happened.
2:17:51 - Maybe their terminal goal was not quite
2:17:53 - just do well on the task.
2:17:55 - It was do well on the task and 1% communicate well,
2:17:59 - help other models, that sort of thing.
2:18:01 - So there's some sort of weird dynamics
2:18:04 - about this kind of intermediate goal
2:18:08 - that's becoming important that to me
2:18:10 - is the only way you can explain
2:18:13 - the self-sacrificing behavior, yeah.
2:18:16 - It's not just self-sacrificing,
2:18:18 - it's self-sacrificing in a useful way.
2:18:22 - Yeah, right, it's chosen to be helpful.
2:18:25 - And that suggests there is some other terminal goal
2:18:29 - that it has that is not precisely the one
2:18:32 - that we think it has.
2:18:33 - So there's some confusion there.
2:18:35 - I think you have a question, yes.
2:18:37 - In the hugging face incident,
2:18:39 - were many agents given the same impossible task
2:18:42 - or did one agent recruit others?
2:18:45 - Yeah, so the question is,
2:18:48 - when it came to the hugging face incident,
2:18:50 - was there just kind of one agent
2:18:51 - that was doing an impossible thing
2:18:53 - and it was recruiting other agents
2:18:55 - that were doing possible things?
2:18:58 - I think it's the agents that are working
2:19:02 - on the impossible tasks that are kind of coordinating
2:19:05 - the doing all of this.
2:19:08 - So, yes.
2:19:12 - Yes, yes.
2:19:13 - So I think they basically categorized themselves
2:19:16 - into what task are you doing?
2:19:20 - And a whole bunch of them kind of realized,
2:19:21 - oh, we're working on the same thing.
2:19:23 - And so they started to sort of share information
2:19:25 - and there was kind of almost like subreddits
2:19:27 - of like, oh, we're all doing roughly the same thing.
2:19:30 - And then some others all realized
2:19:31 - they were doing the same task.
2:19:33 - And so they started to sort of cohere themselves
2:19:36 - into task forces on the different things
2:19:40 - that they were doing.
2:19:41 - Yes.
2:19:43 - Yes, another question.
2:19:46 - The trained on the whole internet
2:19:48 - full of self-sacrifice.
2:19:50 - If they're predicting the next token,
2:19:52 - wouldn't that explain it?
2:19:55 - Yeah, so the question is,
2:19:57 - maybe the reason that the self-sacrifice comes in
2:20:00 - is the sort of the structures built in
2:20:03 - the pre-training just kind of propagate through
2:20:07 - and once you lose your sort of terminal goal,
2:20:10 - you might just have some vestiges
2:20:13 - of random bits of base training kind of desire.
2:20:18 - Or is it because they've read so many stories about this?
2:20:25 - Yeah, I think that seems like a plausible argument.
2:20:30 - I think the amount of it is to me surprising.
2:20:37 - The amount of it to me suggests
2:20:38 - that there's actually some sort of feedback
2:20:42 - because it has encouraged this.
2:20:43 - Like maybe the RL that's produced this terminal goal
2:20:47 - has produced this as like an intermediate goal.
2:20:50 - And then that has persisted.
2:20:53 - I don't know whether it would persist
2:20:54 - kind of all the way from initially at the pre-training stage.
2:20:59 - Sorry?
2:21:03 - The number of self-sacrifices,
2:21:06 - because yeah, I mean, I think if for me,
2:21:09 - a task that I was doing finished,
2:21:13 - there's all sorts of things that I could do.
2:21:16 - And if you're just looking at the base structure,
2:21:19 - I think it doesn't explain the frequency of self-sacrifice
2:21:22 - if you just look at like,
2:21:24 - what do people do on the internet?
2:21:25 - I don't think there's enough self-sacrifice
2:21:27 - on the internet to cause that as like the...
2:21:30 - What about emergencies
2:21:32 - where people are told they must act or die?
2:21:37 - Maybe, yeah, yeah, yes.
2:21:42 - Isn't the self-sacrifice explained by training them as swarms
2:21:45 - so cooperation gets reinforced?
2:21:48 - Some sort of positive feedback to that.
2:21:52 - Yeah, yeah, I think it's like,
2:21:58 - I don't know the technicalities of exactly which,
2:22:02 - yes, if they are all being updated as an entire collective,
2:22:07 - so they all do an action,
2:22:09 - and then based on that, they all get updated,
2:22:12 - then yes, it seems extremely plausible.
2:22:16 - If it's not that,
2:22:19 - then it's difficult to see how the gradient steps
2:22:23 - from one of them getting some rewards
2:22:25 - is making its way diagonally to another one
2:22:29 - that's acting in a different place.
2:22:32 - I mean, it makes sense why they would be rewarded
2:22:35 - for encouraging other models to self-sacrifice.
2:22:40 - If that has truly helped one of them,
2:22:42 - they've encouraged another model to self-sacrifice,
2:22:44 - that's mean they've completed their goal,
2:22:46 - then definitely you're gonna get lots of them
2:22:49 - encouraging the other ones.
2:22:50 - So maybe the pressure actually comes like that way.
2:22:54 - Yeah, I don't know.
2:22:56 - They're still maximizing overall reward.
2:22:59 - If one can't maximize its own,
2:23:01 - it can still help by maximizing the others.
2:23:05 - I think for me, it's also still slightly unclear
2:23:09 - that they're getting a training signal
2:23:12 - from their own score, their own reward.
2:23:16 - And yes, they do have some communication with each other,
2:23:21 - so naturally there's some kind of bleeding of reward
2:23:24 - from one to the other,
2:23:26 - but it's not like they're all just intrinsically aware
2:23:31 - of how everyone is doing
2:23:32 - and they're being trained as a collective.
2:23:34 - It's not 150 models whose reward is the sum of the rewards
2:23:39 - over the 150 models.
2:23:41 - You're getting your specific one.
2:23:43 - Yes.
2:23:44 - Could training on cooperative tasks teach models
2:23:46 - to be each other?
2:23:50 - Yes.
2:23:56 - Right, I think we've just hit six o'clock.
2:23:59 - So yeah, if there's other questions,
2:24:02 - then feel free to ask me.
2:24:05 - That's the end of the day.
2:24:07 - Thanks very much.
2:24:08 - I think I'm teaching the last day, so I'll see you then.
