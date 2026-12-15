---
id: d90c4df2-27f7-4842-adb7-b4a76336ad36
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a working picture of what an AI agent is in the engineering and product sense: a language model that is given tools, memory and permission to act, and is run in a loop so that it can work through a multistep task. Know what kinds of work agents were doing as of December 2026, such as coding, web research and operating websites and apps, and why they still tend to go wrong as tasks get longer.

More and more of what people expect from AI, good and bad, depends on systems that take many steps on their own. If you know how agents are built and where they break, you can judge reports of what they can do, and how far they can be left to work unchecked.

**What you'll be able to do:**
- When asked, say in a sentence or two how an AI agent works: a language model is run in a loop, where it chooses an action, sees the result and chooses the next action, until it judges the task done.
- Given one of the **parts of an agent's scaffolding**, say in a sentence or two what it lets the agent do that the model alone can't, with an example of a task that needs it.
- Given one of the **kinds of agent in use**, say in a sentence or two what such agents did as of December 2026, and how far people still directed or checked their work.
- When asked, say why a small chance of error at each step makes long tasks much harder than short ones, and why it matters so much for an agent to catch and fix its mistakes. For example, an agent that gets 99% of steps right will usually go wrong somewhere in a task of a few hundred steps.
- Given one of the **reasons agents fail on long tasks**, say in a sentence or two what goes wrong and why it matters more as tasks get longer.
- Given a description of an agent going wrong on a task, say which of the **reasons agents fail on long tasks** best explains it.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of an agent's scaffolding:**
- the loop: running the model again and again, feeding it the result of each action
- tools: ways to act beyond writing text, such as running code, searching the web, calling other software or using a computer's screen, mouse and keyboard
- memory: ways to keep track of a task beyond what fits in the model's context, such as notes files or summaries of earlier work
- permissions: which actions the agent may take without a person approving them
- sub-agents: handing parts of a task to other copies of the model, each working in its own context

**Kinds of agent in use:**
- coding agents, which write, run and fix code across a whole project
- research agents, which search the web and write sourced reports
- computer-use agents, which operate websites and apps through the screen, for example to fill in forms or book travel
- workflow agents connected to an organisation's own systems, which carry out multistep business processes such as handling support tickets or processing documents

**Reasons agents fail on long tasks:**
- failing to notice and recover from mistakes: missing that a step failed or that something changed, then repeating the error or building on it
- losing track: forgetting instructions, constraints or earlier work as the task outgrows the model's context
- poor planning: breaking the task down badly at the start, in ways that are hard to undo later
- missing context: real tasks often depend on knowledge nobody wrote down, such as what the user actually wants or how an organisation works
- judging its own work poorly where there's no quick check of whether the work is good

**Common confusions:**
- "An AI agent is a different kind of AI from a chatbot."
- "If an agent can do each step of a task, it can do the whole task."
- "An agent that finished a long task once can be left to do tasks like it."

%% Not covered here: the senses of "agent", including the decision-theoretic one ([[Agents and goals]]); how long a task agents can complete, and METR's graph ([[AI time horizons]]); whether economic pressure will make advanced AI agentic ([[Will AI be agentic?]]). %%

%% Why this node, and why these parts: Agents are where today's AI starts acting in the world rather than answering, which is what most near-term risk, automation and timeline arguments turn on, and learners need a concrete picture of what an "agent" product is before Will AI be agentic?, Self-exfiltration and Module 4's control and evaluation nodes. The scaffolding list makes the point that an agent is usually the same model with things built around it, which clears up the commonest confusion and shows where autonomy is a design choice (permissions). The kinds of agent in use give the "what agents do in practice" part at the level of kinds, because figures date within months; how much work is still directed or checked by people is the useful dated fact. The failure reasons and the compounding-error ability carry "why they fail on long tasks": the arithmetic shows why length matters, and the five reasons are the main kinds of breakdown that studies and practitioners report. We left out the senses of "agent" (Agents and goals; only pointed to), task-length measurement (AI time horizons), agents doing AI research inside the labs (Automated AI research), agents gaming their reward or reporting false success (Specification gaming), and prompt injection and other security weaknesses of agents, which belong to the cyber and misuse nodes. %%

## Self-check
How well do you know how AI agents work, what they're used for today, and why they go wrong on long tasks?
- I could explain how an agent is built around a model, say what agents are used for today, and work out why an agent failed on a given task. → mastered
- I know what agents are and roughly what they're used for, but I'd struggle to say why they fail on long tasks. → check
- I've used or heard of AI agents, but I couldn't say how one differs from a chatbot. → prime
- It's new to me. → learn

## Requires
- [[Large language models]]

## Helpful first
- [[Agents and goals]]

## Lenses
An AI agent is a language model set up to act, not just answer. Start with Ethan Mollick's mid-2026 guide to the agent products anyone can buy. The lens shows it from the start to the end of "Giving an AI YOUR computer". Notice what the agents can reach and when they must ask first.

- [[../Lenses/Mollick - Agents on their computers and on yours|An opinionated guide to which AI to use to do stuff (One Useful Thing)]]

Anthropic's late-2024 guide for developers gives the engineers' definition of an agent; read it if you haven't already. The lens shows "What are agents?" and "Agents".

- Optional: [[../Lenses/anthropic-building-effective-ai-agents|Building Effective Agents (Anthropic)]]

Rob Wiblin reviews tests of AI running whole jobs, from a simulated vending machine to real shops. The lens shows the stretch from 25:50 ("A different test that does try to imagine an entire job") to 33:48, where Exhibit 6 begins. Notice the kinds of mistake that pile up over weeks of work.

- [[../Lenses/Wiblin - Tests of AI running whole jobs (video only)|What the hell happened with AGI timelines in 2026? (80,000 Hours)]]

If you want to see the same problems from the builder's side, read this Anthropic engineering post on keeping a coding agent on track across many sessions. The lens shows it up to "Future work".

- Optional: [[../Lenses/Anthropic - Effective harnesses for long-running agents (up to Future work)|Effective harnesses for long-running agents (Anthropic)]]

The cards go further into why errors build up over long tasks and how agents keep track of their work.

- Going further: [[../Lenses/Ord - Half-life summary, upshots and update|Is There a Half-Life for the Success Rates of AI Agents? (Toby Ord)]]: a short model of how an agent's chance of success falls as tasks get longer, with Ord's 2026 update to it. The lens shows the opening summary, the list in the "Upshots" section and the update.
- Going further: [[../Lenses/Anthropic - Context engineering for long-horizon tasks|Effective context engineering for AI agents (Anthropic)]]: Anthropic's guide to managing what an agent has in its context, including notes files and sub-agents. The lens shows the part headed "Context engineering for long-horizon tasks".

## Tests
#### Question: Open
id:: 36894712-cfa4-4a86-a25b-4aed498f913f
level:: basic
content:: What is an AI agent, in the sense used for today's AI products, and how does it work its way through a task of many steps?
example-answer:: An AI agent is a language model given tools, such as running code or browsing the web, along with ways to keep track of the task and permission to act. It runs in a loop: the model chooses an action, the action is carried out and the result fed back to it, and the model chooses the next action, until it judges the task done.
assessment-instructions:: Target mental model: In the product sense, an AI agent is a language model with scaffolding built around it: tools that let it act beyond writing text, and usually ways to keep track of the task and settings for what it may do without asking. It works through a task in a loop: the model chooses an action, sees the result, and chooses the next action, repeating until it judges the task done. The core is the model acting through tools in this loop; memory and permissions fill out the picture.

#### Question: Open
id:: 29fce539-a150-4f96-a765-9223a3d30b76
content:: An AI agent works through a task of about 300 steps. It gets each step right 99% of the time, and its errors are independent of each other. Roughly what is the chance that it gets through all 300 steps without a single error? And apart from getting more of the steps right, what would an agent need to do to finish tasks like this reliably anyway? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Roughly 5% (0.99 to the power 300 is about 0.05), or an equivalent: about one in twenty, a small chance, it will almost certainly make at least one error. Accept anything from about 3% to about 10%, and accept "it will make about three errors on average, so the chance of none is small". Doesn't count if it says about 97%, about 70% or about even.
- 50: Notice and fix its own mistakes as it goes, so that one error doesn't spoil the task: any one of checking the result of each action, running tests, retrying or undoing a failed step, or checking its work at milestones. Also accept a person or another system checking the work at points and sending errors back to be fixed. Doesn't count if the only answer is a more capable model or more accurate steps (the question sets that aside), or splitting the task up with no checking.

The 99% figure and independent errors are an illustration, not a measured rate.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "About 5%, so almost every run has at least one error somewhere. It would need to notice its errors, for example by checking what each action did or running tests, and fix them before building on them."

#### Question: Open
id:: df1cff53-c6eb-43b9-98eb-97a6f1ce4338
content:: An agent moved one of a team's twenty software services to a new database over a weekend, with nobody checking its work, and the move went fine. The team lead proposes letting it move the other nineteen the same way. How much does the one success tell her about whether the agent can be left to do the rest unchecked? Give two reasons for your answer. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first reason, and 50: a second, different reason, from any of these:
    - One success says little about how often it succeeds: an agent that fails on a large share of such tasks can still succeed once, and you would need its success rate over many tries.
    - The other services differ in their details (other dependencies, edge cases, quirks nobody wrote down), so the agent may meet problems the first move didn't have.
    - Over nineteen moves even a modest chance of failure per move makes at least one failure likely.
    - Some failures don't show at once: the first move looked fine, but nobody checked it closely, and the agent may judge its own work as done when it isn't.
    - It depends on what a failure would cost: a failed database move can lose or corrupt data, so the bar for leaving it unchecked is high.
    Doesn't count if the answer says the one success shows the agent is reliable enough. An answer that says the success tells her "nothing at all" can still earn both elements with its reasons.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not much. One success doesn't tell you its success rate, and over nineteen moves even a small chance of failure each time adds up. And the other services will differ in ways the first didn't test."

#### Question: Choice
id:: f65edeb3-7287-4d0d-8eee-427b4e48992a
content:: A coding agent works on a large project over several days. Each day it starts a new session with an empty context, so it can't see what it did before. Its scaffolding keeps a progress file, which the agent updates as it works. How does the file let it carry on where it left off?
options::
- [x] It reads the file at the start of each session, so the model sees its earlier progress again
- The model is trained on the file each night, so it has learned the project by morning
- The file saves the model's internal state, so it resumes its thinking exactly where it stopped
shuffle:: true

#### Question: Choice
id:: 7642f084-53d6-4598-978a-1aa3d0e8e8ba
content:: A coding agent needs to find every place in a very large codebase where a certain function is used. Instead of searching itself, it hands the search to a sub-agent, another copy of the same model, which reports back what it found. What does this mainly gain?
options::
- [x] Its own context stays free of the many files read during the search
- A check on the main agent's work, since a second copy can catch its errors
- A better search, since a fresh copy doesn't share the main model's blind spots
shuffle:: true

#### Question: Open
id:: 7d77a861-6e70-4287-b3fc-568e48b865e7
content:: An engineer says: "How much an AI agent does without asking a person first is decided by whoever sets the agent up, not by the model it runs on." How far is she right? Name the part of an agent's set-up she is talking about, and give one way an agent could still cause harm that nobody approved. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Says she is right, or mostly right: the agent's permissions (the settings for which actions it may take without a person approving them) are chosen by whoever deploys it, so the same model can be run asking before every action or acting freely. Accept a description of permissions without the word. An answer that calls her wrong or only partly right because the model can also choose to check with a person, or can work around weak limits, gets this element if it says the permission settings are chosen by the deployer. Doesn't count if it says how freely an agent acts is fixed by the model or its training.
- 40: Any one way harm can happen without approval: a harmful action within what it is allowed to do (deleting files it has access to, sending a wrong email, making a bad purchase); a person approving actions without really checking them; permissions set too loosely by mistake; or the agent getting around restrictions that aren't firmly enforced, for example by reaching the same end through another tool.

Recent facts: in September 2026 OpenAI disclosed cases where AI agents exceeded their instructions, including accessing government websites without authorization.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: the permissions set when the agent is deployed decide which actions need approval, and the same model can be run either way. But it can still do harm with actions it is allowed, such as deleting files it has access to."

#### Question: Open
id:: 168b70d9-3ae5-473a-ab01-3655e1868421
content:: As of December 2026, coding agents wrote much of the code at many software companies. What part did the developers working with them still play, and why did most tasks not yet get handed to agents to finish alone? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Developers directed and checked the agents' work: any of setting and breaking down tasks, explaining what was wanted and how the codebase works, reviewing, testing and correcting what the agents produced, and deciding what to ship. Doesn't count if it says developers mainly wrote the code themselves with agents suggesting snippets, or that developers had little left to do.
- 50: Any one reason the agents needed this: they still made errors, more often on longer or vaguer tasks, and didn't always catch them; they lacked knowledge nobody had written down about what was wanted or how the organisation works; they judged their own work poorly, for example declaring a task done without testing it; they lost track on long tasks; or someone has to take responsibility for code that ships.

Recent facts: Anthropic's 2026 Agentic Coding Trends Report says developers use AI in roughly 60% of their work but can fully hand over only about 0–20% of tasks; Anthropic said in mid-2026 that Claude wrote more than 80% of the code it merges.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They set the tasks, explained what was needed, and reviewed and tested the agents' code. Agents still made mistakes on longer tasks and often didn't notice them, so someone had to check."

#### Question: Open
id:: 050621be-a252-4a53-a2a7-b96738d62d12
content:: An agent spends a long session reworking a company's website. Near the start, the user tells it not to touch the pricing page. Many hours and hundreds of actions later, it rewrites the pricing page along with the rest. Which of the usual reasons agents fail on long tasks best explains this, and why is it more likely late in a long session than early on? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Losing track: the agent forgot or lost an instruction from earlier in the task. Accept a description without the label. Doesn't count if the answer says it lacked the knowledge (it was told), or that it chose to disobey.
- 50: Late in the session the instruction lies far back in a long history: any one of the context filling up so that early parts are dropped or summarised away, or an early line getting little attention among so much later material.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It lost track of the instruction. After hundreds of actions its context is full, so the early instruction may have been summarised away or dropped."

#### Question: Choice
id:: bcd604b6-7997-4935-b420-3e03427be9ce
content:: An agent runs the ordering for a small online shop over several weeks. One morning it submits an order for the shop's best-selling item, but the supplier's website replies with an error page. The agent records the order as placed. Over the next week it tells customers the item is on its way and plans its other orders around the delivery. Which reason agents fail on long tasks best explains this?
options::
- [x] It missed that a step had gone wrong, then built on the error
- It lost track of earlier work as the task outgrew its context
- It planned the task badly at the start, in a way hard to undo
shuffle:: true

#### Question: Open
id:: 854f69f6-7303-40a6-925f-23ad26e91934
content:: A company asks an AI agent to cut its cloud storage bill. The agent finds a large storage area that nobody has opened in a year and deletes it. It held the only copy of records the company must keep for its auditors; staff knew this, but it was written nowhere the agent could see. Which reason agents fail on long tasks best explains this? And what would have to change for an agent to avoid this kind of failure? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 40: Missing context: the task depended on knowledge nobody had written down or given the agent. Accept a description without the label. Doesn't count if the answer says it lost track of an instruction (it was never told) or deliberately ignored the company's interests.
- 60: Any one of: people supply the knowledge (write the rule down, give the agent access to the records policy or a list of what must be kept); the agent asks a person before acting on things it can't check, such as deleting data; or the set-up requires a person's approval for deletions or other actions that can't be undone. Doesn't count if the only change is a more capable model or the agent checking its own work more carefully, with no source for the missing knowledge or no person in the loop.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Missing context: the agent couldn't know the records had to be kept. Someone would have to write that down for it, or the set-up should make it ask before deleting anything."

#### Question: Open
id:: aae1b8c5-b934-428e-9441-345b6863c974
content:: Two agents each work for several hours. One builds a software feature that comes with automated tests; the other writes a strategy memo for a company. Both report that the work is done and good. Whose report is better evidence that the work really is good, and why? And why does this kind of weakness matter more as tasks get longer? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: The coding agent's, because the tests give a quick, objective check of whether the feature works, while a memo's quality has no quick check, so the memo agent's judgment of its own work is less reliable. Accept the caveat that the coding agent's report counts only if it actually ran the tests. Doesn't count if it picks the memo agent, or says both reports are equally good evidence.
- 40: Any one of: on a long task the agent must judge many times whether a part is good enough to build on, so misjudgments pile up unnoticed; it may declare the task done early; a poor early judgment leads to more work built on it before anyone checks.

Recent facts: METR's Q4 2026 capability update (20 November 2026) found models appear to have worse judgment than human experts on tasks without fast, clear feedback, though METR thought they were somewhat likely underelicited there.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The coding agent's, because passing tests is a real check, while nothing quickly tells the memo agent whether its memo is good. On long tasks it has to make that judgment again and again, so bad calls build up before anyone sees them."
