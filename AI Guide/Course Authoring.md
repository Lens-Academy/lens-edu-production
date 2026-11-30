---
tags:
  - validator-ignore
---
## What a course is

A **course** is a collection of `.md` files that link to each other.
It is defined by a course file (see [[Lens Edu/AI Guide/Writing Course Files]]). A course file defines a set of units. Each unit consists of one or more modules, which students go through in self-study, and a group meeting at the end. During a meeting, students go through a Google Doc, which defines what they discuss (see [[../AI Guide/Writing Meeting Docs]]). After every unit, students are asked to fill out a survey (see [[../AI Guide/Writing Surveys]]).

A module (see [[../AI Guide/Writing Modules]]) contains links to a set of learning outcomes that define what we want to teach in this module, and an ordered list of lenses, which constitute the actual content.
Each learning outcome (see [[../AI Guide/Writing (Learning) Outcomes]]) defines one testable skill and a set of tests the platform uses to measure it (the test renders at the end of the module or submodule that declares the outcome).
Each lens is rendered as a separate page. They contain the actual learning content (readings, AI-tutor chats, questions, roleplays). (see [[../AI Guide/Writing Lenses]]) Before adding or editing any question, read [[../AI Guide/Writing Rubrics]]: whether to grade it, how to write the rubric and the feedback brief, and the checks to run.
Lenses can embed external **articles** and **video transcripts**, which live in the `articles/` and `video_transcripts/` folders alongside. (see [[../AI Guide/Adding Sources]])
A lens can also mark words from the course **glossary** (`glossary/` folder): the learner sees a dotted line and can point at the word to read its definition. (see [[../AI Guide/Writing Glossary Entries]])

Read through a file type's guide before creating/editing any file of that type.

Changes sync to https://staging.lensacademy.org within seconds; Only core team members can push to production (https://lensacademy.org).

Staging and production are two different repositories, `lens-edu-staging` and `lens-edu-production`, not two branches of one. Editing here changes staging only. Nothing you fix is live for learners until that file is promoted, which is a pull request on `lens-edu-production`. Production files can therefore sit weeks behind a fix that already exists here, so when you are chasing something a learner reported, check what production actually has before concluding the file is fine.

[[../courses/user-facing/Demo Course]] contains examples of all of our features. Look through it if you are unsure and direct new course creators to it to get familiar with our platform.

## The document model

Every content file is markdown with two kinds of structure: YAML frontmatter on top (file-level metadata, `key: value`) and a body of nested headings. A heading's section can carry its own metadata as `key:: value` lines under it; a value runs until the next `key::` or heading. Headings inside multi-line values must be escaped (e.g. `\## Heading`); inside a fenced code block nothing counts as structure. Segments can be grouped: `<callout title="Title">` … `</callout>`, each on a line of its own, draws a box around the segments between them, nested to any depth (see [[../Lenses/Nested callouts demo]]). Boxes and the other Lens elements are written as tags with a named end: `<callout>`, `<hide>`, `<note>`, `<footnote>`, `<card>[[…]]</card>`, `<clip>[[…]]</clip>` (a video), `<answer id="…">fallback</answer>`, `<question type="…">` in articles; settings go in the opening tag in double quotes, and tags nest by putting the inner ones between the outer ones (all forms: [[../Lenses/Authored content features demo]]). They replace the older colon forms (`:::callout`, `::card`, `#### Callout`), which you should not write. Unknown frontmatter fields are tolerated, but the platform only acts on documented fields.

## Rules that apply everywhere

- Never use em dashes anywhere!
- **Learner-facing only.** Write every sentence for the student. Notes meant for authors or editors (how it was built, open decisions) go in %% comments %%, never in learner text (e.g. "Level 1 carries the unit's name").
- **No semicolons** in course text (lens text, tldr, summary_for_tutor, course descriptions, unit goals). Use full stops or commas. Search the text for `;` before you finish.
- **No quality disclaimers about our own courses.** When you point learners to another Lens course, say what it covers and how to take it, with a link. Never call it "less polished" or similar.
- **No mannered prose.** This is Anthropic's definition ([source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1)): "Mannered prose substitutes metaphor and flourish for direct statement. Instead of 'a parameter worth varying,' the mannered writer produces 'a dial worth turning.' Instead of 'this point still matters,' they write 'this point earns its keep.' The phrases exist to display the writer, not to convey the idea, and readers can tell. That is why mannered prose irritates: it makes the reader work harder so the writer can perform. It is also imprecise. Metaphors drag in connotations the writer did not choose and cannot control. The fix is to say what you mean. When a literal phrase is available, use it." Before you finish a text, reread it and remove all mannered prose. Examples from our own tldrs: "quietly steers which solutions you chase", "rolls into whichever valley is easiest to reach", "hands you the map". (Why: [AI tells - Graphite Opus 5.5](https://editor.lensacademy.org/328fc057/Lens/Research/AI-tells---Graphite-Opus-5.5.md).)
- To get responses from course participants, use `#### Question: Open`, `#### Question: Rating`, `#### Question: Choice`, `#### Question: FillBlank`, or `#### Question: Ranking`. Old syntax used bare `#### Question` (legacy, being phased out; to convert one, keep its `id::` and decide whether it needs feedback, grading or both, as described in Writing Lenses) and `#### Rating` / `#### Choice`, but is being deprecated. The live reference is [[../Lenses/Response to question segments]].
- **IDs are UUIDs** (lowercase v4, generate with `uuidgen | tr A-Z a-z`). Every lens, learning outcome, module, test, response segment, and inline lens needs its own. Quote them in frontmatter (`id: 'a1b2...'`) so YAML never mangles them; never reuse or invent non-UUID ids.
- **Never change the id of already-published content.** Learner progress is keyed on these ids
- **Drafts**: add `wip` to `tags` while a file is unfinished. Remove it when done. A production file referencing a wip file is a production error.
- **Comments**: `%% ... %%` (Obsidian) and `{>>{"author":"Elias's AI","timestamp":1785489958756}@@...<<}` (CriticMarkup) are stripped before parsing, safe for author notes anywhere.
- **`add_to_ai_context`** injects source material (e.g. chapter text from a private folder) into the AI tutor's context; use it whenever the tutor must discuss a text the student read elsewhere. Allowed on a lens (scopes to that lens), module frontmatter (whole module), or a `# Submodule:` marker.
- **Run the validator early, not as a final gate.** `validate_content` with `accept_drafts: true` finds schema errors no amount of reading finds.

## Checking that the course is correct

It is easy to write a course that sounds right. Being careful while writing does not prevent errors. These checks do. Run them on every course before promoting it.

**Every claim outside articles is sourced, marked as our own view, or deleted.**
Source means: a link the student can see (inline or footnote), or for maths, a calculation you ran. Own view means the sentence says so ("We think…"). Hedging ("probably") is neither. (rather cut than hedge)
Claims hide in sentences that read like structure ("there are two ways to get this wrong", "these are mirror images") or like teaching lore ("students often misread this"). Treat those as claims too; the second kind is usually better rewritten as an instruction to the tutor: "if the student does X, do Y".

**How to write sourced claims:**
- **Facts are plain claims with a footnote.** "Redwood advises AI companies, including Google DeepMind and Anthropic.[^cite-…]", not "Redwood says it advises…" or "in its authors' words". Don't wrap most facts in quotation marks. A short quote is fine where the exact wording matters.
- **Judgements name who holds them,** or they read as our own view: "According to Rob Wiblin, host of the 80,000 Hours podcast, Redwood is …".
- **An organisation's claims about its own practice, and its promises and plans, are marked as its claims,** because only it can vouch for them: "Google DeepMind says it treats its own AI agents as possible insider threats." Facts others can check (it published X, a paper found Y) stay plain claims. If the organisation is the only source for a strong claim, look for an outside source first.
- **No marketing qualifiers.** Don't copy fuzzy wording such as "well over 99%", "well within 24 hours", "highly robust" or "very reliably". State the plain fact or the number: "over 99%", "within 24 hours", "safety fell from 99% to 59%".

**Cite with footnotes.**
When you cite a source in lens text, put a `[^cite-<id>]` marker right after the claim, after the punctuation, and write the definition at the end of the same segment: authors (year), *title*, then a link named after the site. The learner sees a small [1] and the full reference when hovering or tapping it. Use `[^note-<id>]` for an aside. Ids are lowercase kebab-case, and the same source keeps the same id. Full rules: [[Adding Sources#Citations and explanatory notes]].

```markdown
Redwood researchers mostly call these high-stakes and low-stakes,[^cite-hebbar-2025] and this course does too.

[^cite-hebbar-2025]: Vivek Hebbar (2025), *How can we solve diffuse threats like research sabotage with AI control?* [Redwood Research blog](https://blog.redwoodresearch.org/p/how-can-we-solve-diffuse-threats)
```

**Check every number in a separate pass.**
Reading prose for claims skips numerals. Grep every figure in the course and compare it against the original paper, not a summary. Check two things: that the digits are right, and that the number describes the quantity the text says it does. Example: a paper reported a 14% probability that progress arrives as a discontinuity; the course wrote it as a 14% share of total progress, and a test question graded students against the wrong meaning.

**Have the course reviewed by agents who did not write it.**
An author cannot see their own errors. Use several reviewers, and give each one a specific error to look for:
- Try to grade a sample answer using only the rubric. Where is the rubric ambiguous?
- Answer the test without having read the material. Can a fluent writer pass?
- Read the mathematics. Does the argument depend on it, or is it decoration?
- Read as an impatient expert. Where would you stop reading?

A review that only says "looks good" was not done.

**If several agents built the course, do two more checks.**
- Ask each author agent, while it is still running, where each of its claims came from. It must answer one of: here is the source; this is our own opinion; this is wrong. Tell it not to produce a citation it does not actually remember.
- Check that promises made in one file are kept in the next. A pre-test whose baseline is never used later, or a prediction the student writes down that is never revisited, are the typical failures.

### Self-Determination Theory

Self-determination theory distinguishes **autonomous motivation**, acting for reasons connected to one's own goals and values, from motivation produced mainly by pressure, guilt, fear, or external control. 

It identifies three psychological needs:

- **Autonomy:** feeling able to choose and align one's behavior with one's values.
- **Competence:** feeling capable of achieving one's goals.
- **Relatedness:** feeling accepted, connected, and that one belongs.

For Lens, these are useful internal design variables and possible aggregate evaluation measures. They should not become visible learner prerequisites or pass/fail criteria.

Support learner agency by:

- Explaining the real problem, the course's purpose, and how an activity is meant to help.
- Connecting rationales to the learner's own goals and values rather than assuming agreement.
- Offering meaningful choices and multiple legitimate contribution paths.
- Building competence through achievable practice and constructive feedback.
- Fostering belonging without using conformity as evidence of success.
- Avoiding guilt, fear, status pressure, or inadequacy as ways to obtain compliance.
- Treating a learner's different conclusion as compatible with successful learning when they can reason about it well.

Dispositions can be implicit in the learner-facing graph while explicit in the internal theory of change. Lens may intentionally design for agency and sustainable motivation without displaying "motivation achieved" or grading value alignment.

- [Michael Noetel, "We all teach: here's how to do it better"](https://forum.effectivealtruism.org/posts/ZPNNnEu2HGNSNmifo/we-all-teach-here-s-how-to-do-it-better)