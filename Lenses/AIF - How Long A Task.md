---
id: '64b745ad-7b5e-4b9e-9ab7-8bf3a82ab38a'
reading_minutes: 15
tutor_minutes: 5
title: How Long A Task
tldr: AI agents finish short jobs and fail at long ones. One group, METR, measured where that line sits and how fast it moves. You guess the line first.
summary_for_tutor: "Introduces METR and the 50 percent time horizon, and gives the student the first real measured curve in the course. The student commits to two things before reading: the longest task, in human-professional time, that a current agent finishes on its own about half the time, and what would have to change for that number to be ten times larger. Then they read METR's own write-up.\n\nWHAT METR MEASURES, for your reference. They take tasks that human professionals have been timed on, run frontier agents on them, and find the task length at which an agent succeeds half the time. That length has roughly doubled every seven months over six years. CRITICAL: the tasks are SOFTWARE and research-engineering tasks, not tasks in general, and the post's own title says so.\n\nFOUR MISREADINGS TO CATCH, in order of how often they appear:\n1. Reading the 50 percent as a quality score. It is not 'the AI is half as good as a human'. It is the length at which the agent's success rate crosses one half.\n2. Generalising from software to everything. The measure covers a specific task family. A student who says 'AI can do four-hour jobs now' has dropped the domain.\n3. Treating the doubling time as current. METR's own banner at the top of the reading says the static figures and the doubling time are out of date, and points at Time Horizon 1.1. A student who quotes a number without its version has done the thing this course is about.\n4. Assuming a 50 percent success rate is usable. Ask what they would deploy at a coin-flip success rate. The 80 percent horizon is far shorter than the 50 percent one.\n\nDo not deliver any of this in the diagnostic turn. It is for the turns after they have read."
authors:
  - Lauren+Claude
---
#### Text
content::
\## How big of a task can't a given AI do?

Whether or not an AI is inclined to do so, if we want to know whether AI is at risk of doing things like "take over the world" or "kill all humans", we'd like to know how close it is.

Let's assume we want to measure how close AI is to being able to do that. Later in the course we'll work through evidence that you tend to get what you can best measure, so this is a dangerous thing to measure, and might already be having negative effects. But it's potentially useful for defenders to know, so let's talk about it.

By far the{>>{"author":"lauren (chrome@what)","timestamp":1787823523443}@@7:38:41<<} most common type of interaction with AIs is to describe a task and get a mostly-self-contained result. Among those tasks, a common type of task is making or changing software. Many of the tasks one would do as part of making software have a pretty clear success or fail criteria. So we can ask how big of a programming task the AI can do.

The measurements in this lens come from METR, a group that gives AI models programming tasks and publishes how far the models get. The labs that make the models decide which models METR can test.

Their approach has three parts.

- Take well-defined tasks where **skilled human software engineers can be timed**, so we have a reference task length (in human hours).
- Then **give a particular AI the same task** to finish without input from a human.
- Then they report as the final time-horizon number the **human-hour length of task on which the AI succeeds half the time**. When you hear them report time horizon that's what it means.
{>>{"author":"lauren (chrome@what)","timestamp":1787824700273}@@7:58:18<<}
#### Question: Open
id:: 7c6ee0fc-c5ee-45ff-88ec-171d88822bec
content::
\## What have they found (on AIs up to 2025)

Three pre-read questions.

1. METR gives each AI model one number: the length of task, in hours a skilled human engineer would need, that the model finishes on its own half the time. For the best models they had tested by the end of 2025, what would you guess that number is?
2. What would you guess are the primary things that cause this number to change?
3. Before you repeat a number like this to someone else, what would you want to know about how it was measured? One or two sentences.

Your reasoning is at least as important as your number. Then scroll down to see the answer.
{>>{"author":"lauren (chrome@what)","timestamp":1787828656913}@@we need the article to be spoiler-tagged or something?<<}

feedback-instructions:: The student has not seen the measured figures. They are in the next segment. They have guessed the time horizon for AIs up to the end of 2025, what causes that number to change, and what they would want to know about how it was measured.

One turn, diagnostic. Do NOT reveal the measured horizon, the doubling time, or whether their number is high or low. Do not hint by reacting.

Your only job this turn is to make the second answer sharper. If they named a category rather than a mechanism, for example "more compute" or "better models", ask which specific thing that buys them. If they named a real mechanism, ask what they would expect to see first if it were already happening. If one of the three answers is missing, say which one.

On the third answer, do not answer it for them. Note in one sentence what they said they would want to know. Do not steer them toward trusting or doubting the group that made the measurement. The point is the habit of asking for causal understanding rather than trusting prestige, not a verdict on one group. The reading that follows describes the method, so tell them to check their question against it.

If the student says they do not understand, do not dismiss it and do not repeat the question. Give one concrete foothold: ask how long a programming task (in hours a skilled person would need) they have seen an AI finish on its own, or would expect one to, and to start their guess from there. Do not offer a number yourself. If their next message still does not attempt the question, rephrase the whole question in different terms rather than offering another foothold. This stays a one-turn exchange otherwise.

Response length: 60 to 110 words. Short paragraphs. No lists.

Response style:
- Calm and direct.
- Do not over-validate. No generic praise (great guess, excellent thinking, well done).
- No correction of the number{>>{"author":"lauren (chrome@what)","timestamp":1787824426516}@@re: the article below: we're statically embedding a dynamic article! that's a problem!<<}.

#### Article
source:: [[../articles/metr-measuring-ai-ability-to-complete-long-tasks]]
to:: both in terms of potential benefits and potential risks.

#### Text
content::
%% ORIGINAL before Opus 5.5 rewrite, 2026-09-26. Remove after review.
\## Optional: a doubling is hard to feel

Here's an excerpt of a video about what exponential processes feel like.
%%

\## Optional: a doubling is hard to feel

Here's an excerpt from a video about what exponential processes feel like.

#### Video
source:: [[../video_transcripts/ai-in-context-were-not-ready-for-superintelligence]]
from:: 6:05
to:: 7:22
optional:: true
