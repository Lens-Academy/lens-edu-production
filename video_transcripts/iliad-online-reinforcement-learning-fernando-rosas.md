---
title: "Reinforcement learning from first principles | Fernando Rosas | ILIAD Intensive, Nov 2026"
channel: "Lens Academy"
url: "https://www.youtube.com/watch?v=y-2FDQndnAA"
private: true
---

So as I was saying, my name is Fernando. I am part of XORlabs and also part of the University of Sussex and Oxford and Imperial. So I have a bit of trouble committing to a place. And today I'm going to be delivering the session. The session today, I put some materials in the Discord to people that saw it. If you didn't see it, that's fine. The structure today is as follows. Now we have a lecture on some stuff. Then you're going to have time for doing some exercises on this material. Then we're going to have a break for lunch. Then we're going to have a second lecture on continuing the ideas and then second set of exercises. And then we have feedback form, wrap up, end. Now, who is familiar with reinforcement learning? Okay, good. So the plan today, if you go jump into classic textbooks on RL,

the first time I did it, I was very uncomfortable because I felt there were so many assumptions and weird stuff that felt a bit like a trick, like a bit like you're making things fit. And it's not even clear if this is true, but the math is sort of beautiful. So it felt a bit like a hack. So this will be my effort to try to explain what are the assumptions behind reinforcement learning. So in the morning, we're going to start from a very, very general way of thinking about preferences. And we are going to understand the assumptions that you have to make in order to arrive to the beginning of reinforcement learning. And then in the afternoon, we're going to present reinforcement learning in an opinionated manner and discuss different aspects relevant to safety. All right. So what is the question? The question is about agents.

So I have the feeling that people, when they think about the I-Safety research, is like neural network interpretability. That's it. How do neural networks work? How do they encode information? Et cetera, et cetera, et cetera. Which is fine, but I feel there is a lot missing there, especially with respect to agents. Because neural networks are this passive thing that are kind of sweeping information through, and that's it. But agents are something a bit different, right? So agents are powerful. The agency has to do with autonomy. So you can give a task, and the thing can do things on its own for a week, and then it comes back and says,

oh, by the way, I probed this whatever conjecture, and I hacked something to it. So they have a lot of capabilities, but at the same time, they have a lot of risks. These two things seem to go hand in hand. Now, to understand the point that I want to go into is agentic risk. So what type of risks comes from agentic systems that are not in non-agentic systems? So what is the difference? And for that way, we need to understand how agent works. And the core of agency, I'm not going to like, what is agency? The final definition that is something people still disagree, and if anyone want to chat about that, I'm happy to do it after the lecture. But we're going to take a basic stance about agency. We're going to say agency is about doing things, which is important because passive predictive

systems are not doing something. They're just predicting, but they're not changing their environment. So doing things is to change your environment. You do something so the environment is different. So they're doing things. They're planning. So they're looking ahead. They're not only doing things because of what happened now, but because what they think will happen tomorrow or maybe in 10 years. And they do it for reasons. What is this for reason thing is because they usually agents don't have access to the whole environment.

They have some noisy signals based on that. They need to make some kind of conjecture on what they think is happening, some kind of belief, some kind of basic updating of some sort. And then condition it on those beliefs. They're going to do something so that that's one basic way to think about agents. They make their mind of what they think is happening and condition it that believes they decide to do something to change the environment to achieve something. And they do things for achieving goals to performing tasks. And that's the question we want to address. What the heck is a goal? And that's sort of the defining line between an agent and a non-agenic system. A non-agenic system doesn't have goals.

They are passive. They just do things. But they are not trying to do something. And that's what the thing we would like to understand. Now, spoiler alert, I will not explain what are goals. That's a super, super, super hard question. But we are going to take a little kind of instead of going ahead to the question, we're going to take a detour to try to face it from the side. So the goal, no pun intended, the goal of the class is not going to be goals, but preferences. And the reason why I like preferences is that goals, if you google online or you chat with Claude or whatever,

you're going to find a lot of definitions of goals. And all of them have pros and cons, et cetera. But preferences is something that I feel is very, very, there is a very good definition, very general, that is very hard to fight against. So that's why I think there's a good start. Is it fair to say preferences are about how the agent behaves? No, we're going to define preferences. If you think this is a bad definition of preference, I would be very happy to hear your thoughts. But in the next slide, we're going to propose a definition of mathematical definition of what preferences are. And we're going to discuss a bit if we think there's a good starting point. And then from there, we're going to take it on.

So the overall trajectory of the lecture is that we're going to start on preferences over trajectories. So some very general definition over sequences of events. And then we're going to do, this is going to be such a general definition that it's going to be very hard to fight against it, but at the same time, it's like whatever, like it's too general. So then you have to start making assumptions on top of that definition. We're going to make a first set of assumptions and we are going to reach something called ordinal utility. If you have no idea what utility means, that's good, you're in the right place. We're going to understand what utility means. Then we're going to make more assumptions and we're going to get to expected utility, which is more structured type of utility.

And then we're going to make more assumptions and we're going to get to rewards and discount factors. And that's sort of the domain of pre-formal learning. So every time we move to the right, we pay assumptions, we get structure back. And the more we go to the right, the more structure the preference has and the more things we can do with it. So the first outcome of all of this is that we're going to understand the assumptions in every step. So this is all like investment and return. Are you willing to pay that price for what you're going to get back? And then it's about making choices and once you know what you're getting in, so you can choose if this is appropriate for what you want to do or not. So that's the first outcome to understand the assumptions in every step.

And also to distinguish preference from utility from reward. So these are words that in our daily life we might confuse or use in this thing. Like assuming they are kind of the same, but here they are going to have very technical, very different technical meanings. So that's also another goal. So let's start from the beginning, basic setting. We will have an agent that is observing the world and is acting. We're going to assume there is a set of observations that the agent could receive and there is a set of actions that the agent could perform. And now to make our life very simple, we're going to assume both things are coming from finite sets. Why? Just because I'm very lazy.

We're going to want to start from a very simple setting, then we can extend it for whatever you want. But just to start from simple, we are going to make that assumption. These things are finite. So let's say the agent can choose between 10 actions at every time step. So there are 10 actions and they have to think, oh, I do this or this or this or this. And as a consequence of the action, the agent is going to receive feedback from the environment. What you're assuming is that the possible things that the agent could see as a consequence of the action is going to be also coming from a finite set. Right? This is an assumption just to make the math very simple.

Now, we're a one-step interaction between the environment, the agent and the environment is that the environment, the agent is doing something and is receiving something back. So this is a tuple of one element from the observation set and one element from the action set. This is one round. And of course, there can be many rounds. So we're going to consider finite trajectories of actions and observations. So this is a history of things. So I did this, this is what I saw. I did that, this is what I saw. And I do a sequence of actions.

I get a sequence of observations as feedback. And you can characterize that with a trajectory on that space. So that's a history. This is a finite history. And we are going to consider all finite histories of whatever different lengths. This is going to be our set over which we are going to be working. When you define O2, doesn't it have to be correlated with O1 and A1? So here there is no statistics. So there's no correlation. This is all sets. So far, we're going to get to distributions of that in a second. For now, this is just set theory.

Can a set of actions change depending on what you observe? So the question is, can the set of actions change because of what the observations? In general, it can. Just to make life easy, we're going to say the set of actions is constant. But maybe there are some trajectories that will never happen. That's sort of a different way to get the same result. When you formalize things, you can formalize situations where you say, because I see this, then I can't do that or things like that. But just to have a simple formalism, we are going to not take. What does n equal to infinity mean here? So the question is, what is the meaning of n equal to infinity? The set in the bottom is a limit.

So we're never reaching the infinity. So for this setting, we're not. So this is a limit. So what we're saying with this formula is that we're taking all sequences of all finite length. But we're not considering infinite sequences. You can. And it's sort of the same thing. But just for having a simple thing in our brains, this is all finite. All right. Is it all clear, more or less? The way I think of this set is the set of possible experiences that the agent could have. Of different lengths of different things that the agent did,

and different things that happened, and stuff like that. So it's like you fix. One thing that is important to realize, we are fixing the interface between the agent and the environment. So that's a big discussion. How do you know where the agent finished and where the environment ends? And how are the ways they interact? So all of that is fixed, is given. The question of finding those interfaces, that's a big question. We're not going to address it. We're taking that as an initial point. Is there an ordering?

Does each action follow an observation? Yeah, good question. In principle, we would need to define an ordering. So either the action happened before or the observation happened before for the same integer. So for example, you have O1, A1. The usual assumption is that one happened before the other, even though they have the same index. We can assume that the observation happened before the action. It doesn't matter, as long as you have a consistent ordering. So for example, in this setting, yeah, this is a bit inconsistent. So the H start from 1, but then the N start from 0.

I don't know, it's all right. So here we're indexing from 1. I don't know why we could start from 0, but we're indexing from 1. And for the notation, it seems that we're starting from O and then A and then O and then A. So we're kind of assuming that time has an origin. There's a big bang. And after the big bang, the agent receives an input. And only after that takes the first action and then receives the second input. So this is a kind of a modeling choice. The important thing is that you have an ordering and then you're consistent with it over time. People in the literature take different orderings, depending on the paper. You just need to check which ordering is happening.

Yeah. So yeah, there has to be an ordering. And in this case, just to say it again, the first observation is happening kind of out of the blue. And then the second observation happens as a consequence of the first action. And we're assuming that nothing happened before. If the second step follows the first action, doesn't that mean they're correlated? Yeah, but for talking about correlation, you need statistics. Yes. So the question was, is, for example, A1 depending on O1. So is the first action that I take depending on the first observation? The intuition is that yes, of course, the agent is kind of acting because of what is observing. And intuitively, this should be captured by some kind of correlation.

But so far, we don't have a probability structure in the setting. We just have sets. So this will come, but not yet. For now, it's just realizations. Yes. Any other question at this point? Great. So this is where the set and a preference will be an or some kind of comparison between within trajectory. So you're going to say, I have these two trajectories to two experiences. And sometimes I like this one more than that one. That's it.

No assumptions. Yes. Good question. So an ordering has a lot of properties. We are not, in principle, going to enforce those properties. And the question is, should we? Why? What do we gain? What do we lose? Isn't the preference relation at least reflexive and transitive? We are going to talk a lot about this action. So all of that is coming.

So the question was, ordering relationship has special properties like transitivity. All of that is the things we're going to be discussing, like should preferences be transitive and stuff like that. Yes. To have a preference, wouldn't the agent need to see the whole trajectory to see into the future? Yeah, that's a good question. The question is, for having a preference, should you know the endpoint of the trajectory? Yes. So that's an interesting question. It depends a bit on the setting. So there are scenarios with an end.

And it can be even that the whole histories are going to eventually finish at 100. And they are playing a game, and it's going to have 100 steps, then it finish. And then it might be that the agent only cares about the outcome of the game. So then the whole preference should be predicated only on the final thing. And everything happened before doesn't matter. In principle, you could mold that with this framework. That's a specific type of preference. It could be that the agent is a bit weird. It's like, no, the process is the thing, and it's not the destination. And then the ordering is completely different. You can also model it like this. So the nice thing of this framework is that you can model whatever.

You can even model inconsistent preferences. And this is the kind of thing we're going to talk. You could have an agent that prefers to go here and then to go here, and it's completely inconsistent, and it's a mess. That's also a preference, and we can model it. Could a preference be reaching an endpoint by the shortest path? So this is a very, very flexible framework, and we can basically represent anything. Also, we haven't said, like, operationally, what does it mean to prefer something? Like, does it mean that you're willing to pay money or what? We're not going to specify that, but the intuition is that that is cashed out in some way. But our interest is only here.

This is the basic premise. What type of assumptions do we need to make in order to get something out of this? Because this is too general. Is this something the agent knows as an input, or is it scored on at the end? Yeah, good question. The question is, is this something that you want to impose in the agent, or is this something coming from the agent? In principle, it can be both. So one option could be, it depends on the situation. Like, maybe somebody built a robot, and I would like to know what are the preferences implicit in the robot, and then I have to speak with the robot, or make it do things,

and then I check what kind of action it's taking. Or maybe I'm a designer, and I have some preferences, and I would like the robot to have my same preferences. So the question is, then, how do I embed the preference into the robot? These are two different settings. We are not going to talk about that. This is all the general thing about preferences. And then, when we understand all of this assumption, we can get to this more next step question. So this is the definition. Now, with this very basic definition, we can have some things for free. So, for example, if I prefer h over h prime,

and I also prefer h prime over h, that means that I'm indifferent about them. They're the same. And if I prefer h over h prime, but I don't prefer h prime over h, this is a strict preference. So we have indifference and strict preferences out of this basic definition. Note that it's different to be indifferent from not wanting to compare to fix. This is an important distinction. So maybe there are two outcomes, and either I don't know what I prefer,

or I don't want to choose. That's a valid position. And it's different from being indifferent to this or that. So in one case, you have both directions. In the other case, you have neither direction. And from the assumptions, you are not forcing that thing have to be comparable. Maybe many things are incomparable. For example, we can think of two extreme preferences. In one extreme, an agent don't want to make any comparison. It's like maximally uncomutal. That's a preference.

It's not very interesting, but it's a preference. In the other extreme, we could have an agent that compares everything with everything. It's completely indifferent to anything. That's a kind of nihilist agent. Like, yeah, whatever. And these are completely extreme opposites, right? And that's the difference between indifference and incomparable. When we bring this to RL, won't the preferences keep changing? We are underlying this. That is a dynamical process. Spoiler alert.

We're not going to use the dynamics for very long until the end of the lecture. And at the end, it's going to come back and it's going to take a more dynamical form. All right. Yes. So we want to know what kind of properties we could want to ask for different preferences and what are the consequences of those properties. And with that, we're going to build some sense of good preferences, bad preferences, what is desirable for a preference,

what is not desirable, things like that. So all of this is part of the aim of what we're doing. So in principle, we're not making any assumption on this. This is like a relation, basically. So some a, b pairs are in the set of the thing, and that's it. So we are not assuming absolutely nothing. And the only thing I'm saying is that from this relation, we can derive notions of indifference and strict preference. So far, we haven't done almost anything. And at this point, the relation doesn't need to be complete. So there are things that might be incomparable.

Doesn't need to be transitive, so we can have loops. We're going to talk about that. Doesn't need to be expressible as a number that you're maximizing or anything like that. So what kind of problems a preference could have? What is a bad preference? And I'm going to put three types of problems from not very problematic to problematic. The first problem is, we call it representability failure. So maybe the preference is sort of weird, so there's no way to express it in a compressed way. So the only way to explain my preference is to say,

oh, I prefer a, b, and b over set, and block. You have to list it, but it's not very compressible. So this is a problem. It's not a huge problem, but it's sort of a mild problem. It would be nice to have a compressible way to express your preferences. But yeah, so middle problem, let's say. A worse problem is maybe because of your preferences, you're leaving money in the table in a way. So like when you decide how to act based on your preferences, the idea that the preferences guide your choices. And because of the structure of the preferences,

we're going to talk more about this. Maybe the kind of things you end up doing is not bad, but you could do better. And there are things that you could have done, but you're not doing. So you're not acting optimally in some way. So this is sort of an intermediate problem, self-defeat. So you're kind of not pushing yourself to what you could be. Now, the bigger problem is what is called vulnerability. That means non-transitivity, basically. So if you have loops, like I prefer h1 over h2, I prefer h2 over h3, I prefer h3 over h1.

This is allowed by the definition. Yeah, I have this cycle and I am vulnerable for problems. For example, imagine that I prefer being in my home over Lisa, but I prefer being in the seaside over my home. But for some reason, I prefer to be in Lisa over the seaside. Then a taxi guy comes and say, oh, I can drive you to this place if you pay me 10 pounds. And he's like, oh, yeah, because I prefer to go there from here. So I pay 10 pounds. Then I go to the next place. Another taxi driver driving me to the second place. And then I start speeding endlessly,

paying all my money in taxes until I'm broke. That is a consequence of an inconsistent preference. And that's why they usually have a bad reputation. Yes. I know people like that. So there is a big debate about theoretical preferences. And rationality, ideal rationality, and to what degree humans follow that. And that's a very interesting topic. Yes, question. Some of this is unclear to me. Will it be explained later? That will be explained in detail.

What do you mean by policy? Policy means how actions are taken. So from this stream of experiences, the observations are not under your control or the control of the agent. And the actions are under control of the agent. So the agent is choosing how to act. The policy is like the rule on how you choose your actions, condition on what have happened before. But we are going to go very much in detail into that. So that's also coming. Yes. What does the dominance part mean better in every state of the world?

So the dominance means there is a policy that you always do better than the other policy. So you have two alternative ways of acting. And usually, policies are conditioned on the state of the world. So if it's raining, I do that. If it's sunny, I do that. So there is a conditional action, conditional observations or states of the world. And then this is sort of a vector. So very often, policies are incomparable because in some contexts, you do better. But in some contexts, you do worse. So dominance means you're always doing better in every possible context. Why is that a problem? Doesn't it just show the agent isn't finding the best solution?

I said we're going from inconvenience to mild issues. Like you could do better to problems, real problems like vulnerability. So the intermediate is not like a serious problem, but it's something that maybe you don't want. There was another question. So these properties are there so we can add more structure later? With that, we're going to be a bit more clear. What are we getting from every assumption? And then maybe you can make a judgment again. And if that's a good investment or not. We are kind of we haven't even take the first step yet. So maybe you have to wait a bit.

Any other question? I see why we don't enforce transitivity, but why not assume reflexivity? What do we gain? Yeah, that's a fair point. I think I never thought about that. I think everything is sort of assuming that everything is reflective. Like it would be weird to be not indifferent about the same thing. Right. So I think reflective is an implicit assumption. Yeah, good. Good point. Is a trade in action here?

So you have to be very clear that the rest of the lecture will be focused on representability, which has some interesting consequences. We're talking about vulnerability. You need some notion, some extra notions like trading. Like what are you willing to do to go from one thing less preferred to a more preferred thing? And then you need more structure. You need money or some resource that is cars. You need a way to exchange money between. So you need a much more complicated setting. We're not going to go there because this is like extremely basic to put the setting. So if you want to do that, you have to understand everything we're going to talk today. So that's why we're going to stay in level one.

So trading is where eventually we want to go, but to go there, we first need to do the more simple stuff. In RL trajectories can't repeat because time moves on. So how can you return to the same trajectory? You're not returning. You are considering counterfactuals. It's like if this happened or if that happened, what would make me more happy? I see. All right. Okay, now I see. All right. So the money pump, I explained already with the three things and it's bad.

One thing that is sort of interesting about money pump, are you familiar with physics and the second law of thermodynamics by any chance? I always think of money pumps as you cannot... The second law is means that nature is transitive. You cannot money pump nature, right? So if you could have... If you could kind of push nature around four states or three states and you could extract something out of that circle, that means that you're kind of extracting something that you can do it indefinitely and then you have like perpetual mobility, etc. So that's one example. Is the payment money or time?

Now, the vulnerabilities from issues that we don't want from preferences, let's focus on things we would like from preferences. The first one is representation results. So it would be nice to... This would be dual from the other ones. It would be nice to have a preference and be able to express it very precisely. It's like, oh, what I'm doing is actually I want to be rich. So all my actions are in order to maximize the amount of money in my bank account. Or I want to be... I don't know. Like, you know, that means there is a very compressed way to say that your preferences are days. And we're going to see how that ensures some...

Like, for example, if you're maximizing a function, you cannot be non-transitive. For example, we're going to go into that. So representation is nice. Then coherence is a bit stronger than representation. Representation just means there is this convenient way to explain the preferences. Coherence means if you violate some properties, there is some penalty. So for example, money pumps and stuff like that. These are stronger results about preferences. If you could show that some type of preferences are bad for the agent because of money pumps, representation results are the simplest you can prove because you just need the preference structure to have coherence results. You need a bigger machinery.

As we spoke before, you need some kind of definition of trading and money, etc. So it is richer. The strongest type of results are called selection results. This means if there is an environment and there are many agents and they are competing for resources or something like that, there are some preferences that are going to go extinct. So you're not going to see them because they are so bad that agents have this preference die. Because of that, conversely, you could say these are the preferences that survive and these are the ones that I expect to see because of the conditions of the setting. So this is the strongest type of results for preferences. You can see that it needs even more structure. So you need a notion of survival and a notion of competition. You need coherence structure but even more structure.

So these are results from weaker to stronger. We would like to go as strong as possible but strength doesn't come for free. You need more structure and that's a pain. So we're not going to do that. We're going to stay in the first part. It's just about how can we represent preferences in different ways and what are the consequences. But it's important to that one naturally kind of is very easy to try to jump levels and try to get more implications than what we can and it's good to know this, to have this distinction in the back of your brain. Is it reasonable to expect that things should kind of percolate down? So for example, if you have a representation result, then maybe that makes you less vulnerable, more coherent, and then maybe more likely to survive.

So those are very likely intuitions. And there is a big discussion if you go in less wrong and Google some about selection. So there's a big discussions about what is the current status about selection theorems. So I think the intuition is right but it's very unclear how these things, like is it really necessary that you can say anything about selection purely from representation? These are all kind of things that people are discussing actively now. Do the selection results only apply to a single agent in a fixed environment? I think it could if you have like a fixed environment. So a fixed environment, so maybe you have other agents in the environment, but you assume that what they're doing is fixed. So for you it's just an environment and then you see if you die or not. So it's sort of a, you know, it's sort of a mutation,

but you don't need collaboration necessarily. That's one way of thinking. Yes. All right. So now that we know that, let's start thinking about actions and representation. So we are in the representation world and we want to know what type of assumptions we need to make in the preference and what type of representation we can get out of those actions. The first action we're going to discuss is completeness. Completeness means for any two trajectories, they're comparable. I either like this or I like that more or both, but there is always a way to compare them. What I said before, incomparability is different from indifference. We discussed already.

If a completeness fails, it means that there are outcomes that I really don't want to say anything about them. This is the first action. The second action we already also talk a little bit about transitivity. It means if I like H over H prime and I prefer H prime over H prime prime, I prefer H over H prime prime. So there are no loops. There are no cycles. If it fails, the intuition I have with this is that your local judgments don't need to kind of come together into a global judgment, which is sort of not great. The failure of this is money pumps.

For me, it's very insightful if you know calculus and corals-free vector fields and all of that. You have a vector field and sometimes vector fields can represent as differentials of potentials. This is sort of similar. If you have a, the professors are like the vectors, like how you would like to move from here to here. Then you're asking, can I explain the whole vector field as coming from a single potential? For that, you need to have those rotations. It's very, very related. Actually, there is a way to formalize it with some versions of that

from continuous calculus to discrete. We're not going to discuss that, but I find very useful to think of transitivity as forbidding rotations in your vector field. That was a question? Yes. Correct. So this means if you have two outcomes, there is one, you will have something to say about two outcomes. These are basic actions. The question is, what do we get out of them? What do we get?

It's something called ordinal utility. What does it mean? If we assume these two things, then there is a function, there is a mapping from the set of trajectories to numbers such that I prefer h over h prime if and only if the function, the number, is larger than the other number. Is transitivity a reasonable assumption? An agent that isn't very smart might go round in cycles. So one argument to say why transitivity is reasonable is some kind of selection argument.

So you say, if I have a competitive environment and some agent has inconsistent preferences so it's not transitive, it might be killed by other agents that have transitivity, so they cannot be exploited. And then you would expect not so many agents to be non-transitive. Now, it's a complicated issue because, as somebody said, humans sometimes are not transitive. But it's sort of tricky because, for example, you could say, oh, I prefer, I don't know, to read books over sleeping. Sometimes I prefer to sleep over reading. But if I take into account the time of the day,

then that changes because, you know, so there are some cases where transitivity means that the space over which you are taking preferences have to be expanded and then it becomes non-transitive. So sometimes you can kind of fix it by considering more aspects. Yeah. In a long time. Now, I'm not arguing that this is an important observation. I'm not arguing that we should assume transitivity. The only thing I'm saying is, if we do, there are some consequences. So, in my mind, what we're doing is just understanding the consequences of different assumptions.

Now, one useful outcome of having, for example, a utility is that if you want to build an agent and you want the agent to follow your preferences, if you're able to express your preferences as a utility, then you can tell the agent maximize this function. So it's easier for training an agent on some preference if you can compress the preference and explain it in a very concise way. So that's one reason. Wait, then, I'm going to add the order. The host is not going to hold. Yeah, I mean, if it's countable, I think it does.

If it's uncountable, I don't remember. There might be an exercise about that in the exercise sheet. I don't remember. Good question. Conserve quantity? I don't know. So the potential is the thing you're maximizing, but that's not conserved. Right. So yeah, I don't know. Good question. Yeah, I think you can do it. Please don't do it.

Yeah, you know, yes. Don't we usually reward an outcome rather than a whole trajectory? How can an agent prefer an entire trajectory? Well, because, for example, if you only care what you observe and winning the game or, you know, I think website. For example, imagine that, for whatever reason, you only care about preferences of length 10. That's fine. You just have a different set over which you have the same assumptions. Now, from all the trajectory, you could say, I will only judge things depending on the last observation.

And everything else doesn't matter. This still holds. Right. So you can still kind of feed it into this framework. Other questions in the back? Sorry. Can you get a bit silent to hear the question? Sorry, I don't hear you. Can you implement the system policies in the function? Good question. Not necessarily. Yeah, very good question. So the question is, the preferences and ordering between trajectories,

and this has to do with actions and etc, etc. So are we assuming that preferences are implementable as policies? I think if you take the space of every possible policy, including normal policies and etc, you can always implement whatever. Now, in specific contexts, like in reformer learning, usually we assume marker policies, and maybe some preferences are not implementable. So yeah, that's an interesting question. There is some research on this. I can point out if you want. Other questions? All right.

So we have this basic result. It's relatively simple. The point here is that this is ordinal, because if you take a nonlinear, but monotonic transformation, the function still works. So you cannot say nothing about the number itself. So the difference between two outcomes is like two units, or 10 units, it doesn't matter. It's only about the ordering that the function imposes in the set. It's interesting that if you impose transitivity and not completeness, you can prove that you are going to get a vector, like a multidimensional utility.

So the utility function is going to be a number, a few numbers. And that means that sometimes vectors, the ordering has to be like total dominance. So sometimes the vectors are not going to be comparable. So that comes out of just transitivity. And what completeness gives is that you can collapse those many dimensions into a single one to be at the total order. It's not finite dimensional, is it? Yes, it could be infinite dimensional. I mean, here, yeah, it's not because we're considering tri-excercises. Any questions? So this is pretty simple.

I think there is exercises in the... So I put in the Discord, I hope you have access. There is lecture notes of all this content with a bit more details and references, et cetera. At the end of the lecture notes, there are exercises. I think there is an exercise to prove this. And I think there's something about infinite sets. I don't remember. We can check. But then you can prove it. This proof is relatively simple. The proofs that come later are a bit more complicated. So here's where we are.

We have two axioms that are reasonable. We might not want to take them, but if we do take them, we get this very concise way to express preferences, which is nice. Now, what happens if we have mixtures of events? Like, for example, what if we have apples or cookies or one half apple, one half cookie? So there's a stochastic thing that I'm opening a box and maybe I have cookies or apples. How do I reason about that? And one question you could ask, imagine I prefer chocolate over apples over... No, I prefer cookies over apples. So chocolate over cookies over apples.

Is there a mixture between chocolates and apples so that I'm indifferent to cookies? Like, for example, here, like with the average of x and set that are the extreme. Are they equivalent to set or are they not? Should I... How can I reason about these kind of things? So from the previous framework, we don't know in principle. And the idea is what type of assumptions we can make in order to use the mixture structure into the preference. So what we're going to do now, we're going to extend a bit the framework. So before it was the preference what over sets, over things. Now it's going to be over mixtures.

So now we introduce probabilities. So we're going to have the set of things as before, but we're going to have probabilities over that set. So if we have two trajectories, now we also have the possibility of having one trajectory, one half, another trajectory, another half. So we are kind of completing the thing. The previous element still leave in the set because those are the delta functions over that history. But we also have mixtures. So we have more things than before that we have to compare. Does mixing trajectories mean joining them together?

Not concatenation is like you flip a coin. And if it lands in one way, you take one trajectory, it goes the other way, you choose the other trajectory. Yes. So it's uncertainty. The classic examples are, do you prefer a million dollars now? Or do you prefer one half, $10 million and one half zero? And then it's risk aversion. Like, are you going to get the bet and risk to get more? Or do you prefer to be sure even if you get less? Your example seems to be about outcomes, but the framework talks about trajectories. How does it fit?

But those outcomes are trajectories. Like they are trajectories of length one or zero. Like you could say I get the first action observation and I'm in different direction. I just care about the observation. So that still fits here. Can outcomes be combined, like preferring a flight and a hotel together? Yeah, that's interesting. So the question here is, can we have some notion of compositionality of outcomes and then reasonable preferences of compositionality? Not explicitly. That's a very good question.

So the only way you could do it is that there are some outcomes that are actually the composition of other outcomes. But I don't know of actions related with compositionality, but that's a very interesting idea. So the only way you could reason is that they are kind of embedded in the outcomes themselves. But they are not explicitly out. And I haven't thought about actions that could use that algebraic structure. That would be pretty interesting. Thank you. Any other questions? So now we have this expanded set of outcomes

and we want to reason about them. And the question is, what type of actions could we take on how preferences relate with mixtures so that something comes out? So the lotaries are these mixtures of delta events. And a short trajectory is the thing. So we spoke about that. We have a mix of lotaries. So if you have one mixture, you can mix two mixtures the way we know. So we're not assuming the next action is fixed. We allow mixed strategies. Yeah, now we're allowing any mixture.

It's very, very general. Then you can specify if you want and restrict the set where you have preferences etc. But we're very, very gentle. So there's a setting. So one way of thinking about lotaries is about coin flips. We already discussed. So you flip a coin and depending on that, you get different outcomes. So what are the axioms that we're going to take? And this brings to something called von Neumann-Morgesten result. Somebody mentioned it already. This is the basics of economics.

And these are four axioms that will give a structure to a preference over lotaries. So the first axiom we know it already completeness. We know what it is. Second axiom transitivity, we also know it. And we know that from these two axioms, you are getting ordinal utility. So transitivity gives us multi-dimensional utility completeness collapses into a single number. Now we have two more axioms. Third axiom is continuity. That we're going to discuss in detail, but this is a third axiom. And then a fourth axiom independent.

So don't worry about the description. The idea here, we had two axiom before. We are adding two more. And out of that, we're going to get some result. What is the result? Is that we're going to have a cardinal utility. So one thing is that before we couldn't reason about these are like two units preferred over the other. Now we can in some way that we're going to discuss. And also, there is a nice relationship between the utility and the expectation operation. So the utility, the function that express our preferences is going to be as expected utility over the basic events.

You remember that the setting here is a mixture of underlying basic events. So we're going to define a function over the events. You did a number over every event. And then the preference was here and expectation over that. I got lost on the definition of a lottery. What is delta? Delta is a probability. And this event is going to happen for sure. That is probability is one over that thing and zero over anything else. Yeah, it's a set of numbers that sum up to one. And five runs over all subsets. Over the index that you are mixing.

All right, so now we have to do two things. We need to explain properly what are the two new actions. And then explain properly what are the consequences. Could you still get this function for an uncountable set using a countable dense subset? So the first action, the third action, because we have to the third action is continuity. And this has to do with the thing we said before about I prefer chocolate over cookies over apples. And the action says there is a mixture between the two extremes, between the thing I like the most and the thing that I like the least. There is a mixture such that I'm indifferent with respect to the thing in the middle. There is always a mixture. Right, so for example, maybe apples are just in the middle. Sorry, cookies are just in the middle.

So then 50-50, maybe cookies are very in towards apples. So the mixture is zero nine, zero one. But there is always a value for which this holds. Is this reasonable? The intuition is that nothing is infinitely better or infinitely worse than something else. And one intuition that I used to think about when this breaks. Imagine, for example, you have this preference that I like chocolate over cookies and I like cookies over Holocaust. Right, so I do. So then the question is, what is the ratio of Holocaust and chocolate that I'm indifferent to cookies? And the answer is nothing.

As long as the bad scenario has non-zero probability, I don't like that. So then that breaks continuity. Right, so this is one kind of extreme example. But this is the kind of things that break continuity when you have outcomes that simply are incomparable to each other. What is the consequence of having break-off continuity? This is sort of non-standard, but if you break continuity and you keep the other axioms, you're going to have a utility function. But the utility function is not going to be in the real numbers. It's going to be in the hyper reals that you have, like a copy of the reals here and another copy here. And everything here is larger than the one below.

Another way to say the same thing is a lexicographical ordering over vectors. So you have a few dimensions of utility. And the first dimension decides. And if the first dimension don't decide, it's different than you got the second dimension that one decide, and then you go like that. This is also in a multi-agent setting. You can say this is a dictatorship. So the first agent decides, and then the second decides. It's sort of the same idea. This is what happens when you break continuity. Yes, I don't know if I understand the question,

but let me go over the notation in detail. So you have these three mixtures. These are mu, nu, and eta are mixtures. I have a preference like that. And the question is, is there a mixture, there's a number between zero and one, such that if I mix the one, the thing I like the most and the least, I'm indifferent to the one. When you say you prefer mu, do you mean over every possible nu? No, no. That's a good question. The question is, when I prefer a lottery over another lottery, lotteries are mixtures over primitive events.

So do I mean that I prefer every event than the first lottery is given probability over every event that the second lottery is given probabilities? And the answer is no. The setting here is that we have a preference over mixtures. So before we had a preference over events, now we expand the... I mean, the set of mixtures is also a set. Strictly speaking, we can just apply the second framing. The first framework to kind of a different set. So we are expanding the set over which we have preferences. Now we have direct preference over mixtures.

And that means maybe if you give me the choice of having half probability of getting chocolate or getting nothing, versus having a preference over two mixtures. The simplex isn't countable. So does the utility results still apply? Before we were always avoiding the non-countable thing, because it's too confusing. Now we have a partial order over a non-countable thing, because even if X... So again, just to repeat, this is the setting here. So we have X as a set of events, so primitive events. And then we have basically the simplex over this evidence.

So all the mixtures. And even if X or H is countable, then there is no guarantee. I mean, in general, the mixture is not going to be countable, because it's a continuous mixture. So now we have a preference over a non-continuous set, and things are going to be fine. This is the result of von Neumann-Morgensen, that we are going to have a utility set. Can you say in plain English what mu, nu and epsilon would be in an example? Yeah, but that's fine, because those are mixtures.

I mean, the previous example works, because there are mixtures, although there are trivial mixtures. Right? It's a point of explanation. Wait for the next action, and that will give an answer. The interesting thing was... Yes, yeah, yeah. That's an example that breaks continuity. Yes. Yeah, so the first question was, can you give an example...

So the example we're giving here is on events, or on deltas on events, and somebody was asking, can you give an example with proper mixtures that break continuity? And my answer was, I'm going to give one in the next slide. So let's go to the next slide. What is the fourth action? The fourth action is called independence. And here, the setting is, I have two mixtures, I prefer mu over nu, and there is a third mixture.

And what we're assuming is, if I mix both things with the same degree, with this third thing, my preference shouldn't change. So I prefer chocolate over cookies. Now I say, what if you have one half chocolate or one half apples, or one half cookies and one half apples? And I should still prefer the first mixture over the second mixture. Right? Also, relatively...

This is interesting. This sounds very reasonable, but this is the most discussed axiom. There is a very beautiful post in left-wrong. I think it's cited in the write-up. It's called about the independence axiom. And the argument is that there are good reasons to break independence, and that gives a lot of rationalities instead of a single one. In the same way that in Euclid geometry, you break the parallel axiom

and you get non-exhilarion geometry. So this is the one that people usually hit. But it sounds very reasonable. So the independence is what gives the linear averaging. So continuity... If you have continuity, you know that the utility is going to be in the real numbers instead of the hyper-reals or lexicographical weird stuff. Independence is what gives you the global utility is an expected utility.

This is what you get from this axiom. And when does it fail? It fails. For example, this is... Imagine that somebody says, do you prefer to have $100 for sure right now or flip a coin and get 250? What would you prefer? So a lot of people prefer 100 over the 250 just because of risk aversion. So I prefer to be sure about this. But then I ask a second question.

Would you imagine that you have one in a 100 chance of getting $100 for sure? Sorry. One in a 100 chance to get $100 versus one in 200 chance of getting 250. And then people flip and say, no, no, no, I go for... And the reason is like, okay, it's super unlikely. So I might take the chance. And this is a mixture in the same way as the axiom before.

And this is usually in human experiments, people usually switch from... In the first they go to the safe case and for the second they take more risk. So this is an example where independence is not satisfied. And if independence is not satisfied, the averaging part breaks down. So what do we get? If we assume that our preference over mixtures satisfy these four axioms, we have this von Neumann-Morgesten

representation result. This is a big result from von Neumann because he did basically everything, right? And it's highly non-trivial because it is in continuous sets also. So the first result is that we have an existence result. It says you prefer... So again, to recapitulate the setting, we have mixtures and we have a preference over mixtures and that preference satisfy four axioms.

Continuity, transitivity, reconcliteness and independence. If it does, then the preference can be... There is a function over the small set x, not the simplex, over the primitive events such that I prefer mixture mu over nu if the expected value of that function over mu is higher than the expected value over nu. And this is the whole expected utility maximization story. So that means agents that have preferences

that satisfy the four von Neumann-Morgesten axioms, their preferences can be expressed as if they are maximizing an expected utility. It doesn't mean that they are doing that. This is an important point because I used to hate this result and say, oh, this economy is they want to put money into everything. But they're not saying people are maximizing utility. It means they are as if maximizing utility. So I can express their preferences as if they are doing this,

even though the mechanism over which they take choice might be completely different. Right? So this is a first result. The second result is about uniqueness. Like to what degree this utility function is unique, is not unique. And the equivalent class of solutions is up to linear affine transformation. So you can put an offset to the preference, nothing changes

because you are just giving the same offset to everything or you can expand the utilities with a non-negative constant. That's also the same. But any non-linear transformation breaks the result. This is one of the reasons to kind of suspect that this is more than ordinal. Right? Because before utility was ordinal, any money to any transformation was fine. Now that is not anymore true because then basically because of continuity,

like where the mixtures are, etc, etc. The, to keep the, if you take a non-linear transformation, you still have a function that express your utility, but it's not an expected value anymore. You're breaking the nice relationship with the expectation. Right? So these are the two things we gain from assuming those four axioms. Should we assume the four axioms? Depends on the setting.

Maybe you don't. But now we basically know exactly what we lose if we lose any of the four. Right? So if we lose completeness, we have a vector instead of a scalar. If we lose continuity, we have hyper reals or lexicographical. If we lose independence, it's not an expectation anymore. So you can break separate things depending on the setting

and you know what you're losing if you're doing it. And if you lose transitivity, you have no utility at all. Question? Yeah. Yeah. Is this theorem separate from the earlier one about ordinal utility? Yeah. It's a different result. And they're proved separately.

Yes. The question was, can you... Like to what degree the previous result and these are the same? And to what degree the discussion we had before about uncountable sets, can you kind of solve it with this result? And the answer is, you cannot solve it because this is uncountable, but this is a mixture.

So it's a very specific structure. So things are a little bit different. I don't know. I haven't thought too much about the uncountable extension. We can discuss more about it later if you're interested. But I don't have it in the top of my head. Yes? What is mu here? A trajectory or something like a strategy? Mu is a mixture of tri-actories.

Sorry, sorry, sorry. Wait. Mu is not a function of x. X is... The function takes the inputs in x. So the tri-actories. But not a mixture. Yes, yes, yes. Yeah. Good question. So here, mu of x, mu is a...

Yeah, this is a bit of an abuse of notation. So mu is a lottery. And lotteries are mixtures of deltas on fundamental events. So we are... Yes. So we are defining here mu of x as the coefficient of that mixture to that fundamental event. To be scaled. Yes, it's a number. These are scalar numbers.

These are also scalar numbers. So this is kind of a dot product between the two things. Yes. So mu of x is the weight of that trajectory over that mixture. Thank you for the... For the clarification. Any other questions? Yes, one more. I'm still confused. Mu and nu already cover the trajectories.

So what does the right-hand side add? The question is, so mu is a mixture of deltas over x and these are the coefficients of that mixture. And then you are applying a function over each of the fundamental events. You're turning them into real numbers. In principle, they can be whatever. So this is a distribution. This is a distribution also. Now these are numbers. Yes. But one way to think about this,

these are mixtures and these are objects that are a bit weird. But I have preferences over them. And then I map each of these to a number via this function. So I take the function over the fundamental elements and then it has expectations. So now I have two numbers. And then the preference is even only if those two numbers are ordered. How do you get a preference over mixtures from a preference over trajectories?

Yeah, you don't derive. It's not that you have a preference over trajectories and then you magically get a preference over mixtures. That would be... Yeah, that's an interesting question. So the question is, there are kind of two questions implicitly here. One is, are you saying that... Because here we have basic events and then we have mixtures. First question, if we have preferences over the primitive events,

can we from there infer a preference over mixtures? The answer is no. The preference over mixture is richer. You need to specify it in some way. This theorem says if that preference satisfied the forexions, it can be expressed this way. Now the second question was implicitly, could we go the other way? Could we assume that the preference is of this form and then induce a preference over mixtures from preferences over underlying events?

And the answer is yes, but it will naturally satisfy the forexions because of the construction. So this is one way to expand kind of a local preference to a global preference over mixtures. You can do it in different ways that will not satisfy the axioms, but that way of doing it will, by construction, satisfy the axioms. Good. So what do we have so far? We have some axioms that gives us ordinal utility

and the same axioms plus two more that gives us bin-anum utilities or cardinal utilities. So the first one is preserves it. So it's weaker, it's only about the ranking. Any inner linear transformation works. It cannot display meaningful gaps between preferences. Like you cannot tell like, oh, I like this much, much more than this one. You just like it more. You cannot express that. With the bin-anum utility, you can have is a richer description

because the gaps between preferences mean something. And because of that, the equivalent class of functions that will express the preference is smaller because you have to keep the scale. Now, to finish, they now come back to the time issue. And so where's the time and how can we put the time back into the story? Like what kind of assumptions could we do over time so that we take something out of the temporal structure? If one ordering fits many utility functions,

won't each give a different ordering on lotteries? It's a linear combination. But in principle, if a preference over events don't extend in a unique way to a preference over lotteries. So, and that's exactly why. Once you've chosen a utility function, doesn't that give a unique extension? Yeah, but as long as you assume that your utility function in the first place was cardinal, that you take very seriously the numbers in the first place. Because if you have an ordinal utility over the single event,

you can take any linear transformation, you have the same preference, but the numbers change a lot. If now you apply the trick to expand this to the mixtures, the numbers you choose are going to make a big difference. So you have to be careful about that. You have to choose the right thing to expand, because if you do a linear transformation, you expand, you're going to get a different preference. Yeah. Yes.

If you have an ordinal utility, can you transform it like this too? I couldn't hear the question. Yeah, I'm... So, it's the question, how can you turn an ordinal utility into a cardinal utility? What is cardinal utility? So, cardinal utility is something that the difference, the numerical difference between the value of two events means something. Like, maybe you have three events,

and one is zero, the other is one, the other is 10. So, when you prefer it over one unit, that will be performed by nine units. Does that mean something or not? For an ordinal utility, that means nothing. For a cardinal utility, that means something. So, you're going to prefer more... There's more difference when you have more units than not. So, one way to think about this would be, yeah, you can take seriously the units of some representation of ordinal utility, and then you can kind of treat it as a cardinal utility.

Now, cardinal utility, you can only cache the number difference when you have mixtures. So, you need to have a mixture setting in order to actually use cardinal utilities. Now, if you have a richer setting with prices and transactions, etc., you could make use of the utility value in other ways. But because we are in this very restricted setting, the only way in which you can use those numbers are with the mixtures. Good.

So, now, how do we use structure, temporal structure, and what we're going to do is the following. Now, we're going to embrace time. So, we have trajectories, and we're going to have an operation of extending a trajectory. So, let's say, remember, t is o, a. So, it's an observation and an action. So, this operation, t times h, means you have a trajectory that now starts with t and then continues with h. And the question is, how does extending changes the utility?

So, we're going to define r as the change that is produced by extending a trajectory by something that happened in the beginning. So, h is another trajectory. h is a trajectory. t is a trajectory of length one. And now we're composing them. We're concatenating. And the question is, what is the difference that makes by extending this thing by t? And the basic question is,

is that difference local or global? This is kind of what we're going to get. Like, in principle, that difference depends on t and on h. Depends on what you're doing now and also depends on what will happen later. And the action that we're going to bake in is to make this independent on h. So that the value of a whole trajectory is a sum of instantaneous values that do not depend on the future. And that's what we want.

Right? So, again, we have one transition. We have a continuation. This trajectory of some length, we concatenate. We have the whole thing that first happened this, then happens that we have the utility of the concatenation. We have the utility without the concatenation. And we're taking that difference. And we're asking what type of assumptions could we make such that r depends on t and don't depend on h.

We are ending at the beginning. Yes. To the front. Yes. Yeah. And the reason, the first time I encountered it, I found we are like, why don't we put t at the end? That would be more natural, right? But what we want is non-anticipated. It's like,

I want the value of t to depend on t and not on what will happen later. And that's why we're composing this way. So what the condition we're going to assume, this is a fifth action, is this one. We're going to say, if I have t fixed and I have two continuations, I continue it by mu or I continue by mu, how these continuations differ from each other. And of course they can differ

because the continuation is different and I'm taking the value of the whole thing. I'm going to say, this is proportional to the value of mu and the value of mu. Let's say there are trajectories, the notation is a bit misleading, but let's say there are trajectories to make it simple. And so this is an axiom. And note, we are assuming proportionality.

We're not saying it's exactly the same. We're saying it's proportional and there is this gamma coefficient. So if the gamma is one, it means that the... So basically we're saying here, how much difference it means to have the same beginning and different ending. And we're saying here, if gamma is one, it means the difference is the same

if things will happen now. So basically it means, if things happen later or now, the value is sort of the same. So gamma once means, time do not discount value. The value is equivalent depending independently of when it happens. If gamma is smaller than one, it means that future differences are dumped in some way. And if gamma is zero,

it means future differences don't matter at all. And these are choices that we will be able to make. So this is one. And now there's a little slide on how this... So let's... This is the definition of R. Now we take R of t, h and t, h prime. By replacing this by the definition,

we get this. And by the axiom, that is zero. And that means that R do not depend on... This is zero, so do not depend on h. This is just to say, how that previous axiom guarantees what we wanted, meaning R depends on t and not in the continuation. Now, at this point, this axiom, at least for me, feels a bit more complicated.

The others are very like, yeah, sure, I understand, simple. These are a bit more complicated. Two caveats about that before the question. The first is, Von Neumann-Morgesten was in the 60s. It is a very classic result. This axiom came a year ago, or two ideas ago. This is a word from people in DeepMind that were wondering, what type of extension do we need

to do to Von Neumann in order to get more things out of time. So first thing, it is very new. And for some reason, nobody thought about it before. Second point, they prove in the paper, the references in the notes, that this is going to be an if and only if. So this axiom works, and if it works, this axiom holds.

So there's a necessity that makes it a bit less arbitrary. Although I agree, it's a bit much more complicated than the previous ones. Yeah, so this is a very good example. This is an example where this will break. So maybe at time t, you buy Coca Cola, you drink it, that gives you happiness.

But after a year, you're broke and you say, oh damn, I should have brought Coca Cola. So then it kind of fits back. So that's an example where this breaks. But it just means you shouldn't do this. So. Works might be considered. Yes. So basically, if you can guarantee this, it means that the happiness

that Coca Cola gives you now cannot be overshadowed by the future. It's already given. And if this is not true, optimization is very complicated. Because you have to consider what will happen later. So the whole problem becomes very, very complicated. And this is an assumption that RL will not, RL will assume this to be true.

And that makes everything tractable. And I mean, it's a good point to think like, is this a reasonable assumption? Maybe it's not a reasonable assumption. So. So now under these five axioms, we can decompose this utility as a local utility plus the rest of the value times this gamma factor. Right?

And this, the important thing is that if we have a trajectory given by n interactions, we can decompose it in this way. So it has a very nice algebraic formula. The, the benefit I get from this history is a sum of benefits that I get from every instant of time. The benefit I get now from history is everything of that discounted from how far in the future that will happen.

Gamma can be one if I don't care about the future of the present or can be zero if I only care about the present and things like that. But this is a way of kind of localizing the value of a long trajectory into things that happen Can you repeat the intuition for the axiom in words? What was the... So in my mind, the intuition is that I would like this R, sorry,

I would like this R to be localized in time. So I would like this difference to... So here I'm defining R to be how different is to have this history or this history. And so that this history can be expressed as this. Or the... What I would like is this utility to be kind of the sum of local utilities happen every time. So it's like the composition over time. And if I can do that, then a lot of optimization avenues open to me.

And that's what we will discuss after too much. And it looks a bit weird and complicated. Please read the notes. Please read the paper if you want. It's a very good paper, very well written. And what is interesting, as I said, is that if you want... So this is an important formula, this one. So if you want this formula to be true, that means the utility of a trajectory to be decomposable at this type of sum,

you can prove this implies the axiom. So the axiom is not an arbitrary axiom that is sufficient for getting this, but it's also necessary. So that for me gives strength to that choice. Otherwise, you'll be like, yeah, that's sort of a weird way of getting it, but sure, it works. But you can prove also that the other way. So we will go very much in depth into that point up to the lunch. Basically, this allows you to solve the problem.

And you have a fixed point equation and you can prove that optimal policies exist and you can find them and you find algorithms. So this decomposition is what opens the door for all kinds of... Do RL properly. And is what you're saying, like you are simplifying decision making, you can do optimal decision making step by step. That's basically the assumption with some Markovianity guarantee.

I think you can prove that this is optimal over anything else, but we will discuss that after lunch. So let me wrap up. Sorry, this took longer than expected, but I think the discussion has been good. I hope has been useful. So let's summarize the lecture. So first, we started with a preference. This is something that I find very hard to fight against. How can you say,

I don't want to use preference, this is too restrictive. Like it's so general that I think it's a good starting point. But then we start making assumptions and each assumption, there are reasons to reject it in specific settings. But if we can embrace them, then we get things out. So if we assume completeness and transitivity,

we get ordinal utility. So we can express our preference in a more compact way with this number that we're maximizing, etc. If we can embrace continuity and independence, we can express it as an expected utility. That is a very compact way to express preferences over an uncontrollable number of things.

And if we can further assume this fit axiom about continuation of trajectories and all of that, we can furthermore express this preference as this local reward functions and a discount factor. So all of this, we are paying money, we're embracing assumptions and we're getting something out of it. And my hope is that now you can understand very clearly

what are you paying and what are you getting out. And then you can make good choices. If you're modeling something or you're studying a system, is this assumption reasonable? So then is this an expected utility maximizer? I really don't like that people tend to say utility maximizer equal rationality. I think that's completely nonsense. Like it's just a consequence

of a number of assumptions that under some conditions they hold, but under some they don't. So hopefully now you have a clear picture of all these choices that you have. And now some thoughts just to wrap up. So as we have more and more powerful AI systems, are they going to become expected utility maximizers or not? Now some people can't take it for granted. But now that you know exactly, so let's say they're going to have preferences.

That's kind of reasonable. Then you can start thinking, are the preferences of this super AI systems are going to satisfy the four axioms or not? Why? Usually in AI we tend to train systems with reformer learning. And reformer learning is basically assuming the five axioms here. So is that a good idea? Is that a desirable thing? Or would we want to break

some of these assumptions for some reasons? So instead of giving rewards and say optimize this reward, every time you're doing that, this is sort of interesting. Like every time you're training a system, this is a reward maximize it. You're assuming that the preferences that are going to come out are going to satisfy these five axioms. So is that a desirable thing when you build AI systems?

Or is there reasons to throw away some of these assumptions? For example, would it be a good idea to have incompleteness between some options? Would it be a good idea to have non-continuity? So to have this thing that really hate Holocaust, maybe. Because otherwise they are trading everything.

Everything is tradeable depending on the mixtures, right? Now, RHF, is it providing ordinal utility? Is it providing a cardinal utility? Or implications of this? So these are some thoughts in the write-up that is in the Discord. At the end of the write-up, there are exercises. Some exercises in the first part are technical. And the idea is that

if you go over the exercises, you are going to get a deeper understanding of all of these ideas. So basically, I have walked you through these ideas. But if you know, some of the exercises are proof, some of these results, with some guidance, or see different settings. So it's going to give you

more hands-off experience on these ideas. Then there is a second set of questions that is more open-ended of this type of things. Like, oh, think about how this thing relates to alignment and stuff like that. So you can choose how you want to spend the time between this. You can either read the notes

or you can focus on the exercises of the first type or the second type. Up to you. So from here, we are done with the first lecture, which took basically much longer than I expected, but it was fun. Anything from the right of time if they can be in proof, this, that we know,

the right of this material, the polishing of it, and the session. So very, very useful. And so the plan now, what we did in the morning is to start from this insanely general thing that is sort of broken-ended with the proof. And then we start making assumptions and we kind of

get a better understanding on different functions led to different work shows, specifications, and different representations of the program. So now we are going to kind of start from a different angle to explain what is informed learning, how is it worth, etc. And we're going to see how

we're going to embrace the implications of the five actions. So this is longer than if you go to a round doing jumps, jumps straight into it. There will be no discussion of what the person says or anything like that. So now at least better perspective on how this assumption about that.

But the main one interesting is that we're going to propose a problem that looks insanely hard and we're going to be able to show that it can be solved and we're going to find algorithms because of all these assumptions that are making. And that's pretty much what I'm saying. So I expect you have

the encounter of supervised learning in your life. Right. No, never. Well, so the idea of supervised learning is that you're imitating something. Right. So for example, your network that has to decide when cuts are present in an image or not. Very important.

And you get a bunch of examples. In this image, there's no kind of so we got a lot of training samples and then eventually you learn by any patient. So that's what supervised learning is it also provides because you're kind of probably not something or that you're

a supervisor. Yes. And for this to work, you have to have a lot of training data. So somebody has to go over the painful exercise of labeling that's on the lack of of season has and images. Also, the the agent has been trained in this sort of fictitious section of

item where everything is cleared is normal writing before the agent goes to a real world to try anything that people have not done before. So there is a very distinct phase of training and then deployment. The another characteristic is that the data that is being used

of training usually independent is I.T. So if I have a bunch of images, I assume images are sampled from the same sort which are kind of equivalent. There's no correlation and different experiences. It's very important. And the other important point of possible

is that like everything about prediction, you're just trying to guess what is going to happen. You might get it right. You might get it wrong. But whatever you do, whatever you do when you are predicting is not affecting the environment. It is not affecting

the future of your task. So maybe you say, oh, I think this is what happened or you say this is not what's happening. And your choice is not going to affect your next decision. And because that you don't need to plan ahead. You don't need to plan at all because planning

is necessary when there is feedback between what I'm doing now and what I will see tomorrow. Right. Sorry for that. Yes. Hopefully when we have it yet, it will not happen. So yeah, so this is super important.

There is a discussion sometimes like our pre-trained transformers agents because they are trying to do something. They're trying to predict and there is a reward. There is all right. I'm very wrong. So in that perspective, that kind of agents. The key thing is that

if they get the wrong prediction, they're not going to affect the next task that they have to do. Like, oh, I got it wrong. From like now I have a new situation to predict. Being an agent, when they are interacting with the environment,

if you do the wrong turn, maybe you will never be able to undo it and then you are wrong. So I actually have no consequences and because of that, sometimes you have to do something that is bad today but it's great tomorrow. And that doesn't happen in prediction.

So that's one of the key things that may predict the planning. The I don't think that much more interesting with this a lot more difficult. So this is what supervised learning is. And so that's supervised. Now, what is

very important to learning and how is it different from the supervised learning before and then everything gets in time. So, for example, let's say that today I do something and I get a very hard time. In that outcome that I get today,

I did I go because what I did today or maybe because I suddenly did five years ago. So the attribution of what actually makes the difference is pretty hard. You got things that come with it. Another thing that is carbon important is that there's no ground

truth in the supervised learning in the training data there is a ground truth but you're trying too much. Here you're doing stuff and you're doing some stuff and you're getting some performance and then maybe you can do better. Or maybe not, but there is no after bound on the performance. In supervised learning,

you're going to do better on the training. Right. So if I assume is as a level of accuracy, this discriminating cats, you can do better than that because the better you can afford is to do as well as the training data. Here you're not trying

to imitate that training data. You're just trying to maximize the world. For some way in the game of go, you're trying to be better at playing golf. And eventually you can become better than any human that have ever existed. So that's one thing that is sort of exciting

but we're not out of bound by the quality of the training. You just do stuff you try to throw and eventually you go better. That makes it hard in the sense that how good I can do. Making some scenarios is not a clear way to help around. Like, could I keep going infinitely better?

How do I work to stop that? Another thing that is interesting in a rattle is a distinction, very infinite distinction between exploration and exploitation. So because my actions affect the environment, sometimes I'm doing something that is giving me some reward. So I'm kind of performing well. I was performing

so much work before. So I kind of did. But maybe, you know, the graphs in the net were so I should do something to change them so that tomorrow I'm going to do it in bed. And that's really hard. Like how do you know if you should stick with what you know and exploit what you know

before you should start doing random things that look much worse and they are much worse than what the bad thing you could do now. But that really leads to much better performance in the long term. How could they do that? And that's a very daily life situation, right?

Like imagine like tonight you can choose all the restaurants in London. Like you can choose any business from the club. And you know that there's a special that is full of really nice. So should you go there every night? Not really. But I think on your good time. But also maybe there is a place

that you don't know that have something even better. But in order to find a place you have to mess it up a lot of times. And so are you going to do that? But yeah. The other interesting distinction is that there's no serious operation between training and the kind of thing you do when you're learning

and when you're deployed is the same. So that's another thing. You're not the kind of the kindergarten or the ground truth and then you go to the world. You are in the world in the beginning and you try to do that in some way in the program. Another thing is that it's something that will work

with probably a little bit of what they say. In the case of maximizing not dying, the feedback you get before you die is very sparse. So that kind of problem is very difficult. So you have this problem of sparse rewards in some cases then you only get very little signals

on the good stuff. And then that makes the problem very hard and that technique is very difficult. But that's another thing that also doesn't happen in the legal tests. Now, one thing that is interesting is that when you start thinking about the form of learning, maybe you would say, yeah, it's about agents, right?

And what are agents and how do we build them? In the ground, it's sort of not so much like that in a very strange way. How well is form is obsessed with environments more than agents. We do one see later in the next slide or so we're going to describe environments and description is very rich

has many bottom-up parts and the very thorough description of environments. And then we're going to describe the agent on dating site like very small. And that is sort of a disciplinary bias. So we know this field has this obsession to very much specify the task in such a way that the description of the agent

is very, very minimal, which is good in a sense, but also it will leave some very impoverished understanding of what an agent is. That is, they put it later in the chat that did some papers discussing this thing and how like, for example, from a mathematical perspective, what is an agent like?

What is the object like? What type signature? We don't know. Partially because the type signature of a problem of environment, I think we know and this is where I'm going to explain next. But agents are the descriptions that are real beings are very impoverished and that would be unfair. But we both know.

So environments are fully described. The typical canonical description is a Markov decision process. This is something we were talking about. Agents are reflected as a policy. How to act even in this situation. Is that an agent? I don't think so. An agent much richer than a policy. But in a realm that's it. And yeah, we will discuss a bit more about that later.

Another thing that is interesting in a realm is dualism. Like they call it some kind of practitioner agents. Like, you know, the car that they have to super, they know the mind and the body is not being able to let it out. So it's a bit similar. Like the agent is not part of the environment. The environment is a thing

that you're trying to control and you do things and something happens. The agent is this decision point that is not embodied, is floating, is a completely different type of thing from the environment. And that also makes no sense. But for example, you cannot talk from a self-modifying agent. That doesn't feel.

And we need that, right? For 11, because if you have an asset thing that you have worked like something, that already is not a good framework for that. So there's a number of limitations we will discuss on this right side. But so these are kind of weaknesses, but there are a lot of good things about working.

So why is there a part of this? Why can't we just fold in self-modification into a positive action? So the question is, why can't we just fold in self-modification as a action? And then so the argument would be maybe the state of the agent can be part. It has a variable and then you throw it to the

environment. So you say the environment is describing the infrastructure of the agent. And then an action would be modified at the point of the environment based avoid the agent. So I think there's a subtle distinction between accommodating my fork and truly explaining.

So it can accommodate by force. But I feel it's a bit like forcing in and you don't really see how this is different from the experience. You end up with the same option. Which is so they're not compiling with the formulating. Why is it definitely this based? So let's say,

so as I said, we're going to focus on the requirements and a little bit on the very little to focus on. So how are we describing the requirements? The requirements are described. This is the simplest type of environment or also you can call it a task. And as a market decision

process, as I said, these are very rich. There are five objects stacked together to describe a market decision process. So the first, these are the five objects here. The first two objects are so S and A. Those are sets. These are the sets we spoke about in the morning.

So the same of possible states of the environment. The set of possible actions are there. They didn't look okay. For finite LPs, those sets are finite. Everything's simple. But yes, that's things that they need to do states that the environment could

transition to. Then we need some dynamics for the environment. This is a kernel transition project that they as inputs the state of the current state of the environment and the current action that they are discovering and gives the distribution for the next state of the environment.

So if the environment is in state S and the current option is A, conditional data probability for the next state of the environment is S is sub. So the next step is autodrathal. The next step is stochastic. And the stochasticity is determined by this distribution. It could be deterministic

and then the distribution is a delta. Is S the same as O from this morning? What's the question? So the question here was, is S the same as O in the morning? Or sort of? So in the morning we had, as I said, we had the actions and

the observations, right? So I mean, this is the assumption we're going to make here, or explicit assumption, is that the observation accounts for everything. The agent observes everything that is important to be observed so that the dynamics of the environment are more hot.

So this is, for example, you're playing chess. You're observing everything you need to learn to play chess. There is no hidden variable that's not normal for you. Or there are other situations where this also makes sense. Now, if you are a small

agent in a large environment, it's a very un-proxisting assumption. That means that the core, for the dynamics of what you see in the observations are not going to be more proven. Then you need an object that is a little bit more complicated than an NTP. Some people are

O and NTP partially observed market decision processes, which is the same thing, a little bit more complicated. I don't, we are not going to get into that, but if we understand well NTPs, then understanding one of the pieces is

a bit of an exception. It's a simpler version with a strong assumption that we are serving everything that has matters for the current task, which gives the, which allows us to assume that the dynamics are more proven in this sense. Like everything I need to know about the next state

is given by the previous state of the action. And the state of the action, sorry, the state of the environment is something that is available for the agent when it has to take a decision. So the agent can see the state of the environment and based on that and decide to do

A or B also. I have three questions. The first one I think is just an observation. It seems T is written by slight abuse of notation, right, because it should be like T as A is a distribution picked from Delta S that describes this conditional probability distribution. So it should be T as A

if you want to be like very percent. But the other questions are this. So when you consider this discount function gamma, you don't take one. So because in case of one there is some problem and you want to avoid it. Yeah, but then so the second question was why haven't got here? Let me find the other question.

Yeah, it was going on. So we have the T is the component that specifies the dynamics of the environment, how the environment reacts to actions. And because we are assuming full probability we only need this distribution. We don't need the distribution of like the four and the four.

Then we have our world functions that for this is a remember this is the R that we had before. Yeah. So in the previous session R depended on T but that was due at O to my S not O to my A. One observation one action here is a little bit more general. We are allowing it to depend

on one state, one action on one state. That means we are potentially allowing you to depend not only on the state that I depend on the action I do but also in my transition tool. I could throw away that second one, but this is a bit more than wrong. So this is a function that

if I know where I am, what I do, then where I avoid, that big number that is a term I try to optimize. And then we have this discount factor that is the same gamma that we saw before. And to answer the question now, as you can see, we are allowing gamma to be 0

and we're not allowing gamma to be 1. It's an important reason for that but the information will come up quickly. What do you mean by delta? Delta is the distribution, the set of distributions over the set of events. So for every s, comma, a, you are signed a distribution. See, I guess when gamma is 1,

then there is no incentive for the program to stop. Just wrong. No, it's a bit more supple. So the answer is that if it is an operator, then it's a contraction and if it is a contraction, you have a new solution. But it will come in the first place. Can you make an example of this fact that given a state

of action, there is several problem or next states, because I think in chess, though, I think action and it's very different. So in mind, there is a grid world. A grid world is like you're walking around and just come in, you're like simple.

The positions are discrete. It's like a case. So I can go to the right, to the left, and different. Then imagine that you have to go from A to B. So in principle, the shortest, you will take the shortest path and the reward is to get it through every time you are not

going to the destination, you get randomized. So maximizing the work means minimizing the small time. So you're looking for a short time. Now, imagine that the dynamics are deterministic. So if I go to the left, I go to the left, then the solution is sufficient. So let's say A here, B here,

and they start passing the whole form. But the line below is sort of a path. Fire. Do not want to go. And let's say now to make the problem interesting, there is some probability that if you decide to go to the left, or to the left, then there's a chance

that actually you will go to this wind, or this slippery. So then the question is, should you risk, go to hell, or would you like to take a detour so that you avoid to a fault of fire? So this kind of, in general, distribution in the dictionary

of ground, like there are stochasticity, noise, things that you can't control. So even if you do this, it's also the data more than our burning. Expend of factors, kind of. Okay. Expend of factors in general.

Okay. How do you recover? Can you recover these out of action five in the total sector, or because it's drastic, it's not important. So this is the question, if I can recover the dynamics of the environment from a trajectory?

Yeah, from having the utility function that satisfies its actions from one to five in the print use. So the question is, if I have a utility function that specifies an ordering over calipari's, yes, and I recover a length of it. Yes.

Yeah, but you can receive the images. Sorry, what? So that is a very good question. So the question is, how the calipari ordering, or preferences, related to Markov decision puzzles? The answer is, every MGP establishes an ordering over distance.

So wherever it would be, you have an order. Now, a more interesting question is, what is the equivalent class of MDPs that videos and order? For example, if I change their reward function, would I necessarily change the ordering? Or maybe they're kind of getting symmetry, they're things that can

transform the reward and actually nothing changes. There are actually a few of them. This is what it has been doing before. There's a way of having a sparse rewards program. So this thing that you only know that you're dead at the end and that's too late. And there are ways to transform the reward function so that you get better terms before.

So you get more signal, but the whole ordering is still exactly the same. This is called reward shaping. I mean, there's a whole literature and it's very well understood, like what are the expectations that you can change the rewards, why are you keeping everything else? Now, if you're starting with dynamic, that maybe reach,

yeah, there's something people still do. I'm a bit confused as of the definition of the reward function here. Why do you, so why are we looking at the future when we want the S of now and the X of the next action? Why not N? Can we send that to? Yeah, so. If you manage that.

Yes, so the question is why the reward function only depends on the state now and tomorrow and before and after. Is that the question? Yeah. So this is related with the assumption from before. So if you don't take the fifth assumption, the axiom, sorry, then you are allowed to have rewards depending on everything.

Then you can guarantee that their reward only depends on only the present number, less, less, less. But if you don't take the fixed axiom, then actually reward loses its meaning, because I think its meaning is in representations that it gives. So the the the form trick here is by taking an assumption over the utility

of the story, we can decompose the utility as the sum of local rewards. And the fact that there were only depend on this will allow us to find an algorithm to solve this problem. That will become clear in the border of these nodes. Like how you can solve this thing. Because if you have a general problem without the utility being the proposal, then that's

impossible to solve. Very simple. So the transition function makes it that action. Yeah. And then the transition to this is no of the anecdotal stuff. And this is a final set. So we're really transitioning which to be vulnerability advanced

functions currently. Because the technology probability of supercomputer probability distribution can push forward random variable for random variable. There's nothing. There's probably nice functions. And we're just transitioning actually knows. Yes, probably the problem

measure, right? Yes. Yeah. I still think that when gamma is wrong, then this utility function goes to infinity. So it's somehow like incentivizing to make like infinite loops because it only increases. Yeah, no question.

But that was And also gamma is here constant. Like it doesn't depend. Yeah, that's also a good observation. In the by the previous assumption, assumption, actually number five, we assume that reports are local and gamma exists. But we're not assuming that doesn't mean necessarily

that gamma has to be constant over time. So this is a further simplification where we can hear that gamma is actually constant. And that is going to be useful, deported during the next. Other questions? So how do we learn the reward function?

I mean, the reward function, I mean, some kind of in what it says in your market, market, decision, success, and how do we learn? So the word function, the question is, why is there a reward function? How do you come from? How to learn the reward function.

How to learn the the reward function. So the question is how to learn it. Yeah. So there are there basically two settings. One setting where you know the reward function or the designer of the robot know the reward function. For example, we want to build a system

that plays at our games very well. And in that case, it's pretty clear that you want to maximize the score that you're getting in the game. So the work function is kind of hopeless. So you don't have to think too much about it. Now, in most sense,

the designer knows some kind of behavior. And then we need to infer what is the reward function that do generate that behavior. Is it well-inversed by photolining? Like, I'm going to turn rewards into behavior. Inversed are all there's behavior in the words. So the way typically

works in practice is that you end up shaping some reward by hand that you think will give rise to the behavior you want. But then what happens in practice is that very often I want the behavior. I build that reward. I train the system to learn the reward. And very often this chain

of things go wrong. And then you have a word hacking and word hardening and a lot of things. That actually this chain of events that you want your behavior to be represented by the behavior the robot learns, the robot learns something different. And then you're very unhappy. So if we know the reward function and the model is designed

to generate the parallel or dynamic key, right? That does, let me translate a bit more and that's what we've got. So now this is the problem. The MDB is the setting, the environment is the situation that the environment is taking. Now the agent in this setting is a policy. What is a policy? A policy is a distribution,

conditional distribution that for a given state, so depending on the state word handling is, gives a distribution or actions. So that means, and implicitly this means what they should do in every situation. So this is the environment, this is the agent. And you can see it's very symmetric.

The agent is like one line of the person pulling and they aren't much more popular. So now the way it works in practice is that at every time, they send it between agent and environment. So the agent samples the distribution of the policy. So the environment is in a given state. That given state

gives a distribution of actions. The agent samples that distribution, generates the actions that it will do. It does the action, then the environment samples its own distribution over the noise. Given the action that was sampled from the policy, and that generates the next state of the environment and the reward that they need

to get out of that round. So this is the way this works. For example, an action, for example, a state, and the reward. For example, an action, for example, a state. Okay, this represent this. Like concretely, should states be taught of as like a bunch of different pictures

and then actions is zero one and your reward is one. It is a cat and zero is not. Is that like the kind of thing? Yeah, so the question is, if you imagine that the environment are images and the action is either a cat or not. Can we frame supervised learning in this side? And the answer is yes. But the critical thing is that

when the action is a guess that you're making, that guess is going to instill in the reward. Couldn't image classification be RL2? You make a guess and get a reward if it's right. But the main problem is that in standard supervised learning, when you sample the next image, that will not depend

on the previous image or in your guess. So there is no accumulation of things. And because of that, you mean if you get the same action, the same image and you can do it again. Well, it will be. So I mean, there are different ways to turn supervised learning a little bit to learn. But the key point is that

the action that you are doing at the moment is affecting the future state. And maybe there are some states that give a lot of reward, but maybe you can only access them if you do 100 actions in the right sequence only to get them after 100. So there is a lot of planning ahead that could be useful to do. And the planning ahead

is the thing that doesn't exist in supervised learning. What's the question? The question is, if I have now not one agent, but multiple agents interacting with each other, can I model them with an MDP? There are different ways to do it. It depends a little bit on, for example, let's say there are two agents.

And let's say one of the agents, I'm one agent, and there is another agent, and the other agent has a fixed policy. So it's fixed the way the other agent is playing. Then it is an MDP. Because basically the agent is part of the environment. Done. So it's the same object. The more complicated question is,

what if the policy of the second agent is not fixed? So then you could say there's an MDP, but the action is actually two actions. And you have two policies. You have one policy that generates the first part of the action, another policy that generates the second part of the action. And then you have questions like, can these two policies be coordinated?

And then suddenly you are in game theory. Like, can you coordinate? Or is it a zero sum game? Or a team game? Et cetera, et cetera. Yes. So the question is, what now if the environment is a lot of other agents? So the other agents are my environment. Can this work? And the answer is the same.

If the policy of the other agents is fixed, yes. Or if you can take some kind of mint fill approximation or something like that, then you could model it like this. But the more subtle and complicated question is, what if the, let's say, because the assumption is that the agent is going to be changing the policy over time

because it's learning. And is the other agent is going to react to that? And that's when things get tricky, because maybe I was doing that, but now I'm doing this and then the agent is realizing, oh, this person is not doing that. So it should change. And then the whole is sort of an active environment that is reacting to how you change.

And that's an assumption that is a way of this, because here the environment is stationary, basically. It cannot track. Just checking, shouldn't that RT plus one be a capital R? Yes. Implicitly here, S is a realizations and capitals are random variables. Or sometimes function,

there's a bit inconsistency. The agent is given the reward too, but it only acts on the state. So what happens to the reward? But it seems that the agent only needs S. The agent doesn't seem to react to R. So what is going on? So R is going to, what we're going to do now is to say the policy pie is going to be changing over time.

And the updating of the policy depends on the reward. So it's kind of like giving R also to the policy. Yes. So the reward is what guides how to improve the policy. Because the goal of the agent is to maximize reward. So this is the way it looks graphically. So you have the agent,

the agent does an action, the that triggers a reward and a state that goes back to the agent and then the agent decides to do another action. And so one thing is what they, and they're kind of two levels for the agent. One is what the agent is doing at the moment and the other one is the policy

that the agent is following at the moment. And the learning doesn't happen at the level of what actions are taken, but more what policy is being followed. And our rally is about improving your policy. Is it fair to replace pie with pie t since the policy changes over time? So one way to do this

would be to say pie is pie t. So at different points, the distribution pie changes. Now, what is what the agent is trying to do? So we're saying the agent is going to change pie in order to do better. What is to do better? What is the goal of data? What is their function that is being maximized?

So as we know from the assumption before, we're going to assume that there is this reward that you can get one reward now and one tomorrow and depending on what you will do tomorrow, etc, etc. So and you have the sum of the future rewards with this gamma. This is what we saw

at the end of the first session. And the problem is, if you jump to RL, they're going to throw you in your face this formula and it's like deal with it. This is the assumption we're making. And at least I, when I first encountered that, I was not very happy. So hopefully the whole action story makes you a bit more understand

where this formula is coming from. So this is the one we want to maximize. Now, this is a random variable in principle, right? Because maybe you know the state where you are. Maybe you know the action that you will do, but that will trigger a future state of the environment that might be stochastic.

And maybe your future action is stochastic. So the rewards of the future are completely random. And how can you maximize today this random variable? Then you kind of do that. You have to maximize some property of the random variable. So J is a random variable. There's a mean, there's a distribution, etc.

So the standard choice in reformer learning is to maximize the expectation. Why? Why not? Like you could maximize the variance or no, but people typically maximize the expectation. There's a whole thing called distributional RL where they do things with the whole distribution of J instead of just the first moment.

But this is the standard approach. So this is the problem. How to find the policy that will give the maximum expectation of J? And that sounds very hard because you are taking an infinite number of random variables and taking the expectation. So even calculating the expectation for a given policy sounds very difficult.

And also, this is very important, the distribution of J depends on pi. If I change pi, the whole distribution of J changes also. And that's the thing you are maximizing. So the mean value will change because the distribution is changing. So how on earth are you going to play with the policy? And how can you anticipate the effect that the policy will have in J

in this infinite sum so that you can find the best policy that gives the maximum expectation of J? At least for me, that sounds like a really, really hard task. Now, what are the assumptions we have in order to make MDPs nice? One is stationarity. So in principle, we could put a sub t here and say this is Markov but non-homogeneous, right?

But people say, no, that's so complicated. So we're going to make it stationary because that's already hard. So t doesn't change over time. Also, we are assuming that the one-step transition is enough. So it's Markovian. We don't need to keep in memory longer dependencies. So Markovianity, we are assuming. We are also assuming that the policies are Markovian, right?

Because we could assume that the current action depends on the whole history or just say, no, forget about that. And the fourth is what is called the reward hypothesis. This is interesting. It says, all that we mean by goals and purposes can be well thought as the maximization of expected value of the cumulative sum

of a received scalar signal. This is written by Rich Sutton. I don't know if you know Sutton. Sutton is the god of Turing Award a few years ago. And this reward hypothesis is basically saying everything you could want to model about goals can be modeled with rewards. And this is going to be

for those. And now you know exactly the assumptions that are made in order to do this. So you could disagree and say, no, no, no, no, no. Actually, the goals I want to consider don't satisfy the five axioms of these breaks. And there's a big debate in the field about is this a good hypothesis?

Is not. So at face value is obviously not true, right? But maybe you can accommodate things in order to make it work and big discussion about this. Now, how do we solve this? Like, these are the kind of things I think if you put me in an island for 40 years with food and with some paper and you tell me solve this,

I don't think I would ever do it. For me, it sounds hopeless. And there is a solution which I find quite remarkable. So why? How do we do this? The first step to solve MDPs is to define something called value functions. So, so far we have talked about preferences, about utilities,

about rewards. And I have been using the term value in an informal way. This is the formal definition of value in brain form learning, very specific, is the idea is to say which states are more valuable or less valuable. And the way you define this is so we care about j,

but we are lazy, so we care only about the mean of j, we don't care about the variance. So we care about the expectation of j. And we're going to take the expectation of j condition on the current state of the world. So the value function tells us if you're in state S and if you're following policy pi, what is the expected future reward you're going to get?

Let's expect it, discounted sum of future rewards. This j thing. So if we have a policy, if somebody gives me a policy and there is an MDP, it's very hard to tell is this a good policy, is this a bad policy? So a good way to characterize a policy is to calculate this function for every state of the MDP.

And that will tell us how much money we get out of the MDP if we play the game following this policy. So a good policy will have higher values, a bad policy will have lower values. If you have two policies and one value function dominates the other value function, you can say this policy is better than that. Usually they are crossing and then you cannot tell. But if it happens

that the value functions are dominated, there are absolutely no reason to prefer the policy that is being dominated over the policy that dominates. To make it rigorous, shouldn't it be pi zero, the initial policy? No, because the assumption is that you are playing with the same policy over time. Yes, yeah, I didn't say that. So the confusion was that

you have a policy and you are playing repetitively with the same policy. So not only now, but the t plus one, t plus until infinity. And the question is, what is the expected discounted future award if you keep playing with that policy indefinitely? So the value function is saying you're going to get a function, you get a number per state.

And then if you can choose where a state to be, you would choose to be in the state with highest value. Because if you start there, that's the best, you have the best possible future. So that's one interpretation. That interpretation is like a profile of how good the policy is. And it's a very useful way to compare policies.

Because without value function, it's really hard to know which policy is more favorable. But if you have the value function, you can completely compare. And with this, you can already start asking, can I solve the MDP? What does it mean to solve an MDP? To solve an MDP means to find a policy such that the value function is going to be higher

than any other value function of any other policy. That means for any policy you can come, the value function will be dominated by the value function as this optimal policy. Okay, so that's a definition of how to solve an MDP. So natural question, can you, does every MDP has a solution? Is there always an optimal policy

such that if I play, no other policy performs better? Or is it incomparable? Is this differential game theory? No, this is easier. And the answer is yes, if the gamma is smaller than well. We're going to see this in a bit. But it is very surprising that you can prove mathematically there is always an optimal policy that dominates every other policy

in the sense that has higher values than the other one. And this comes all from the assumptions and the structure of the reward function. So, and to do progress with this problem of how do we solve this MDP story, we need two things. One is we would like to be able to prove that solutions exist and then we would like to find algorithms

to find the solutions. Because one thing is to know exists but the other thing is to be able to compute them. For doing the two things, the key thing is something called the Bellman equation. The Bellman equation is an equation that is at the heart of reformer learning and everything comes from here. So what is the idea? We have j,

we know the definition of j and because the gamma is constant and because of the form there is some kind of recurrence relationship. There is a consistency relationship. So j at time t plus 1 has to be equal to this one plus this one with this gamma. There's some kind of sub-similarity and this is absolutely dependent on the specific shape of j. And everything will come out of this.

So now we define values like this and we can apply this equality and now we have the same type of recurrence for values. So is there one more equality? Yes. So if you take the definition, you plug here this and then you do basic arithmetics you're going to find an expression for the value in terms of rewards and value.

In axiom 5 this went forwards but here gt depends on t plus 1. Isn't that backwards? Yes. So the thing is that by assuming stationarity this value here is the... this is also going forward. So the value here is the value in principle the value at the next time point.

But because we are assuming stationarity we can replace this with the same function. So by assuming stationarity we find an expression of v in terms of v. The stationarity come for free from the mark of assumption. No, no, it's an assumption. It's an assumption you have to make. So the key point of this formula is to say there is an expression of v

in terms of v. And by magic of bootstrapping only by knowing the reward and knowing this relationship you can calculate the v, the v function. So this is a self-referential equation and there is going to be one function that satisfies this thing. It's a consistency, self-consistency property. And we're going to be able... If we know only r...

Well, we need to know r, t, pi, and gamma. If we know all of those things and in theory we do know there is a way to do some numerical iteration until you get a fixed point. So basically you can have an operator that you say, okay, v is whatever it is and you start applying this formula. And I'll explain it in a couple of slides. But there is a way to do numerical iteration

until you get something that is stable. And it's self-consistent so it's satisfying this equation and then you say that's v. So this gives you an incredible trick to calculate v out of this self-consistency property. Now, so this is the Bellman equation. It looks a bit ugly but it's actually very pretty, I think. So again, the key thing about the Bellman is this is the value at state s

for the policy pi. And the key thing is that this expression appears again here. So the thing is talking about itself. So it's a function that has to satisfy a property of self-consistency and then it so happens that that's the only thing. I don't know if we will prove but you can prove this is the solution of a fixed point equation. So there's a contraction mapping

and this is the only fixed point that satisfy the contraction. And that's the way you can prove is unique and you can find it. Isn't the policy deterministic in the optimal case? We haven't got to that point. So we're not optimizing nothing yet. What we're doing now is for a given pi for a given policy, we would like to evaluate how good or bad it is.

And for that, we want to compute the value function. So the value function looked like something impossible to calculate because it's an expectation of an infinite sum of future random variables. Now we sort of know a way to calculate it. I haven't given you the algorithm but from here you can derive directly algorithms to compute the value for a given pi. And that we will use to do an optimization.

But we haven't done the optimization yet. So things to note, you can think of the right hand side as an operator applied over B. Right? Like a functional operator to take a function and give you another function. That operator is linear, which is good. So this is a set of linear equations. We can solve this.

There are different techniques to solve this set of linear equations. But you can, I mean, especially the MDP is finite. This is relatively easy to solve. But we can find the value functions. And this going from pi to B is called policy evaluation. You have a policy, you want to evaluate how good it is. This is the way you do it. For as an,

let's take an example of a value function just to make things a bit more concrete. This is an MDP with three states. So we start here and then you have these two other states. There are two actions. Whenever you are here, if you act with this action, you move to here with certainty. Whenever you're here, you apply the other action, you apply here,

you go here with certainty. And if you're here, any action you do, you come back. When you're here, any action you do, you come back. Pretty simple. Now the question is, what is the best action to do at state S0? Should you go to there? Because that's the only action that makes a difference, right? So to solve the MDP

is to decide what should I do in time zero? That's the only decision to be made. So what do you think? Yes. This one. So this silly exercise is just to contrast present reward with future reward, right? Because in this path, you get reward now and you don't get then. Here you don't get now,

but you get after. So there is a bit of planning to do and the planning would be related with how much discounting you are applying. And easy to prove. If gamma is one half, you're indifferent. And if it's one side, you prefer one action. If in the other side, you prefer the other action. In this sense,

gamma can also be interpreted as how forward looking the planning is how much forward looking the agent is. How much importance it gives on long term rewards versus short term rewards. If you have gamma equal to zero, is an agent that is maximizing the present. And I tend to think of this as drug addiction. Like if you like drugs and you don't care about tomorrow,

you do the thing you want to do now, you there are no consequences. In the other extreme, like you can care. I do, I just care on the long term and today doesn't matter. So some religious people are a bit like that. Like they are very, don't spend money because when I retired, this is the kind of things

you can model with gamma. Now, we know now how to, for a given policy, how to evaluate it. This is the type of way you will solve an MDP if you can solve it by hand, by looking at it and thinking about it. What now if I have a big MDP with 100 states and we know how to evaluate

every possible policy we could think of, but the solution is obviously not enumerate every possible policy, evaluate each of them and check manually. There should be a nice algorithm to compute the optimal policy quicker. So for that, there is another development equation. What if the number of states is infinite

or too big to evaluate the policy? There are optimal policies even for continuous spaces. Yeah, no, I think there are some things you have to take. There are a lot of cases where, like for example, if you have a robot and you're trying to, typical thing you want, I don't know if you saw the Robot Olympics,

the robot running very fast, then your robot function too is to go quickly, right? And then the space of things you're optimizing is all the actions that all the limbs could do. So that's high dimensional and continuous. So then you cannot apply this naive Bellman equation approach. But there are a lot of

all reform and learning from the engineering side is how to do that. And it's all based on this anyway. So this is the foundation of everything and then the rest is like engineering tricks to work around continuous spaces or high dimensions, etc, etc. It's actually some basic. Yeah, but I mean,

one thing is theoretically, how can you, for example, prove that in a continuous space you still have a unique optimal, etc, etc. But the other is also algorithmically, because I show here that if you want to compute the value function for a policy, you just do some linear algebra. That doesn't work for continuous states. For that you need to do something different.

But I'll show some algorithms. So what is the, how do you find the best policy? So we said before, a policy is better than other if the value function is always larger. This is the criterion to compare two policies. A policy is optimal if it's better than any other policy. And the theorem is, if you simply take the maximum over every possible policy,

over every possible value, so you take the value function and you optimize over by, you will get some function. The statement is, that function is the value function of some policy. And that policy is, this is called the B-star. And Bédisa-Pietz-Star policy that gives this as a value function. This is a super non-trivial theorem.

We are not going to prove it. But this is a fact. And I would say a very surprising fact there. It's very amazing that every MDP has an optimal policy that... Couldn't there be strange games where the policies just can't be compared? Uncomparable. And this is better for this, better for that. There's no way to win over everything. But for MDPs,

with finite states, absolutely always optimal policy. Yes. How common are optimal policies? Common in what sense? The question is, how common are optimal policies? If I pick a random policy, how likely that policy will be optimal? Yeah, measure zero. So very unlikely to get it. So under some conditions,

there is a single optimal policy, only one. Under some conditions, you have some degeneracies, so there are kind of a one-dimensional set of optimal policies. Depends on the MDP, but in general, they are very long dimensional. So it's very unlikely to be solved by chance. Now, if you have a spectrum of the type of values you get

and the distribution, I don't know. And how easy is it to find an optimal policy? The question is, how easy is it to find optimal policy with the algorithm that I will show is trivial for small MDPs. So then, now there is a theorem that proves existence. How can we find an algorithm to find it? This is based on something

called the optimal Bellman equation instead of the other Bellman equation. This looks very similar. So again, value function here, value function here, the reward is here, the transition is here, pretty similar. If we go to the previous slide, it's almost the same. This is the same.

This is different. So the only difference is that here, we are sampling actions based on the policy that we are evaluating in the optimal Bellman. We are actually choosing the action that maximizes this part. So it's similar, but a little bit different. It's nonlinear because of the maximum.

So it's a bit more annoying to work with, but it can be solved. And again, this is a self-consistent equation. So this is appropriate. This is a, we can think, this is a functional that takes a function and gives another function. And this is a fixed point

of that functional. And this gives us a way to, this is the property that defines optimal value function for. Just to check, are we optimizing a single transition here? No, no, that's a good question. Is are we optimizing a single transition or are we optimizing

actually the whole thing? And this is a very important observation. We're actually optimizing the whole thing. So what we're optimizing is what is the policy that gives me the highest expectation of infinite sum of future rewards. That is what the thing we're solving. So it's not a one decision. It's the policy that if I do it consistently,

I will get the maximum expectation of this kind of future work. The magic of this is that you're transforming a global optimization into a local one. And you can solve it by this trick that looks like a single transition. And this is the magic of the Bellman equation. You are changing something global. Can you get the optimal policy once?

You have the optimal value function. The question is, how do we, even if we could solve this question for what is the optimal value function, now we know the value of the, but it's not trivial how to go from here to the policy, the actual policy. That's the question. How do we do that? And we're going to do that now. So an observation is,

this is the definition of the optimal Bellman equation. Now, this is using here the same thing that is the highest amount of value you can get at every state. Now we can replace that with the value you get for a specific policy. This is going to be smaller by definition because this is larger than any other policy. So this is a bit higher than this.

And if you, now we still have a maximum over the action here, here. So we can replace that with the action that the policy will take. And this goes to here. So this is recapitulating the fact that V star is larger than V pi. That's not super interesting. The thing that is interesting is this. What does 5S mean here? Before it was a distribution.

Good point. So there is an implicit assumption that should be said in the slides, actually. So this equation is for deterministic policies. Now for any policy that is stochastic, you compute the value function. There is a deterministic policy that achieves the same value. So there is always a way to kind of force to switch from a stochastic to a deterministic policy without losing any performance.

So in that sense, this derivation is without the generality, but you need a big footnote to understand why. Yeah, good observation. This is, in this case, this is deterministic policy. I didn't explain how you fix it. So the question, how do you fix it? How do you do that? Yeah, that's a bit more complicated. I just said that this is possible to be done.

But yeah, we can chat about later about that. It's a little bit like if your policy is stochastic, there is always a way to trade things from one action to another. And yeah, I don't know when the top of my head, the procedure. Yes. If you sum over in that equation, what do you get? Sorry, can you say the question again? Doesn't this inequality

also hold for random policies? Yeah, there might be a way to get for random policy. There are different ways to do this. Maybe a safer statement from what I said before is that there is always a deterministic optimal policy. That's something that I'm completely sure about that. So if you have a stochastic optimal policy,

that means that the optimal policy is not unique. And there is always one way to think of this is that there is some kind of gradient, linear gradient in the simplex. And going in one direction is always good. So the optimality is always in a boundary. And it's usually going to be like in a vertex of the simplex, but sometimes it's in the edge and then you have some kind of degree of freedom to change.

And only then you will have non-stochastic optimal policies. So the optimal policy by without loss of generality, you can think of it as a deterministic policy. And then the algorithm we will build, you can safely focus only on deterministic policies as you build up to the optimal policy. And then this derivation is simple. The thing I said before might be true,

but I'm not completely sure now that I think more about it. That the deterministic of any policy. I know you can determine optimal policies. That's for sure. Arbitrary policies, I'm not completely sure. Yeah. A passing comment going from stochastic to deterministic Markov models worked the same way for me. Now, the key observation here

is that if you have, if you can, let's say we have the, we start with some policy, we choose a policy randomly. Now we know how to compute the value function for that policy, right, with this algebra, linear algebra I showed before. So now we can compute we can compute V by now, because of that we can compute this thing. This.

And which is basically this. And if instead of following the action that the policy will suggest, we take a maximum, we choose the action that maximize this expression, we're going to do better than with the original policy. Let me, let me say that again. We throw some dices and we get a random policy. So this is going to be

the starting point to the optimization. Now we know how to go from the optimal policy to the value, sorry, from an arbitrary policy, we have this arbitrary policy is maybe very bad, but this is where we start. There's a way to go from policy to value. So we compute value. Now the value function

is basically this. And we can compute this, but if we can compute this, we can also compute this. And this is going to be better than that. And this suggests that instead of doing this at this state, maybe you should do this. And that gives you a way to take a policy and change it a little bit

and do better than before. So that's called policy improvement. You have a policy. If you compute the value, you're going to learn how to improve, how to do better by, instead of evaluating this, evaluating that. So now we define p prime as the action that maximizes the sum. Based on the policy

of the value function of the original policy. And this gives us a way to go from pi to pi prime such that pi prime is always better or sometimes equal as. How do you do that? You said you change it a little. Yes. So let's say there are five states. Sorry, five actions. So I only need to decide

and 10 states. So all discrete. So you take one state. You take one state here. You compute this. And now you. So this is this number, right? And you know how to compute it. Now, instead of focusing on this action that is fixed, you can try every action in this place and evaluate this quantity

for every possible action. And maybe some actions are better, some actions are worse. But if there is an action that you get higher value here, then the original value, then you should change the outcome of your original policy to this new action. So you can evaluate state by state. You run this game. And in some cases,

you're going to figure out that if you act differently, you would get higher value. Just by trying this expression, but changing this and this. We wanted to break it in the same way. No, kind of. It's a variational thing that you do in order to locally improve your policy. So that's another reason

gamma is less than one. It makes it converge. Yeah, so if you have finite games, if the games finish at some given time always, then you don't need, you kind of have four gamma equal to one. But if you have infinite games, if you don't have gamma, smaller than one, you don't guarantee convergence. So that's the reason.

What if training only visits some of the states? Good question. So the question is, what if we are training and doing things and we don't see everything? We only see a subset of things. Could we get stuck? Is that the question? So the answer is, we're not training

based on experience. We're actually not doing anything. We're assuming that we know P and R and the whole thing. So we don't need to try trial and error anything at all. We sit down, we start doing mathematics, and that's it. So the cool thing with this kind of approach is that you don't need to try things.

You just iterate your Bellman machinery until you get the optimal policy. So again, with this technique, there is a way to start when I have a trial policy and get one that is a little bit better. And now this is called policy improvement. You start with pi, you build the pi, and then you derive pi prime. And we know how to do policy evaluation that is from a pi prime,

we now could compute D of pi prime. Right? So we and now we could solve this. So then by concatenating these two steps, how to go from a given policy to a value that we know, and how to go from a value function and get a better policy by using the value. This is what is called the iteration of improvement evaluation, improvement evaluation.

So you start in a random policy, you evaluate it, you get the value. You do policy improvement, you get the next policy. You evaluate it, you get the new value. You improve it again, and you keep doing. And there is a proof that says this algorithm converges to the optimal policy.

Is that where the name reinforcement comes from? No, not really. Wait a second. Good question. Good question. I don't know. Good question. Because that's very very good. Absolutely. I would like to say is in a number of states

for finite MDPs. But I cannot guarantee. Yeah, I think so, but I'm not completely sure. So in this line, we're assuming that the policy is deterministic. So this is an actual action. This is not a distribution, this is an action. Because it's deterministic. So for every state,

there is one action that you will do if you're in that state. For the maximum, couldn't you replace the rewards with their expected value? It might be, but I think that's correct. So I think there is a way to do the same derivation for non-deterministic policies. But the reason that we're not doing

that is that the whole algorithm as you can see, so whenever you're building this policy optimization, there's always a deterministic policy. So basically, it's an algorithm that you're climbing via deterministic policies all the way up. And that's why we are kind of just assuming that policies are deterministic.

So without lose of generality, you can apply this algorithm, walk through the subspace of deterministic policies and eventually solve them. How does focusing on deterministic policies make things simpler? So the question is, how is focusing on deterministic policies simplifying the situation? The thing is that the algorithm,

this algorithm is a sequence of deterministic policies that is guaranteed to converge to an optimal policy. Fair enough. This is like the simplest one. And I don't know, I like deterministic things because they're very simple. So there are different constructions, but this is the simplest construction that leads you to go algorithmically

to the optimal policy. So that's how you know you're done. So that's how you know you're done. Yes, yes. Yeah, so that is a good question. So in policy improvement, you start from a policy and you get a different policy. What happens if you end up with the same policy that you started? Then you know you're done. Because then you're just stuck there.

And under some assumptions, you're guaranteed to go all the way up to the optimal policy. So as soon as you're in the fixed point, where there's no further improvement, then you know that that's... But couldn't you come back to the same policy from a different state? No, because policy improvement is on all the states. Every time you do one step of policy improvement,

you're not changing the policy for one state. Never... So the question is, can't you do a loop and come to the same point because you were in different states? Every step of improvement and evaluation is over all the steps, all the states. You're never... Here, this is offline. You're never running over the world

in specific states. This is always working on the full policy, the full value function as vectors over all the states. This is completely offline. You're never in the world. You're sitting down and thinking about the environment. You're never doing anything. Can you find the optimal policy just by finding a stable point? Like, yeah, it might be.

So I think that this algorithm can be framed as... You're basically having a contraction operator and you start iterating over the operator until the thing is fixed and it's not moving anymore. So basically, you're finding the fixed point of an operator just by starting from a random point and operating, operating, operating until the thing is... So a key point to take out of this

is that this is an algorithm that you don't need to try anything you can do in your sofa without getting your hands dirty, etc. Now, why this is not the solution for all the problems, because it assumes that you know all the transition dynamics. You know perfectly how the world works. You have perfect knowledge. You have perfect knowledge of... Especially the dynamics.

You know perfectly all of this. And this is very, very often not the case. So you might know all the states that the environment could be, but you have no idea what are the transition probabilities to things. And you're adjusting the world and you're trying things and sometimes this happens, sometimes that happens. So if you're in that situation, that's called model-free

framework for learning. This is all model-based. Model-based means my algorithm to find the optimal policy depends on the transition probabilities. If you don't know, there are two options. Either you start sampling random stuff and you try to make estimates of t of the transitions and then you apply a model-based algorithm or you do something else that I will explain now.

So we haven't got the learning part yet. So you're learning the optimal policy. The question is, are we learning something? Fair enough. So yeah, there are different terminologies for this. Some people say in the model-based approach, you're not actually learning anything. You're just kind of planning. And it's a weird way of planning that you're, some people call it amortized planning. You're planning before getting into the world. You're doing all this Bellman story

so that then you know what to do and that is optimal. So it's as if you would be foresawing everything you could ever want to foresee. So it's sort of anticipated planning before deployment. And one thing that people sometimes say or complain is that there is learning in this thing. But after you have run this algorithm, you find a lookup table that is what you should do in every situation. And then the agent is just a reactive agent. It's not thinking.

It's not actually planning anymore because it already did in some way. So you're kind of doing all the planning that could be needed to be done before deployment. And then the agent is completely done. Right? Because it's like an automaton. And some people, including Rich Sato, complains that there's a bad way of building robots because they're not adaptable, etc., etc., etc. Now, what are alternatives? What happens if we don't know the environment and we don't want to estimate it?

And this is something also I find very, very surprising. This is called model-free reformer learning. And the idea is the following. Again, we start from the Bellman equation. This is a Bellman equation written in a different way. It says the value function is the expectation over the reward and the value for the next state. So this is the same Bellman equation written in a nicer way. Now, what can we do? Well, if we become a bit like engineers and they say, okay, let's go for approximations, you can say, well, this is sort of similar, roughly.

And then we can compute the difference. So what degree this is not the same? So there's something called the TD error, temporal difference error, that is you take the reward you're getting, you take the value on the next state, discounted, and you take the difference between that and the value you have in your present state. This is the temporal difference error. So far, just a definition motivated by some approximate... Are we still considering fixed deterministic policies here? Yes, because...

So the question is, are we still considering a static policy? Not necessarily deterministic. We're considering a static policy to the degree that the value function depends on the policy being constant over time. So if it's not deterministic, you could say, A is being sampled from this and then it still works. So far, it's just a definition motivated by some approximation that we're not very sure about it. It so happens that there is a way to build value functions, so policy evaluation, without having any idea of the environment. The way it works is as follows. We have an estimate of our value.

Let's say we start... Let's say there are 10 states, and we need to find the numbers that correspond to the 10 states. We start with random numbers or 0s or whatever. So this is our current estimation of V of S, and now we calculate... So we are in a given state. We have a belief in that. We do some random thing. We get some reward and we get the next state. So we can compute this TD error, and now we're going to use the TD error

to update the estimate we have for the value in that state. And this is very trial and error. We have a random estimation over the value. We have no idea where it is. We start from some random numbers. We're going to do something. So we're going to get a concrete reward from the environment, and we get a concrete next state from the environment, and we're going to use that to update, to improve the estimation over the value over that state. And the thing that I find particularly funny is that this could be completely wrong,

and because of that, this could also be kind of completely wrong, because you start with random numbers. This is right. This is a real feedback signal from the environment. And basically, just with that, the whole thing ended up converging to the right. So for me, this is almost like black magic. You start from noise, and then there is a very smart way to bootstrap noise with noise and a little bit of signal, and eventually, if you keep doing it, the thing will converge to the right number.

This is called temporal difference learning. I find it very surprising. And this is the way you can compute this value function that is, again, this insane sum of infinite random variables, depending on the policy. It's a very hard thing to compute analytically. This is a way to compute it very empirically without having to estimate the dynamics of the environment just by trial and error. And there's a lot of people that argue, in neuroscience, this is important because maybe the brain is computing this kind of TV error,

and there's a lot of people that say that signals in the neurons are encoding TV errors, and et cetera, et cetera, et cetera, et cetera. So, yeah, the key intuition here is this bootstrapping yourself from out of nothing by the only real signal that you're using to guide your thing is the reward. So you are kind of doing things, getting rewards, and you're accumulating the experience of how much reward I got from every step, every state. But somehow you're also, by doing this funny bootstrapping, you're accounting for planning

because there are some states that give you a very bad reward, but in the future, they give you a good reward. This kind of thing will account for that. So it's quite something. Yes. Yes. Is gamma a property of the agent? Good question. So the question is, is gamma a property of the environment or the agent? Traditionally, it's thought of as property of the environment

in the sense that environments are like problems. So this is the problem I want you to solve, and then the agent is given the gamma. But it's a bit in the boundary, I would say, because you could even say it's a bit part of the psychology of the agent that they want to maximize this. So you can use the same rule as the learning step in bootstrapping. This is how much update you want to make of your current estimation based on the error that you are updating.

Completely independent. Completely independent of gamma. The alpha is the learning rate. So how willing you are to update your estimation based on the experience you have. What do you mean by alpha going to zero as what goes to infinity? So the idea is that in the beginning, you have a very high alpha, because your estimation is garbage, is random. So you want to update very quickly. And as you include experience,

and your values start kind of accumulating more experience, you want the alpha to go down in the sense that new experiences are going to change your current beliefs less and less and less. And I don't remember exactly the conditions, but ask on the number of samples, on the number of times that you have tried something and get some reward back. And you want that alpha to go to zero, the more experience you have. So in general, model-free,

less assumptions, more data. You need to try a lot of things. And in general, super slow, is very inefficient. If you know the environment, you don't even need to try anything. You sit down, you calculate the value of my question in your brain, you find optimal policy, boom. So this is completely the opposite. And there's a lot of algorithms in the world that are in between model-free and model-based.

So the TD error doesn't need the model at all, just the value function and lots of data. So the question is, it's sort of confirming that the value function do not depend on knowing the dynamics. And again, I find this a bit magical because you're kind of bootstrapping yourself and you start from a complete blind guess. So you can start with complete random numbers on the vis. And somehow, and of course, the TD error will depend on your current estimation, right? But eventually, the thing will self-correct

and you are going to get to the right thing. So it's a very smart way of bootstrapping yourself out of nothing and accumulating the rewards you're getting and organizing this information across the different values of the different states in order to, at some point, get to the right place. So maybe I'll just say, what are all the things that are your inputs? And then I think I'll understand. So what are the inputs for this algorithm? This is very minimal. You are a dumb agent.

You do things. So you know the actions that you're doing and you know the state that you are and you know the reward you're getting. Done. That's all you need. And every time you do something, you know where you are, where you do something. You know the reward you get and you know where you're going. You know the samples. You don't know the distribution, but you know that I was here.

I did that. I end up here. And with that information, you can update your beliefs, your current estimates of V and you keep updating. Eventually, the thing converges. So very, very minimal. When you write V with a hat, is that just a numerical approximation? So the claps over the V's means that these are approximations.

There are estimates that are being improved with more experience. So this is the experiential version of RL. You have no idea what you're doing. You try things out and here comes the reinforcement part, by the way. So the reinforcement means whenever, the only thing that guides your learning is the rewards. Nothing else. And the terminology comes like

whenever you get negative rewards, it's like somebody's punching you. Whenever you get positive rewards, like somebody's giving you a candy. You can also basically. True. And the gamma is a way to accumulate, to balance future from process. When you know the environment's dynamics, can you iterate and improve like before? So if you have the distribution of the environment dynamic,

you don't need to do any of this. You can do the Bellman update and find the optimal policy directly. So the interesting thing here is that you could learn the optimal policy and still have no idea how the environment works. So it's not that by learning the optimal policy, you are going to end up learning about how the dynamics of the environment work. You will not, you don't need to. And this is sort of a, why this is interesting,

because there's a trivial way to do this that is, okay, for doing the Bellman update, I need to understand the dynamics. So I estimate dynamics and then I use that to estimate the optimal policy. But any error you make in the estimation of dynamics is going to get you the wrong policy, right? Because you are kind of concatenating things and anywhere in between will propagate. Here you're not, you're avoiding this intermediate step

and you're directly estimating the optimal policy without having to estimate the dynamics at all. So one important observation related with that. So one pro of Model 3 is that you need less knowledge. A very important con is that if you learned the optimal policy, you learned the optimal policy, but you have no idea how anything works. So in a way, you have no idea about how the,

you have no internal representation of anything. So if the environment changes, you have to start from scratch, right? If you learn the dynamics and you understand the thing and something changes, maybe you can adjust the dynamics and then you can recompute Belmont, right? But this is sort of building, I tend to think of this a bit like building reflexes that are automatic and they are not based on an understanding of anything.

So you can have a reflexive policy that is optimal, but has no idea of anything. It has no understanding of the environment, no understanding whatsoever. This is something interesting of RL. Having like optimal behavior do not implies any understanding whatsoever, because you can achieve optimal behavior without understanding anything about the dynamics or the physics of the world, or how the rewards work

just by trial and error and smart approximation. So the same behavior can come from understanding or not understanding, but being smart with the bootstrapping. Yeah, no, I got caught. I accelerate myself too quickly. So, so far, with TD learning, we have learned how to do policy evaluation. We are very far from solving. We're going to solve the whole thing again, but so far, what we have done with this slide is we only learned how to do policy evaluation

without knowing the dynamics in this model freeway. We have a bit of work ahead to find the optimal policy in this way. There is a way to do it that way. There was sort of jumping ahead. So let's do it. For doing this, we need, yes. When you see it converges, it's a function of what? So the convergence in the theorem is a function of samples. You can say it's a function of t. The convergence is a function of t.

As t goes to infinity, alpha has to go to zero and the estimation will converge to the true. Yes. The value of the... The true value of the... Yes. All right. So how do we get the optimal policy? For this, we need to introduce the last concept of the night or the day. So we know what value functions are.

Value function is the expectation of the future utility, all of that, the future world. Condition on the state. Now, what if we condition on state and action? Then we get something called the Q function. Q function is the expectation of j. Condition on this is where I am and this is what I'm doing. So this is a new definition. The value function is the same, but with less conditioning. So similar but different.

There is a Bellman equation for the Q value. It looks very similar to the Bellman equation for the B. It's very, very similar. So transitions, rewards, gamma discount, Q. So basically the same structure but now with Qs. Qs is a bit more annoying because you have more entries because the entries you have states and actions, but it's the same logic. So for any policy, you can calculate the Q function and there's also an optimal Q Bellman equation function that is like this. The only difference in for the optimal value,

we have the max out here for some reason the max is in, but it's the same idea. Now, why we need the Q function? The reason is that so if we have the optimal value function, how we did this was a question that came before. If we have the optimal value function, how do we find the optimal policy? And for that, we need this equation. And that means we need the transition. So there is no way to go, even if we do the learning and we learn all the value functions of everything and we manage by coincidence to find the optimal value function,

we couldn't use the trick to turn the optimal value function in the optimal policy because for that, we need this equation and we need the transitions. So that way it doesn't work. Now, if instead of that, we do TD learning to learn the Q function, that is basically the same algorithm, but now with Q instead of V. From Q, you read the optimal policy directly. Why? Because we're conditioned on the action. So the action is a variable. And then for a given state,

you can check the consequences of the actions by scanning the value of Q for different actions. So the information is there in front of your face. And then the policy is simply the argument, the A that maximizes Q for a given S. So all I'm saying, I know this has been a long session. All I'm saying is the same logic from B, the same kind of idea, there is a way to estimate it, et cetera, et cetera, et cetera. It's a bit more complicated because it's conditioned on S and A, not only S, so it's a bit more complicated. But what we get out of that is that from Q,

you can read the policy directly without the T, without the dynamics. So then we can make this model-free thing to work. And then from the optimal, if we have a way to compute the optimal Q function, we can read out exactly the optimal policy very directly. For you to have a bit of context, like reinforcement learning is from the 60s, 70s. Q learning, I think, is from the 90s. So it took time to people to kind of chew in all these ideas and find the right obstructions and realize how much useful Q functions are

over V functions and all of this. So it's non-trivial. But the idea is that by estimating Q functions with this model-free techniques, you can go directly to policies directly, and then you can actually find the optimal policy from Q functions. Are there classic examples where this has an advantage over the older approach? So then if you want to do model-free with value functions, you can only do policy evaluation. You cannot do policy improvement.

So you cannot solve the MDP model-free unless you go to Q functions. So it's quite important. So I will leave it there. At this point, I don't expect you to be experts of, oh, yeah, Q model-free, TDP, TDP, TDP, TDP, TDP, TDP. I mean, there's a lot of ideas here. So the goal of this session is for you to get a bit of a feeling of these notions. And this is not super complicated. Of course, it takes time to get used to all these ideas and organize them in your brain.

If this is something that interests you, if you're from this session, then you start Googling, chatting with Claude, et cetera. Eventually, you should be able to organize all this. The idea of the session is to give a hint of the main concepts, how they're organized, and then eventually you can sort out the details if this is something that interests you. For context, in deep run-formal learning, what you do is you learn Q functions generally with neural networks. That's a cool trick.

I don't know if you remember when DeepMind went famous in 2013 or 14. That was because they did this big breakthrough in Atari playing. So when they were the first to get good performance in Atari, what they did was deep Q learning. That means learning Q functions and learning the optimal Q function. Not the optimal, but you have some Q function and you improve it, and from there, you get the policy. The same story, but the innovation they did

is stop trying to learn the Q function analytically. So in Atari, Atari has discrete states, but there are insanely many. You cannot put this in matrices and do linear algebra. The computer doesn't work. Core screen, but they said, forget about all of that. Let's do Q learning with neural networks. The idea is that neural networks, they are very flexible, but at the same time, they have biases for simplicity and they give good approximations. That was the main idea they had.

Then they applied deep learning to reformal learning for the first time. That is where deep reformal learning comes from. Deep RL means all of the same thing that we have done, but instead of linear algebra on small MDPs you can do everything by hand almost, or in Python, very directly with playing with matrices. The problems are too large. Every interesting problem is usually too large. The way you solve it is by doing deep learning on it. Every estimation thing, you do some kind of deep learning thing. This is the basic idea.

Also, that's why my choice has been focused on very simple small MDPs, clarify the concepts, and then deep RL is the same, but you throw some deep learning. If you understand the basics, it's not very hard to understand. Then there is an infinite amount of engineering and parameter tuning. People usually describe deep RL as a kind of black magic thing because it's very, very sensitive and tricky to get things to work, calibrate high parameters of all sorts. And that's not so interesting mathematically, at least for me. The theory is very interesting. Then, of course, how to deal with more general MDPs,

continuous, etc. That's also very interesting. But then the implementation is important, but in my opinion, it's not that hard. When you talk about a neural network here, which part does it replace, the policy, or the algorithm around it? So, they are different. These are one family of algorithms to solve RL problems, where you estimate Q functions, let's say. Because when you have a huge problem, you don't want to estimate the distribution

between an insane amount of states. So, you're usually in the model-free setting. So, usually, you want to estimate Q. And the Q function is this function of S and A. So, often, you are going to estimate Q with a neural network. And from Q, you can read out the policy directly. That's one alternative. There are other methods that we haven't discussed that are directly learning the policy without going through Q. And in those cases, you have a policy network. And then you train directly the policy

with some kind of SGD, Stochastic Rating Descent. But that's a different family of algorithms. It's all based... At the end, everything goes back to Bellman. But that's also why we spend a good amount of time at Bellman. This idea of Bellman of recurrence and self-consistency is at the heart of every algorithm in RL. But they all take different... Slightly different shapes. So, let's summarize to finish. Let's do a very quick recap of basic concepts we have seen in this session.

So, the first. In RL, environments are typically described as MDPs, Markov Decision Processes. These are Markovian environments. So, assuming full observability. You have a state of the environment. You have an action. These two things give the next state. So, there is a way of intervening in the environment. There is a reward and there is a discount factor. The agent in this framework is minimalistic. It's just a policy.

Again, I think that's a very poor description of an agent. There is no memory. There is no commitment. There is no preference. Very, very simple. Just what to do in every situation. For every policy, there is a value function. That we saw is very important. For every policy, there is a Q function that is theoretically kind of equivalent to a value function. Practically much more useful for the reason we discussed. Both B and Q satisfy Bellman equations.

Bellman equations are the self-consistency equations that they look weird, but they are the reason why you can compute these things at all. Model-based agents are agents that either know the transitions or estimate the transitions and use that knowledge to build policies. Model-free agents are agents that don't try to estimate transitions and just build the policies directly. Deep reformer learning is the idea of estimating value functions or Q functions or policies with deep learning. There are different types of agents. My complaint before was this poor description of agents.

These agents are memoryless. So you're doing something and then you kind of forget what you were doing before. You have just this reactive lookup table on what you should do. Also, they're not plastic. So once you solve the NDP, you have the optimal policy, nothing changes anymore. So there is no continual learning. There is no further adaptation. Their policy is hard-coded to some degree. One of the sort of interesting that if you have a memory,

a Markovian environment, then memoryless agents are optimal. There is no reason to build a more elaborated fancy agent. You don't need an Italian agent. You just need the right lookup table to solve the NDP. Non-plastic agents are also optimal under the assumption of station art. If your environment changes over time, then maybe you need something a bit more adaptive. This is just to say our assumptions allow us to solve all of this, which is quite remarkable because in principle, I wouldn't have thought this can be solved at all.

But at the same time, the assumptions we made are so strong that the type of agents that we are considering are very, very minimal. To some degree, we are kind of missing out the most interesting aspects of agency because interesting agents have memory, they are plastic, and etc., etc. This is a summary that we can skip this. What type of highly powerful agents one could want to consider that are not being considered in real-formal learning?

For example, you could have agents that are metacognitive. What that metacognition means? Cognition about cognition. For example, they could have a sense of confidence, like how sure I am about the things that I'm doing. Maybe they have a finite amount of compute and they start thinking, should I compute this or maybe I should stop and do this other thing? Nothing of that comes into the framework of RL. They are distinct policies of you do this if you're in that state.

Metacognition, think about yourself, think about your state of knowledge. That, of course, is a signature of highly capable agents. It's not in the picture. Self-aware agents, an agent that has a word model, so maybe has a transition, maybe have a representation of things, and moreover, has a representation of itself in the environment. All of that, not included.

In the best case scenario, you could say maybe model-based agents have a word model, but even if you say that, they don't have a model of themselves in that word model. So a self-aware agent, they would have a model of their self. The thing is that in RL, you don't need that, at least in principle. And that's also a limitation, I think.

Also, agents in RL don't modify themselves. And we expect future AI's to be able to modify themselves, right? So that's also an important thing that doesn't fit into this picture. Another thing, agents in RL, they don't self-replicate. You have an agent, it doesn't reproduce to get to it. And there's a whole thing about the imagine, imagine that I'm an agent that I know I will replicate myself tomorrow.

What should I do now so that my agents tomorrow are going to be beneficial to the things I want to do now? That makes things very complicated. Because now you have two agents with the same policy, and you want them to be friends, or maybe you don't want them to be friends. So then the actions today have to account the fact that you're more, you're going to be many.

Also, not in RL. Another more speculative thing, like I don't think RL agents care at all about anything. They're just optimizing some function. Can you formalize caring when something care about something? I hope so, but who knows? That's a very hard question. I don't think value functions or rewards are actually pain or pleasure the way humans experience it.

So I think all of these are really, really important problems that we need to tackle in some way or another. And RL, at this vanilla RL, like the simple basic RL, doesn't give answers to all of this. It feels to me that if we can face these questions, the answer will come basically from RL but expanding it. Because RL is a good starting point,

but it's not sufficient. So there is a bunch of people, including me, trying to expand RL to account to these different things. But yeah, that's a work in progress. And yeah, that's everything for now. And I apologize to Bloonya again, but it was a good discussion.
