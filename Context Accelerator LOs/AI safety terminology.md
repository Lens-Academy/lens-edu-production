---
id: b541fbc3-b221-46bc-9782-3cb067fa3d25
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know how the main labels for work on harms from AI differ and overlap, and which communities tend to use each. AI safety, AI alignment, AI ethics, responsible AI and AI security come from different, overlapping groups, each with its own concerns. And "AI safety" itself can mean anything from preventing a global catastrophe to stopping a chatbot from giving harmful answers.

A label on a job, a grant, a law or an organisation often doesn't tell you what the work is about. If you know who uses which term, you can read past the label, and talk with people from other communities without talking past them.

**What you'll be able to do:**
- Given one of the **terms**, say in a sentence what it usually covers and which community mainly uses it.
- Given two of the **terms**, say in a sentence or two where they overlap and how they differ.
- Given a description of a team, job, project or organisation, say which of the **terms** fits it best, and why.
- Given a remark or document that uses "AI safety", say which of the **senses of "AI safety"** it most likely means.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**The terms:**
- AI safety
- AI alignment
- AI ethics
- responsible AI
- AI security

**Senses of "AI safety":**
- preventing catastrophic or existential harm from advanced AI
- keeping AI products from producing harmful content or advice
- any work on harms from AI, used as an umbrella term

**Common confusions:**
- "Alignment and AI safety are the same thing."
- "A team, institute or law called 'AI safety' must be about catastrophic risk."
- "AI ethics and responsible AI are just other names for AI safety."
- "AI security is just ordinary cybersecurity."

%% Not covered here: the senses of "alignment" itself ([[Definitions of AI alignment]]); the camps and disagreements within AI safety ([[Schools of thought]]); the levers that governments and companies use ([[AI governance]]). %%

%% Why this node, and why these parts: We're including this node because newcomers meet these labels everywhere (job ads, grant calls, institute names, company teams) and often can't tell whether two of them name the same work, which causes confusion and talking past each other between communities. The five terms are the ones the scope note names and the ones in common use; we left out rarer coinages such as "notkilleveryoneism" and "trustworthy AI". The senses of "AI safety" get their own list because the word's drift, from catastrophic risk to content moderation and general harms, is the confusion people most often hit, and it's why a label alone doesn't tell you what a team does. The confusions are the common ways people collapse the terms. We kept it small, at recognition level, and left the senses of "alignment" to Definitions of AI alignment and the camps within AI safety to Schools of thought. We avoided taking sides on whether the safety and ethics communities should cooperate or compete for attention, which is contested. %%

## Self-check
When a team, job or organisation is described as working on "AI safety", "AI ethics" or "responsible AI", how well can you tell what it likely works on?
- Easily: I could say who uses each term, where they overlap, and when a label is likely to mislead. → mastered
- I know roughly what each term means, but not who uses which or where they differ. → check
- I've seen the terms, but they blur together for me. → prime
- I've mostly treated them as the same thing. → learn

## Requires

## Helpful first
- [[AI alignment]]
- [[Existential risk]]

## Lenses
These five labels are often treated as one, but each tends to come from a different group with different worries. Start with short definitions from the AI Safety Atlas, a textbook written within the AI safety community. Notice where it puts alignment relative to safety, and how it sets ethics apart. You can skip the collapsed box on alignment.

- [[../Lenses/AI Safety Atlas - Strategies - Definitions|Definitions (AI Safety Atlas)]]

The Atlas uses "AI safety" in a broad sense. Next, in a March 2024 piece, Semafor's technology editor describes how the term spread from extinction risk to cover bias, privacy and chatbot guardrails. Look for which people want which sense of the term, and why.

- [[../Lenses/albergotti-the-risks-of-expanding-the-definition-of-ai-safety|The risks of expanding the definition of 'AI safety' (Semafor)]]

If "AI security" is unfamiliar, read the UK government's February 2025 announcement renaming its AI Safety Institute. Notice which risks the renamed institute covers and which it leaves aside.

- Optional: [[../Lenses/technology-tackling-ai-security-risks-to-unleash-growth-and-deliver-plan-for-change|Tackling AI security risks (GOV.UK)]]

Companies and governments often prefer "responsible AI". In this short letter, Andrew Ng, an AI researcher who rejects the "AI safety" framing, argues for that term. Read it if you're unsure how the terms differ. Notice where he places responsibility for harm.

- Optional: [[../Lenses/deeplearning-ai-the-difference-between-ai-safety-and-responsible-ai|The Difference Between AI Safety and Responsible AI (The Batch)]]

None of these labels has fixed edges, so look past the name to the work. The cards below go further into safety versus security, and into how broad "AI safety" should be.

- Going further: [[../Lenses/lin-ai-safety-vs-ai-security-demystifying-the-distinction-and-boundaries|AI Safety vs. AI Security: Demystifying the Distinction and Boundaries (arXiv)]]: three computer scientists separate accidental failures (safety) from deliberate attacks such as data poisoning, model theft and prompt injection (security), and show how each can lead to the other. Read sections 1, 3 and 4; somewhat technical.
- Going further: [[../Lenses/nevo-securing-ai-model-weights-preventing-theft-and-misuse-of-frontier-models|Securing AI Model Weights (RAND)]]: the roughly 38 ways attackers could steal a frontier model's weights, why defending against nation states needs far stronger security than against criminals, and five proposed security levels. Read only the "Summary" and "Recommendations".
- Going further: [[../Lenses/harding-what-is-ai-safety-what-do-we-want-it-to-be|What Is AI Safety? What Do We Want It to Be? (arXiv)]]: two philosophers argue that "AI safety" should cover any work to reduce harm from AI, against the narrower sense centred on catastrophic risk. One side of a live debate. Read sections 1 and 3.1.

## Tests
#### Question: Open
id:: 302e6171-cdc6-4405-846a-290e7e226a3e
level:: basic
content:: What does each of these terms usually refer to, and which group mainly uses it: AI safety, AI alignment, AI ethics, responsible AI and AI security?
example-answer:: AI safety means preventing harm from AI, above all catastrophic harm from advanced AI for the catastrophic-risk community and frontier labs' safety teams, though governments and companies also use it for almost any AI harm; AI alignment, usually seen as one part of safety, is the mostly technical research on making AI systems pursue the goals their developers intend. AI ethics is the label of many academics and civil-society groups working on harms from AI already in use, such as bias, unfairness and lack of accountability, while responsible AI is the term companies and governments use for the principles, review processes and compliance that govern how they build and use AI. AI security is about protecting AI systems and their weights from attack, theft and misuse, and is the framing of security researchers and national-security bodies.
assessment-instructions:: Target mental model: AI safety is work to prevent harm from AI; the catastrophic-risk community and frontier labs' safety teams mainly mean preventing catastrophic harm from advanced AI, but governments and companies also use the term for any AI harm or for keeping products from giving harmful outputs. AI alignment is the narrower, mostly technical effort, led by technical researchers, to make AI systems pursue the goals their developers or users intend, and is usually treated as one part of AI safety. AI ethics is used mainly by academics and civil society working on harms from AI already in use, such as bias, unfairness, privacy and accountability; responsible AI is used mainly by companies and governments for the principles, governance and compliance that shape how AI is built and used. AI security is about protecting AI systems, including model weights, from attack, theft and misuse, and is used by security researchers and by national-security bodies, which also use it for AI as a national-security issue.

#### Question: Choice
id:: 48e2178b-78c9-4fc3-b20a-d6ef3fc8f84f
content:: In February 2025 the UK renamed its AI Safety Institute the AI Security Institute. Which kind of risk did the government say the institute would not focus on?
options::
- [x] Bias and freedom of speech
- Loss of control over advanced AI
- AI-enabled cyberattacks
- Chemical and biological weapons
shuffle:: true

#### Question: Open
id:: fc338a04-83a5-4dca-b72d-25dc094f4335
content:: A colleague says: "Keeping powerful AI models out of the hands of criminals and hostile states, for example by guarding the model weights (the learned numbers that make up the trained model) against theft and vetting who gets access, is AI safety work, even though it isn't alignment research." How far is this right? Explain in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The claim is largely right: as people working on catastrophic risk and AI labs use the term, AI safety covers preventing misuse and theft of powerful models, not only alignment. Accept a note that this work is also, or more often, called AI security, and that the two terms overlap here.
- 50: Why it isn't alignment: it doesn't concern whether the AI pursues the goals its developers intend. The danger comes from who controls the model, so even a model that does exactly what its holder wants could do great harm in the wrong hands.

Doesn't count if the answer says the claim is wrong because alignment and AI safety are the same thing, or because security work has nothing to do with safety.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right. Safety covers misuse and theft as well as alignment, though this part is often called AI security. It isn't alignment because the model's goals aren't the problem: a model that does just what its holder wants is dangerous in a criminal's hands."

#### Question: Open
id:: 5dae93f7-7184-4489-afde-626d37244c88
content:: How far is AI security the same as ordinary cybersecurity? Support your answer with one example of an attack on an AI system, and say what makes it like or unlike attacks on ordinary software. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: AI security includes ordinary cybersecurity but goes beyond it, with problems specific to AI systems. An answer that says it is no different fails this element.
- 50: An example with what makes it different. Any one of: prompt injection (instructions hidden in a web page, email or document that an AI agent reads, which the model can't reliably tell apart from its user's instructions); data poisoning or backdoors (tampered training data that makes the model misbehave on a trigger); jailbreaks (inputs that get a model past its safeguards); adversarial examples; copying a model by querying it. What makes these different: they exploit the model's learned behaviour rather than a bug in its code, so they can't simply be patched. Also accept theft of frontier model weights if the answer says how it goes beyond usual practice, such as one file being valuable enough to draw nation-state attackers and insiders, needing far stronger defences than most companies have.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It includes ordinary cybersecurity but goes further. In prompt injection, text hidden in a web page an AI agent reads can give it new orders, because the model can't reliably tell data from commands, and there's no code bug to patch."

#### Question: Choice
id:: ee9a51e5-ee8b-47b7-9174-4481fe816ec0
content:: Some companies and researchers prefer "responsible AI" to "AI safety". What shift in emphasis does that choice usually signal?
options::
- [x] From the technology as dangerous to how people build and use it
- From today's products to the risks of future, more capable systems
- From voluntary company practice to binding legal requirements
- From accidental harms to deliberate attacks by hackers or states
shuffle:: true

#### Question: Open
id:: 6ac71501-9b32-4371-a5c8-e43c9b32b4de
content:: A bank's team writes the bank's principles for using AI, runs a board that must approve each new AI tool before launch, and checks the tools against new regulations. Which of these labels is the team most likely to use for itself: AI safety, AI alignment, AI ethics, responsible AI or AI security? Say what in the description points to it. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: Responsible AI. Give 30 for AI ethics with a sensible reason, since some companies use that name for such boards.
- 40: The reason: company principles, approval processes and compliance checks are what "responsible AI" usually names; or the team governs how the company itself uses AI rather than researching harms or protecting systems from attack.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Responsible AI: it's a company team setting principles, approving tools and checking compliance, which is the governance work that label usually covers."

#### Question: Choice
id:: c0df8fa4-79cd-4fcf-a176-43db1b1df1e1
content:: The International AI Safety Report, chaired by Yoshua Bengio and backed by more than 30 countries and organisations, published its second edition in February 2026. Which sense of "AI safety" best matches the range of risks it covers?
options::
- [x] Harms of many kinds, from scams and job losses to loss of control
- Catastrophic and existential risks from the most advanced AI systems
- Harmful or offensive content produced by chatbots and image tools
- Attacks by hackers on AI systems and theft of their data
shuffle:: true

#### Question: Open
id:: 8a84c8c9-f6e1-45de-ad19-01d4c469d64d
content:: People in AI ethics and in catastrophic-risk AI safety often disagree about priorities. Name one policy both groups could support, and say what each group would want it for. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: A policy both could plausibly back. Any one of: independent audits or testing of AI systems; transparency or disclosure rules about how models are built and tested; incident reporting; whistleblower protections for AI company staff; liability for harms; limits on concentration of power in a few AI companies. Accept other policies that both could plausibly support.
- 60: What each group would want it for; both are needed. AI ethics: exposing or preventing harms from systems in use, such as bias, discrimination, privacy breaches or lack of accountability to the people affected. Catastrophic-risk AI safety: catching dangerous capabilities or catastrophic risks from advanced systems, such as help with weapons or loss of control. Give 30 if only one group's reason is given.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mandatory independent audits. Ethics researchers would want them to catch bias and hold companies to account for harm to people now; safety researchers would want them to find dangerous capabilities in frontier models before release."

#### Question: Open
id:: e1a30cb7-2a59-4345-9a63-0923f8826ccc
content:: In recent years, companies and governments have used "AI safety" much more broadly than the catastrophic-risk community once did. Give one reason some people focused on catastrophic risk worry about this broadening, and one reason others welcome it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason for worry. Any one of: the label stops signalling work on catastrophic risk, so a company or government can say it does "AI safety" while doing only content moderation or bias checks (safety-washing); attention, funding or political support move away from catastrophic risk; it becomes harder to tell what a team, law or commitment covers.
- 50: A reason to welcome it. Any one of: harms from AI lie on a continuum, and the same tools (testing, oversight, accountability) serve both current and catastrophic harms; a broad term builds a larger coalition or more political support; it avoids implying that current harms matter less; it brings ethics and safety work together.

Don't mark the answer on which side it favours.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The worry is that a company can now call content filtering 'AI safety' and look as if it's handling catastrophic risk when it isn't. Supporters say harms run on a continuum and one broad label builds a bigger coalition."
