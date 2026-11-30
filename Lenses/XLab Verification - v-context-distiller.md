---
id: 'db7d0ba6-4789-4018-8ea1-5b040ccb7528'
title: "Context Distiller"
tldr: "A system card, a government evals report, an IAEA safeguards report, and a $300 million export-control order: pick one and work it like an editor. Clip the handful of facts that would change what someone does, rewrite each for a specific reader, name who the report was built from and who reads it next, then thread every point to a desk. A fact you never clipped can reach no one. That gap is the lesson."
summary_for_tutor: "Opening page of the Distiller exercise. The learner picks one of four reports (the fictional, in-universe Claude Opus 4.7 System Card; the UK AISI Frontier AI Trends Report, 2025; IAEA GOV/2026/8 on Iran; the BIS settlement order against Seagate, 2023) and works it in the Distiller widget in five steps: clip passages from a pool of core facts and planted decoys into a capped notebook, tap each clipping to compress it into the report's post, commit the upstream actors, commit the downstream readers, then thread each distilled point to a reader and deliver. This page carries the five steps, the worked example, the four report descriptions, the optional warm-up question, and how the widget runs. The reports are on four report pages that follow, as a choose-one group; the widget, the four keys and an optional closing question on the gap the delivery exposed are on the page after them. Do not reveal a key before the learner delivers. The system card is fictional and says so; treat its numbers as teaching material, not as facts about a released model."
tags: [wip]
reading_minutes: 5
tutor_minutes: 5
---
#### Text
content::
An alignment researcher and Congressional staffer have very different backgrounds, context levels, and priorities when reading the same AI model safety evaluation, and so will come away with separate conclusions, assumptions, and action items. You just learned about the importance of considering upstream context and downstream consequences: now, you will apply this knowledge to distilling audience-specific information from a real report.

\## The Five Steps

In this exercise, you’ll pick a real report and work through it in five steps:

1. **Identify upstream.** Whose data, claims, and access was this report built from? Pick the upstream actors from the list.
2. **Identify downstream.** Who reads this report next, and what does each reader need from it? Select the audiences.
3. **Clip.** Pull the passages that actually matter from the full report. Most of it won’t make the cut.
4. **Distill.** Rewrite each clip for a specific audience. A researcher, a policy staffer, and a journalist need very different things from the same paragraph.
5. **Thread.** Connect each distilled piece to the audience it serves. If a piece doesn’t serve anyone, it shouldn’t be in your report.

\## Worked Example

<callout title="Worked example" tone="blue">
The Future of Life Institute’s AI Safety Index, a scorecard that grades AI companies on safety.

- **Written by:** the Future of Life Institute, an advocacy nonprofit.
- **Upstream:** the labs’ own public documents (system cards, safety policies) and a panel of expert reviewers. FLI has no inside access; everything it grades comes from what companies chose to publish.
- **Downstream:** journalists (who need the headline grades), the graded labs (who need to know where they lost points), and the public (who need a simple comparison). Notice the grades compress detail by design; that’s what its audiences need.
</callout>

\## Your Options (Pick One){>>{"author":"Elias's AI","timestamp":1788016774544}@@"Choose and Distill a Report" was XLab's PageBreak title, imported as a duplicate heading; kept only the real heading.<<}

- **Claude Opus 4.7 System Card** (Anthropic, 2026) (fictional teaching document): an AI company’s own report on its newest model’s capabilities, risks, and safety testing.
- **Frontier AI Trends Report** (UK AI Security Institute, 2025): a government institute’s public assessment of where frontier AI capabilities are heading, based on its testing of leading models.
- **IAEA Safeguards Report on Iran** (GOV/2026/8): international nuclear inspectors’ quarterly findings, the closest existing analogue to what an AI treaty inspectorate would publish.
- **BIS Settlement Order Against Seagate** (US Commerce Department, 2023): the enforcement document behind a \$300 million fine for shipping hard drives to Huawei in violation of export controls.

#### Question: Open
id:: 4bbefd68-b623-40f7-a582-fe32a9243ce7
content:: Optional: For {--{"author":"Lens EA's AI","timestamp":1795747390451}@@each:--}{++{"author":"Lens EA's AI","timestamp":1795747390451}@@each:++} where did it come from, who reads it next, and what do they need from it?
assessment-instructions:: Score out of 100. 40: where each of the four reports came from, 10 each: who produced it and from what position or interest, for example an AI company reporting on its own model and its own testing, a government institute reporting on its own tests of models the labs let it access, an international inspectorate reporting what its inspectors found, an enforcement agency documenting a penalty it imposed. 60: who reads each report next, 15 each: a plausible next reader together with what that reader needs from it, with 5 of the 15 if the need is missing. Give credit for each point whenever the answer shows the idea, in any wording; any plausible reader earns the points. Cap at 60 if all four reports are given the same readers. Model answer, for the feedback, not a grading checklist: "Claude Opus 4.7 System Card: written by Anthropic about its own model, from its own testing plus outside evaluators it gave access; read next by researchers, journalists and policy staff, who need the capability and risk findings and whether the release decision holds up. AISI Frontier AI Trends Report: the UK government's AI Security Institute, summarizing its own tests of models the labs let it access; read by UK ministers and officials, who need to know where capabilities are heading to set policy, and by the labs and partner institutes. IAEA GOV/2026/8: the IAEA's inspectors, reporting what they could and could not verify in Iran; read by the IAEA Board of Governors and member states, who need to know whether Iran's nuclear material and activities are accounted for. BIS order against Seagate: the US Commerce Department, documenting the penalty it imposed after its own investigation; read by Seagate, which needs its exact obligations, and by compliance officers at other hardware firms, who need to know where the legal line is."
force-feedback:: first
feedback-instructions:: Name any report whose producer was given without its interest, and any report whose named reader would be served equally well by the other three. Then tell the learner to pick their report and start clipping. Two or three sentences, no praise.
optional:: true
{>>{"author":"Elias's AI","timestamp":1788016974835}@@Legacy #### Question converted to Question: Open with a fresh id, with XLab's notebook-callout wording restored; the callout gates nothing on XLab, hence optional. The invalid feedback:: false line is dropped.<<}

#### Text
content::
\## The Distiller

The exercise takes the five steps in the order that makes them workable: you clip and distill first, then trace the actors, then thread. The two identification steps above are steps three and four in the exercise.

**Clipping.** A report is mostly true and mostly forgettable. **Clip only the handful of facts that would change what a reader does** and reject the rest. The editorial test: “Would any of my audiences act differently knowing this?” Each report’s pool mixes core facts with deliberate decoys, and your notebook has a cap: 12 clippings for the system card, 11 for AISI, 10 for GOV/2026/8, 10 for Seagate. Fewer is fine.

**Distilling.** Each clipping compresses into the post, in the order you filed it. **What you didn’t clip simply isn’t here.** Facts you skipped leave no placeholder. That silence is the point.

**Upstream and downstream.** Every claim in the document rests on somebody’s access, and upstream sets what the report can honestly say. The readers you confirm downstream become the desks on the threading board.

**Threading.** Different readers need different facts, and already know different things. Thread each distilled point to the readers who need it, deliver, and every unanswered question turns red. A fact you never clipped can reach no one; that gap is the lesson.

Next, choose your report and read it before you clip. The exercise and the keys come after, on their own page.

#### Text
content::
The reports: [Anthropic system cards](https://www.anthropic.com/system-cards) (the Opus 4.7 card is a fictional teaching document modeled on them); [AISI Frontier AI Trends Report](https://www.aisi.gov.uk/frontier-ai-trends-report); [IAEA GOV/2026/8](https://www.iaea.org/sites/default/files/gov2026-8.pdf); [BIS order, In re Seagate](https://www.bis.gov/media/documents/export-violation/e2836.pdf).{>>{"author":"Elias's AI","timestamp":1788016974835}@@Native reproduction of XLab's context-distiller widget (src/lib/verification/data/context-distiller.ts; phase copy from widgets/context-distiller.tsx). The widget's clip-and-thread mechanics (tapping passages in a section-by-section reading view, a notebook with a cap, a threading board that turns unanswered questions red) become four Open questions graded against the same keys; the full report texts are not reproduced (XLab holds the fictional r1 in full; r2 to r4 are read from their source URLs).<<}



#### Text
content::
<callout title="Works cited" tone="neutral" collapse="closed">
XLab. "1.3.1 Context Distiller." *Verification*, XLab, University of Chicago, 2026. [aisafetytracks.com](https://aisafetytracks.com/tracks/verification/policy-scoping/context-distiller)
*The source lesson this page adapts, including the Distiller's four reports and their keys.*

The four reports (Anthropic model cards, the AISI Frontier AI Trends Report, IAEA GOV/2026/8, the BIS Seagate order) are linked inline above.
</callout>
