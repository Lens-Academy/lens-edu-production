---
id: 8189763f-576e-4f04-a614-4a00c628e386
duration_minutes: 15
title: Question segments
tldr: Use question segments for open responses, ratings, choices, fill-in-the-blank responses, and rankings with the same syntax in surveys, normal lenses, and learning-outcome tests.
summary_for_tutor: 'Reference page for course creators. It documents shared fields, exact syntax, options, defaults, LLM assessment flow, and grading behavior for Question: Open, Question: Rating, Question: Choice, Question: FillBlank, and Question: Ranking Response to question segments.'
---

%% A Response to question segment is an interactive field that collects one learner response. Same syntax works in surveys, normal lenses, and Learning Outcome tests. Context determines grading.

Always write the type: a bare `#### Question` is legacy syntax and must not be written in new or edited content.

Every question segment needs an `id::` and a `content::` field. The editor creates a globally unique UUID for you. If you write a file by hand, get one from https://www.uuidgenerator.net/version4 (plain-text API: https://www.uuidgenerator.net/api/version4). Responses are stored under this id, so never change it after learners have responded. There is no separate `key::` field.

A question segment is required by default: a learner cannot complete the lens without answering it. This default prevents questions from being skipped by accident. Add `optional:: true` only when skipping is intentional — for example a sensitive survey question, or an optional reflection. `optional::` defaults to `false`.

Graded `Question: Open` and `Question: FillBlank` use same assessor flow. Platform supplies base assessment prompt, then authored `assessment-instructions::` when present, question context, expected answers, and learner response. Assessor returns structured `score` from 0 to 100 and private `reason`. Learner sees percentage, not private reason.

`feedback-instructions::` is optional. If present, learner sees a "Get feedback" button once the answer is graded; on request, tutor receives question context, learner response, score, private assessment reason, and authored feedback instructions, then responds as ordinary tutor chat. Add `force-feedback:: true` to send it automatically on every submit instead of waiting for the button, or `force-feedback:: first` to send it automatically on the learner's first answer only (later answers get the button). `force-feedback:: below 80` sends it automatically only when the answer scores under 80% (any number from 1 to 100), and also when no score arrives. If `feedback-instructions::` is omitted, no tutor feedback.

# Question: Open
`Question: Open` collects typed or dictated text. Smallest version follows. %%

#### Question: Open
id:: 3e1a5838-95df-4d05-a88a-1b4ca868905f
content:: What is your strongest objection?

%% `Question: Open` options:
- `optional:: true`: allow skipping. Defaults to `false`, which means the Lens can't be completed without first doing the exercise..
- `max-words:: 150`: limit length in words. The learner sees "37 / 150 words" under the box; over the limit it turns red and Submit waits until they shorten it. The text is never cut off. Defaults to no limit. Surveys use `max-chars:: 500` (characters) instead; in lenses and tests `max-chars::` gives a warning with the word equivalent.
- `example-answer:: ...`: an example of a good answer. After the learner answers, a "Show example answer" link opens it. In a learning-outcome test it appears only once the whole test is done. Not in surveys.
- `placeholder:: ...`: empty-input hint. Defaults to none.{>>{"author":"Luc","timestamp":1787775945283}@@I don't understand this one.<<}{>>{"author":"Luc","timestamp":1787775956874}@@aah I think I understand, okay.<<}
- `description:: ...`: surveys only, on every question type. A help line shown under the question in smaller, lighter text, for guidance like "100–200 words" that would otherwise make the question long. In lenses and learning-outcome tests it is ignored, with a warning.
- No timer: course content has no time limits, and `max-time::` is a validation error.{>>{"author":"Luc","timestamp":1787777490889}@@Has this actually been implemented by now? I now in the past it wasn't.<<}
- `enforce-voice:: true`: require speech instead of typing. Defaults to `false`.{>>{"author":"Luc","timestamp":1787777517388}@@has this actually been implemented by now?<<}
- `assessment-instructions:: ...`: extra instructions appended to base assessor prompt. Omit for ungraded `Question: Open`.
- `feedback-instructions:: ...`: learner-facing AI feedback. Omit for none.

Assessment controls score; feedback controls what learner sees. Surveys never grade but may still give feedback.

Next example adds limits, grading, and feedback. %%

#### Question: Open
id:: b8854587-3e8f-471d-b37c-fb63684ecf19
content:: In two sentences, what is your strongest objection to the claim "If anyome builds this everyone dies" as made in the book?
max-words:: 80
placeholder:: Name claim, then explain objection.
enforce-voice:: true
assessment-instructions:: Check whether learner names claim and gives relevant objection.
feedback-instructions:: State strongest part of response, then suggest one improvement.

%% `force-feedback:: first`: feedback comes automatically on your first answer; after that, ask for it with "Get feedback". (`true` sends it on every answer; omitted means always on request.) %%

#### Question: Open
id:: 25aa9bd1-8963-49f4-9af3-aa1f417127d8
content:: What is one thing you expect AI to change in your field within five years? Submit an answer: tutor feedback arrives automatically. Then click "Answer again" and submit once more: this time you get a "Get feedback" button instead.
placeholder:: Name the change and why you expect it.
force-feedback:: first
feedback-instructions:: Name the most concrete part of the learner's prediction, then ask what evidence would change their mind. Keep it to three sentences.

%% `force-feedback:: below 80`: feedback comes automatically when your answer scores under 80%. At 80% or more you get a "Get feedback" button instead. Any number from 1 to 100 works. Use it on graded questions only: an ungraded question has no score, so the feedback comes on every answer. %%

#### Question: Choice
id:: 84910db9-d09f-4509-8754-df7a01807401
content:: What is the capital of France? First pick a wrong city: you score under 80%, so tutor feedback arrives automatically. Then click "Answer again" and pick the right city: this time you get a "Get feedback" button instead.
options::
- Lyon
- [x] Paris
- Marseille
feedback-instructions:: Say whether the answer is right. If it is wrong, give the right city and one sentence about it. Keep it to two sentences.
force-feedback:: below 80

%%
# Question: Rating
`Question: Rating` collects numbered self-report. Smallest version uses default 1-to-5 scale. %%

#### Question: Rating
id:: 4280d5f2-2cd5-48f9-b20f-fc132253d443
content:: How confident are you in your answer?

%% `Question: Rating` options:
- `optional:: true`: allow skipping. Defaults to `false`.
- `scale:: 7`: highest number, from 2 to 10. Defaults to `5`.
- `low-label:: Not confident`: low-end label. Defaults to none.
- `high-label:: Very confident`: high-end label. Defaults to none.
- `feedback-instructions:: ...`: AI response to rating. Defaults to none.

`Question: Rating` responses never affect correctness score. Next example changes scale and labels, and adds AI feedback. %%

#### Question: Rating
id:: 651213b4-1952-4ed4-98a8-8f772cf732d6
content:: How confident are you in your answer?
scale:: 7
low-label:: Not confident
high-label:: Very confident
feedback-instructions:: Briefly suggest how learner could calibrate this confidence against evidence.

%% `
# Question: Choice
Question: Choice` requires `options::`; default allows one choice. Without `[x]`, it is ungraded. %%
#### Question: Choice
id:: a59ce650-c5cf-4b2b-bc13-e0686f5d2bfb
content:: Which topic should we cover next?
options::
- Forecasting
- Governance

%% Mark correct option with `[x]` to grade `Question: Choice`. Plain options stay ungraded. Survey choices never use `[x]`.

`Question: Choice` options:
- `optional:: true`: allow skipping. Defaults to `false`.
- `multi:: true`: allow multiple selections. Defaults to `false`.
- `shuffle:: true`: randomize order. Defaults to `false`.
- `feedback-instructions:: ...`: AI response to choice. Defaults to none.
- `explanation:: ...`: why the right option is right. Shown in an "Explanation" box under the options once the learner has answered; in a learning-outcome test, only once the whole test is done. Not in surveys.

Next example grades one correct option. %%

#### Question: Choice
id:: 4e93c96d-a0a8-4fa5-9c29-ea360fd283fe
content:: Which process updates model weights during training?
options::
- Data collection
- [x] Gradient descent
- Deployment monitoring
shuffle:: true
feedback-instructions:: Explain misconception behind learner choice without adding unrelated detail.

%% Multiple choice uses same segment with `multi:: true`. %%

#### Question: Choice
id:: cb39e8f1-4477-4b66-b016-37c99c5ff753
content:: Which topics interest you?
options::
- Forecasting
- Governance
- Technical safety
multi:: true
{>>{"author":"Luc's AI","timestamp":1787905563521}@@The stray "CORRECT" here looks like a leftover from the syntax discussion — this is the ungraded survey-style example, so no marker belongs on any option. The platform keeps `- [x]` as the one correct-option syntax.<<}

%% Multiple choice has same options and defaults as single choice. For grading, learner choices must exactly match all `[x]` options.

# Question: FillBlank
`Question: FillBlank` puts inputs inside sentence. Text inside braces is accepted answer. Smallest graded version follows. %%

#### Question: FillBlank
id:: ec12502a-e39c-4589-87f5-9f14855648c9
content:: France's capital is {{Paris}}.

%% `Question: FillBlank` syntax:
- `{{gradient descent|gradient-based optimization}}`: graded text with alternatives.
- `{{Paris}} ... {{Berlin}}`: several blanks in one sentence.
- `{{blank}}`: ungraded text.
- `{{number}}`: ungraded number.

`Question: FillBlank` grading always uses assessor LLM, never programmatic string comparison. Base prompt is forgiving about capitalization, surrounding whitespace, minor misspellings, inflection, and equivalent wording while preserving intended meaning. There are no matching strictness options.

Text inside braces gives expected answer to assessor. Several alternatives separated by `|` are hints, not exhaustive whitelist. Next example has alternatives and several graded text blanks. %%

#### Question: FillBlank
id:: 115ecd2e-385a-4c90-8964-afc169cb822a
content:: France's capital is {{Paris}}, while model weights are commonly updated using {{gradient descent|gradient-based optimization}}.
assessment-instructions:: Give 50 points for each blank whose meaning is correct. Accept minor misspellings and equivalent phrasing.
feedback-instructions:: Explain any incorrect blank without discussing unrelated material. {>>{"author":"Luc","timestamp":1787778394644}@@Isn't this high-level feedback instruction already part of the system-level feedback prompt? If so, reiterating it here throws the course developer off track.<<}

%% `{{number}}` creates ungraded numeric input. Next example also shows `optional:: true`. %%

#### Question: FillBlank
id:: 8a3ae4f5-4d86-42dc-b126-b293f88a7b61
content:: How many years until transformative AI? {{number}} {>>{"author":"Luc","timestamp":1787778469762}@@Wouldn't this question be better as a different question type? This seems not like a FillBlank type question? But rather something like Question: Number or so?<<}
optional:: true

%% Numeric grading uses one reference number: `{{number 42}}` or `{{number 149,600,000}}`. There is no range syntax. Commas may separate thousands; decimals and negative values work.

A number blank may declare bounds the input enforces: `{{number min 0}}`, `{{number min 0 max 100}}`, or with a reference `{{number min 0 149,600,000}}` (`minimum`/`maximum` also work). Use `min 0` whenever only a natural number makes sense, so a learner cannot enter -6 for a distance. Bounds restrict what can be typed; they do not affect grading.

Assessor infers expected precision from question. Base numeric rubric:
- 100: correct within precision reasonably implied by question.
- 80 to 99: very close; difference does not change practical interpretation.
- 50 to 79: right scale or direction but materially off.
- 20 to 49: weak estimate showing some magnitude awareness.
- 1 to 19: barely related numerically.
- 0: wrong sign, incompatible unit, nonsensical value, or no meaningful proximity.

Next example uses default rubric. %%

#### Question: FillBlank
id:: 1211df1d-70e8-4b93-a3b6-1ce44460ed1f
content:: Earth is approximately {{number min 0 149,600,000}} km from Sun.

%% Numeric blanks store numbers, not text. Validator rejects malformed numeric syntax and invalid thousands separators. Assessor LLM assigns percentage using reference number, wording, unit, context, and implied precision. This percentage is judgment, not objective error formula.

Use `assessment-instructions::` when domain needs explicit tolerance. Next example treats answer as Fermi estimate. %%

#### Question: FillBlank
id:: 5b5387b7-f8bf-4dd7-a4ae-a0c6468d7e22
content:: Estimate number of seconds in one year: {{number 31,536,000}}{>>{"author":"Luc","timestamp":1787778518500}@@same here, probably this isn't a FillBlank type question?<<}
assessment-instructions:: This is a Fermi estimate. Give 100 within factor 2, substantial credit within one order of magnitude, and 0 only for answer with no meaningful magnitude awareness.
feedback-instructions:: Explain most important estimation error and suggest one useful decomposition.

%% One `Question: FillBlank` may mix text and numeric blanks, and graded and ungraded blanks, for example: `I estimate {{number}} years because {{blank}}.`

`Question: FillBlank` options:
- `optional:: true`: allow skipping whole segment. Defaults to `false`, so every blank is required.
- `assessment-instructions:: ...`: extra natural-language rules appended to base assessor prompt. Use this for custom scoring such as "100 if first two blanks and either remaining blank are correct" or "60 if two of three are correct." Omit to use base assessment only.
- `feedback-instructions:: ...`: instructions for learner-facing tutor response after assessment. Omit for no tutor feedback.

Base assessor returns one percentage for whole segment plus private reason. Percentage appears beside response. Expected-answer blanks are graded automatically. `{{blank}}` and `{{number}}` remain ungraded unless `assessment-instructions::` defines how to judge them. %%

%% 
# Question: Ranking
`Question: Ranking` lets learner arrange items. Plain `Question: Ranking` is ungraded, useful for preferences and reflection. Initial item order is randomized. 
%%

#### Question: Ranking
id:: dc6d348c-8c5c-416a-82d7-b7166d677258
content:: Rank these topics from most to least interesting to you.
items::
- Forecasting
- Governance
- Technical safety

%% Add `assessment-instructions::` to grade `Question: Ranking`. Items are authored in intended order, but shown shuffled. Assessor receives intended order, learner order, base ranking prompt, and custom instructions. It returns percentage plus private reason.

Use graded `Question: Ranking` for chronology, causal chains, procedures, and prioritization with explicit criterion. State allowed ties or alternate valid orders in assessment instructions. Keep lists around 3 to 7 items. (more or less possible, but not recommended) Next example grades procedure while allowing partial credit. %%

#### Question: Ranking
id:: 8ea396ee-7e7f-46b8-85ce-179ffe33bdf3
content:: Put these experimental steps in safe order.
items::
- Sterilize equipment
- Prepare sample
- Run procedure
- Dispose of hazardous material
assessment-instructions:: Treat authored order as ideal. Give partial credit for correct relative relationships. Sterilization must precede preparation and procedure; disposal must come last.
feedback-instructions:: Explain most important misplaced relationship and why it matters for safety.

%% Grading by context:
- Surveys never grade.
- Normal lenses may contain graded practice or ungraded reflection.
- Learning Outcome tests require gradable `Question: Open` and `Question: Choice`. `Question: FillBlank` may mix graded and ungraded blanks. `Question: Ranking` is graded when it has `assessment-instructions::`.
- `Question: Open` grading needs `assessment-instructions::`; `Question: FillBlank` with expected answers uses base assessor automatically; `Question: Choice` grading needs `[x]`.
- `Question: Rating` and wholly ungraded `Question: FillBlank` never affect score. %%

%% Where a question can sit:
- Between `<callout title="Title">` and `</callout>`, each on a line of its own, boxed with the segments around it (see [[../Lenses/Nested callouts demo]]).
- Inside an article body, as a `<question type="open">` block whose body is the same `id::`, `content::` and option fields as the segment, closed with `</question>`. It appears in every lens that embeds that part of the article and on the article's own page, and it is answered and graded like any question. A `<callout>` around it is drawn as a box (see [[../Lenses/Article annotation and text collapse demo]]). %%

%%
# Quoting an earlier answer
Later text can show the learner's own answer to a question, from this lens or from any other. Name the question by its `id::`:
- `<answer id="<question id>" />` on a line of its own shows the learner's latest submitted answer as a quote.
- `<answer id="<question id>" />` inside a sentence puts the answer there, on a tinted background.
- A click on either opens the whole question with the answer, and "Go to question", which leads to the question in this course.
- Text between `<answer id="…">` and `</answer>` replaces the default "You haven't answered this yet."

Quotes work in text, question prompts, `feedback-instructions::` and chat `instructions::`. The AI tutor reads the learner's answer in place of the quote. A widget can read answers with `Lens.getAnswers([ids])`. The validator reports an id that is not a question, a survey question (survey answers cannot be quoted), and a quote of a question the course only reaches later.

Answer the first `Question: Open` and the number question above, then look at the text below. %%

#### Text
content::
\## Quoting an earlier answer

Earlier on this page you named your strongest objection:

<answer id="3e1a5838-95df-4d05-a88a-1b4ca868905f" />

You also guessed <answer id="8a3ae4f5-4d86-42dc-b126-b293f88a7b61">no number yet</answer> years until transformative AI. Has either changed since you wrote it?

%% A widget can read the same answers with `Lens.getAnswers([ids])`, which resolves each id to `{answer, questionTitle, questionText, lensTitle, canGoToQuestion}` (`answer` is null when there is none), and take the learner to a question with `Lens.goToQuestion(id)`. This one shows both questions with your answers, turns the number into a year and a count of days, and has a "Go to question" button (source: [[../widgets/answers-reader-demo]]). %%

#### Widget
source:: [[../widgets/answers-reader-demo]]
