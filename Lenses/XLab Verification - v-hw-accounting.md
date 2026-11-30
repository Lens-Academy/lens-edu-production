---
id: 'e9aefe42-bbdf-4ea0-be7f-2ee033558aa8'
title: "Accounting for Hardware: Identity, Location, Topology, and Completeness"
tldr: "A registry is not a sensor. Identity, location, cluster topology and completeness are four different claims, and the hardest one is negative: no compute existed outside the declared system. Pick three independent evidence streams that could support it."
summary_for_tutor: "Adapted from the source lesson; preserve its framing. Reading on device identity, location verification (timing and challenge-response, still an open research area), cluster topology, and completeness. Ends with the Try it open question: three evidence streams that do not share a source for the claim that all covered accelerators at Site X are registered. Do not accept the site operator's inventory, logs and declaration as three independent streams. A chip locator widget sits after the location verification excerpt: the learner moves landmark servers, changes how many report and how noisy their delays are, and watches the region consistent with every delay measurement tighten to a patch or spread across the map."
tags: [wip]
reading_minutes: 17
tutor_minutes: 8
---
#### Text
content::
\### Accounting for Hardware: Identity, Location, Topology, and Completeness

A registry of covered accelerators can support several verification tasks. It can link a device credential to an owner, facility, jurisdiction, and reporting obligation. It can also make discrepancies visible when manufacturer, shipping, customs, provider, or site records disagree.

A registry is not a sensor. It is an institutional record whose value depends on how entries are created and reconciled.

Read O’Gara et al.’s overview of hardware-enabled verification mechanisms.

#### Article
source:: [[../articles/ogara-hardware-enabled-mechanisms-for-verifying-responsible-ai-development]]
from:: ### 2.1 Overview and scope ^2-1-overview-and
to:: While this is not an exhaustive list, these mechanisms represent promising tools to enhance the governance of advanced AI systems and create incentives for international collaboration on AI safety.

#### Text
content::
\#### Identity

A device credential can help a verifier distinguish a genuine covered device from an unauthenticated substitute. The verifier still needs to know:

- Who created or certified the identity;
- Whether duplicate or counterfeit credentials are detectable;
- How ownership transfers are recorded;
- How lost, damaged, exported, or scrapped devices are handled;
- How legacy and nonparticipating hardware enters the regime;
- What evidence links the credential to the physical device being inspected.

Identity is a useful anchor for evidence from other mechanisms. It does not establish location, interconnection, use, or completeness.

\#### Location

Location-verification proposals often use network timing or challenge-response measurements. A verifier sends unpredictable challenges and checks whether response times are consistent with the claimed region. Such protocols may make some forms of remote spoofing costly, but they depend on secure time, protected processing, network conditions, calibration, and a tolerable false-positive rate. Hardware-governance surveys continue to treat robust, scalable location verification as an open research area rather than a fielded treaty capability.

<callout title="Source" tone="neutral" collapse="closed">
O’Gara et al., *Hardware-Enabled Mechanisms for Verifying Responsible AI Development*, [arXiv 2505.03742](https://arxiv.org/abs/2505.03742), 2025.
</callout>

A location claim should therefore state its resolution and error model. “Inside Country A,” “inside this data center,” and “inside this rack” are different claims.

\#### Cluster topology

A collection of individually authenticated devices is not automatically a cluster. A verifier may need to establish:

- Which devices were connected;
- Which interconnects and switches were used;
- Whether the configuration changed during the reporting period;
- Whether the workload was split across declared and undeclared devices;
- Whether the cluster definition aggregates sequential, distributed, or cross-site activity.

Current attestation support illustrates the distinction. Some configurations can report more about protected interconnects, while others attest devices independently. The treaty claim must follow the evidence, not the marketing category.

Compare the proposals for cluster configuration and location, then consider their open research questions.

#### Article
source:: [[../articles/ogara-hardware-enabled-mechanisms-for-verifying-responsible-ai-development]]
from:: ### 2.3 Verifiable cluster configuration ^2-3-verifiable-cluster
to:: Figure 5: AI Computing Cluster. Adapted from: Kulp et al. (2024).

#### Article
source:: [[../articles/ogara-hardware-enabled-mechanisms-for-verifying-responsible-ai-development]]
from:: #### 2.3.4 Open research questions ^2-3-4-open
to:: AI chips could be designed to make it possible for an external regulatory authority to securely and reliably determine their location and take policy actions based on a chip’s location. Alternatively, the chip could determine its own location and respond directly, such as restricting operation when located in an area known to be subject to export controls. There are a number of technical approaches to location verification which can be used alone or in tandem to provide location estimates that are accurate and robust against adversarial tampering.

#### Text
content::
A verifier can time how long a chip takes to answer a challenge from servers at known locations, called landmarks. Each delay sets an upper limit on how far away the chip can be, and the area consistent with every landmark is all the verifier can claim. Work the method below. Its units are illustrative, not to scale.

#### Widget
source:: [[../widgets/ogara-chip-locator]]

#### Article
source:: [[../articles/ogara-hardware-enabled-mechanisms-for-verifying-responsible-ai-development]]
from:: #### 2.4.4 Open research questions ^2-4-4-open
to:: How can this protocol be made compatible with desires for strong cybersecurity at data centers that might involve airgapping?

#### Text
content::
<callout title="Optional: Tracking AI Chips (CSET, 2026)" tone="neutral">
[Tracking AI Chips: Assessing Location Verification as an Export Control Enforcement Tool](https://cset.georgetown.edu/publication/tracking-ai-chips/), CSET (2026)

Feldgoise, Miller and Dohmen compare seven location-verification methods as tools for enforcing export controls. They find a combination of two methods works best: ping-based location verification, which is the delay-timing method in the widget above, and physical inspections as a supplement. The brief also discusses the Chip Security Act, a US bill that would require location verification for covered chips.
</callout>

#### Text
content::
\#### Completeness

The hardest claim is often negative: no relevant compute existed outside the declared system.

Attestation covers devices that participate. A registry covers devices that entered the registry. Neither proves that the fleet is complete. Completeness can draw on:

- Manufacturer and foundry production records;
- Packaging, distribution, export, customs, and shipping records;
- Provider inventories and allocation records;
- Physical inspection and device counts;
- Power, cooling, construction, procurement, and network evidence;
- Intelligence on undeclared facilities or diversion;
- Insiders who report substitution, tampering, or hidden capacity.

Hardware is therefore strongest for known, instrumented compute. Compute Verification 2, on intelligence and human mechanisms, addresses what remains when the operator never registers the device, never installs the monitor, or never submits evidence.

\#### Try it

#### Question: Open
id:: 121faa9c-cabd-43ef-ad37-7be61a16e67d
content:: The treaty body wants to support the claim: “All covered accelerators at Site X are registered and accounted for.” Choose three evidence streams that do not share the same source. For each, name the actor that produces it and one way it could fail.

A strong answer does not treat the site operator’s inventory, the site operator’s logs, and the site operator’s declaration as three independent streams.
assessment-instructions:: Score out of 100. For each of three evidence streams, 30: 10 for a stream that bears on whether every covered accelerator at Site X is registered (such as manufacturer or foundry production records, customs or shipping records, provider inventories, physical inspection and device counts, power, cooling or construction evidence, intelligence on diversion, insider reports), 10 for the actor that produces it, and 10 for one realistic way it could fail. 10: the three streams have genuinely different producers, so no single actor's error or deception runs through all of them. Cap at 40 if all three streams originate with the site operator. Give credit for each point whenever the answer shows the idea, in any wording. Model answer, for the feedback, not a grading checklist: "(1) Manufacturer and foundry production and shipment records, produced by the chip designer and its foundry (for example NVIDIA and TSMC), listing the serial numbers shipped to Site X or its suppliers. They can fail if chips were resold or diverted after shipment: they show where devices went first, not where they are now. (2) Customs and shipping records, produced by customs authorities and carriers. They can fail through mislabeled cargo or transshipment through third countries and front companies. (3) A physical inspection and device count, produced by the treaty body's inspectors. It can fail if devices are moved out before the visit or kept in rooms the inspectors are not shown. Power and cooling evidence from the utility is another good stream: a draw larger than the registered fleet needs points to unregistered devices, though on-site generation can hide it. The operator's inventory, logs and declaration are one stream, not three: an operator hiding devices would leave them out of all three."
force-feedback:: first
feedback-instructions:: The learner has just read this page and chosen three evidence streams for the claim that all covered accelerators at Site X are registered and accounted for. Check independence first: if two or all three streams come from the site operator, say so before anything else, since its inventory, logs and declaration are one stream, and an operator hiding devices would leave them out of all three. Then, for each stream, say whether it bears on registration, whether its producer is named, and whether the failure named is realistic. Streams to point to when one is weak: manufacturer or foundry shipment records (they fail when chips are resold after shipment), customs and shipping records (mislabeled cargo, transshipment), a physical inspection and device count (devices moved before the visit), utility power and cooling records (on-site generation). At full marks, confirm in one sentence. If the learner says they do not understand, give one foothold, such as asking who besides the operator would have a record of a chip arriving at Site X, rather than repeating the question. Judge only against what this page supplied. 80 to 150 words, short paragraphs, no praise.

#### Text
content::
<callout title="Works cited" tone="neutral" collapse="closed">
O'Gara, Aidan, Gabriel Kulp, Will Hodgkins, et al. "Hardware-Enabled Mechanisms for Verifying Responsible AI Development." *arXiv*, Apr. 2025. [arxiv.org](https://arxiv.org/abs/2505.03742)
*A study of hardware-enabled mechanisms for verifiable reporting of AI training activity: compute usage, cluster configuration, and workload claims.*

Feldgoise, Jacob, Kyle Miller, and Hanna Dohmen. "Tracking AI Chips: Assessing Location Verification as an Export Control Enforcement Tool." Issue brief, Center for Security and Emerging Technology, Sept. 2026. [cset.georgetown.edu](https://cset.georgetown.edu/publication/tracking-ai-chips/)
*Compares seven location-verification methods for enforcing export controls on AI chips.*

XLab. "2.1.3 Accounting for Hardware: Identity, Location, Topology, and Completeness." *Verification*, XLab, University of Chicago, 2026. [aisafetytracks.com](https://aisafetytracks.com/tracks/verification/verification-infrastructure/hardware-accounting)
*The source lesson this page adapts.*
</callout>
