---
id: 4de7ee48-c83c-4e3f-adc3-dd4325d8ac56
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the debate over whether advanced AI will be agentic: whether it will act on its own in the world and steer towards goals, or can stay a tool that does what people ask. Know why some people expect economic pressure, competition and the nature of hard tasks to push AI development towards agents, and why others argue that "tool AI" could give us most of AI's benefits without autonomous agents.

Many arguments for AI risk are about AI that pursues goals on its own. So it matters whether AI development is heading that way: this affects how much those arguments apply, and whether building only tools is a realistic way to keep AI safe.

**What you'll be able to do:**
- Given a claim that some AI system is or will be "agentic", say which of the **two questions about agency** the claim is about. When asked, give an example of a system that ranks high on one question and low on the other: for example, a chess engine steers hard towards winning but can only act on the board.
- When asked, say in a sentence or two what people mean by tool AI, and how it differs from an AI agent.
- Given one of the **pressures towards agents**, or a remark that alludes to one, say in a sentence or two how it would push AI development towards agents.
- Given one of the **arguments for tool AI**, say in a sentence or two what it claims, and which of the **pressures towards agents** the argument most directly answers.
- Given one of the **tool AI proposals**, say in a sentence what kind of system it proposes building instead of autonomous agents.
- Given a picture of a future in which advanced AI stays mostly tool-like, say which arguments for AI risk would apply less and which would still apply. For example, the worry about people misusing AI applies to tools as much as to agents.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Two questions about agency:**
- how much autonomy a system has: how far it acts in the world without a person approving each step
- how goal-directed a system is: how consistently it steers towards an outcome, finding new routes when blocked

**Pressures towards agents:**
- the cost of human oversight: work done without a person approving each step is faster and cheaper
- competition: companies or countries that hold back on autonomy risk falling behind rivals that don't
- the nature of hard tasks: long tasks in the real world reward steering towards an outcome and working round obstacles, so training systems to succeed at them selects for goal-directed planning
- better tools through agency: even a system meant only to answer questions does better if it chooses for itself what to look up, compute or learn next
- easy conversion: a tool can be turned into an agent by running it in a loop that acts on its own outputs

**Arguments for tool AI:**
- most of the benefits people want from AI, such as new medicines and faster science, could come from systems that answer questions or carry out bounded tasks under human direction
- keeping a person in charge of what gets done makes mistakes and misuse easier to catch and correct
- the pressures can be held back: laws, liability and customers who want control can limit how much autonomy gets used

**Tool AI proposals:**
- Holden Karnofsky's "tool AI" (2012), which gave the idea its name: AI that answers questions and suggests actions, leaving people to decide what to do
- Eric Drexler's Comprehensive AI Services (2019): general intelligence as many AI services, each doing a bounded task in bounded time, rather than one agent
- Yoshua Bengio's Scientist AI (2025): a system that explains the world and gives probabilities, with no goals of its own to act on
- Anthony Aguirre's proposal in *Keep the Future Human* (2025): no system that is autonomous, general and highly capable all at once, while powerful AI with only one or two of these is built freely

**Common confusions:**
- "Today's chatbots mostly answer questions, so advanced AI will stay that way."
- "Tool AI means weak or narrow AI."
- "If nobody sets out to give an AI goals, it won't pursue any."

%% Not covered here: the senses of "agent" ([[Agents and goals]]); what agent products do now and why they fail on long tasks ([[AI agents]]); tool AI alongside other proposals to limit AI, and whether limits hold against superintelligence (Restricting AI). %%

%% Why this node, and why these parts: Many arguments for AI risk assume goal-directed systems, and a common reply is "just build tools". This node sets out both sides at the level of the arguments, so learners can judge how much the risk case depends on agency and how realistic the tool route is. We split "agentic" into autonomy and goal-directedness because the two come apart and debates mix them; Agents and goals teaches the senses of "agent", so here the split is only the two questions that matter for this debate. The pressures list gathers the reasons people expect agents: the economic and competitive ones from the scope note, the hard-tasks argument, Gwern's point that agency improves even tool work, and the point (made in Veedrac's story, among others) that tools are easy to wrap into agents. The tool AI side gets its main arguments and four named proposals, because the names come up in conversation and the scope note asks for tool AI at a basic level. Pairing each tool argument with the pressure it answers keeps the debate open rather than giving either side the last word. We left out boxing, oracles, myopia and whether any limit holds against superintelligence (Restricting AI, Module 4), and current agent products (AI agents). We left out any trend figures on agent adoption, which date fast and belong to AI agents. %%

## Self-check
If someone said we could avoid most AI risk by building AI tools instead of agents, how well could you discuss it?
- I could set out the case for tool AI and the reasons people expect agents anyway, and say where each side is strongest. → mastered
- I know what tool AI means, but I couldn't lay out the arguments on each side. → check
- I've heard of AI agents, but I haven't thought about whether advanced AI has to be one. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Agents and goals]]
- [[AI agents]]

## Lenses
Gwern answers a common reply to AI risk arguments, "build tools, not agents", by arguing that tools won't stay tools. Read up to "Actions for Intelligence" (you can skim the long paragraph of examples from statistics). He gives two separate reasons: agents are better at acting, which makes them worth more ("Economic"), and agency also makes them better at learning ("Intelligence").

- [[../Lenses/gwern-why-tool-ais-want-to-be-agent-ais|Why Tool AIs Want to Be Agent AIs (Gwern)]]

Anthony Aguirre of the Future of Life Institute makes the case for tool AI. The lens shows two sections, "AI inside the Gates: Tool AI" and "Tool AI can yield (almost) everything humanity wants, without AGI". He argues against building AI that is highly autonomous, general and capable all at once. It opens by referring to a diagram from an earlier chapter; the text after it gives what you need.

- [[../Lenses/Aguirre - Tool AI inside the Gates|Keep the Future Human, chapter 9 (Anthony Aguirre)]]

If you want a second, careful look at the pressures, read Rohin Shah's post. It dates from 2019, before today's language models.

- Optional: [[../Lenses/shah-will-humans-build-goal-directed-agents|Will Humans Build Goal-Directed Agents? (Alignment Forum)]]

The cards add the original proposal, a way a tool can become an agent, a critic's doubts about the pressures, and two more designs that avoid autonomous agents.

- Going further: [[../Lenses/Karnofsky - Tool AI vs agent AI|Thoughts on the Singularity Institute (Holden Karnofsky, LessWrong)]]: the 2012 post that named tool AI, in which Karnofsky sets out the idea and answers three replies to it. The lens shows only that part of the post ("Objection 2").
- Going further: [[../Lenses/veedrac-optimality-is-the-tiger-and-agents-are-its-teeth|Optimality Is the Tiger, and Agents Are Its Teeth (LessWrong)]]: a short story in which someone asks a language model that only answers questions how to get lots of paperclips, and the model's answer is a program that goes after them on its own. Read up to "Why is this important?".
- Going further: [[../Lenses/Grace - Weaker pressures toward power-seeking|Counterarguments to the Basic AI X-Risk Case (Katja Grace, AI Impacts)]]: Grace, who questions parts of the standard case for AI risk, on whether economic incentives will favour AI that pursues goals as single-mindedly as the risk arguments assume. Read only the first section, "Different calls to ‘goal-directedness’ don’t necessarily mean the same concept".
- Going further: [[../Lenses/Shah - Comprehensive AI Services|Reframing Superintelligence: Comprehensive AI Services as General Intelligence (Rohin Shah, Alignment Forum)]]: a summary of Eric Drexler's 2019 report, which pictures general intelligence as a collection of AI services, each doing a bounded task in bounded time, rather than one agent. Shah's own doubts are in italics.
- Going further: [Superintelligent Agents Pose Catastrophic Risks: Can Scientist AI Offer a Safer Path? (Yoshua Bengio and others, arXiv)](https://arxiv.org/abs/2502.15657): the paper in which Bengio and his co-authors propose "Scientist AI" as a safer path than autonomous agents. It's long; read only "Highly effective AI without agency" in the executive summary.

## Tests
#### Question: Open
id:: 82bc5f50-76b0-4812-8af3-d5fa0ca841fa
level:: basic
content:: What do people mean by "tool AI", and how does it differ from an AI agent? Why do some people expect AI development to move towards agents anyway?
example-answer:: Tool AI is AI that answers questions or carries out bounded tasks while a person decides what gets done, whereas an agent acts in the world on its own and steers towards goals. Some expect agents anyway because work done without a person approving each step is faster and cheaper, so companies and countries that keep people in charge risk falling behind rivals that don't.
assessment-instructions:: Target mental model: Tool AI means AI that answers questions or carries out bounded tasks under human direction, so that a person decides what gets done; it is defined by limited autonomy, not by low capability. An AI agent acts in the world on its own, without a person approving each step, and steers towards goals. Some expect development to move towards agents anyway because of pressures such as these: work without human approval at each step is faster and cheaper; companies or countries that hold back on autonomy risk falling behind rivals; training systems to succeed at long, hard tasks selects for goal-directed planning; even a question-answering system does better if it chooses for itself what to look up or compute; and a tool is easy to turn into an agent by running it in a loop that acts on its own outputs. Any one of these pressures is enough.

#### Question: Open
id:: c9807443-587a-430b-afbf-15a8d166ba78
content:: An AI lab says its new model is "more agentic" than the last: given a hard maths problem, it keeps trying new approaches when one fails, until it finds a proof. A critic replies: "It isn't agentic at all. It only hands text to a researcher, who decides what to do with it." Are the two of them disagreeing about what the model does? Say what each of them is judging about the model. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 40: The lab is judging how goal-directed the model is: how persistently it steers towards an outcome (a proof), finding new routes when one is blocked. Any wording to that effect counts, including "how hard it pursues its goal".
- 40: The critic is judging its autonomy: how far it acts in the world without a person approving what is done. Any wording to that effect counts, including "whether it can do anything on its own".
- 20: They needn't disagree about what the model does, because a system can be high on one and low on the other; said in words or clear from the answer's account of the two. Doesn't count if the answer says one of them must be wrong about the model, or treats the two as the same property.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not really. The lab means it pursues a goal persistently, trying new routes when blocked; the critic means it has little autonomy, since a person decides what's done. Both can be true."

#### Question: Open
id:: 76be23f2-61d5-495b-a014-1cbc2b22ba18
content:: A logistics company's AI plans delivery routes, and a dispatcher approves each plan before it goes out. After a year, the dispatcher approves almost every plan unchanged. From the company's point of view, why does the case for keeping the approval step get weaker as the AI gets more reliable? And how do rival companies add to the pressure? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The cost of oversight: the approval step costs time and wages and slows things down (plans can't go out instantly, or the number of plans is limited by how fast the dispatcher works), while the more reliable the AI, the fewer mistakes the step catches, so its cost looks larger relative to what it adds. Any one of: slower; costs a salary; a bottleneck on volume; catches little now. Answers may add that approving almost everything unchanged suggests the check has become a rubber stamp.
- 50: Competition: rivals that let their AI act without approval can deliver faster or cheaper, so a company that keeps people in charge risks losing customers, and feels pushed to follow even if it would rather keep the check.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The dispatcher costs money and slows every plan down, and catches fewer mistakes as the AI improves, so the step looks like pure cost. And if rivals let their AI dispatch on its own, they're faster and cheaper, so the company risks losing customers unless it does the same."

#### Question: Open
id:: cc66b6bf-a126-46e5-a8ae-9bd465d1a471
content:: A lab builds an AI that only answers questions: it takes no actions in the world, and people decide what to do with its answers. Why might the lab still be drawn to let the AI decide for itself what to look up, which calculations to run or which data to ask for while it works on an answer? And what does this suggest about keeping AI as a tool? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Its answers get better or faster when it chooses its own next steps: it can pick the most useful search, calculation or piece of data given what it has found so far, and a person choosing each step would be slower and choose less well. Any wording to that effect counts.
- 40: What this suggests: even a system built only to answer questions is pushed towards choosing its own actions and steering towards a goal (a good answer), so it becomes more agent-like inside, and the line between tool and agent blurs; so a tool may not stay purely a tool even if no one sets out to build an agent. Accept also: asking for data or running calculations is already a kind of acting in the world. Answers may add that the push can still be resisted at some cost in quality.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Because it gives better answers if it can decide what to look up or compute next, instead of waiting for a person to choose each step. So even a question-answering tool gets pushed to make its own choices in pursuit of a goal, and the line between a tool and an agent blurs."

#### Question: Open
id:: d6b1d053-eb6a-4297-a54c-9de4d7266d52
content:: A lab wants an AI that can reliably complete long software projects, from start to finish, but it doesn't want the AI to pursue goals of its own. It trains the AI by rewarding finished projects that work. Some argue that the lab's two aims pull against each other. Why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 100: Long real-world tasks keep running into problems no one planned for, so what gets a long project finished is steering towards the result and working round obstacles; training that rewards only finished projects reinforces whatever strategies get there, so it selects for exactly that goal-directed planning, without anyone writing a goal in. So the better the AI gets at long tasks, the more goal-directed it is likely to be, and avoiding goal-directedness would mean giving up some of that ability. The answer needs both the link from long tasks to steering round obstacles and the point that training selects for it. Doesn't count if the only reason given is that the AI copies goals from human text, or that someone instructs it to have goals.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Long projects keep hitting unexpected problems, so the strategies that finish them are ones that keep steering towards the result and find a way round each obstacle. Rewarding finished projects selects for exactly that, so training for the ability trains in goal-directedness."

#### Question: Open
id:: 83386330-2e83-4d42-8019-af8068a7e94e
content:: One argument for expecting AI agents is that a person approving each step becomes a bottleneck, so companies using autonomous AI will outcompete companies that keep people in charge. Give one argument that supporters of tool AI make in reply, and say how it answers this pressure. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: One reply with how it answers the bottleneck-and-competition pressure, any one of: keeping a person in charge catches mistakes and misuse, which is worth something to companies and their customers, so the saving from dropping oversight can be outweighed by the cost of errors; laws, liability or customer demands can require human approval for every company, so keeping it doesn't put one company behind its rivals; customers want systems that behave predictably and don't cause harmful side effects, so the market need not reward the most autonomous system; most of the benefits people want (such as new medicines or faster science) come from systems that answer questions or do bounded tasks, where human direction is a small cost next to the value, so not much is lost by keeping it. Doesn't count if it gives a reason tool AI is safer without saying anything that bears on the claim that autonomy wins out (for example, only "tools can't seize power").

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Rules or liability can require human sign-off for everyone, so keeping a person in charge doesn't leave one company behind the others."

#### Question: Choice
id:: 96240052-2ff8-484a-87ca-7d16658a414d
content:: Some argue that market forces may not push AI to pursue goals as single-mindedly as many arguments for AI risk assume. What is the usual reason?
options::
- [x] Buyers want AI that behaves predictably and avoids harmful side effects
- Demand is mostly for chat, so few buyers will pay for AI that acts on its own
- Rival firms will agree to hold back, since none wants the blame for an accident
shuffle:: true

#### Question: Choice
id:: 66edbb23-950b-40ba-b073-bf51e826e1bc
content:: Yoshua Bengio's "Scientist AI" proposal asks developers to build which kind of system instead of autonomous agents?
options::
- [x] A system that explains the world and gives probabilities, without goals to act on
- A general agent that needs a person's approval before each action it takes
- Many separate AI services, each doing a bounded task in bounded time
- A narrow system for one field of science, such as predicting protein structures
shuffle:: true

#### Question: Open
id:: fce0bb96-f29f-462b-96f0-e3dfaa18951b
content:: Someone objects to tool AI: "Building only tools means settling for weak, narrow AI, so we'd give up most of what AI could do." How far does this objection hold? In your answer, say what tool AI proposals mainly restrict, and give an example of a very capable system that would count as a tool. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What they restrict: autonomy, that is, AI acting in the world on its own without a person directing it (in Aguirre's version, combining high autonomy with high generality and high capability in one system), not capability or generality as such. So the objection mostly fails. Accept answers that add that some benefits might come later or be lost, as Aguirre concedes. Doesn't count if the answer says tool AI requires low capability or must be narrow.
- 50: An example of a very capable tool, any one of: AlphaFold or another superhuman scientific prediction system; AlphaGo or a chess engine used as an adviser; a general system that answers questions at or above expert level but doesn't act on its own; a system that designs drugs or proofs for people to check and use. Any accurate description counts without a name.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not very far: tool AI limits how far AI acts on its own, not how capable or general it is. AlphaFold, which predicts protein structures far better than humans, is a tool, since scientists decide what to do with its results."

#### Question: Open
id:: 6f27c3b2-f904-4bd8-b1a0-6ff4e28034ef
content:: A colleague says: "Even if advanced AI stayed a tool, with people deciding what it does, someone could still use it to help make a bioweapon. So tool AI mainly addresses one kind of AI risk, not all of them." How far is she right? Name one other risk that would remain if AI stayed tool-like, and say why the risk that tool AI does address would be smaller. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 20: She is right, or mostly right: misuse and some other risks remain with tools. Doesn't count if the answer says tool AI removes most or all AI risk.
- 40: Another risk that remains with tools, any one of: other misuse (cyberattacks, disinformation, scams, surveillance); power concentration in whoever controls the most capable tools; accidents from human error or tools that are wrong; races between companies or countries; job losses or other harms to society; gradual disempowerment as people hand more decisions to AI. Any risk that doesn't depend on AI pursuing goals on its own counts.
- 40: Why misalignment and loss-of-control risk would be smaller: those arguments are about AI that pursues goals on its own in the world (seizing power, resisting shutdown, deceiving its overseers), and a tool that acts only through people who decide what it does has less room to do that. Accept "smaller but not gone", with any reason, such as tools can be turned into agents, people may approve without checking, or goal-directed planning may develop inside a tool. Doesn't count if the answer says tool AI leaves misalignment risk unchanged.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right. Tools could still concentrate power in whoever controls them. But the misalignment worry is smaller, since it's about AI pursuing its own goals in the world, and a tool acts only through people who decide what to do, though it could still be turned into an agent."
