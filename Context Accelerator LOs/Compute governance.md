---
id: 2ff0aba0-fb46-4509-bcac-865e530b2d3f
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why many people working on AI governance see compute (the chips and data centers that AI runs on) as an unusually practical handle on frontier AI, and where that handle slips. Unlike data and algorithms, compute is physical, measurable and made by very few firms, so it can be used to see who is building large models, shape who gets compute, and enforce rules. Know the main ways this handle is weakening, and the risks of using it.

Many proposals for governing the most capable AI models, including ways of checking a pause or a treaty, assume that compute stays a good guide to who can build what. If you know where that assumption holds and where it is wearing thin, you can judge how much such a proposal could control.

**What you'll be able to do:**
- Given one of the **properties of compute**, say in a sentence what it means and why data or algorithms lack it.
- When asked, say in two or three sentences why rules often use the compute spent training a model as a stand-in for how capable it is, and what that approach relies on. For example, as of late 2026 the EU AI Act and California's SB 53 use training-compute thresholds to decide which models or developers fall under their rules for the most capable models.
- Given a measure that governs AI through compute, such as one of the examples under **Uses of compute governance**, say which use or uses it serves, and what it would let a government learn or do.
- Given one of the **weaknesses of the lever**, say in a sentence or two how it weakens rules or checks based on compute, and which measures it affects most. For example, distillation can give a small model much of a larger model's ability while the small model's training stays below a compute threshold.
- Given one of the **risks of the lever**, say in a sentence or two what the worry is, and which choices in a measure's design make that risk larger or smaller. For example, rules that reach only the largest training runs affect the privacy of far fewer people than monitoring all use of cloud computing would.
- Given a proposal that relies on compute, such as checking an agreement to slow down by tracking chips, say which **properties of compute** it depends on and which **weaknesses of the lever** bear on it most.

**Properties of compute:**
- detectable: training frontier models takes large data centers full of chips and drawing a lot of power, which are hard to hide
- excludable: chips are physical goods, so access to them can be granted or denied
- quantifiable: chips and the operations they perform can be counted, so rules can set thresholds
- a concentrated supply chain: only a handful of firms design and make advanced AI chips and the machines that make them

**Uses of compute governance:**
- visibility, knowing who is building what: for example, reporting training runs above a compute threshold, and cloud providers checking who their customers are
- allocation, shaping who gets compute: for example, public compute for academic and safety researchers
- enforcement, stopping what is not allowed: for example, restricting chip sales, cloud providers cutting off a customer, or tracking where chips are

**Weaknesses of the lever:**
- better algorithms: the compute needed for a given capability keeps falling, so models trained below a fixed threshold grow more capable
- distillation: training a smaller model on a larger model's outputs gives it much of the larger model's ability for far less compute
- the shift to inference: more of a model's ability comes from compute spent while running it, which rules based on training compute don't count
- decentralized training: training spread across many smaller sites, which is harder to detect than one large data center
- models already trained: once a model's weights are released or stolen, running or fine-tuning it takes too little compute to control
- smuggling and diversion: chips reaching buyers the rules are meant to exclude

**Risks of the lever:**
- privacy: monitoring who uses compute, and for what, can expose ordinary users and businesses
- concentrating power: control over compute can give governments, or the few firms that make and own the chips, power over who gets to develop AI
- costs to low-risk uses: rules and checks can slow research and business that pose little danger

%% Not covered here: what compute is and how it's measured ([[Compute]]); why the chip supply chain is so concentrated ([[AI chip supply chain]]); controls on chips for China ([[Export controls]]); verifying an international agreement through chips ([[International AI treaty]]); the debate over releasing weights openly ([[Open vs. closed weights]]). %%

%% Why this node, and why these parts: Compute is the lever that much of frontier-AI governance leans on: thresholds in the EU AI Act and SB 53, export controls, the remote-access rule, and proposals to verify a pause or treaty by tracking chips. People working on AI risk need to know why it is used (the four properties, from Sastry et al. 2024, which Level 1 excerpts) and, more important, where it is weakening, since most of the live debate is about that. The scope note says to weight uses and weaknesses, so the properties get one recall ability and the rest goes on uses, weaknesses and applying them to a proposal. The compute-as-proxy ability is there because thresholds are the most common compute-based rule and every weakness on the list is, at bottom, a way the proxy breaks. Weaknesses follow the scope note, plus "models already trained" (released or stolen weights), which a well-informed reader would expect: compute governance reaches the making of new models, not the use of existing ones. Risks of the lever are set out as worries with design choices that change their size, not as reasons against compute governance; we added low-risk costs because Sastry et al. name economic impacts alongside privacy and centralization. We left out the supply chain's detail, China-specific controls and treaty verification to their own nodes, and specific hardware-mechanism designs (location verification methods, on-chip licensing) as technical detail beyond intuition level. %%

## Self-check
How well do you know the case for governing AI through chips and data centers, and where it breaks down?
- I follow compute governance proposals and could say how a new one would hold up against each of the lever's weaknesses. → mastered
- I know why chips are seen as a lever and some of the measures, but not the main weaknesses or risks. → check
- I've heard of compute thresholds or chip tracking, but I couldn't say how they're meant to work. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[AI governance]]
- [[Compute]]
- [[Algorithmic progress]]
- [[Training vs. inference]]
- [[Pause debate]]

## Lenses
Chips and data centers are physical, countable and made by a few firms, which is why many people working on AI governance treat compute as a handle on frontier AI. Start with the AI Safety Atlas section on compute governance, which sets out the case, the main measures and the limits. Its example of a US threshold comes from a 2023 executive order that was revoked in January 2025.

- [[../Lenses/AI Safety Atlas - Governance - Compute Governance|Compute Governance (AI Safety Atlas)]]

Next, go back to the paper by Sastry, Heim and colleagues, part of which is in this module's first level. The lens shows its section "Risks of Compute Governance and Possible Mitigations". It's here for the risks of the lever and the guardrails the authors propose. Written in early 2024, it too treats that executive order as current.

- [[../Lenses/Sastry et al - Risks of compute governance and guardrails|Computing Power and the Governance of Artificial Intelligence (Sastry et al.)]]

Neither reading covers the US state laws passed since. If you want to know which laws use compute thresholds as of 2026, read this short piece from ITIF, a pro-innovation think tank, and pay attention to what it would put in place of a fixed threshold.

- Optional: [AI's Frontier Is Moving. Its Legal Definition Should Too (ITIF)](https://itif.org/publications/2026/08/28/ais-frontier-is-moving-its-legal-definition-should-too/)

The cards add Toby Ord on what the shift to inference does to thresholds, Sara Hooker's critique of thresholds, and recent news on tracking chips.

- Going further: [[../Lenses/Ord - Breaking the strategy of AI governance via compute thresholds|Inference Scaling Reshapes AI Governance (Toby Ord, Forethought)]]: a February 2025 essay on how spending more compute while running models changes AI governance. The lens shows its section "Breaking the strategy of AI governance via compute thresholds".
- Going further: [On the Limitations of Compute Thresholds as a Governance Strategy (Sara Hooker)](https://arxiv.org/abs/2407.05694): a 2024 critique of compute thresholds by a machine-learning researcher. Read section 3, "Avoiding a FLOP FLOP", and section 5, "The Way Forward".
- Going further: [[../Lenses/ODonnell - Nvidia privately confirmed it could track chips|Nvidia Privately Confirmed It Could Track Chips (MIT Technology Review)]]: a short November 2026 news story on the Chip Security Act, a US bill that would require location checks on exported AI chips, and on what such tracking could and couldn't do.

## Tests
#### Question: Open
id:: db66344e-ba77-4ad8-a35e-d1801cb49970
level:: basic
content:: Why do many people working on AI governance see compute (the chips and data centers AI runs on) as a more practical way to govern frontier AI than data or algorithms? And name one way this lever is weakening.
example-answer:: Compute is physical: training a frontier model takes huge data centers that are hard to hide, chips can be sold or withheld, they can be counted so rules can set thresholds, and only a few firms make advanced chips. Data and algorithms can be copied and shared invisibly and are hard to measure. But better algorithms keep cutting the compute needed for a given capability, so models trained below a fixed threshold keep getting more capable.
assessment-instructions:: Target mental model: Compute has features data and algorithms lack: frontier training needs large data centers full of chips that draw a lot of power and are hard to hide (detectable); chips are physical goods whose sale or use can be granted or denied (excludable); chips and the operations they perform can be counted, so rules can set thresholds (quantifiable); and only a handful of firms design and make advanced AI chips and the machines that make them (concentrated supply chain). Data and algorithms can be copied, shared and hidden at almost no cost and are hard to measure. The lever is weakening in several ways: better algorithms, distillation, compute shifting to running models (inference), decentralized training, models already trained (released or stolen weights), and smuggling. Any two of the four features, with the contrast to data or algorithms, plus one weakness, is enough.

#### Question: Open
id:: 663e6f26-a6bb-4ac2-8d10-c0a35c12c164
content:: Laws such as the EU AI Act and California's SB 53 decide which models or developers their rules for the most capable AI cover partly by how much compute was used to train a model. Give one reason to use training compute for this rather than testing what each model can do, and say what the approach relies on to work. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason, any one of: training compute can be known before or during training, before there is a model to test, so developers know in advance whether the rules apply; it is a single objective number that is easy to write into law and hard to argue about, while tests of capability are contested, costly, can miss abilities or be gamed; it can be checked from outside, through chip or cloud records, rather than relying on the developer's own tests.
- 50: What it relies on: that more training compute goes with more capable models (the scaling trend), so the amount of compute is a fair guide to how capable, and so how risky, a model is. Also accept the same point put negatively: that no one can reach frontier-level ability with much less training compute (through better algorithms, distillation or extra compute while running the model). Doesn't count if the answer says compute measures capability directly, with no link between the two.

Recent facts (learners needn't cite them): as of late 2026 the EU AI Act presumes that a general-purpose model trained with more than 10^25 floating-point operations poses systemic risk (the presumption can be rebutted, and models can also be designated in other ways); California's SB 53 defines a frontier model as one trained with more than 10^26 operations.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Compute is known before the model even exists and is one clear number, whereas capability tests are disputed and can miss things. It works only as long as more training compute reliably means a more capable model."

#### Question: Choice
id:: 5f18e86e-52b5-49ce-aa9d-848207d7f234
content:: Suppose a law required every advanced AI chip sold abroad to report where it is located, and nothing more. What would this let the government that passed it do?
options::
- [x] Learn whether chips have ended up in countries they weren't licensed for
- Stop chips from working once they reach a country they weren't licensed for
- See which AI models are being trained on the chips it has sold abroad
- Find out how much compute each foreign buyer used in its training runs
shuffle:: true

#### Question: Open
id:: bc225cbc-33e2-4207-9af5-60679cecdaaf
content:: Governments can use compute to make frontier AI safer not only by denying it to some, but by deciding who gets it. Give one example of a measure that does this, and the safety aim it would serve. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: A measure that decides who gets compute, any one of: public or subsidised compute for academic, independent or safety researchers (such as a national research resource, or a shared international lab like a "CERN for AI"); compute for government testers such as AI safety institutes; priority access to compute for protective uses, such as alignment research, cyber defence or biosecurity; making access to large amounts of compute conditional on meeting safety requirements. Doesn't count if the only measure named denies compute (such as export controls or cutting off a customer).
- 50: A safety aim that fits the measure, for example: lets researchers outside the companies study and check frontier-scale models, so safety work doesn't depend on the companies' goodwill; helps protective technologies get ahead of dangerous ones; gives safety work more of the scarce compute; rewards developers who follow safety practices.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A government could give academic and safety researchers free access to a large public cluster, so people outside the AI companies can study frontier-scale models and check the companies' safety claims."

#### Question: Open
id:: 1892a786-5119-429a-95ea-47b79ffa6730
content:: A company releases a small AI model. Its training used about a hundredth of the compute that would bring it under a law's rules for frontier models, yet it performs close to frontier models on many tasks. Name two different ways a model could reach that level of ability with so little training compute. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: A first way, from this list.
- 50: A second, different way, from this list.

Ways, any two of: distillation (training the small model on the outputs of a larger, more capable model, so it borrows ability whose compute was spent on the larger model); better algorithms, architectures, training methods or training data, which cut the compute needed for a given ability since the threshold was set (two different kinds of improvement, such as better data and a better architecture, count as two ways); spending much more compute while running the model, such as reasoning at length or trying many answers, which training compute doesn't count; compressing or pruning a larger model's weights; specialising the model on a narrower set of tasks, for the tasks where it does well. Doesn't count: misreporting the compute used, since the question is about how the ability could really be reached.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It could have been trained on answers written by a bigger model (distillation), or it could think for much longer when answering, using compute at run time that the threshold doesn't count."

#### Question: Choice
id:: 19608782-0530-4edc-b63d-8e981c544b07
content:: Suppose it became practical to train a frontier model across many small sites linked over the internet, instead of in one giant data center. Which of these compute-governance measures would this weaken most?
options::
- [x] Finding secret training runs by spotting facilities' heavy power use
- Requiring developers to report training runs above a compute threshold
- Restricting which countries can buy the most advanced AI chips
shuffle:: true

#### Question: Open
id:: 14ea8327-b85e-4376-8284-914622bceee0
content:: Better algorithms mean that each year less compute is needed to train a model of a given capability. Some conclude that compute governance will soon stop working. Why do its supporters think it can still reach the most capable models, and what would have to change for that reply to fail? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The reply: the leading developers spend efficiency gains on going further, so the most capable models of the day still need the most compute, trained on the largest clusters, which few actors have and which can be seen and controlled. What gets cheaper is reaching a fixed, older level of capability, not the frontier. Doesn't count if the answer only denies that algorithmic progress is happening or says it has stopped.
- 50: What would make the reply fail, any one of: more compute stops giving much better models (scaling stops paying off), so the frontier no longer needs the largest clusters; frontier training can be spread over many small sites (decentralized training), so it no longer needs one big, visible facility; most capability comes from compute spent while running models, or from distilling existing models, rather than from big training runs; the main danger comes from models at a fixed level of capability, which keep getting cheaper to make, rather than from frontier models; rivals build chip supply chains outside the few firms that can be governed.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Labs use each efficiency gain to train even bigger models, so the frontier still needs the biggest clusters, which only a few can build and which can be watched. That stops working if extra compute stops buying much better models, or if training can be spread over many small sites."

#### Question: Open
id:: 5e8be5ac-ce6e-43c7-9d24-577069a6eb97
content:: A colleague says: "Once a capable model's weights have been released openly or stolen, tracking and controlling AI chips does little to control how that model is used." To what extent is that right, and why? And name one use of such a model that control over chips could still limit. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Mostly right, because running a copy of a trained model, or fine-tuning it (including removing its safeguards), takes a small fraction of the compute that trained it, a few chips rather than a large data center, which is well below what compute governance tracks or controls. Compute governance reaches the making of new models, not the use of models that already exist. Doesn't count if it says chip tracking can stop people downloading, running or fine-tuning the model.
- 50: A use control over chips could still limit, any one of: running very many copies at once, such as millions of users or a large fleet of agents, which takes a lot of compute; training a much more capable successor from it, which needs a large training run; using it in heavy reasoning or search that takes far more compute per task.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Largely right: running or fine-tuning a model takes a few chips, far too little to track. But running huge numbers of copies, or training a stronger model from it, still needs large clusters that chip controls can reach."

#### Question: Choice
id:: 754e40cd-449a-4b68-adbd-a7d85f49cebf
content:: Suppose a US rule required cloud providers to verify the identity of any customer who rents enough computing power to train a model with more than 10^26 operations, the threshold California's SB 53 uses for frontier models. As of late 2026, roughly which customers would this cover?
options::
- [x] Only a few large developers training their biggest models
- Most AI startups that train foundation models of their own
- Most university labs that train their own large language models
- Anyone who fine-tunes an open-weight model on rented cloud chips
shuffle:: true

#### Question: Open
id:: 33f7cb53-2c61-40b0-baeb-ba570505aaf6
content:: Some proposals would build mechanisms into AI chips that let an authority remotely stop them from running work that breaks the rules. Give one risk such a mechanism could create beyond its intended use, and one design choice that would make that particular risk smaller. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A risk, any one of: whoever controls the mechanism (a government or the few firms that make the chips) gains power over who can develop AI, and could use it to cut off rivals, critics, other countries or competitors; it is a security hole that hackers or a hostile state could use to disable or take over chips; it may need to inspect what the chips are running, exposing private or commercially sensitive information; errors or overly broad rules could stop legitimate, low-risk work; buyers avoid chips with such mechanisms, pushing them to build or buy chips outside the system.
- 50: A design choice that reduces the risk the answer named, for example: requiring several independent parties to agree before the mechanism is used; limiting it to large data-center AI chips and clearly defined violations set in law, with review and a way to appeal; having the chip check compliance itself and report only whether rules were met, not what it ran; using licences that expire unless renewed rather than a remote switch; strong security and testing of the mechanism. Give 25 if the design choice is sensible but doesn't bear on the risk named.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Whoever holds the switch could use it to shut down rivals or critics, giving them power over who builds AI. Requiring several independent parties, such as different governments, to agree before it is used would make that harder."

#### Question: Open
id:: 3c971ddf-9b5e-4167-b38e-72e52044aa50
content:: Suppose a country required a government licence for any AI training run above a set amount of compute, and enforced it by having cloud providers check who rents large amounts of computing power and by tracking sales of advanced AI chips. Name one weakness of compute governance that could undermine this rule over the next ten years, say why, and say which property of compute that makes governance possible it erodes. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A weakness and why it threatens this rule, any one of: better algorithms or distillation let a dangerous level of capability be reached below the threshold, so the licence stops covering the models that matter; capability comes increasingly from compute spent running models, which a limit on training doesn't count; training is spread across many small sites or rented in small pieces from many providers, each too small for the checks to notice; chips are smuggled or diverted, or compute is rented abroad, outside the rule's reach; capable models already trained (released or stolen) need little compute to use or improve; chips are made outside the few firms whose sales can be tracked. The reason must say how dangerous development could escape the licence or the checks.
- 50: The property it erodes, matching the weakness, any fair match, for example: better algorithms, distillation or inference → quantifiability as a guide to capability (counting operations no longer tells you what can be built); decentralized training → detectability; smuggling, renting abroad or chips made elsewhere → excludability (and the concentrated supply chain, for chips made elsewhere); models already trained → excludability (withholding compute no longer withholds the ability).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Better algorithms and distillation keep lowering the compute a dangerous model needs, so a developer could build one below the licence threshold. That erodes quantifiability as a guide to capability: counting the compute no longer tells you what can be built."
