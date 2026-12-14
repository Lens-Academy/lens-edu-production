---
title: "Reinforcement learning from first principles | Fernando Rosas | ILIAD Intensive, Nov 2026"
channel: "Lens Academy"
url: "https://www.youtube.com/watch?v=y-2FDQndnAA"
private: true
---

0:19 - So as I was saying, my name is Fernando. I am part of XORlabs and also part of the University of Sussex and Oxford and Imperial.
0:27 - So I have a bit of trouble committing to a place.
0:31 - And today I'm going to be delivering the session.
0:35 - The session today, I put some materials in the Discord to people that saw it. If you didn't see it, that's fine.
0:42 - The structure today is as follows. Now we have a lecture on some stuff.
0:46 - Then you're going to have time for doing some exercises on this material.
0:50 - Then we're going to have a break for lunch.
0:52 - Then we're going to have a second lecture on continuing the ideas and then second set of exercises.
0:58 - And then we have feedback form, wrap up, end.
1:02 - Now, who is familiar with reinforcement learning?
1:07 - Okay, good.
1:09 - So the plan today, if you go jump into classic textbooks on RL,
1:15 - the first time I did it, I was very uncomfortable because I felt there were so many assumptions and weird stuff
1:22 - that felt a bit like a trick, like a bit like you're making things fit.
1:26 - And it's not even clear if this is true, but the math is sort of beautiful.
1:30 - So it felt a bit like a hack.
1:33 - So this will be my effort to try to explain what are the assumptions behind reinforcement learning.
1:41 - So in the morning, we're going to start from a very, very general way of thinking about preferences.
1:50 - And we are going to understand the assumptions that you have to make in order to arrive to the beginning of reinforcement learning.
1:56 - And then in the afternoon, we're going to present reinforcement learning in an opinionated manner
2:01 - and discuss different aspects relevant to safety.
2:05 - All right.
2:06 - So what is the question?
2:10 - The question is about agents.
2:13 - So I have the feeling that people, when they think about the I-Safety research, is like neural network interpretability.
2:19 - That's it.
2:20 - How do neural networks work?
2:21 - How do they encode information?
2:24 - Et cetera, et cetera, et cetera.
2:26 - Which is fine, but I feel there is a lot missing there,
2:30 - especially with respect to agents.
2:32 - Because neural networks are this passive thing that are kind of sweeping information through, and that's it.
2:36 - But agents are something a bit different, right?
2:40 - So agents are powerful.
2:42 - The agency has to do with autonomy.
2:46 - So you can give a task, and the thing can do things on its own for a week, and then it comes back and says,
2:50 - oh, by the way, I probed this whatever conjecture, and I hacked something to it.
2:56 - So they have a lot of capabilities, but at the same time, they have a lot of risks.
3:01 - These two things seem to go hand in hand.
3:07 - Now, to understand the point that I want to go into is agentic risk.
3:13 - So what type of risks comes from agentic systems that are not in non-agentic systems?
3:19 - So what is the difference?
3:22 - And for that way, we need to understand how agent works.
3:24 - And the core of agency, I'm not going to like, what is agency?
3:28 - The final definition that is something people still disagree, and if anyone want to chat about that,
3:34 - I'm happy to do it after the lecture.
3:35 - But we're going to take a basic stance about agency.
3:39 - We're going to say agency is about doing things, which is important because passive predictive
3:45 - systems are not doing something.
3:46 - They're just predicting, but they're not changing their environment.
3:49 - So doing things is to change your environment.
3:51 - You do something so the environment is different.
3:53 - So they're doing things.
3:55 - They're planning.
3:56 - So they're looking ahead.
3:58 - They're not only doing things because of what happened now, but because what they think will
4:01 - happen tomorrow or maybe in 10 years.
4:03 - And they do it for reasons.
4:05 - What is this for reason thing is because they usually agents don't have access to the whole
4:11 - environment.
4:12 - They have some noisy signals based on that.
4:14 - They need to make some kind of conjecture on what they think is happening, some kind of
4:19 - belief, some kind of basic updating of some sort.
4:22 - And then condition it on those beliefs.
4:23 - They're going to do something so that that's one basic way to think about agents.
4:28 - They make their mind of what they think is happening and condition it that believes they
4:33 - decide to do something to change the environment to achieve something.
4:39 - And they do things for achieving goals to performing tasks.
4:43 - And that's the question we want to address.
4:45 - What the heck is a goal?
4:47 - And that's sort of the defining line between an agent and a non-agenic system.
4:51 - A non-agenic system doesn't have goals.
4:53 - They are passive.
4:54 - They just do things.
4:56 - But they are not trying to do something.
4:58 - And that's what the thing we would like to understand.
5:01 - Now, spoiler alert, I will not explain what are goals.
5:04 - That's a super, super, super hard question.
5:06 - But we are going to take a little kind of instead of going ahead to the question,
5:11 - we're going to take a detour to try to face it from the side.
5:15 - So the goal, no pun intended, the goal of the class is not going to be goals,
5:20 - but preferences.
5:22 - And the reason why I like preferences is that goals,
5:25 - if you google online or you chat with Claude or whatever,
5:28 - you're going to find a lot of definitions of goals.
5:30 - And all of them have pros and cons, et cetera.
5:33 - But preferences is something that I feel is very, very,
5:36 - there is a very good definition, very general, that is very hard to fight against.
5:40 - So that's why I think there's a good start.
5:42 - Is it fair to say preferences are about how the agent behaves?
5:45 - No, we're going to define preferences.
5:49 - If you think this is a bad definition of preference,
5:52 - I would be very happy to hear your thoughts.
5:54 - But in the next slide, we're going to propose a definition of mathematical definition of what preferences are.
5:59 - And we're going to discuss a bit if we think there's a good starting point.
6:03 - And then from there, we're going to take it on.
6:06 - So the overall trajectory of the lecture is that we're going to start on preferences over trajectories.
6:13 - So some very general definition over sequences of events.
6:18 - And then we're going to do, this is going to be such a general definition
6:23 - that it's going to be very hard to fight against it,
6:25 - but at the same time, it's like whatever, like it's too general.
6:28 - So then you have to start making assumptions on top of that definition.
6:31 - We're going to make a first set of assumptions
6:33 - and we are going to reach something called ordinal utility.
6:36 - If you have no idea what utility means, that's good, you're in the right place.
6:40 - We're going to understand what utility means.
6:43 - Then we're going to make more assumptions
6:44 - and we're going to get to expected utility, which is more structured type of utility.
6:49 - And then we're going to make more assumptions
6:50 - and we're going to get to rewards and discount factors.
6:53 - And that's sort of the domain of pre-formal learning.
6:58 - So every time we move to the right, we pay assumptions, we get structure back.
7:03 - And the more we go to the right, the more structure the preference has
7:10 - and the more things we can do with it.
7:13 - So the first outcome of all of this is that we're going to understand the assumptions in every step.
7:19 - So this is all like investment and return.
7:23 - Are you willing to pay that price for what you're going to get back?
7:26 - And then it's about making choices and once you know what you're getting in,
7:30 - so you can choose if this is appropriate for what you want to do or not.
7:33 - So that's the first outcome to understand the assumptions in every step.
7:37 - And also to distinguish preference from utility from reward.
7:43 - So these are words that in our daily life we might confuse or use in this thing.
7:50 - Like assuming they are kind of the same, but here they are going to have very technical,
7:54 - very different technical meanings.
7:55 - So that's also another goal.
7:59 - So let's start from the beginning, basic setting.
8:03 - We will have an agent that is observing the world and is acting.
8:07 - We're going to assume there is a set of observations that the agent could receive
8:11 - and there is a set of actions that the agent could perform.
8:15 - And now to make our life very simple,
8:16 - we're going to assume both things are coming from finite sets.
8:21 - Why? Just because I'm very lazy.
8:24 - We're going to want to start from a very simple setting,
8:26 - then we can extend it for whatever you want.
8:29 - But just to start from simple, we are going to make that assumption.
8:33 - These things are finite.
8:34 - So let's say the agent can choose between 10 actions at every time step.
8:38 - So there are 10 actions and they have to think,
8:40 - oh, I do this or this or this or this.
8:42 - And as a consequence of the action,
8:43 - the agent is going to receive feedback from the environment.
8:46 - What you're assuming is that the possible things that the agent could see
8:50 - as a consequence of the action is going to be also coming from a finite set.
8:55 - Right? This is an assumption just to make the math very simple.
8:57 - Now, we're a one-step interaction between the environment,
9:02 - the agent and the environment is that the environment,
9:04 - the agent is doing something and is receiving something back.
9:08 - So this is a tuple of one element from the observation set
9:11 - and one element from the action set.
9:13 - This is one round.
9:15 - And of course, there can be many rounds.
9:18 - So we're going to consider finite trajectories of actions and observations.
9:23 - So this is a history of things.
9:26 - So I did this, this is what I saw.
9:28 - I did that, this is what I saw.
9:29 - And I do a sequence of actions.
9:31 - I get a sequence of observations as feedback.
9:34 - And you can characterize that with a trajectory on that space.
9:40 - So that's a history.
9:41 - This is a finite history.
9:43 - And we are going to consider all finite histories of whatever different lengths.
9:48 - This is going to be our set over which we are going to be working.
9:52 - When you define O2, doesn't it have to be correlated with O1 and A1?
9:59 - So here there is no statistics.
10:01 - So there's no correlation.
10:02 - This is all sets.
10:04 - So far, we're going to get to distributions of that in a second.
10:07 - For now, this is just set theory.
10:09 - Can a set of actions change depending on what you observe?
10:14 - So the question is, can the set of actions change because of what the observations?
10:18 - In general, it can.
10:20 - Just to make life easy, we're going to say the set of actions is constant.
10:27 - But maybe there are some trajectories that will never happen.
10:31 - That's sort of a different way to get the same result.
10:33 - When you formalize things, you can formalize situations where you say,
10:37 - because I see this, then I can't do that or things like that.
10:41 - But just to have a simple formalism, we are going to not take.
10:45 - What does n equal to infinity mean here?
10:49 - So the question is, what is the meaning of n equal to infinity?
10:54 - The set in the bottom is a limit.
10:56 - So we're never reaching the infinity.
10:58 - So for this setting, we're not.
10:59 - So this is a limit.
11:00 - So what we're saying with this formula is that we're taking all sequences of all finite length.
11:07 - But we're not considering infinite sequences.
11:09 - You can.
11:10 - And it's sort of the same thing.
11:12 - But just for having a simple thing in our brains, this is all finite.
11:17 - All right.
11:18 - Is it all clear, more or less?
11:20 - The way I think of this set is the set of possible experiences that the agent could have.
11:26 - Of different lengths of different things that the agent did,
11:28 - and different things that happened, and stuff like that.
11:31 - So it's like you fix.
11:33 - One thing that is important to realize,
11:35 - we are fixing the interface between the agent and the environment.
11:39 - So that's a big discussion.
11:40 - How do you know where the agent finished and where the environment ends?
11:44 - And how are the ways they interact?
11:46 - So all of that is fixed, is given.
11:49 - The question of finding those interfaces, that's a big question.
11:52 - We're not going to address it.
11:53 - We're taking that as an initial point.
11:56 - Is there an ordering?
11:58 - Does each action follow an observation?
12:02 - Yeah, good question.
12:04 - In principle, we would need to define an ordering.
12:06 - So either the action happened before or the observation happened before for the same integer.
12:12 - So for example, you have O1, A1.
12:17 - The usual assumption is that one happened before the other,
12:19 - even though they have the same index.
12:21 - We can assume that the observation happened before the action.
12:24 - It doesn't matter, as long as you have a consistent ordering.
12:28 - So for example, in this setting,
12:32 - yeah, this is a bit inconsistent.
12:34 - So the H start from 1, but then the N start from 0.
12:39 - I don't know, it's all right.
12:40 - So here we're indexing from 1.
12:42 - I don't know why we could start from 0, but we're indexing from 1.
12:46 - And for the notation, it seems that we're starting from O and then A and then O and then A.
12:53 - So we're kind of assuming that time has an origin.
12:56 - There's a big bang.
12:58 - And after the big bang, the agent receives an input.
13:00 - And only after that takes the first action and then receives the second input.
13:05 - So this is a kind of a modeling choice.
13:08 - The important thing is that you have an ordering and then you're consistent with it over time.
13:13 - People in the literature take different orderings, depending on the paper.
13:15 - You just need to check which ordering is happening.
13:19 - Yeah.
13:20 - So yeah, there has to be an ordering.
13:22 - And in this case, just to say it again, the first observation is happening kind of out of the blue.
13:28 - And then the second observation happens as a consequence of the first action.
13:32 - And we're assuming that nothing happened before.
13:35 - If the second step follows the first action, doesn't that mean they're correlated?
13:41 - Yeah, but for talking about correlation, you need statistics.
13:44 - Yes.
13:45 - So the question was, is, for example, A1 depending on O1.
13:53 - So is the first action that I take depending on the first observation?
13:57 - The intuition is that yes, of course, the agent is kind of acting because of what is observing.
14:03 - And intuitively, this should be captured by some kind of correlation.
14:07 - But so far, we don't have a probability structure in the setting.
14:10 - We just have sets.
14:12 - So this will come, but not yet.
14:15 - For now, it's just realizations.
14:18 - Yes.
14:19 - Any other question at this point?
14:22 - Great.
14:22 - So this is where the set and a preference will be an or some kind of comparison
14:30 - between within trajectory.
14:33 - So you're going to say, I have these two trajectories to two experiences.
14:38 - And sometimes I like this one more than that one.
14:43 - That's it.
14:44 - No assumptions.
14:46 - Yes.
14:48 - Good question.
14:49 - So an ordering has a lot of properties.
14:52 - We are not, in principle, going to enforce those properties.
14:56 - And the question is, should we?
14:58 - Why?
14:59 - What do we gain?
15:00 - What do we lose?
15:01 - Isn't the preference relation at least reflexive and transitive?
15:07 - We are going to talk a lot about this action.
15:09 - So all of that is coming.
15:11 - So the question was, ordering relationship has special properties like transitivity.
15:16 - All of that is the things we're going to be discussing,
15:18 - like should preferences be transitive and stuff like that.
15:22 - Yes.
15:22 - To have a preference, wouldn't the agent need to see the whole trajectory
15:26 - to see into the future?
15:30 - Yeah, that's a good question.
15:30 - The question is, for having a preference, should you know the endpoint of the trajectory?
15:36 - Yes.
15:36 - So that's an interesting question.
15:38 - It depends a bit on the setting.
15:40 - So there are scenarios with an end.
15:43 - And it can be even that the whole histories are going to eventually finish at 100.
15:49 - And they are playing a game, and it's going to have 100 steps, then it finish.
15:52 - And then it might be that the agent only cares about the outcome of the game.
15:57 - So then the whole preference should be predicated only on the final thing.
16:01 - And everything happened before doesn't matter.
16:03 - In principle, you could mold that with this framework.
16:05 - That's a specific type of preference.
16:08 - It could be that the agent is a bit weird.
16:09 - It's like, no, the process is the thing, and it's not the destination.
16:13 - And then the ordering is completely different.
16:14 - You can also model it like this.
16:16 - So the nice thing of this framework is that you can model whatever.
16:19 - You can even model inconsistent preferences.
16:21 - And this is the kind of thing we're going to talk.
16:23 - You could have an agent that prefers to go here and then to go here,
16:26 - and it's completely inconsistent, and it's a mess.
16:28 - That's also a preference, and we can model it.
16:31 - Could a preference be reaching an endpoint by the shortest path?
16:36 - So this is a very, very flexible framework, and we can basically represent anything.
16:42 - Also, we haven't said, like, operationally,
16:44 - what does it mean to prefer something?
16:46 - Like, does it mean that you're willing to pay money or what?
16:50 - We're not going to specify that, but the intuition is that that is cashed out in some way.
16:56 - But our interest is only here.
16:59 - This is the basic premise.
17:01 - What type of assumptions do we need to make in order to get something out of this?
17:05 - Because this is too general.
17:08 - Is this something the agent knows as an input, or is it scored on at the end?
17:14 - Yeah, good question.
17:15 - The question is, is this something that you want to impose in the agent,
17:20 - or is this something coming from the agent?
17:22 - In principle, it can be both.
17:24 - So one option could be, it depends on the situation.
17:27 - Like, maybe somebody built a robot, and I would like to know
17:29 - what are the preferences implicit in the robot,
17:31 - and then I have to speak with the robot, or make it do things,
17:33 - and then I check what kind of action it's taking.
17:36 - Or maybe I'm a designer, and I have some preferences,
17:39 - and I would like the robot to have my same preferences.
17:42 - So the question is, then, how do I embed the preference into the robot?
17:46 - These are two different settings.
17:48 - We are not going to talk about that.
17:50 - This is all the general thing about preferences.
17:52 - And then, when we understand all of this assumption,
17:54 - we can get to this more next step question.
17:59 - So this is the definition.
18:01 - Now, with this very basic definition, we can have some things for free.
18:06 - So, for example, if I prefer h over h prime,
18:09 - and I also prefer h prime over h,
18:12 - that means that I'm indifferent about them.
18:14 - They're the same.
18:17 - And if I prefer h over h prime,
18:19 - but I don't prefer h prime over h, this is a strict preference.
18:23 - So we have indifference and strict preferences
18:26 - out of this basic definition.
18:30 - Note that it's different to be indifferent
18:33 - from not wanting to compare to fix.
18:36 - This is an important distinction.
18:37 - So maybe there are two outcomes,
18:39 - and either I don't know what I prefer,
18:42 - or I don't want to choose.
18:44 - That's a valid position.
18:47 - And it's different from being indifferent to this or that.
18:50 - So in one case, you have both directions.
18:52 - In the other case, you have neither direction.
18:54 - And from the assumptions,
18:56 - you are not forcing that thing have to be comparable.
18:59 - Maybe many things are incomparable.
19:01 - For example, we can think of two extreme preferences.
19:05 - In one extreme, an agent don't want to make any comparison.
19:09 - It's like maximally uncomutal.
19:11 - That's a preference.
19:12 - It's not very interesting, but it's a preference.
19:14 - In the other extreme, we could have an agent
19:16 - that compares everything with everything.
19:17 - It's completely indifferent to anything.
19:19 - That's a kind of nihilist agent.
19:21 - Like, yeah, whatever.
19:23 - And these are completely extreme opposites, right?
19:25 - And that's the difference between indifference and incomparable.
19:29 - When we bring this to RL, won't the preferences keep changing?
19:34 - We are underlying this.
19:37 - That is a dynamical process.
19:39 - Spoiler alert.
19:39 - We're not going to use the dynamics for very long
19:42 - until the end of the lecture.
19:43 - And at the end, it's going to come back
19:44 - and it's going to take a more dynamical form.
19:49 - All right.
19:49 - Yes.
19:50 - So we want to know what kind of properties
19:55 - we could want to ask for different preferences
19:58 - and what are the consequences of those properties.
20:00 - And with that, we're going to build some sense
20:02 - of good preferences, bad preferences,
20:05 - what is desirable for a preference,
20:06 - what is not desirable, things like that.
20:07 - So all of this is part of the aim of what we're doing.
20:18 - So in principle, we're not making any assumption on this.
20:21 - This is like a relation, basically.
20:23 - So some a, b pairs are in the set of the thing,
20:27 - and that's it.
20:28 - So we are not assuming absolutely nothing.
20:31 - And the only thing I'm saying is that from this relation,
20:33 - we can derive notions of indifference and strict preference.
20:38 - So far, we haven't done almost anything.
20:41 - And at this point, the relation doesn't need to be complete.
20:44 - So there are things that might be incomparable.
20:46 - Doesn't need to be transitive, so we can have loops.
20:49 - We're going to talk about that.
20:51 - Doesn't need to be expressible as a number
20:54 - that you're maximizing or anything like that.
20:58 - So what kind of problems a preference could have?
21:04 - What is a bad preference?
21:06 - And I'm going to put three types of problems
21:08 - from not very problematic to problematic.
21:11 - The first problem is, we call it representability failure.
21:15 - So maybe the preference is sort of weird,
21:17 - so there's no way to express it in a compressed way.
21:21 - So the only way to explain my preference is to say,
21:23 - oh, I prefer a, b, and b over set, and block.
21:27 - You have to list it, but it's not very compressible.
21:29 - So this is a problem.
21:30 - It's not a huge problem, but it's sort of a mild problem.
21:33 - It would be nice to have a compressible way
21:35 - to express your preferences.
21:37 - But yeah, so middle problem, let's say.
21:41 - A worse problem is maybe because of your preferences,
21:43 - you're leaving money in the table in a way.
21:46 - So like when you decide how to act based on your preferences,
21:50 - the idea that the preferences guide your choices.
21:53 - And because of the structure of the preferences,
21:55 - we're going to talk more about this.
21:57 - Maybe the kind of things you end up doing is not bad,
21:59 - but you could do better.
22:01 - And there are things that you could have done,
22:02 - but you're not doing.
22:03 - So you're not acting optimally in some way.
22:06 - So this is sort of an intermediate problem, self-defeat.
22:09 - So you're kind of not pushing yourself to what you could be.
22:19 - Now, the bigger problem is what is called vulnerability.
22:23 - That means non-transitivity, basically.
22:26 - So if you have loops, like I prefer h1 over h2,
22:30 - I prefer h2 over h3, I prefer h3 over h1.
22:34 - This is allowed by the definition.
22:37 - Yeah, I have this cycle and I am vulnerable for problems.
22:41 - For example, imagine that I prefer being in my home over Lisa,
22:46 - but I prefer being in the seaside over my home.
22:48 - But for some reason, I prefer to be in Lisa over the seaside.
22:51 - Then a taxi guy comes and say,
22:53 - oh, I can drive you to this place if you pay me 10 pounds.
22:55 - And he's like, oh, yeah, because I prefer to go there from here.
22:57 - So I pay 10 pounds.
22:58 - Then I go to the next place.
22:59 - Another taxi driver driving me to the second place.
23:02 - And then I start speeding endlessly,
23:04 - paying all my money in taxes until I'm broke.
23:08 - That is a consequence of an inconsistent preference.
23:11 - And that's why they usually have a bad reputation.
23:15 - Yes.
23:16 - I know people like that.
23:21 - So there is a big debate about theoretical preferences.
23:25 - And rationality, ideal rationality, and to what degree humans follow that.
23:31 - And that's a very interesting topic.
23:33 - Yes, question.
23:34 - Some of this is unclear to me.
23:35 - Will it be explained later?
23:39 - That will be explained in detail.
23:41 - What do you mean by policy?
23:44 - Policy means how actions are taken.
23:48 - So from this stream of experiences,
23:50 - the observations are not under your control or the control of the agent.
23:53 - And the actions are under control of the agent.
23:56 - So the agent is choosing how to act.
23:58 - The policy is like the rule on how you choose your actions,
24:01 - condition on what have happened before.
24:04 - But we are going to go very much in detail into that.
24:06 - So that's also coming.
24:07 - Yes.
24:08 - What does the dominance part mean better in every state of the world?
24:14 - So the dominance means there is a policy that you always do better than the other policy.
24:21 - So you have two alternative ways of acting.
24:23 - And usually, policies are conditioned on the state of the world.
24:27 - So if it's raining, I do that.
24:29 - If it's sunny, I do that.
24:31 - So there is a conditional action, conditional observations or states of the world.
24:35 - And then this is sort of a vector.
24:38 - So very often, policies are incomparable because in some contexts, you do better.
24:42 - But in some contexts, you do worse.
24:44 - So dominance means you're always doing better in every possible context.
24:48 - Why is that a problem?
24:49 - Doesn't it just show the agent isn't finding the best solution?
24:54 - I said we're going from inconvenience to mild issues.
25:00 - Like you could do better to problems, real problems like vulnerability.
25:04 - So the intermediate is not like a serious problem,
25:06 - but it's something that maybe you don't want.
25:09 - There was another question.
25:10 - So these properties are there so we can add more structure later?
25:16 - With that, we're going to be a bit more clear.
25:17 - What are we getting from every assumption?
25:20 - And then maybe you can make a judgment again.
25:21 - And if that's a good investment or not.
25:24 - We are kind of we haven't even take the first step yet.
25:29 - So maybe you have to wait a bit.
25:31 - Any other question?
25:32 - I see why we don't enforce transitivity, but why not assume reflexivity?
25:38 - What do we gain?
25:41 - Yeah, that's a fair point.
25:42 - I think I never thought about that.
25:45 - I think everything is sort of assuming that everything is reflective.
25:48 - Like it would be weird to be not indifferent about the same thing.
25:53 - Right.
25:54 - So I think reflective is an implicit assumption.
25:56 - Yeah, good.
25:57 - Good point.
25:58 - Is a trade in action here?
26:01 - So you have to be very clear that the rest of the lecture will be focused on representability,
26:08 - which has some interesting consequences.
26:11 - We're talking about vulnerability.
26:14 - You need some notion, some extra notions like trading.
26:18 - Like what are you willing to do to go from one thing less preferred to a more preferred thing?
26:24 - And then you need more structure.
26:25 - You need money or some resource that is cars.
26:28 - You need a way to exchange money between.
26:32 - So you need a much more complicated setting.
26:34 - We're not going to go there because this is like extremely basic to put the setting.
26:38 - So if you want to do that, you have to understand everything we're going to talk today.
26:42 - So that's why we're going to stay in level one.
26:45 - So trading is where eventually we want to go, but to go there,
26:50 - we first need to do the more simple stuff.
26:53 - In RL trajectories can't repeat because time moves on.
26:56 - So how can you return to the same trajectory?
27:00 - You're not returning.
27:01 - You are considering counterfactuals.
27:03 - It's like if this happened or if that happened, what would make me more happy?
27:08 - I see.
27:14 - All right.
27:19 - Okay, now I see.
27:21 - All right.
27:22 - So the money pump, I explained already with the three things and it's bad.
27:26 - One thing that is sort of interesting about money pump,
27:28 - are you familiar with physics and the second law of thermodynamics by any chance?
27:32 - I always think of money pumps as you cannot...
27:35 - The second law is means that nature is transitive.
27:41 - You cannot money pump nature, right?
27:44 - So if you could have...
27:46 - If you could kind of push nature around four states or three states
27:49 - and you could extract something out of that circle,
27:51 - that means that you're kind of extracting something that you can do it indefinitely
27:54 - and then you have like perpetual mobility, etc.
27:56 - So that's one example.
27:58 - Is the payment money or time?
28:03 - Now, the vulnerabilities from issues that we don't want from preferences,
28:07 - let's focus on things we would like from preferences.
28:09 - The first one is representation results.
28:12 - So it would be nice to...
28:13 - This would be dual from the other ones.
28:15 - It would be nice to have a preference and be able to express it very precisely.
28:18 - It's like, oh, what I'm doing is actually I want to be rich.
28:21 - So all my actions are in order to maximize the amount of money in my bank account.
28:25 - Or I want to be...
28:26 - I don't know.
28:27 - Like, you know, that means there is a very compressed way to say that your preferences are days.
28:33 - And we're going to see how that ensures some...
28:36 - Like, for example, if you're maximizing a function, you cannot be non-transitive.
28:41 - For example, we're going to go into that.
28:43 - So representation is nice.
28:46 - Then coherence is a bit stronger than representation.
28:49 - Representation just means there is this convenient way to explain the preferences.
28:54 - Coherence means if you violate some properties, there is some penalty.
28:59 - So for example, money pumps and stuff like that.
29:01 - These are stronger results about preferences.
29:05 - If you could show that some type of preferences are bad for the agent because of money pumps,
29:12 - representation results are the simplest you can prove because you just need the preference
29:16 - structure to have coherence results.
29:19 - You need a bigger machinery.
29:20 - As we spoke before, you need some kind of definition of trading and money, etc.
29:25 - So it is richer.
29:26 - The strongest type of results are called selection results.
29:30 - This means if there is an environment and there are many agents and they are competing for
29:35 - resources or something like that, there are some preferences that are going to go extinct.
29:40 - So you're not going to see them because they are so bad that agents have this preference die.
29:45 - Because of that, conversely, you could say these are the preferences that survive
29:50 - and these are the ones that I expect to see because of the conditions of the setting.
29:55 - So this is the strongest type of results for preferences.
30:02 - You can see that it needs even more structure.
30:04 - So you need a notion of survival and a notion of competition.
30:08 - You need coherence structure but even more structure.
30:11 - So these are results from weaker to stronger.
30:16 - We would like to go as strong as possible but strength doesn't come for free.
30:20 - You need more structure and that's a pain.
30:21 - So we're not going to do that.
30:22 - We're going to stay in the first part.
30:24 - It's just about how can we represent preferences in different ways and what are the consequences.
30:30 - But it's important to that one naturally kind of is very easy to try to jump levels and
30:36 - try to get more implications than what we can and it's good to know this,
30:40 - to have this distinction in the back of your brain.
30:47 - Is it reasonable to expect that things should kind of percolate down?
30:52 - So for example, if you have a representation result,
30:55 - then maybe that makes you less vulnerable, more coherent, and then maybe more likely to survive.
31:02 - So those are very likely intuitions.
31:04 - And there is a big discussion if you go in less wrong and Google some about selection.
31:10 - So there's a big discussions about what is the current status about selection theorems.
31:15 - So I think the intuition is right but it's very unclear how these things,
31:19 - like is it really necessary that you can say anything about selection purely from representation?
31:24 - These are all kind of things that people are discussing actively now.
31:27 - Do the selection results only apply to a single agent in a fixed environment?
31:32 - I think it could if you have like a fixed environment.
31:35 - So a fixed environment, so maybe you have other agents in the environment,
31:39 - but you assume that what they're doing is fixed.
31:41 - So for you it's just an environment and then you see if you die or not.
31:44 - So it's sort of a, you know, it's sort of a mutation,
31:46 - but you don't need collaboration necessarily.
31:48 - That's one way of thinking.
31:49 - Yes. All right.
31:51 - So now that we know that, let's start thinking about actions and representation.
31:56 - So we are in the representation world and we want to know what type of assumptions
32:01 - we need to make in the preference and what type of representation we can get out of those actions.
32:06 - The first action we're going to discuss is completeness.
32:09 - Completeness means for any two trajectories, they're comparable.
32:13 - I either like this or I like that more or both,
32:18 - but there is always a way to compare them.
32:22 - What I said before, incomparability is different from indifference.
32:24 - We discussed already.
32:26 - If a completeness fails, it means that there are outcomes
32:29 - that I really don't want to say anything about them.
32:33 - This is the first action.
32:34 - The second action we already also talk a little bit about transitivity.
32:37 - It means if I like H over H prime and I prefer H prime over H prime prime,
32:42 - I prefer H over H prime prime.
32:45 - So there are no loops.
32:49 - There are no cycles.
32:51 - If it fails, the intuition I have with this is that your local judgments
32:57 - don't need to kind of come together into a global judgment,
33:01 - which is sort of not great.
33:05 - The failure of this is money pumps.
33:07 - For me, it's very insightful if you know calculus and
33:12 - corals-free vector fields and all of that.
33:14 - You have a vector field and sometimes vector fields
33:16 - can represent as differentials of potentials.
33:20 - This is sort of similar.
33:22 - If you have a, the professors are like the vectors,
33:24 - like how you would like to move from here to here.
33:26 - Then you're asking, can I explain the whole vector field
33:29 - as coming from a single potential?
33:31 - For that, you need to have those rotations.
33:36 - It's very, very related.
33:38 - Actually, there is a way to formalize it with some versions of that
33:42 - from continuous calculus to discrete.
33:44 - We're not going to discuss that,
33:45 - but I find very useful to think of transitivity
33:48 - as forbidding rotations in your vector field.
33:53 - That was a question?
33:55 - Yes.
33:56 - Correct.
34:04 - So this means if you have two outcomes,
34:05 - there is one, you will have something to say about two outcomes.
34:12 - These are basic actions.
34:14 - The question is, what do we get out of them?
34:16 - What do we get?
34:17 - It's something called ordinal utility.
34:20 - What does it mean?
34:21 - If we assume these two things, then
34:26 - there is a function,
34:28 - there is a mapping from the set of trajectories to numbers
34:32 - such that I prefer h over h prime
34:35 - if and only if the function, the number,
34:37 - is larger than the other number.
34:43 - Is transitivity a reasonable assumption?
34:46 - An agent that isn't very smart might go round in cycles.
34:51 - So one argument to say why transitivity is reasonable
34:54 - is some kind of selection argument.
34:57 - So you say, if I have a competitive environment
35:00 - and some agent has inconsistent preferences
35:02 - so it's not transitive,
35:03 - it might be killed by other agents that have transitivity,
35:07 - so they cannot be exploited.
35:08 - And then you would expect not so many agents to be non-transitive.
35:13 - Now, it's a complicated issue
35:15 - because, as somebody said, humans sometimes are not transitive.
35:20 - But it's sort of tricky because, for example, you could say,
35:22 - oh, I prefer, I don't know, to read books over sleeping.
35:26 - Sometimes I prefer to sleep over reading.
35:31 - But if I take into account the time of the day,
35:33 - then that changes because, you know,
35:36 - so there are some cases where transitivity means that
35:38 - the space over which you are taking preferences
35:41 - have to be expanded and then it becomes non-transitive.
35:43 - So sometimes you can kind of fix it by considering more aspects.
35:50 - Yeah.
35:51 - In a long time.
35:56 - Now, I'm not arguing that this is an important observation.
36:00 - I'm not arguing that we should assume transitivity.
36:03 - The only thing I'm saying is, if we do, there are some consequences.
36:15 - So, in my mind, what we're doing is just understanding
36:19 - the consequences of different assumptions.
36:21 - Now, one useful outcome of having, for example, a utility
36:27 - is that if you want to build an agent
36:29 - and you want the agent to follow your preferences,
36:31 - if you're able to express your preferences as a utility,
36:33 - then you can tell the agent maximize this function.
36:36 - So it's easier for training an agent on some preference
36:40 - if you can compress the preference
36:42 - and explain it in a very concise way.
36:44 - So that's one reason.
36:49 - Wait, then, I'm going to add the order.
36:52 - The host is not going to hold.
36:54 - Yeah, I mean, if it's countable, I think it does.
36:58 - If it's uncountable, I don't remember.
37:00 - There might be an exercise about that in the exercise sheet.
37:04 - I don't remember.
37:05 - Good question.
37:11 - Conserve quantity?
37:13 - I don't know.
37:14 - So the potential is the thing you're maximizing,
37:15 - but that's not conserved.
37:17 - Right. So yeah, I don't know.
37:18 - Good question.
37:19 - Yeah, I think you can do it.
37:21 - Please don't do it.
37:22 - Yeah, you know, yes.
37:24 - Don't we usually reward an outcome
37:26 - rather than a whole trajectory?
37:28 - How can an agent prefer an entire trajectory?
37:32 - Well, because, for example, if you only care what you observe
37:36 - and winning the game or, you know, I think website.
37:42 - For example, imagine that, for whatever reason,
37:45 - you only care about preferences of length 10.
37:48 - That's fine.
37:49 - You just have a different set over which you have the same assumptions.
37:52 - Now, from all the trajectory, you could say,
37:55 - I will only judge things depending on the last observation.
37:58 - And everything else doesn't matter.
38:00 - This still holds.
38:01 - Right. So you can still kind of feed it into this framework.
38:07 - Other questions in the back?
38:13 - Sorry. Can you get a bit silent to hear the question?
38:22 - Sorry, I don't hear you.
38:25 - Can you implement the
38:27 - system policies in the function?
38:31 - Good question.
38:32 - Not necessarily.
38:33 - Yeah, very good question.
38:34 - So the question is, the preferences and ordering between trajectories,
38:38 - and this has to do with actions and etc, etc.
38:41 - So are we assuming that preferences are implementable as policies?
38:46 - I think if you take the space of every possible policy,
38:49 - including normal policies and etc, you can always implement whatever.
38:54 - Now, in specific contexts, like in reformer learning,
38:56 - usually we assume marker policies,
38:58 - and maybe some preferences are not implementable.
39:02 - So yeah, that's an interesting question.
39:03 - There is some research on this.
39:06 - I can point out if you want.
39:08 - Other questions?
39:10 - All right.
39:10 - So we have this basic result.
39:14 - It's relatively simple.
39:19 - The point here is that this is ordinal,
39:21 - because if you take a nonlinear,
39:23 - but monotonic transformation, the function still works.
39:28 - So you cannot say nothing about the number itself.
39:31 - So the difference between two outcomes is like two units,
39:34 - or 10 units, it doesn't matter.
39:35 - It's only about the ordering that the function imposes in the set.
39:40 - It's interesting that if you impose transitivity and not completeness,
39:45 - you can prove that you are going to get a vector,
39:48 - like a multidimensional utility.
39:52 - So the utility function is going to be a number, a few numbers.
39:56 - And that means that sometimes vectors,
39:59 - the ordering has to be like total dominance.
40:01 - So sometimes the vectors are not going to be comparable.
40:04 - So that comes out of just transitivity.
40:06 - And what completeness gives is that you can collapse
40:10 - those many dimensions into a single one to be at the total order.
40:14 - It's not finite dimensional, is it?
40:19 - Yes, it could be infinite dimensional.
40:21 - I mean, here, yeah, it's not because we're considering tri-excercises.
40:27 - Any questions?
40:28 - So this is pretty simple.
40:31 - I think there is exercises in the...
40:33 - So I put in the Discord, I hope you have access.
40:36 - There is lecture notes of all this content
40:39 - with a bit more details and references, et cetera.
40:42 - At the end of the lecture notes, there are exercises.
40:45 - I think there is an exercise to prove this.
40:47 - And I think there's something about infinite sets.
40:50 - I don't remember. We can check.
40:52 - But then you can prove it.
40:54 - This proof is relatively simple.
40:56 - The proofs that come later are a bit more complicated.
40:59 - So here's where we are.
41:02 - We have two axioms that are reasonable.
41:05 - We might not want to take them, but if we do take them,
41:08 - we get this very concise way to express preferences, which is nice.
41:15 - Now, what happens if we have mixtures of events?
41:18 - Like, for example, what if we have apples
41:21 - or cookies or one half apple, one half cookie?
41:26 - So there's a stochastic thing that I'm opening a box
41:28 - and maybe I have cookies or apples.
41:30 - How do I reason about that?
41:32 - And one question you could ask, imagine I prefer chocolate over apples over...
41:38 - No, I prefer cookies over apples.
41:40 - So chocolate over cookies over apples.
41:42 - Is there a mixture between chocolates and apples
41:47 - so that I'm indifferent to cookies?
41:49 - Like, for example, here, like with the average of x and set that are the extreme.
41:55 - Are they equivalent to set or are they not?
41:58 - Should I... How can I reason about these kind of things?
42:01 - So from the previous framework, we don't know in principle.
42:06 - And the idea is what type of assumptions we can make
42:09 - in order to use the mixture structure into the preference.
42:15 - So what we're going to do now,
42:19 - we're going to extend a bit the framework.
42:21 - So before it was the preference what over sets, over things.
42:26 - Now it's going to be over mixtures.
42:27 - So now we introduce probabilities.
42:29 - So we're going to have the set of things as before,
42:33 - but we're going to have probabilities over that set.
42:36 - So if we have two trajectories,
42:37 - now we also have the possibility of having one trajectory,
42:41 - one half, another trajectory, another half.
42:44 - So we are kind of completing the thing.
42:46 - The previous element still leave in the set
42:48 - because those are the delta functions over that history.
42:52 - But we also have mixtures.
42:53 - So we have more things than before that we have to compare.
42:56 - Does mixing trajectories mean joining them together?
43:01 - Not concatenation is like you flip a coin.
43:03 - And if it lands in one way, you take one trajectory,
43:08 - it goes the other way, you choose the other trajectory.
43:10 - Yes. So it's uncertainty.
43:11 - The classic examples are, do you prefer a million dollars now?
43:15 - Or do you prefer one half, $10 million and one half zero?
43:20 - And then it's risk aversion.
43:21 - Like, are you going to get the bet and risk to get more?
43:24 - Or do you prefer to be sure even if you get less?
43:27 - Your example seems to be about outcomes,
43:29 - but the framework talks about trajectories.
43:32 - How does it fit?
43:35 - But those outcomes are trajectories.
43:36 - Like they are trajectories of length one or zero.
43:40 - Like you could say I get the first action observation
43:44 - and I'm in different direction.
43:45 - I just care about the observation.
43:47 - So that still fits here.
43:50 - Can outcomes be combined, like preferring a flight and a hotel together?
43:56 - Yeah, that's interesting.
43:57 - So the question here is, can we have some notion of compositionality
44:01 - of outcomes and then reasonable preferences of compositionality?
44:06 - Not explicitly.
44:07 - That's a very good question.
44:09 - So the only way you could do it is that there are some outcomes
44:12 - that are actually the composition of other outcomes.
44:15 - But I don't know of actions related with compositionality,
44:19 - but that's a very interesting idea.
44:21 - So the only way you could reason is that they are kind of embedded
44:24 - in the outcomes themselves.
44:26 - But they are not explicitly out.
44:28 - And I haven't thought about actions that could use that algebraic structure.
44:31 - That would be pretty interesting.
44:33 - Thank you.
44:35 - Any other questions?
44:36 - So now we have this expanded set of outcomes
44:38 - and we want to reason about them.
44:40 - And the question is, what type of actions
44:42 - could we take on how preferences relate with mixtures
44:46 - so that something comes out?
44:50 - So the lotaries are these mixtures of delta events.
44:53 - And a short trajectory is the thing.
44:56 - So we spoke about that.
44:57 - We have a mix of lotaries.
44:59 - So if you have one mixture, you can mix two mixtures the way we know.
45:04 - So we're not assuming the next action is fixed.
45:06 - We allow mixed strategies.
45:10 - Yeah, now we're allowing any mixture.
45:13 - It's very, very general.
45:14 - Then you can specify if you want and restrict the set
45:16 - where you have preferences etc.
45:17 - But we're very, very gentle.
45:22 - So there's a setting.
45:23 - So one way of thinking about lotaries is about coin flips.
45:25 - We already discussed.
45:26 - So you flip a coin and depending on that, you get different outcomes.
45:30 - So what are the axioms that we're going to take?
45:32 - And this brings to something called von Neumann-Morgesten result.
45:36 - Somebody mentioned it already.
45:37 - This is the basics of economics.
45:39 - And these are four axioms that will give a structure
45:43 - to a preference over lotaries.
45:45 - So the first axiom we know it already completeness.
45:48 - We know what it is.
45:49 - Second axiom transitivity, we also know it.
45:52 - And we know that from these two axioms, you are getting ordinal utility.
45:57 - So transitivity gives us multi-dimensional utility
46:00 - completeness collapses into a single number.
46:03 - Now we have two more axioms.
46:05 - Third axiom is continuity.
46:09 - That we're going to discuss in detail, but this is a third axiom.
46:12 - And then a fourth axiom independent.
46:14 - So don't worry about the description.
46:18 - The idea here, we had two axiom before.
46:20 - We are adding two more.
46:22 - And out of that, we're going to get some result.
46:25 - What is the result?
46:26 - Is that we're going to have a cardinal utility.
46:30 - So one thing is that before we couldn't reason about
46:34 - these are like two units preferred over the other.
46:36 - Now we can in some way that we're going to discuss.
46:40 - And also, there is a nice relationship between the utility and the expectation operation.
46:46 - So the utility, the function that express our preferences
46:50 - is going to be as expected utility over the basic events.
46:55 - You remember that the setting here is a mixture of underlying basic events.
47:06 - So we're going to define a function over the events.
47:09 - You did a number over every event.
47:11 - And then the preference was here and expectation over that.
47:14 - I got lost on the definition of a lottery.
47:16 - What is delta?
47:19 - Delta is a probability.
47:23 - And this event is going to happen for sure.
47:25 - That is probability is one over that thing and zero over anything else.
47:28 - Yeah, it's a set of numbers that sum up to one.
47:31 - And five runs over all subsets.
47:36 - Over the index that you are mixing.
47:39 - All right, so now we have to do two things.
47:42 - We need to explain properly what are the two new actions.
47:45 - And then explain properly what are the consequences.
47:48 - Could you still get this function for an uncountable set using a countable dense subset?
47:55 - So the first action, the third action, because we have to the third action is continuity.
48:01 - And this has to do with the thing we said before about I prefer chocolate over cookies over apples.
48:07 - And the action says there is a mixture between the two extremes,
48:11 - between the thing I like the most and the thing that I like the least.
48:14 - There is a mixture such that I'm indifferent with respect to the thing in the middle.
48:18 - There is always a mixture.
48:21 - Right, so for example, maybe apples are just in the middle.
48:25 - Sorry, cookies are just in the middle.
48:27 - So then 50-50, maybe cookies are very in towards apples.
48:32 - So the mixture is zero nine, zero one.
48:35 - But there is always a value for which this holds.
48:39 - Is this reasonable?
48:41 - The intuition is that nothing is infinitely better or infinitely worse than something else.
48:46 - And one intuition that I used to think about when this breaks.
48:52 - Imagine, for example, you have this preference that I like chocolate over cookies
48:56 - and I like cookies over Holocaust.
48:59 - Right, so I do.
49:00 - So then the question is, what is the ratio of Holocaust and chocolate
49:05 - that I'm indifferent to cookies?
49:06 - And the answer is nothing.
49:09 - As long as the bad scenario has non-zero probability, I don't like that.
49:13 - So then that breaks continuity.
49:16 - Right, so this is one kind of extreme example.
49:18 - But this is the kind of things that break continuity when you have outcomes
49:22 - that simply are incomparable to each other.
49:25 - What is the consequence of having break-off continuity?
49:31 - This is sort of non-standard, but if you break continuity
49:33 - and you keep the other axioms, you're going to have a utility function.
49:37 - But the utility function is not going to be in the real numbers.
49:40 - It's going to be in the hyper reals that you have,
49:43 - like a copy of the reals here and another copy here.
49:45 - And everything here is larger than the one below.
49:48 - Another way to say the same thing is a lexicographical ordering over vectors.
49:52 - So you have a few dimensions of utility.
49:56 - And the first dimension decides.
49:58 - And if the first dimension don't decide,
50:00 - it's different than you got the second dimension that one decide,
50:03 - and then you go like that.
50:04 - This is also in a multi-agent setting.
50:06 - You can say this is a dictatorship.
50:08 - So the first agent decides, and then the second decides.
50:11 - It's sort of the same idea.
50:13 - This is what happens when you break continuity.
50:16 - Yes, I don't know if I understand the question,
50:18 - but let me go over the notation in detail.
50:21 - So you have these three mixtures.
50:24 - These are mu, nu, and eta are mixtures.
50:28 - I have a preference like that.
50:30 - And the question is, is there a mixture,
50:32 - there's a number between zero and one,
50:34 - such that if I mix the one, the thing I like the most and the least,
50:39 - I'm indifferent to the one.
50:40 - When you say you prefer mu, do you mean over every possible nu?
50:46 - No, no. That's a good question.
50:48 - The question is, when I prefer a lottery over another lottery,
50:51 - lotteries are mixtures over primitive events.
50:55 - So do I mean that I prefer every event
50:58 - than the first lottery is given probability
50:59 - over every event that the second lottery is given probabilities?
51:02 - And the answer is no.
51:06 - The setting here is that we have a preference over mixtures.
51:10 - So before we had a preference over events,
51:13 - now we expand the...
51:15 - I mean, the set of mixtures is also a set.
51:19 - Strictly speaking, we can just apply the second framing.
51:22 - The first framework to kind of a different set.
51:26 - So we are expanding the set over which we have preferences.
51:29 - Now we have direct preference over mixtures.
51:31 - And that means maybe if you give me the choice of having
51:36 - half probability of getting chocolate or getting nothing,
51:39 - versus having a preference over two mixtures.
51:43 - The simplex isn't countable.
51:45 - So does the utility results still apply?
51:48 - Before we were always avoiding the non-countable thing,
51:51 - because it's too confusing.
51:53 - Now we have a partial order over a non-countable thing,
51:56 - because even if X...
51:58 - So again, just to repeat, this is the setting here.
52:06 - So we have X as a set of events, so primitive events.
52:13 - And then we have basically the simplex over this evidence.
52:16 - So all the mixtures.
52:18 - And even if X or H is countable,
52:24 - then there is no guarantee.
52:26 - I mean, in general, the mixture is not going to be countable,
52:29 - because it's a continuous mixture.
52:33 - So now we have a preference over a non-continuous set,
52:37 - and things are going to be fine.
52:39 - This is the result of von Neumann-Morgensen,
52:42 - that we are going to have a utility set.
52:43 - Can you say in plain English what mu,
52:46 - nu and epsilon would be in an example?
52:51 - Yeah, but that's fine, because those are mixtures.
52:53 - I mean, the previous example works,
52:55 - because there are mixtures,
52:56 - although there are trivial mixtures.
52:58 - Right?
52:59 - It's a point of explanation.
53:05 - Wait for the next action, and that will give an answer.
53:08 - The interesting thing was...
53:09 - Yes, yeah, yeah.
53:09 - That's an example that breaks continuity.
53:12 - Yes.
53:14 - Yeah, so the first question was,
53:16 - can you give an example...
53:18 - So the example we're giving here is on events,
53:20 - or on deltas on events,
53:22 - and somebody was asking,
53:24 - can you give an example with proper mixtures
53:26 - that break continuity?
53:27 - And my answer was, I'm going to give one in the next slide.
53:32 - So let's go to the next slide.
53:33 - What is the fourth action?
53:35 - The fourth action is called independence.
53:38 - And here, the setting is,
53:41 - I have two mixtures, I prefer mu over nu,
53:44 - and there is a third mixture.
53:47 - And what we're assuming is,
53:50 - if I mix both things with the same degree,
53:54 - with this third thing,
53:55 - my preference shouldn't change.
53:57 - So I prefer chocolate over cookies.
54:00 - Now I say, what if you have one half chocolate
54:03 - or one half apples,
54:05 - or one half cookies and one half apples?
54:08 - And I should still prefer the first mixture
54:10 - over the second mixture.
54:12 - Right?
54:14 - Also, relatively...
54:15 - This is interesting.
54:16 - This sounds very reasonable,
54:17 - but this is the most discussed axiom.
54:20 - There is a very beautiful post in left-wrong.
54:23 - I think it's cited in the write-up.
54:25 - It's called about the independence axiom.
54:29 - And the argument is that
54:31 - there are good reasons to break independence,
54:32 - and that gives a lot of rationalities
54:34 - instead of a single one.
54:36 - In the same way that in Euclid geometry,
54:38 - you break the parallel axiom
54:39 - and you get non-exhilarion geometry.
54:41 - So this is the one that people usually hit.
54:46 - But it sounds very reasonable.
54:49 - So the independence is what gives the linear averaging.
54:55 - So continuity...
54:56 - If you have continuity,
54:57 - you know that the utility is going to be
54:58 - in the real numbers
54:59 - instead of the hyper-reals
55:00 - or lexicographical weird stuff.
55:03 - Independence is what gives you
55:06 - the global utility is an expected utility.
55:10 - This is what you get from this axiom.
55:13 - And when does it fail?
55:14 - It fails.
55:15 - For example, this is...
55:18 - Imagine that somebody says,
55:21 - do you prefer to have $100 for sure right now
55:24 - or flip a coin and get 250?
55:28 - What would you prefer?
55:30 - So a lot of people prefer 100 over the 250
55:33 - just because of risk aversion.
55:35 - So I prefer to be sure about this.
55:37 - But then I ask a second question.
55:40 - Would you imagine that you have
55:42 - one in a 100 chance of getting $100 for sure?
55:46 - Sorry.
55:46 - One in a 100 chance to get $100
55:49 - versus one in 200 chance of getting 250.
55:52 - And then people flip and say,
55:54 - no, no, no, I go for...
55:55 - And the reason is like,
55:56 - okay, it's super unlikely.
55:57 - So I might take the chance.
56:00 - And this is a mixture
56:01 - in the same way as the axiom before.
56:02 - And this is usually in human experiments,
56:05 - people usually switch from...
56:07 - In the first they go to the safe case
56:10 - and for the second they take more risk.
56:13 - So this is an example
56:14 - where independence is not satisfied.
56:16 - And if independence is not satisfied,
56:19 - the averaging part breaks down.
56:23 - So what do we get?
56:24 - If we assume that our preference
56:26 - over mixtures satisfy these four axioms,
56:29 - we have this von Neumann-Morgesten
56:31 - representation result.
56:32 - This is a big result from von Neumann
56:35 - because he did basically everything, right?
56:39 - And it's highly non-trivial
56:40 - because it is in continuous sets also.
56:42 - So the first result is that
56:45 - we have an existence result.
56:47 - It says you prefer...
56:49 - So again, to recapitulate the setting,
56:52 - we have mixtures
56:54 - and we have a preference over mixtures
56:56 - and that preference satisfy four axioms.
56:59 - Continuity, transitivity,
57:03 - reconcliteness and independence.
57:06 - If it does, then the preference can be...
57:09 - There is a function over the small set x,
57:13 - not the simplex,
57:14 - over the primitive events
57:16 - such that I prefer mixture mu over nu
57:20 - if the expected value of that function over mu
57:23 - is higher than the expected value over nu.
57:27 - And this is the whole
57:28 - expected utility maximization story.
57:31 - So that means agents that have preferences
57:33 - that satisfy the four von Neumann-Morgesten axioms,
57:36 - their preferences can be expressed
57:38 - as if they are maximizing an expected utility.
57:41 - It doesn't mean that they are doing that.
57:43 - This is an important point
57:44 - because I used to hate this result
57:47 - and say, oh, this economy
57:48 - is they want to put money into everything.
57:51 - But they're not saying people are maximizing utility.
57:55 - It means they are as if maximizing utility.
57:59 - So I can express their preferences
58:01 - as if they are doing this,
58:02 - even though the mechanism
58:04 - over which they take choice
58:06 - might be completely different.
58:08 - Right?
58:09 - So this is a first result.
58:11 - The second result is about uniqueness.
58:12 - Like to what degree this utility function is unique,
58:15 - is not unique.
58:18 - And the equivalent class of solutions
58:21 - is up to linear affine transformation.
58:23 - So you can put an offset to the preference,
58:27 - nothing changes
58:28 - because you are just giving the same offset to everything
58:31 - or you can expand the utilities
58:34 - with a non-negative constant.
58:37 - That's also the same.
58:39 - But any non-linear transformation breaks the result.
58:44 - This is one of the reasons to kind of suspect
58:46 - that this is more than ordinal.
58:50 - Right?
58:51 - Because before utility was ordinal,
58:53 - any money to any transformation was fine.
58:55 - Now that is not anymore true
58:57 - because then basically because of continuity,
59:00 - like where the mixtures are, etc, etc.
59:03 - The, to keep the,
59:07 - if you take a non-linear transformation,
59:09 - you still have a function that express your utility,
59:14 - but it's not an expected value anymore.
59:16 - You're breaking the nice relationship
59:18 - with the expectation.
59:21 - Right?
59:21 - So these are the two things we gain
59:23 - from assuming those four axioms.
59:25 - Should we assume the four axioms?
59:27 - Depends on the setting.
59:27 - Maybe you don't.
59:29 - But now we basically know exactly what we lose
59:31 - if we lose any of the four.
59:32 - Right?
59:33 - So if we lose completeness,
59:34 - we have a vector instead of a scalar.
59:36 - If we lose continuity,
59:37 - we have hyper reals or lexicographical.
59:41 - If we lose independence,
59:44 - it's not an expectation anymore.
59:46 - So you can break separate things
59:47 - depending on the setting
59:48 - and you know what you're losing
59:49 - if you're doing it.
59:50 - And if you lose transitivity,
59:52 - you have no utility at all.
59:54 - Question?
59:54 - Yeah.
59:55 - Yeah.
59:55 - Is this theorem separate from the earlier one
59:57 - about ordinal utility?
1:00:00 - Yeah.
1:00:01 - It's a different result.
1:00:02 - And they're proved separately.
1:00:03 - Yes.
1:00:05 - The question was,
1:00:06 - can you...
1:00:09 - Like to what degree the previous result
1:00:10 - and these are the same?
1:00:12 - And to what degree the discussion
1:00:14 - we had before about uncountable sets,
1:00:16 - can you kind of solve it with this result?
1:00:18 - And the answer is,
1:00:19 - you cannot solve it because
1:00:20 - this is uncountable,
1:00:21 - but this is a mixture.
1:00:22 - So it's a very specific structure.
1:00:24 - So things are a little bit different.
1:00:26 - I don't know.
1:00:28 - I haven't thought too much
1:00:28 - about the uncountable extension.
1:00:30 - We can discuss more about it later
1:00:32 - if you're interested.
1:00:32 - But I don't have it in the top of my head.
1:00:35 - Yes?
1:00:36 - What is mu here?
1:00:37 - A trajectory or something like a strategy?
1:00:41 - Mu is a mixture of tri-actories.
1:00:44 - Sorry, sorry, sorry.
1:00:46 - Wait.
1:00:47 - Mu is not a function of x.
1:00:49 - X is...
1:00:50 - The function takes the inputs in x.
1:00:52 - So the tri-actories.
1:00:54 - But not a mixture.
1:00:55 - Yes, yes, yes.
1:00:56 - Yeah.
1:00:57 - Good question.
1:00:57 - So here, mu of x,
1:01:00 - mu is a...
1:01:02 - Yeah, this is a bit of an abuse of notation.
1:01:04 - So mu is a lottery.
1:01:07 - And lotteries are mixtures of
1:01:10 - deltas on fundamental events.
1:01:12 - So we are...
1:01:13 - Yes.
1:01:14 - So we are defining here mu of x
1:01:16 - as the coefficient of that mixture
1:01:19 - to that fundamental event.
1:01:20 - To be scaled.
1:01:22 - Yes, it's a number.
1:01:23 - These are scalar numbers.
1:01:25 - These are also scalar numbers.
1:01:26 - So this is kind of a dot product
1:01:28 - between the two things.
1:01:29 - Yes.
1:01:29 - So mu of x is the weight of that trajectory
1:01:33 - over that mixture.
1:01:34 - Thank you for the...
1:01:35 - For the clarification.
1:01:36 - Any other questions?
1:01:37 - Yes, one more.
1:01:38 - I'm still confused.
1:01:40 - Mu and nu already cover the trajectories.
1:01:43 - So what does the right-hand side add?
1:01:46 - The question is, so mu is a mixture of deltas over x
1:01:52 - and these are the coefficients of that mixture.
1:01:55 - And then you are applying a function
1:01:59 - over each of the fundamental events.
1:02:02 - You're turning them into real numbers.
1:02:04 - In principle, they can be whatever.
1:02:05 - So this is a distribution.
1:02:07 - This is a distribution also.
1:02:09 - Now these are numbers.
1:02:10 - Yes.
1:02:13 - But one way to think about this,
1:02:15 - these are mixtures
1:02:17 - and these are objects that are a bit weird.
1:02:20 - But I have preferences over them.
1:02:22 - And then I map each of these to a number
1:02:25 - via this function.
1:02:27 - So I take the function over the fundamental elements
1:02:30 - and then it has expectations.
1:02:31 - So now I have two numbers.
1:02:33 - And then the preference is even only
1:02:34 - if those two numbers are ordered.
1:02:36 - How do you get a preference over mixtures
1:02:38 - from a preference over trajectories?
1:02:42 - Yeah, you don't derive.
1:02:44 - It's not that you have a preference over trajectories
1:02:46 - and then you magically get a preference over mixtures.
1:02:49 - That would be...
1:02:50 - Yeah, that's an interesting question.
1:02:51 - So the question is, there are kind of two questions
1:02:54 - implicitly here.
1:02:55 - One is, are you saying that...
1:02:58 - Because here we have basic events
1:03:00 - and then we have mixtures.
1:03:01 - First question, if we have preferences
1:03:03 - over the primitive events,
1:03:05 - can we from there infer a preference over mixtures?
1:03:09 - The answer is no.
1:03:11 - The preference over mixture is richer.
1:03:13 - You need to specify it in some way.
1:03:16 - This theorem says if that preference
1:03:19 - satisfied the forexions,
1:03:20 - it can be expressed this way.
1:03:22 - Now the second question was implicitly,
1:03:24 - could we go the other way?
1:03:25 - Could we assume that the preference is of this form
1:03:30 - and then induce a preference over mixtures
1:03:33 - from preferences over underlying events?
1:03:35 - And the answer is yes,
1:03:37 - but it will naturally satisfy the forexions
1:03:39 - because of the construction.
1:03:41 - So this is one way to expand
1:03:43 - kind of a local preference to a global preference over mixtures.
1:03:46 - You can do it in different ways
1:03:47 - that will not satisfy the axioms,
1:03:49 - but that way of doing it will,
1:03:51 - by construction, satisfy the axioms.
1:03:55 - Good.
1:03:57 - So what do we have so far?
1:04:00 - We have some axioms that gives us ordinal utility
1:04:05 - and the same axioms plus two more
1:04:07 - that gives us bin-anum utilities or cardinal utilities.
1:04:12 - So the first one is preserves it.
1:04:17 - So it's weaker, it's only about the ranking.
1:04:20 - Any inner linear transformation works.
1:04:23 - It cannot display meaningful gaps between preferences.
1:04:26 - Like you cannot tell like,
1:04:28 - oh, I like this much, much more than this one.
1:04:31 - You just like it more.
1:04:31 - You cannot express that.
1:04:33 - With the bin-anum utility,
1:04:34 - you can have is a richer description
1:04:38 - because the gaps between preferences mean something.
1:04:41 - And because of that,
1:04:42 - the equivalent class of functions
1:04:44 - that will express the preference is smaller
1:04:45 - because you have to keep the scale.
1:04:48 - Now, to finish,
1:04:51 - they now come back to the time issue.
1:04:54 - And so where's the time
1:04:57 - and how can we put the time back into the story?
1:04:59 - Like what kind of assumptions could we do over time
1:05:01 - so that we take something out of the temporal structure?
1:05:06 - If one ordering fits many utility functions,
1:05:11 - won't each give a different ordering on lotteries?
1:05:15 - It's a linear combination.
1:05:18 - But in principle,
1:05:19 - if a preference over events don't extend
1:05:22 - in a unique way to a preference over lotteries.
1:05:24 - So, and that's exactly why.
1:05:26 - Once you've chosen a utility function,
1:05:29 - doesn't that give a unique extension?
1:05:32 - Yeah, but as long as you assume
1:05:34 - that your utility function in the first place was cardinal,
1:05:37 - that you take very seriously the numbers in the first place.
1:05:40 - Because if you have an ordinal utility over the single event,
1:05:44 - you can take any linear transformation,
1:05:46 - you have the same preference,
1:05:47 - but the numbers change a lot.
1:05:48 - If now you apply the trick to expand this
1:05:51 - to the mixtures,
1:05:52 - the numbers you choose are going to make a big difference.
1:05:56 - So you have to be careful about that.
1:05:57 - You have to choose the right thing to expand,
1:05:58 - because if you do a linear transformation,
1:06:00 - you expand, you're going to get a different preference.
1:06:01 - Yeah.
1:06:02 - Yes.
1:06:03 - If you have an ordinal utility,
1:06:04 - can you transform it like this too?
1:06:08 - I couldn't hear the question.
1:06:10 - Yeah, I'm...
1:06:12 - So, it's the question,
1:06:14 - how can you turn an ordinal utility
1:06:16 - into a cardinal utility?
1:06:18 - What is cardinal utility?
1:06:22 - So, cardinal utility is something that the difference,
1:06:24 - the numerical difference between the value of two events
1:06:28 - means something.
1:06:30 - Like, maybe you have three events,
1:06:31 - and one is zero, the other is one, the other is 10.
1:06:35 - So, when you prefer it over one unit,
1:06:36 - that will be performed by nine units.
1:06:38 - Does that mean something or not?
1:06:40 - For an ordinal utility, that means nothing.
1:06:43 - For a cardinal utility, that means something.
1:06:46 - So, you're going to prefer more...
1:06:47 - There's more difference when you have more units than not.
1:06:51 - So, one way to think about this would be,
1:06:54 - yeah, you can take seriously the units
1:06:56 - of some representation of ordinal utility,
1:06:58 - and then you can kind of treat it as a cardinal utility.
1:07:03 - Now, cardinal utility,
1:07:05 - you can only cache the number difference
1:07:08 - when you have mixtures.
1:07:09 - So, you need to have a mixture setting
1:07:13 - in order to actually use cardinal utilities.
1:07:16 - Now, if you have a richer setting
1:07:19 - with prices and transactions, etc.,
1:07:22 - you could make use of the utility value in other ways.
1:07:26 - But because we are in this very restricted setting,
1:07:28 - the only way in which you can use
1:07:30 - those numbers are with the mixtures.
1:07:34 - Good.
1:07:36 - So, now, how do we use structure, temporal structure,
1:07:41 - and what we're going to do is the following.
1:07:44 - Now, we're going to embrace time.
1:07:46 - So, we have trajectories,
1:07:48 - and we're going to have an operation
1:07:50 - of extending a trajectory.
1:07:52 - So, let's say, remember, t is o, a.
1:07:58 - So, it's an observation and an action.
1:08:00 - So, this operation, t times h,
1:08:03 - means you have a trajectory that now starts with t
1:08:06 - and then continues with h.
1:08:08 - And the question is, how does extending changes the utility?
1:08:15 - So, we're going to define r as the change
1:08:19 - that is produced by extending a trajectory
1:08:22 - by something that happened in the beginning.
1:08:25 - So, h is another trajectory.
1:08:29 - h is a trajectory.
1:08:31 - t is a trajectory of length one.
1:08:34 - And now we're composing them.
1:08:36 - We're concatenating.
1:08:37 - And the question is,
1:08:38 - what is the difference that makes
1:08:40 - by extending this thing by t?
1:08:43 - And the basic question is,
1:08:45 - is that difference local or global?
1:08:48 - This is kind of what we're going to get.
1:08:50 - Like, in principle,
1:08:52 - that difference depends on t and on h.
1:08:56 - Depends on what you're doing now
1:08:57 - and also depends on what will happen later.
1:08:59 - And the action that we're going to bake in
1:09:01 - is to make this independent on h.
1:09:04 - So that the value of a whole trajectory
1:09:08 - is a sum of instantaneous values
1:09:11 - that do not depend on the future.
1:09:13 - And that's what we want.
1:09:15 - Right?
1:09:17 - So, again, we have one transition.
1:09:20 - We have a continuation.
1:09:21 - This trajectory of some length,
1:09:23 - we concatenate.
1:09:24 - We have the whole thing that first happened this,
1:09:26 - then happens that we have the utility of the concatenation.
1:09:29 - We have the utility without the concatenation.
1:09:31 - And we're taking that difference.
1:09:34 - And we're asking what type of assumptions
1:09:36 - could we make such that r depends on t
1:09:38 - and don't depend on h.
1:09:40 - We are ending at the beginning.
1:09:43 - Yes.
1:09:43 - To the front.
1:09:44 - Yes.
1:09:45 - Yeah.
1:09:46 - And the reason,
1:09:46 - the first time I encountered it,
1:09:47 - I found we are like,
1:09:48 - why don't we put t at the end?
1:09:50 - That would be more natural, right?
1:09:51 - But what we want is non-anticipated.
1:09:54 - It's like,
1:09:55 - I want the value of t to depend on t
1:09:56 - and not on what will happen later.
1:09:58 - And that's why we're composing this way.
1:10:00 - So what the condition we're going to assume,
1:10:04 - this is a fifth action,
1:10:06 - is this one.
1:10:08 - We're going to say,
1:10:10 - if I have t fixed
1:10:13 - and I have two continuations,
1:10:14 - I continue it by mu or I continue by mu,
1:10:19 - how these continuations differ from each other.
1:10:22 - And of course they can differ
1:10:23 - because the continuation is different
1:10:24 - and I'm taking the value of the whole thing.
1:10:27 - I'm going to say,
1:10:28 - this is proportional to the value of mu
1:10:32 - and the value of mu.
1:10:35 - Let's say there are trajectories,
1:10:37 - the notation is a bit misleading,
1:10:39 - but let's say there are trajectories
1:10:40 - to make it simple.
1:10:44 - And so this is an axiom.
1:10:48 - And note,
1:10:49 - we are assuming proportionality.
1:10:51 - We're not saying it's exactly the same.
1:10:53 - We're saying it's proportional
1:10:55 - and there is this gamma coefficient.
1:10:58 - So if the gamma is one,
1:10:59 - it means that the...
1:11:02 - So basically we're saying here,
1:11:03 - how much difference it means
1:11:04 - to have the same beginning
1:11:07 - and different ending.
1:11:08 - And we're saying here,
1:11:11 - if gamma is one,
1:11:12 - it means the difference is the same
1:11:14 - if things will happen now.
1:11:16 - So basically it means,
1:11:17 - if things happen later or now,
1:11:19 - the value is sort of the same.
1:11:20 - So gamma once means,
1:11:22 - time do not discount value.
1:11:25 - The value is equivalent
1:11:26 - depending independently of when it happens.
1:11:28 - If gamma is smaller than one,
1:11:31 - it means that future differences
1:11:33 - are dumped in some way.
1:11:36 - And if gamma is zero,
1:11:38 - it means future differences
1:11:39 - don't matter at all.
1:11:42 - And these are choices
1:11:43 - that we will be able to make.
1:11:45 - So this is one.
1:11:46 - And now there's a little slide
1:11:48 - on how this...
1:11:51 - So let's...
1:11:52 - This is the definition of R.
1:11:54 - Now we take R of t, h
1:11:57 - and t, h prime.
1:12:00 - By replacing this by the definition,
1:12:02 - we get this.
1:12:04 - And by the axiom, that is zero.
1:12:06 - And that means that R do not depend on...
1:12:09 - This is zero, so do not depend on h.
1:12:11 - This is just to say,
1:12:12 - how that previous axiom guarantees
1:12:14 - what we wanted,
1:12:15 - meaning R depends on t
1:12:16 - and not in the continuation.
1:12:20 - Now, at this point,
1:12:22 - this axiom, at least for me,
1:12:24 - feels a bit more complicated.
1:12:26 - The others are very like,
1:12:28 - yeah, sure, I understand, simple.
1:12:30 - These are a bit more complicated.
1:12:32 - Two caveats about that before the question.
1:12:34 - The first is,
1:12:35 - Von Neumann-Morgesten was in the 60s.
1:12:37 - It is a very classic result.
1:12:39 - This axiom came a year ago,
1:12:41 - or two ideas ago.
1:12:42 - This is a word from people in DeepMind
1:12:44 - that were wondering,
1:12:45 - what type of extension do we need
1:12:47 - to do to Von Neumann
1:12:48 - in order to get more things out of time.
1:12:52 - So first thing, it is very new.
1:12:54 - And for some reason,
1:12:55 - nobody thought about it before.
1:12:56 - Second point,
1:12:57 - they prove in the paper,
1:12:58 - the references in the notes,
1:13:00 - that this is going to be an if and only if.
1:13:03 - So this axiom works,
1:13:05 - and if it works,
1:13:06 - this axiom holds.
1:13:07 - So there's a necessity
1:13:08 - that makes it a bit less arbitrary.
1:13:12 - Although I agree,
1:13:12 - it's a bit much more complicated
1:13:14 - than the previous ones.
1:13:23 - Yeah, so this is a very good example.
1:13:24 - This is an example
1:13:25 - where this will break.
1:13:27 - So maybe at time t,
1:13:28 - you buy Coca Cola,
1:13:29 - you drink it,
1:13:30 - that gives you happiness.
1:13:31 - But after a year,
1:13:33 - you're broke and you say,
1:13:34 - oh damn, I should have brought Coca Cola.
1:13:36 - So then it kind of fits back.
1:13:39 - So that's an example where this breaks.
1:13:41 - But it just means you shouldn't do this.
1:13:44 - So.
1:13:46 - Works might be considered.
1:13:48 - Yes.
1:13:49 - So basically,
1:13:50 - if you can guarantee this,
1:13:52 - it means that the happiness
1:13:53 - that Coca Cola gives you now
1:13:54 - cannot be overshadowed by the future.
1:13:57 - It's already given.
1:13:59 - And if this is not true,
1:14:01 - optimization is very complicated.
1:14:03 - Because you have to consider
1:14:05 - what will happen later.
1:14:06 - So the whole problem
1:14:07 - becomes very, very complicated.
1:14:09 - And this is an assumption
1:14:10 - that RL will not,
1:14:12 - RL will assume this to be true.
1:14:14 - And that makes everything tractable.
1:14:16 - And I mean,
1:14:17 - it's a good point to think like,
1:14:18 - is this a reasonable assumption?
1:14:20 - Maybe it's not a reasonable assumption.
1:14:24 - So.
1:14:27 - So now under these five axioms,
1:14:31 - we can decompose this utility
1:14:33 - as a local utility
1:14:37 - plus the rest of the value
1:14:40 - times this gamma factor.
1:14:42 - Right?
1:14:46 - And this, the important thing is
1:14:48 - that if we have a trajectory
1:14:49 - given by n interactions,
1:14:52 - we can decompose it in this way.
1:14:56 - So it has a very nice algebraic formula.
1:15:01 - The, the benefit I get from this history
1:15:05 - is a sum of benefits that I get
1:15:07 - from every instant of time.
1:15:10 - The benefit I get now from history
1:15:13 - is everything of that discounted
1:15:15 - from how far in the future
1:15:17 - that will happen.
1:15:18 - Gamma can be one if I don't care
1:15:20 - about the future of the present
1:15:21 - or can be zero if I only care
1:15:22 - about the present and things like that.
1:15:24 - But this is a way of kind of localizing
1:15:27 - the value of a long trajectory
1:15:29 - into things that happen
1:15:31 - Can you repeat the intuition
1:15:32 - for the axiom in words?
1:15:35 - What was the...
1:15:36 - So in my mind, the intuition is that
1:15:40 - I would like this R, sorry,
1:15:43 - I would like this R to be localized in time.
1:15:45 - So I would like this difference to...
1:15:48 - So here I'm defining R to be how different
1:15:51 - is to have this history or this history.
1:15:55 - And so that this history can be expressed as this.
1:15:59 - Or the...
1:16:02 - What I would like is this utility
1:16:04 - to be kind of the sum of local utilities
1:16:07 - happen every time.
1:16:09 - So it's like the composition over time.
1:16:11 - And if I can do that,
1:16:12 - then a lot of optimization avenues open to me.
1:16:15 - And that's what we will discuss
1:16:17 - after too much.
1:16:19 - And it looks a bit weird and complicated.
1:16:21 - Please read the notes.
1:16:22 - Please read the paper if you want.
1:16:24 - It's a very good paper, very well written.
1:16:26 - And what is interesting, as I said,
1:16:28 - is that if you want...
1:16:35 - So this is an important formula, this one.
1:16:39 - So if you want this formula to be true,
1:16:41 - that means the utility of a trajectory
1:16:43 - to be decomposable at this type of sum,
1:16:46 - you can prove this implies the axiom.
1:16:49 - So the axiom is not an arbitrary axiom
1:16:51 - that is sufficient for getting this,
1:16:53 - but it's also necessary.
1:16:55 - So that for me gives strength to that choice.
1:16:58 - Otherwise, you'll be like,
1:16:59 - yeah, that's sort of a weird way of getting it,
1:17:00 - but sure, it works.
1:17:02 - But you can prove also that the other way.
1:17:11 - So we will go very much in depth
1:17:13 - into that point up to the lunch.
1:17:16 - Basically, this allows you to solve the problem.
1:17:19 - And you have a fixed point equation
1:17:20 - and you can prove that optimal policies exist
1:17:23 - and you can find them
1:17:24 - and you find algorithms.
1:17:25 - So this decomposition is what opens the door
1:17:27 - for all kinds of...
1:17:29 - Do RL properly.
1:17:32 - And is what you're saying,
1:17:33 - like you are simplifying decision making,
1:17:36 - you can do optimal decision making step by step.
1:17:38 - That's basically the assumption
1:17:40 - with some Markovianity guarantee.
1:17:42 - I think you can prove that this is optimal
1:17:45 - over anything else,
1:17:46 - but we will discuss that after lunch.
1:17:49 - So let me wrap up.
1:17:51 - Sorry, this took longer than expected,
1:17:52 - but I think the discussion has been good.
1:17:54 - I hope has been useful.
1:17:55 - So let's summarize the lecture.
1:17:58 - So first, we started with a preference.
1:18:01 - This is something that I find very hard
1:18:02 - to fight against.
1:18:04 - How can you say,
1:18:05 - I don't want to use preference,
1:18:06 - this is too restrictive.
1:18:07 - Like it's so general
1:18:08 - that I think it's a good starting point.
1:18:11 - But then we start making assumptions
1:18:12 - and each assumption,
1:18:14 - there are reasons to reject it
1:18:15 - in specific settings.
1:18:17 - But if we can embrace them,
1:18:18 - then we get things out.
1:18:20 - So if we assume completeness
1:18:22 - and transitivity,
1:18:23 - we get ordinal utility.
1:18:25 - So we can express our preference
1:18:26 - in a more compact way
1:18:27 - with this number
1:18:28 - that we're maximizing, etc.
1:18:30 - If we can embrace continuity
1:18:32 - and independence,
1:18:33 - we can express it
1:18:34 - as an expected utility.
1:18:35 - That is a very compact way
1:18:37 - to express preferences
1:18:37 - over an uncontrollable number of things.
1:18:40 - And if we can further assume
1:18:42 - this fit axiom about continuation
1:18:44 - of trajectories and all of that,
1:18:46 - we can furthermore express this preference
1:18:49 - as this local reward functions
1:18:51 - and a discount factor.
1:18:52 - So all of this,
1:18:53 - we are paying money,
1:18:55 - we're embracing assumptions
1:18:56 - and we're getting something out of it.
1:18:59 - And my hope is that
1:19:00 - now you can understand very clearly
1:19:02 - what are you paying
1:19:03 - and what are you getting out.
1:19:05 - And then you can make good choices.
1:19:08 - If you're modeling something
1:19:10 - or you're studying a system,
1:19:11 - is this assumption reasonable?
1:19:12 - So then is this an expected utility maximizer?
1:19:15 - I really don't like that people
1:19:16 - tend to say utility maximizer
1:19:19 - equal rationality.
1:19:21 - I think that's completely nonsense.
1:19:22 - Like it's just a consequence
1:19:24 - of a number of assumptions
1:19:25 - that under some conditions they hold,
1:19:26 - but under some they don't.
1:19:28 - So hopefully now you have a clear picture
1:19:30 - of all these choices that you have.
1:19:34 - And now some thoughts just to wrap up.
1:19:38 - So as we have more and more powerful AI systems,
1:19:41 - are they going to become
1:19:43 - expected utility maximizers or not?
1:19:46 - Now some people can't take it for granted.
1:19:48 - But now that you know exactly,
1:19:51 - so let's say they're going to have preferences.
1:19:54 - That's kind of reasonable.
1:19:55 - Then you can start thinking,
1:19:57 - are the preferences of this super AI systems
1:19:59 - are going to satisfy the four axioms or not?
1:20:02 - Why?
1:20:07 - Usually in AI we tend to train systems
1:20:10 - with reformer learning.
1:20:11 - And reformer learning is basically
1:20:13 - assuming the five axioms here.
1:20:16 - So is that a good idea?
1:20:18 - Is that a desirable thing?
1:20:20 - Or would we want to break
1:20:23 - some of these assumptions for some reasons?
1:20:26 - So instead of giving rewards
1:20:27 - and say optimize this reward,
1:20:30 - every time you're doing that,
1:20:31 - this is sort of interesting.
1:20:32 - Like every time you're training a system,
1:20:33 - this is a reward maximize it.
1:20:34 - You're assuming that the preferences
1:20:36 - that are going to come out
1:20:37 - are going to satisfy these five axioms.
1:20:40 - So is that a desirable thing
1:20:42 - when you build AI systems?
1:20:43 - Or is there reasons to throw away
1:20:46 - some of these assumptions?
1:20:47 - For example,
1:20:50 - would it be a good idea
1:20:51 - to have incompleteness
1:20:52 - between some options?
1:20:55 - Would it be a good idea
1:20:56 - to have non-continuity?
1:20:58 - So to have this thing
1:20:59 - that really hate Holocaust, maybe.
1:21:03 - Because otherwise they are
1:21:04 - trading everything.
1:21:05 - Everything is tradeable
1:21:06 - depending on the mixtures, right?
1:21:10 - Now, RHF, is it providing ordinal utility?
1:21:13 - Is it providing a cardinal utility?
1:21:15 - Or implications of this?
1:21:20 - So these are some thoughts
1:21:23 - in the write-up that is in the Discord.
1:21:26 - At the end of the write-up,
1:21:27 - there are exercises.
1:21:28 - Some exercises in the first part
1:21:30 - are technical.
1:21:32 - And the idea is that
1:21:32 - if you go over the exercises,
1:21:34 - you are going to get
1:21:34 - a deeper understanding
1:21:35 - of all of these ideas.
1:21:36 - So basically, I have walked you
1:21:37 - through these ideas.
1:21:38 - But if you know,
1:21:40 - some of the exercises are proof,
1:21:42 - some of these results,
1:21:43 - with some guidance,
1:21:44 - or see different settings.
1:21:46 - So it's going to give you
1:21:47 - more hands-off experience
1:21:49 - on these ideas.
1:21:50 - Then there is a second set of questions
1:21:51 - that is more open-ended
1:21:53 - of this type of things.
1:21:54 - Like, oh, think about
1:21:55 - how this thing relates to alignment
1:21:57 - and stuff like that.
1:21:58 - So you can choose
1:22:00 - how you want to spend the time
1:22:03 - between this.
1:22:04 - You can either read the notes
1:22:05 - or you can focus on the exercises
1:22:07 - of the first type
1:22:07 - or the second type.
1:22:09 - Up to you.
1:22:11 - So from here,
1:22:11 - we are done with the first lecture,
1:22:13 - which took basically
1:22:14 - much longer than I expected,
1:22:15 - but it was fun.
1:22:44 - Anything from the right of time
1:22:46 - if they can be in proof,
1:22:47 - this, that we know,
1:22:48 - the right of this material,
1:22:50 - the polishing of it,
1:22:51 - and the session.
1:22:53 - So very, very useful.
1:22:56 - And so the plan now,
1:22:58 - what we did in the morning
1:22:59 - is to start from this
1:23:00 - insanely general thing
1:23:02 - that is sort of
1:23:03 - broken-ended with the proof.
1:23:04 - And then we start making
1:23:05 - assumptions and we kind of
1:23:08 - get a better understanding
1:23:09 - on different functions
1:23:11 - led to different work shows,
1:23:12 - specifications,
1:23:13 - and different representations
1:23:15 - of the program.
1:23:16 - So now we are going to
1:23:19 - kind of start from a different angle
1:23:22 - to explain what is
1:23:22 - informed learning,
1:23:23 - how is it worth, etc.
1:23:25 - And we're going to see how
1:23:27 - we're going to embrace
1:23:29 - the implications of the five actions.
1:23:32 - So this is longer
1:23:34 - than if you go to a round
1:23:35 - doing jumps,
1:23:36 - jumps straight into it.
1:23:38 - There will be no discussion
1:23:39 - of what the person says
1:23:40 - or anything like that.
1:23:41 - So now at least
1:23:43 - better perspective on how this
1:23:44 - assumption about that.
1:23:47 - But the main
1:23:50 - one interesting is that
1:23:52 - we're going to propose a problem
1:23:54 - that looks insanely hard
1:23:56 - and we're going to be able to show
1:23:58 - that it can be solved
1:23:59 - and we're going to find algorithms
1:24:01 - because of all these assumptions
1:24:03 - that are making.
1:24:04 - And that's pretty much
1:24:06 - what I'm saying.
1:24:06 - So I expect you have
1:24:19 - the encounter of supervised learning
1:24:21 - in your life.
1:24:22 - Right.
1:24:24 - No, never.
1:24:25 - Well, so the idea of supervised
1:24:27 - learning is that
1:24:27 - you're imitating something.
1:24:29 - Right. So for example,
1:24:30 - your network that has to decide
1:24:32 - when cuts are present in
1:24:34 - an image or not.
1:24:35 - Very important.
1:24:37 - And you get a bunch of examples.
1:24:39 - In this image,
1:24:40 - there's no kind of
1:24:41 - so we got a lot of training samples
1:24:43 - and then eventually you learn
1:24:45 - by any patient.
1:24:46 - So that's what
1:24:47 - supervised learning is
1:24:48 - it also provides because
1:24:49 - you're kind of
1:24:50 - probably not something
1:24:51 - or that you're
1:24:52 - a supervisor.
1:24:53 - Yes. And for this to work,
1:24:55 - you have to have
1:24:56 - a lot of training data.
1:24:57 - So somebody has to go over
1:24:59 - the painful exercise of labeling
1:25:02 - that's on the lack of
1:25:03 - of season has and images.
1:25:07 - Also, the the
1:25:08 - agent has been trained
1:25:10 - in this sort of
1:25:10 - fictitious section of
1:25:12 - item where everything is
1:25:14 - cleared is normal writing
1:25:15 - before the agent goes
1:25:17 - to a real world to try
1:25:18 - anything that people have
1:25:19 - not done before.
1:25:21 - So there is a very distinct
1:25:22 - phase of training
1:25:23 - and then deployment.
1:25:25 - The another characteristic
1:25:26 - is that the data
1:25:27 - that is being used
1:25:28 - of training usually
1:25:29 - independent is I.T.
1:25:30 - So if I have a bunch of
1:25:32 - images, I assume
1:25:33 - images are sampled
1:25:34 - from the same sort
1:25:35 - which are kind of equivalent.
1:25:37 - There's no correlation
1:25:38 - and different experiences.
1:25:39 - It's very important.
1:25:41 - And the other important
1:25:44 - point of possible
1:25:44 - is that
1:25:47 - like everything about
1:25:48 - prediction, you're just
1:25:49 - trying to guess what
1:25:50 - is going to happen.
1:25:51 - You might get it right.
1:25:52 - You might get it wrong.
1:25:53 - But whatever you do,
1:25:59 - whatever you do
1:26:00 - when you are predicting
1:26:01 - is not affecting the environment.
1:26:04 - It is not affecting
1:26:05 - the future of your task.
1:26:07 - So maybe you say,
1:26:08 - oh, I think this is what
1:26:09 - happened or you say
1:26:11 - this is not what's happening.
1:26:12 - And your choice is not
1:26:13 - going to affect
1:26:14 - your next decision.
1:26:17 - And because that you don't
1:26:18 - need to plan ahead.
1:26:19 - You don't need to plan
1:26:20 - at all because planning
1:26:22 - is necessary when there is
1:26:23 - feedback between what
1:26:24 - I'm doing now
1:26:25 - and what I will see
1:26:26 - tomorrow.
1:26:33 - Right.
1:26:33 - Sorry for that.
1:26:34 - Yes.
1:26:36 - Hopefully when we have it yet,
1:26:37 - it will not happen.
1:26:39 - So yeah,
1:26:41 - so this is super important.
1:26:43 - There is a discussion sometimes
1:26:44 - like our pre-trained
1:26:46 - transformers agents
1:26:48 - because they are trying
1:26:48 - to do something.
1:26:49 - They're trying to predict
1:26:50 - and there is a reward.
1:26:51 - There is all right.
1:26:52 - I'm very wrong.
1:26:52 - So in that perspective,
1:26:53 - that kind of agents.
1:26:55 - The key thing is that
1:26:55 - if they get the wrong
1:26:56 - prediction,
1:26:57 - they're not going to affect
1:26:58 - the next task
1:26:59 - that they have to do.
1:27:00 - Like, oh, I got it wrong.
1:27:01 - From like now
1:27:02 - I have a new situation
1:27:03 - to predict.
1:27:04 - Being an agent,
1:27:06 - when they are interacting
1:27:07 - with the environment,
1:27:08 - if you do the wrong turn,
1:27:09 - maybe you will never be able
1:27:11 - to undo it
1:27:11 - and then you are wrong.
1:27:14 - So I actually have
1:27:15 - no consequences
1:27:16 - and because of that,
1:27:17 - sometimes you have to do
1:27:18 - something that is bad today
1:27:19 - but it's great tomorrow.
1:27:21 - And that doesn't
1:27:22 - happen in prediction.
1:27:22 - So that's one of the key
1:27:24 - things that may
1:27:25 - predict the planning.
1:27:27 - The I don't think
1:27:28 - that much more interesting
1:27:29 - with this
1:27:29 - a lot more difficult.
1:27:31 - So this is what
1:27:32 - supervised learning
1:27:33 - is.
1:27:33 - And so that's supervised.
1:27:37 - Now, what is
1:27:38 - very important to learning
1:27:39 - and how is it different
1:27:40 - from the supervised
1:27:41 - learning before
1:27:42 - and then everything gets
1:27:44 - in time.
1:27:46 - So, for example,
1:27:47 - let's say that today
1:27:49 - I do something
1:27:50 - and I get a very hard time.
1:27:52 - In that outcome
1:27:53 - that I get today,
1:27:54 - I did I go because
1:27:55 - what I did today
1:27:56 - or maybe because
1:27:56 - I suddenly did five years ago.
1:27:59 - So the attribution of
1:28:00 - what actually makes
1:28:01 - the difference
1:28:01 - is pretty hard.
1:28:03 - You got things that come with it.
1:28:05 - Another thing that is
1:28:06 - carbon important
1:28:08 - is that there's no ground
1:28:09 - truth in the supervised learning
1:28:12 - in the training data
1:28:13 - there is a ground truth
1:28:13 - but you're trying too much.
1:28:15 - Here you're doing stuff
1:28:17 - and you're doing some stuff
1:28:19 - and you're getting some performance
1:28:20 - and then maybe you can do better.
1:28:22 - Or maybe not,
1:28:23 - but there is no
1:28:25 - after bound on the performance.
1:28:27 - In supervised learning,
1:28:28 - you're going to do better
1:28:28 - on the training.
1:28:30 - Right.
1:28:30 - So if I assume is
1:28:32 - as a level
1:28:33 - of accuracy,
1:28:33 - this discriminating cats,
1:28:35 - you can do better than that
1:28:36 - because the better you can afford
1:28:38 - is to do as well
1:28:39 - as the training data.
1:28:41 - Here you're not trying
1:28:41 - to imitate that training data.
1:28:43 - You're just trying
1:28:43 - to maximize the world.
1:28:45 - For some way in the game
1:28:46 - of go,
1:28:47 - you're trying to be better
1:28:47 - at playing golf.
1:28:49 - And eventually you can become
1:28:50 - better than any human
1:28:51 - that have ever existed.
1:28:53 - So that's one thing
1:28:54 - that is sort of exciting
1:28:55 - but we're not out of bound
1:28:57 - by the quality of the training.
1:28:58 - You just do stuff
1:29:00 - you try to throw
1:29:01 - and eventually you go better.
1:29:03 - That makes it hard
1:29:04 - in the sense that
1:29:05 - how good I can do.
1:29:06 - Making some scenarios
1:29:08 - is not a clear way to help around.
1:29:09 - Like, could I keep going
1:29:11 - infinitely better?
1:29:13 - How do I work to stop that?
1:29:17 - Another thing that is interesting
1:29:18 - in a rattle is a distinction,
1:29:19 - very infinite distinction
1:29:21 - between exploration
1:29:21 - and exploitation.
1:29:23 - So because my actions
1:29:25 - affect the environment,
1:29:27 - sometimes I'm doing something
1:29:28 - that is giving me some reward.
1:29:30 - So I'm kind of performing well.
1:29:31 - I was performing
1:29:32 - so much work before.
1:29:33 - So I kind of did.
1:29:34 - But maybe, you know,
1:29:35 - the graphs in the net were
1:29:37 - so I should do something
1:29:39 - to change them
1:29:40 - so that tomorrow
1:29:41 - I'm going to do it in bed.
1:29:42 - And that's really hard.
1:29:43 - Like how do you know
1:29:45 - if you should stick with what you know
1:29:47 - and exploit what you know
1:29:48 - before you should start
1:29:49 - doing random things
1:29:51 - that look much worse
1:29:52 - and they are much worse
1:29:53 - than what the bad thing
1:29:55 - you could do now.
1:29:56 - But that really leads to
1:29:58 - much better performance
1:29:59 - in the long term.
1:30:01 - How could they do that?
1:30:02 - And that's a very
1:30:04 - daily life situation, right?
1:30:05 - Like imagine like tonight
1:30:07 - you can choose
1:30:07 - all the restaurants in London.
1:30:09 - Like you can choose
1:30:10 - any business from the club.
1:30:11 - And you know that there's a
1:30:12 - special that is full of
1:30:14 - really nice.
1:30:15 - So should you go there every night?
1:30:17 - Not really.
1:30:18 - But I think on your good time.
1:30:19 - But also maybe there is a place
1:30:21 - that you don't know
1:30:22 - that have something even better.
1:30:24 - But in order to find a place
1:30:25 - you have to mess it up
1:30:26 - a lot of times.
1:30:27 - And so are you going to do that?
1:30:29 - But yeah.
1:30:32 - The other interesting distinction
1:30:34 - is that there's no
1:30:36 - serious operation between training
1:30:38 - and the kind of thing you do
1:30:39 - when you're learning
1:30:40 - and when you're deployed
1:30:41 - is the same.
1:30:42 - So that's another thing.
1:30:43 - You're not the kind of
1:30:44 - the kindergarten
1:30:45 - or the ground truth
1:30:46 - and then you go to the world.
1:30:47 - You are in the world in the beginning
1:30:48 - and you try to do
1:30:50 - that in some way in the program.
1:30:53 - Another thing is that
1:30:55 - it's something that will work
1:30:57 - with probably a little bit of
1:30:58 - what they say.
1:30:59 - In the case of maximizing
1:31:01 - not dying,
1:31:02 - the feedback you get
1:31:03 - before you die is very sparse.
1:31:05 - So that kind of problem
1:31:06 - is very difficult.
1:31:08 - So you have this problem
1:31:09 - of sparse rewards
1:31:10 - in some cases
1:31:11 - then you only get very little signals
1:31:14 - on the good stuff.
1:31:15 - And then that makes the problem
1:31:16 - very hard
1:31:17 - and that technique is very difficult.
1:31:19 - But that's another thing
1:31:20 - that also doesn't happen
1:31:22 - in the legal tests.
1:31:24 - Now, one thing that is interesting
1:31:27 - is that when you start thinking
1:31:28 - about the form of learning,
1:31:30 - maybe you would say,
1:31:31 - yeah, it's about agents, right?
1:31:33 - And what are agents
1:31:34 - and how do we build them?
1:31:35 - In the ground,
1:31:36 - it's sort of not so much
1:31:38 - like that in a very strange way.
1:31:40 - How well is form
1:31:41 - is obsessed with environments
1:31:44 - more than agents.
1:31:45 - We do one see later
1:31:47 - in the next slide or so
1:31:49 - we're going to describe environments
1:31:50 - and description is very rich
1:31:52 - has many bottom-up parts
1:31:53 - and the very thorough description
1:31:55 - of environments.
1:31:57 - And then we're going to describe
1:31:58 - the agent on dating site
1:32:00 - like very small.
1:32:02 - And that is sort of a disciplinary bias.
1:32:04 - So we know this field
1:32:06 - has this obsession
1:32:07 - to very much specify the task
1:32:09 - in such a way
1:32:10 - that the description of the agent
1:32:12 - is very, very minimal,
1:32:14 - which is good in a sense,
1:32:15 - but also it will leave
1:32:16 - some very impoverished
1:32:17 - understanding of what an agent is.
1:32:22 - That is,
1:32:24 - they put it later in the chat
1:32:26 - that did some papers
1:32:27 - discussing this thing
1:32:28 - and how like, for example,
1:32:29 - from a mathematical perspective,
1:32:31 - what is an agent like?
1:32:32 - What is the object like?
1:32:33 - What type signature?
1:32:35 - We don't know.
1:32:36 - Partially because the type signature
1:32:39 - of a problem of environment,
1:32:40 - I think we know and this is
1:32:41 - where I'm going to explain next.
1:32:44 - But agents are the descriptions
1:32:47 - that are real beings
1:32:48 - are very impoverished
1:32:49 - and that would be unfair.
1:32:51 - But we both know.
1:32:54 - So environments are fully described.
1:32:56 - The typical canonical description
1:32:57 - is a Markov decision process.
1:32:59 - This is something we were talking about.
1:33:01 - Agents are reflected as a policy.
1:33:05 - How to act even in this situation.
1:33:07 - Is that an agent?
1:33:09 - I don't think so.
1:33:10 - An agent much richer than a policy.
1:33:12 - But in a realm that's it.
1:33:15 - And yeah, we will discuss
1:33:17 - a bit more about that later.
1:33:19 - Another thing that is interesting
1:33:20 - in a realm is dualism.
1:33:24 - Like they call it some kind of
1:33:25 - practitioner agents.
1:33:26 - Like, you know, the car that they have
1:33:28 - to super, they know the mind
1:33:29 - and the body is not being able to
1:33:31 - let it out.
1:33:32 - So it's a bit similar.
1:33:33 - Like the agent is not part
1:33:35 - of the environment.
1:33:36 - The environment is a thing
1:33:37 - that you're trying to control
1:33:39 - and you do things
1:33:40 - and something happens.
1:33:41 - The agent is this decision point
1:33:44 - that is not embodied,
1:33:46 - is floating,
1:33:46 - is a completely different
1:33:48 - type of thing from the environment.
1:33:49 - And that also makes no sense.
1:33:51 - But for example, you cannot talk
1:33:53 - from a self-modifying agent.
1:33:56 - That doesn't feel.
1:33:57 - And we need that, right?
1:33:58 - For 11, because if you have an
1:33:59 - asset thing that you have
1:34:00 - worked like something,
1:34:01 - that already is not a good
1:34:03 - framework for that.
1:34:04 - So there's a number of limitations
1:34:05 - we will discuss on this
1:34:07 - right side.
1:34:08 - But so these are kind of
1:34:09 - weaknesses, but there are a lot
1:34:12 - of good things about working.
1:34:13 - So why is there a part of this?
1:34:16 - Why can't we just fold in
1:34:18 - self-modification into a
1:34:19 - positive action?
1:34:23 - So the question is,
1:34:24 - why can't we just fold in
1:34:25 - self-modification as a action?
1:34:27 - And then so the argument would be
1:34:30 - maybe the state of the
1:34:31 - agent can be part.
1:34:33 - It has a variable
1:34:34 - and then you throw it to the
1:34:35 - environment.
1:34:35 - So you say the environment is
1:34:37 - describing the infrastructure
1:34:38 - of the agent.
1:34:39 - And then an action would be
1:34:41 - modified at the point of
1:34:41 - the environment based
1:34:42 - avoid the agent.
1:34:43 - So I think there's a
1:34:45 - subtle distinction between
1:34:46 - accommodating my fork and
1:34:48 - truly explaining.
1:34:50 - So it can accommodate by force.
1:34:52 - But I feel it's a bit like
1:34:56 - forcing in and you don't
1:34:57 - really see how this is
1:34:58 - different from the experience.
1:35:02 - You end up with the same
1:35:03 - option.
1:35:04 - Which is so they're not
1:35:05 - compiling with the
1:35:07 - formulating.
1:35:08 - Why is it definitely this based?
1:35:11 - So let's say,
1:35:13 - so as I said,
1:35:13 - we're going to focus on
1:35:14 - the requirements and a little
1:35:15 - bit on the
1:35:17 - very little to focus on.
1:35:19 - So how are we describing
1:35:20 - the requirements?
1:35:22 - The requirements are described.
1:35:23 - This is the simplest type of
1:35:25 - environment or also you can
1:35:27 - call it a task.
1:35:29 - And as a market decision
1:35:31 - process, as I said,
1:35:32 - these are very rich.
1:35:33 - There are five objects
1:35:35 - stacked together to describe
1:35:37 - a market decision process.
1:35:39 - So the first,
1:35:40 - these are the five objects here.
1:35:43 - The first two objects are
1:35:46 - so S and A.
1:35:49 - Those are sets.
1:35:50 - These are the sets we spoke
1:35:51 - about in the morning.
1:35:53 - So the same of possible
1:35:55 - states of the environment.
1:35:57 - The set of possible
1:35:58 - actions are there.
1:35:59 - They didn't look okay.
1:36:01 - For finite LPs,
1:36:02 - those sets are finite.
1:36:04 - Everything's simple.
1:36:06 - But yes,
1:36:06 - that's things that they
1:36:08 - need to do states that
1:36:10 - the environment could
1:36:11 - transition to.
1:36:13 - Then we need some dynamics
1:36:15 - for the environment.
1:36:17 - This is a kernel transition
1:36:20 - project that they as
1:36:22 - inputs the state of the
1:36:23 - current state of the environment
1:36:25 - and the current action
1:36:25 - that they are discovering
1:36:27 - and gives the distribution
1:36:29 - for the next state of the
1:36:30 - environment.
1:36:33 - So if the environment is in
1:36:35 - state S and the current
1:36:37 - option is A,
1:36:39 - conditional data probability
1:36:40 - for the next state of the
1:36:41 - environment is S is sub.
1:36:45 - So the next step is
1:36:47 - autodrathal.
1:36:49 - The next step is stochastic.
1:36:52 - And the stochasticity is
1:36:53 - determined by this distribution.
1:36:56 - It could be deterministic
1:36:57 - and then the distribution
1:36:58 - is a delta.
1:36:59 - Is S the same as
1:37:01 - O from this morning?
1:37:03 - What's the question?
1:37:04 - So the question here was,
1:37:05 - is S the same as O in
1:37:07 - the morning?
1:37:08 - Or sort of?
1:37:11 - So in the morning we had,
1:37:13 - as I said,
1:37:14 - we had the actions and
1:37:15 - the observations, right?
1:37:17 - So I mean,
1:37:18 - this is the assumption we're
1:37:19 - going to make here,
1:37:20 - or explicit assumption,
1:37:21 - is that the observation
1:37:22 - accounts for everything.
1:37:24 - The agent observes everything
1:37:26 - that is important to be
1:37:28 - observed so that the
1:37:30 - dynamics of the environment
1:37:31 - are more hot.
1:37:32 - So this is,
1:37:32 - for example,
1:37:33 - you're playing chess.
1:37:34 - You're observing everything
1:37:35 - you need to learn to play
1:37:36 - chess.
1:37:36 - There is no hidden variable
1:37:37 - that's not normal
1:37:39 - for you.
1:37:40 - Or there are other situations
1:37:42 - where this also makes sense.
1:37:43 - Now, if you are a small
1:37:45 - agent in a large environment,
1:37:46 - it's a very un-proxisting
1:37:47 - assumption.
1:37:49 - That means that the core,
1:37:52 - for the dynamics of what
1:37:55 - you see in the observations
1:37:56 - are not going to be more
1:37:57 - proven.
1:37:58 - Then you need an object
1:37:59 - that is a little bit more
1:38:00 - complicated than an NTP.
1:38:02 - Some people are
1:38:03 - O and NTP
1:38:04 - partially observed
1:38:05 - market decision processes,
1:38:06 - which is the same thing,
1:38:07 - a little bit more complicated.
1:38:09 - I don't,
1:38:10 - we are not going to get
1:38:11 - into that,
1:38:11 - but if we understand
1:38:13 - well NTPs,
1:38:14 - then understanding
1:38:15 - one of the pieces is
1:38:16 - a bit of an exception.
1:38:18 - It's a simpler version
1:38:19 - with a strong assumption
1:38:21 - that we are serving
1:38:21 - everything that has matters
1:38:23 - for the current task,
1:38:25 - which gives the,
1:38:28 - which allows us to assume
1:38:29 - that the dynamics are
1:38:30 - more proven in this sense.
1:38:33 - Like everything I need to know
1:38:34 - about the next state
1:38:35 - is given by the previous state
1:38:37 - of the action.
1:38:38 - And the state of the action,
1:38:40 - sorry, the state of the
1:38:41 - environment is something
1:38:42 - that is available
1:38:43 - for the agent when it has
1:38:44 - to take a decision.
1:38:46 - So the agent can see
1:38:47 - the state of the environment
1:38:48 - and based on that
1:38:49 - and decide to do
1:38:50 - A or B also.
1:38:52 - I have three questions.
1:38:54 - The first one I think
1:38:55 - is just an observation.
1:38:57 - It seems T is written
1:39:00 - by slight abuse of notation,
1:39:02 - right, because it should be
1:39:03 - like T as A is a distribution
1:39:08 - picked from Delta S
1:39:11 - that describes this conditional
1:39:13 - probability distribution.
1:39:14 - So it should be T as A
1:39:16 - if you want to be like very
1:39:17 - percent.
1:39:17 - But the other questions are this.
1:39:19 - So when you consider this
1:39:21 - discount function gamma,
1:39:23 - you don't take one.
1:39:26 - So because in case of one
1:39:28 - there is some problem
1:39:30 - and you want to avoid it.
1:39:31 - Yeah, but then so the second question
1:39:34 - was why haven't got here?
1:39:39 - Let me find the other question.
1:39:41 - Yeah, it was going on.
1:39:42 - So we have the T is the component
1:39:45 - that specifies the dynamics
1:39:46 - of the environment,
1:39:47 - how the environment reacts
1:39:48 - to actions.
1:39:50 - And because we are assuming
1:39:52 - full probability
1:39:54 - we only need this distribution.
1:39:56 - We don't need the distribution of
1:39:57 - like the four
1:39:58 - and the four.
1:40:01 - Then we have our world functions
1:40:03 - that for this is a
1:40:06 - remember this is the R
1:40:07 - that we had before.
1:40:08 - Yeah.
1:40:08 - So in the previous session
1:40:09 - R depended on T
1:40:11 - but that was due at O to my S
1:40:13 - not O to my A.
1:40:15 - One observation one action
1:40:16 - here is a little bit more general.
1:40:19 - We are allowing it to depend
1:40:20 - on one state,
1:40:21 - one action on one state.
1:40:22 - That means we are potentially
1:40:24 - allowing you to depend
1:40:25 - not only on the state that I
1:40:27 - depend on the action I do
1:40:28 - but also in my
1:40:29 - transition tool.
1:40:31 - I could throw away that
1:40:32 - second one, but this is
1:40:34 - a bit more than wrong.
1:40:35 - So this is a function that
1:40:37 - if I know where I am,
1:40:39 - what I do,
1:40:39 - then where I avoid,
1:40:40 - that big number that is
1:40:42 - a term I try to optimize.
1:40:45 - And then we have this
1:40:45 - discount factor that is
1:40:47 - the same gamma that we saw
1:40:48 - before.
1:40:50 - And to answer the question now,
1:40:52 - as you can see,
1:40:53 - we are allowing gamma to be 0
1:40:56 - and we're not allowing
1:40:57 - gamma to be 1.
1:40:59 - It's an important reason for that
1:41:00 - but the information will
1:41:01 - come up quickly.
1:41:06 - What do you mean by delta?
1:41:07 - Delta is the distribution,
1:41:09 - the set of distributions
1:41:11 - over the set of events.
1:41:14 - So for every s,
1:41:15 - comma, a, you are signed a distribution.
1:41:18 - See, I guess when gamma is 1,
1:41:20 - then there is no incentive
1:41:21 - for the program to stop.
1:41:23 - Just wrong.
1:41:24 - No, it's a bit more supple.
1:41:27 - So the answer is
1:41:28 - that if it is an operator,
1:41:29 - then it's a contraction
1:41:30 - and if it is a contraction,
1:41:32 - you have a new solution.
1:41:33 - But it will come in the first place.
1:41:36 - Can you make an example
1:41:38 - of this fact that given a state
1:41:41 - of action,
1:41:41 - there is several problem
1:41:44 - or next states,
1:41:47 - because I think in chess,
1:41:48 - though, I think action
1:41:50 - and it's very different.
1:41:52 - So in mind,
1:41:53 - there is a grid world.
1:41:54 - A grid world is like
1:41:55 - you're walking around
1:41:56 - and just come in,
1:41:57 - you're like simple.
1:41:58 - The positions are discrete.
1:42:00 - It's like a case.
1:42:01 - So I can go to the right,
1:42:03 - to the left,
1:42:03 - and different.
1:42:04 - Then imagine that you have
1:42:06 - to go from A to B.
1:42:08 - So in principle,
1:42:09 - the shortest,
1:42:10 - you will take the shortest path
1:42:11 - and the reward is to get it
1:42:13 - through every time you are not
1:42:15 - going to the destination,
1:42:16 - you get randomized.
1:42:18 - So maximizing the work
1:42:19 - means minimizing the small time.
1:42:21 - So you're looking for a short time.
1:42:22 - Now, imagine that the dynamics
1:42:24 - are deterministic.
1:42:25 - So if I go to the left,
1:42:26 - I go to the left,
1:42:27 - then the solution is sufficient.
1:42:31 - So let's say A here,
1:42:32 - B here,
1:42:32 - and they start passing the whole form.
1:42:34 - But the line below
1:42:36 - is sort of a path.
1:42:38 - Fire.
1:42:39 - Do not want to go.
1:42:40 - And let's say now to make
1:42:41 - the problem interesting,
1:42:43 - there is some probability
1:42:44 - that if you decide to go
1:42:45 - to the left,
1:42:46 - or to the left,
1:42:47 - then there's a chance
1:42:48 - that actually you will go
1:42:49 - to this wind,
1:42:51 - or this slippery.
1:42:53 - So then the question is,
1:42:54 - should you risk,
1:42:55 - go to hell,
1:42:56 - or would you like to take
1:42:57 - a detour so that you avoid
1:42:59 - to a fault of fire?
1:43:00 - So this kind of,
1:43:02 - in general,
1:43:03 - distribution in the dictionary
1:43:05 - of ground,
1:43:06 - like there are
1:43:07 - stochasticity,
1:43:07 - noise,
1:43:08 - things that you can't control.
1:43:09 - So even if you do this,
1:43:11 - it's also the data
1:43:12 - more than our burning.
1:43:13 - Expend of factors,
1:43:14 - kind of.
1:43:15 - Okay.
1:43:15 - Expend of factors in general.
1:43:17 - Okay.
1:43:19 - How do you recover?
1:43:20 - Can you recover these
1:43:22 - out of action five
1:43:23 - in the total sector,
1:43:24 - or because it's
1:43:25 - drastic,
1:43:26 - it's not important.
1:43:27 - So this is the question,
1:43:29 - if I can recover
1:43:31 - the dynamics of the environment
1:43:32 - from a trajectory?
1:43:34 - Yeah, from having
1:43:36 - the utility function
1:43:37 - that satisfies its actions
1:43:38 - from one to five
1:43:39 - in the print use.
1:43:42 - So the question is,
1:43:44 - if I have a utility function
1:43:46 - that specifies an ordering
1:43:48 - over calipari's,
1:43:50 - yes,
1:43:50 - and I recover a length of it.
1:43:52 - Yes.
1:44:00 - Yeah, but you can
1:44:01 - receive the images.
1:44:02 - Sorry, what?
1:44:03 - So that is a very good question.
1:44:06 - So the question is,
1:44:07 - how the calipari ordering,
1:44:10 - or preferences,
1:44:11 - related to
1:44:12 - Markov decision puzzles?
1:44:13 - The answer is,
1:44:15 - every MGP establishes
1:44:17 - an ordering over distance.
1:44:20 - So wherever it would be,
1:44:21 - you have an order.
1:44:23 - Now, a more interesting question is,
1:44:25 - what is the equivalent class of MDPs
1:44:27 - that videos and order?
1:44:29 - For example,
1:44:30 - if I change their reward function,
1:44:33 - would I necessarily change
1:44:34 - the ordering?
1:44:35 - Or maybe they're kind of
1:44:36 - getting symmetry,
1:44:37 - they're things that can
1:44:37 - transform the reward
1:44:39 - and actually nothing changes.
1:44:41 - There are actually a few of them.
1:44:42 - This is what it has been doing before.
1:44:45 - There's a way of having a
1:44:47 - sparse rewards program.
1:44:48 - So this thing that you only know
1:44:49 - that you're dead at the end
1:44:50 - and that's too late.
1:44:52 - And there are ways to
1:44:53 - transform the reward function
1:44:54 - so that you get better terms before.
1:44:56 - So you get more signal,
1:44:57 - but the whole ordering
1:44:59 - is still exactly the same.
1:45:00 - This is called reward shaping.
1:45:02 - I mean, there's a whole literature
1:45:04 - and it's very well understood,
1:45:05 - like what are the
1:45:05 - expectations that you can change
1:45:08 - the rewards,
1:45:10 - why are you keeping everything else?
1:45:12 - Now, if you're starting with dynamic,
1:45:13 - that maybe reach,
1:45:16 - yeah, there's something people
1:45:17 - still do.
1:45:21 - I'm a bit confused as of the
1:45:23 - definition of the reward function here.
1:45:24 - Why do you,
1:45:25 - so why are we looking at the future
1:45:28 - when we want the S of now
1:45:32 - and the X of the next action?
1:45:34 - Why not N?
1:45:36 - Can we send that to?
1:45:38 - Yeah, so.
1:45:39 - If you manage that.
1:45:40 - Yes, so the question is
1:45:41 - why the reward function
1:45:43 - only depends on the state now
1:45:45 - and tomorrow and before and after.
1:45:48 - Is that the question?
1:45:49 - Yeah.
1:45:49 - So this is related with
1:45:50 - the assumption from before.
1:45:52 - So if you don't take the fifth
1:45:54 - assumption, the axiom, sorry,
1:45:57 - then you are allowed to have
1:45:58 - rewards depending on everything.
1:46:02 - Then you can guarantee that
1:46:03 - their reward only depends on
1:46:05 - only the present number,
1:46:07 - less, less, less.
1:46:08 - But if you don't take the
1:46:09 - fixed axiom, then actually
1:46:11 - reward loses its meaning,
1:46:12 - because I think its meaning
1:46:14 - is in representations that it gives.
1:46:17 - So the the the
1:46:19 - form trick here is by taking
1:46:21 - an assumption over the utility
1:46:22 - of the story, we can decompose
1:46:24 - the utility as the sum of local rewards.
1:46:27 - And the fact that there were
1:46:28 - only depend on this will
1:46:29 - allow us to find an algorithm
1:46:31 - to solve this problem.
1:46:33 - That will become clear
1:46:34 - in the border of these nodes.
1:46:36 - Like how you can solve this thing.
1:46:38 - Because if you have a general problem
1:46:40 - without the utility being
1:46:41 - the proposal, then that's
1:46:42 - impossible to solve.
1:46:47 - Very simple.
1:46:47 - So the transition function
1:46:48 - makes it that action.
1:46:50 - Yeah.
1:46:50 - And then the transition
1:46:51 - to this is no
1:46:52 - of the anecdotal stuff.
1:46:53 - And this is a final set.
1:46:56 - So we're really transitioning
1:46:57 - which to be
1:46:57 - vulnerability advanced
1:46:58 - functions currently.
1:47:00 - Because the technology
1:47:02 - probability of
1:47:03 - supercomputer probability distribution
1:47:05 - can push forward
1:47:06 - random variable
1:47:07 - for random variable.
1:47:08 - There's nothing.
1:47:08 - There's probably nice functions.
1:47:10 - And we're just transitioning
1:47:11 - actually knows.
1:47:12 - Yes, probably the problem
1:47:13 - measure, right?
1:47:14 - Yes.
1:47:15 - Yeah.
1:47:19 - I still think that
1:47:20 - when gamma is wrong,
1:47:22 - then this utility function
1:47:23 - goes to infinity.
1:47:25 - So it's somehow like
1:47:27 - incentivizing to make
1:47:28 - like infinite loops
1:47:29 - because it only increases.
1:47:31 - Yeah, no question.
1:47:32 - But that was
1:47:35 - And also gamma is here constant.
1:47:37 - Like it doesn't depend.
1:47:39 - Yeah, that's also a good observation.
1:47:41 - In the by the previous assumption,
1:47:43 - assumption,
1:47:44 - actually number five,
1:47:45 - we assume that
1:47:47 - reports are local and
1:47:48 - gamma exists.
1:47:50 - But we're not assuming
1:47:51 - that doesn't mean necessarily
1:47:52 - that gamma has to be
1:47:53 - constant over time.
1:47:55 - So this is a further
1:47:56 - simplification where we can
1:47:57 - hear that gamma is actually
1:47:58 - constant.
1:47:59 - And that is going to be
1:48:01 - useful,
1:48:01 - deported during the next.
1:48:05 - Other questions?
1:48:05 - So
1:48:07 - how do we learn the reward function?
1:48:09 - I mean, the reward function,
1:48:10 - I mean, some kind of
1:48:11 - in what it says in your
1:48:13 - market, market,
1:48:14 - decision,
1:48:14 - success,
1:48:14 - and how do we learn?
1:48:16 - So the word function,
1:48:17 - the question is,
1:48:17 - why is there a reward function?
1:48:18 - How do you come from?
1:48:19 - How to learn the reward function.
1:48:21 - How to learn the
1:48:23 - the reward function.
1:48:24 - So the question is how to learn it.
1:48:27 - Yeah.
1:48:28 - So there are
1:48:29 - there basically two settings.
1:48:31 - One setting where you know
1:48:32 - the reward function or the
1:48:33 - designer of the robot
1:48:35 - know the reward function.
1:48:36 - For example,
1:48:36 - we want to build a system
1:48:38 - that plays at
1:48:39 - our games very well.
1:48:40 - And in that case,
1:48:41 - it's pretty clear that you
1:48:42 - want to maximize the score
1:48:43 - that you're getting in the
1:48:44 - game.
1:48:45 - So the work function is
1:48:46 - kind of hopeless.
1:48:47 - So you don't have to think
1:48:47 - too much about it.
1:48:49 - Now, in most sense,
1:48:51 - the designer knows
1:48:52 - some kind of behavior.
1:48:54 - And then we need to infer
1:48:56 - what is the reward function
1:48:57 - that do generate that behavior.
1:48:59 - Is it well-inversed
1:49:00 - by photolining?
1:49:01 - Like, I'm going to turn
1:49:02 - rewards into behavior.
1:49:04 - Inversed are all
1:49:05 - there's behavior in the words.
1:49:07 - So the way typically
1:49:08 - works in practice is that
1:49:09 - you end up shaping
1:49:10 - some reward by hand
1:49:12 - that you think will
1:49:13 - give rise to the behavior you want.
1:49:15 - But then what happens
1:49:16 - in practice is that very often
1:49:18 - I want the behavior.
1:49:19 - I build that reward.
1:49:20 - I train the system
1:49:21 - to learn the reward.
1:49:22 - And very often this chain
1:49:25 - of things go wrong.
1:49:27 - And then you have a word
1:49:28 - hacking and word hardening
1:49:29 - and a lot of things.
1:49:31 - That actually this chain of events
1:49:33 - that you want your behavior
1:49:35 - to be represented by the behavior
1:49:36 - the robot learns,
1:49:38 - the robot learns something different.
1:49:39 - And then you're very unhappy.
1:49:43 - So if we know the reward function
1:49:45 - and the model is designed
1:49:47 - to generate the parallel
1:49:49 - or dynamic key, right?
1:49:51 - That does, let me translate
1:49:52 - a bit more and that's what we've got.
1:49:55 - So now this is the problem.
1:49:57 - The MDB is the setting,
1:49:59 - the environment is the situation
1:50:01 - that the environment is taking.
1:50:03 - Now the agent in this setting
1:50:04 - is a policy.
1:50:05 - What is a policy?
1:50:07 - A policy is a distribution,
1:50:09 - conditional distribution
1:50:11 - that for a given state,
1:50:13 - so depending on the state word
1:50:15 - handling is,
1:50:16 - gives a distribution or actions.
1:50:19 - So that means,
1:50:21 - and implicitly this means
1:50:22 - what they should do
1:50:24 - in every situation.
1:50:28 - So this is the environment,
1:50:30 - this is the agent.
1:50:32 - And you can see it's very symmetric.
1:50:35 - The agent is like one line
1:50:35 - of the person pulling
1:50:36 - and they aren't much more popular.
1:50:39 - So now the way it works
1:50:41 - in practice is that
1:50:42 - at every time,
1:50:44 - they send it between
1:50:46 - agent and environment.
1:50:47 - So the agent samples
1:50:48 - the distribution of the policy.
1:50:51 - So the environment is in a given state.
1:50:54 - That given state
1:50:55 - gives a distribution of actions.
1:50:57 - The agent samples that distribution,
1:50:59 - generates the actions that it will do.
1:51:00 - It does the action,
1:51:02 - then the environment
1:51:04 - samples its own distribution
1:51:05 - over the noise.
1:51:07 - Given the action that was
1:51:08 - sampled from the policy,
1:51:10 - and that generates the next state
1:51:11 - of the environment
1:51:13 - and the reward that they need
1:51:14 - to get out of that round.
1:51:19 - So this is the way this works.
1:51:21 - For example, an action,
1:51:22 - for example, a state,
1:51:24 - and the reward.
1:51:24 - For example, an action,
1:51:25 - for example, a state.
1:51:28 - Okay, this represent this.
1:51:29 - Like concretely,
1:51:32 - should states be taught
1:51:33 - of as like a bunch
1:51:35 - of different pictures
1:51:36 - and then actions is zero one
1:51:39 - and your reward is one.
1:51:40 - It is a cat and zero is not.
1:51:42 - Is that like the kind of thing?
1:51:44 - Yeah, so the question is,
1:51:45 - if you imagine that the environment
1:51:47 - are images and the action is
1:51:51 - either a cat or not.
1:51:53 - Can we frame supervised learning
1:51:55 - in this side?
1:51:57 - And the answer is yes.
1:52:01 - But the critical thing is that
1:52:03 - when the action is a guess
1:52:04 - that you're making,
1:52:06 - that guess is going
1:52:07 - to instill in the reward.
1:52:08 - Couldn't image classification
1:52:10 - be RL2?
1:52:11 - You make a guess
1:52:12 - and get a reward if it's right.
1:52:16 - But the main problem is that
1:52:17 - in standard supervised learning,
1:52:19 - when you sample the next image,
1:52:21 - that will not depend
1:52:23 - on the previous image
1:52:24 - or in your guess.
1:52:25 - So there is no accumulation of things.
1:52:28 - And because of that,
1:52:34 - you mean if you get the same action,
1:52:35 - the same image
1:52:36 - and you can do it again.
1:52:37 - Well, it will be.
1:52:38 - So I mean, there are different ways
1:52:42 - to turn supervised learning
1:52:43 - a little bit to learn.
1:52:44 - But the key point is that
1:52:45 - the action that you are doing
1:52:47 - at the moment is affecting
1:52:48 - the future state.
1:52:50 - And maybe there are some states
1:52:52 - that give a lot of reward,
1:52:53 - but maybe you can only access them
1:52:55 - if you do 100 actions
1:52:56 - in the right sequence
1:52:57 - only to get them after 100.
1:52:59 - So there is a lot of planning ahead
1:53:01 - that could be useful to do.
1:53:03 - And the planning ahead
1:53:04 - is the thing that doesn't exist
1:53:05 - in supervised learning.
1:53:07 - What's the question?
1:53:15 - The question is,
1:53:16 - if I have now not one agent,
1:53:17 - but multiple agents
1:53:18 - interacting with each other,
1:53:19 - can I model them with an MDP?
1:53:22 - There are different ways to do it.
1:53:24 - It depends a little bit on,
1:53:26 - for example,
1:53:27 - let's say there are two agents.
1:53:28 - And let's say one of the agents,
1:53:30 - I'm one agent,
1:53:31 - and there is another agent,
1:53:32 - and the other agent has a fixed policy.
1:53:36 - So it's fixed
1:53:38 - the way the other agent is playing.
1:53:40 - Then it is an MDP.
1:53:42 - Because basically the agent
1:53:43 - is part of the environment.
1:53:45 - Done.
1:53:46 - So it's the same object.
1:53:47 - The more complicated question is,
1:53:49 - what if the policy
1:53:50 - of the second agent is not fixed?
1:53:52 - So then you could say
1:53:54 - there's an MDP,
1:53:55 - but the action is actually two actions.
1:53:58 - And you have two policies.
1:53:59 - You have one policy
1:54:00 - that generates the first part of the action,
1:54:02 - another policy that generates
1:54:03 - the second part of the action.
1:54:05 - And then you have questions like,
1:54:06 - can these two policies be coordinated?
1:54:09 - And then suddenly you are in game theory.
1:54:12 - Like, can you coordinate?
1:54:13 - Or is it a zero sum game?
1:54:14 - Or a team game?
1:54:15 - Et cetera, et cetera.
1:54:16 - Yes.
1:54:17 - So the question is,
1:54:17 - what now if the environment
1:54:19 - is a lot of other agents?
1:54:21 - So the other agents are my environment.
1:54:23 - Can this work?
1:54:24 - And the answer is the same.
1:54:25 - If the policy of the other
1:54:27 - agents is fixed, yes.
1:54:30 - Or if you can take some kind of
1:54:31 - mint fill approximation
1:54:32 - or something like that,
1:54:32 - then you could model it like this.
1:54:35 - But the more subtle
1:54:37 - and complicated question is,
1:54:38 - what if the,
1:54:40 - let's say, because the assumption
1:54:42 - is that the agent is going to be
1:54:43 - changing the policy over time
1:54:44 - because it's learning.
1:54:45 - And is the other agent
1:54:46 - is going to react to that?
1:54:48 - And that's when things get tricky,
1:54:49 - because maybe I was doing that,
1:54:51 - but now I'm doing this
1:54:52 - and then the agent is realizing,
1:54:53 - oh, this person is not doing that.
1:54:54 - So it should change.
1:54:55 - And then the whole is sort of
1:54:57 - an active environment
1:54:58 - that is reacting to how you change.
1:55:00 - And that's an assumption
1:55:01 - that is a way of this,
1:55:03 - because here the environment
1:55:04 - is stationary, basically.
1:55:06 - It cannot track.
1:55:07 - Just checking, shouldn't that
1:55:09 - RT plus one be a capital R?
1:55:14 - Yes.
1:55:15 - Implicitly here,
1:55:17 - S is a realizations
1:55:18 - and capitals are random variables.
1:55:24 - Or sometimes function,
1:55:25 - there's a bit inconsistency.
1:55:27 - The agent is given the reward too,
1:55:30 - but it only acts on the state.
1:55:32 - So what happens to the reward?
1:55:36 - But it seems that the agent
1:55:37 - only needs S.
1:55:39 - The agent doesn't seem to react to R.
1:55:41 - So what is going on?
1:55:42 - So R is going to,
1:55:44 - what we're going to do now
1:55:45 - is to say the policy pie
1:55:47 - is going to be changing over time.
1:55:50 - And the updating of the policy
1:55:51 - depends on the reward.
1:55:52 - So it's kind of like giving R
1:55:54 - also to the policy.
1:55:56 - Yes.
1:55:57 - So the reward is what guides
1:55:58 - how to improve the policy.
1:56:00 - Because the goal of the agent
1:56:01 - is to maximize reward.
1:56:04 - So this is the way it looks
1:56:06 - graphically.
1:56:06 - So you have the agent,
1:56:07 - the agent does an action,
1:56:09 - the that triggers a reward
1:56:11 - and a state that goes back
1:56:12 - to the agent
1:56:12 - and then the agent decides
1:56:13 - to do another action.
1:56:15 - And so one thing is what they,
1:56:17 - and they're kind of two levels
1:56:18 - for the agent.
1:56:18 - One is what the agent is doing
1:56:19 - at the moment
1:56:20 - and the other one is the policy
1:56:21 - that the agent is following
1:56:23 - at the moment.
1:56:23 - And the learning doesn't happen
1:56:25 - at the level of what actions
1:56:26 - are taken,
1:56:26 - but more what policy is being followed.
1:56:29 - And our rally is about
1:56:30 - improving your policy.
1:56:31 - Is it fair to replace
1:56:32 - pie with pie t
1:56:34 - since the policy changes over time?
1:56:38 - So one way to do this
1:56:39 - would be to say pie is pie t.
1:56:41 - So at different points,
1:56:42 - the distribution pie changes.
1:56:46 - Now, what is what the agent
1:56:47 - is trying to do?
1:56:48 - So we're saying the agent
1:56:49 - is going to change pie
1:56:50 - in order to do better.
1:56:51 - What is to do better?
1:56:53 - What is the goal of data?
1:56:55 - What is their function
1:56:56 - that is being maximized?
1:56:57 - So as we know
1:56:59 - from the assumption before,
1:57:00 - we're going to assume
1:57:01 - that there is this reward
1:57:03 - that you can get one reward now
1:57:06 - and one tomorrow
1:57:07 - and depending on what you will do
1:57:07 - tomorrow, etc, etc.
1:57:09 - So and you have the sum
1:57:11 - of the future rewards
1:57:12 - with this gamma.
1:57:13 - This is what we saw
1:57:14 - at the end of the first session.
1:57:16 - And the problem is,
1:57:17 - if you jump to RL,
1:57:18 - they're going to throw you
1:57:19 - in your face this formula
1:57:20 - and it's like deal with it.
1:57:21 - This is the assumption we're making.
1:57:22 - And at least I,
1:57:23 - when I first encountered
1:57:26 - that, I was not very happy.
1:57:27 - So hopefully the whole action story
1:57:29 - makes you a bit more understand
1:57:31 - where this formula is coming from.
1:57:34 - So this is the one
1:57:34 - we want to maximize.
1:57:36 - Now, this is a random variable
1:57:38 - in principle, right?
1:57:40 - Because maybe you know
1:57:41 - the state where you are.
1:57:42 - Maybe you know the action
1:57:43 - that you will do,
1:57:44 - but that will trigger
1:57:45 - a future state of the environment
1:57:46 - that might be stochastic.
1:57:48 - And maybe your future action
1:57:50 - is stochastic.
1:57:51 - So the rewards of the future
1:57:52 - are completely random.
1:57:54 - And how can you
1:57:55 - maximize today this random variable?
1:57:57 - Then you kind of do that.
1:57:58 - You have to maximize some property
1:58:00 - of the random variable.
1:58:01 - So J is a random variable.
1:58:03 - There's a mean,
1:58:04 - there's a distribution, etc.
1:58:06 - So the standard choice
1:58:07 - in reformer learning
1:58:08 - is to maximize the expectation.
1:58:11 - Why? Why not?
1:58:13 - Like you could maximize the variance or no,
1:58:16 - but people typically maximize
1:58:18 - the expectation.
1:58:19 - There's a whole thing
1:58:19 - called distributional RL
1:58:21 - where they do things
1:58:22 - with the whole distribution of J
1:58:24 - instead of just the first moment.
1:58:26 - But this is the standard approach.
1:58:32 - So this is the problem.
1:58:33 - How to find the policy
1:58:35 - that will give
1:58:36 - the maximum expectation of J?
1:58:41 - And that sounds very hard
1:58:43 - because you are taking
1:58:45 - an infinite number of random variables
1:58:47 - and taking the expectation.
1:58:49 - So even calculating the expectation
1:58:52 - for a given policy
1:58:53 - sounds very difficult.
1:58:54 - And also,
1:58:56 - this is very important,
1:58:57 - the distribution of J depends on pi.
1:59:00 - If I change pi,
1:59:01 - the whole distribution of J changes also.
1:59:04 - And that's the thing you are maximizing.
1:59:06 - So the mean value will change
1:59:08 - because the distribution is changing.
1:59:09 - So how on earth are you going to
1:59:11 - play with the policy?
1:59:13 - And how can you anticipate the effect
1:59:15 - that the policy will have in J
1:59:17 - in this infinite sum
1:59:19 - so that you can find the best policy
1:59:21 - that gives the maximum expectation of J?
1:59:24 - At least for me,
1:59:24 - that sounds like a really, really hard task.
1:59:27 - Now, what are the assumptions we have
1:59:29 - in order to make MDPs nice?
1:59:31 - One is stationarity.
1:59:33 - So in principle,
1:59:36 - we could put a sub t here
1:59:39 - and say this is Markov
1:59:40 - but non-homogeneous, right?
1:59:42 - But people say, no, that's so complicated.
1:59:44 - So we're going to make it stationary
1:59:46 - because that's already hard.
1:59:48 - So t doesn't change over time.
1:59:50 - Also, we are assuming that
1:59:51 - the one-step transition is enough.
1:59:57 - So it's Markovian.
1:59:58 - We don't need to keep in memory
2:00:00 - longer dependencies.
2:00:02 - So Markovianity, we are assuming.
2:00:04 - We are also assuming
2:00:05 - that the policies are Markovian, right?
2:00:07 - Because we could assume
2:00:08 - that the current action
2:00:09 - depends on the whole history
2:00:10 - or just say, no, forget about that.
2:00:13 - And the fourth is what is called
2:00:16 - the reward hypothesis.
2:00:17 - This is interesting.
2:00:19 - It says, all that we mean
2:00:22 - by goals and purposes
2:00:23 - can be well thought
2:00:24 - as the maximization of expected value
2:00:26 - of the cumulative sum
2:00:27 - of a received scalar signal.
2:00:29 - This is written by Rich Sutton.
2:00:31 - I don't know if you know
2:00:32 - Sutton.
2:00:33 - Sutton is the god of
2:00:37 - Turing Award a few years ago.
2:00:40 - And this reward hypothesis
2:00:42 - is basically saying
2:00:43 - everything you could want
2:00:44 - to model about goals
2:00:46 - can be modeled with rewards.
2:00:49 - And this is going to be
2:00:50 - for those.
2:00:51 - And now you know exactly
2:00:51 - the assumptions that are made
2:00:53 - in order to do this.
2:00:55 - So you could disagree
2:00:56 - and say, no, no, no, no, no.
2:00:57 - Actually, the goals I want to consider
2:00:59 - don't satisfy the five axioms
2:01:00 - of these breaks.
2:01:02 - And there's a big debate
2:01:03 - in the field about
2:01:04 - is this a good hypothesis?
2:01:05 - Is not.
2:01:06 - So at face value is obviously
2:01:08 - not true, right?
2:01:09 - But maybe you can accommodate things
2:01:11 - in order to make it work
2:01:12 - and big discussion about this.
2:01:16 - Now, how do we solve this?
2:01:19 - Like, these are the kind of things
2:01:20 - I think if you put me in an island
2:01:22 - for 40 years with food
2:01:24 - and with some paper
2:01:25 - and you tell me solve this,
2:01:26 - I don't think I would ever do it.
2:01:28 - For me, it sounds hopeless.
2:01:30 - And there is a solution
2:01:31 - which I find quite remarkable.
2:01:33 - So why?
2:01:34 - How do we do this?
2:01:36 - The first step to solve MDPs
2:01:38 - is to define something
2:01:39 - called value functions.
2:01:41 - So, so far we have talked
2:01:42 - about preferences,
2:01:44 - about utilities,
2:01:46 - about rewards.
2:01:48 - And I have been using
2:01:48 - the term value
2:01:50 - in an informal way.
2:01:51 - This is the formal definition
2:01:52 - of value in brain form learning,
2:01:55 - very specific,
2:01:57 - is the idea is to say
2:01:58 - which states are more valuable
2:02:00 - or less valuable.
2:02:02 - And the way you define this is
2:02:05 - so we care about j,
2:02:07 - but we are lazy,
2:02:08 - so we care only about the mean of j,
2:02:09 - we don't care about the variance.
2:02:10 - So we care about the expectation of j.
2:02:12 - And we're going to take
2:02:13 - the expectation of j condition
2:02:15 - on the current state of the world.
2:02:17 - So the value function tells us
2:02:21 - if you're in state S
2:02:23 - and if you're following policy pi,
2:02:26 - what is the expected future
2:02:28 - reward you're going to get?
2:02:29 - Let's expect it,
2:02:31 - discounted sum of future rewards.
2:02:34 - This j thing.
2:02:36 - So if we have a policy,
2:02:38 - if somebody gives me a policy
2:02:40 - and there is an MDP,
2:02:42 - it's very hard to tell
2:02:43 - is this a good policy,
2:02:44 - is this a bad policy?
2:02:46 - So a good way to characterize
2:02:47 - a policy is to calculate this function
2:02:50 - for every state of the MDP.
2:02:53 - And that will tell us how much money
2:02:54 - we get out of the MDP
2:02:56 - if we play the game following this policy.
2:02:59 - So a good policy will have higher values,
2:03:01 - a bad policy will have lower values.
2:03:03 - If you have two policies
2:03:04 - and one value function dominates
2:03:06 - the other value function,
2:03:08 - you can say this policy is better than that.
2:03:10 - Usually they are crossing
2:03:12 - and then you cannot tell.
2:03:13 - But if it happens
2:03:14 - that the value functions are dominated,
2:03:17 - there are absolutely no reason to prefer
2:03:19 - the policy that is being dominated
2:03:21 - over the policy that dominates.
2:03:23 - To make it rigorous,
2:03:25 - shouldn't it be pi zero,
2:03:26 - the initial policy?
2:03:29 - No, because the assumption is
2:03:31 - that you are playing
2:03:32 - with the same policy over time.
2:03:34 - Yes, yeah, I didn't say that.
2:03:35 - So the confusion was that
2:03:40 - you have a policy
2:03:41 - and you are playing repetitively
2:03:43 - with the same policy.
2:03:45 - So not only now,
2:03:46 - but the t plus one,
2:03:47 - t plus until infinity.
2:03:49 - And the question is,
2:03:50 - what is the expected discounted future award
2:03:53 - if you keep playing with that policy indefinitely?
2:03:56 - So the value function is saying
2:03:59 - you're going to get a function,
2:04:00 - you get a number per state.
2:04:02 - And then if you can choose
2:04:03 - where a state to be,
2:04:04 - you would choose to be
2:04:05 - in the state with highest value.
2:04:07 - Because if you start there,
2:04:08 - that's the best,
2:04:09 - you have the best possible future.
2:04:12 - So that's one interpretation.
2:04:13 - That interpretation is like a profile
2:04:15 - of how good the policy is.
2:04:17 - And it's a very useful way
2:04:18 - to compare policies.
2:04:19 - Because without value function,
2:04:21 - it's really hard to know
2:04:22 - which policy is more favorable.
2:04:23 - But if you have the value function,
2:04:24 - you can completely compare.
2:04:27 - And with this,
2:04:29 - you can already start asking,
2:04:31 - can I solve the MDP?
2:04:33 - What does it mean to solve an MDP?
2:04:35 - To solve an MDP means to find a policy
2:04:38 - such that the value function
2:04:40 - is going to be higher
2:04:41 - than any other value function
2:04:42 - of any other policy.
2:04:44 - That means for any policy you can come,
2:04:47 - the value function will be dominated
2:04:49 - by the value function
2:04:50 - as this optimal policy.
2:04:53 - Okay, so that's a definition
2:04:54 - of how to solve an MDP.
2:04:57 - So natural question,
2:04:58 - can you, does every MDP
2:05:00 - has a solution?
2:05:01 - Is there always an optimal policy
2:05:03 - such that if I play,
2:05:04 - no other policy performs better?
2:05:06 - Or is it incomparable?
2:05:07 - Is this differential game theory?
2:05:10 - No, this is easier.
2:05:13 - And the answer is yes,
2:05:15 - if the gamma is smaller than well.
2:05:18 - We're going to see this in a bit.
2:05:20 - But it is very surprising
2:05:21 - that you can prove mathematically
2:05:22 - there is always an optimal policy
2:05:24 - that dominates every other policy
2:05:25 - in the sense that
2:05:26 - has higher values than the other one.
2:05:28 - And this comes all from the assumptions
2:05:31 - and the structure of the reward function.
2:05:34 - So, and to do progress
2:05:39 - with this problem
2:05:40 - of how do we solve this MDP story,
2:05:42 - we need two things.
2:05:43 - One is we would like to be able
2:05:45 - to prove that solutions exist
2:05:46 - and then we would like
2:05:47 - to find algorithms
2:05:48 - to find the solutions.
2:05:50 - Because one thing is to know exists
2:05:51 - but the other thing
2:05:52 - is to be able to compute them.
2:05:54 - For doing the two things,
2:05:55 - the key thing is something
2:05:57 - called the Bellman equation.
2:05:58 - The Bellman equation is an equation
2:06:00 - that is at the heart of reformer learning
2:06:03 - and everything comes from here.
2:06:06 - So what is the idea?
2:06:08 - We have j,
2:06:09 - we know the definition of j
2:06:11 - and because the gamma is constant
2:06:15 - and because of the form
2:06:16 - there is some kind of recurrence relationship.
2:06:19 - There is a consistency relationship.
2:06:22 - So j at time t plus 1
2:06:24 - has to be equal to this one
2:06:26 - plus this one with this gamma.
2:06:28 - There's some kind of sub-similarity
2:06:31 - and this is absolutely dependent
2:06:33 - on the specific shape of j.
2:06:36 - And everything will come out of this.
2:06:39 - So now we define values like this
2:06:43 - and we can apply this equality
2:06:46 - and now we have
2:06:48 - the same type of recurrence for values.
2:06:52 - So is there one more equality?
2:06:54 - Yes.
2:06:55 - So if you take the definition,
2:06:57 - you plug here this
2:06:59 - and then you do basic arithmetics
2:07:01 - you're going to find an expression
2:07:04 - for the value
2:07:05 - in terms of rewards and value.
2:07:08 - In axiom 5 this went forwards
2:07:10 - but here gt depends on t plus 1.
2:07:13 - Isn't that backwards?
2:07:15 - Yes.
2:07:16 - So the thing is that
2:07:17 - by assuming stationarity
2:07:21 - this value here
2:07:22 - is the...
2:07:23 - this is also going forward.
2:07:25 - So the value here
2:07:27 - is the value in principle
2:07:28 - the value at the next time point.
2:07:30 - But because we are assuming stationarity
2:07:32 - we can replace this
2:07:33 - with the same function.
2:07:35 - So by assuming stationarity
2:07:37 - we find an expression of v
2:07:40 - in terms of v.
2:07:41 - The stationarity come for free
2:07:42 - from the mark of assumption.
2:07:45 - No, no, it's an assumption.
2:07:47 - It's an assumption you have to make.
2:07:50 - So the key point of this formula
2:07:52 - is to say there is an expression of v
2:07:53 - in terms of v.
2:07:55 - And by magic of bootstrapping
2:07:59 - only by knowing the reward
2:08:01 - and knowing this relationship
2:08:02 - you can calculate the v,
2:08:04 - the v function.
2:08:05 - So this is a self-referential equation
2:08:08 - and there is going to be
2:08:09 - one function that satisfies this thing.
2:08:11 - It's a consistency, self-consistency property.
2:08:14 - And we're going to be able...
2:08:16 - If we know only r...
2:08:18 - Well, we need to know r, t, pi, and gamma.
2:08:25 - If we know all of those things
2:08:26 - and in theory we do know
2:08:28 - there is a way to do
2:08:29 - some numerical iteration
2:08:31 - until you get a fixed point.
2:08:33 - So basically you can have an operator
2:08:35 - that you say,
2:08:37 - okay, v is whatever it is
2:08:39 - and you start applying this formula.
2:08:42 - And I'll explain it in a couple of slides.
2:08:43 - But there is a way to do numerical iteration
2:08:45 - until you get something that is stable.
2:08:48 - And it's self-consistent
2:08:49 - so it's satisfying this equation
2:08:51 - and then you say that's v.
2:08:53 - So this gives you an incredible trick
2:08:55 - to calculate v
2:08:56 - out of this self-consistency property.
2:09:01 - Now, so this is the Bellman equation.
2:09:04 - It looks a bit ugly
2:09:05 - but it's actually very pretty, I think.
2:09:08 - So again, the key thing about the Bellman
2:09:10 - is this is the value at state s
2:09:13 - for the policy pi.
2:09:15 - And the key thing is that
2:09:16 - this expression appears again here.
2:09:20 - So the thing is talking about itself.
2:09:22 - So it's a function that has to satisfy
2:09:24 - a property of self-consistency
2:09:27 - and then it so happens that
2:09:28 - that's the only thing.
2:09:30 - I don't know if we will prove
2:09:32 - but you can prove this is
2:09:33 - the solution of a fixed point equation.
2:09:36 - So there's a contraction mapping
2:09:38 - and this is the only fixed point
2:09:39 - that satisfy the contraction.
2:09:40 - And that's the way you can prove
2:09:41 - is unique and you can find it.
2:09:43 - Isn't the policy deterministic
2:09:45 - in the optimal case?
2:09:49 - We haven't got to that point.
2:09:50 - So we're not optimizing nothing yet.
2:09:52 - What we're doing now is
2:09:54 - for a given pi for a given policy,
2:09:57 - we would like to evaluate
2:09:58 - how good or bad it is.
2:09:59 - And for that,
2:10:00 - we want to compute the value function.
2:10:02 - So the value function
2:10:04 - looked like something impossible to calculate
2:10:06 - because it's an expectation
2:10:07 - of an infinite sum of future random variables.
2:10:09 - Now we sort of know a way to calculate it.
2:10:12 - I haven't given you the algorithm
2:10:13 - but from here you can derive
2:10:14 - directly algorithms to compute
2:10:16 - the value for a given pi.
2:10:18 - And that we will use to do an optimization.
2:10:22 - But we haven't done the optimization yet.
2:10:23 - So things to note,
2:10:26 - you can think of the right hand side
2:10:29 - as an operator applied over B.
2:10:33 - Right?
2:10:33 - Like a functional operator
2:10:35 - to take a function
2:10:36 - and give you another function.
2:10:37 - That operator is linear,
2:10:40 - which is good.
2:10:40 - So this is a set of linear equations.
2:10:44 - We can solve this.
2:10:47 - There are different techniques
2:10:48 - to solve this set of linear equations.
2:10:50 - But you can,
2:10:51 - I mean, especially the MDP is finite.
2:10:53 - This is relatively easy to solve.
2:10:55 - But we can find the value functions.
2:10:58 - And this going from pi to B
2:11:02 - is called policy evaluation.
2:11:04 - You have a policy,
2:11:04 - you want to evaluate how good it is.
2:11:06 - This is the way you do it.
2:11:09 - For as an,
2:11:12 - let's take an example of a value function
2:11:14 - just to make things a bit more concrete.
2:11:17 - This is an MDP with three states.
2:11:20 - So we start here
2:11:22 - and then you have these two other states.
2:11:24 - There are two actions.
2:11:26 - Whenever you are here,
2:11:28 - if you act with this action,
2:11:30 - you move to here with certainty.
2:11:33 - Whenever you're here,
2:11:34 - you apply the other action,
2:11:35 - you apply here,
2:11:36 - you go here with certainty.
2:11:38 - And if you're here,
2:11:39 - any action you do, you come back.
2:11:41 - When you're here,
2:11:41 - any action you do, you come back.
2:11:44 - Pretty simple.
2:11:45 - Now the question is,
2:11:47 - what is the best action to do at state S0?
2:11:53 - Should you go to there?
2:11:54 - Because that's the only action
2:11:55 - that makes a difference, right?
2:11:56 - So to solve the MDP
2:11:57 - is to decide what should I do in time zero?
2:12:01 - That's the only decision to be made.
2:12:02 - So what do you think?
2:12:04 - Yes.
2:12:05 - This one.
2:12:07 - So this silly exercise
2:12:09 - is just to contrast
2:12:11 - present reward with future reward, right?
2:12:13 - Because in this path,
2:12:14 - you get reward now
2:12:15 - and you don't get then.
2:12:17 - Here you don't get now,
2:12:18 - but you get after.
2:12:19 - So there is a bit of planning to do
2:12:21 - and the planning would be related
2:12:23 - with how much discounting you are applying.
2:12:27 - And easy to prove.
2:12:30 - If gamma is one half,
2:12:31 - you're indifferent.
2:12:33 - And if it's one side,
2:12:34 - you prefer one action.
2:12:34 - If in the other side,
2:12:35 - you prefer the other action.
2:12:37 - In this sense,
2:12:38 - gamma can also be interpreted
2:12:39 - as how forward looking the planning is
2:12:43 - how much forward looking the agent is.
2:12:45 - How much importance it gives
2:12:47 - on long term rewards
2:12:48 - versus short term rewards.
2:12:50 - If you have gamma equal to zero,
2:12:52 - is an agent that is maximizing the present.
2:12:55 - And I tend to think of this
2:12:57 - as drug addiction.
2:12:57 - Like if you like drugs
2:12:59 - and you don't care about tomorrow,
2:13:00 - you do the thing you want to do now,
2:13:01 - you there are no consequences.
2:13:03 - In the other extreme,
2:13:04 - like you can care.
2:13:05 - I do, I just care on the long term
2:13:07 - and today doesn't matter.
2:13:09 - So some religious people
2:13:10 - are a bit like that.
2:13:10 - Like they are very,
2:13:13 - don't spend money
2:13:13 - because when I retired,
2:13:16 - this is the kind of things
2:13:17 - you can model with gamma.
2:13:20 - Now, we know now how to,
2:13:24 - for a given policy,
2:13:24 - how to evaluate it.
2:13:27 - This is the type of way
2:13:28 - you will solve an MDP
2:13:29 - if you can solve it by hand,
2:13:31 - by looking at it
2:13:32 - and thinking about it.
2:13:34 - What now if I have a big MDP
2:13:35 - with 100 states
2:13:36 - and we know how to evaluate
2:13:38 - every possible policy
2:13:39 - we could think of,
2:13:40 - but the solution is obviously not
2:13:43 - enumerate every possible policy,
2:13:44 - evaluate each of them
2:13:45 - and check manually.
2:13:46 - There should be a nice algorithm
2:13:48 - to compute the optimal policy quicker.
2:13:51 - So for that,
2:13:52 - there is another development equation.
2:13:54 - What if the number of states
2:13:55 - is infinite
2:13:56 - or too big to evaluate the policy?
2:14:00 - There are optimal policies
2:14:01 - even for continuous spaces.
2:14:04 - Yeah, no, I think there are
2:14:05 - some things you have to take.
2:14:09 - There are a lot of cases where,
2:14:11 - like for example,
2:14:12 - if you have a robot
2:14:13 - and you're trying to,
2:14:15 - typical thing you want,
2:14:16 - I don't know if you saw the
2:14:17 - Robot Olympics,
2:14:18 - the robot running very fast,
2:14:19 - then your robot function too
2:14:21 - is to go quickly, right?
2:14:22 - And then the space
2:14:23 - of things you're optimizing
2:14:24 - is all the actions
2:14:26 - that all the limbs could do.
2:14:27 - So that's high dimensional
2:14:28 - and continuous.
2:14:30 - So then you cannot apply
2:14:31 - this naive Bellman equation approach.
2:14:34 - But there are a lot of
2:14:36 - all reform and learning
2:14:37 - from the engineering side
2:14:38 - is how to do that.
2:14:40 - And it's all based on this anyway.
2:14:42 - So this is the foundation
2:14:43 - of everything and then the rest
2:14:45 - is like engineering tricks
2:14:46 - to work around continuous spaces
2:14:48 - or high dimensions,
2:14:49 - etc, etc.
2:14:51 - It's actually some basic.
2:14:53 - Yeah, but I mean,
2:14:57 - one thing is theoretically,
2:14:58 - how can you, for example,
2:14:59 - prove that in a continuous space
2:15:01 - you still have a unique optimal,
2:15:02 - etc, etc.
2:15:03 - But the other is also algorithmically,
2:15:06 - because I show here
2:15:10 - that if you want to compute
2:15:11 - the value function for a policy,
2:15:13 - you just do some linear algebra.
2:15:15 - That doesn't work for continuous states.
2:15:18 - For that you need to do something different.
2:15:20 - But I'll show some algorithms.
2:15:23 - So what is the,
2:15:24 - how do you find the best policy?
2:15:27 - So we said before,
2:15:29 - a policy is better than other
2:15:30 - if the value function is always larger.
2:15:32 - This is the criterion to compare two policies.
2:15:36 - A policy is optimal
2:15:38 - if it's better than any other policy.
2:15:41 - And the theorem is,
2:15:43 - if you simply take the maximum
2:15:45 - over every possible policy,
2:15:48 - over every possible value,
2:15:50 - so you take the value function
2:15:51 - and you optimize over by,
2:15:53 - you will get some function.
2:15:55 - The statement is,
2:15:56 - that function is the value function
2:15:58 - of some policy.
2:15:59 - And that policy is,
2:16:01 - this is called the B-star.
2:16:03 - And Bédisa-Pietz-Star policy
2:16:05 - that gives this as a value function.
2:16:08 - This is a super non-trivial theorem.
2:16:11 - We are not going to prove it.
2:16:13 - But this is a fact.
2:16:15 - And I would say a very surprising fact there.
2:16:18 - It's very amazing that
2:16:20 - every MDP has an optimal policy that...
2:16:23 - Couldn't there be strange games
2:16:24 - where the policies just can't be compared?
2:16:27 - Uncomparable.
2:16:28 - And this is better for this,
2:16:29 - better for that.
2:16:30 - There's no way to win over everything.
2:16:32 - But for MDPs,
2:16:33 - with finite states,
2:16:34 - absolutely always optimal policy.
2:16:35 - Yes.
2:16:36 - How common are optimal policies?
2:16:40 - Common in what sense?
2:16:41 - The question is,
2:16:42 - how common are optimal policies?
2:16:44 - If I pick a random policy,
2:16:45 - how likely that policy will be optimal?
2:16:48 - Yeah, measure zero.
2:16:50 - So very unlikely to get it.
2:16:53 - So under some conditions,
2:16:56 - there is a single optimal policy,
2:16:58 - only one.
2:16:59 - Under some conditions,
2:17:00 - you have some degeneracies,
2:17:01 - so there are kind of a
2:17:03 - one-dimensional set of optimal policies.
2:17:06 - Depends on the MDP,
2:17:07 - but in general,
2:17:07 - they are very long dimensional.
2:17:09 - So it's very unlikely to be solved by chance.
2:17:12 - Now, if you have a spectrum
2:17:14 - of the type of values you get
2:17:17 - and the distribution,
2:17:18 - I don't know.
2:17:19 - And how easy is it
2:17:20 - to find an optimal policy?
2:17:24 - The question is,
2:17:24 - how easy is it to find optimal policy
2:17:26 - with the algorithm that I will show
2:17:27 - is trivial for small MDPs.
2:17:33 - So then, now there is a theorem
2:17:35 - that proves existence.
2:17:37 - How can we find an algorithm to find it?
2:17:41 - This is based on something
2:17:43 - called the optimal Bellman equation
2:17:45 - instead of the other Bellman equation.
2:17:48 - This looks very similar.
2:17:49 - So again,
2:17:51 - value function here,
2:17:52 - value function here,
2:17:54 - the reward is here,
2:17:56 - the transition is here,
2:17:57 - pretty similar.
2:17:58 - If we go to the previous slide,
2:18:02 - it's almost the same.
2:18:03 - This is the same.
2:18:05 - This is different.
2:18:07 - So the only difference is that here,
2:18:09 - we are sampling actions
2:18:10 - based on the policy
2:18:11 - that we are evaluating
2:18:13 - in the optimal Bellman.
2:18:16 - We are actually choosing the action
2:18:19 - that maximizes this part.
2:18:22 - So it's similar,
2:18:23 - but a little bit different.
2:18:25 - It's nonlinear
2:18:26 - because of the maximum.
2:18:27 - So it's a bit more annoying
2:18:28 - to work with,
2:18:29 - but it can be solved.
2:18:33 - And again,
2:18:34 - this is a self-consistent equation.
2:18:37 - So this is appropriate.
2:18:38 - This is a,
2:18:41 - we can think,
2:18:41 - this is a functional
2:18:43 - that takes a function
2:18:44 - and gives another function.
2:18:45 - And this is a fixed point
2:18:47 - of that functional.
2:18:49 - And this gives us a way to,
2:18:52 - this is the property
2:18:53 - that defines optimal value
2:18:55 - function for.
2:18:56 - Just to check,
2:18:57 - are we optimizing
2:18:58 - a single transition here?
2:19:02 - No, no, that's a good question.
2:19:04 - Is are we optimizing
2:19:06 - a single transition
2:19:07 - or are we optimizing
2:19:08 - actually the whole thing?
2:19:09 - And this is a very important observation.
2:19:11 - We're actually optimizing
2:19:13 - the whole thing.
2:19:14 - So what we're optimizing
2:19:16 - is what is the policy
2:19:17 - that gives me the highest expectation
2:19:20 - of infinite sum of future rewards.
2:19:22 - That is what the thing we're solving.
2:19:24 - So it's not a one decision.
2:19:26 - It's the policy
2:19:26 - that if I do it consistently,
2:19:28 - I will get the maximum expectation
2:19:30 - of this kind of future work.
2:19:31 - The magic of this is that
2:19:33 - you're transforming
2:19:33 - a global optimization
2:19:35 - into a local one.
2:19:36 - And you can solve it by this trick
2:19:38 - that looks like a single transition.
2:19:40 - And this is the magic
2:19:41 - of the Bellman equation.
2:19:43 - You are changing something global.
2:19:45 - Can you get the optimal policy once?
2:19:47 - You have the optimal value function.
2:19:51 - The question is, how do we,
2:19:53 - even if we could solve this question
2:19:55 - for what is the optimal value function,
2:19:57 - now we know the value of the,
2:20:00 - but it's not trivial
2:20:01 - how to go from here to the policy,
2:20:03 - the actual policy.
2:20:04 - That's the question.
2:20:05 - How do we do that?
2:20:06 - And we're going to do that now.
2:20:07 - So an observation is,
2:20:10 - this is the definition
2:20:11 - of the optimal Bellman equation.
2:20:14 - Now, this is using here
2:20:19 - the same thing that is the highest amount
2:20:22 - of value you can get at every state.
2:20:23 - Now we can replace that
2:20:25 - with the value you get
2:20:26 - for a specific policy.
2:20:27 - This is going to be smaller
2:20:28 - by definition because this is larger
2:20:30 - than any other policy.
2:20:31 - So this is a bit higher than this.
2:20:34 - And if you,
2:20:39 - now we still have a maximum
2:20:41 - over the action here, here.
2:20:42 - So we can replace that with the action
2:20:45 - that the policy will take.
2:20:47 - And this goes to here.
2:20:49 - So this is recapitulating
2:20:52 - the fact that V star is larger than V pi.
2:20:55 - That's not super interesting.
2:20:57 - The thing that is interesting is this.
2:21:01 - What does 5S mean here?
2:21:04 - Before it was a distribution.
2:21:07 - Good point.
2:21:08 - So there is an implicit assumption
2:21:10 - that should be said in the slides, actually.
2:21:12 - So this equation is for deterministic policies.
2:21:17 - Now for any policy that is stochastic,
2:21:20 - you compute the value function.
2:21:22 - There is a deterministic policy
2:21:23 - that achieves the same value.
2:21:25 - So there is always a way to kind of force
2:21:27 - to switch from a stochastic
2:21:30 - to a deterministic policy
2:21:32 - without losing any performance.
2:21:34 - So in that sense,
2:21:35 - this derivation is without
2:21:37 - the generality, but you need
2:21:38 - a big footnote to understand why.
2:21:41 - Yeah, good observation.
2:21:42 - This is, in this case,
2:21:43 - this is deterministic policy.
2:21:45 - I didn't explain how you fix it.
2:21:46 - So the question, how do you fix it?
2:21:47 - How do you do that?
2:21:49 - Yeah, that's a bit more complicated.
2:21:50 - I just said that this is possible to be done.
2:21:53 - But yeah, we can chat about later about that.
2:21:59 - It's a little bit like
2:22:02 - if your policy is stochastic,
2:22:04 - there is always a way to trade things
2:22:06 - from one action to another.
2:22:08 - And yeah, I don't know
2:22:11 - when the top of my head, the procedure.
2:22:13 - Yes.
2:22:14 - If you sum over in that equation,
2:22:16 - what do you get?
2:22:19 - Sorry, can you say the question again?
2:22:22 - Doesn't this inequality
2:22:23 - also hold for random policies?
2:22:27 - Yeah, there might be a way
2:22:29 - to get for random policy.
2:22:30 - There are different ways to do this.
2:22:33 - Maybe a safer statement
2:22:34 - from what I said before
2:22:35 - is that there is always
2:22:38 - a deterministic optimal policy.
2:22:40 - That's something that
2:22:42 - I'm completely sure about that.
2:22:43 - So if you have a stochastic
2:22:47 - optimal policy,
2:22:47 - that means that the optimal policy
2:22:49 - is not unique.
2:22:51 - And there is always one way to think of this
2:22:53 - is that there is some kind of gradient,
2:22:57 - linear gradient in the simplex.
2:22:59 - And going in one direction is always good.
2:23:02 - So the optimality is always in a boundary.
2:23:04 - And it's usually going to be
2:23:05 - like in a vertex of the simplex,
2:23:07 - but sometimes it's in the edge
2:23:08 - and then you have some kind of degree
2:23:10 - of freedom to change.
2:23:11 - And only then you will have
2:23:12 - non-stochastic optimal policies.
2:23:14 - So the optimal policy
2:23:15 - by without loss of generality,
2:23:17 - you can think of it
2:23:17 - as a deterministic policy.
2:23:19 - And then the algorithm we will build,
2:23:21 - you can safely focus only
2:23:24 - on deterministic policies
2:23:27 - as you build up to the optimal policy.
2:23:29 - And then this derivation is simple.
2:23:33 - The thing I said before might be true,
2:23:34 - but I'm not completely sure now
2:23:36 - that I think more about it.
2:23:37 - That the deterministic of any policy.
2:23:39 - I know you can determine
2:23:40 - optimal policies.
2:23:41 - That's for sure.
2:23:43 - Arbitrary policies, I'm not completely sure.
2:23:45 - Yeah.
2:23:46 - A passing comment going from stochastic
2:23:49 - to deterministic Markov models
2:23:50 - worked the same way for me.
2:23:52 - Now, the key observation here
2:23:57 - is that if you have,
2:24:00 - if you can, let's say we have the,
2:24:03 - we start with some policy,
2:24:05 - we choose a policy randomly.
2:24:08 - Now we know how to compute
2:24:09 - the value function for that policy,
2:24:11 - right, with this algebra,
2:24:12 - linear algebra I showed before.
2:24:13 - So now we can compute
2:24:15 - we can compute V by now,
2:24:18 - because of that we can compute this thing.
2:24:21 - This.
2:24:24 - And which is basically this.
2:24:27 - And if instead of following the action
2:24:30 - that the policy will suggest,
2:24:32 - we take a maximum,
2:24:33 - we choose the action
2:24:35 - that maximize this expression,
2:24:37 - we're going to do better
2:24:39 - than with the original policy.
2:24:42 - Let me, let me say that again.
2:24:44 - We throw some dices
2:24:46 - and we get a random policy.
2:24:47 - So this is going to be
2:24:48 - the starting point to the optimization.
2:24:51 - Now we know how to go
2:24:52 - from the optimal policy
2:24:53 - to the value, sorry,
2:24:56 - from an arbitrary policy,
2:24:57 - we have this arbitrary policy
2:24:58 - is maybe very bad,
2:24:59 - but this is where we start.
2:25:01 - There's a way to go
2:25:02 - from policy to value.
2:25:03 - So we compute value.
2:25:05 - Now the value function
2:25:07 - is basically this.
2:25:09 - And we can compute this,
2:25:10 - but if we can compute this,
2:25:11 - we can also compute this.
2:25:14 - And this is going to be
2:25:14 - better than that.
2:25:16 - And this suggests that
2:25:17 - instead of doing this at this state,
2:25:20 - maybe you should do this.
2:25:23 - And that gives you a way
2:25:24 - to take a policy
2:25:25 - and change it a little bit
2:25:26 - and do better than before.
2:25:28 - So that's called policy improvement.
2:25:30 - You have a policy.
2:25:31 - If you compute the value,
2:25:33 - you're going to learn
2:25:34 - how to improve,
2:25:35 - how to do better by,
2:25:37 - instead of evaluating this,
2:25:38 - evaluating that.
2:25:39 - So now we define p prime as
2:25:42 - the action that maximizes the sum.
2:25:45 - Based on the policy
2:25:47 - of the value function
2:25:48 - of the original policy.
2:25:50 - And this gives us a way
2:25:51 - to go from pi to pi prime
2:25:54 - such that pi prime is always better
2:25:58 - or sometimes equal as.
2:26:00 - How do you do that?
2:26:01 - You said you change it a little.
2:26:04 - Yes.
2:26:05 - So let's say there are five states.
2:26:07 - Sorry, five actions.
2:26:09 - So I only need to decide
2:26:10 - and 10 states.
2:26:11 - So all discrete.
2:26:13 - So you take one state.
2:26:19 - You take one state here.
2:26:20 - You compute this.
2:26:22 - And now you.
2:26:24 - So this is this number, right?
2:26:25 - And you know how to compute it.
2:26:26 - Now, instead of focusing
2:26:28 - on this action that is fixed,
2:26:30 - you can try every action in this place
2:26:34 - and evaluate this quantity
2:26:35 - for every possible action.
2:26:37 - And maybe some actions are better,
2:26:38 - some actions are worse.
2:26:39 - But if there is an action
2:26:40 - that you get higher value here,
2:26:42 - then the original value,
2:26:44 - then you should change the outcome
2:26:47 - of your original policy
2:26:48 - to this new action.
2:26:50 - So you can evaluate state by state.
2:26:52 - You run this game.
2:26:54 - And in some cases,
2:26:56 - you're going to figure out
2:26:56 - that if you act differently,
2:26:57 - you would get higher value.
2:27:00 - Just by trying this expression,
2:27:02 - but changing this and this.
2:27:05 - We wanted to break it
2:27:06 - in the same way.
2:27:08 - No, kind of.
2:27:12 - It's a variational thing
2:27:13 - that you do in order
2:27:14 - to locally improve your policy.
2:27:16 - So that's another reason
2:27:17 - gamma is less than one.
2:27:19 - It makes it converge.
2:27:22 - Yeah, so if you have finite games,
2:27:24 - if the games finish
2:27:25 - at some given time always,
2:27:27 - then you don't need,
2:27:27 - you kind of have four gamma equal to one.
2:27:30 - But if you have infinite games,
2:27:32 - if you don't have gamma,
2:27:34 - smaller than one,
2:27:35 - you don't guarantee convergence.
2:27:37 - So that's the reason.
2:27:38 - What if training only visits
2:27:39 - some of the states?
2:27:42 - Good question.
2:27:43 - So the question is,
2:27:45 - what if we are training
2:27:46 - and doing things
2:27:47 - and we don't see everything?
2:27:48 - We only see a subset of things.
2:27:49 - Could we get stuck?
2:27:50 - Is that the question?
2:27:52 - So the answer is,
2:27:53 - we're not training
2:27:55 - based on experience.
2:27:57 - We're actually not doing anything.
2:27:59 - We're assuming that we know
2:28:01 - P and R and the whole thing.
2:28:03 - So we don't need to try
2:28:06 - trial and error anything at all.
2:28:07 - We sit down,
2:28:08 - we start doing mathematics,
2:28:10 - and that's it.
2:28:11 - So the cool thing
2:28:12 - with this kind of approach
2:28:14 - is that you don't need to try things.
2:28:16 - You just iterate your Bellman machinery
2:28:18 - until you get the optimal policy.
2:28:21 - So again, with this technique,
2:28:24 - there is a way to start
2:28:25 - when I have a trial policy
2:28:27 - and get one that is a little bit better.
2:28:30 - And now this is called policy improvement.
2:28:32 - You start with pi,
2:28:33 - you build the pi,
2:28:35 - and then you derive pi prime.
2:28:38 - And we know how to do policy evaluation
2:28:40 - that is from a pi prime,
2:28:42 - we now could compute D of pi prime.
2:28:44 - Right?
2:28:45 - So we and now we could solve this.
2:28:49 - So then by concatenating these two steps,
2:28:52 - how to go from a given policy
2:28:53 - to a value that we know,
2:28:54 - and how to go from a value function
2:28:56 - and get a better policy
2:28:58 - by using the value.
2:28:59 - This is what is called the iteration
2:29:03 - of improvement evaluation,
2:29:04 - improvement evaluation.
2:29:05 - So you start in a random policy,
2:29:07 - you evaluate it,
2:29:08 - you get the value.
2:29:09 - You do policy improvement,
2:29:10 - you get the next policy.
2:29:11 - You evaluate it,
2:29:12 - you get the new value.
2:29:13 - You improve it again,
2:29:14 - and you keep doing.
2:29:16 - And there is a proof that says
2:29:19 - this algorithm converges
2:29:21 - to the optimal policy.
2:29:23 - Is that where the name reinforcement
2:29:24 - comes from?
2:29:26 - No, not really.
2:29:30 - Wait a second.
2:29:33 - Good question.
2:29:34 - Good question.
2:29:36 - I don't know.
2:29:39 - Good question.
2:29:39 - Because that's very very good.
2:29:42 - Absolutely.
2:29:48 - I would like to say
2:29:49 - is in a number of states
2:29:50 - for finite MDPs.
2:29:53 - But I cannot guarantee.
2:29:57 - Yeah, I think so,
2:29:57 - but I'm not completely sure.
2:30:05 - So in this line,
2:30:06 - we're assuming that the policy
2:30:07 - is deterministic.
2:30:09 - So this is an actual action.
2:30:12 - This is not a distribution,
2:30:13 - this is an action.
2:30:15 - Because it's deterministic.
2:30:16 - So for every state,
2:30:16 - there is one action
2:30:17 - that you will do
2:30:18 - if you're in that state.
2:30:19 - For the maximum,
2:30:21 - couldn't you replace the rewards
2:30:22 - with their expected value?
2:30:25 - It might be,
2:30:26 - but I think that's correct.
2:30:28 - So I think there is a way
2:30:29 - to do the same derivation
2:30:30 - for non-deterministic policies.
2:30:33 - But the reason that we're not doing
2:30:34 - that is that the whole algorithm
2:30:36 - as you can see,
2:30:37 - so whenever you're building
2:30:39 - this policy optimization,
2:30:40 - there's always a deterministic policy.
2:30:42 - So basically,
2:30:43 - it's an algorithm that you're climbing
2:30:45 - via deterministic policies
2:30:46 - all the way up.
2:30:47 - And that's why we are kind of
2:30:48 - just assuming that policies
2:30:49 - are deterministic.
2:30:51 - So without lose of generality,
2:30:52 - you can apply this algorithm,
2:30:55 - walk through the subspace
2:30:57 - of deterministic policies
2:30:58 - and eventually solve them.
2:30:59 - How does focusing
2:31:00 - on deterministic policies
2:31:02 - make things simpler?
2:31:04 - So the question is,
2:31:05 - how is focusing on deterministic policies
2:31:08 - simplifying the situation?
2:31:11 - The thing is that the algorithm,
2:31:12 - this algorithm is a sequence
2:31:14 - of deterministic policies
2:31:15 - that is guaranteed
2:31:16 - to converge to an optimal policy.
2:31:18 - Fair enough.
2:31:20 - This is like the simplest one.
2:31:21 - And I don't know,
2:31:22 - I like deterministic things
2:31:23 - because they're very simple.
2:31:24 - So there are different constructions,
2:31:26 - but this is the simplest construction
2:31:29 - that leads you to go algorithmically
2:31:30 - to the optimal policy.
2:31:32 - So that's how you know you're done.
2:31:35 - So that's how you know you're done.
2:31:37 - Yes, yes.
2:31:39 - Yeah, so that is a good question.
2:31:40 - So in policy improvement,
2:31:43 - you start from a policy
2:31:44 - and you get a different policy.
2:31:46 - What happens if you end up
2:31:48 - with the same policy that you started?
2:31:50 - Then you know you're done.
2:31:53 - Because then you're just stuck there.
2:31:55 - And under some assumptions,
2:31:57 - you're guaranteed to go all the way
2:31:59 - up to the optimal policy.
2:32:00 - So as soon as you're in the fixed point,
2:32:01 - where there's no further improvement,
2:32:03 - then you know that that's...
2:32:04 - But couldn't you come back
2:32:05 - to the same policy from a different state?
2:32:09 - No, because policy improvement
2:32:11 - is on all the states.
2:32:14 - Every time you do one step
2:32:15 - of policy improvement,
2:32:16 - you're not changing the policy for one state.
2:32:17 - Never...
2:32:18 - So the question is,
2:32:20 - can't you do a loop
2:32:21 - and come to the same point
2:32:22 - because you were in different states?
2:32:24 - Every step of improvement
2:32:26 - and evaluation is over all the steps,
2:32:28 - all the states.
2:32:29 - You're never...
2:32:30 - Here, this is offline.
2:32:32 - You're never running over the world
2:32:33 - in specific states.
2:32:35 - This is always working on the full policy,
2:32:38 - the full value function
2:32:40 - as vectors over all the states.
2:32:42 - This is completely offline.
2:32:43 - You're never in the world.
2:32:44 - You're sitting down
2:32:45 - and thinking about the environment.
2:32:46 - You're never doing anything.
2:32:48 - Can you find the optimal policy
2:32:49 - just by finding a stable point?
2:32:53 - Like, yeah, it might be.
2:32:58 - So I think that this algorithm
2:33:01 - can be framed as...
2:33:03 - You're basically having a contraction operator
2:33:07 - and you start iterating over the operator
2:33:09 - until the thing is fixed
2:33:11 - and it's not moving anymore.
2:33:13 - So basically, you're finding the fixed point
2:33:14 - of an operator just by starting
2:33:16 - from a random point
2:33:16 - and operating, operating, operating
2:33:18 - until the thing is...
2:33:19 - So a key point to take out of this
2:33:21 - is that this is an algorithm
2:33:22 - that you don't need to try anything
2:33:24 - you can do in your sofa
2:33:26 - without getting your hands dirty, etc.
2:33:28 - Now, why this is not the solution
2:33:30 - for all the problems,
2:33:31 - because it assumes that you know
2:33:33 - all the transition dynamics.
2:33:35 - You know perfectly how the world works.
2:33:37 - You have perfect knowledge.
2:33:38 - You have perfect knowledge of...
2:33:40 - Especially the dynamics.
2:33:42 - You know perfectly all of this.
2:33:44 - And this is very, very often not the case.
2:33:47 - So you might know
2:33:48 - all the states that the environment could be,
2:33:50 - but you have no idea
2:33:51 - what are the transition probabilities to things.
2:33:54 - And you're adjusting the world
2:33:56 - and you're trying things
2:33:57 - and sometimes this happens,
2:33:58 - sometimes that happens.
2:33:59 - So if you're in that situation,
2:34:00 - that's called model-free
2:34:01 - framework for learning.
2:34:02 - This is all model-based.
2:34:04 - Model-based means my algorithm
2:34:06 - to find the optimal policy
2:34:07 - depends on the transition probabilities.
2:34:10 - If you don't know, there are two options.
2:34:12 - Either you start sampling random stuff
2:34:15 - and you try to make estimates of t
2:34:17 - of the transitions
2:34:18 - and then you apply a model-based algorithm
2:34:21 - or you do something else
2:34:22 - that I will explain now.
2:34:25 - So we haven't got the learning part yet.
2:34:29 - So you're learning the optimal policy.
2:34:31 - The question is, are we learning something?
2:34:35 - Fair enough.
2:34:35 - So yeah, there are different terminologies for this.
2:34:40 - Some people say in the model-based approach,
2:34:43 - you're not actually learning anything.
2:34:45 - You're just kind of planning.
2:34:49 - And it's a weird way of planning that you're,
2:34:52 - some people call it amortized planning.
2:34:53 - You're planning before getting into the world.
2:34:56 - You're doing all this Bellman story
2:34:58 - so that then you know what to do
2:35:00 - and that is optimal.
2:35:01 - So it's as if you would be foresawing
2:35:03 - everything you could ever want to foresee.
2:35:06 - So it's sort of anticipated planning before deployment.
2:35:10 - And one thing that people sometimes say
2:35:13 - or complain is that there is learning in this thing.
2:35:18 - But after you have run this algorithm,
2:35:20 - you find a lookup table
2:35:21 - that is what you should do in every situation.
2:35:23 - And then the agent is just a reactive agent.
2:35:25 - It's not thinking.
2:35:27 - It's not actually planning anymore
2:35:29 - because it already did in some way.
2:35:32 - So you're kind of doing all the planning
2:35:33 - that could be needed to be done before deployment.
2:35:37 - And then the agent is completely done.
2:35:39 - Right? Because it's like an automaton.
2:35:43 - And some people, including Rich Sato,
2:35:44 - complains that there's a bad way of building robots
2:35:46 - because they're not adaptable, etc., etc., etc.
2:35:51 - Now, what are alternatives?
2:35:53 - What happens if we don't know the environment
2:35:54 - and we don't want to estimate it?
2:35:57 - And this is something also I find very, very surprising.
2:35:59 - This is called model-free reformer learning.
2:36:02 - And the idea is the following.
2:36:04 - Again, we start from the Bellman equation.
2:36:07 - This is a Bellman equation written in a different way.
2:36:09 - It says the value function is the expectation over the reward
2:36:13 - and the value for the next state.
2:36:17 - So this is the same Bellman equation written in a nicer way.
2:36:22 - Now, what can we do?
2:36:23 - Well, if we become a bit like engineers and they say,
2:36:28 - okay, let's go for approximations,
2:36:30 - you can say, well, this is sort of similar, roughly.
2:36:36 - And then we can compute the difference.
2:36:38 - So what degree this is not the same?
2:36:40 - So there's something called the TD error,
2:36:42 - temporal difference error,
2:36:43 - that is you take the reward you're getting,
2:36:47 - you take the value on the next state, discounted,
2:36:51 - and you take the difference between that
2:36:52 - and the value you have in your present state.
2:36:55 - This is the temporal difference error.
2:36:58 - So far, just a definition motivated by some approximate...
2:37:03 - Are we still considering fixed deterministic policies here?
2:37:09 - Yes, because...
2:37:10 - So the question is, are we still considering a static policy?
2:37:14 - Not necessarily deterministic.
2:37:15 - We're considering a static policy to the degree
2:37:18 - that the value function depends on the policy being constant over time.
2:37:22 - So if it's not deterministic, you could say,
2:37:24 - A is being sampled from this and then it still works.
2:37:31 - So far, it's just a definition motivated by some approximation
2:37:35 - that we're not very sure about it.
2:37:38 - It so happens that there is a way to build value functions,
2:37:46 - so policy evaluation, without having any idea of the environment.
2:37:50 - The way it works is as follows.
2:37:51 - We have an estimate of our value.
2:37:57 - Let's say we start...
2:37:58 - Let's say there are 10 states,
2:37:59 - and we need to find the numbers that correspond to the 10 states.
2:38:02 - We start with random numbers or 0s or whatever.
2:38:06 - So this is our current estimation of V of S,
2:38:11 - and now we calculate...
2:38:13 - So we are in a given state.
2:38:15 - We have a belief in that.
2:38:16 - We do some random thing.
2:38:18 - We get some reward and we get the next state.
2:38:21 - So we can compute this TD error,
2:38:23 - and now we're going to use the TD error
2:38:26 - to update the estimate we have for the value in that state.
2:38:30 - And this is very trial and error.
2:38:33 - We have a random estimation over the value.
2:38:36 - We have no idea where it is.
2:38:37 - We start from some random numbers.
2:38:39 - We're going to do something.
2:38:40 - So we're going to get a concrete reward from the environment,
2:38:43 - and we get a concrete next state from the environment,
2:38:46 - and we're going to use that to update,
2:38:48 - to improve the estimation over the value over that state.
2:38:53 - And the thing that I find particularly funny
2:38:56 - is that this could be completely wrong,
2:38:59 - and because of that, this could also be kind of completely wrong,
2:39:03 - because you start with random numbers.
2:39:05 - This is right.
2:39:06 - This is a real feedback signal from the environment.
2:39:09 - And basically, just with that,
2:39:11 - the whole thing ended up converging to the right.
2:39:15 - So for me, this is almost like black magic.
2:39:17 - You start from noise,
2:39:19 - and then there is a very smart way
2:39:21 - to bootstrap noise with noise and a little bit of signal,
2:39:24 - and eventually, if you keep doing it,
2:39:25 - the thing will converge to the right number.
2:39:28 - This is called temporal difference learning.
2:39:31 - I find it very surprising.
2:39:33 - And this is the way you can compute this value function
2:39:35 - that is, again, this insane sum of infinite random variables,
2:39:38 - depending on the policy.
2:39:39 - It's a very hard thing to compute analytically.
2:39:41 - This is a way to compute it very empirically
2:39:44 - without having to estimate the dynamics of the environment
2:39:47 - just by trial and error.
2:39:48 - And there's a lot of people that argue,
2:39:50 - in neuroscience, this is important
2:39:52 - because maybe the brain is computing this kind of TV error,
2:39:55 - and there's a lot of people that say
2:39:56 - that signals in the neurons are encoding TV errors,
2:39:58 - and et cetera, et cetera, et cetera, et cetera.
2:40:02 - So, yeah, the key intuition here
2:40:06 - is this bootstrapping yourself from out of nothing
2:40:09 - by the only real signal that you're using
2:40:12 - to guide your thing is the reward.
2:40:15 - So you are kind of doing things, getting rewards,
2:40:18 - and you're accumulating the experience
2:40:20 - of how much reward I got from every step, every state.
2:40:24 - But somehow you're also, by doing this funny bootstrapping,
2:40:28 - you're accounting for planning
2:40:30 - because there are some states that give you
2:40:32 - a very bad reward, but in the future,
2:40:34 - they give you a good reward.
2:40:35 - This kind of thing will account for that.
2:40:38 - So it's quite something.
2:40:40 - Yes.
2:40:41 - Yes.
2:40:42 - Is gamma a property of the agent?
2:40:46 - Good question.
2:40:46 - So the question is, is gamma a property of the environment
2:40:49 - or the agent?
2:40:51 - Traditionally, it's thought of as property of the environment
2:40:54 - in the sense that environments are like problems.
2:40:57 - So this is the problem I want you to solve,
2:40:59 - and then the agent is given the gamma.
2:41:02 - But it's a bit in the boundary, I would say,
2:41:04 - because you could even say it's a bit part
2:41:06 - of the psychology of the agent
2:41:07 - that they want to maximize this.
2:41:11 - So you can use the same rule as the learning step
2:41:13 - in bootstrapping.
2:41:16 - This is how much update you want to make
2:41:19 - of your current estimation based on the error
2:41:22 - that you are updating.
2:41:23 - Completely independent.
2:41:25 - Completely independent of gamma.
2:41:27 - The alpha is the learning rate.
2:41:28 - So how willing you are to update your estimation
2:41:31 - based on the experience you have.
2:41:32 - What do you mean by alpha going to zero
2:41:34 - as what goes to infinity?
2:41:38 - So the idea is that in the beginning,
2:41:40 - you have a very high alpha,
2:41:41 - because your estimation is garbage, is random.
2:41:44 - So you want to update very quickly.
2:41:47 - And as you include experience,
2:41:49 - and your values start kind of accumulating more experience,
2:41:51 - you want the alpha to go down
2:41:53 - in the sense that new experiences
2:41:54 - are going to change your current beliefs
2:41:56 - less and less and less.
2:41:58 - And I don't remember exactly the conditions,
2:42:00 - but ask on the number of samples,
2:42:02 - on the number of times that you have tried something
2:42:04 - and get some reward back.
2:42:06 - And you want that alpha to go to zero,
2:42:09 - the more experience you have.
2:42:11 - So in general, model-free,
2:42:14 - less assumptions, more data.
2:42:17 - You need to try a lot of things.
2:42:19 - And in general, super slow,
2:42:20 - is very inefficient.
2:42:23 - If you know the environment,
2:42:24 - you don't even need to try anything.
2:42:25 - You sit down, you calculate the
2:42:26 - value of my question in your brain,
2:42:27 - you find optimal policy, boom.
2:42:29 - So this is completely the opposite.
2:42:31 - And there's a lot of algorithms in the world
2:42:33 - that are in between model-free and model-based.
2:42:36 - So the TD error doesn't need the model at all,
2:42:39 - just the value function and lots of data.
2:42:44 - So the question is,
2:42:45 - it's sort of confirming that
2:42:47 - the value function do not depend on knowing the dynamics.
2:42:51 - And again, I find this a bit magical
2:42:53 - because you're kind of bootstrapping yourself
2:42:56 - and you start from a complete blind guess.
2:42:58 - So you can start with complete random numbers on the vis.
2:43:01 - And somehow, and of course,
2:43:04 - the TD error will depend on your current estimation, right?
2:43:08 - But eventually, the thing will self-correct
2:43:10 - and you are going to get to the right thing.
2:43:12 - So it's a very smart way of bootstrapping yourself
2:43:15 - out of nothing and accumulating the rewards you're getting
2:43:19 - and organizing this information across the different values
2:43:22 - of the different states in order to,
2:43:24 - at some point, get to the right place.
2:43:26 - So maybe I'll just say,
2:43:29 - what are all the things that are your inputs?
2:43:32 - And then I think I'll understand.
2:43:33 - So what are the inputs for this algorithm?
2:43:36 - This is very minimal.
2:43:39 - You are a dumb agent.
2:43:41 - You do things.
2:43:42 - So you know the actions that you're doing
2:43:44 - and you know the state that you are
2:43:46 - and you know the reward you're getting.
2:43:49 - Done. That's all you need.
2:43:51 - And every time you do something,
2:43:53 - you know where you are, where you do something.
2:43:55 - You know the reward you get
2:43:56 - and you know where you're going.
2:43:58 - You know the samples.
2:43:59 - You don't know the distribution,
2:44:01 - but you know that I was here.
2:44:02 - I did that.
2:44:02 - I end up here.
2:44:04 - And with that information,
2:44:05 - you can update your beliefs,
2:44:07 - your current estimates of V
2:44:09 - and you keep updating.
2:44:10 - Eventually, the thing converges.
2:44:12 - So very, very minimal.
2:44:13 - When you write V with a hat,
2:44:15 - is that just a numerical approximation?
2:44:18 - So the claps over the V's means
2:44:21 - that these are approximations.
2:44:22 - There are estimates that are being improved
2:44:24 - with more experience.
2:44:26 - So this is the experiential version of RL.
2:44:28 - You have no idea what you're doing.
2:44:30 - You try things out
2:44:31 - and here comes the reinforcement part,
2:44:33 - by the way.
2:44:34 - So the reinforcement means whenever,
2:44:36 - the only thing that guides your learning
2:44:37 - is the rewards.
2:44:39 - Nothing else.
2:44:40 - And the terminology comes like
2:44:41 - whenever you get negative rewards,
2:44:43 - it's like somebody's punching you.
2:44:44 - Whenever you get positive rewards,
2:44:46 - like somebody's giving you a candy.
2:44:47 - You can also basically.
2:44:49 - True.
2:44:50 - And the gamma is a way to accumulate,
2:44:52 - to balance future from process.
2:44:53 - When you know the environment's dynamics,
2:44:55 - can you iterate and improve like before?
2:44:58 - So if you have the distribution
2:45:00 - of the environment dynamic,
2:45:01 - you don't need to do any of this.
2:45:03 - You can do the Bellman update
2:45:04 - and find the optimal policy directly.
2:45:06 - So the interesting thing here
2:45:07 - is that you could learn the optimal policy
2:45:10 - and still have no idea how the environment works.
2:45:13 - So it's not that by learning the optimal policy,
2:45:15 - you are going to end up learning about
2:45:16 - how the dynamics of the environment work.
2:45:18 - You will not, you don't need to.
2:45:20 - And this is sort of a,
2:45:22 - why this is interesting,
2:45:22 - because there's a trivial way to do this
2:45:24 - that is, okay, for doing the Bellman update,
2:45:27 - I need to understand the dynamics.
2:45:29 - So I estimate dynamics
2:45:30 - and then I use that to estimate the optimal policy.
2:45:32 - But any error you make
2:45:34 - in the estimation of dynamics
2:45:35 - is going to get you the wrong policy, right?
2:45:36 - Because you are kind of concatenating things
2:45:39 - and anywhere in between will propagate.
2:45:41 - Here you're not,
2:45:42 - you're avoiding this intermediate step
2:45:44 - and you're directly estimating
2:45:45 - the optimal policy without having
2:45:47 - to estimate the dynamics at all.
2:45:55 - So one important observation related with that.
2:45:57 - So one pro of Model 3
2:46:01 - is that you need less knowledge.
2:46:03 - A very important con is that
2:46:06 - if you learned the optimal policy,
2:46:07 - you learned the optimal policy,
2:46:08 - but you have no idea how anything works.
2:46:10 - So in a way, you have no idea
2:46:12 - about how the,
2:46:13 - you have no internal representation of anything.
2:46:15 - So if the environment changes,
2:46:17 - you have to start from scratch, right?
2:46:19 - If you learn the dynamics
2:46:21 - and you understand the thing
2:46:23 - and something changes,
2:46:24 - maybe you can adjust the dynamics
2:46:25 - and then you can recompute Belmont, right?
2:46:27 - But this is sort of building,
2:46:30 - I tend to think of this a bit like
2:46:32 - building reflexes that are automatic
2:46:35 - and they are not based on an understanding of anything.
2:46:37 - So you can have a reflexive policy
2:46:39 - that is optimal,
2:46:41 - but has no idea of anything.
2:46:43 - It has no understanding of the environment,
2:46:44 - no understanding whatsoever.
2:46:46 - This is something interesting of RL.
2:46:48 - Having like optimal behavior
2:46:50 - do not implies any understanding whatsoever,
2:46:53 - because you can achieve optimal behavior
2:46:56 - without understanding anything about the dynamics
2:46:58 - or the physics of the world,
2:47:00 - or how the rewards work
2:47:01 - just by trial and error and smart approximation.
2:47:04 - So the same behavior can come from understanding
2:47:07 - or not understanding,
2:47:08 - but being smart with the bootstrapping.
2:47:16 - Yeah, no, I got caught.
2:47:17 - I accelerate myself too quickly.
2:47:21 - So, so far, with TD learning,
2:47:24 - we have learned how to do policy evaluation.
2:47:27 - We are very far from solving.
2:47:29 - We're going to solve the whole thing again,
2:47:31 - but so far, what we have done with this slide
2:47:33 - is we only learned how to do policy evaluation
2:47:36 - without knowing the dynamics in this model freeway.
2:47:39 - We have a bit of work ahead
2:47:41 - to find the optimal policy in this way.
2:47:42 - There is a way to do it that way.
2:47:44 - There was sort of jumping ahead.
2:47:46 - So let's do it.
2:47:48 - For doing this, we need, yes.
2:47:49 - When you see it converges, it's a function of what?
2:47:54 - So the convergence in the theorem
2:47:57 - is a function of samples.
2:47:59 - You can say it's a function of t.
2:48:00 - The convergence is a function of t.
2:48:02 - As t goes to infinity,
2:48:03 - alpha has to go to zero
2:48:05 - and the estimation will converge to the true.
2:48:07 - Yes.
2:48:07 - The value of the...
2:48:09 - The true value of the...
2:48:10 - Yes.
2:48:12 - All right.
2:48:13 - So how do we get the optimal policy?
2:48:14 - For this, we need to introduce the last concept
2:48:17 - of the night or the day.
2:48:19 - So we know what value functions are.
2:48:21 - Value function is the expectation of the future utility,
2:48:24 - all of that, the future world.
2:48:26 - Condition on the state.
2:48:28 - Now, what if we condition on state and action?
2:48:32 - Then we get something called the Q function.
2:48:35 - Q function is the expectation of j.
2:48:37 - Condition on this is where I am
2:48:39 - and this is what I'm doing.
2:48:44 - So this is a new definition.
2:48:48 - The value function is the same,
2:48:50 - but with less conditioning.
2:48:52 - So similar but different.
2:48:55 - There is a Bellman equation for the Q value.
2:48:59 - It looks very similar to the Bellman equation for the B.
2:49:02 - It's very, very similar.
2:49:04 - So transitions, rewards, gamma discount, Q.
2:49:08 - So basically the same structure but now with Qs.
2:49:11 - Qs is a bit more annoying because you have more entries
2:49:15 - because the entries you have states and actions,
2:49:17 - but it's the same logic.
2:49:19 - So for any policy, you can calculate the Q function
2:49:22 - and there's also an optimal Q Bellman equation function
2:49:27 - that is like this.
2:49:28 - The only difference in for the optimal value,
2:49:31 - we have the max out here for some reason the max is in,
2:49:34 - but it's the same idea.
2:49:36 - Now, why we need the Q function?
2:49:42 - The reason is that so if we have the optimal value function,
2:49:52 - how we did this was a question that came before.
2:49:55 - If we have the optimal value function,
2:49:56 - how do we find the optimal policy?
2:49:59 - And for that, we need this equation.
2:50:01 - And that means we need the transition.
2:50:05 - So there is no way to go, even if we do the learning
2:50:08 - and we learn all the value functions of everything
2:50:11 - and we manage by coincidence to find the optimal value function,
2:50:17 - we couldn't use the trick to turn the optimal value function
2:50:20 - in the optimal policy because for that,
2:50:22 - we need this equation and we need the transitions.
2:50:26 - So that way it doesn't work.
2:50:28 - Now, if instead of that, we do TD learning
2:50:32 - to learn the Q function,
2:50:34 - that is basically the same algorithm,
2:50:36 - but now with Q instead of V.
2:50:39 - From Q, you read the optimal policy directly.
2:50:45 - Why? Because we're conditioned on the action.
2:50:47 - So the action is a variable.
2:50:49 - And then for a given state,
2:50:50 - you can check the consequences of the actions
2:50:52 - by scanning the value of Q for different actions.
2:50:56 - So the information is there in front of your face.
2:50:59 - And then the policy is simply the argument,
2:51:02 - the A that maximizes Q for a given S.
2:51:06 - So all I'm saying, I know this has been a long session.
2:51:10 - All I'm saying is the same logic from B,
2:51:13 - the same kind of idea, there is a way to estimate it,
2:51:15 - et cetera, et cetera, et cetera.
2:51:17 - It's a bit more complicated because it's conditioned
2:51:18 - on S and A, not only S, so it's a bit more complicated.
2:51:22 - But what we get out of that is that from Q,
2:51:24 - you can read the policy directly without the T,
2:51:27 - without the dynamics.
2:51:29 - So then we can make this model-free thing to work.
2:51:35 - And then from the optimal,
2:51:37 - if we have a way to compute the optimal Q function,
2:51:39 - we can read out exactly the optimal policy very directly.
2:51:43 - For you to have a bit of context,
2:51:46 - like reinforcement learning is from the 60s, 70s.
2:51:49 - Q learning, I think, is from the 90s.
2:51:51 - So it took time to people to kind of chew
2:51:55 - in all these ideas and find the right obstructions
2:51:58 - and realize how much useful Q functions are
2:52:00 - over V functions and all of this.
2:52:03 - So it's non-trivial.
2:52:05 - But the idea is that by estimating Q functions
2:52:10 - with this model-free techniques,
2:52:12 - you can go directly to policies directly,
2:52:15 - and then you can actually find the optimal policy
2:52:17 - from Q functions.
2:52:18 - Are there classic examples where this has an advantage
2:52:22 - over the older approach?
2:52:23 - So then if you want to do model-free with value functions,
2:52:29 - you can only do policy evaluation.
2:52:32 - You cannot do policy improvement.
2:52:34 - So you cannot solve the MDP model-free
2:52:37 - unless you go to Q functions.
2:52:40 - So it's quite important.
2:52:42 - So I will leave it there.
2:52:45 - At this point, I don't expect you to be experts of,
2:52:49 - oh, yeah, Q model-free, TDP, TDP, TDP, TDP, TDP, TDP.
2:52:54 - I mean, there's a lot of ideas here.
2:52:55 - So the goal of this session is for you
2:52:57 - to get a bit of a feeling of these notions.
2:53:01 - And this is not super complicated.
2:53:04 - Of course, it takes time to get used to all these ideas
2:53:06 - and organize them in your brain.
2:53:08 - If this is something that interests you,
2:53:09 - if you're from this session,
2:53:11 - then you start Googling, chatting with Claude, et cetera.
2:53:13 - Eventually, you should be able to organize all this.
2:53:16 - The idea of the session is to give a hint
2:53:18 - of the main concepts, how they're organized,
2:53:21 - and then eventually you can sort out the details
2:53:23 - if this is something that interests you.
2:53:27 - For context, in deep run-formal learning,
2:53:30 - what you do is you learn Q functions generally
2:53:35 - with neural networks.
2:53:37 - That's a cool trick.
2:53:38 - I don't know if you remember when DeepMind went famous
2:53:41 - in 2013 or 14.
2:53:43 - That was because they did this big breakthrough
2:53:46 - in Atari playing.
2:53:47 - So when they were the first to get good performance
2:53:49 - in Atari, what they did was deep Q learning.
2:53:53 - That means learning Q functions
2:53:55 - and learning the optimal Q function.
2:53:57 - Not the optimal, but you have some Q function
2:53:59 - and you improve it, and from there,
2:54:00 - you get the policy.
2:54:01 - The same story, but the innovation they did
2:54:04 - is stop trying to learn the Q function analytically.
2:54:10 - So in Atari, Atari has discrete states,
2:54:13 - but there are insanely many.
2:54:16 - You cannot put this in matrices and do linear algebra.
2:54:20 - The computer doesn't work.
2:54:23 - Core screen, but they said, forget about all of that.
2:54:27 - Let's do Q learning with neural networks.
2:54:29 - The idea is that neural networks,
2:54:31 - they are very flexible, but at the same time,
2:54:33 - they have biases for simplicity
2:54:35 - and they give good approximations.
2:54:39 - That was the main idea they had.
2:54:41 - Then they applied deep learning
2:54:42 - to reformal learning for the first time.
2:54:45 - That is where deep reformal learning comes from.
2:54:48 - Deep RL means all of the same thing that we have done,
2:54:51 - but instead of linear algebra on small MDPs
2:54:56 - you can do everything by hand almost,
2:54:58 - or in Python, very directly with playing with matrices.
2:55:01 - The problems are too large.
2:55:04 - Every interesting problem is usually too large.
2:55:07 - The way you solve it is by doing deep learning on it.
2:55:10 - Every estimation thing, you do some kind of deep learning thing.
2:55:14 - This is the basic idea.
2:55:16 - Also, that's why my choice has been focused
2:55:18 - on very simple small MDPs, clarify the concepts,
2:55:22 - and then deep RL is the same, but you throw some deep learning.
2:55:26 - If you understand the basics, it's not very hard to understand.
2:55:29 - Then there is an infinite amount of engineering
2:55:31 - and parameter tuning.
2:55:33 - People usually describe deep RL as a kind of black magic thing
2:55:39 - because it's very, very sensitive and tricky
2:55:43 - to get things to work, calibrate high parameters of all sorts.
2:55:47 - And that's not so interesting mathematically, at least for me.
2:55:50 - The theory is very interesting.
2:55:51 - Then, of course, how to deal with more general MDPs,
2:55:54 - continuous, etc.
2:55:56 - That's also very interesting.
2:55:57 - But then the implementation is important,
2:56:00 - but in my opinion, it's not that hard.
2:56:02 - When you talk about a neural network here,
2:56:05 - which part does it replace, the policy,
2:56:07 - or the algorithm around it?
2:56:11 - So, they are different.
2:56:12 - These are one family of algorithms to solve RL problems,
2:56:17 - where you estimate Q functions, let's say.
2:56:22 - Because when you have a huge problem,
2:56:23 - you don't want to estimate the distribution
2:56:25 - between an insane amount of states.
2:56:27 - So, you're usually in the model-free setting.
2:56:30 - So, usually, you want to estimate Q.
2:56:33 - And the Q function is this function of S and A.
2:56:37 - So, often, you are going to estimate Q with a neural network.
2:56:41 - And from Q, you can read out the policy directly.
2:56:44 - That's one alternative.
2:56:45 - There are other methods that we haven't discussed
2:56:48 - that are directly learning the policy
2:56:50 - without going through Q.
2:56:52 - And in those cases, you have a policy network.
2:56:55 - And then you train directly the policy
2:56:56 - with some kind of SGD, Stochastic Rating Descent.
2:56:59 - But that's a different family of algorithms.
2:57:02 - It's all based...
2:57:03 - At the end, everything goes back to Bellman.
2:57:05 - But that's also why we spend a good amount of time at Bellman.
2:57:08 - This idea of Bellman of recurrence and self-consistency
2:57:11 - is at the heart of every algorithm in RL.
2:57:15 - But they all take different...
2:57:17 - Slightly different shapes.
2:57:18 - So, let's summarize to finish.
2:57:22 - Let's do a very quick recap of basic concepts
2:57:24 - we have seen in this session.
2:57:26 - So, the first.
2:57:27 - In RL, environments are typically described as MDPs,
2:57:30 - Markov Decision Processes.
2:57:32 - These are Markovian environments.
2:57:34 - So, assuming full observability.
2:57:37 - You have a state of the environment.
2:57:38 - You have an action.
2:57:39 - These two things give the next state.
2:57:41 - So, there is a way of intervening in the environment.
2:57:44 - There is a reward and there is a discount factor.
2:57:47 - The agent in this framework is minimalistic.
2:57:50 - It's just a policy.
2:57:54 - Again, I think that's a very poor description of an agent.
2:57:56 - There is no memory.
2:57:57 - There is no commitment.
2:57:58 - There is no preference.
2:57:59 - Very, very simple.
2:58:00 - Just what to do in every situation.
2:58:03 - For every policy, there is a value function.
2:58:06 - That we saw is very important.
2:58:08 - For every policy, there is a Q function
2:58:10 - that is theoretically kind of equivalent to a value function.
2:58:14 - Practically much more useful for the reason we discussed.
2:58:18 - Both B and Q satisfy Bellman equations.
2:58:20 - Bellman equations are the self-consistency equations
2:58:24 - that they look weird,
2:58:26 - but they are the reason why you can compute these things at all.
2:58:30 - Model-based agents are agents that either know the transitions
2:58:35 - or estimate the transitions
2:58:37 - and use that knowledge to build policies.
2:58:40 - Model-free agents are agents that don't try to estimate transitions
2:58:44 - and just build the policies directly.
2:58:47 - Deep reformer learning is the idea of estimating value functions
2:58:51 - or Q functions or policies with deep learning.
2:59:00 - There are different types of agents.
2:59:02 - My complaint before was this poor description of agents.
2:59:05 - These agents are memoryless.
2:59:07 - So you're doing something
2:59:08 - and then you kind of forget what you were doing before.
2:59:10 - You have just this reactive lookup table
2:59:13 - on what you should do.
2:59:16 - Also, they're not plastic.
2:59:17 - So once you solve the NDP, you have the optimal policy,
2:59:20 - nothing changes anymore.
2:59:21 - So there is no continual learning.
2:59:23 - There is no further adaptation.
2:59:26 - Their policy is hard-coded to some degree.
2:59:32 - One of the sort of interesting that if you have a memory,
2:59:35 - a Markovian environment,
2:59:36 - then memoryless agents are optimal.
2:59:39 - There is no reason to build a more elaborated fancy agent.
2:59:44 - You don't need an Italian agent.
2:59:45 - You just need the right lookup table to solve the NDP.
2:59:51 - Non-plastic agents are also optimal
2:59:53 - under the assumption of station art.
2:59:56 - If your environment changes over time,
2:59:58 - then maybe you need something a bit more adaptive.
3:00:04 - This is just to say our assumptions allow us to solve all of this,
3:00:08 - which is quite remarkable because in principle,
3:00:10 - I wouldn't have thought this can be solved at all.
3:00:13 - But at the same time,
3:00:14 - the assumptions we made are so strong
3:00:15 - that the type of agents that we are considering
3:00:17 - are very, very minimal.
3:00:19 - To some degree, we are kind of missing out
3:00:21 - the most interesting aspects of agency
3:00:24 - because interesting agents have memory,
3:00:26 - they are plastic, and etc., etc.
3:00:30 - This is a summary that we can skip this.
3:00:36 - What type of highly powerful agents
3:00:39 - one could want to consider
3:00:40 - that are not being considered in real-formal learning?
3:00:43 - For example, you could have agents that are metacognitive.
3:00:46 - What that metacognition means?
3:00:47 - Cognition about cognition.
3:00:50 - For example, they could have a sense of confidence,
3:00:52 - like how sure I am about the things that I'm doing.
3:00:55 - Maybe they have a finite amount of compute
3:00:58 - and they start thinking,
3:00:59 - should I compute this
3:00:59 - or maybe I should stop and do this other thing?
3:01:01 - Nothing of that comes into the framework of RL.
3:01:05 - They are distinct policies of you do this
3:01:07 - if you're in that state.
3:01:09 - Metacognition, think about yourself,
3:01:10 - think about your state of knowledge.
3:01:13 - That, of course, is a signature
3:01:14 - of highly capable agents.
3:01:16 - It's not in the picture.
3:01:18 - Self-aware agents,
3:01:21 - an agent that has a word model,
3:01:24 - so maybe has a transition,
3:01:25 - maybe have a representation of things,
3:01:27 - and moreover, has a representation
3:01:29 - of itself in the environment.
3:01:31 - All of that, not included.
3:01:34 - In the best case scenario,
3:01:35 - you could say maybe model-based agents
3:01:37 - have a word model,
3:01:39 - but even if you say that,
3:01:41 - they don't have a model of themselves
3:01:43 - in that word model.
3:01:45 - So a self-aware agent,
3:01:47 - they would have a model of their self.
3:01:49 - The thing is that in RL,
3:01:51 - you don't need that,
3:01:51 - at least in principle.
3:01:54 - And that's also a limitation, I think.
3:01:57 - Also, agents in RL don't modify themselves.
3:02:00 - And we expect future AI's
3:02:02 - to be able to modify themselves, right?
3:02:04 - So that's also an important thing
3:02:05 - that doesn't fit into this picture.
3:02:09 - Another thing, agents in RL,
3:02:11 - they don't self-replicate.
3:02:13 - You have an agent,
3:02:13 - it doesn't reproduce to get to it.
3:02:16 - And there's a whole thing about the imagine,
3:02:18 - imagine that I'm an agent
3:02:19 - that I know I will replicate myself tomorrow.
3:02:22 - What should I do now
3:02:23 - so that my agents tomorrow
3:02:25 - are going to be beneficial
3:02:26 - to the things I want to do now?
3:02:27 - That makes things very complicated.
3:02:29 - Because now you have two agents
3:02:30 - with the same policy,
3:02:31 - and you want them to be friends,
3:02:33 - or maybe you don't want them to be friends.
3:02:35 - So then the actions today
3:02:36 - have to account the fact that you're more,
3:02:37 - you're going to be many.
3:02:39 - Also, not in RL.
3:02:42 - Another more speculative thing,
3:02:44 - like I don't think RL agents care
3:02:46 - at all about anything.
3:02:48 - They're just optimizing some function.
3:02:50 - Can you formalize caring
3:02:52 - when something care about something?
3:02:55 - I hope so, but who knows?
3:02:56 - That's a very hard question.
3:02:58 - I don't think value functions
3:03:01 - or rewards are actually pain
3:03:04 - or pleasure the way humans experience it.
3:03:08 - So I think all of these
3:03:09 - are really, really important problems
3:03:11 - that we need to tackle
3:03:12 - in some way or another.
3:03:13 - And RL, at this vanilla RL,
3:03:16 - like the simple basic RL,
3:03:17 - doesn't give answers to all of this.
3:03:20 - It feels to me that
3:03:22 - if we can face these questions,
3:03:25 - the answer will come basically
3:03:27 - from RL but expanding it.
3:03:28 - Because RL is a good starting point,
3:03:31 - but it's not sufficient.
3:03:32 - So there is a bunch of people,
3:03:34 - including me, trying to expand RL
3:03:36 - to account to these different things.
3:03:38 - But yeah, that's a work in progress.
3:03:42 - And yeah, that's everything for now.
3:03:45 - And I apologize to Bloonya again,
3:03:47 - but it was a good discussion.
