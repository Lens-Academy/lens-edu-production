---
title: "AI Safety vs. AI Security: Demystifying the Distinction and Boundaries"
author:
  - "Zhiqiang Lin"
  - "Huan Sun"
  - "Ness Shroff"
source_url: "https://arxiv.org/abs/2506.18932"
published: 2025-06-21
created: 2026-12-09
accessed: 2026-12-09
llm-review:
  date: 2026-12-09
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-09
    kind: "live"
description:
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

## Abstract ^abstract

Artificial Intelligence (AI) is rapidly being integrated into critical systems across various domains, from healthcare to autonomous vehicles. While its integration brings immense benefits, it also introduces significant risks, including those arising from AI misuse. Within the discourse on managing these risks, the terms “AI Safety” and “AI Security” are often used, sometimes interchangeably, resulting in conceptual confusion. This paper aims to demystify the distinction and delineate the precise research boundaries between AI Safety and AI Security. We provide rigorous definitions, outline their respective research focuses, and explore their interdependency, including how security breaches can precipitate safety failures and vice versa. Using clear analogies from message transmission and building construction, we illustrate these distinctions. Clarifying these boundaries is crucial for guiding precise research directions, fostering effective cross-disciplinary collaboration, enhancing policy effectiveness, and ultimately, promoting the deployment of trustworthy AI systems.

## Introduction ^introduction

Artificial Intelligence (AI) is increasingly embedded in critical societal domains, from autonomous vehicles navigating urban environments and medical algorithms supporting diagnostic decisions, to financial systems executing high-stakes trades (Russell 2022; Marcus and Davis 2019). While this integration offers substantial gains in efficiency and capability, it also heightens a range of risks including malicious use by adversaries, unforeseen failures with harmful consequences, and systemic disruptions that are difficult to anticipate or manage (Hendrycks et al. 2023; Bengio et al. 2025).

Complicating efforts to address these diverse risks is the inconsistent use of key terminology. In particular, the terms _AI Safety_ and _AI Security_, though central to discussions of responsible AI development, are frequently used interchangeably or inconsistently across technical and policy communities (Qi et al. 2024). For example, the recent _International AI Safety Report_ adopts a broad interpretation of AI Safety that encompasses risks from malicious use, defining safety to include preventing AI from “being used for nefarious purposes” (Bengio et al. 2025). This expanded usage reflects both the historical evolution of safety concerns, originally focused on long-term alignment and control of possible Artificial General Intelligence (AGI) systems (Bostrom 2016), and the distinct developmental trajectories of the AI safety and cybersecurity research communities (Qi et al. 2024).

Addressing AI risks effectively, however, requires a clear and consistent understanding of the boundary between these two domains. _AI Safety_ and _AI Security_ both aim to reduce harm and ensure reliable system behavior, but they originate from different conceptual foundations, target fundamentally different classes of threats, namely _unintentional system failures_ versus _intentional adversarial actions_, and rely on distinct methodological “toolboxes” (Amodei et al. 2016). However, expansive or ambiguous usage of these terms can obscure these critical distinctions, making it difficult to align appropriate technical strategies with the nature of the underlying risk.

The difference between Safety and Security can be intuitively illustrated using a classic communication model from computer networks and cryptography:

-   **Safety Concern (Unintentional Corruption):** When Alice sends a message $m$ to Bob, it might be corrupted by stochastic channel noise. To detect this, Alice can include a checksum, $S = \textnormal{CRC}(m)$. Bob then verifies integrity by checking if $\textnormal{CRC}(m') == S$ for the received message $m'$ (Tanenbaum and Wetherall 2010). This addresses accidental modifications but is ineffective against intelligent adversaries who can recompute $S$ for an altered $m$. The “toolbox” here involves error-detection and correction codes.
    
-   **Security Concern (Intentional Manipulation):** An intelligent adversary, Eve, might deliberately try to intercept or alter $m$. Alice would then apply cryptographic measures, such as a Message Authentication Code (MAC), $S = \textnormal{MAC}(m, k)$, using a shared secret key $k$, or encrypt the message for confidentiality (Katz and Lindell 2007). Bob uses $k$ to verify integrity and authenticity. The “toolbox” here is cryptography.
    

This analogy illustrates a central theme: _Safety_ is concerned with mitigating risks from non-malicious failure modes, such as software bugs, specification errors, or misaligned objectives; whereas _Security_ addresses adversarial threats arising from deliberate attempts to subvert, manipulate, or exfiltrate from AI systems. We advocate the AI Safety and AI Security to adopt such a similar central theme. Clearly distinguishing these domains is essential for developing context-appropriate safeguards and fostering effective collaboration among safety, security, and policy communities. Without such clarity, research efforts can become diluted, policy responses misaligned, and deployed systems less trustworthy (Brundage et al. 2020).

For example, an autonomous vehicle might be considered safe under normal conditions yet remain insecure (vulnerable to remote hacking (Koscher et al. 2010)), while a medical AI system may be secure against data breaches but unsafe due to embedded biases (Mehrabi et al. 2021). Moreover, determining whether a particular misuse of AI constitutes a safety or a security failure further illustrates the complexity of their intersection.

Clarifying the AI Safety versus AI Security distinction is therefore not merely an academic exercise; it has significant practical implications for responsible AI development and governance. This clarity facilitates:

-   **Precise Research Directions:** Enabling focused research with tailored methodologies (e.g., robust testing and ethical alignment for safety; adversarial modeling and cryptographic defenses for security).
    
-   **Strategic Resource Allocation:** Enabling organizations, such as funding agencies and philanthropic foundations to more effectively prioritize and allocate resources towards mitigating specific AI risk categories, encompassing both unintentional safety risks (e.g., from system flaws or alignment issues) and intentional security threats (e.g., from adversarial attacks or deliberate misuse).
    
-   **Effective Policy and Governance:** Empowering policymakers to craft targeted regulatory frameworks (e.g., safety regulations emphasizing pre-deployment testing and model robustness; security regulations mandating cybersecurity standards and incident response) (Floridi et al. 2018).
    
-   **Coherent Cross-Disciplinary Collaboration:** Fostering unified dialogue among diverse stakeholders including the AI and cybersecurity communities across technical, ethical, legal, and societal domains.
    
-   **Enhanced Public Trust and Acceptance:** Building societal trust through clear communication about how both accidental harm and malicious attacks are addressed.
    

In essence, AI Safety should prioritize preventing unintended harm and ensuring ethical, reliable operation. AI Security should prioritize defending against malicious actors and protecting AI assets from intentional compromise.

This paper aims to demystify these concepts. We first explore the historical context of AI risk terminology (§[[#^terminological-landscape-and-historical|2]]). We then propose our core, intent-based definitions for AI Safety and AI Security (§[[#^core-definitions-safety-vs|3]]). Subsequently, we analyze their fundamental distinctions and interplay (§[[#^distinctions-and-interplay|4]]). We then identify distinct research agendas and protective mechanisms (§[[#^key-research-focuses-and|5]]), illustrating these concepts with a building analogy, present case studies (§[[#^case-studies|6]]), and discuss the convergence towards unified risk management (§[[#^towards-unified-ai-risk|7]]). Our goal is to crystallize understanding and guide more effective strategies for managing AI risks.

## Terminological Landscape and Historical Context ^terminological-landscape-and-historical

The current discourse on AI risks often employs “AI Safety” and “AI Security” with varied and sometimes overlapping meanings. Understanding the historical evolution of these terms within the AI community helps contextualize why “AI Safety” has occasionally been used as an encompassing term and why a clearer delineation, as proposed in this paper, is now beneficial.

### Evolution of “AI Safety” as a Broad Term ^evolution-of-ai-safety

Early concerns regarding the safety of AI, particularly prominent from the mid-2000s, were significantly shaped by discussions surrounding the potential long-term impacts of hypothetical Artificial General Intelligence (AGI) or superintelligence (Bostrom 2016). The primary objective of what became known as the field of “AI Safety” was to ensure that such powerful future systems would remain beneficial to humanity, focusing on challenges like value alignment, controllability, and the prevention of catastrophic unintended consequences (Russell 2022). In this context, “safety” broadly referred to protecting humanity from powerful AI systems that might behave in ways harmful to human interests (whether due to internal flaws or unforeseen interactions) rather than focusing narrowly on defense against malicious human attackers, as in traditional cybersecurity.

Foundational work in more contemporary AI safety, such as Amodei _et al_.’s “_Concrete Problems in AI Safety_” centered on preventing “accidents” in machine learning systems, issues like avoiding negative side effects, ensuring safe exploration, and building scalable oversight, while acknowledging security (protection against malicious actors) as a distinct but closely related field (Amodei et al. 2016). As AI capabilities have matured and become more widely deployed, the spectrum of recognized risks has broadened. Some parts of the AI community continued to use “AI Safety” as an umbrella term to cover a wide array of potential AI-induced harms. This is evidenced by major publications like the 2025 “_International AI Safety Report_” which includes “Risks from malicious use” (e.g., cyber offence, disinformation) under its broad definition of AI safety, specifically encompassing the prevention of AI “_being used for nefarious purposes_” (Bengio et al. 2025).

### The Case for Delineation in a Maturing Field ^the-case-for-delineation

The Qi _et al_. (2024) preprint, “_AI Risk Management Should Incorporate Both Safety and Security_” highlights that “_AI safety and AI security have also developed somewhat separately, with more emphasis on different objectives,_” and crucially, that “_definitions of ‘safety’ and ‘security’ themselves are often inconsistent and lack consensus across communities_” (Qi et al. 2024). That work points out that some researchers explicitly place security problems (like adversarial robustness) within the ambit of AI safety (Hendrycks et al. 2022), while others maintain clear distinctions or even propose alternative hierarchical relationships (Thacker).

While a broad, encompassing use of “AI Safety” can be useful for general public discourse or high-level policy initiatives aiming for comprehensive risk mitigation, the increasing sophistication of AI systems and the growing diversity of associated threats now call for greater terminological precision. As AI systems become more deeply embedded in critical infrastructure and daily life, the specific nature of risks, whether they stem from an AI’s inherent (though unintended) behavioral flaws or from deliberate, external adversarial intent, requires distinct analytical tools, mitigation strategies, and often, different sets of expertise. Qi et al. (2024) further argue that learning from other established sectors (like aviation or nuclear power), where safety (against accidents) and security (against malicious acts) are often distinguished, can inform a more robust approach to AI risk management by ensuring that both distinct sets of objectives are unambiguously addressed (Qi et al. 2024). This paper builds on such calls for clarity by proposing and utilizing a framework centered on this fundamental distinction of intent.

## Core Definitions: Safety vs. Security ^core-definitions-safety-vs

Historically, the terms _safety_ and _security_ possess well-established meanings within engineering and system design. Broadly, **safety** pertains to shielding from unintentional harm, typically achieved through designs minimizing accidental failures and ensuring benign outcomes under normal or foreseeably perturbed conditions (Leveson 2012). **Security**, in contrast, implies protection from intentional harm, entailing freedom from threats arising from deliberate attacks, unauthorized access, or other forms of malicious exploitation, traditionally achieved through defensive measures against adversaries (Anderson 2020).

When applied to AI, these concepts acquire additional nuance due to AI’s learning capabilities, autonomy, and potential for emergent behaviors (Russell 2022). Given their foundational importance, we propose the following precise definitions to clearly delineate AI Safety and AI Security.

### AI Safety ^ai-safety

**Definition 1** (AI Safety). _AI Safety is the property of an AI system to avoid causing unintended harmful outcomes to individuals, environments, or institutions, despite uncertainties in inputs, goals, training data, or deployment conditions._

Elaborating on this, AI Safety seeks to answer the critical question: _“Does the AI system operate as it ought to, reliably avoiding harmful outcomes, even in complex, dynamic, and unpredictable non-adversarial environments?”_ It aims to ensure that AI systems operate reliably and beneficially in accordance with human intent and values (Amodei et al. 2016), particularly in the presence of uncertainty, complexity, or incomplete specification. Another characterization is the prevention of _“unintentional harm to life or critical systems.”_ As illustrated in Figure 1, key concerns within AI Safety include achieving robustness to distributional shifts, mitigating undesirable emergent behaviors, ensuring ethical alignment (to prevent, for example, an AI from misinterpreting instructions leading to harmful outcomes that could be construed as misuse), enabling safe exploration, developing methods for reliable oversight and control, and, critically, addressing potential long-term, large-scale risks up to and including **existential threats to human beings** (Hendrycks et al. 2023; Bostrom 2016).

Such severe risks are theorized to arise, for instance, from future advanced AI systems malfunctioning catastrophically or pursuing misaligned objectives with super-human capabilities, potentially leading to irreversible, widespread harm if not adequately managed from early stages. The profound gravity of these potential high-consequence, low-probability events has arguably contributed significantly to the prominence and broad scope attributed to “AI Safety” in international discourse and influential reports, such as the “International AI Safety Report” (Bengio et al. 2025), which often frame “safety” as an all-encompassing effort to manage the full spectrum of risks from advanced AI. This domain is fundamentally **survival-centric**: its primary objective is to prevent physical, psychological, or systemic harm, from immediate failures to potential existential dangers, to individuals, society, or crucial ecosystems, especially where AI systems possess high autonomy.

Conceptual Essence of AI Safety: Focuses on preventing unintended harm from internal system properties, design flaws, and non-malicious interactions.

### AI Security ^ai-security

**Definition 2** (AI Security). _AI Security is the property of an AI system to remain resilient against intentional attacks on its data, algorithms, or operations, preserving its confidentiality, integrity, and availability in the presence of adversarial actors._

Elaborating further, the AI security challenge fundamentally involves the interplay of three key elements:

-   an **Asset** of value, which in the AI context can include the model itself (its architecture and weights), proprietary training or operational data, the computational infrastructure, the intellectual property embodied in the system, or the critical functions the AI performs;
    
-   an intentional **Adversary** (e.g., malicious hackers, criminal organizations, state-sponsored actors, or malicious insiders) who seeks to cause harm, achieve unauthorized objectives, or disrupt operations;
    
-   and a **Vulnerability**, which is an exploitable weakness in the AI system’s design, implementation, data handling, or operational environment that an adversary can leverage.
    

This field thus tackles critical questions such as: _“Can an attacker (the Adversary) manipulate the AI’s behavior (an Asset) by exploiting a Vulnerability, steal its model, or poison its data?”_ AI Security, as formally defined by Bengio et al., is _“the property of being resilient to technical interference, such as cyberattacks or leaks of the underlying model’s source code”_ (Bengio et al. 2025). It defends against such intentional exploitation using a variety of adversary-centric methodologies. These include protecting against data-level attacks (e.g., poisoning training data (Biggio et al. 2012), model inversion to recover sensitive training inputs (Fredrikson et al. 2015), or membership inference attacks to determine if specific data was used in training (Shokri et al. 2017)) and model-level attacks (e.g., evasion attacks that cause misclassification at inference time (Goodfellow et al. 2014), or model extraction to steal the proprietary model (Tramèr et al. 2016)), as illustrated in Figure 2. Effective AI security aims to protect the Confidentiality, Integrity, and Availability (CIA triad) of AI assets and requires robust defenses such as cryptographic techniques, strong authentication and authorization mechanisms, rigorous input sanitization (crucial against attacks like prompt injection), secure software development practices, and resilient system architectures.

Conceptual Essence of AI Security: Focuses on protecting the AI system from intentional, malicious external attacks and exploitation, including techniques like prompt injection.

## Distinctions and Interplay ^distinctions-and-interplay

With core definitions established, delineating their fundamental distinctions and exploring their complex interrelationships is crucial for developing comprehensive strategies for trustworthy AI. The classification of AI misuse, for instance, often depends critically on these distinctions.

### The Fundamental Distinction: Intentional vs. Unintentional Threats ^the-fundamental-distinction-intentional

The primary distinction between AI Safety and AI Security lies in the **origin and nature of the risk**, which directly impacts how instances of AI misuse are categorized:

-   **AI Safety** addresses risks from _accidental_ or _unintended_ behaviors. These can stem from system malfunctions, distributional shifts, design flaws, inherent biases, misaligned objectives, or ethical oversights. Misuse in a safety context occurs when the AI, due to these internal shortcomings, produces harmful or undesirable outcomes even under normal operational assumptions or foreseeable (non-hostile) usage patterns (e.g., an LLM generating factually incorrect medical advice due to limitations in its training data, relied upon by a user). The “adversary” here is often complexity, uncertainty, or an incomplete understanding of emergent behaviors.
    
-   **AI Security** confronts risks from _intentional_ or _adversarial_ actions by malicious actors aiming to exploit system weaknesses for harmful purposes. This includes attackers who seek to deceive, manipulate, exfiltrate, or sabotage AI systems. Misuse in a security context involves deliberate exploitation; a prime example is an attacker using prompt injection techniques to force an LLM to bypass its safety filters and generate malicious code or disinformation (Greshake et al. 2023).
    

Comprehending this divide is paramount for selecting appropriate mitigation strategies and developing AI systems that are both _safe by design_ and _secure by default_.

### Interdependencies and Relationships ^interdependencies-and-relationships

AI Safety and AI Security, while distinct, are deeply intertwined and interdependent, as shown in Figure 3. Their dynamic relationship is critical for overall system trustworthiness, particularly when considering AI misuse and specific attack vectors like prompt injection.

-   **Security as a Prerequisite for Safety (Security $\rightarrow$ Safety):** Security failures can directly cause safety incidents. An attacker hijacking an autonomous vehicle (security breach) can cause a crash (safety failure) (Koscher et al. 2010). Similarly, a successful prompt injection attack (a security breach) against an LLM can lead to the generation of harmful misinformation or instructions, directly impacting user safety. Robust security is often foundational for reliable safety, as safety mechanisms themselves can be targets for adversarial subversion (Qi et al. 2024).
    
-   **Safety Vulnerabilities Creating Security Risks (Safety $\rightarrow$ Security):** Inherent safety flaws can become exploitable security risks. Predictable biases in an AI (a safety flaw) might be exploited by adversaries for targeted disinformation. An AI system with poor input validation capabilities or an overly trusting nature due to misaligned safety objectives (an alignment problem representing a safety vulnerability) is more susceptible to manipulation through techniques such as prompt injection. Attackers can exploit these safety weaknesses to extract sensitive information or coerce the system into performing unauthorized actions.
    
-   **The Adversarial Cycle and Feedback Loops:** Interactions between safety and security can create an “adversarial cycle”. An attacker might exploit a known safety flaw (e.g., a model’s tendency towards a specific type of harmful generation when prompted in certain ways). A subsequent patch or safety fix might then inadvertently introduce new safety risks or, critically, different security vulnerabilities (e.g., a new, more subtle bypass for prompt injection defenses), necessitating ongoing, adaptive risk management.
    
-   **Tensions, Trade-offs, and Synergies:** Enhancing one domain can create tensions with the other. Increased transparency for safety (debugging, trust) might reveal model vulnerabilities for security (Gunning et al. 2019). Aggressive adversarial training for security might reduce model accuracy or fairness on benign inputs (safety concerns). However, synergies exist; techniques improving general model robustness can benefit both safety and security.
    

Achieving comprehensively trustworthy AI necessitates an integrated approach, considering both safety and security holistically throughout the AI system lifecycle (National Institute of Standards and Technology 2023).

Distinctions and Interplay of AI Safety and AI Security. Misuse often lies at the intersection, influenced by both unintentional system flaws (safety) and intentional exploitation (security).

## Key Research Focuses and Protective Mechanisms ^key-research-focuses-and

The distinct natures of AI Safety and AI Security drive different research priorities and protective mechanisms (guardrails). These guardrails keep AI operations within desired boundaries, analogous to how both structural engineering and security systems protect buildings (illustrated in Figure 4).

### AI Safety: Preventing Unintended Harm ^ai-safety-preventing-unintended

Like architects ensuring a building’s structural integrity, AI Safety research aims to build inherently sound, beneficial, and human-aligned systems, preventing unintentional harm or misaligned behavior. The goal is ensuring AI systems “_do what they are supposed to do and do not cause unintended harm_” (Amodei et al. 2016). Key areas:

-   **Alignment with Human Values:** Ensuring AI goals match human intentions (Gabriel 2020), like designing hospitals for patient care rather than aesthetics. _Mechanisms:_ RLHF (Ouyang et al. 2022), Constitutional AI (Bai et al. 2022), and content moderation filters.
    
-   **Robustness to Non-Adversarial Challenges:** Maintaining performance under natural distribution shifts (Hendrycks et al. 2019), like buildings enduring storms. _Mechanisms:_ Operational constraints, confidence thresholds.
    
-   **Transparency and Interpretability (XAI):** Critical for debugging and accountability (Gunning et al. 2019), mirroring how building blueprints enable maintenance. Techniques include LIME (Ribeiro et al. 2016) for local explanations and SHAP (Lundberg and Lee 2017) for feature importance.
    
-   **Mitigating Ethical Risks:** Addressing biases that cause unfair impacts (Mehrabi et al. 2021), analogous to ensuring building accessibility. Considers diverse human values (Barocas et al. 2019).
    
-   **Fail-Safes and Control:** Emergency shutdown mechanisms (Orseau and Armstrong 2016) like a building’s sprinkler systems. Ensures safe interruptibility (Amodei et al. 2016).
    
-   **Long-Term Risk Mitigation:** Managing existential risks from advanced AI (Bostrom 2016), similar to earthquake-proofing skyscrapers. Addresses power-seeking behaviors (Carlsmith 2022).
    

Building analogy showing AI Safety (structural integrity) versus AI Security (protection systems).

### AI Security: Defending Against Attacks ^ai-security-defending-against

Like security systems protecting buildings from intruders, AI Security research focuses on protecting AI systems from intentional, malicious attacks and deliberate exploitation, aiming to “protect AI systems against deliberate threats, exploitation, and misuse”. Key areas:

-   **Adversarial Robustness:** Defending against evasion attacks (Goodfellow et al. 2014) and prompt injections (Greshake et al. 2023), akin to tamper-proof locks. _Mechanisms:_ Input sanitization, adversarial training (Madry et al. 2018), circuit breakers (Zou et al. 2024).
    
-   **Data Integrity:** Preventing training data poisoning (Biggio et al. 2012; Shafahi et al. 2018) like securing construction materials. _Mechanisms:_ Data validation, strong encryption.
    
-   **Model Protection:** Preventing model theft (Tramèr et al. 2016) similar to safeguarding architectural patents. Techniques include watermarking (Uchida et al. 2017).
    
-   **Access Control:** Implementing NIST standards (National Institute of Standards and Technology 2020) like building security badges. Includes red teaming (Ganguli et al. 2022).
    
-   **Resilience:** Maintaining operations during attacks (Akuthota and Bhargava 2025), analogous to backup generators.
    
-   **Secure Supply Chains:** Protecting model pipelines (Souppaya et al. 2022) like vetting building contractors.
    

### Safety-Security Synergy ^safety-security-synergy

The building analogy reveals profound interdependencies between safety and security that mirror real-world AI system requirements. These dimensions are not merely complementary but mutually reinforcing:

-   **Transparency Enables Security:** Just as building inspection panels allow security personnel to verify structural integrity, interpretable AI models (Gunning et al. 2019) (safety feature) enable the detection of adversarial manipulations (Carlini and Wagner 2017) (security threat). The explainability provided by techniques like SHAP (Lundberg and Lee 2017) serves dual purposes: facilitating model debugging (safety) while exposing potential attack vectors (security).
    
-   **Fail-Safes Need Protection:** Emergency shutdown mechanisms (Orseau and Armstrong 2016) (critical safety components) themselves require robust cybersecurity measures. This mirrors how a building’s fire suppression system (safety) must be protected against tampering (security). Without such protection, safety mechanisms can become single points of failure vulnerable to exploitation.
    
-   **Complete Solution:** The most secure bank vault becomes useless if its foundation is unsound, while the most stable structure provides little protection without locks. Similarly, AI systems require both intrinsic safety through alignment (Gabriel 2020) and robustness (Hendrycks et al. 2019) _and_ active defenses such as adversarial training (Madry et al. 2018) and access controls.
    

This synergy manifests most clearly in edge cases: a building’s earthquake-resistant design (safety) matters little if attackers can disable its structural monitors (security), just as an AI’s ethical constraints (safety) are void if prompt injections (Greshake et al. 2023) bypass them (security).

##### The Fundamental Principle. ^the-fundamental-principle

Neither dimension can compensate for deficiencies in the other. A structurally sound building (safe) remains vulnerable to burglary (insecure), while a heavily fortified one (secure) becomes dangerous with faulty wiring (unsafe). This duality necessitates that _all AI systems achieve both rigorous safety-by-design and comprehensive security protections_ to be truly trustworthy. The most robust systems, like the safest buildings, integrate these considerations from initial design through operational deployment.

## Case Studies ^case-studies

The safety/security distinction and interplay become evident in real-world AI applications. The table below summarizes these distinct focuses.

| **Domain** | **AI Safety Focus (Preventing Unintended Harm & Misuse from Inherent Flaws)** | **AI Security Focus (Preventing Malicious Threats & Intentional Misuse)** |
| --- | --- | --- |
| Healthcare AI | Ensuring clinical reliability and diagnostic accuracy; mitigating ethical biases; maintaining robustness against rare medical cases (Topol 2019). | Protecting patient data privacy; ensuring data/model integrity against poisoning (Finlayson et al. 2019); defending diagnostic tools against adversarial attacks; securing AI-driven medical devices from tampering. |
| Autonomous Vehicles | Prioritizing accident prevention via robust perception in edge cases (Koopman 2022); ensuring fail-safe operations; addressing ethical decision-making in unavoidable collisions (Bonnefon et al. 2016). | Building resilience against cyberattacks targeting vehicle controls (Koscher et al. 2010); ensuring sensor integrity against spoofing; maintaining system availability against denial-of-service on V2X communication. |
| LLM Chatbots | Mitigating hallucinations and misinformation; preventing discriminatory or toxic outputs due to alignment failures (Weidinger et al. 2021); ensuring alignment with human values and avoiding generation of inherently harmful instructions. | Defending against prompt injection and jailbreaking used by attackers to bypass safety filters and deliberately misuse the LLM (Greshake et al. 2023); ensuring confidentiality of data; preventing intentional misuse for generating disinformation or malicious code (Bommasani et al. 2021; Carlini et al. 2021). |

More specifically, in **Healthcare AI**, a safety issue might be an AI misclassifying an X-ray due to image artifacts (unintended harm from system flaws). A security issue involves an attacker poisoning training data to skew diagnoses or stealing patient records.

For **Autonomous Vehicles (AVs)**, safety engineering ensures reliable perception in edge cases (e.g., sudden downpours). Security addresses threats like hackers spoofing GPS signals or remotely disabling brakes (Koscher et al. 2010).

With **Large Language Model (LLM) Chatbots**, safety ensures accurate, harmless responses, avoiding bias. Security defends against prompt injection to generate malicious content or extract confidential data.

These examples highlight that safety addresses an AI’s inherent capacity to “do no harm,” while security protects it from intentional malice.

## Towards Unified AI Risk Management ^towards-unified-ai-risk

While AI Safety and AI Security are distinct disciplines, genuinely trustworthy AI systems necessitate their convergence within a unified risk management framework (Qi et al. 2024). The exposure of security vulnerabilities in safety-aligned models underscores this intricate interplay. Effectively addressing AI’s multifaceted risks requires moving beyond siloed approaches to a holistic strategy that unambiguously integrates both safety and security considerations throughout the AI lifecycle. This involves several key pillars, as illustrated in Figure 5:

Conceptual Framework for Unified AI Risk Management, integrating AI Safety and AI Security principles, supported by key pillars to achieve Trustworthy AI.

-   **Holistic Frameworks and Standards:** Adopting comprehensive risk management frameworks explicitly accounting for both safety and security perspectives is paramount (Qi et al. 2024). Key resources include the NIST AI RMF (National Institute of Standards and Technology 2023) and guidance from National AI Safety Institutes (e.g., the ones from UK and US). Developing international standards and leveraging diverse historical knowledge remains vital.
    
-   **Co-Design Principles (Safety-and-Security-by-Design):** Embedding safety and security considerations from the outset of AI system design is crucial (Cavoukian 2009), accounting for differing threat models and problem framings. Practices include:
    
    -   Comprehensive red teaming probing both safety failures and security vulnerabilities (Brundage et al. 2020; Ganguli et al. 2022).
        
    -   Adversarial training to improve security robustness and understand its interplay with robustness against natural distribution shifts (Madry et al. 2018).
        
    -   Implementing secure fail-safe mechanisms with tamper-proof reversion protocols.
        
-   **Integrated Technical and Organizational Safeguards:** Implementing complementary technical (e.g., robust V&V, PETs, secure MLOps) and organizational measures (e.g., governance, integrated incident response, accountability, audits). Real-time monitoring should detect both safety-critical anomalies and security compromise indicators.
    
-   **Cross-functional and Multidisciplinary Teams:** Assembling teams with diverse expertise including AI developers, safety engineers, cybersecurity experts, ethicists, legal professionals, and social scientists (Floridi et al. 2018) for comprehensive risk management.
    

Furthermore, a unified approach must actively bridge safety and security by acknowledging their interplay. As highlighted by Qi et al. (Qi et al. 2024), robust security is often a critical precondition for safety, as safety measures themselves (e.g., content filters in LLMs meant to prevent unsafe outputs) can be adversarially invalidated by security attacks like prompt injection. However, stakeholders must also recognize potential technical tensions; for instance, some forms of adversarial training might enhance security but reduce benign alignment (a safety concern). Navigating these dependencies and potential conflicts is imperative for a balanced, holistic risk management strategy.

The overarching goal is to cultivate an ecosystem where AI systems are engineered to be inherently “safe by design” (minimizing unintended harm) and concurrently “secure by default” (fortified against malicious exploitation). This dual focus is indispensable for fostering responsible innovation while safeguarding public trust.

## Conclusion ^conclusion

The distinction between AI Safety and AI Security is critical for navigating AI development and deployment. AI Safety primarily focuses on preventing unintentional harm and ensuring AI systems operate as intended (“survival by design”). AI Security, conversely, defends AI systems against intentional, malicious threats (“defense by default”).

While distinct, they are interdependent. Security lapses can lead to safety failures, as when attacks like prompt injection bypass an LLM’s safety measures. Conversely, unaddressed safety vulnerabilities can become attack vectors for malicious misuse. Both concepts are ultimately human-centric.

By demystifying these terms and their boundaries, particularly clarifying how AI misuse and attacks relate to safety or security, we can foster more targeted research, develop effective governance, and ultimately build AI systems that are robustly safe and demonstrably secure. This clarity is paramount for realizing AI’s full potential responsibly.

<hide>

## Acknowledgment ^acknowledgment

We would like to thank Neil Gong, Xiaojun Jia, Byoungyoung Lee, Zhenkai Liang, Brendan Saltaformaggio, Carter Yagemann, and Xu Yuan for helpful discussions and feedback on an early draft of the paper. This research was partially supported by NSF CAREER #1942980, NSF CNS #2112471, and the Schmidt Sciences Safety Science award.

## References ^references

-   Uday Chandra Akuthota and Lava Bhargava. The role of machine and deep learning in modern intrusion detection systems: A comprehensive review. _Computers and Electrical Engineering_, 124: 110318, 2025. ISSN 0045-7906. .
    
-   Dario Amodei, Chris Olah, Jacob Steinhardt, Paul F. Christiano, John Schulman, and Dan Mané. Concrete problems in ai safety. _arXiv preprint arXiv:1606.06565_, 2016.
    
-   Ross J. Anderson. _Security Engineering: A Guide to Building Dependable Distributed Systems_. Wiley, 3rd edition, 2020.
    
-   Yuntao Bai, Saurav Kadavath, Sandipan Kundu, Amanda Askell, Jackson Kernion, Andy Jones, Anna Chen, Anna Goldie, Azalia Mirhoseini, Cameron McKinnon, et al. Constitutional ai: Harmlessness from ai feedback. _arXiv preprint arXiv:2212.08073_, 2022.
    
-   Solon Barocas, Moritz Hardt, and Arvind Narayanan. _Fairness and Machine Learning: Limitations and Opportunities_. fairmlbook.org, 2019. [http://www.fairmlbook.org](http://www.fairmlbook.org/).
    
-   Yoshua Bengio et al. International AI safety report: The international scientific report on the safety of advanced AI. Technical report, Produced with support from the UK Government, for the AI Safety Summit initiatives, January 2025.
    
-   Battista Biggio, Blaine Nelson, and Pavel Laskov. Poisoning attacks against support vector machines. In _Proceedings of the 29th International Conference on Machine Learning (ICML)_, 2012.
    
-   Rishi Bommasani, Drew A Hudson, Ehsan Adeli, Russ Altman, Simran Arora, Sydney von Arx, Michael S Bernstein, Jeannette Bohg, Antoine Bosselut, Emma Brunskill, et al. On the opportunities and risks of foundation models. _arXiv preprint arXiv:2108.07258_, 2021.
    
-   Jean-François Bonnefon, Azim Shariff, and Iyad Rahwan. The social dilemma of autonomous vehicles. _Science_, 352 (6293): 1573–1576, 2016. .
    
-   Nick Bostrom. _Superintelligence: Paths, Dangers, Strategies_. Oxford University Press, 2016.
    
-   Miles Brundage, Shahar Avin, Jasmine Wang, Haydn Belfield, Gretchen Krueger, Gillian Hadfield, Heidy Khlaaf, Jingying Yang, Helen Toner, Ruth Fong, Tegan Maharaj, Pang Wei Koh, Sara Hooker, Jade Leung, Andrew Trask, Emma Bluemke, Cullen O’Keefe, Mark Koren, Théo Ryffel, J. B. Rubinovitz, Tamay Besiroglu, Federica Carugati, Jack Clark, Peter Eckersley, Sarah de Haas, Maritza Johnson, Ben Laurie, Alex Ingerman, Igor Krawczuk, Amanda Askell, Rosario Cammarota, Andrew Lohn, David Krueger, Charlotte Stix, Peter Henderson, et al. Toward trustworthy ai development: Mechanisms for supporting verifiable claims. _arXiv preprint arXiv:2004.07213_, 2020.
    
-   Nicholas Carlini and David Wagner. Towards evaluating the robustness of neural networks. In _Proceedings of the IEEE Symposium on Security and Privacy (S&P)_, 2017.
    
-   Nicholas Carlini, Florian Tramer, Eric Wallace, Matthew Jagielski, Ariel Herbert-Voss, Katherine Lee, Adam Roberts, Tom Brown, Dawn Song, Ulfar Erlingsson, et al. Extracting training data from large language models. In _30th USENIX security symposium_, pages 2633–2650, 2021.
    
-   Joseph Carlsmith. Is power-seeking ai an existential risk? _arXiv preprint arXiv:2206.13353_, 2022.
    
-   Ann Cavoukian. Privacy by design: The 7 foundational principles. _Information and privacy commissioner of Ontario, Canada_, 2009.
    
-   Samuel G. Finlayson, John D. Bowers, Joichi Ito, Jonathan L. Zittrain, Andrew L. Beam, and Isaac S. Kohane. Adversarial attacks on medical machine learning. _Science_, 363 (6433): 1287–1289, 2019. .
    
-   Luciano Floridi, Josh Cowls, Monica Beltrametti, Raja Chatila, Patrice Chazerand, Virginia Dignum, Christoph Luetge, Robert Madelin, Ugo Pagallo, Francesca Rossi, et al. Ai4people—an ethical framework for a good ai society: opportunities, risks, principles, and recommendations. _Minds and machines_, 28: 689–707, 2018.
    
-   Matt Fredrikson, Somesh Jha, and Thomas Ristenpart. Model inversion attacks that exploit confidence information and basic countermeasures. In _Proceedings of the 22nd ACM SIGSAC conference on computer and communications security_, pages 1322–1333, 2015.
    
-   Iason Gabriel. Artificial intelligence, values, and alignment. _Minds and Machines_, 30: 411–437, 2020.
    
-   Deep Ganguli, Liane Lovitt, Jackson Kernion, Amanda Askell, Yuntao Bai, Saurav Kadavath, Ben Mann, Ethan Perez, Nicholas Schiefer, Kamal Ndousse, et al. Red teaming language models to reduce harms: Methods, scaling behaviors, and lessons learned. _arXiv preprint arXiv:2209.07858_, 2022.
    
-   Ian J. Goodfellow, Jonathon Shlens, and Christian Szegedy. Explaining and harnessing adversarial examples. _arXiv preprint arXiv:1412.6572_, 2014.
    
-   Kai Greshake, Sahar Abdelnabi, Shailesh Mishra, Christoph Endres, Thorsten Holz, and Mario Fritz. Not what you’ve signed up for: Compromising real-world llm-integrated applications with indirect prompt injection. In _Proceedings of the 16th ACM Workshop on Artificial Intelligence and Security_, 2023.
    
-   David Gunning, Mark Stefik, Jaesik Choi, Timothy Miller, Simone Stumpf, and Guang\-Zhong Yang. —explainable artificial intelligence. _Science Robotics_, 4 (37), 2019. .
    
-   Dan Hendrycks, Kevin Zhao, Steven Basart, Jacob Steinhardt, and Dawn Song. Natural adversarial examples. _arXiv preprint arXiv:1907.07174_, 2019.
    
-   Dan Hendrycks, Nicholas Carlini, John Schulman, and Jacob Steinhardt. Unsolved problems in ml safety, 2022. URL [https://arxiv.org/abs/2109.13916](https://arxiv.org/abs/2109.13916).
    
-   Dan Hendrycks, Mantas Mazeika, and Thomas Woodside. An overview of catastrophic ai risks. _arXiv preprint arXiv:2306.12001_, 2023.
    
-   Jonathan Katz and Yehuda Lindell. _Introduction to modern cryptography: principles and protocols_. Chapman and hall/CRC, 2007.
    
-   Philip Koopman. _How safe is safe enough?: Measuring and predicting Autonomous Vehicle Safety_. .
    
-   Karl Koscher, Alexei Czeskis, Franziska Roesner, Shwetak Patel, Tadayoshi Kohno, Stephen Checkoway, Damon McCoy, Brian Kantor, Danny Anderson, Hovav Shacham, and Stefan Savage. Experimental security analysis of a modern automobile. In _Proceedings of the IEEE Symposium on Security and Privacy (S&P)_, pages 447–462, 2010.
    
-   Nancy G. Leveson. _Engineering a Safer World: Systems Thinking Applied to Safety_. The MIT Press, 2012. .
    
-   Scott M. Lundberg and Su-In Lee. A unified approach to interpreting model predictions. _Advances in Neural Information Processing Systems_, 30, 2017.
    
-   Aleksander Mądry, Aleksandar Makelov, Ludwig Schmidt, Dimitris Tsipras, and Adrian Vladu. Towards deep learning models resistant to adversarial attacks. _International Conference on Learning Representations (ICLR)_, 2018.
    
-   Gary Marcus and Ernest Davis. _Rebooting AI: Building Artificial Intelligence We Can Trust_. Vintage Books, 2019.
    
-   Ninareh Mehrabi, Fred Morstatter, Nripsuta Saxena, Kristina Lerman, and Aram Galstyan. A survey on bias and fairness in machine learning. _ACM Computing Surveys_, 54 (6): 1–35, 2021.
    
-   National Institute of Standards and Technology. Security and privacy controls for information systems and organizations. Technical Report Revision 5, U.S. Department of Commerce, September 2020.
    
-   National Institute of Standards and Technology. Artificial intelligence risk management framework (ai rmf 1.0). Technical report, U.S. Department of Commerce, 2023.
    
-   Laurent Orseau and Stuart Armstrong. Safely interruptible agents. _Proceedings of the Thirty-Second Conference on Uncertainty in Artificial Intelligence (UAI)_, 2016.
    
-   Long Ouyang, Jeffrey Wu, Xu Jiang, Diogo Almeida, Carroll Wainwright, Pamela Mishkin, Chong Zhang, Sandhini Agarwal, Katarina Slama, Alex Ray, et al. Training language models to follow instructions with human feedback. _Advances in neural information processing systems_, 35: 27730–27744, 2022.
    
-   Xiangyu Qi, Yangsibo Huang, Yi Zeng, Edoardo Debenedetti, Jonas Geiping, Luxi He, Kaixuan Huang, Udari Madhushani, Vikash Sehwag, Weijia Shi, Boyi Wei, Tinghao Xie, Danqi Chen, Pin\-Yu Chen, Jeffrey Ding, Ruoxi Jia, Jiaqi Ma, Arvind Narayanan, Weijie J. Su, Mengdi Wang, Chaowei Xiao, Bo Li, Dawn Song, Peter Henderson, and Prateek Mittal. . _arXiv_, May 2024.
    
-   Marco Tulio Ribeiro, Sameer Singh, and Carlos Guestrin. “why should i trust you?”: Explaining the predictions of any classifier. _Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining_, pages 1135–1144, 2016. .
    
-   Stuart Russell. Artificial intelligence and the problem of control. _Perspectives on digital humanism_, 19: 1–322, 2022.
    
-   Ali Shafahi, W. Ronny Huang, Mahyar Najibi, Octavian Suciu, Christoph Studer, Tudor Dumitras, and Tom Goldstein. Poison frogs! targeted clean-label poisoning attacks on neural networks. _Advances in Neural Information Processing Systems_, 31, 2018.
    
-   Reza Shokri, Marco Stronati, Congzheng Song, and Vitaly Shmatikov. Membership inference attacks against machine learning models. In _Proceedings of the IEEE Symposium on Security and Privacy (S&P)_, pages 3–18, 2017.
    
-   Murugiah Souppaya, Karen Scarfone, and Donna Dodson. Secure software development framework (ssdf) version 1.1. _NIST Special Publication_, 800 (218): 800–218, 2022.
    
-   Andrew S. Tanenbaum and David J. Wetherall. _Computer Networks_. Prentice Hall, 5th edition, 2010.
    
-   Joseph Thacker. Ai security has serious terminology issues. URL [https://josephthacker.com/ai/2023/10/16/ai-security-terminology-issues.html](https://josephthacker.com/ai/2023/10/16/ai-security-terminology-issues.html).
    
-   Eric Topol. _Deep medicine: how artificial intelligence can make healthcare human again_. Hachette UK, 2019.
    
-   Florian Tramèr, Fan Zhang, Ari Juels, Michael K. Reiter, and Thomas Ristenpart. Stealing machine learning models via prediction APIs. In _Proceedings of the 25th USENIX Security Symposium_, pages 601–618, 2016.
    
-   Yusuke Uchida, Yuki Nagai, Shigeyuki Sakazawa, and Shin’ichi Satoh. Embedding watermarks into deep neural networks. In _Proceedings of the 2017 ACM on international conference on multimedia retrieval_, pages 269–277, 2017.
    
-   Laura Weidinger, John Mellor, Maribeth Rauh, Conor Griffin, Jonathan Uesato, Po-Sen Huang, Myra Cheng, Mia Glaese, Borja Balle, Atoosa Kasirzadeh, et al. Ethical and social risks of harm from language models. _arXiv preprint arXiv:2112.04359_, 2021.
    
-   Andy Zou, Long Phan, Justin Wang, Derek Duenas, Maxwell Lin, Maksym Andriushchenko, Rowan Wang, Zico Kolter, Matt Fredrikson, and Dan Hendrycks. Improving alignment and robustness with circuit breakers, 2024. URL [https://arxiv.org/abs/2406.04313](https://arxiv.org/abs/2406.04313).

</hide>
