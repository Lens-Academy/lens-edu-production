---
id: f9364774-5ffa-4450-ae7b-716c946b808a
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the main ways a government could use the law to regulate the companies that build the most capable AI models, and what each kind of rule is meant to achieve. The tools most often proposed are licensing, liability for harms, transparency and safety-reporting requirements, mandatory testing or auditing, and protection for whistleblowers. Know the main objection to each, and roughly how much of this is already law. As of December 2026, the laws passed are mainly about transparency and safety reporting, and no major jurisdiction licenses frontier training runs.

Calls to "regulate AI" can mean anything from asking companies to publish their safety plans to requiring a government licence before a model is trained. If you know the tools, you can see what a bill, or a company's call for legislation, would actually require, and whether it would reach the risks from the most capable models.

**What you'll be able to do:**
- Given a description of a bill, a law or a proposal, such as one of the **laws passed**, say which of the **regulatory tools** it uses (often more than one) and what it would require developers to do.
- Given one of the **regulatory tools**, say in a sentence or two how it is meant to reduce risk from frontier AI.
- Given one of the **objections**, or a remark that alludes to one, say in a sentence or two what it claims, which of the **regulatory tools** it bears on most, and what supporters of those tools reply.
- Given two of the **regulatory tools**, say what one adds that the other lacks. For example, transparency rules show what a company says it does, and whistleblower protections make it easier to find out whether it actually does it.
- Given a voluntary commitment or a company's safety framework, say which of the **regulatory tools** would make something like it binding, and what would still be left to the company.

**Regulatory tools:**
- licensing: developers need government permission, which can be refused, before training or releasing a model above some threshold
- liability: developers can be made to pay for harms their models cause, through the courts (some proposals add required insurance)
- transparency and safety-reporting requirements: publishing safety plans and reports on new models, and telling a government body about serious incidents
- mandatory testing or auditing: having models checked for dangerous capabilities before release, by a government body or approved outside auditors
- whistleblower protections: legal protection for employees who report safety risks or broken rules to the authorities

**Laws passed (as of December 2026):**
- the EU AI Act's obligations for general-purpose AI models (in force since August 2025)
- California's SB 53 (in force since January 2026)
- New York's RAISE Act (final version signed in March 2026; takes effect in January 2027)
- Illinois's Artificial Intelligence Safety Measures Act (takes effect in January 2027; annual independent audits from 2028)
- Connecticut's SB 5, narrower: protection for whistleblowers at frontier developers (in force since October 2026)

**Objections:**
- that rules written for a few large companies protect those companies from competitors (regulatory capture)
- that the worst harms couldn't be paid for after the fact, so the threat of having to pay may do little to prevent them
- that publishing and reporting don't by themselves stop a developer from doing anything
- that tests can miss what a model can do, and regulators may lack the expertise to judge the results
- that whistleblower protection works only if insiders know about a problem and are willing to speak up
- that the costs fall on careful developers and slow them down, or push development elsewhere, for little gain in safety

%% Not covered here: what specific laws say in detail ([[EU AI Act]]; [[US AI policy]]); companies' own safety rules and voluntary commitments ([[Frontier safety frameworks]]); rules on chips and data centres ([[Compute governance]]); proposals to pause or stop frontier development ([[Pause debate]]); the claim that calls for regulation serve the companies ([[AI risk as hype]]). %%

%% Why this node, and why these parts: We're including this node because binding law is the step most people in AI safety policy argue for beyond voluntary commitments, and "we need regulation" is said so often that it helps to know what the options actually are. AI governance (Module 2) gives the levers in outline; this node takes the domestic legal tools in detail. The five tools are the ones that recur in bills and policy proposals since 2023 (licensing and an oversight body in the 2023 Blumenthal–Hawley framework; liability bills; the transparency laws now in force; mandatory pre-release testing; whistleblower bills), and between them they cover the main choices: permission in advance, payment afterwards, disclosure, checking, and inside information. Each tool has a main objection that people on most sides recognise, given as a separate list so questions can ask which objection bears on which tool; the last objection (cost for little gain) applies to all of them and is how much of the opposition to regulation is put. The laws list is short and dated, because the scope note asks for a line and the point to take away is that what has been passed is mostly transparency and reporting (Illinois adds annual independent audits from 2028), and that no major jurisdiction licenses frontier training runs. The last ability connects to Frontier safety frameworks, since several of these laws turn a voluntary framework into a published, enforceable one. We left out rules on how models must be built or secured (such as cybersecurity for model weights or the ability to shut a model down), which appear inside some of these laws and belong with Securing model weights; the fight over whether federal law should override US state laws, which belongs to US AI policy; and any verdict on which tool is best, which is contested. %%

## Self-check
How well do you know the main ways governments could regulate frontier AI developers by law, and the case for and against each?
- I could take a new AI bill, say what kinds of rule it uses, and give the strongest case for and against each. → mastered
- I know a few of the kinds of rule people propose, but I'd struggle to say what each is meant to achieve or what the objections are. → check
- I know there are calls to regulate AI, but not what the proposals would actually require. → prime
- I haven't followed AI regulation. → learn

## Requires

## Helpful first
- [[AI governance]]
- [[Frontier safety frameworks]]
- [[AI evaluations]]

## Lenses
Calls to "regulate AI" can mean very different rules. Start with a survey of the tools, written in 2024 for newcomers to AI governance. The lens shows its sections "Licensing", "Third-party auditing", "Transparency requirements" and "Whistleblowing". Pay attention to what each tool asks of developers and, where the section says, what can go wrong with it.

- [[../Lenses/Jones - The AI regulator's toolbox (licensing, auditing, transparency, whistleblowing)|The AI regulator's toolbox (LessWrong)]]

The survey leaves out liability. Gabriel Weil, a law professor and a leading proponent of liability, argues that it should come before rules set by regulators. Read his piece for how he would deal with a catastrophe too large to pay for, and for the limits he concedes.

- [[../Lenses/weil-tort-law-should-be-the-centerpiece-of-ai-governance|Tort Law Should Be the Centerpiece of AI Governance (Lawfare)]]

Little of this is law yet. If you don't know what California's SB 53 and New York's RAISE Act require, this February 2026 piece compares them. Read it for what developers must do, and for what is still unclear about enforcing them.

- Optional: [[../Lenses/phillips-robins-with-the-raise-act-new-york-aligns-with-california-on-frontier-ai-laws|With the RAISE Act, New York Aligns With California on Frontier AI Laws (Carnegie)]]

The cards add a critique of licensing, whole proposals broken into their parts, and one view of what lighter rules can achieve.

- Going further: [[../Lenses/Kapoor - Licensing is neither feasible nor effective|Licensing is neither feasible nor effective for addressing AI risks (Kapoor and Narayanan)]]: two computer scientists, critics of many AI safety arguments, on why they oppose licensing (June 2023). The whole post is short.
- Going further: [[../Lenses/security-cset-ai-governance-at-the-frontier|AI Governance at the Frontier (CSET)]]: a 2025 report setting out who would do what under five US proposals. For practice, read the case studies "Academia: Frontier AI Regulation: Managing Emerging Risks to Public Safety", "State Government: California's Safe and Secure Innovation for Frontier Artificial Intelligence Models Act" (a bill vetoed in 2024) and "Federal Government: Framework to Mitigate AI-Enabled Extreme Risks".
- Going further: [[../Lenses/Dickens - How valuable are weak AI safety regulations, part III|How valuable are weak AI safety regulations? (LessWrong)]]: Michael Dickens, who wants an international ban on superintelligent AI, on what lighter rules such as mandatory testing, transparency and whistleblower protections can and can't do (June 2026). The lens shows part III, "Specific policies, and how they might reduce extinction risk".

## Tests
#### Question: Open
id:: 5ca95f5c-b1dd-4bf4-961a-345da9607d0a
level:: basic
content:: Calls to "regulate AI" can mean several different kinds of legal rule for the companies building the most capable models. Name two kinds that are often proposed, and say how each is meant to reduce risk.
example-answer:: Licensing means developers need government permission, which can be refused, before training or releasing a model above some size, so the most dangerous projects can be stopped in advance. Liability means developers can be made to pay for harms their models cause, which gives them a reason to take care beforehand. Transparency rules make developers publish their safety plans and report serious incidents, so governments and the public can see what they are doing and spot problems.
assessment-instructions:: Target mental model: The main legal tools proposed for frontier AI developers are licensing (government permission, which can be refused, before training or releasing a model above a threshold), liability (developers pay for harms their models cause, sometimes with required insurance), transparency and safety-reporting requirements (publishing safety plans and reports on new models, telling a government body about serious incidents), mandatory testing or auditing (checks for dangerous capabilities before release, by a government body or approved auditors) and whistleblower protections (legal protection for employees who report risks or broken rules to the authorities). They work at different points: permission in advance, payment afterwards that gives a reason to take care, disclosure, outside checking, and inside information. A correct answer names two of them, each with how it is meant to reduce risk.

#### Question: Open
id:: ef0c8803-81bd-412d-81d5-1a47f3ff9f43
content:: A critic says that transparency laws for frontier AI developers, such as California's SB 53, only make companies publish documents and report incidents, and don't stop them from doing anything. To what extent is that right? Give one thing such a law doesn't do, and one way it can still change what a developer does. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: One thing it doesn't do, any one of: it doesn't forbid training or releasing any model, however capable; no one has to approve a model before release; the developer writes its own framework and sets its own thresholds and safeguards; it doesn't require any particular safety measure. Doesn't count if it says the law can stop a developer from training or releasing a model.
- 60: One way it can still change what a developer does, any one of: under SB 53 the developer must follow the framework it publishes, and breaking it can bring fines, so its own promises become enforceable; once practices are public, quietly lowering them or saying one thing and doing another is costly (reputation, legal risk for false statements); the government, researchers, journalists, investors or customers can compare developers and press the weaker ones; incident reports give the government early warning and evidence that can lead to stronger rules; SB 53 also protects whistleblowers, who can reveal whether the published account is true. Doesn't count if it says the law has no effect at all.

California's SB 53 has applied since 1 January 2026 to developers training models with more than 10^26 operations, with most duties for those that also have over $500 million in revenue. They must publish a frontier AI framework and comply with it, publish a transparency report with each new frontier model, report critical safety incidents to the state's Office of Emergency Services within 15 days, and not retaliate against whistleblowers. The attorney general can seek civil penalties of up to $1 million per violation.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Partly right: it doesn't stop anyone training or releasing a model, and the company writes its own safety plan. But the company then has to follow that plan or face fines, so its published promises become enforceable."

#### Question: Choice
id:: 872fb74c-aa1b-44a8-8d7c-e599649d62c4
content:: As of December 2026, laws for developers of the most capable AI models are in force in the EU and in California. What do these laws mainly require of the developers?
options::
- [x] Publishing safety information and reporting serious incidents
- Getting a government licence before training above a set size
- Passing a government test of each new model before its release
- Keeping each model's training compute below a legal cap
shuffle:: true

#### Question: Open
id:: bb1d7a7c-2377-4a35-bc45-aef2d8bb2cc8
content:: Some legal scholars argue that liability for harms should come before rules that regulators write in advance, such as licensing or required safety tests. Given how fast frontier AI is changing, what can liability do that such rules can't? And what can such rules do that liability can't? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What liability can do, any one of: it doesn't need regulators to know in advance which safety measures work or which risks matter, which is hard when the technology changes fast; it puts the job of finding and reducing risks on the developer, who knows its own models best, and the incentive keeps up as the technology changes; it can cover harms nobody foresaw when the rules were written; it doesn't depend on a regulator with enough expertise, or on thresholds and tests that can go out of date. Doesn't count if the only point is that liability compensates victims, with nothing on how it shapes what developers do.
- 50: What rules written in advance can do, any one of: stop or delay a dangerous model before any harm happens (a licence can be refused, a test can block release); deal with harms too large to pay for or that can't be undone, where payment afterwards comes too late; act without waiting for someone to be harmed, sue and prove the developer caused it; give the government information and oversight before something goes wrong.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Liability doesn't need regulators to guess in advance which safeguards will work; the company has to figure that out itself or pay, and that keeps up as the technology moves. But rules like licensing can stop a dangerous model before anyone is hurt, which matters when the harm would be too big to pay for."

#### Question: Open
id:: 3c90a297-927a-468d-af45-efe0766c2713
content:: Some liability proposals would also require frontier AI developers to carry insurance against the harms their models could cause. How could such a requirement change what developers do before any harm happens? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: How it changes behaviour beforehand, any one of: insurers charge more for, or refuse to cover, developers with riskier models or weaker safety practices, so developers have a reason to make their models safer to get affordable cover; insurers have a commercial reason to look closely at each developer's safety practices and capabilities, acting as a more cautious outside assessor; a developer that can't get cover (or the capital to cover itself) can't deploy the model; developers bear a cost for the risk as soon as they deploy, not only after someone is harmed. Doesn't count if the only point is that victims get paid after a harm.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Insurers would charge a developer more, or refuse cover, if its models looked dangerous or its safety practices were weak, so it would have a reason to be careful from the start. Without cover it couldn't deploy at all."

#### Question: Open
id:: 9b03bd6c-f1a3-4583-a3fc-1c3ebc7136f1
content:: Some critics say that a government licensing regime for the most capable AI models would protect the leading AI companies from competitors. How could licensing do that? And give one reply from supporters of licensing. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How, any one of: getting and keeping a licence costs money, lawyers and time that large incumbents can afford and newcomers, open-source projects or academics can't; a licence requirement limits how many developers can enter, so the current leaders keep their place; the leading companies have the most influence over how the rules and thresholds are written, and can shape them to suit themselves; the regulator comes to depend on and side with the few companies it oversees (regulatory capture).
- 50: A reply, any one of: set the threshold high so that only the largest training runs need a licence, leaving smaller developers and startups free; the leading companies' models are where the risk lies, so rules that fall mainly on them are aimed at the right place; fewer frontier developers can be easier to oversee and can ease racing, so some loss of competition may be worth it for safety; capture can be guarded against in the design (an independent regulator, conflict-of-interest rules, public decisions, outside voices in the process); leaving development unlicensed carries risks that outweigh the harm to competition. Doesn't count if the reply only says that the companies mean well.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Big companies can afford the cost and paperwork of a licence and newcomers can't, so the leaders keep their lead, and they'd have a big say in how the rules are written. Supporters reply that the licence can be required only for the very largest training runs, so smaller developers aren't touched."

#### Question: Open
id:: 585ef630-7b1f-4bb9-b7d2-cd374b23491c
content:: A law already requires frontier AI developers to publish safety reports and to have each new model checked by approved outside auditors before release. What kind of problem could legal protection for whistleblowers bring to light that these requirements might miss? Give one example. And what does such protection depend on in order to work? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 70: An example of a problem that reports and audits might miss, which insiders could see, any one of: the company not following its own published safety framework, or its reports misstating what it does or what tests found; models used inside the company (for example for AI research) without being released, so never audited; information, model versions or access withheld from the auditors, who see only what the company shows them; pressure to rush or skip safety testing before a deadline; security lapses, such as weak protection of model weights; warning signs staff notice that don't yet count as a reportable incident. The answer needs a concrete kind of problem, not only "more information".
- 30: What it depends on, any one of: employees knowing about the problem (some are known to only a few people); employees being willing to report despite career, financial or social costs that legal protection can't fully remove; an authority that receives reports and acts on them; the law covering the kind of concern (for example serious risks that don't yet break any rule).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Staff could reveal that the company is using an untested model internally, or skipping steps in its own safety plan, which the auditors never see because they only check what they're shown. But it only works if someone inside knows and is willing to risk their career to speak up."

#### Question: Choice
id:: c7068ac0-eda5-409e-b877-e25aebf4dbce
content:: A law requires each large frontier AI developer to have a published safety framework and to follow it, with fines for breaking it. Under such a law, who decides the capability levels at which a model needs stronger safeguards?
options::
- [x] The developer, in its own framework
- A government regulator, for all developers
- An outside auditor the developer must hire
- The legislature, in the law's own text
shuffle:: true

#### Question: Open
id:: bcffc937-996c-49c2-a590-686baecd108e
content:: A bill would require every new frontier AI model to be checked for dangerous capabilities before release. The checking could be done by a government body, or by private auditing firms that the government approves. Give one advantage of each option. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: An advantage of a government body, any one of: it isn't paid by the developers (private auditors usually are paid by the firms they check), so it has no commercial reason to go easy on them or to keep them as clients; it answers to the public; it sees models from every developer and keeps what it learns, so it can compare them and spot trends; it can be given legal powers, such as demanding access or stopping a release; what it finds can feed directly into rules.
- 50: An advantage of approved private auditors, any one of: they can pay more and hire scarce experts faster than a government body, which matters if regulators lack the expertise to judge frontier models; their number can grow with the industry and keep pace with new models; several auditors can specialise or compete on quality; the government needn't build a large new agency first; the government keeps a check through approving and setting standards for auditors, as in financial auditing.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A government body isn't paid by the companies it checks, so it has no reason to go soft on them. Private auditors can pay what it takes to hire the few people who really know how to test these models, and can grow as fast as the industry."

#### Question: Open
id:: d9c1654b-806a-406a-ace3-17c1c4e7a5ef
content:: On 30 November 2026 Anthropic proposed legislation for frontier AI developers. As reported, it would require risk assessments when a new frontier model is trained or used inside the company; testing and auditing by the government or licensed third parties; independent evaluators placed inside the companies; and a legal waiting period of 60 to 90 days before a significantly more capable model is used to help build future frontier models. Name one of the main regulatory tools that this description doesn't include. And how is the waiting period different from licensing? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: A tool the description doesn't include, any one of: liability for harms (including required insurance); whistleblower protections; publishing safety plans or reports (the description doesn't say the risk assessments are made public); licensing in the strict sense, if the answer says why the waiting period isn't one. Doesn't count if it names mandatory testing or auditing, which the description includes.
- 60: The difference: licensing requires permission from the government, which can be refused, before a model is trained or released, while the waiting period is a fixed delay that ends on its own, with no one having to approve the model. Also accept an answer that says the proposal would come close to licensing if the required tests or audits could block the model's use, as long as it says what a licence adds (a decision that can say no). Doesn't count if it says the waiting period stops the model from being trained or released.

The proposal was made in Dario Amodei's essay "We Must Pace the Frontier, Part 2" (30 November 2026), alongside delays to Anthropic's own work. As of December 2026 it is a proposal, not law, and describes pacing rather than a pause on all development.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It says nothing about making developers pay for harms, so liability is missing. The waiting period just delays things for a set time and then it's over, whereas a licence means the government has to say yes and can say no."
