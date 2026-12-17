---
id: 039a4d90-4b69-45cf-9616-4307d3659f8d
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what a theory of change is: the chain of steps that is supposed to lead from an action to the outcome it aims at, with the assumption behind each step spelled out. Be able to read one critically and find the links that are missing, or that rest on an assumption nobody has checked. Know the usual way to build one, which is to work backward from the goal, and when it's better to work forward from what you can do now.

Many AI safety projects sound useful, but nobody has said how they would reduce risk. That's why people in the field often ask "What's your theory of change?" If you can lay out the chain, you can see which plans, your own included, depend on a step that may never happen.

**What you'll be able to do:**
- Given someone saying that a project needs, or lacks, a "theory of change" or "theory of impact", say in a sentence what they're asking for.
- Given a statement from a plan, say which of the **parts of a theory of change** it is.
- Given a short description of a project, write its theory of change as a chain of a few steps from what the project does to its final outcome, stating the assumption behind each link.
- Given a theory of change, say which of the **common weaknesses** it shows, if any, and at which link.
- Given a goal or situation, say which of the **ways to build one** fits it better, and name one limitation of each.

**Parts of a theory of change:**
- the action or intervention
- outputs
- intermediate outcomes
- the final outcome or goal
- the assumption behind each link

**Common weaknesses:**
- a missing link, jumping from what the project produces straight to the goal
- an assumption left unstated
- a link that relies on other people acting, with no reason to expect they will
- stopping at outputs, such as papers or events, rather than the outcome that matters
- an outcome too vague to tell whether it happened
- no account of how the action could backfire

**Ways to build one:**
- backchaining: working backward from the goal to what must happen first
- forward-chaining: working forward from what you can do now, building general advantage

%% Not covered here: concrete stories of how AI harm happens ([[Threat models]]); end-to-end plans for getting safely through the transition ([[Endgame strategies]]); planning your own career (Module 6). %%

%% Why this node, and why these parts: "What's your theory of change (or theory of impact)?" is one of the most common questions in AI safety strategy, because it's easy to work on something that sounds relevant but has no believable path to reducing risk. The Level 1 lens covers what a theory of change is, so the parts list is short and recognition-level; the weight is on reading one critically, since spotting weak links is what people most need when judging projects, and the weaknesses list holds the mistakes everyone would agree are mistakes. Backchaining is included as the standard method in the field; forward-chaining because the end state for AI is unclear and far away, which is a real limit on pure backchaining. Left out: formal tools such as logframes and outcome maps, impact evaluation methods, specific organisations' theories of change, and applying this to your own career (Module 6). %%

## Self-check
If someone asked for the theory of change behind a project, how well could you lay one out and find its weak points?
- Easily. I could do it for a real project, and show someone else where their chain is weak and how to rebuild it. → mastered
- I could sketch the chain, but I'm less sure how to tell where one breaks. → check
- I've heard the phrase, but I couldn't lay one out. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Threat models]]
- [[Finding cruxes]]

## Lenses
A theory of change is the chain from what you do to the outcome you want. To build one, you have to work out the steps; to judge one, you have to test each link. Start with Aaron Swartz's short talk on working backward from a goal. Each time he asks "Concretely, how does one achieve that?" he adds a step. He calls the opposite way of planning, forward from what you can do, a "theory of action", and treats it as a mistake.

- [[../Lenses/swartz-theory-of-change-aaron-swartzs-raw-thought|Theory of Change and Backchaining (Aaron Swartz)]]

The next lens, from Charity Entrepreneurship, is about building a chain and checking it. Its examples come from charities, not AI safety. Read up to "Theory of change for foundations". As you read "Common mistakes to watch out for", consider which of them a project such as a research paper or an awareness campaign could make.

- [[../Lenses/alexander-nailing-the-basics-theories-of-change second half|How to build a theory of change (Charity Entrepreneurship)]]

Working backward needs a clear goal, and the goal for AI is distant and unclear. In this short post, Davis Kingsley uses chess to argue for a different approach. He argues that backchaining stops working when the goal is too far off to plan back from, and suggests building general advantage first.

- [[../Lenses/kingsley-backchaining-in-strategy|Backchaining in Strategy (LessWrong)]]

Those give you the two ways of building a chain and the usual places it breaks. The cards below apply them to AI safety work.

- Going further: [[../Lenses/Theories of Change Need a Theory of Victory|Theories of Change Need a Theory of Victory]]: Jason Hausenloy argues that a chain ending in a "generically good" outcome isn't enough, and shows how to extend it to a win condition and stress-test it. Includes two writing exercises.
- Going further: [[../Lenses/bailey-have-an-unreasonably-specific-story-about-the-future|Have an Unreasonably Specific Story About The Future (LessWrong)]]: Jay Bailey works backward from avoiding unsafe superintelligence to two critical paths, then writes step-by-step stories for work in AI control, biorisk evaluations and advocacy.
- Going further: [[../Lenses/nanda-a-longlist-of-theories-of-impact-for-interpretability|A Longlist of Theories of Impact for Interpretability]]: Neel Nanda lists twenty ways that interpretability research might reduce risk, one line each, from auditing models to enabling regulation. Pick two and write out the steps each one skips. Some items assume technical background.

## Tests
#### Question: Open
id:: 8116e347-bfe4-4cb1-9825-ec9aa0b838ae
level:: basic
content:: People in AI safety often ask of a project, "What's your theory of change?" What are they asking for?
example-answer:: They're asking for the chain of steps by which the project's work is supposed to lead to the outcome it aims at, such as lower risk from AI: what the project does, what that produces, what changes as a result, and how that reaches the goal. A good answer also says what has to be true for each step to lead to the next, so that the weak points can be checked.
assessment-instructions:: Target mental model: A theory of change is the chain of steps by which an action is supposed to lead to the outcome it aims at, from what the project does, through what it produces and the changes that follow, to the final goal. Each link rests on an assumption about why one step leads to the next, and a theory of change spells these assumptions out so they can be checked.

#### Question: Open
id:: 419789cd-8273-426b-9c1a-75b14126f85e
content:: An AI safety researcher describes her theory of change in one line: "I publish research on understanding what goes on inside AI models, and that makes AI safer." Write out at least two steps that would have to happen, in order, between publishing and AI becoming safer, and state the assumption behind one of the links. Answer in two to four sentences.
assessment-instructions:: Score out of 100.
- 50: At least two steps, in a sensible order, that plausibly connect publishing to safer AI. Any reasonable route, for example: researchers or safety teams at labs take up the methods; labs apply them to their frontier models; the methods reveal a problem such as deception or a hidden goal before deployment; the lab acts on what it finds (fixes the model, delays or cancels release); auditors or regulators build the methods into required checks. A step that stays at the research itself (the paper is read, cited or praised) can count as at most one of the two.
- 50: The assumption behind one link, stated as something that must be true for one step to lead to the next. Any one of, for example: the methods still work on much larger frontier models; labs have reason to use them despite the cost; finding a problem leads to action rather than being ignored or overridden by commercial pressure; regulators can and will act on the findings; the work doesn't help capabilities more than safety.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Safety teams at labs use the methods on their frontier models, the methods catch a model hiding its real goal before release, and the lab fixes it or holds the release. Assumption: the methods still work on models much larger than the ones she studied."

#### Question: Choice
id:: 067489e0-b212-43f2-a353-e8af8338afe1
content:: A theory of change for a report aimed at frontier AI labs includes this statement: "Lab researchers who read the report are in a position to change how their lab tests its models." Which part of a theory of change is this statement?
options::
- [x] An assumption
- An intermediate outcome
- An output
shuffle:: true

#### Question: Choice
id:: 51c1deed-9d30-4a33-b2cf-2b479bc31a78
content:: A team builds tests for dangerous capabilities in AI models. Its goal is that fewer dangerous models are released. One step in its theory of change is: "Staff at the national AI safety institute use our tests when they check frontier models before release." Which part of a theory of change is this step?
options::
- [x] An intermediate outcome
- An output
- The action or intervention
shuffle:: true

#### Question: Open
id:: 6e24f0d5-22e1-4b48-91b8-60c4b60679ff
content:: An AI governance think tank's goal is stronger safety rules for frontier AI. Its annual report lists 12 policy briefs published, 30 meetings with government officials and 2,000 newsletter subscribers. Give one example of evidence, of a kind this report doesn't include, that would show its work is moving toward its goal. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: An example of a change in the world beyond the think tank's own activities that its work plausibly helped cause. Any one of, for example: an official cites one of its briefs in a bill, hearing, consultation or speech; a regulator or legislator drafts or adopts a provision it recommended; draft rules contain its proposed wording; an official changes position or asks it for further analysis; a new rule passes with evidence that its work contributed. More of the same kinds of activity or reach (more briefs, more or higher-level meetings, more subscribers or downloads, press coverage of the briefs) doesn't count.

If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "Evidence that officials used the work, such as a draft regulation including a testing requirement the think tank proposed."

#### Question: Choice
id:: d594dfd0-c500-4068-aec8-908254005b58
content:: A project's theory of change goes in one step from "we publish a new benchmark for AI deception" to "the risk of AI catastrophe falls". A reviewer rewrites it as five steps, filling in what has to happen in between and the assumption behind each link. The team's plans and work stay the same. How does the rewrite change the chance that the project's work ends up lowering the risk?
options::
- [x] It leaves the chance unchanged, since the added steps were needed all along
- It lowers the chance, since each added step is another way for the plan to fail
- It raises the chance, since a fully spelled-out chain makes for a sounder plan
- It lowers the chance only if some of the added steps are unlikely to happen
shuffle:: true

#### Question: Open
id:: 4f788cba-d223-49ac-8e74-17ad5170952c
content:: A team's theory of change depends on frontier AI labs adopting its new method for testing models before release. A critic says this is a weak link, because it relies on the labs choosing to act. The team replies that the labs have already committed publicly to running this kind of test, and that the method makes the test much cheaper. How far does the reply answer the critic, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Recognises that the reply answers the critic's concern to a large extent, because relying on others to act is a weakness when there is no reason to expect them to, and the reply gives such a reason: the labs have already committed to this kind of test, and a cheaper method makes adopting it in their interest. An answer may add what still needs checking (whether the labs keep voluntary commitments, whether the method suits their models, whether the test results change release decisions) and still get full marks; an answer that says the reply answers the critic only "partly" also gets full marks if it credits the reply's reason. It doesn't count if the answer says that relying on others to act is a weak link whatever the reason, or that the reply doesn't address the concern because commitments can be broken.

If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "Mostly: the problem with relying on others is having no reason to think they'll act, and here the labs already want to run the test and the method saves them money. It's still worth checking that they keep the commitment."

#### Question: Open
id:: 3d6ba4f1-41f5-4c12-9253-06d88165ebca
content:: An organisation's theory of change runs: it builds public demonstrations of what frontier AI models can do in hacking and weapons design → the demonstrations get wide attention → governments put stricter rules on frontier AI. Describe one specific, plausible way the demonstrations could increase AI risk instead. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: A specific way the action could make risk higher than if it hadn't been done. Any one of, for example: governments or militaries take the demonstrations as proof of AI's strategic value and speed up their own AI programmes or race with rivals instead of restricting AI; investors and companies pour more money into frontier capabilities; the demonstrations show malicious actors what is possible or how to do it; demonstrations that turn out exaggerated discredit safety concerns, or the issue becomes politically polarised, making later rules harder to pass. An answer that only says the demonstrations might fail (be ignored, or not lead to rules) doesn't count, since that is failure, not backfire.

If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "Governments might see the demonstrations as showing that AI is a powerful weapon and race to build it first, rather than restricting it."

#### Question: Open
id:: 1b705841-5052-474e-b545-317ff222a963
content:: A programme that trains new AI safety researchers says the outcome it aims at is "a healthier AI safety ecosystem". Rewrite this outcome so that someone could check, a few years later, whether it happened, keeping it close to what the programme is trying to achieve. Answer in a sentence.
assessment-instructions:: Score out of 100.
- 100: An outcome that a programme training researchers could plausibly bring about, stated concretely enough to check: it says what change, in whom, and roughly how much or by when. For example: "Within three years, at least half of our graduates work full-time on AI safety research"; "our graduates fill a stated number of research roles at safety teams or organisations by 2030"; "safety organisations that hire from us report fewer unfilled research roles". It doesn't count if the rewrite is still vague ("a stronger field", "more people care about safety") or only describes what the programme itself does or produces (such as "we train 100 researchers").

If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "Within three years of finishing, at least half of each cohort is working full-time in AI safety research roles."

#### Question: Choice
id:: 986e86bd-2f94-4978-8e6d-bb6ae61e4ec1
content:: A policy team's goal is that, within two years, their country's AI safety institute gains the legal power to test frontier AI models before they are released. Which way of building the team's theory of change fits better?
options::
- [x] Working backward from the end point, since it is concrete and close enough to trace each step to it
- Working forward from what the team can do now, since AI's long-run course is too unclear to plan back from
- Working forward from what the team can do now, since the result depends on lawmakers the team doesn't control
- Either way works equally well, since both arrive at the same steps when the end point is concrete
shuffle:: true

#### Question: Open
id:: 0f2e1407-8f33-4110-bb2b-e902e92e58a6
content:: Two ways to build a theory of change are working backward from a goal to what must happen first, and working forward from what you can do now. For a group whose aim is to reduce risk from advanced AI over the coming decades, name one limitation of each. Answer in a sentence or two for each.
assessment-instructions:: Score out of 100.
- 50: A limitation of working backward, any one of: the goal (getting safely through the arrival of advanced AI) is distant or unclear, so it's hard to know what must happen first; the chain rests on guesses about a future that may turn out differently, so the plan can become wrong; it can lead to committing early to one path and losing the flexibility to switch when the situation changes.
- 50: A limitation of working forward, any one of: what you build (skills, knowledge, money, influence) may not be what turns out to matter, or may never be turned into action that lowers risk; it can slide into doing what is easy or available, with no test of whether it helps; there is no clear way to tell whether you are on track; capacity built without a goal can end up used in ways that raise risk, such as speeding up AI capabilities.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Working backward: the end state for AI is so unclear that you may plan a path that turns out to be wrong and stay stuck on it. Working forward: you may build skills and influence that never get turned into anything that lowers risk."
