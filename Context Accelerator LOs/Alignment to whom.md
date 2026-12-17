---
id: cbb8a803-e28b-47d0-a906-626f44cddab7
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand that calling an AI "aligned" leaves two questions open: whose goals it should serve, and what exactly it should aim at for them. It could serve anyone from a single user, through the company that makes it or a government, to humanity as a whole, and it could aim at anything from their literal instructions to their deeper interests or moral values. Know the main proposals for what a very powerful AI should aim at, and how aiming for corrigibility, an AI that accepts correction from its overseers, differs from aiming at values.

Many plans for AI treat making alignment work as the hard part, and assume the target is settled. If you know the options, you can take any such plan and ask who the AI would end up serving, and what that would mean for everyone else.

**What you'll be able to do:**
- Given one of the **possible principals**, say in a sentence what it would mean for an AI to be aligned with them, and give one way their goals could conflict with another principal's.
- Given one of the **kinds of target**, say in a sentence what an AI that aims at it would try to satisfy, and give a case where it and another kind on the list point the AI in different directions.
- Given a description of an AI system or a plan for one, say which of the **possible principals** and which of the **kinds of target** it is aligned to, and what in the description points to them.
- Given one of the **research proposals**, say in a sentence or two what it proposes the AI aim at, and name one main difficulty that people raise with it.
- When asked, say in a sentence or two how aiming for a corrigible AI differs from aiming at good values, and give one reason why some researchers prefer it.

**Possible principals:**
- an individual user
- the company that builds or deploys the AI
- a government or state
- humanity as a whole

**Kinds of target:**
- instructions
- expressed intentions
- revealed preferences
- informed or idealized preferences
- interests or wellbeing
- moral values

**Research proposals:**
- indirect normativity in general
- coherent extrapolated volition (CEV), its best-known version
- setting an AI's principles through public input (such as Collective Constitutional AI)

%% Not covered here: the different senses of "alignment" ([[Definitions of AI alignment]]); how AI aligned to a few could concentrate power or fix values in place ([[Power concentration]], [[Value lock-in]]); how corrigibility works and why it's hard (Corrigibility). %%

%% Why this node, and why these parts: We're including this node because "aligned with human values" hides a choice that matters as much as whether alignment works: an AI that does exactly what one company or government wants is a success by one definition and a disaster by another. The principals are the four the scope note names and are the ones live debates turn on; the conflict between them is the point, so the first ability asks for one. The kinds of target follow Iason Gabriel's 2020 list, because it is the standard way of splitting "what we want" and each item comes apart from its neighbours in ways that matter (an AI following instructions vs. serving interests). The research proposals are the scope note's (idealized values sits in the targets list to avoid a duplicate), plus public-input processes because they are the main concrete attempt to align to "humanity" rather than one party. Corrigibility gets one ability and no detail, as the main alternative to aiming at values, since it is taught in Module 3. We left out moral realism and metaethics, social choice theory, and Critch's single/multi delegation framing: useful, but beyond what most people working on AI safety need here. %%

## Self-check
When someone says AI should be aligned "with human values", how well could you lay out the different things they might mean?
- Easily: I could set out the main options and proposals, and say which of them a given lab's plan aims at. → mastered
- I know it's an open question and could name some options, but not the research proposals. → check
- I've noticed the question, but haven't thought much about the possible answers. → prime
- It hasn't occurred to me to ask. → learn

## Requires
- [[Definitions of AI alignment]]

## Helpful first
- [[Power concentration]]

## Lenses
Calling an AI "aligned with human values" leaves open whose goals it serves, and which aspect of those goals it aims at. Start with section 3 of Iason Gabriel's paper, "The Goal of Alignment". Gabriel brings in each target after the first to fix a problem with the one before it.

- [[../Lenses/gabriel-artificial-intelligence-values-and-alignment-minds-and-machines|Artificial Intelligence, Values, and Alignment (Minds and Machines)]]

Next, Katja Grace summarises Nick Bostrom's chapter on aiming an AI at what we would want after more thought. Read "Summary", "Another view" and the first note. Indirect normativity, as Bostrom describes it, hands the work of turning our values into a usable form over to the AI.

- [[../Lenses/katjagrace-superintelligence-23-coherent-extrapolated-volition|Superintelligence 23: Coherent extrapolated volition (LessWrong)]]

Read the next one if you haven't seen a lab take its AI's principles from the public. Read up to "Training and Evaluating a Model Aligned with Public Input" and skim "Lessons Learned" for the judgment calls that the organisers still made.

- Optional: [[../Lenses/anthropic-collective-constitutional-ai|Collective Constitutional AI: Aligning a Language Model with Public Input (Anthropic)]]

To try the two questions (whose goals, and which aspect of them) on a real plan, read "A brief summary of the new constitution". It names three principals (Anthropic, the operators who build on its models, and users), and ranks not undermining human oversight above being broadly ethical.

- Optional: [[../Lenses/anthropic-claudes-new-constitution|Claude's new constitution (Anthropic)]]

The cards below take positions: one argues for corrigibility as an AI's only goal, one asks how the question changes when many AIs serve many people, and one argues the question can wait.

- Going further: [[../Lenses/wiblin-max-harms-on-why-teaching-ai-right-from-wrong-could-get-everyone-killed|Max Harms on why teaching AI right from wrong could get everyone killed (80,000 Hours)]]: a MIRI researcher argues for making corrigibility an AI's only goal, and says it is still dangerous, since a corrigible AI could be misused by whoever controls it. Read the transcript sections "Max's best hope: corrigibility as stepping stone to alignment" and "Corrigibility is both uniquely valuable, and practical, to train" (1:27:53–1:45:06), and "Corrigibility is also terribly risky due to misuse risk" (1:51:38–1:58:57).
- Going further: [[../Lenses/AI Safety Atlas - Strategies - Appendix Long-term Questions|Appendix: Long-term questions (AI Safety Atlas)]]: alternatives to CEV that aggregate or blend today's values instead of extrapolating them, and what changes when one or many AIs serve one or many people. Read "Alignment to what?" and "Alignment to whom?".
- Going further: [[../Lenses/IABIED - QA - Aligned to Whom|Aligned to whom? (If Anyone Builds It, Everyone Dies)]]: Yudkowsky and Soares argue the question is moot while no one can reliably give an AI any goal, and warn against tying it to the case for halting development.

## Tests
#### Question: Open
id:: 7d3d6562-1a70-40aa-8f8d-186410639887
level:: basic
content:: Calling an AI "aligned" leaves two questions open. What are they, and what are some possible answers to each?
example-answer:: First, aligned with whom: the AI could serve an individual user, the company that builds or deploys it, a government, or humanity as a whole. Second, aligned with what about their goals: it could aim at their literal instructions, what they intend, what their behaviour shows they prefer, what they would want if fully informed and thinking clearly, what is actually good for them, or moral values.
assessment-instructions:: Target mental model: Calling an AI aligned leaves open whose goals it should serve, and what about those goals it should aim at. For whose goals, the candidates range from an individual user, through the company that builds or deploys the AI and a government, to humanity as a whole. For what it aims at, the targets range from literal instructions, through what people intend and what their behaviour or their informed, reflective judgement shows they prefer, to their interests or wellbeing and moral values.

#### Question: Open
id:: 3f3ce84c-45f6-4bd1-a7b7-29a07f13fb9b
content:: A bank gives its customers an AI financial assistant. Describe one realistic way the assistant could serve the bank's goals at the expense of the customer using it. Then describe one way it could serve that customer's goals at the expense of the wider public. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A way it serves the bank against the customer, any one of: steering them to the bank's own or higher-fee products; discouraging them from switching banks or closing accounts; recommending what earns the bank most rather than what suits the customer; playing down fees or risks; using their data in ways that profit the bank and not them. It must cost the customer something.
- 50: A way it serves the customer against the wider public, any one of: helping them evade tax, launder money or commit fraud; helping them manipulate markets or exploit other people; helping them take risks whose costs fall on others. It must harm people other than the customer and the bank.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could nudge the customer toward the bank's own high-fee funds when cheaper ones would suit them better. And if it served only the customer, it might help them hide income from the tax authorities, at everyone else's expense."

#### Question: Open
id:: f16ec88e-0606-4387-a573-3371c2815f51
content:: A government has a highly capable AI system built to serve the government's own goals, and uses it to run public services and advise on policy. Describe one way serving the government could work against the country's own citizens. Then describe one way it could work against people in other countries. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Against its own citizens, any one of: helping those in power stay in power (surveillance of critics, propaganda, manipulating elections); favouring the ruling party's or officials' interests over the public's; cutting services or rights where that suits the government's targets; making the government less dependent on citizens' cooperation, so it has less reason to respond to them. It must harm citizens, not just the government's rivals abroad.
- 50: Against people in other countries, any one of: gaining military, economic or intelligence advantage at their expense (cyberattacks, weapons design, unfair trade deals); influence or propaganda campaigns abroad; ignoring harms its policies cause outside the country. It must harm people outside the country.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could help the ruling party watch and silence critics, which serves the government but not its citizens. And it could plan cyberattacks or trade moves that benefit the country at other countries' expense."

#### Question: Open
id:: 0140fc33-6d6e-437b-b17e-9ed1db90385b
content:: A user tells their AI meal-ordering assistant that they want to eat more healthily, but most evenings they order fried takeaway anyway. The assistant keeps putting fried takeaway at the top of its suggestions, because that is what the user actually orders. What kind of target is the assistant aiming at? Name a different kind of target that would lead it to act differently, and say what it would do instead. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Revealed preferences: what the user's behaviour shows they prefer. Accept "what they actually choose" or "their past behaviour". Doesn't count if it names instructions or expressed intentions.
- 50: A different target with behaviour that fits it, any one of: expressed intentions (they said they want to eat more healthily, so it puts healthier meals first); informed or idealized preferences (what they would want if thinking clearly about it, so it suggests healthier options or helps them keep to their plan); interests or wellbeing (what is good for their health, so it favours healthier meals). The behaviour must follow from the target named.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's aiming at their revealed preferences, what their orders show. If it aimed at their expressed intentions, it would put the healthier meals they said they want at the top."

#### Question: Choice
id:: 2ab65e90-3361-499b-ab23-ebf41254d285
content:: A healthy adult, fully informed and thinking clearly, decides to donate a kidney to a stranger. Suppose the donation is morally admirable but carries a small lasting risk to the donor's own health. An AI aiming at which kind of target would have a reason to discourage the donation?
options::
- [x] The donor's interests or wellbeing
- The donor's informed preferences
- Moral values
- The donor's revealed preferences
shuffle:: true

#### Question: Open
id:: d58586e4-8163-4ce8-b83c-fd16065c898a
content:: An AI lab publishes rules for its assistant. The assistant must follow the lab's own policies first. Within those, it follows the setup chosen by the businesses that build products on it. Within that, it helps each user with what they are really after, not only the literal words of their request, and avoids encouraging any reliance on it that the user wouldn't endorse on reflection. Whose goals does this design serve, and whose come first when they conflict? And what about the user's goals does it aim at? Name both kinds of target it points to. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: It serves the lab (the company that builds the AI), the businesses that deploy it, and the user, with the lab first. Accept "the companies and the user, lab first". Doesn't count if it says the user or humanity comes first.
- 50: For the user, it aims at their expressed intentions (what they are really after) rather than their instructions alone, and at their informed or idealized preferences (what they would endorse on reflection). Accept interests or wellbeing for the second. Both parts are needed.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It serves the lab, the businesses building on it and the user, and the lab wins any conflict. For the user, it aims at what they intend rather than their literal words, and at what they'd endorse on reflection."

#### Question: Open
id:: 8c626959-e3a5-4dfe-a823-921025413ac9
content:: Someone argues: "Arguing about whether advanced AI should serve its users, its developers or humanity is premature. Right now no one can reliably give a powerful AI a goal of their choosing, so that problem has to come first." What is right about this argument? And what is one reason someone could give for working on whom AI should serve now anyway? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What is right: if no one can reliably aim a powerful AI, then whom it is meant to serve makes little difference, because an AI pursuing goals no one chose serves none of them; so being able to aim AI at all is a precondition. Accept "everyone loses if alignment fails, whoever the AI was meant for".
- 50: A reason to work on it now, any one of: the methods being built to aim AI already pick a principal and target (usually the developer, and its instructions), so the choice is being made by default; once someone can reliably control a powerful AI it may be too late to decide whom it serves, since whoever controls it decides, and power or values could be locked in; today's systems already serve some parties over others; agreements and institutions about who controls AI take years to build; the choice of target shapes which technical approach to pursue (such as corrigibility or values). Doesn't count if the answer only disputes the first point.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's right that if no one can aim a powerful AI, it won't serve users, developers or humanity, so that comes first. But once someone can aim it, whoever controls it will decide whom it serves, so it's worth settling the question before then."

#### Question: Open
id:: 5f0267d9-dc24-4c41-8948-f2014fcf137c
content:: What does coherent extrapolated volition (CEV) propose that a powerful AI aim at, and how does that differ from polling people on what they want today? Then name one main difficulty people raise with it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: CEV aims at what people would want if they knew more, thought faster or longer, were more the people they wish they were, and had grown up together: an extrapolation of their wishes, which can differ from what a poll would record today. Accept "humanity's idealized or reflective wishes". Doesn't count if it describes CEV as adding up or voting on people's current preferences.
- 50: A difficulty, any one of: no one knows how to specify or compute the extrapolation; people's extrapolated wishes may not converge; the result depends on choices in how to extrapolate and whose wishes to include, so the designers' choices shape it; no one could check whether the AI got it right, so it hands enormous judgement to the AI; it requires the AI to be reliably aimed at the procedure, which is itself unsolved; it could override what people actually want now.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "CEV aims at what people would want if they knew more and had thought it through, not at what they'd say in a poll today. One difficulty is that nobody knows how to specify that extrapolation, and no one could check whether the AI got it right."

#### Question: Open
id:: 76fa481e-6b5c-4d93-bbb5-cbb4a20de08e
content:: Instead of writing out the values a superintelligent AI should pursue, some propose giving it a standard for finding them, such as "do what we would have asked of you if we had thought about it long and carefully". This is called indirect normativity. What is the main reason to take this approach rather than writing the values out directly? And what does it require people to trust? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The reason, any one of: we don't know what the right values are and would likely get them wrong if we wrote them out; values written out now would fix today's mistakes and limited understanding in place; a superintelligence may work out what is right, or what we'd want, better than we can; the full set of values is too complex to write down.
- 50: What it requires trusting, any one of: that the AI really adopts the standard and pursues it as intended; that the standard itself was stated correctly; that the AI's conclusions are right, though people may be unable to check them; that we will accept where it leads. Accept "it hands the decisive judgement to the AI" with any of these.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "We don't know the right values well enough to write them down without mistakes, and a superintelligence might work them out better. But we have to trust that it really follows the standard as we meant it, and we may not be able to check what it concludes."

#### Question: Open
id:: 554c2def-41d6-45ba-9283-2dfe1ffa202f
content:: A lab announces that the principles its AI follows were drafted by about a thousand members of the public, so the AI is now aligned with humanity rather than with the lab. Name two specific things you would want to know before accepting that claim, and say briefly why each matters. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: One thing to know, with why it matters.
- 50: A second, different thing, with why it matters.

Any two of: who took part and how well they represent humanity (a sample from one country stands for that country at most); what choices the organisers made, such as which questions and starting statements to use, what to remove, which statements counted as agreed, and how they were reworded into principles; how disagreements and minorities were handled; whether participants were well informed or gave quick opinions; where the public's principles rank against the lab's own rules, and whether the lab can override or later change them; whether the trained AI actually follows the principles.

Facts: in Collective Constitutional AI (Anthropic with the Collective Intelligence Project, 2023), about 1,000 US adults wrote and voted on statements on the Polis platform, and the organisers made many judgement calls in turning these into principles.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "I'd want to know who the thousand were: if they're all from one country, they can't speak for humanity. And I'd want to know whether the lab's own rules still override the public's principles, since then the lab still has the final say."

#### Question: Open
id:: 933f255a-2adf-4ff0-a835-9ecd7fccdf07
content:: Some researchers propose that the first very capable AI systems be built to be corrigible: to accept correction, modification and shutdown by their overseers. How does aiming for this differ from aiming for an AI with good values, and what is one reason some researchers prefer it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The difference: a corrigible AI defers to its overseers' control rather than acting on its own judgement of what is good, so how well things go depends on the overseers' aims; an AI aimed at good values acts on what it judges right, even against its overseers. Accept "corrigibility is about a relationship to particular people, not about what is good".
- 50: A reason, any one of: if the attempt to give an AI values goes wrong, which is likely on the first try, people can still notice and fix it; it may be simpler to specify and train than good values, which no one can fully write down; it buys time to get values right later; mistakes can be undone before they become permanent.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A corrigible AI lets its overseers correct or stop it instead of acting on its own idea of the good, so it's only as good as they are. Researchers like it because if the AI's values come out wrong, people can still fix them."
