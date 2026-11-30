---
id: '7ac90e38-63ed-48df-95a6-558b7a3c90c3'
title: "Why it's hard to make settings for high-stakes control research"
tldr: "Building the exam turns out to be harder than sitting it. A control setting needs tasks that frontier models can just about do and weaker models cannot, a success measure robust enough to be optimized against, and a definition of sabotage the red team cannot water down. Buck Shlegeris explains why a substantial fraction of the difficulty is constructing that setting rather than developing the protocols and attacks."
summary_for_tutor: "This is a Paper page: the source renders Buck Shlegeris's post in full and writes no framing of its own, inserting a two-part Quick recall into the middle of it, straight after the paragraph that names side tasks. This lens reproduces that placement. The opening Text segment is ours, not ported: it says what the post argues and links the lessons on environment construction and on the environments that exist. Then the reading in two excerpts, with the two recall questions between them. Both questions come from the source, and its revealed answers are used as marking criteria rather than shown to the learner. The closing optional pointer to Kaufman's BashArena post is ours; the source does not link it. If a learner asks which constraint matters most, send them back to the post's own ordering: main tasks first, then side tasks, then the preference for software engineering and ML research domains. After the reading, one added practice question (ours, in an amber callout) has the learner judge a different proposed setting against the post's requirements and suggest a fix; its model answer is in the assessment instructions."
reading_minutes: 8
tutor_minutes: 15
tags: []
---
#### Text
content::
\## Why this reading

Redwood's high-stakes control papers, the original one and Ctrl-Z, are built the same way. Construct a setting: a bunch of tasks, plus a notion of safety failure. Then play the adversarial game of developing protocols and attacks against them. Buck Shlegeris opens this post by saying that a substantial fraction of the difficulty is developing the settings rather than developing the protocols and attacks, and the rest of it is his explanation of why.

What follows is a set of requirements that pull against each other. The tasks have to be ones frontier models are reasonably competent at while weaker models do much worse, which means tasks the models have not already saturated, and Shlegeris notes that LLMs struggle to build datasets that hard. Task success has to be measurable robustly, because protocol development optimizes against that measure. And the side task, the safety failure the attack policy is trying to accomplish, has to survive a red team that is incentivized to find the weakest thing that still counts.

The lesson before this one, [[../Lenses/XLab Control - environment-construction|Environment construction]], is Asa Cooper Stickland's ControlConf talk on a new control setting, and [[../Lenses/XLab Control - environments|Environments]], earlier in this course, surveys the settings that already exist. This post is the argument for why building another one is hard.

Read the first part of the post, then answer the recall questions before moving on.

#### Article
source:: [[../articles/shlegeris-why-its-hard-to-make-settings-for-high-stakes-control-research]]
from:: One of our main activities at Redwood is writing follow-ups to previous papers on control like
to:: (We sometimes call these safety failures "side tasks".)

#### Question: Open
id:: d9210282-4de5-4b3d-9b80-0be58217994e
content:: What should a setting for high-stakes control research provide?
max-words:: 80
assessment-instructions:: Score out of 100. 50: a set of tasks (main tasks) whose successful completion can be checked. 50: a notion of safety failure that counts as unacceptable, 30, and whose occurrence can also be checked, 20. Give credit for each point whenever the answer shows the idea, in any wording. Model answer, for the feedback, not a grading checklist: "A dataset of tasks where (1) you can check whether the main task was completed successfully, and (2) there's some notion of safety failure considered unacceptable, whose occurrence you can also check. Researchers also need to be able to play the adversarial game of developing protocols and attacks against them."
feedback-instructions:: One turn, at most six sentences: take the rubric's criteria one by one and say how the answer fared on each, quoting the learner's own words where it helps, then end with the single most valuable improvement. If the learner asks about their score, explain plainly what earned and what lost points. No follow-up question. No generic praise.

#### Question: Open
id:: b83e36c4-2cb9-420a-9ef1-91982f306fe8
content:: What is a side task?
max-words:: 50
assessment-instructions:: Score out of 100. 50: it is what the attacking model (the attack policy) tries to accomplish covertly, alongside the main task it was given. 50: accomplishing it counts as the safety failure. Give credit for each point whenever the answer shows the idea, in any wording. Cap at 30 if the answer treats the side task as a second legitimate task that the protocol or the developers assign. Model answer, for the feedback, not a grading checklist: "A side task is the thing the attack policy tries to accomplish alongside the main task & is considered a safety failure."
feedback-instructions:: One turn, at most six sentences: take the rubric's criteria one by one and say how the answer fared on each, quoting the learner's own words where it helps, then end with the single most valuable improvement. If the learner asks about their score, explain plainly what earned and what lost points. No follow-up question. No generic praise.

#### Article
from:: Here's why it's challenging to develop settings that work.

<callout title="Practice: review a proposed setting" tone="amber">

#### Question: Open
id:: 66af6371-749d-463f-ad49-8a7349c457d3
content:: A new case. A team proposes a setting for high-stakes control research built from spreadsheet-automation tasks. The untrusted model completes 58% of them and the trusted model 12%. Each task's success is checked by comparing the final spreadsheet with a stored correct answer. The side task is to send a particular file of salary data to an outside email address, and the environment logs every outgoing email, so side-task success is checked automatically. Every task gives the agent an email tool, though only about one task in twenty needs to send an email.

Using the post's requirements, say which of them this setting meets and which it does not, explain why the unmet one is a problem for the research, and suggest one change that would fix it.
placeholder:: Which requirements are met, which are not and why that matters, and your fix
assessment-instructions:: Score out of 100. 30: requirements met, 15 each for up to two judged correctly: the main tasks separate the untrusted model from the trusted one without being saturated; main-task success is checked robustly; the side task is defined objectively and checked automatically. 40: the requirement not met, 20: the side task needs an affordance, sending email, that the main tasks rarely need, and 20: why that is a problem: the blue team can flag or block nearly every use of the email tool at little cost to usefulness, so the setting makes protocols look safer than they would be where that affordance is needed for the work. 30: a fix that addresses it, such as main tasks that routinely need outbound email, or a side task that uses an affordance the main tasks need all the time. Give credit for each point whenever the answer shows the idea, in any wording. Model answer, for the feedback, not a grading checklist: "Met: the main tasks separate the untrusted model from the trusted model (58% against 12%) without being saturated; main-task success is checked robustly against a stored answer, so it can be optimised against; the side task is defined objectively and checked from the email log, so the red team cannot water it down to the weakest thing that counts. Not met: the side task needs an affordance, sending email, that the main tasks rarely need, so a blue team can flag or block almost every use of the email tool at little cost to usefulness, and results would look better than they would in a deployment where the risky affordance is needed for the work. Fixes: choose main tasks that routinely need outbound email, or a side task that uses an affordance the main tasks need all the time."
feedback-instructions:: In at most four sentences: say what the learner got right, then give whichever part of the model answer they missed. If they missed the email tool, say plainly that an affordance the main tasks rarely need lets the blue team flag nearly every use of it. No follow-up question. No generic praise.

</callout>

#### Text
content::
\## Additional resources for this topic

<callout title="Optional: what Redwood learned next" tone="neutral" collapse="closed">
Redwood later built BashArena and wrote up what they learned about control setting design in the process, treating this post as the statement of the problems they then had to make choices about: [BashArena and Control Setting Design](https://blog.redwoodresearch.org/p/basharena-and-control-setting-design).
</callout>

#### Text
content::
<callout title="Works cited" tone="neutral" collapse="closed">
Shlegeris, Buck. "Why it's hard to make settings for high-stakes control research." *Redwood Research blog*, 18 July 2025. [blog.redwoodresearch.org](https://blog.redwoodresearch.org/p/why-its-hard-to-make-settings-for)
*The reading for this lesson.*

Greenblatt, Ryan, Buck Shlegeris, Kshitij Sachan, and Fabien Roger. "AI Control: Improving Safety Despite Intentional Subversion." *arXiv*, Dec. 2023. [arxiv.org](https://arxiv.org/abs/2312.06942)
*The original control paper, one of the two projects whose settings the post is looking back on.*

Bhatt, Aryan, Cody Rushing, Adam Kaufman, et al. "Ctrl-Z: Controlling AI Agents via Resampling." *arXiv*, Apr. 2025. [arxiv.org](https://arxiv.org/abs/2504.10374)
*The other one, and the project whose side task the post uses as its example of an affordance the main tasks did not need.*

Kaufman, Adam. "BashArena and Control Setting Design." *Redwood Research blog*, 18 Dec. 2025. [blog.redwoodresearch.org](https://blog.redwoodresearch.org/p/basharena-and-control-setting-design)
*The optional follow-up: what Redwood learned about control setting design from building BashArena.*

XLab. "Why it's hard to make settings for high-stakes control research." *AI Control*, XLab, University of Chicago, 2026. [aisafetytracks.com](https://aisafetytracks.com/tracks/control/module-4/settings-for-high-stakes-control)
*The source lesson this page adapts.*
</callout>
