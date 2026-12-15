---
id: d84d81d2-c59e-40a2-9af3-ec387ad799a2
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know what people mean by AI governance: the norms, rules and institutions that shape how AI is developed and used. These are set not only by governments, but also by companies and by agreements between countries. Have a rough map of the main levers, from a company's own safety policies to national law and international agreements. Be able to tell which levers reach the development of the most capable models: that is where most concern about existential risk lies.

Much of the debate about reducing AI risk is about who should act and how: whether a company's promise is enough, or whether it takes a law, or an agreement between countries. With a map of the levers, you can place a proposal or headline on it and see what it could and couldn't achieve.

**What you'll be able to do:**
- When asked, say in a sentence or two what AI governance means, including that it covers more than laws made by governments.
- Given a policy proposal, a commitment or a news item, say which of the **levers** it uses and who would have to act for it to work.
- Given one of the **levers**, say in a sentence or two how it could bear on existential risk and where it falls short, using the **questions to ask of a lever**.
- Given two of the **levers**, compare them on one of the **questions to ask of a lever**.

**The levers:**
- a company's own policies and internal oversight (such as frontier safety frameworks)
- commitments companies make to governments or to each other
- technical standards
- national laws and regulators
- liability for harms, through the courts
- government testing of models (AI safety institutes)
- control of chips and compute (compute governance, export controls)
- international agreements and institutions (summits, shared reports, treaties)

**Questions to ask of a lever:**
- Does it reach the development of the most capable models, or only how AI is used?
- Does it cover all the leading developers and countries?
- Is it binding, and can it be enforced?
- Can anyone check whether it's being followed?
- Can it keep up with fast progress?

%% Not covered here: the specific instruments in detail (Compute governance, Frontier safety frameworks, Regulatory proposals, Export controls, International AI treaty); proposals to pause or stop frontier development ([[Pause debate]]); how governance fits into end-to-end plans for getting through the transition ([[Endgame strategies]]). %%

%% Why this node, and why these parts: We're including this node because governance is one of the main ways people work on AI risk, and much of the strategy discussion in this module and later ones assumes a picture of who can act and through what. It's an overview, so that the later nodes on specific instruments have somewhere to hang. The levers run from company to international because the main debates (is self-regulation enough, can national rules work without international ones) are about moving along that range; liability and standards are in because they come up in most proposals and are easy to overlook. The questions to ask of a lever turn the list from a catalogue into something a learner can use to judge a proposal, and they're where relevance to existential risk is decided: reaching frontier development rather than applications, covering all the leading actors, enforcement, verification and keeping pace. We left out which rules are in force today (it dates fast and belongs to the policy nodes in Module 4) and any verdict on which lever is best, which is contested. %%

## Self-check
When you read about an AI policy proposal or a company's safety commitment, how well can you tell what kind of lever it is and what it could achieve?
- Easily, for most proposals: I could say where it sits among the other options and what it can and can't reach or enforce. → mastered
- I know the main kinds, such as laws, company commitments and treaties, but I'd struggle to say what a given one could achieve. → check
- I know governments and companies make rules about AI, but I couldn't sort them. → prime
- I haven't really followed how AI is governed. → learn

## Requires

## Helpful first
- [[Existential risk]]
- [[Compute]]

## Lenses
AI governance is more than laws: companies set their own safety policies, governments regulate and test models, and countries make agreements. For each lever, ask who has to act and what it can reach. Start with this section of the AI Safety Atlas, which sorts governance into company, national and international levels. Read the opening, up to "Corporate Governance", then skip to "Limitations" and read on to "How does international technology governance typically evolve?". These parts set out what each level can do that the others can't, and where each breaks down. The section's examples go up to 2025.

- [[../Lenses/AI Safety Atlas - Governance - Governance Architectures|Governance Architectures (AI Safety Atlas)]]

Many rules govern how AI is used, not how the most capable models are built. If you're unsure why that matters, read the opening of the next section, up to "Unexpected Capabilities", and then "Governance Targets". It names three properties that a good place to intervene should have.

- Optional: [[../Lenses/AI Safety Atlas - Governance - Governance Problems|Governance Problems (AI Safety Atlas)]]

A rule helps only if someone can check that it's followed and enforce it. If you're unsure what that takes, read "Ensuring Compliance" and "Limitations and Trade-Offs" in the next section. They cover the limits that apply no matter who sets the rule.

- Optional: [[../Lenses/AI Safety Atlas - Governance - Implementation|Implementation (AI Safety Atlas)]]

Three levers get little attention in these readings: the courts, control of chips, and companies' own commitments. The cards below look at each more closely.

- Going further: [[../Lenses/weil-tort-law-should-be-the-centerpiece-of-ai-governance|Tort Law Should Be the Centerpiece of AI Governance (Lawfare)]]: Gabriel Weil, a leading proponent of liability as a tool against AI risk, on how lawsuits could make developers bear the cost of the risks that they create, including through punitive damages for near misses. He also concedes limits, such as a catastrophe too large for anyone to pay for.
- Going further: [[../Lenses/AI Safety Atlas - Governance - Compute Governance|Compute Governance (AI Safety Atlas)]]: why the chip supply chain is a lever that reaches the training of frontier models, and where it breaks down, for example because of more efficient algorithms or small specialised models. Read the opening and "Limitations".
- Going further: [[../Lenses/karnofsky-if-then-commitments-for-ai-risk-reduction|If-Then Commitments for AI Risk Reduction (Carnegie)]]: Holden Karnofsky on the commitments behind companies' safety frameworks, and how they could move from voluntary promises to standards, audits and regulation. Read "Introduction", "Enforcement and Accountability" and "The Path to Robust, Enforceable If-Then Commitments".

## Tests
#### Question: Open
id:: 1d3898f9-472c-4f53-91cb-696cdd3c1abe
level:: basic
content:: What is AI governance, and who sets it?
example-answer:: AI governance is the norms, rules and institutions that shape how AI is developed and used. Governments set it through laws, regulators, courts and testing, but so do companies, through their own safety policies and the commitments they make, and countries acting together, through agreements and international institutions.
assessment-instructions:: Target mental model: AI governance means the norms, rules, policies and institutions that shape how AI is developed and used. It is not only laws made by governments: companies govern AI through their own safety policies, internal oversight and commitments; governments through laws, regulators, courts and testing of models; and countries together through international agreements and institutions. Its levers range from a single company's policy to agreements between countries.

#### Question: Open
id:: be22cdcb-7b10-4a79-95de-e34cfd9ee7c4
content:: A colleague says that laws on how AI is used, such as rules on AI in hiring decisions or a ban on deepfakes of political candidates, do little to reduce existential risk from AI. How far is that right, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says it is mostly right, with a reason: these laws govern particular applications of models that already exist, while the risks that most concern existential risk come from the most capable models themselves. Any one of: dangerous capabilities exist once a model is trained, whatever uses are allowed; a misaligned model could cause harm while used inside the company that built it, before any regulated use; a general-purpose model can be put to uses no law lists; weights can be stolen or leaked. Also accept "partly right" if it gives such a reason and adds an exception, such as use rules for the highest-stakes settings (keeping AI out of nuclear command and control or critical infrastructure), or such laws building the know-how and institutions for later rules. Doesn't count if it says laws like these substantially reduce existential risk.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: they control what a finished model is used for, but the big risks come from what the most capable models can do once they're built, including inside the lab, whatever uses the law allows."

#### Question: Open
id:: 931d8b05-9133-4113-a5f9-f4df15148c6d
content:: Leading AI companies have made safety commitments that no law enforces, such as the White House Accord on Super Intelligence that six of them signed in September 2026. How far can commitments like these constrain what the companies do? Give one way they can and one way they fall short. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: One way they can constrain, any one of: breaking a public commitment costs the company reputation and trust with the public, governments or customers; employees, board members, investors or outside auditors can hold the company to it; public commitments give outsiders something specific to check the company against; they can later be turned into standards or law; misrepresenting them could bring legal claims (for example from investors or consumers). Doesn't count if it says they have no effect at all.
- 50: One way they fall short, any one of: the company can change or drop the commitment; the company judges for itself whether it has met it; there are no penalties and no one to enforce it; competitive pressure pushes companies to weaken or ignore it; it doesn't bind companies that didn't sign. Doesn't count if it says the commitments are legally binding.

The White House Accord on Super Intelligence (29 September 2026) was signed by six leading AI companies. They committed to internal safety controls and oversight teams, independent outside auditors and an independent board committee to review results. It is not legally binding, has no penalties, requires no public disclosure of audits and gives the government no enforcement role.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They can bite through reputation: if a company publicly breaks its promise, staff, investors and governments can call it out. But nothing stops a company from quietly rewriting the commitment, and there's no penalty if it does."

#### Question: Choice
id:: 9cac7c49-20bd-4a32-8796-bb901a486e7d
content:: A recognised standards body publishes a technical standard for testing frontier AI models. Which of these would make developers legally required to follow it?
options::
- [x] A regulation that requires developers to meet the standard
- The standards body announcing that the standard is final
- Most of the leading developers adopting it of their own accord
- A government safety institute using it in its own tests of models
shuffle:: true

#### Question: Open
id:: d41fa569-567b-41b6-bc7a-6f097536ec6a
content:: Suppose a country wanted to require a government licence before anyone trains an AI model above a set size. For this to reduce existential risk, who would have to act, and what would each have to do? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Within the country: lawmakers pass the law, and a regulator grants licences, checks that unlicensed large training runs aren't happening (for example by tracking chips, data centres or compute) and enforces the rule. Accept an answer that names lawmakers and a regulator or agency doing this, in any words.
- 50: Beyond the country: the other countries where leading developers are based (at least the US and China, whichever the country isn't) would need similar rules, for example through an international agreement; or the country uses leverage such as controls on AI chips to reach developers abroad. Doesn't count if it says one country's law would be enough.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The legislature has to pass the law and a regulator has to issue licences and check data centres for unlicensed runs. And since leading developers are in both the US and China, the other would need the same rule, probably through a treaty, or the risk just moves there."

#### Question: Choice
id:: 43b3a91c-8ab2-4c68-a76c-466150983567
content:: A large market passes a law setting safety rules for any company that offers a general-purpose AI model to people there. A leading developer is based in another country and trains its models there. To what extent does the law apply to this developer?
options::
- [x] It must follow the rules if it wants to keep offering its models there
- Not at all, since the developer is based in another country
- Only once the developer's home country adopts the same rules
- Only if the developer trains its models on computers in that market
shuffle:: true

#### Question: Open
id:: a312a39d-627a-4bac-ac69-f564620e5bcd
content:: Liability means that people harmed by an AI system can sue its developer for damages. How well could the threat of being sued deter a developer from taking risks that could cause a catastrophe killing millions? Give a reason, and name one change to liability rules that would make it deter better. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Poorly, with a reason, any one of: the damages from such a catastrophe would far exceed what any company could pay, so the developer's possible loss is capped at what it has and the rest of the risk isn't priced in; after a catastrophe that large there may be no one left to sue or no working courts; courts act only after harm is done. Doesn't count if it says the threat of lawsuits deters catastrophic risks well.
- 50: A change, any one of: punitive damages for smaller harms or near misses that show the risk of a catastrophe; requiring developers to carry insurance (so insurers price the risk in advance); strict liability, so victims needn't prove negligence; making executives personally liable; liability for creating a risk, before harm is done.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not well: a disaster that size would cost far more than any company has, so it can't be made to pay for it, and the courts only act afterwards. Making developers pay extra damages for near misses would put the cost of the risk on them before a catastrophe."

#### Question: Choice
id:: 9ce0c9d0-fc7b-4d27-8113-e76e8c4aa7cf
content:: The US restricts exports of the most advanced AI chips to China, and to data centres abroad that serve Chinese companies. What do these controls require of US companies about how they train their own frontier models?
options::
- [x] Nothing: they limit who abroad can get or use the chips
- Reporting each training run above a set size to the government
- Testing each new model for dangerous abilities before release
- Staying below a cap on the compute used to train any one model
shuffle:: true

#### Question: Open
id:: 6fbe4376-091d-48c1-b6ce-aaed373b75db
content:: A company's own safety framework and a national law could both require the same safety tests before a frontier model is released. Which of the two can more easily keep up with fast AI progress, and why? And name one thing the law does that the framework can't. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The company's framework, because the company can update it quickly as new capabilities appear (and knows its own models), while a law takes a long time to pass and amend, so its tests, definitions or thresholds can go out of date. Also accept the law if the answer says it keeps up by leaving the details to a regulator or to standards that can be updated quickly. Doesn't count if it says the law keeps up more easily with no such reason.
- 50: One thing the law does, any one of: it is binding and can be enforced, with penalties; it covers every developer in the country, not one company; the company can't quietly change or drop it; it can give an outside body the job of checking that the tests are done.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The framework: the company can rewrite it in weeks when a new capability shows up, while changing a law takes years. But the law binds every developer and comes with penalties, so no company can just drop the tests."

#### Question: Open
id:: 4dc0ba0d-72f0-4bba-9504-901bf3a04978
content:: A law requires frontier AI developers to let a government institute test each new model before it is released to the public. Name two ways a model with dangerous capabilities could still cause serious harm without this law catching it. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Names two of these, or other correct ways: the model is used inside the company (for example to speed up AI research) without ever being released, so it is never tested; the tests miss the capability, because testers only find what they look for, have limited time, or the model hides its abilities (sandbagging); the developer gives the institute a different or restricted version, or controls what it can see; the weights are stolen or leaked before or without release; developers in other countries aren't covered by the law; capabilities appear after release, for example through fine-tuning or new tools. Give 50 for one.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The company could use the model internally, for its own research, without ever releasing it, so it's never tested. And the institute's tests could just miss the dangerous ability, especially if the model underperforms on purpose."

#### Question: Open
id:: b3760748-8c90-420d-bc6a-55b1d86d0056
content:: In September 2026 the US and China agreed to set up a channel for communicating about serious AI-related incidents. How could a channel like this bear on existential risk, and what does it leave untouched? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How it could help, any one of: in a crisis (for example an AI system acting out of control, or an AI-related military accident) quick contact could stop it being misread as an attack and escalating; the two countries could warn each other of dangerous incidents or warning signs; it builds trust and a basis for later agreements on limits.
- 50: What it leaves untouched, any one of: it puts no limits on developing more capable models, so the race continues; it isn't binding and nothing is enforced or checked; it acts only once an incident has happened, not to prevent the risks in development.

The channel was agreed at a Washington summit on 25 September 2026, with a bilateral dialogue on AI risks; it is crisis communication, not limits on development. On 20 November 2026 Trump said he and Xi had agreed to "some joint guardrails" on superintelligence, but no text or details had been published as of 8 December 2026. Accept answers that mention this as a stated intention.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "If an AI system did something alarming, the two governments could talk at once instead of assuming the worst and escalating. But it doesn't limit what either side builds, so the race toward more capable models carries on."
