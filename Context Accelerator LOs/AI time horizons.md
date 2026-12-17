---
id: 3eb9931c-50f1-4247-8fd6-58eb07318b8a
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the idea of AI systems having time horizons, measured by the length of tasks they can do. Task length is defined in terms of how much time the task takes for human experts.

Time horizons have become an important part of how people talk about progress in AI capabilities, most prominently in the form of METR's time-horizon graph. Knowing how to read this graph, and how not to misread it, enables you to judge claims people make about AI's increasing ability to work on complicated tasks without human input. As a result, you'll have a better idea of how AI will affect the world. 

**What you'll be able to do:**
- When asked, say in a sentence or two what a model's time horizon measures.
- Given one of the **parts of the graph**, say what it means, and use it to read the graph: to find a model's horizon, or to say roughly where the trend would be in a year or two if it continued.
- Given one of the **reasons for caution**, say in a sentence or two why it limits what the trend shows.
- Given one of the **common misreadings**, or a new claim that makes the same mistake, say what is wrong with it.
- When asked, say roughly the highest 50% time horizon METR has measured, and how often the horizon has been doubling, as of the date given.

**Parts of the graph:**
- task length measured by how long skilled humans take
- the 50% time horizon
- the 80% time horizon
- the logarithmic vertical axis
- the doubling time
- error bars

**Reasons for caution:**
- the tasks are mostly software and research tasks
- the tasks are self-contained and well specified, unlike much real work
- who the human baseliners are and how skilled they are
- 50% success is far below the reliability many uses need
- wide uncertainty in each model's estimate
- too few long tasks to measure the strongest models
- extrapolating far beyond the longest tasks measured

**Common misreadings:**
- "A 10-hour horizon means the AI can work on its own for 10 hours."
- "A 10-hour horizon means it can do any 10-hour job."
- "The graph shows AI getting better at everything."
- "The line is straight, so the horizon grows by the same number of hours each year."

%% Not covered here: what frontier systems can do now ([[Current AI capabilities]]); how benchmarks work and their general limits (Benchmarks); using the trend to argue AGI is near ([[Arguments for short timelines]]). %%

%% Why this node, and why these parts: We're including this node because METR's time-horizon graph has become one of the most cited pieces of evidence in arguments about how soon AI agents could do long, autonomous work, including AI research, and it's often misread in both directions. We focus on reading the graph and its limits rather than current numbers, because the numbers date within months while the reading doesn't; the one ability on current figures is there so learners don't carry around an out-of-date "about an hour". The reasons for caution and the misreadings are what separate a fair use of the trend from overclaims and dismissals. We left out the timeline arguments built on the trend, which belong to the timelines and automated-research nodes, and general benchmark limits, which belong to Benchmarks. %%

## Self-check
If someone showed you METR's graph of the length of tasks AI can do, could you say what it shows, what it doesn't, and roughly where the line is today?
- Yes, all three. → mastered
- I know roughly what it shows, but not its limits or today's numbers. → check
- I haven't seen it, or I couldn't explain it. → learn

## Requires

## Helpful first
- [[AI agents]]
- [[../_deprecated/Context Accelerator LOs/Benchmarks]]

## Lenses
One way to measure AI progress is by how long the tasks are that AI agents can complete: their time horizon. METR's time-horizon graph is the main example. If time horizons are new to you, start with AI Digest's short explainer of what a time horizon is and how fast AI time horizons have been doubling.

- Optional: [[../Lenses/A new Moores Law for AI agents|A new Moore's Law for AI agents]]

On METR's graph, the trend is a straight line on a log scale. If you're unsure what a straight line on a log-scale graph means, guess first, then read METR's original write-up to check. The write-up shows the same data on a linear and a log scale, and also explains how tasks are timed based on skilled professionals and how the 50% horizon is estimated. Its text and static figures date from March 2025; its interactive graph is kept up to date.

- Optional: [[../Lenses/AIF - How Long A Task|How Long A Task]]

The graph is easy to misread. In the next lens, one of the METR paper's lead authors warns against some misreadings. A time horizon is not how long AI works alone, and the error bars show uncertainty of a factor of 2 in both directions. The tasks are mostly self-contained software tasks, and a 50% horizon doesn't mean you can hand the work over.

- [[../Lenses/AIF - METR Time Horizons|METR's own note on the limits of time horizon]]

So a time horizon tells you how long a task an AI agent can complete half the time, on mostly software tasks. Be careful before you read more into it.

- Going further: [[../Lenses/metr-task-completion-time-horizons-of-frontier-ai-models|METR's time-horizon FAQ]]: METR's method in brief and its answers to the usual misreadings, such as why a 2-hour horizon isn't 2 hours of autonomy or any 2-hour job. Read from "Methodological Details" to the end of the FAQ.
- Going further: [[../Lenses/lawrencec-were-actually-running-out-of-benchmarks-to-upper-bound-ai-capabilities|We're actually running out of benchmarks to upper bound AI capabilities (LessWrong)]]: a METR researcher, writing personally, on how frontier models now pass nearly every task in the suite, so the top estimates have huge upper error bars.

## Tests
#### Question: Open
id:: 4c04aca7-cabd-4257-9665-e135e83faee9
level:: basic
content:: To track progress in AI capabilities, METR reports a "50% time horizon" for each model it tests. What does this time horizon measure? Explain what both "time" and "50%" refer to.
example-answer:: A model's 50% time horizon measures the length of tasks that the model can complete successfully half the time. "Time" refers to how long a skilled human takes to complete the task (not how long the AI runs), and "50%" refers to the model's success rate on tasks of that human duration.
assessment-instructions:: Target mental model: An AI model's 50% time horizon measures the length of tasks the model can complete half the time. Task length is defined by how long a skilled human or expert takes to finish the task, rather than how long the AI itself spends running. The 50% refers to the model's success rate on tasks of that length.

#### Question: Choice
id:: 1027708e-19e6-4807-8c7f-4da51397a7d0
content:: Roughly what is the highest 50% time horizon METR has measured and published for an AI model on its standard task suite, the one behind its widely cited time-horizon graph? (METR published its last figure on that suite in May 2026. Since November 2026, it reports the newest models on a harder combined suite instead.) Give its published measurement, not a projection from the trend.
options::
- About 1 hour
- About 3 to 4 hours
- [x] About 17 hours
- About 240 hours

#### Question: Choice
id:: d1bb0e47-b3ab-470a-a319-b2d63dbb657e
content:: Suppose the best model's 50% time horizon is 2 hours. If the time-horizon trend METR has measured for models since 2023 held for one more year, roughly what would the best model's horizon be a year later?
options::
- About 4 hours
- About 7 hours
- [x] About 16 hours
- About 100 hours

#### Question: Choice
id:: 1db4b744-51c1-4738-9554-784ea4bf14ce
content:: For the same model, how does its 80% time horizon compare in length with its 50% time horizon, in METR's recent measurements?
options::
- [x] A quarter to a tenth as long
- About nine-tenths as long
- About the same length
- About twice as long
shuffle:: true

#### Question: Open
id:: e6a196e8-3f03-4d81-9482-f9dd8d2abeca
content:: In one or two sentences, what does an AI model's "50% time horizon" measure? Say how the length of a task is measured and what success rate is involved.
assessment-instructions:: Score out of 100.
- 50: Task length is measured by how long the tasks take skilled humans (accept "human professionals", "human experts", "people"), not how long the AI takes.
- 50: It is the task length at which the model succeeds about half the time (accept "50% success rate", "half of tasks that long").

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The length of tasks, measured by how long they take skilled humans, that the model can complete with a 50% success rate."

#### Question: Open
id:: bcae3147-4d92-49d3-b24f-f649c6f5a02f
content:: A news story says a model with a 10-hour time horizon "can now work on its own for 10 hours". Using what the time horizon measures, say what the 10 hours refers to, and roughly how long the model itself would usually take on such a task compared with a person. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: The 10 hours is how long the tasks take skilled humans, not how long the model runs or works unattended; and the model usually finishes such tasks much faster than a person (accept "much less time", "far quicker"). Give 50 if the answer explains the 10 hours correctly but says nothing about the model's own time, or says the model takes about as long or longer.

METR's note on time-horizon limitations (January 2026) states that the horizon is not how long an AI can work on its own, and that AIs usually complete tasks much faster than humans.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The 10 hours is how long the tasks take a skilled human; the model usually does them in much less time, so it says nothing about running alone for 10 hours."

#### Question: Open
id:: 1fb8818e-c1f4-4bdd-8d68-2909a706b2f2
content:: Someone says that because a model has a 10-hour time horizon, it can do any task that takes a person about 10 hours, from writing a software feature to organising a team offsite. How far does that follow from the measure? Answer by saying what kinds of tasks the horizon is measured on, and how they differ from much real work. Two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The tasks are mostly software engineering, machine-learning research and cybersecurity tasks; horizons measured in other domains differ, some much lower (accept any example: visual computer-use tasks 40–100 times lower, physical tasks far lower; math is about similar). Doesn't count if the answer says the horizon applies equally to all kinds of work.
- 50: The tasks are self-contained, well specified and automatically scored, needing little outside context, while much real work is messy, ambiguous, needs context about a codebase or organisation, or involves coordinating with people.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not far: the tasks are mostly software and research tasks, and horizons in other areas like computer use are much lower. They're also self-contained and clearly specified, unlike real jobs that need context and coordination."

#### Question: Open
id:: 66a0d4e1-439a-4b8b-8374-080f2afc91ba
content:: On METR's graph the vertical axis is logarithmic, and the models' horizons fall close to a straight line over time. Someone reads this as the horizon growing by about the same number of hours each year. Say what a straight line on this graph means, and how the number of hours added each year changes if the trend holds. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: On a logarithmic axis a straight line means the horizon grows by the same factor over equal periods: it doubles at a steady rate (accept "exponential growth", "constant doubling time").
- 50: So the number of hours added each year keeps growing: each year adds more hours than the last (accept a worked example, e.g. with a 7-month doubling time the horizon grows over threefold a year, so going from 2 to about 7 hours one year and from about 7 to over 20 the next).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A straight line on a log axis means the horizon doubles at a steady rate, so each year adds many more hours than the year before."

#### Question: Open
id:: 7e01f2e9-7b2b-4318-a682-3096e79f9240
content:: A manager reads that a model has a 50% time horizon of 15 hours and says: "That doesn't mean I can hand it 15-hour projects and walk away." Is the manager right? Explain why, using what the 50% means. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Yes, the manager is right: at a 50% horizon of 15 hours the model fails about half of tasks that long, so its work would need checking and often redoing (accept: the horizon at the reliability a handover needs, such as 80% or higher, is much shorter). An answer that says the manager is wrong gets 0.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes. 50% means the model fails about half the tasks of that length, so you'd have to check its work rather than walk away."

#### Question: Open
id:: f948d941-e34c-463b-9089-1919694d76ac
content:: Each model's time-horizon estimate on METR's graph has error bars of roughly a factor of 2 in each direction. A skeptic says this makes the upward trend too uncertain to tell us anything. How far does this uncertainty undermine the conclusion that horizons have been growing fast, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Not much: the horizons have grown by a far larger factor than the error bars (from seconds for 2019 models to many hours by 2026, a factor of thousands), and many models lie along the same trend, so the fast growth is clear even if each point and the exact doubling time are uncertain. Accept any route making this point about the size of the trend relative to the errors. Give at most 30 if the answer agrees the trend tells us little; give 100 even if it adds that the exact doubling time or the newest points are uncertain.

The 2x figure is from METR's note on time-horizon limitations (January 2026), which says error bars are wider for the newest models as the task suite nears saturation. Early models such as GPT-2 had horizons of a few seconds.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Hardly at all. Horizons went from seconds to many hours, a factor of thousands, so a 2x error on each point can't hide the trend, though it blurs the exact doubling time."

#### Question: Open
id:: 5ea9f896-aa84-4fb1-8f38-0f85f2ee017a
content:: A chart circulating online places a frontier model at a 240-hour time horizon on METR's trend line. Say why a figure that high can't be a reliable measurement on METR's current task suite, and what kind of figure it must be instead. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The suite has too few long tasks: the strongest models already pass nearly all of them, so the method can't tell a 20-hour from a 240-hour horizon (accept "the suite is saturated", "no tasks that long to fail on").
- 50: So such a figure must be an estimate or extrapolation beyond the longest tasks measured, not a direct measurement (accept "an outside estimate", "a projection from the trend").

As of November 2026, METR's highest published measurement is about 17 hours, and METR says figures above about 16 hours are unreliable. The widely shared 240-hour figure is an outside estimate converted from METR's assessment scores, not a METR measurement.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "There are hardly any tasks that long, and top models already pass almost all of them, so 240 hours must be an extrapolation or outside estimate, not a measurement."

#### Question: Open
id:: a4a3c422-6991-446f-8ff5-ddbc2413562d
content:: METR measures task length by how long skilled professionals take, working on tasks that are new to them. Top engineers at AI labs, or people who already know the codebase, would usually finish the same tasks faster. If task lengths were measured with those faster people instead, would models' time horizons come out longer or shorter? Explain why in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Shorter.
- 50: Because each task would be rated as taking less human time, so the tasks the model succeeds on would count as shorter, and the length at which it succeeds half the time would fall (accept any equivalent route). Give no marks here if the answer reasons that faster humans make the AI look relatively better and so the horizon longer.

METR's note on time-horizon limitations (January 2026) says top engineers would be faster, which would lower measured horizons.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Shorter: the same tasks would be timed as taking fewer hours, so the tasks the model completes would count as shorter."
