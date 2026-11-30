---
id: '5991339a-c9ea-48cd-8b62-ded2834a0792'
title: "Who Can Prove What"
tldr: "Verification is not simply something a single actor has. It is a connection between two of them. A can put a fact in front of a verifier about B that B did not volunteer. Draw the arrows on the board you built in the opening lens of this module, key them against Baker et al.'s four subgoals, count which actors have no arrow at all, and find out who is holding up three of the four subgoals."
summary_for_tutor: "The learner draws directed evidence edges on the 17-actor board from the actors page in the widget, then reads what the finished map says. An edge A to B means A can produce evidence about B, for a verifier, that B did not volunteer. Committing the edges grades them against the source lesson's seven-edge key and completes the widget: Cloud providers to Frontier labs (1.A declared uses are accurate), NVIDIA to Frontier labs (1.B declared uses have the required properties), NVIDIA to Cloud providers (2.A no undeclared use of a declared cluster), TSMC to Proxies, NVIDIA to Proxies, Intelligence community to China and Intelligence community to Proxies (all 2.B no undeclared clusters at all). A reversed edge is reported as reversed, not as a miss; extras cost nothing but get named. Committing also prints, inside the widget, each key edge's full mechanism with its Baker quotes and the ten actors with no edge and why, as the source lesson does. The page carries the rest: the brief and the board before the widget, the four Baker et al. subgoals with their quotes, and a roster callout the learner may open at any time; after the widget, a closed callout holds the reading of the map (2.B has four edges, the other subgoals one each, NVIDIA on three of seven, six of seven arrowheads point at a company or a shell), then a multiple-choice question on whose removal stops a frontier training run soonest (the key says the cloud providers) and three optional written questions marked against the source lesson's key (Taiwan's roles, information holders in order of completeness, an actor that is capability holder and enforcement authority at once). Do not reveal the key before the learner has committed their edges. Every quoted mechanism is from Baker et al. 2025 (arXiv 2507.15916)."
tags: [wip]
reading_minutes: 30
tutor_minutes: 9
---
#### Text
content::
[[../Lenses/XLab Verification - v-scoping-actors|The actors page]] asked what part each actor plays in a declaration: who owes one, who holds
evidence about one, who checks one, and who no declaration covers. That map is
a description. This is what you do with it.

Verification is not a property an actor has. It is a relation between two of
them: somebody can put a fact in front of a verifier about somebody else, and
that fact settles one of the four things a verifier has to establish (Baker et
al.'s four subgoals, 1.A to 2.B, listed after the brief below). Drawing
those relations is the exercise below, and the key for it is Baker et al.'s,
the same report Unit 5 assigns when it gets to hardware.

Two things worth knowing before you start. Actors with no edge at all are a
real answer and there are more of them than you would guess. And the point of
counting is not the score: it is which of the four subgoals turns out to be
holding the whole regime up.

#### Text
content::
\## Who Can Prove What

**The brief.** Same agreement, same board: no training runs above a compute threshold for three months. The actors page asked what part each actor plays in a declaration. This asks what a verifier could actually do with them: who can produce evidence about whom, and which of the four things a verifier has to establish that evidence would settle.

**The board.** If you have not placed this board yourself, the rings below are the key, not your answer. Placing it is [[../Lenses/XLab Verification - v-scoping-actors|the workshop on the actors page]], and it is worth doing first. Nothing here is gated on it.

#### Text
content::
**The four things a verifier has to establish** (Baker et al., §3.2):

- **1.A Declared uses are accurate.** “Verify that declared uses of AI compute are declared accurately, i.e., the Prover actually did the claimed development or deployment.”
- **1.B Declared uses have the required properties.** “Assuming that the declared uses are accurate (as is verified per Subgoal 1.A), verify they have the required properties.”
- **2.A No undeclared use of a declared cluster.** “Verify that there are no undeclared, large-scale uses of declared AI compute clusters.”
- **2.B No undeclared clusters at all.** “Verify that there are no undeclared, large-scale AI compute clusters that could be used for violations.”

Baker et al. decompose it this way, and the key tags every edge with the part it serves. Draw an edge when you can say which of these four it would help settle.

#### Text
content::
<callout title="The 17 actors (open any time)" tone="neutral" collapse="closed">
Reference for the exercises below: the actors from the actors page, the ring each one sits on in the key placement, what it does on the chain, and the functional roles and postures that page tagged it with. The rings run outward from the compute use the agreement forbids, starting with who has to declare it, who holds evidence about the declaration, who checks it, and extending to what no declaration covers. At the center is the paper’s own scope: “it seeks to verify compliance on the basis that all large-scale AI compute use is accounted for in compliant activities” (Baker et al., §3.1, AI compute accounting).

**Declares.** You own or use large-scale compute, or you signed the agreement and answer for what happens inside your territory. Either way the regime wants a declaration from you: you are the Prover.

- **United States.** Jurisdiction over chip design, the largest frontier labs and cloud providers, and export-control law. Its export rules are the closest thing to a working compute-control regime today; its intelligence collection is difficult to share. *Roles: capability holder, chokepoint controller, information holder, enforcement authority. Postures: comply, hide.*
- **China.** The other frontier developer: manufacturing scale, materials, designers, clouds and labs. Reads on-chip controls and inspection rights as surveillance and containment. *Roles: capability holder, chokepoint controller, information holder, enforcement authority. Postures: comply, hide.*
- **Cloud providers** (AWS, Azure, Google Cloud, Oracle, Alibaba). Cloud and data-center operation. They can suspend access and hold rich logs; reseller chains and mislabeled workloads also create evasion routes. *Roles: chokepoint controller, information holder, enforcement authority, evasion pathway. Postures: comply, hide.*
- **Frontier labs.** Model training. They hold the most detailed private information in the system: what was trained, on what data, and what evaluations showed. *Roles: capability holder, information holder, victim or beneficiary. Postures: comply, hide, exaggerate, free-ride.*

**Holds the evidence.** You declare nothing here and you check nothing, but you hold a record a declaration can be held against, or the authority that makes somebody else’s record producible.

- **Taiwan.** Fabrication and advanced packaging. Caught between US rules and Chinese customers. *Roles: chokepoint controller, information holder, victim or beneficiary. Postures: comply.*
- **Netherlands.** Equipment: ASML. A small state carrying outsized weight in a rivalry it did not choose. *Roles: chokepoint controller, information holder. Postures: comply.*
- **Japan.** Equipment and specialty materials. Under pressure from both sides of the US-China rivalry. *Roles: chokepoint controller. Postures: comply.*
- **South Korea.** Memory, including high-bandwidth memory. Export exposure to China against alliance pressure from the United States. *Roles: chokepoint controller, information holder. Postures: comply.*
- **ASML.** Equipment, most upstream. Few customers, high visibility, and systems that need continuing vendor service. *Roles: chokepoint controller, information holder. Postures: comply.*
- **TSMC.** Fabrication and advanced packaging. *Roles: chokepoint controller, information holder, evasion pathway. Postures: comply, hide.*
- **NVIDIA.** Accelerator design. It can decide whether accelerators ship with attestation, metering, or location features. *Roles: chokepoint controller, information holder, evasion pathway, victim or beneficiary. Postures: comply, hide, exaggerate, free-ride.*

**Verifies.** The declarations come to you, and your job is to establish that they are true and that nothing has been left out.

- **Commerce · BIS.** Inside the United States. Writes and enforces export controls on chips. *Roles: enforcement authority, information holder. Postures: comply.*
- **Intelligence community.** Inside the United States. Collects evidence of undeclared facilities, but sharing it can expose sources and methods. *Roles: information holder. Postures: hide.*
- **California.** Subnational jurisdiction over most frontier labs by headquarters geography. *Roles: enforcement authority, information holder. Postures: comply.*
- **The verification body that does not exist.** Above the state. No international body holds a chip registry, inspection right, or procedure for resolving an allegation of training above a threshold. It is drawn as a hollow ring. *No roles, no postures.*

**Outside the declaration.** Nothing you do appears in anybody’s declaration, because you sit below the threshold, or because you exist to keep a name off one.

- **Proxies** (front companies, resellers, straw buyers). Distribution, across every stage. They exist to break the link between a name and an activity. *Roles: evasion pathway. Postures: defect.*
- **Deployers** (product builders and deployers). Deployment, most downstream. A diffuse downstream signal of what models can do. *Roles: victim or beneficiary. Postures: free-ride.*

**The six functional roles**

- **Capability holder:** who can actually build the dangerous thing.
- **Chokepoint controller:** who can physically stop or slow the flow.
- **Information holder:** who already knows what verifiers need to learn.
- **Enforcement authority:** who can impose a real cost for violating.
- **Evasion pathway:** through whom a cheater would route.
- **Victim, free-rider or beneficiary:** who bears the risk or enjoys the stability without a seat at the table.

**The five postures**

- **Comply:** follow the agreement as written.
- **Defect:** covertly violate for advantage.
- **Hide:** obscure assets or activities from view, whether or not a rule is being broken.
- **Exaggerate:** overstate compliance, safety, or capability.
- **Free-ride:** enjoy the stability produced by others’ restraint without bearing its costs.
</callout>

#### Text
content::
\### 1. Draw the edges

Draw an edge from **A** to **B** when A can produce evidence about B, for a verifier, that B did not have to volunteer. Not influence, not dependence: evidence. Direction is the claim: a cloud provider holds records about a lab’s training run, and the lab holds nothing comparable about the cloud. A verifier can be its own source, so an edge may start on the third ring.

Some actors will end up with no edge at all. That is an available answer and, for most of them, the right one. One of them can hold no edge in principle: the hollow ring on the map is a body that does not exist, and nothing that does not exist produces evidence.

#### Widget
source:: [[../widgets/actor-edges]]

#### Text
content::
\### 2. Read the map

<callout title="Where this regime is weakest (open after you have answered)" tone="neutral" collapse="closed">
**What the finished map says.** Read your rings from the inside out. Exactly two actors on this board owe anybody a declaration; everything outside them either holds evidence about that declaration, or checks it, or is not covered by any declaration at all. A verification regime is a much smaller object than the map of who matters: most of this board it does not reach, and half of it cannot help.

Now read the roles across the rings instead of around them. Roles do not stay in their band: the cloud provider holds four of them at once, and the ring it sits on tells you none of the four. The section gives you three questions to ask of any actor: where does it sit on the chain (position), what can it do inside a regime (roles), what does it want today (posture). These rings are a fourth, and a narrower one: not where an actor sits, but what part it plays in checking a declaration. All four cut across each other, which is why no single one of them is the map.

Count the edges by subgoal. 2.B, no undeclared clusters anywhere, has four. The other three subgoals have one edge each, so three quarters of what a verifier has to establish rests on a single mechanism apiece. Baker’s standard for a robust regime is redundancy: layers stacked, so that a subgoal has more than one way of being completed. Three of the four subgoals on this board have no second way at all.

Now count by actor instead, which is the sharper reading. One firm is on three of the seven edges and touches three of the four subgoals, and that is not a coincidence about NVIDIA, it is what a verification layer IS. The paper defines a layer as one mechanism per subgoal, and the on-chip layer is a chip designer’s to give or withhold. So the board does not show one weak link; it shows a regime resting on roughly one layer, held by a company that is not a party to the agreement.

The paper calls the least robust subgoal the weak link and says the regime is only as good as that one. This map narrows the question rather than answering it (counting edges is not measuring robustness), but it does tell you where to ask.

Now count arrowheads. Six of the seven edges point at a company or at a shell. Exactly one points at a party to the agreement, and it runs one way, out of one signatory’s intelligence service. Nothing on this board produces evidence about the United States, and the reason is not that the United States is transparent: it is that the counterparty’s institutions are not on the roster and the neutral body that would be is the hollow ring on the third band. This is a map of a two-party agreement in which one party’s bureaus do all the checking, including of themselves.

Then read the third ring on its own, since that is where the last paragraph comes from. The export-control bureau, the intelligence community, the state legislature: one country’s, all three. The actors page already told you the shelf marked “AI verification body” is empty; here it is, drawn empty, on the ring where the alternative would have gone.

Then read what has no edge at all: ten of the seventeen. Some of those absences are the paper’s scope (enforcement is not verification), some are the roster’s (China brought no bureaus), and one is the whole problem stated as a hole: four states hold the jurisdiction that makes the chain’s records producible, and not one of them signed anything.

Then read what has no node. The paper’s simplest and most implementation-ready layer runs on people: whistleblowers, interviews, intelligence. One of those three is on this board, because it happens to be an institution. The other two are not organizations, so a map of organizations has nowhere to put them, and you would never find them by drawing one.

Baker §3.2, the weak link: “identify the subgoal whose mechanisms are collectively least robust. This subgoal is the ‘weak link’ of the regime: its robustness determines the regime’s overall robustness.” Baker §4, defining a verification layer: “three verification layers can be stacked together to achieve three layers of redundancy, for example.”
</callout>{>>{"author":"Elias's AI","timestamp":1788016696939}@@Native reproduction of XLab's actor-edges widget (src/lib/verification/data/actor-workshop.ts: SUBGOALS, EDGE_KEY, EDGE_NOTES, EDGE_FINDING; brief from widgets/actor-edges.tsx). The widget above holds the drag-to-draw ring map and, on commit, XLab's own reveal: the seven key edges with their full mechanism and Baker quotes, and the ten actors with no edge. This callout holds EDGE_FINDING and MAP_FINDING, which XLab shows in a further widget step our port does not have. "Module 2.1" in the intro refers to the hardware module lens set, outside this module; left unlinked.<<}

#### Question: Choice
id:: 9f2573e0-1f40-40be-85f1-ba9107156979
content:: Take one actor off the board entirely. Whose removal stops a frontier training run soonest: this week, not this decade?
options::
- [x] The cloud providers.
- ASML.
- TSMC.
- The Bureau of Industry and Security.
force-feedback:: first
feedback-instructions:: Give the source lesson's reasoning for the option chosen, from the "Why" callout below, then the lesson. Cloud providers: "The run happens on their machines. Access can be suspended this afternoon, and they are the other actor the regime asks for a declaration, because the cluster it happens on is theirs." ASML: "The most consequential removal on this board and the slowest. ASML is 100% of EUV lithography, so taking it away eventually takes leading-edge fabrication with it, but no training run stops this week, because the chips already exist." TSMC: "Same shape as ASML, one step nearer: ~90% of sub-7nm logic. It stops the next generation of chips, not the run already loaded." BIS: "It writes and enforces export controls and trains nothing. Remove it and the rules stop being enforced, which loosens the regime rather than stopping the activity." Lesson: "That gap is the thing a ring map is drawn to show. The removal that bites soonest and the removal that matters most are different actors, on different rings, and a regime that reaches only for the second one buys nothing this year. Ask both questions of any chokepoint you are offered." No praise.

#### Text
content::
<callout title="Why (open after you have answered)" tone="neutral" collapse="closed">
**The cloud providers.** The run happens on their machines. Access can be suspended this afternoon, and they are the other actor the regime asks for a declaration, because the cluster it happens on is theirs.

**ASML.** The most consequential removal on this board and the slowest. ASML is 100% of EUV lithography, so taking it away eventually takes leading-edge fabrication with it, but no training run stops this week, because the chips already exist.

**TSMC.** Same shape as ASML, one step nearer: ~90% of sub-7nm logic. It stops the next generation of chips, not the run already loaded.

**The Bureau of Industry and Security.** It writes and enforces export controls and trains nothing. Remove it and the rules stop being enforced, which loosens the regime rather than stopping the activity.

That gap is the thing a ring map is drawn to show. The removal that bites soonest and the removal that matters most are different actors, on different rings, and a regime that reaches only for the second one buys nothing this year. Ask both questions of any chokepoint you are offered.
</callout>

**Three questions to take away (optional).** Written answers, about fifteen minutes, with the criteria a marker would use. The exercise is finished without them; they are here for the reader who wants to argue with the board rather than read it.

#### Question: Open
id:: 05d81c94-4e73-4bc5-a462-aa7753def986
content:: Optional: Name every functional role Taiwan holds (there are at least three), and say what makes each one true.
optional:: true
assessment-instructions:: Score out of 100. 34: chokepoint controller, 14 for naming the role and 20 for the reason: Taiwan hosts the fabrication (and advanced packaging) of nearly all leading-edge AI chips, the tightest physical chokepoint in the chain, so it is the fabrication step, not the country as such, that makes it one. 33: information holder, 13 for the role and 20 for the reason: it knows what was fabricated, how much, and for whom. 33: victim or beneficiary, 13 for the role and 20 for the reason: it carries the risk of being that chokepoint, the prize and possible battlefield in a conflict it does not control. Give credit for each point whenever the answer shows the idea, in any wording. Model answer, for the feedback, not a grading checklist: "Chokepoint controller: Taiwan hosts the fabrication and advanced packaging of nearly all leading-edge AI chips, the single tightest physical chokepoint in the system; it is the fabrication step, not the country as such, that makes it one. Information holder: through its fabs it knows what was fabricated, how much, and for whom. Victim or beneficiary: it carries the risk of being that chokepoint, both the prize and the battlefield in a conflict between the US and China that it does not control."
force-feedback:: first
feedback-instructions:: Split the answer three ways: roles named with reasoning, roles named without it, roles missed. For the ones missed, give the key's line, chokepoint controller because of the fabrication step, "the single tightest physical chokepoint in the system"; information holder because it knows what was fabricated, how much, and for whom; victim or beneficiary because it carries the risk of being the chokepoint without controlling the conflict over it. For the ones named without reasoning, ask what makes it true rather than supplying the reason. Do not expand roles the learner already justified. No praise.

#### Question: Open
id:: adc1c6ef-76db-4be7-840c-6456e8ae2805
content:: Optional: For one specific frontier training run, list the information holders in order of how complete their picture is, and say what each one can and cannot see.
optional:: true
assessment-instructions:: Score out of 100. 35: the information holders are put in an actual order of how complete their picture of the run is, not just listed. 65: each rank carries its reason, what that actor sees of the run and what it cannot see (for example the lab knows what was trained and on what data, the cloud provider holds logs and billing, the fab holds shipment records), the points split evenly across the ranks given. Give credit for each point whenever the answer shows the idea, in any wording. Cap at 30 if the answer gives no reason why one actor's picture is more complete than another's. Model answer, for the feedback, not a grading checklist: "Most complete: the frontier lab, which knows what was trained, on what data, with how much compute, and what the evaluations showed. Next: the cloud provider, whose logs and billing show how much compute the run used, when, and for which customer, but not what the model is or what data went in. Then the chip designer (NVIDIA), which knows which chips went to which customers and could report usage through on-chip features, but today sees little of how they are used. Then the fab (TSMC, in Taiwan), which knows what was fabricated, how much, and for whom, and nothing about the run itself. Least: the intelligence community, which may see the facility, its power draw and its procurement from outside, but not the workload."
force-feedback:: first
feedback-instructions:: First say whether the answer is an ordering with a claim behind it or a list. Then take the ranks whose reason is missing and give what that actor sees and what it cannot: the lab knows what was trained and on what, the cloud holds logs and billing, the fab holds shipments. If the order matches the order the lesson prints and no argument was made for it, say so plainly. Do not restate ranks the learner justified. No praise.

#### Question: Open
id:: 160e3cec-7fa2-4d1f-bb4f-d7140e91f58d
content:: Optional: Name one actor that is a capability holder and an enforcement authority at the same time, and say why that pairing should make you uneasy.
optional:: true
assessment-instructions:: Score out of 100. 35: the actor named really holds both roles at once; on this roster that is a state with a frontier program of its own, the United States or China. 65: the unease is stated as a mechanism: the same actor builds the thing and judges whether the rules about it were broken, so a finding against the rules would be a finding against itself, and it has a reason not to look hard or not to report; a bare "conflict of interest" with no account of what the conflict leads the actor to do earns 15 of these 65. Give credit for each point whenever the answer shows the idea, in any wording. Model answer, for the feedback, not a grading checklist: "The United States (or China). It is a capability holder, home to frontier labs and chip designers, and an enforcement authority, through export controls, courts and regulators. That should make you uneasy because the same actor builds the thing and judges whether the rules about it were broken: an unfavourable finding costs it twice, since it would be a finding against its own program, so it has a standing reason not to look hard or not to report. In practice the state is several institutions that do not want the same thing, so the useful next question is which institution inside it would make the finding."
force-feedback:: first
feedback-instructions:: Say whether the actor named really holds both roles at once on this roster, and whether the unease was put as a mechanism or as a label. If the answer stops at conflict of interest, name the cost: the same actor builds the thing and judges whether the rules about it were broken, so an unfavourable finding costs it twice. Then ask which institution inside that actor would make the finding, which is Table 3's point. No praise.

#### Text
content::
\### Notes and sources

The framework, the four subgoals and every mechanism quoted in the key:
M. Baker, G. Kulp, O. Marks, M. Brundage & L. Heim,
[“Verifying International Agreements on AI: Six Layers of Verification for
Rules on Large-Scale AI Development and Deployment”](https://arxiv.org/abs/2507.15916)
(2025). Unit 5 assigns the same report for its layers; this section uses its
subgoals.

The cast, the rings and the sentences that place each actor on one come from the actors page,
and the workshop above opens on that board in its key placement.

#### Text
content::
<callout title="Works cited" tone="neutral" collapse="closed">
Baker, Mauricio, Gabriel Kulp, Oliver Marks, et al. "Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment." *arXiv*, July 2025. [arxiv.org](https://arxiv.org/abs/2507.15916)
*A six-layer verification framework whose personnel-based layers map which workers can observe different violations and why disclosures still need independent confirmation. Every mechanism quoted in the key is from it.*

XLab. "1.2.2 Who Can Prove What." *Verification*, XLab, University of Chicago, 2026. [aisafetytracks.com](https://aisafetytracks.com/tracks/verification/policy-scoping/actor-edges)
*The source lesson this page adapts, including the edge exercise and its key.*
</callout>
