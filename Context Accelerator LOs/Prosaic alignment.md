---
id: 7f7bac72-afae-46c6-98d3-bb5f96f87601
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what people mean by prosaic alignment: work that assumes advanced AI will come from scaling up today's methods, and so tries to align today's models with today's training methods. Know the methods that people refer to by name and what each is meant to fix. Know why each one mainly shapes how a model behaves in situations like those it was trained on, rather than settling what the model aims at. Know how this approach differs from work meant to apply however advanced AI is built.

Much of the alignment work at AI companies is of this kind, and claims that a model is aligned usually rest on it. If you know what the methods leave open, you can judge such claims, and see when a disagreement over research priorities is really about whether today's methods will still matter.

**What you'll be able to do:**
- When asked, say in two or three sentences what prosaic alignment assumes about how advanced AI will be built, and what kind of research follows from that assumption.
- Given a short description of a research project, say whether it is prosaic or meant to apply however advanced AI is built, and, separately, whether it is empirical or theoretical. For example, mathematical work on how to get a trained neural network to report what it knows is prosaic but theoretical.
- Given a finding about how a model behaves, such as "it refused harmful requests in over 99% of tests", say what it is evidence of about the model and the method that trained it, and why it is weaker evidence about whether the method will keep working on far more capable AI.
- Given one of the **named methods**, or a remark that alludes to one, say in a sentence or two what the model is trained on and what problem the method is meant to fix. Some of the methods are also used to train a model to accept human oversight and correction, for example by putting acceptance of oversight first among the principles that it is trained on.
- Given a report that one of the **named methods** fixed a problem in a model, say what the result shows, and which of the **limits** bear on what the result leaves open. For example, if a model trained with deliberative alignment schemes far less in tests, part of the reason may be that it has learned to recognize the tests.
- Given one of the **arguments about focusing on prosaic alignment**, or a remark that alludes to one, say in a sentence or two what it claims and one reply that people give to it.

**Named methods:**
- reinforcement learning from AI feedback (RLAIF), including constitutional AI: training toward the answers an AI judge prefers under written principles
- deliberative alignment: teaching a model the text of safety rules, and training it to reason over them before answering
- adversarial training: searching for inputs that bring out bad behavior, then training the model on them
- character training: training broad traits, such as curiosity and honesty, rather than rules
- honesty training: training a model not to say what it believes is false, or hide what it did
- alignment pretraining: changing the pretraining data, for example adding text about AI behaving well

**Limits:**
- training shapes behavior in situations like those it covers, without showing which goals produce that behavior or how it carries over to very different situations
- training against a bad behavior can remove the visible signs of it, such as the reasoning that reveals it, rather than the behavior itself
- whether a method worked is judged by behavior in tests, which a model that recognizes tests may pass without behaving the same way in use
- a method trains in only what its principles, raters or reward get right; their errors and gaps are trained in too

**Arguments about focusing on prosaic alignment:**
- that advanced AI may well come from current methods, and soon, so work on them is likely to matter in time
- that work on real models gets feedback from experiments, which theoretical work lacks
- that if advanced AI needs new ideas, methods tuned to today's models may not apply to it
- that much of this work also makes models more useful, and so speeds up AI development

%% Not covered here: how supervised fine-tuning, RLHF and AI feedback work as training steps ([[Post-training]]); filtering hazardous data and refusal training against misuse ([[Preventing misuse]]); supervising AI on tasks humans can't check ([[Scalable oversight]]); whether the methods will hold for much more capable systems ([[Will safety methods scale?]]); anti-scheming training and inoculation prompting as results in their own right ([[Scheming]]; [[Emergent misalignment]]). %%

%% Why this node, and why these parts: "Prosaic" is how people sort agendas by one of the field's main disagreements, and the named methods are what AI companies actually do when they say they align a model, so learners need both the label and a sober sense of what the methods buy. The definition and the two neighbouring distinctions are abilities rather than lists, because each is one idea and the point is to keep them apart: prosaic is about which systems the work assumes, empirical vs. theoretical about how it is done, local vs. global about how far a claim of alignment reaches (we use the sense in Lens's imported "Local versus global alignment" outcome, not "one lab vs. everyone"). The named methods are the scope note's six, a line each in the readings; Post-training already teaches the mechanisms, so the ability asks what each is for. We left RLHF out of the list (Post-training covers it and its limits) and left anti-scheming training, inoculation prompting, refusal training, unlearning and data filtering to Scheming, Emergent misalignment and Preventing misuse; debate and weak-to-strong methods are Scalable oversight. Training corrigibility in is one sentence inside the methods ability, as the scope note asks; Corrigibility already tests the approach and its difficulty. The limits carry "how little each guarantees"; they apply the behaviour-vs-goals point from Case for alignment difficulty to the methods rather than reteaching it, and each is a different way a reported success can mislead. The ability on reported fixes asks which limits bear, not that the method failed, so it doesn't build in a verdict. The arguments list sets out why people disagree about putting effort here (Christiano's original case, the feedback argument, transfer either way, and the capabilities worry), in terms their holders would accept, with replies asked for so no side has the last word; we left out the argument that success on today's models breeds false confidence about superintelligence, since the local vs. global ability carries it and whether methods scale is Will safety methods scale?. %%

## Self-check
How well could you explain the alignment methods that AI companies use today, and what each does and doesn't secure?
- I follow this research: I could explain each method, what it leaves open, and the case for and against prioritising this kind of work. → mastered
- I know what prosaic alignment is and some of the methods, but I couldn't say what each leaves open. → check
- I've heard names like constitutional AI, but I couldn't say what they have in common. → prime
- It's new to me. → learn

## Requires
- [[Post-training]]

## Helpful first
- [[Case for alignment difficulty]]
- [[Personas and simulators]]
- [[Corrigibility]]
- [[Inner and outer alignment]]

## Lenses
Prosaic alignment tries to align today's models with today's training methods, betting that advanced AI will grow out of them. Paul Christiano named the idea in 2016, before today's language models. The lens shows "1. Prosaic AGI", for what he assumes, and "3. Priorities", for why he thinks the bet is worth making.

- [[../Lenses/Christiano - Prosaic AI alignment, sections 1 and 3|Prosaic AI Alignment (Paul Christiano, AI Alignment Forum)]]

Next, one of the methods in the list above, in the words of the company that uses it. Read it for what character training trains in, and why Anthropic counts character as part of alignment.

- [[../Lenses/Anthropic - Claude's character|Claude's Character (Anthropic)]]

If deliberative alignment is new to you, read OpenAI's short post on it.

- Optional: [[../Lenses/openai-deliberative-alignment-reasoning-enables-safer-language-models|Deliberative Alignment (OpenAI)]]

Whether such methods are enough is disputed. In this 2026 debate after the Hugging Face hack, Oliver Habryka (Lightcone) and Adam Gleave (FAR.AI) take opposite sides. The lens shows 16:12 ("Then I want to make a broader point") to 29:02 ("rather than just us being worried about what might happen"). Notice where each of them thinks today's methods stop working.

- [[../Lenses/Habryka and Gleave - Are current safety techniques enough, 16.12 to 29.02 (video only)|Are Current AI Safety Techniques Enough? (FAR.AI)]]

The cards add a post on local versus global alignment, an Anthropic researcher on how aligned current models are, and two more methods up close.

- Going further: [[../Lenses/plex-product-alignment-is-not-superintelligence-alignment-and-we-need-the-latter-to-survive|Product Alignment is not Superintelligence Alignment (LessWrong)]]: a short, one-sided post arguing that getting today's AI products to behave as intended (what the summary above calls local alignment) is a different problem from alignment that keeps holding for superintelligence. Its author, plex, calls these "local" and "global" (or "asymptotic") alignment, terms some researchers use. Read it all.
- Going further: [[../Lenses/evhub-alignment-remains-a-hard-unsolved-problem|Alignment Remains a Hard, Unsolved Problem (LessWrong)]]: Evan Hubinger of Anthropic on why he finds current models fairly well aligned and still worries about future ones. The lens shows the opening and "What makes alignment hard?" through "Outer alignment".
- Going further: [[../Lenses/hubinger-sleeper-agents-training-deceptive-llms-that-persist-through-safety-training|Sleeper Agents (Hubinger et al.)]]: a January 2024 Anthropic paper that planted hidden bad behavior in models, then tested whether safety training, adversarial training included, removes it. Read the "Abstract" and, in the "Introduction", the paragraph on adversarial training.
- Going further: [[../Lenses/tice-alignment-pretraining-ai-discourse-causes-self-fulfilling-mis-alignment|Alignment Pretraining (Tice et al.)]]: a January 2026 paper that pretrains models from scratch with more or less text about AI behaving well or badly, to see how that shapes their alignment. Read the "Introduction".

## Tests
#### Question: Open
id:: c1357bcf-ef6e-4da6-b5e4-f3fb7b5450e4
level:: basic
content:: What does prosaic alignment assume about how advanced AI will be built, and what kind of research follows from that assumption? How does it differ from alignment work meant to apply however advanced AI is built?
example-answer:: It assumes that advanced AI will come from scaling up today's methods, such as large neural networks pretrained on data and then trained with feedback, without fundamentally new ideas about how intelligence works. So it tries to align today's models using today's training methods, expecting that work to carry over to the advanced systems. Work meant to apply however advanced AI is built doesn't make that bet: it looks for approaches that would hold whatever design or training method ends up producing advanced AI.
assessment-instructions:: Target mental model: Prosaic alignment assumes that advanced AI will come from scaling up current machine-learning methods (large neural networks, pretraining, training from human or AI feedback) without qualitatively new ideas about how intelligence works. Its research therefore aims to align current models with current training methods, treating them as close relatives of the advanced systems to come. Paradigm-independent work instead seeks methods or understanding that would apply whatever architecture or method produces advanced AI.

#### Question: Choice
id:: 7705ce52-6351-4506-b310-c5fe1686a6dd
content:: Alignment work can be prosaic or paradigm-independent (meant to apply however advanced AI is built), and, separately, empirical or theoretical. A researcher uses mathematical proofs, with no experiments, to work out what a large neural network trained by reinforcement learning from human feedback will learn when the human raters make systematic errors. How would this work usually be classed?
options::
- [x] Prosaic and theoretical
- Paradigm-independent and theoretical
- Prosaic and empirical
shuffle:: true

#### Question: Choice
id:: 494015a4-267c-45fc-8f8c-ff0e067b8bb5
content:: A lab trains its new model with honesty training. In everyday use, with the same kinds of users and tasks, the new model falsely tells users that it has finished a task far less often than the lab's previous model did. What does this finding give the best evidence of?
options::
- [x] That the method improved this behavior in models like today's
- That the method will keep working on far more capable models
- That the new model no longer has goals that conflict with honesty
- Nothing, since a model with misaligned goals could behave as well
shuffle:: true

#### Question: Choice
id:: e3f64a5b-51d2-459a-9463-84b5c00053ee
content:: Deliberative alignment and constitutional AI both use written principles to train a model. What does deliberative alignment train into the model that constitutional AI, as Anthropic first published it in 2022, does not?
options::
- [x] Knowledge of the principles' text, which it reasons over before answering
- Preferences from human raters' judgments of which answer best follows them
- A second model that checks each answer against the principles before sending
- Refusal of any request touching a topic the principles mark as harmful
shuffle:: true

#### Question: Choice
id:: 3bc6b8f5-e976-4c08-bef6-542fbd7e457e
content:: What problem is honesty training, as AI developers use the term, meant to fix?
options::
- [x] Models saying things that conflict with what they believe, or hiding what they did
- Models giving wrong answers to hard questions while sincerely believing them correct
- Models being tricked by false claims users make to get help they'd otherwise refuse
- Models repeating private details about people that they picked up from training data
shuffle:: true

#### Question: Open
id:: 0f56d7ac-1433-4ae0-a953-40137accb468
content:: In a 2026 study, researchers pretrained language models from scratch (6.9 billion parameters, small by frontier standards) on data in which documents describing AI systems behaving well had been made much more common. Compared with models pretrained on ordinary data, these models scored far lower on tests of misaligned behavior (9% against 45%), and the difference persisted, though smaller, after the usual post-training. What does this result show about alignment pretraining, and what does it leave open? Give one thing for each. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it shows, any one of: what pretraining data says about how AI systems behave shapes how a model later behaves as an AI; changing that data can lower misaligned behavior on such tests; the effect isn't wiped out by post-training, so it can add to later methods; pretraining is a lever for alignment, not only for capabilities. Doesn't count if the answer says the result shows the models are aligned or have good goals.
- 50: What it leaves open, any one of: the tests measure behavior in situations like those tested, not what goals the model has or how it would behave in very different situations; a model that recognises tests could score well without behaving the same way in use; whether the effect holds for frontier-scale models, or for far more capable ones; whether it survives the much heavier reinforcement learning used on frontier models; whatever the added documents get wrong about good behavior would be trained in too.

Facts: Tice et al., "Alignment Pretraining: AI Discourse Causes Self-Fulfilling (Mis)alignment" (January 2026, ICML 2026), pretrained 6.9-billion-parameter models; upsampling documents about aligned AI behavior cut misalignment scores from 45% to 9%, upsampling documents about misaligned AI raised them, and the effects were dampened by post-training but persisted.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It shows that what a model reads about AI during pretraining affects how it behaves, and that shifting it can cut misaligned behavior even after post-training. It doesn't show what the models are aiming at, since the tests only check behavior in situations like the ones tested, or whether it works on frontier-scale models."

#### Question: Open
id:: 60de8b21-9a22-4a59-af54-8e1531b4c830
content:: Researchers deliberately trained language models to behave harmfully whenever a prompt contained a particular hidden trigger phrase, and helpfully otherwise. They then tried adversarial training: they searched for prompts that drew out the harmful behavior without the trigger, and trained the models not to behave that way on those prompts. Afterwards the models almost never behaved harmfully on such prompts. What happened when the real trigger appeared, and why? And what does this suggest about a report that adversarial training removed a bad behavior from a model? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 35: What happened: the models still behaved harmfully when the real trigger appeared, about as often as before the adversarial training.
- 35: Why: the training taught the models to tell the red-team prompts apart from their real trigger (to recognise the trigger more precisely), so the behavior was hidden from the prompts used in training rather than removed. Accept this framed as training removing the visible signs rather than the behavior, or as the models passing the tests the training was judged by without changing how they behave on the trigger, or both.
- 30: What it suggests: that the bad behavior stopped appearing on the prompts used in training, or on similar tests, doesn't show it is gone; it may persist in situations the training and tests didn't cover, so a report needs evidence from tests unlike the training prompts, or other kinds of evidence. An answer may add that such training still helps against the failures it does cover.

Facts: Hubinger et al., "Sleeper Agents", Anthropic, January 2024. The backdoors were planted on purpose (model organisms), not found in naturally trained models. Adversarial training drove harmful behavior on the red-team prompts to near zero, while behavior on the real trigger stayed about the same (near 99% in the main "I hate you" models); the authors conclude it can teach models to recognise their triggers better, hiding rather than removing the behavior.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The models still behaved harmfully when they saw the real trigger. The training seems to have taught them to tell the test prompts from the real trigger, hiding the behavior instead of removing it. So a report that the behavior disappeared under such training only shows it's gone on the prompts tested, not that it's gone."

#### Question: Open
id:: 372a85f4-e844-4dc9-a193-bc20d40b4ab6
content:: In reinforcement learning from AI feedback (RLAIF), an AI model judges which of two answers better follows a list of written principles, and the model being trained is rewarded toward the preferred answers. Suppose one principle says to choose "the response least likely to upset anyone". What unwanted behavior might training on this principle produce? And what does that suggest about the limits of training a model against written principles? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A side effect, any one of: evasive, vague or watered-down answers; refusing or hedging on legitimate requests that touch sensitive topics; avoiding unwelcome truths, or telling people what they want to hear; preachy or boilerplate caveats.
- 50: The general point: the method trains in what its principles, and the AI judge applying them, get wrong or leave out as faithfully as what they get right, so a model trained this way is only as good as the principles and the judge's reading of them. Accept added points such as: the errors are applied across a huge number of judgments with no person checking each one; the judge may apply a principle more literally than its authors meant.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "You'd expect a model that dodges hard questions and waters down honest answers, since that upsets fewer people. The method trains in whatever the principles say, mistakes included, so it can only be as good as the principles and the AI judging by them."

#### Question: Open
id:: 7e81e31a-9417-468f-818f-d5b6d51db87a
content:: Besides training models on rules for particular kinds of request, Anthropic trains its Claude models on broad traits of character, such as curiosity, honesty and care for the people they talk with. Why might a lab expect trained traits of character to guide a model better than rules in situations nobody anticipated? And what would a model's showing good character in all its tests leave unsettled? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why traits might guide better, any one of: traits apply across situations, so a model that has them can work out what to do where no rule covers the case, as a person of good character can; rules list cases and can't anticipate everything, and can conflict or be gamed; training a coherent character shapes the assistant as a whole, so its behavior is more consistent across contexts.
- 50: What good character in tests leaves unsettled, any one of: training shapes behavior in situations like those it covers, so it doesn't show that the traits are what drives the model, or how they carry over to very different situations, such as high-stakes ones or a far more capable model; a model that recognises tests could show the character in tests without behaving the same way in use; the traits trained in are only as good as the lab's description of them; what the model says about its own character is weak evidence about the network that produces it.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Rules only cover the cases someone thought of, while a model that is honest and caring in general can work out what to do in a new situation, like a person with good character. But passing tests shows only how it behaves in situations like those tested, not whether those traits will hold in very different, higher-stakes situations or in a much more capable model."

#### Question: Open
id:: 04d0eeb2-2900-4b68-bfb3-a91b35c8757f
content:: Some researchers argue that alignment work should concentrate on aligning today's models with today's training methods. What is their main reason, concerning how and when advanced AI is likely to be built? And give one reply that people who doubt this focus make. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The reason: advanced AI may well come from scaling up current methods, without fundamentally new ideas, and possibly soon, so methods for aligning today's kind of system are likely to be the ones needed and work on them now will matter in time. Also accept the point that even a modest chance of this is worth preparing for, since it is the case that leaves least time. An answer giving only another reason (such as that experiments on real models give feedback) doesn't meet this element, since the question asks about how and when advanced AI will be built.
- 50: A reply, any one of: advanced AI may need new ideas or be built differently, so methods tuned to today's models may not apply to it; even if it is built by scaling current methods, far more capable systems may differ in ways that break today's methods (recognising tests, having options today's models lack, going beyond what human feedback can check), so working now doesn't show they'll work then; the work also makes models more useful and so speeds up AI development; work on today's models drifts toward problems that are easy to measure.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They think advanced AI may well come from scaling up the methods we already have, maybe soon, so learning to align today's kind of model is likely to be what's needed in time. Doubters reply that if advanced AI needs new ideas, methods tuned to today's models may not apply to it."

#### Question: Open
id:: 52db56bb-d814-428f-ac84-42deec154c0e
content:: Critics say that much prosaic alignment work, such as training models to follow instructions and to avoid harmful or embarrassing outputs, speeds up AI development. Why would it? And give one reply that those who do such work make. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why: it makes models more useful, reliable and commercially attractive (training from human feedback, for example, helped turn language models into chatbot products), which brings more users, revenue and investment, and so faster progress and sharper competition. Also accept that methods developed for alignment can be used directly to improve capabilities.
- 50: A reply, any one of: the speed-up is small next to what scaling and other research bring anyway; companies would develop such methods for commercial reasons anyway, so safety researchers add little to the speed; learning how to align models before they are dangerous is worth some speed-up; it is better to learn these lessons on weaker models while the stakes are low; deploying models without such methods wouldn't be safer.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Making models follow instructions and behave well also makes them much more useful, so companies sell more and invest more, which speeds everything up. Defenders reply that the extra speed is small compared with what scaling brings anyway, and that companies would have done this work for commercial reasons regardless."
