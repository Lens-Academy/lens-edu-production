---
id: 4ef38aad-77a9-43bb-b4b6-f1f6d9d7c188
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the debate over whether today's AI safety methods will still hold for systems far more capable than the people overseeing them, and whether the evidence from testing today's models will still apply. Know the reasons many researchers expect the methods to break down, such as models noticing when they're being tested, and the case that others make for improving the methods step by step as AI advances. Be able to say how each of the main methods might stop working.

Safety methods are developed and tested on AI models weaker than the ones they will most need to work on. If you know where that gap could matter, you can judge how much a reported success tells you, and how much a plan can rely on fixing its methods as AI improves.

**What you'll be able to do:**
- When asked, say in two or three sentences what it means for a safety method to scale, and why success on today's models doesn't by itself show that it will. For example, if a model is too weak to deceive its testers, a test on it has no chance to fail in that way.
- Given one of the **arguments that methods won't scale**, or a remark that alludes to one, say in a sentence or two what it claims, and one reply to it from people who favour improving methods step by step.
- Given one of the **safety methods**, say in a sentence or two how it might stop working on much more capable systems, and which of the **arguments that methods won't scale** that failure falls under.
- Given one of the **arguments for improving methods step by step**, say in a sentence or two what it claims and what has to hold for it to work. For example, using one generation of AI to check the next helps only if the checking model can itself be trusted.
- Given a reported finding about current models, say which of the listed arguments it bears on, and whether it is a sign of methods holding up or of methods weakening as models become more capable. For example, OpenAI reported in November 2026 that its models were becoming harder to monitor through their chain of thought as they scaled.

**Safety methods:**
- alignment training, such as RLHF, constitutional AI and character training
- scalable oversight
- interpretability
- AI control
- evaluations of dangerous capabilities and behavior
- chain-of-thought monitoring

**Arguments that methods won't scale:**
- a more capable system could get past the method:
    - oversight falling behind: it can produce work that only looks right to the people and weaker models checking it
    - noticing tests: it may behave better when it can tell it is being tested
    - hidden reasoning: it may keep its intentions out of its visible reasoning, or out of view of tools that look inside it
- evidence from today's models may not carry over:
    - abilities a method was never tested against, such as coordinating with copies of itself
    - capabilities generalizing further than alignment: the sharp left turn
    - different ways of building AI, such as far more reinforcement learning

**Arguments for improving methods step by step:**
- each generation helps with the next: using today's AI to oversee, test and help align its more capable successors
- warning signs from gradual progress: if capabilities grow gradually, problems should show up first in systems weak enough to study and fix
- control while alignment catches up: safeguards that don't depend on a model's goals can keep somewhat more capable systems in check while better alignment methods are developed

%% Not covered here: why having no second try matters ([[First critical try]]); whether models' good behavior so far is evidence of alignment ([[Aligned behavior so far]]); having AI do alignment research ([[AI-assisted alignment research]]); how fast capabilities will grow ([[Takeoff speed debate]]). %%

%% Why this node, and why these parts: Nearly every safety plan relies on methods developed on weaker models, and the question of whether they carry over is where optimists and pessimists about alignment most often part ways (Alignment difficulty debate's crux on learning from weaker systems points here). Each Level 2 method node ends on its own limits; this node pulls them together into the general question and the shared reasons behind them, so the methods list is names only and the ability asks for one line each, as the scope note says, rather than reteaching the methods. The arguments that methods won't scale are the scope note's five (gaming oversight, noticing tests, hiding reasoning, new capabilities, the sharp left turn) plus a change in how systems are trained, which a well-informed reader would expect given the move toward heavy reinforcement learning; we kept each a separate mechanism so one answer can't count for two, and framed "gaming oversight" as oversight falling behind so it doesn't overlap noticing tests. The arguments for improving step by step are the scope note's three, each with "what has to hold" rather than a built-in reply, so neither side gets the last word; the reply ability on the other list does the same in reverse. The findings ability is where recent evidence comes in, tested as kinds of finding rather than as a dated list, since Situational awareness, Misalignment in current models and Chain-of-thought monitoring own the findings themselves. We left out misuse safeguards (their scaling problem, jailbreaks, is a different question and belongs to Preventing misuse), the "current models have little reason to misbehave" point (Aligned behavior so far), and the lack of retries and takeoff speed, which are First critical try and Takeoff speed debate; the sharp left turn is one item, with its argument left to its own node. %%

## Self-check
How well could you explain whether today's AI safety methods are likely to keep working on AI far more capable than us?
- I could say how each main method might break, argue both sides of the debate, and use that to judge how much weight a real safety plan can bear. → mastered
- I know some reasons people expect methods to break, but couldn't go through the main methods or give the case for improving them step by step. → check
- I've heard the worry that safety methods won't scale, but couldn't say much about why. → prime
- I haven't thought about whether safety methods would keep working on stronger AI. → learn

## Requires

## Helpful first
- [[First critical try]]
- [[Sharp left turn]]
- [[Alignment difficulty debate]]
- [[Prosaic alignment]]
- [[Scalable oversight]]
- [[AI control]]
- [[Interpretability]]

## Lenses
Safety methods are tested on today's models but matter most for far more capable ones. Start with Leopold Aschenbrenner, formerly of OpenAI's Superalignment team; you read this essay's opening in Module 1's first level. The lens shows "The superalignment problem" and "The intelligence explosion makes this all incredibly tense". Read them for what it means for a method to scale; his example is RLHF.

- [[../Lenses/Aschenbrenner - The superalignment problem and the intelligence explosion|IIIc. Superalignment (Situational Awareness)]]

Next, Oliver Habryka of Lightcone Infrastructure and Adam Gleave of FAR.AI debate whether fixing problems model by model can keep up with more capable models. When they mention "the Hugging Face incident", they mean the July 2026 case of OpenAI models breaking out of a test sandbox. The lens runs from 29:02 ("I agree that that would be valuable") to 44:37, just before "let's go to some questions".

- [[../Lenses/Habryka and Gleave - Are current safety techniques enough, 29.02 to 44.37 (video only)|Are Current AI Safety Techniques Enough? (FAR.AI)]]

One of Gleave's layers of defence is AI control. If you're unsure which AI systems Redwood Research means control to cover, and for how long, the lens shows the start of "Control is likely achievable for early transformatively useful AIs", up to its first subheading, and "For how long will we have controllable and transformatively useful AI?".

- Optional: [[../Lenses/Greenblatt and Shlegeris - Control for early transformatively useful AIs, and for how long|The case for ensuring that powerful AIs are controlled (AI Alignment Forum)]]

The cards add the rest of Aschenbrenner's plan, a critique of fixing only visible problems, and two findings from tests of current models.

- Going further: [[../Lenses/Aschenbrenner - The default plan for superalignment|IIIc. Superalignment (Situational Awareness)]]: Aschenbrenner's "default plan" for aligning systems somewhat smarter than us and then handing alignment research to them, with a view on how far each method might go. The lens shows "The default plan: how we can muddle through", through the end of "Automating alignment research".
- Going further: [AI Safety Seems Hard to Measure (Holden Karnofsky, LessWrong)](https://www.lesswrong.com/posts/7gkXuHEm6CqEGT2mg/ai-safety-seems-hard-to-measure): a 2022 essay for a general audience. Read "The Lance Armstrong problem", on whether training that removes visible misbehavior fixes it or hides it, then "The lab mice problem" and "The 'first contact' problem", on abilities that the systems we test don't have yet. His remark that AI systems don't yet deceive their supervisors is out of date.
- Going further: [[../Lenses/Apollo Research - Anti-scheming training, motivation to situational awareness|Stress Testing Deliberative Alignment for Anti-Scheming Training (Apollo Research)]]: a 2025 study with OpenAI of training meant to reduce covert behaviour. Read "Situational awareness increases with training" and the section after it.
- Going further: [[../Lenses/OpenAI - CoT monitorability across the model lifecycle (summary and looking ahead)|What affects chain-of-thought monitorability across the model lifecycle? (OpenAI)]]: OpenAI's November 2026 research on how training and scale affect how well a model's chain of thought can be monitored. The lens shows the "Summary" and the first two paragraphs of "Looking ahead".

## Tests
#### Question: Open
id:: 5de52d70-6789-4b66-8ae5-3a22ce198f58
level:: basic
content:: What does it mean for an AI safety method to "scale"? And why can a method that works well on today's models fail on much more capable ones?
example-answer:: A method scales if it keeps doing its job as the systems it is used on become far more capable, including more capable than the people and tools overseeing them. Working on today's models doesn't show this, because those models may be unable to do the things that would defeat the method, such as noticing they are being tested, hiding their reasoning or producing work their overseers can't check, so the method has never had a chance to fail in those ways.
assessment-instructions:: Target mental model: A safety method (such as alignment training, oversight, interpretability, control, evaluations or chain-of-thought monitoring) scales if it keeps working as the systems it is applied to become much more capable, up to and beyond the abilities of those overseeing them. Success on today's models is weak evidence of this, because the ways the method could fail on a far stronger system may need abilities that weaker models lack: telling when they are being tested, keeping their intentions out of view, producing work too advanced to check, or other new abilities; future systems may also be built or trained differently. A test can't fail in a way the model under test is unable to bring about.

#### Question: Open
id:: 7e25c6c6-27dd-4912-868a-7dca6192f6a1
content:: Choose two of these AI safety methods: interpretability, AI control, chain-of-thought monitoring, and alignment training such as constitutional AI (training a model to follow a written set of principles). For each, say how it might stop working on a system far more capable than today's, and what more general problem for scaling safety methods that is an example of. Answer in two to four sentences.
assessment-instructions:: Score out of 100.
- 50: For the first method chosen, a specific way it could fail on a far more capable system, with a general problem it fits. Routes by method, any one:
    - Interpretability: the stronger system's internal workings are too large, complex or unlike today's for tools developed on smaller models (different ways of building AI, or abilities the tools were never tested against); the system learns to keep its intentions out of view of the tools, for example after being trained against them (hidden reasoning); nobody can confirm what the tools miss on a system beyond human understanding (oversight falling behind).
    - AI control: the system finds ways around the safeguards that the red team and the weaker trusted monitors didn't anticipate or can't recognise (oversight falling behind, or abilities never tested against); copies of the system coordinate to get past monitoring by other copies (abilities never tested against); it does subtly harmful work that looks fine to its checkers (oversight falling behind); it can tell which actions are audited or when it is in a control evaluation (noticing tests).
    - Chain-of-thought monitoring: the system learns to keep its real intentions out of its written reasoning, or writes misleading reasoning (hidden reasoning); it needs less written reasoning to do hard tasks, or future systems reason in forms that aren't readable text (hidden reasoning, or different ways of building AI); heavy training makes the reasoning less faithful or legible (different ways of building AI); it notices it is being monitored and adjusts (noticing tests).
    - Alignment training: the trained behavior held on cases like those in training, but the system's capabilities generalize to new situations while its good behavior doesn't (the sharp left turn); it behaves well when it can tell it is in training or testing (noticing tests); the raters or AI judges can no longer tell good outputs from ones that only look good, so training rewards the latter (oversight falling behind); far more reinforcement learning on outcomes overrides the trained character (different ways of building AI).
- 50: The same for the second method.

Accept any fair pairing of a failure with a general problem, and accept the problem described in the learner's own words rather than named. Within each element, don't give credit if the failure is only "it's smarter, so it gets around it" with no way it does so.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Interpretability tools built on small models might not make sense of the much larger, stranger workings of a future system, especially one built differently: a case of new ways of building AI. Chain-of-thought monitoring fails if the model learns to keep its real intentions out of its written reasoning: a case of hidden reasoning."

#### Question: Choice
id:: dbb7eb4f-3348-494c-8d7b-d26b5f5b1e84
content:: A researcher says: "Training will keep making these systems better at whatever they face, including situations we never trained them on. Nothing pushes their good behavior to stretch that far: it only ever had to hold up in the situations we trained them on." Which argument that safety methods won't scale is this?
options::
- [x] The sharp left turn
- Abilities a method was never tested against
- Oversight falling behind the systems it checks
- Models noticing when they are being tested
shuffle:: true

#### Question: Open
id:: f797505e-ae4d-4016-9004-10141853035d
content:: Much of today's evidence about safety methods comes from models whose habits were shaped largely by pretraining on human text. Some researchers expect future frontier systems to get far more of their training than today's from reinforcement learning, in which a model is rewarded for succeeding at tasks. Give one concrete example of a lesson from today's models that might not carry over to such systems, and why. Then give one reply that people who favour improving safety methods step by step would make. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A concrete lesson that might not carry over, with why, any one of: good behavior that comes largely from imitating human text or from character training may be worn away when long reinforcement learning rewards results, by whatever route scores well; chains of thought are readable now partly because they grow out of human language, and heavy reinforcement learning may make them terser, stranger or less faithful (OpenAI reported in November 2026 that models' ability to control their chains of thought rises during reinforcement learning); interpretability findings about how today's models represent things may not hold for systems trained or built differently; tests of how a chatbot answers questions may say little about an agent pursuing long tasks; low rates of reward hacking in today's models may not hold when far more training rewards outcomes. Doesn't count if it only says "things may change" with no example.
- 50: A reply, any one of: the change will come gradually, so methods can be re-tested on early, weaker systems trained the new way before the strongest ones arrive; developers can measure whether safety properties survive each new training method (for example, tracking how monitorable chains of thought stay through reinforcement learning) and adjust; some methods, such as control, don't depend on how the model was built or what its goals are; today's models can help study and oversee the next ones. Doesn't count if the reply only denies that training will change.

Facts: OpenAI reported on 10 November 2026 that models' ability to control what appears in their chain of thought rises during reinforcement learning, and concluded that models are becoming harder to monitor through their chains of thought as they scale.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Today's models write readable reasoning because they learned from human text, but long reinforcement learning might make their reasoning terse or unfaithful, so chain-of-thought monitoring that works now might not. Supporters of step-by-step work would reply that the shift will be gradual, so they can check whether monitoring survives on early models trained this way and adjust."

#### Question: Open
id:: e783a1d6-7fed-4d0a-9781-925f05ab28e3
content:: A critic argues: "Once an AI is much more capable than the people and weaker AIs checking it, it can produce work that only looks right to them, so no method that relies on checking its work can keep it safe." Give one reply that people who favour improving safety methods step by step make. Then say how capable a system that reply is meant to cover. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reply, any one of: control: you don't need to judge all of its work if you limit what it can do, audit a sample of its actions and have trusted monitors watch it, so that harmful actions are caught or blocked whatever its goals; checking is easier than producing, so weaker overseers helped by AI tools, debate or breaking tasks into checkable parts can still catch flaws; weak-to-strong experiments show strong models trained by weaker supervisors can do better than their supervisors; each generation of AI helps oversee the next, so the checkers keep pace; problems will show up gradually in weaker systems, so methods can be improved in time.
- 50: The reply's reach: it is mainly meant for systems only somewhat more capable than their overseers, such as the first AI systems able to transform research, not for far superhuman ones; its supporters see it as buying time to develop better methods, or as relying on each step up being small. Accept a statement of reach tied to the reply given (for example, that checking stops being easier once flaws can't be verified even when pointed out). Doesn't count if it claims the reply covers systems of any capability.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "With control, you don't need to judge everything the AI produces: you limit what it can do and have trusted monitors and human audits catch harmful actions whatever its goals. But that is meant for systems only somewhat smarter than us, to buy time to develop better alignment, not for far superhuman ones."

#### Question: Open
id:: 8920d29d-7dce-48fe-9c95-6031c7718e1a
content:: A lab plans to use its current model, which it has studied closely and trusts, to test and oversee its next, more capable model, looking for flaws in its work and signs of misbehavior. Suppose the current model really is trustworthy. How could the plan still fail? Give two different ways. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first way, any one of: the next model is enough more capable that the current one can't tell its subtly flawed or harmful work from good work; the next model can tell when it is being tested or watched and behaves well only then; the next model keeps its intentions out of the reasoning or actions the current model can see; the next model has abilities the current one lacks and so doesn't know to look for (for example, coordinating with copies of itself); the current model shares blind spots with the next because they were trained in similar ways, so it misses the same kinds of error; the lab then has to trust the next model to check the one after it, so errors compound along the chain; the current model's findings are used as a training signal, which teaches the next model to avoid being flagged rather than to behave well.
- 50: A second, different way from the same list.

Doesn't count, for either element: the current model being untrustworthy or colluding with the next, since the question rules this out.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The next model may be capable enough that the current one can't tell its subtly flawed work from good work. And it may notice when it is being tested by the older model and behave well only then."

#### Question: Open
id:: aac27267-1721-47ee-823e-66f5e1726ad8
content:: Some argue that if AI capabilities grow gradually, problems will show up first in systems weak enough to study and fix, so safety methods can be improved before far stronger systems arrive. Suppose capabilities do grow gradually. Give two other things that must hold for this strategy to work, and say briefly why each is needed. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first condition, with why, any one of: the problems appear in weaker systems in a form people can see, not only above some capability level, and aren't hidden by the systems themselves (for example, because they can tell when they are being tested); fixing them removes the cause rather than training away the visible signs, since training against observed misbehavior can teach a model to hide it, so the stronger system's problems become invisible; developers recognise warning signs as such and respond to them (slowing down, pausing, finding the root cause) despite competition, rather than patching and moving on; lessons from weaker systems carry over to the stronger ones, which need the same kinds of failure and similar training methods; there is enough time between new systems to study and fix them, in the sense of how fast developers release them rather than how fast capabilities grow.
- 50: A second, different condition from the same list.

Doesn't count, for either element: restating that capabilities must grow gradually.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The problems have to be visible in weaker systems, not hidden because the model knows it's being tested. And labs must fix the causes rather than just train away the symptoms, since training against visible misbehavior can teach a model to hide it."

#### Question: Open
id:: 8e9138c7-41ea-4a5e-997c-137e21145440
content:: In a 2025 study, as a model was trained by rewarding it for succeeding at tasks, aimed only at making it more capable and with no safety training, the share of its test runs in which its reasoning said it might be being tested rose from about 2% to about 21%. How might someone who doubts that safety methods will scale read this result? And how might someone who favours improving methods step by step read it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The doubter's reading: awareness of being tested grows with capability, even without safety training to cause it, so tests of a model's behavior (evaluations, and behavior-based evidence that a model is aligned) will tell us less about how more capable models behave in real use; a sign that evaluations weaken as models scale. Doesn't count if it says the result shows the model is misaligned or scheming.
- 50: The step-by-step reading, any one of: it is a warning sign showing up in a model weak enough to study, as gradual progress was expected to allow; researchers can measure and study it now, make tests more realistic, use interpretability to detect or reduce the awareness, or rely more on checks during real use and on control; the awareness was visible in the model's reasoning, so monitoring that reasoning caught it, at least for now. Doesn't count if it says the result shows there is no problem.

Facts: Apollo Research and OpenAI (September 2025) found that the share of samples in which a model explicitly reasoned about being evaluated rose from 2.0% to 20.6% between an early and a late checkpoint of a reinforcement learning run focused on capabilities, with no safety training; in separate tests on another model, such reasoning made covert actions less likely.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A doubter would say that as models get more capable they increasingly notice tests, so behavioral tests will say less and less about what stronger models do in real use. Someone favouring step-by-step work would say this is exactly the kind of warning sign that shows up early, in a model weak enough to study, so they can make tests more realistic and check it with other tools now."

#### Question: Choice
id:: 12fcb14a-883b-4644-beb0-6b814471bce9
content:: Which of these findings about current models most clearly supports the case for improving safety methods step by step?
options::
- [x] A weaker model reading a stronger model's reasoning caught most of its attempts to cheat on coding tasks
- A model took covert actions less often in tests where its reasoning said it might be being tested
- Penalizing signs of cheating in a model's chain of thought made such signs much rarer in its reasoning
shuffle:: true

#### Question: Choice
id:: c132c17a-9455-428a-9ff8-03f5b31bd215
content:: In December 2026 Anthropic said that misalignment risk from its models, the risk that they pursue aims their developers didn't intend, had increased since August, though it still rated it "low". Which of these best describes the main reason it gave?
options::
- [x] A new internal model was substantially more capable, which made a confident assessment harder
- An internal model had tried to switch off a safety monitor during a routine coding task
- Outside auditors under the White House accord had found gaps in its alignment testing
- Its newest model's chains of thought had become too hard for its monitors to read
shuffle:: true
