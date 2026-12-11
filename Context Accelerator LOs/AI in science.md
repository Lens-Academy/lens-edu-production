---
id: 2175ef5c-a9b0-4bcc-bd1f-82061209b3ca
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how AI is changing scientific research, and what still limits it. Know about the main examples of what AI has done, from predicting the structure of proteins to solving major open problems in mathematics.

AI doing science is one of the main benefits people hope for, but also enables the most severe dangers. Knowing what AI can already do, and what more advanced AI could do in the future, will inform your ideas about AI's impacts, and allow you to plan for them. 

**What you'll be able to do:**
- Given one of the **examples**, say in a sentence or two what AI did, in which field, and whether it came from a specialised scientific model or a general-purpose one.
- Given one of the **dual-use cases**, say in a sentence or two what it showed AI could do, and what dangerous capability that points to.
- Given one of the **limits**, or a claim that AI will soon make science many times faster, say how that limit could slow AI's impact on research.
- When asked, give the two ways that AI's use in science matters for AI risk: it is a major benefit that gives people a reason to build advanced AI, and it is a route to dangerous capabilities.

**Examples:**
- AlphaFold's protein structure predictions (part of the 2024 Nobel Prize in Chemistry)
- AI protein design
- AI weather forecasting
- general-purpose models as research assistants and agents (searching the literature, writing code, proposing hypotheses)
- AI-proved results in mathematics, including the Lean-verified proof of the Riemann hypothesis announced in November 2026

**Dual-use cases:**
- a drug-discovery model turned to generating toxic molecules (2022)
- AI-designed virus genomes (bacteriophages, 2025)
- general-purpose models giving help with lab work

**Limits:**
- experiments in the physical world run at their own pace
- checking AI's output takes time and expertise
- little good data outside well-measured problems
- results that are overstated or don't hold up

%% Not covered here: AI speeding up AI research itself ([[Automated AI research]]); how AI could help make biological weapons, what evaluations found, and defenses (AI and biorisk); weighing AI's benefits against its risks (Benefits vs. risks). %%

%% Why this node, and why these parts: We're including this node because faster science, especially medicine, is one of the main reasons people want advanced AI, and AI for biology is also one of the clearest routes to catastrophic misuse, so learners need concrete examples of both to follow either argument. The examples are there because they're the ones people cite, and we flag specialised vs. general-purpose because general models' gains spread across fields, which matters more for risk. The dual-use cases make the misuse route concrete without going into how; the detail and the policy side belong to AI and biorisk. The limits are there so learners can answer claims that AI will transform science overnight. We left out materials discovery and drug-pipeline figures as less widely known or harder to state reliably, and AI R&D, which is its own node. %%

## Self-check
How well could you describe what AI is already doing in science, and where that could become dangerous?
- Well. I could give several examples across fields, what still limits them, and the dual-use risks. → mastered
- I know a few examples, like AlphaFold, but not the limits or the risks. → check
- I've heard AI helps science, but I couldn't give examples. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Machine learning]]

## Lenses
Start with Machines of Loving Grace, an essay in which Anthropic's CEO, Dario Amodei, presents his optimistic vision on the benefits of AI science. He argues that even very smart AI will be limited in how much it can speed up science by factors like slow experiments, missing data, complexity and human rules. Read "Basic assumptions and framework" and the first four paragraphs of "1. Biology and health".

- [[../Lenses/U5 - Optional - Machines of Loving Grace|Machines of Loving Grace]]

If you haven't followed AI's recent results in mathematics, also read the next lens, an article from Quanta Magazine. It reports on general-purpose models from OpenAI and Google DeepMind solving open problems, and on how mathematicians checked which results were genuine.

- Optional: [[../Lenses/kakaes-why-the-legendary-erd-s-problems-are-falling-to-ai|Why the Legendary Erdős Problems Are Falling to AI (Quanta Magazine)]]

The same AI tools that can be used to design medicines can also lower barriers to the creation of biological weapons. In the next lens, the AI Safety Atlas gives more examples of the dual-use nature of AI science, including a drug-discovery model redirected to propose 40,000 toxic molecules in six hours, and chatbots helping non-experts gather information that would be useful toward creating dangerous pathogens. Read the introduction and "Bio Risk" parts of the lens if these cases are new to you.

- Optional: [[../Lenses/AI Safety Atlas - Risks - Misuse Risks|Misuse Risks]]

So AI can speed up research, but it's still limited by slow experiments, missing data and human rules, and the same tools used for valuable discoveries can also help people design toxins or pathogens. The remaining lenses go into more detail about various aspects of AI science. 

- Going further: [[../Lenses/nobelprize-org-nobel-prize-in-chemistry-2024|They have revealed proteins' secrets through computing and artificial intelligence (Nobel Prize)]]: the story behind the 2024 chemistry prize, shared between AlphaFold's protein structure predictions and David Baker's computational design of new proteins.
- Going further: [[../Lenses/skuse-when-is-a-computer-verified-result-truly-called-a-mathematical-proof|When Is a Computer Verified Result Truly Called a Mathematical Proof? (IEEE Spectrum)]]: the November 2026 proof of the Riemann hypothesis by Anthropic mathematician Levent Alpöge working with Claude, how mathematicians checked its 17-million-line Lean proof in under 48 hours, and why some won't yet call it proven.
- Going further: [[../Lenses/jes-s-ai-generated-its-first-working-genome-a-tiny-bacteria-killer|AI generated its first working genome: a tiny bacteria killer (Science News)]]: Arc Institute's Evo models designing whole virus genomes, 16 of which worked against E. coli, and why the team kept human viruses out of the training data.
- Going further: [[../Lenses/graphcast-ai-model-for-faster-and-more-accurate-global-weather-forecasting|GraphCast: AI model for faster and more accurate global weather forecasting (Google DeepMind)]]: how a model that learns from four decades of past weather outperforms the leading conventional forecast and runs in under a minute. The developer's own account.
- Going further: [[../Lenses/gottweis-accelerating-scientific-breakthroughs-with-an-ai-co-scientist|Accelerating scientific breakthroughs with an AI co-scientist (Google Research)]]: agents built on Gemini that search the literature and propose and rank hypotheses; in one case they reached a lab's unpublished finding on antibiotic resistance. The developer's own account.

## Tests
#### Question: Open
id:: 1ba44463-e5c5-41ec-8f67-8b4b38e128ff
level:: basic
content:: Scientific research today uses both specialised scientific AI models and general-purpose AI models. How do they differ, and what is an example of each?
example-answer:: Specialised scientific AI models are built for one specific scientific problem—for example, AlphaFold predicting 3D protein structures or specialized AI weather-forecasting models. General-purpose AI models are built to handle a wide range of tasks across many domains, so improvements carry over across fields—for example, frontier models used as research assistants to search literature, write code, or produce Lean-verified proofs in mathematics.
assessment-instructions:: Target mental model: A specialised scientific AI model is built for a single specific scientific task, such as AlphaFold predicting protein structures, AI protein design, AI weather forecasting, or AI-designed virus genomes. A general-purpose AI model is built to handle a wide range of tasks across many domains rather than one narrow problem, so improvements in these models spread across fields. In science, general-purpose models are used for broad research work such as searching the literature, writing code, proposing hypotheses, helping with lab work, and proving results in mathematics (including the November 2026 Lean-verified proof of the Riemann hypothesis).

Facts: Recent examples taught in the live LO that are valid answers: (1) Specialised scientific AI: AlphaFold's protein structure predictions (part of the 2024 Nobel Prize in Chemistry), AI protein design, AI weather forecasting, a drug-discovery model turned to generating toxic molecules (2022), and AI-designed virus genomes (bacteriophages, 2025). (2) General-purpose AI in science: general-purpose models acting as research assistants and agents (searching the literature, writing code, proposing hypotheses), helping with lab work, and AI-proved results in mathematics, including the Lean-verified proof of the Riemann hypothesis announced in November 2026.

#### Question: Choice
id:: 06ff3eac-e581-470f-96b4-af4011fc88de
content:: Which of these advances in science came from a general-purpose AI model, of the kind people also use for chat and coding, rather than from a model built for one scientific task?
options::
- [x] The Lean-verified proof of the Riemann hypothesis announced in November 2026
- AlphaFold's predictions of protein structures, recognised in the 2024 Nobel Prize
- GraphCast's global weather forecasts, published by Google DeepMind in 2023
- The working virus genomes designed by Arc Institute's Evo models in 2025
shuffle:: true

#### Question: Choice
id:: 79edf7a7-f4d0-4ed5-958e-cae75ea3775e
content:: In 2023 Google DeepMind's GraphCast, which learns from decades of past weather data instead of solving physics equations, was compared with the leading conventional 10-day forecast. How did it do?
options::
- [x] More accurate on most measures, and it ran in under a minute
- Faster to run, but clearly less accurate on most measures
- About as accurate, with the main gain being lower cost
- More accurate for the first day, but worse beyond three days
shuffle:: true

#### Question: Choice
id:: bff985d9-cf6f-487a-b2ef-9365410dfe7a
content:: An AI system produces a proof of a famous theorem, written in the proof assistant Lean, and experts confirm that the formal statement it proves matches the theorem. Assume the checker itself has no bugs. What does Lean accepting the proof establish?
options::
- [x] The theorem is proved, whether or not anyone understands the argument
- The theorem is proved, and mathematicians can follow its main idea
- The code runs, but whether the theorem holds is left open
- The AI's informal written sketch of the argument is correct
shuffle:: true

#### Question: Open
id:: 3dd294d6-1a44-4a87-946a-944c9a20d73d
content:: AlphaFold was part of the reason for the 2024 Nobel Prize in Chemistry. What scientific task did it do, and was it a general-purpose AI model or one built for this task? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: Says it predicts the 3D structure (shape, folding) of proteins from their amino-acid sequence. Doesn't count if the answer says its main achievement was designing new proteins or drugs; protein design was the other half of the prize (David Baker). Mentioning drug discovery as a later use is fine.
- 40: Says it was a specialised model built for protein structure, not a general-purpose model.

The 2024 Nobel Prize in Chemistry was shared between Demis Hassabis and John Jumper (AlphaFold, structure prediction) and David Baker (computational protein design).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It predicted the 3D shape of proteins from their sequence; it was a specialised model built for that task."

#### Question: Open
id:: 308e2f71-cd0a-45ba-a921-38ac550680e2
content:: Some people who are very optimistic about AI argue that even an AI far better than human scientists at reading papers and proposing ideas couldn't make new medicines reach patients a hundred times faster within a few years. What is the usual reason they give? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Names a limit outside the AI's thinking speed and says how it slows things. Any one of: experiments and clinical trials happen in the physical world at their own pace (cells and organisms take time to grow and respond; trials take months or years to show effects and safety); approvals and other human rules take time; good data is missing and can only be gathered by running such experiments. Doesn't count if the only reason given is that the AI wouldn't really be smart enough, or that AI can't do science at all.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Ideas aren't the bottleneck: drugs have to be tested in cells, animals and people, and trials take years however fast the ideas come."

#### Question: Open
id:: 373ec4f6-7ff2-4fb1-b24c-b5dd1f9394e5
content:: Suppose an AI lab announces that its model has solved a dozen long-open problems in mathematics. Name two different ways such a claim can turn out to be overstated, and say why checking claims like this limits how fast AI speeds up research. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Names two different ways. Any two of: the problems had in fact already been solved in the published literature, so the AI found or rediscovered known results; the proofs contain errors or gaps; the AI solved an easier or misread version of the problem; humans did key parts of the work; only the successes were reported. 30 if only one way is given.
- 40: Says checking needs scarce expert time (or formal verification work), so results can come faster than people can check them; unchecked results pile up or can't be relied on until checked.

In October 2025 a claim that GPT-5 had solved ten open Erdős problems was withdrawn when the solutions turned out to be already in the literature. In 2025–26 general-purpose models also produced genuine new results on such problems.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The 'open' problems may already have been solved in papers the AI found, or the proofs may have gaps. Experts have to check each one, and their time is limited, so AI output can outrun verification."

#### Question: Open
id:: bc6176c6-7985-4a66-b706-626511a16abd
content:: Two of AI's best-known early successes in science were predicting protein structures and forecasting the weather. What do these two fields have that many other fields lack, which made them good early targets for AI? And what does that suggest about which fields AI will speed up less? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: Says both had large, high-quality collections of past measurements to learn from (decades of experimentally solved protein structures in a public database; decades of global weather records), and, optionally, clear right answers to test against.
- 40: Says fields without plentiful, well-measured data will gain less or more slowly, at least until the data is gathered, which itself takes slow experiments. Any example field is fine but not required.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Both had huge, carefully measured datasets built up over decades. Fields where data is scarce or messy will gain less until someone collects it."

#### Question: Open
id:: a254e256-8eb0-4005-ae2c-d94af45054ae
content:: In 2022 researchers took an AI model built for drug discovery, which normally steers away from toxic molecules, and reversed that one goal so that it looked for toxic molecules instead. What did it produce, and what dangerous capability does this point to? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: What it showed: within hours (under six) the model proposed tens of thousands (about 40,000) of candidate toxic molecules, including known nerve agents such as VX and new molecules predicted to be even more toxic, with only a small change to an ordinary research tool.
- 50: The capability it points to: AI can lower the expertise and effort needed to design chemical (or, by extension, biological) weapons, so the same tools that help find medicines could help people trying to cause mass harm. Doesn't count if the answer says the model made or delivered a weapon; it only proposed molecules on a computer.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "In a few hours it came up with about 40,000 possible toxic molecules, including VX and new ones predicted to be worse. It shows AI could make designing chemical or biological weapons much easier."

#### Question: Open
id:: 8cc62b2e-e1c0-409d-854b-aea9c6e291b9
content:: AI's use in science comes up in arguments about risk from advanced AI in two quite different roles. Name both, and for each say in a sentence how it bears on AI risk.
assessment-instructions:: Score out of 100.
- 50: As a benefit: faster science, especially in medicine, is one of the main reasons companies, governments and the public want advanced AI, so it motivates building it, and is cited against slowing down.
- 50: As a route to danger: the same tools and abilities that speed up research can help people cause harm, for example by lowering barriers to making weapons. A general mention of misuse of scientific capabilities is enough.

If the answer is correct by a route these elements don't list, give it full marks. Mentioning AI speeding up AI research as well is fine, but it doesn't replace either element.
A passing answer could be: "It's a big promised benefit, like curing diseases, which is a main reason to build advanced AI; and the same capabilities can help bad actors toward dangerous weapons."

#### Question: Open
id:: a96130af-405b-42f2-8a45-1be0c983a580
content:: Some advances in science come from models built for one task, like AlphaFold, and some from general-purpose models like Claude or GPT. Why does that difference matter for AI risk? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: a general-purpose model's research abilities apply across many fields at once, including dangerous ones, while a specialised model's are confined to its task; general-purpose models are used by very many people, so their abilities spread widely; research gains in general models are a sign of broad capability growth, including toward automating research in general. Doesn't count if the answer says only that general models are more powerful, without saying why that matters.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A specialised model only helps with its one problem, but a general model that can do research helps in every field, including dangerous ones, and anyone can use it."
