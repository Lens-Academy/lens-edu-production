---
id: cc4cce03-8634-479d-afd3-be2e83a30d3e
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a picture of what the most capable AI systems can do as of late 2026. Be able to describe their performance in coding, writing, mathematics, science, and long autonomous tasks.

Because AI is moving at a fast pace, it's common for people who talk about AI to base their claims on their experiences with older systems that are far behind the current state of the art. That leads them to underestimate the power of current and likely future systems, and adopt bad strategies.

**What you'll be able to do:**
- Given one of the **areas**, name from memory two or three of the **kinds of task** frontier systems could do in it as of November 2026.
- Given a description of a new task, say whether frontier systems could typically do it as of November 2026, using the **kinds of task** as reference points.
- Given one of the **outdated pictures**, or a remark that relies on one, say in a sentence how the state of AI as of November 2026 differs from it.
- Given a report of something an AI system did, say which of the **ways capabilities reach the public** that system came through, and why the products most people use may make AI look less capable than the frontier systems are.
- When asked, say why a claim about current capabilities needs a date, and roughly how fast such claims go out of date.

**Areas:**
- writing
- coding
- maths and science
- long autonomous tasks

**Kinds of task:**
- writing: researching a question on the web and drafting a long, sourced report
- writing: editing, summarising and translating long documents to a professional standard
- coding: building and debugging working software from a description, over many hours without supervision
- coding: writing most of the code at frontier AI companies
- maths and science: producing new research-level mathematical results, checked as formal (Lean) proofs
- maths and science: formalising major known proofs in days or hours
- long autonomous tasks: completing software tasks that take a skilled person a working day or more, about half the time
- long autonomous tasks: operating a computer through its ordinary interface, such as browsing and using apps

**Outdated pictures:**
- "AI can only manage tasks of a few minutes, or an hour at most."
- "AI writes snippets of code, but people do the real engineering."
- "AI can't produce new mathematics."
- "AI fails at novel puzzles unlike anything it was trained on."

**Ways capabilities reach the public:**
- widely available products
- restricted releases to selected partners
- unreleased models used inside the labs

%% Not covered here: why abilities are uneven and what AI still can't do (Jagged capabilities); measuring task length and reading METR's graph ([[AI time horizons]]); AI speeding up AI research ([[Automated AI research]]). %%

%% Why this node, and why these parts: We're including this node because judgments about risk, timelines and policy rest on a picture of what AI can do now, and that picture changes within months, so people, including many in AI safety, reason from one that's a year old. The four areas are the scope note's, and they're where progress bears most on risk: coding and long autonomous work feed automated AI research and loss-of-control worries, and new maths shows reasoning beyond recall. The outdated pictures are there because they're what people still say in conversation and they're clearly out of date, as distinct from the contested skeptical views, which belong to AI capabilities skepticism. The point about restricted and internal models is there because the strongest systems are now often held back, so "what I can use" understates "what exists". Following the scope note, questions test kinds of task, not scores. We left out failures and hallucinations (Jagged capabilities), METR's method (AI time horizons), benchmark scores (Benchmarks), and hacking and bio abilities, which belong to the cyber and biorisk nodes. %%

## Self-check
How up to date is your picture of what the most capable AI systems can do?
- Very. I could say what frontier systems can do this month in writing, coding, science and long tasks. → mastered
- Fairly, from using AI products, but I don't follow what the frontier systems can do. → check
- I last looked closely a year or more ago. → prime
- I don't have much of a picture. → learn

## Requires

## Helpful first
- [[Large language models]]
- [[AI agents]]
- [[../_deprecated/Context Accelerator LOs/Benchmarks]]

## Lenses
To get a sense of what AI can do now, start with this episode of the 80,000 Hours video podcast, in which Rob Wiblin goes through the evidence of 2026, from coding agents that work alone for many hours to where agents still struggle to run a business. Watch from 1:17 to 23:02. It was recorded in July 2026, and at the pace it describes, a few months make a big difference. As you watch, ask what has probably changed since then. The lenses below give some newer examples, such as the Lean-verified proof of the Riemann hypothesis that an Anthropic mathematician and Claude announced in November 2026.

- [[../Lenses/wiblin-what-the-hell-happened-with-agi-timelines-in-2026|What the hell happened with AGI timelines in 2026? (80,000 Hours)]]

Wiblin talked mostly about what the labs' models do. In the next lens, Ethan Mollick shows what the products anyone can buy do: check a 400-page manuscript and its references in half an hour, operate a computer's browser and apps, and work for hours on a job. Read it if you haven't tried this year's AI products yourself.

- Optional: [[../Lenses/mollick-an-opinionated-guide-to-which-ai-to-use-to-do-stuff|An opinionated guide to which AI to use to do stuff (One Useful Thing)]]

AI has also produced new mathematics. The next lens, from IEEE Spectrum, reports on the November 2026 proof of the Riemann hypothesis by Anthropic mathematician Levent Alpöge working with Claude. The proof was written in Lean, a computer proof assistant, and checked in under 48 hours; the lens also says why some mathematicians won't yet call it proven. Read it if you doubt that AI can prove new mathematical results.

- Optional: [[../Lenses/skuse-when-is-a-computer-verified-result-truly-called-a-mathematical-proof|When Is a Computer Verified Result Truly Called a Mathematical Proof? (IEEE Spectrum)]]

The models available to outsiders lag behind the best models used inside the labs. In the next lens, Cleo Nardo explains why: some models are never released, releases are delayed, and access is limited by safeguards and cost. Nardo writes to argue for wider access. Read it if you're unsure why public products fall behind the labs' best models, and read only "What kinds of model access gap should we worry about?".

- Optional: [[../Lenses/nardo-model-access-for-third-parties-its-a-big-deal|Model access for third-parties: it's a big deal! (LessWrong)]]

So going by the products you can try yourself, you might underestimate what the labs' best models can do. The remaining lenses go into AI's current abilities to speed up software projects, including in AI labs.

- Going further: [[../Lenses/anthropic-when-ai-builds-itself|When AI builds itself (Anthropic)]]: Anthropic's own evidence on how much of its work Claude does, from writing over 80% of merged code to running experiments for many hours. Read "Evidence from the outside world" and "Evidence from within Anthropic".
- Going further: [[../Lenses/AIF - Massive Easy-to-Verify SWE Tasks|Massive Easy-to-Verify SWE Tasks]]: Ryan Greenblatt on why AIs can build software that would take people months when success is cheap to check with tests, and why that doesn't carry over to every task. Read the first two sections.

## Tests
#### Question: Open
id:: 760a44d6-3bd7-4e17-aeac-387998658654
level:: basic
content:: Compared to one or two years ago, what difficult things can the most capable AI systems do now (as of late 2026) that they couldn't do before?
example-answer:: As of late 2026, the most capable AI systems (including frontier and internal lab models) can sustain autonomous coding and computer-use work for many hours—completing day-long software tasks roughly half the time and writing most of the code at leading AI labs—research the web to produce long, sourced reports, and generate new research-level mathematical proofs formally verified in Lean.
assessment-instructions:: Target mental model: As of November 2026, the most capable AI systems could, in writing, research a question on the web to draft a long, sourced report, or edit, summarise, and translate long documents to a professional standard. In coding, they could build and debug working software from a written description over many hours without supervision, and they wrote most of the code at frontier AI companies. In mathematics, they could produce new research-level results checked as formal proofs (such as in Lean) and formalise major known proofs in hours or days. On long autonomous tasks, they could sustain unsupervised work for many hours—completing software tasks that take a skilled person a working day or more about half the time, and operating computers through ordinary interfaces like browsers and apps.

Facts: 2026 facts from the LO that learners may validly cite as examples: By mid-2026, widely available AI products could search the web to draft long sourced reports and check a 400-page book manuscript and its references in about half an hour. Anthropic reported in mid-2026 that Claude writes about 80% of its merged code (with other reports over 90%), and by spring 2026 the strongest coding agents completed software tasks taking a skilled person 16–20 hours about half the time; frontier systems could also operate computers through ordinary interfaces such as browsers and apps. In mathematics, an unreleased Claude model raised the proven share of Riemann zeta zeros on the critical line from 41.6% to 67.2% with a Lean proof (August 2026); OpenAI released AI-generated results including a proof of the 'quasi-Riemann hypothesis' (October 2026); Anthropic formalised Fermat's Last Theorem in 11 days (September 2026) and in 30 hours (November 2026); and on 20 November 2026 an Anthropic mathematician working with an unreleased Claude model announced a Lean-verified proof of the Riemann hypothesis (formally checked, though not yet understood by mathematicians). Capabilities reach the public via widely available products, restricted releases to selected partners, and unreleased models used inside the labs, so public products often understate what exists; claims about current capabilities go out of date within months.

#### Question: Open
id:: c5bb223c-e811-424a-b266-8420593cb853
content:: As of November 2026, AI systems had gone beyond solving textbook and competition problems in mathematics. Name two different kinds of mathematical work that frontier AI systems had done by then. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: one kind is producing new research-level results, proofs nobody had before. Any example or none is fine; examples include raising the proven share of zeros of the Riemann zeta function on the critical line (August 2026), the proof of the "quasi-Riemann hypothesis" (October 2026), work on the Jacobian conjecture, or the Lean-verified Riemann hypothesis proof announced on 20 November 2026.
- 50: a second, different kind is formalising proofs so that a proof checker such as Lean verifies them, including turning major known proofs into formal proofs quickly (Fermat's Last Theorem in days or hours). Checking a new result in Lean is part of the first kind, not a second kind.

Recent facts: in August 2026 an unreleased Claude model raised the proven share of zeta zeros on the critical line from 41.6% to 67.2%, with a Lean proof. In October 2026 OpenAI released AI-generated results including a proof of the "quasi-Riemann hypothesis", which mathematicians have called the most significant AI-for-maths result so far. Anthropic formalised Fermat's Last Theorem in 11 days in September 2026 and in 30 hours by 9 November. On 20 November 2026 an Anthropic mathematician working with an unreleased Claude model announced a Lean-verified proof of the Riemann hypothesis; the formal proof has been checked, but mathematicians have not yet understood the argument. Don't mark an answer up or down for whether it treats that proof as accepted. Two kinds that are the same kind in different words get 50. Competition or olympiad problem-solving doesn't count, since the question excludes it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They proved new research results, like raising the share of zeta zeros known to lie on the critical line, and they turned known proofs into Lean-checked formal proofs, doing Fermat's Last Theorem in days."

#### Question: Open
id:: ef6b409e-5b77-441b-a8b7-326913c8c25b
content:: A friend who last used AI coding tools in 2024 says: "AI writes snippets of code, but people do the real engineering." As of November 2026, roughly how much of the code at a frontier AI company such as Anthropic was written by AI, and what is one kind of larger engineering work that AI agents were doing? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: most of it, around 80% at Anthropic. Accept "most", "about three-quarters or more" or any figure from about 70% to over 90%. Doesn't count if the answer says under half.
- 50: any one of: building working software or whole features from a description; debugging and fixing code across a codebase; working on a programming job without supervision for many hours, a working day or more; running experiments.

Recent facts: Anthropic reported in mid-2026 that Claude writes about 80% of its code; other reports put it over 90%.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Most of it, around 80%, and agents were building and debugging whole features from a description, working for hours on their own."

#### Question: Choice
id:: 04644c04-d48c-4935-96f4-6c87d35291d4
content:: A charity gives a frontier AI coding agent a two-page written description of a volunteer-scheduling web app it wants, with user logins, a database and automated tests. As of November 2026, what would the agent typically manage with little or no human help?
options::
- [x] Build the whole app, with its tests passing, within hours
- Write the separate parts, leaving a person to design and join them
- Produce complete-looking code that usually fails to run
- Build the screens, leaving the database and logins to a person
shuffle:: true

#### Question: Open
id:: f9e1ef6e-7041-4921-b333-f5081efb81ef
content:: As of November 2026, a policy researcher asks a frontier AI product with web search to research how AI laws in the EU and California treat general-purpose models, and to draft a 15-page report citing its sources. What would the product typically deliver, and roughly how long would it take? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: a full-length, organised draft report with citations to real sources, of roughly professional quality. Mentioning that the draft should be checked, as any draft should, is fine. Doesn't count if the answer says it would give only a short or generic answer, couldn't search the web, or that most of its sources would be invented.
- 40: minutes to an hour or so. Accept anything up to a couple of hours. Doesn't count if the answer says days.

Recent facts: research products that search the web and write long sourced reports have been widely available since 2025; by mid-2026 public products could also check a 400-page book manuscript and its references in about half an hour.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A long, organised draft report with real citations, good enough to edit rather than rewrite, within half an hour or so."

#### Question: Open
id:: a25b329e-1dae-4d86-9a4f-9de3789d81a0
content:: As of November 2026, a shop owner wants an AI agent to work through 300 supplier invoices that arrive as PDF email attachments, type each one into an online accounting service that offers no API or integration, and flag any that don't match the purchase orders. How much of this job could a frontier AI agent typically do on its own, and how would it get the data into the accounting service? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: most or all of the job, working for hours with little supervision. Noting that the owner should spot-check the results is fine. Doesn't count if the answer says the agent couldn't do the job or could only help one invoice at a time with a person driving.
- 50: by operating the computer through its ordinary interface, the way a person would: reading the screen and clicking and typing in the browser, so no API is needed. Doesn't count if the answer says an API or integration would have to be built first.

Recent facts: by mid-2026 widely available agent products could take over a computer's mouse, browser and apps ("computer use") and do the equivalent of many hours of human work in one go.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could do most or all of it over a few hours, opening each PDF and typing the data into the accounting website through the browser like a person would, then listing the mismatches."

#### Question: Open
id:: 58331284-929a-4949-a242-a38f2b649819
content:: A slide from a 2024 talk says: "AI fails at novel puzzles unlike anything it was trained on." As of November 2026, how does the state of AI differ from this? Give one piece of evidence from 2026. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: frontier AI systems now solve such puzzles well, so the slide is out of date. Doesn't count if the answer says the slide is largely still true.
- 50: evidence: ARC-AGI-3, a set of novel interactive puzzles designed so that training data wouldn't help, went from frontier models scoring under 1% at its launch in March 2026 to about 100% by autumn 2026. Accept other accurate 2026 evidence of AI solving new problems unlike its training data, such as new research-level mathematical results.

Recent facts: as stated in the second element; GPT-6 Astra scored 99.9% on ARC-AGI-3 in September 2026.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "AI now solves those puzzles: frontier models went from under 1% on the new ARC-AGI-3 puzzles in March 2026 to about 100% by autumn."

#### Question: Choice
id:: 820df9af-21e2-46d1-8a84-52744ec4c611
content:: In August 2026 Anthropic reported that a Claude model had raised the proven share of zeros of the Riemann zeta function lying on the critical line from 41.6% to 67.2%, with the proof checked in Lean. At that time, what access did people outside Anthropic have to the model that did this?
options::
- [x] None: it was used inside the lab and not released
- Anyone with a paid Claude subscription could use it
- Only mathematicians in a restricted partner program
- Anyone could use it through the free Claude app
shuffle:: true

#### Question: Open
id:: 56f7fbda-db2b-4105-bd95-43d21817b7aa
content:: Someone judges how capable AI is from the free chatbot app on their phone. As of November 2026, name two separate reasons the most capable AI systems that exist could be well ahead of what they're using. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: one reason from the list below.
- 50: a second, different reason from the list below.

Reasons: free tiers use smaller or more limited models and settings than the best paid products, such as less thinking time and no agent or computer-use tools; some of the strongest models are released only to selected partners (for example Claude Mythos, a restricted release); labs have stronger models they haven't released and use internally (for example the unreleased models behind 2026 maths results), held back for safety, cost or competitive reasons; safeguards on public products limit what they will do. Two reasons that are the same in different words count once.

Recent facts: Claude Mythos 5.2 (November 2026) is a restricted release. On 24 November 2026 Axios reported, from mostly unnamed sources, that many staff at Anthropic and OpenAI doubt their strongest unreleased models can be released safely; this is reported, not established, and an answer needn't mention it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The free app runs a cheaper model than the paid ones, and the labs have stronger models they keep internal or give only to selected partners."

#### Question: Open
id:: fb8ed54b-fe10-42ef-804f-485d151c48c0
content:: A colleague preparing a talk says: "Any claim about what AI can or can't do should come with a date." Do you agree, and roughly how quickly do such claims go out of date? Give one example of a claim about AI that went from true to false within about a year before November 2026. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: agrees, saying such claims can go out of date within months (anything from a few months to about a year). Doesn't count if the answer says capabilities change over years or decades, or are mostly stable.
- 50: one accurate example, such as: "AI agents can only manage software tasks of an hour or two" (true in mid-2025; by spring 2026 the strongest agents managed tasks of 16–20 hours about half the time); "AI fails at novel puzzles" (ARC-AGI-3 went from under 1% in March 2026 to about 100% by autumn); "AI can't formalise a major proof such as Fermat's Last Theorem" (Anthropic did it in 11 days in September 2026, and in 30 hours by November). Accept any other accurate example.

Recent facts: as listed in the second element.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes, they can go stale within months. For example, frontier models scored under 1% on the novel ARC-AGI-3 puzzles in March 2026 and about 100% by autumn."
