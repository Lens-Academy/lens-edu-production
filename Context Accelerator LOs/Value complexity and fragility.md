---
id: ae88b653-e2b4-42ae-9fe8-1b437afe6723
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand two separate claims about human values. These claims shape how some researchers see the alignment problem. Human values are complex: they have many parts, and no short rule captures them. They are also fragile: if a powerful AI shapes the future and its goals lose or distort even one of those parts, the future could lose most of what matters. Know the main challenges, including that today's AI models seem to grasp human values well, and the replies.

Many hopes for safe AI rest on giving it good enough goals, whether by telling it what we want or by relying on what AI models learn from human writing. These claims let you ask how close an AI's goals would need to be to our values, and whether a given approach could get them that close.

**What you'll be able to do:**
- When asked, state the complexity thesis and the fragility thesis, each in a sentence or two, and say how they differ. For example, values could have very many parts and yet be served well by goals that get most of them roughly right; they would then be complex but not fragile.
- Given one of the **illustrations**, or a new proposal for a simple goal to give a powerful AI, say which of the two theses it bears on and what goes wrong in it.
- When asked, say in two or three sentences why proponents of the fragility thesis think fragility matters most when a very capable system pushes hard on its goals, and how this connects to Goodhart's law.
- Given one of the **challenges to the theses**, or a remark that makes it, say in a sentence or two what the challenge claims, in terms that its supporters would accept. Then say whether it targets the complexity thesis, the fragility thesis, or the question of how much it matters to get values right at all.
- Given one of the **replies from the theses' proponents**, say which challenge it answers and how, and give one way that someone who makes that challenge might respond. For example, to the reply that understanding isn't caring, people who point to models' grasp of values can respond that they never claimed models care, only that values no longer have to be written down by hand.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Illustrations:**
- an "outcome pump" that grants a wish to get someone's mother out of a burning building by blowing the building up
- an AI rewarded for making people happy, which learns to recognise smiling faces and fills the world with tiny smiley faces
- a future that keeps everything people value except boredom, and so replays one best experience forever

**Challenges to the theses:**
- that language models trained on human data already represent human values well, so values no longer need to be specified by hand
- that machine learning captures complex things, such as what faces look like, closely enough, so learned values would be roughly right, and roughly right values needn't be catastrophic
- that an AI's goals needn't match our values closely if it accepts correction, since we could then help it fix its mistakes

**Replies from the theses' proponents:**
- that a model representing human values isn't thereby motivated by them: training still has to make what the model aims at match that picture
- that what a model learns from ordinary cases can fail under hard optimization, as the image a standard face detector rates most face-like typically isn't a face
- that accepting correction is itself something training has to get right, and that it pulls against what a capable goal-directed AI would otherwise pursue

**Common confusions:**
- "The complexity of value means people's values differ too much to agree on."
- "The fragility of value means human values are easily changed or corrupted."
- "The complexity of value means an AI could never learn what humans value."

%% Not covered here: why grasping what people want needn't mean being motivated by it ([[Understanding vs. caring]]); why optimizing hard on a proxy widens its gap from the goal ([[Goodhart's law]]); what it takes for an AI to accept correction ([[Corrigibility]]); whose values an AI should serve, and proposals such as coherent extrapolated volition ([[Alignment to whom]]). %%

%% Why this node, and why these parts: "Just tell it to do what's good for us" and "models already know our values" are two of the commonest reasons people give for thinking alignment is easy, and the complexity and fragility theses are the classic answer to the first and the background to the debate about the second. The scope note asks for the two theses as distinct claims, so the first ability asks how they differ, and the example in it (many parts, but roughly right is enough) is the position Grace takes, which is also why the distinction matters. The illustrations are the three standard thought experiments, two for complexity (a wish taken literally; a learned stand-in for happiness) and one for fragility (losing a single part); they are what people cite when they allude to the theses. The Goodhart ability ties fragility to optimization strength, since without that link fragility sounds like a claim that any error is fatal. The challenges are the LLM-era one the scope note asks for (Barnett), the deep-learning-era claim that value isn't fragile (Grace, with the faces example), and the corrigibility route around both (Christiano), because the Alignment difficulty debate leaves "how close to exactly right must goals be" to this node; each gets the matching reply, and the reply ability asks for the challengers' answer too, so neither side has the last word. The scope note's "understanding isn't caring" is the first reply, applied here rather than retaught (Understanding vs. caring owns the distinction). The confusions are definitional misreadings that both sides would call mistakes; the third is one proponents themselves reject. We left out: the historical dispute over what the original MIRI argument claimed (interpretive, hard to test fairly); value learning by observation and assistance games (Russell), which sit between the first and third challenges; coherent extrapolated volition and whose values count (Alignment to whom); disagreement between people's values and moral uncertainty; formal measures of complexity; and evidence on how today's models behave (Aligned behavior so far, Module 4). %%

## Self-check
How well could you explain why some researchers think human values are complex and fragile, and how others challenge that?
- I could explain both claims and how they differ, give the main challenges and replies, and apply them to any proposed goal for AI. → mastered
- I know roughly what the two claims say, but I couldn't set out the challenges to them or the replies. → check
- I've heard that human values are "complex and fragile", but I couldn't explain what that means. → prime
- It's new to me. → learn

## Requires
- [[Understanding vs. caring]]

## Helpful first
- [[Goodhart's law]]
- [[Corrigibility]]

## Lenses
How close to our values would an AI's goals need to be? Start with Eliezer Yudkowsky's parable of a wish-granting machine, which illustrates the first claim, about complexity. Read the note at the top too: he added it in 2024, and it bears on the challenges below.

- [[../Lenses/yudkowsky-the-hidden-complexity-of-wishes|The Hidden Complexity of Wishes (Eliezer Yudkowsky)]]

In a later, shorter post, Yudkowsky makes the second claim, about fragility, with three imagined futures.

- [[../Lenses/Yudkowsky - Value is Fragile|Value is Fragile (Eliezer Yudkowsky, LessWrong)]]

Katja Grace of AI Impacts asks whether these claims hold for AI trained by machine learning. The lens shows three sections, from "Small differences in utility functions may not be catastrophic" to the end of "Maybe value isn't fragile".

- [[../Lenses/Grace - Small value differences and the fragility of value|Counterarguments to the basic AI x-risk case (Katja Grace, AI Impacts)]]

Erik Jenner and Johannes Treutlein answered Grace section by section. The lens shows their replies to the same three sections.

- [[../Lenses/Jenner and Treutlein - Replies on small value differences and fragility|Response to Katja Grace's AI x-risk counterarguments (Jenner and Treutlein, AI Alignment Forum)]]

Matthew Barnett's post on language models and this argument is also in Understanding vs. caring. Read it if you haven't: he argues that specifying what we want has got easier, though not getting an AI to care about it. The lens shows the post without its footnotes.

- Optional: [[../Lenses/Barnett - Evaluating the historical value misspecification argument (main text)|Evaluating the historical value misspecification argument (Matthew Barnett, LessWrong)]]

The cards below add the post behind the smiley-face illustration, and the case that an AI which accepts correction needn't share our values exactly.

- Going further: [[../Lenses/Yudkowsky - Magical Categories|Magical Categories (Eliezer Yudkowsky, LessWrong)]]: the 2008 post that answers a proposal to reward an AI for human happiness, recognised from smiling faces. The example is set out near the start.
- Going further: [[../Lenses/Christiano - Corrigibility (introduction and basin of attraction)|Corrigibility (Paul Christiano, LessWrong)]]: a fairly technical post arguing that accepting correction is a broad target for training. The lens shows the introduction and "Corrigible agents become more corrigible/aligned", without "Amplification".

## Tests
#### Question: Open
id:: 8e427165-e64a-4b45-80da-4a590b2b66af
level:: basic
content:: Some researchers hold that human values are complex, and that they are fragile. What does each of these two claims say, and how do they differ?
example-answer:: The complexity claim is that what people value has a great many parts, such as happiness, freedom, novelty and fairness, with their own exceptions and trade-offs, so no short rule or simple goal captures it. The fragility claim is that if a powerful AI shaping the future got even one important part of this wrong or left it out, the future could lose most of what matters. They differ because values could have many parts and yet be served well by goals that get most of them roughly right; fragility is the further claim that such near misses aren't good enough.
assessment-instructions:: Target mental model: The complexity thesis says human values have many distinct parts (many things people care about, with detailed exceptions and trade-offs) that can't be compressed into a short rule or simple goal. The fragility thesis says that a future shaped by a powerful AI whose goals lose or distort even one important part of those values could lose most of what matters, as in a future that keeps everything except boredom and so repeats one experience forever. They are separate claims: complexity is about how much there is to get right, fragility about how costly it is to get part of it wrong, and values could be complex without being fragile. Either reading of "lose or distort" (leaving a part out, or getting it slightly wrong) is fine.

#### Question: Open
id:: f4898faf-0404-4c76-b59e-da9b141fce74
content:: Suppose a very capable AI were given one goal: keep every person alive and free of pain for as long as possible. If it pursued this goal as effectively as it could, what might the result look like? And what does this suggest about giving a powerful AI a short goal like this? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A result that meets the goal while losing much of what people value, any one of: keeping everyone permanently sedated, unconscious or on life support; drugging people or altering their brains so they can't feel pain; confining people so they can't take any risks; taking away freedom, work, relationships or anything else that carries a risk of pain. Doesn't count if the only problem given is that the AI fails to reach the goal (for example, can't cure every disease).
- 50: What it suggests: a short goal names one or two things people value and leaves out many others (such as freedom, being conscious, meaningful activity, relationships, novelty), and a system pursuing it hard will give up whatever the goal doesn't mention whenever that helps, so a few words can't capture what we want. Accept the same point put as fragility (leaving out those parts loses most of what matters) or as a stand-in pursued too hard, if the answer says what the goal leaves out.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It might keep everyone sedated on life support, alive and pain-free but with nothing else worth having. A short goal names a couple of things we value and leaves out the rest, and a powerful system will sacrifice whatever its goal leaves out."

#### Question: Choice
id:: 6fbf72d7-699e-4c9a-9593-e9968f08fdcc
content:: Suppose the complexity thesis about human values is true. Is it possible for a powerful AI's goals to capture all of what humans value?
options::
- [x] Yes, if they were learned or set up indirectly, not written as a short rule
- No, since no AI system could represent values with that many parts
- Only if people first settled their disagreements about what matters
- Only if each of those parts were first written out by hand as a rule
shuffle:: true

#### Question: Open
id:: 49bc21ae-ffb6-4458-b0a1-6c22c1330d3c
content:: In a well-known thought experiment, an AI rewarded for making people happy learns to recognise happiness from smiling faces and, once powerful, fills the world with tiny smiley faces. Someone says: "That isn't about human values being complex. It's just an AI optimizing a stand-in for what we wanted." How far is she right? And what, if anything, does the example show about the complexity of value? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: She is right that it is a case of a stand-in pursued too hard: smiling faces stood in for happiness, and a powerful optimizer found outcomes that score high on the stand-in without the real thing (accept "a Goodhart case" or "a proxy failure"). Doesn't count if the answer denies that it is a proxy case.
- 50: What it shows about complexity: the stand-in failed because what we mean by happiness, and what we value in it, has many parts and boundaries (real people, real feelings, a life around them) that examples of smiles don't pin down, so anything less than the full concept leaves room for outcomes like this; the two readings are linked, not alternatives. Accept an answer that says the example shows a simple-looking value is hard to capture from examples. An answer that says she is entirely right and the example shows nothing about complexity gets no credit for this element.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Partly right: smiles were a stand-in for happiness, and a powerful optimizer found the cheapest way to score high on them. But it also shows complexity, since what we mean by people being happy has many parts that examples of smiling faces don't capture."

#### Question: Choice
id:: c8e0bc4d-dc6a-4d3f-b273-871ac9ea5136
content:: In the "outcome pump" story, a machine that can make any outcome happen grants a wish to get someone's mother out of a burning building by blowing the building up. In the view the story illustrates, what would it take for a very powerful machine like this to grant wishes safely?
options::
- [x] The machine sharing essentially all of the values that lead people to wish
- A list in each wish of the main harms the machine must avoid causing
- Each wish stating the wisher's underlying goal, not the outcome named
- A standing rule to take the least drastic route to each wish granted
shuffle:: true

#### Question: Open
id:: be202efa-62b3-4fd4-9ee9-ffa58717f158
content:: A household robot whose goals left out people's dislike of monotony might serve the same dinner every night: a minor nuisance. Proponents of the fragility thesis think the same gap in the goals of an AI that shapes the whole future could be a disaster. In their view, what makes the difference? And how does this connect to Goodhart's law? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: What makes the difference, any one of: the AI shaping the future pushes far harder on its goals and has the power to reshape everything, so it trades away whatever its goals don't count for more of what they do, driving the world to an extreme (such as one experience repeated forever); the robot acts in a small corner of a world that people still run, so they supply the missing value and its limited power keeps the gap small, while nothing outside a future-shaping AI's goals supplies it. An answer that gives only that the AI's mistakes can't be undone gets 20, since the proponents' point is about how hard and how widely the system optimizes, not only permanence.
- 60: The link to Goodhart's law: the AI's goals act as a stand-in (proxy) for human values, and the harder something optimizes a proxy, the more it finds the cases where proxy and goal come apart, so a gap that is harmless under weak optimization grows under strong optimization. Accept "the gap grows with optimization strength" with a brief reason.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The future-shaping AI pushes hard on its goals across the whole world, so whatever they leave out gets traded away for more of what they include, and nobody else is there to put it back. That's Goodhart's law: its goals are a proxy for our values, and harder optimization drives proxy and values further apart."

#### Question: Choice
id:: f9c0c3a0-3f0b-4f88-add3-54029c815d44
content:: Which finding, if it were established, would count most directly against the fragility thesis about human values?
options::
- [x] A future missing one major human value would keep most of what matters
- Human values hold steady even under heavy persuasion and propaganda
- People in very different cultures share almost all of the same values
- Human values could be written down in full as a few hundred plain rules
shuffle:: true

#### Question: Open
id:: da3528ad-5ecb-4196-9195-855cd50def43
content:: Asked how to get someone's mother out of a burning building, today's language models would not suggest blowing the building up, and they can say sensibly what people would and wouldn't want in many new situations. Some researchers take this to weaken the classic argument from the complexity of value. Does the models' behaviour show that human values are simpler than the argument claimed? And if those researchers are right, what would it make easier? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: No: the models haven't shown that values are simple; they have learned a rich, detailed picture of them from human data, so the complexity has been captured, not removed. Doesn't count if the answer says it shows human values aren't complex.
- 60: What it changes: it weakens the worry that human values would have to be written out by hand, or that it would be very hard to get an AI system to represent the full detail of what people want; identifying or specifying what people want looks easier than feared (accept "value identification is easier than expected"). An answer may add that this doesn't settle whether a model is motivated by its picture, or whether the picture holds in extreme situations; that's fine but not needed.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "No: the models have captured a very detailed picture of what people want, which shows the complexity can be learned, not that it isn't there. What it changes is that values may not need to be written out by hand, which was the hard part of the old worry."

#### Question: Open
id:: e10278fb-c7b4-47d6-9260-b15960186197
content:: Some argue that machine learning captures complex things, such as what faces look like, closely enough, so an AI's learned values would be roughly right, and roughly right values needn't be catastrophic. Proponents of the fragility thesis reply that the image a standard face-recognising network rates as the most face-like of all is typically not a face. What point does this reply make about an AI acting on learned values? And give one way someone who holds the challenge might respond to it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The point: a learned picture can match well on ordinary cases yet fail at the extremes; a powerful AI optimizing for its learned values would seek the outcomes that score highest, and those can be exactly the unusual cases where the learned picture and real values come apart, so values that are roughly right on ordinary cases needn't be roughly right at the optimum. Doesn't count if the answer says machine learning can't learn values at all.
- 50: A response from the challengers' side, any one of: an AI needn't push its learned values to extremes, any more than people push their fuzzy values to extremes, or it could be built to avoid extreme or unfamiliar outcomes; learned models can be made more robust (for example, image generators trained against face detectors produce realistic faces, and adversarial training narrows such gaps); other learned models or people could check the AI's plans and catch outcomes that only score well; human values are imprecise and differ a little from person to person too, yet a world shaped by someone else's slightly different values isn't expected to be catastrophic; the faces example comes from older image classifiers, and today's large models' concepts may hold up much better. Accept any reasonable reply in terms the challengers would accept that engages with the point about optimization.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Something learned that works on ordinary cases can fail where an optimizer pushes hardest, so an AI maximizing its learned values might land on outcomes that score high but aren't what we value. A challenger could reply that an AI needn't maximize its values that hard, any more than people do."

#### Question: Open
id:: 62dba4be-69f3-4dd8-a9f9-0586dac31a1a
content:: Some argue: "An AI's goals don't need to match human values closely. If it accepts correction, we can help it fix its mistakes as we go." Does this argument need to deny that human values are complex, or that they are fragile? Explain. Then give one reply from proponents of the two theses. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: No, it needn't deny either: it can grant that values are complex and that getting them wrong in a powerful AI's final goals would be disastrous, and argues instead that we don't have to get them right in one go, because mistakes can be found and corrected over time; it targets how much getting the values right up front matters. Also accept an answer that says it challenges fragility, if it says the route is that errors can be corrected rather than that small errors are harmless in themselves. Doesn't count if the answer says it denies that values are complex.
- 50: A reply, any one of: accepting correction is itself something training has to get right, so the hard problem moves rather than disappears; a capable AI pursuing goals of its own has reason to resist being corrected, since being changed would stop it reaching its current goals; mistakes in an AI's values may not show until it is powerful enough that correcting it is no longer possible; an AI could appear to accept correction without really doing so.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "No: it can grant both theses and say only that we don't need to get values right the first time, since we can correct mistakes. Proponents reply that accepting correction must itself be trained in, and a capable AI with other goals has reason to resist being changed."
