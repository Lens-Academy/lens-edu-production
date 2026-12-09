---
id: c4ff5102-e01b-4365-a59f-e8f746f6adf2
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the main reasons some people give for thinking current AI is overhyped, such as "it just predicts the next token" or "it's a bubble", as the people who hold them would put them. Know what is fair in each, where the common versions go too far, and how much each, if it were true, would weaken the case for concern about future AI.

Many people's first reply, when they hear about AI risk, is that the technology is overhyped, and some of their points are good ones. If you can separate the fair point from the overreach, and see which points would leave the risk picture unchanged even if true, you can take such replies seriously without either waving them away or being thrown by them.

**What you'll be able to do:**
- Given one of the **skeptical views**, or a remark that alludes to it, say in a sentence or two what it claims, in terms that its holders would accept.
- Given one of the **skeptical views**, say what is fair in it and where common versions go too far.
- Given one of the **skeptical views**, say whether the view, if it were right, would weaken the case for concern about risks from future AI, and why.
- Given one of the **common confusions**, or a new remark that makes the same mistake, say in a sentence or two what is wrong with it.

**Skeptical views:**
- that AI "just" predicts the next token
- that models don't understand what they say (the "stochastic parrots" critique)
- that models match patterns from their training data rather than reason
- that models are too unreliable to trust with real work
- that benchmark scores overstate real-world ability
- that companies overstate what their models can do
- that AI is an investment bubble
- that language models are a dead end on the way to general intelligence

**Common confusions:**
- "It was only trained to predict the next token, so it can't really be capable."
- "The companies are hyping it, so the abilities must be fake."
- "It's a bubble, so the technology won't matter."
- "If it doesn't really understand anything, it can't be dangerous."

%% Not covered here: why abilities are uneven and how hallucinations have changed ([[Jagged capabilities]]); whether future AI will be built mainly from language models ([[Beyond LLMs]]); the claim that talk of AI risk is itself company hype (AI risk as hype). %%

%% Why this node, and why these parts: We're including this node because "it's all hype" is one of the most common first responses to AI risk, from the public, journalists, policymakers and some researchers, and learners need to answer it fairly rather than dismiss it. The skeptical views are the ones people actually hear, each named as its holders would name it, because several have real substance (benchmarks do overstate usefulness, companies do hype, a bubble is possible). The ability on whether each view would bear on risk is the core of the node: most of these views are about current AI or the market, while the risk case is about future systems, so separating "is today's AI overhyped?" from "could future AI be dangerous?" is the main thing learners should take away; some views (a dead end, if true) would mainly push timelines out rather than remove the risk. The confusions are there because they are inferences people on all sides would call mistakes, and they come up constantly. We left out uneven abilities and hallucinations (Jagged capabilities), the normal-technology view (AI as normal technology), whether scaling has stalled (Scaling laws), how pretraining works (Pretraining), and the claim that risk talk is itself marketing (AI risk as hype). %%

## Self-check
How well do you know the common arguments that current AI is overhyped?
- I could discuss any one of them with someone who holds it: grant what's fair, show where it goes too far, and say what it would mean for AI risk. → mastered
- I know the main ones and what they claim, but I'd struggle to say what's fair in each or how they bear on risk. → check
- I've heard a few, but I couldn't say what each one claims. → prime
- I haven't paid much attention to them. → learn

## Requires
- [[Large language models]]
- [[Current AI capabilities]]

## Helpful first
- [[Jagged capabilities]]
- [[AI as normal technology]]

## Lenses
The Level 1 reading on the three AI pills was blunt about people who dismiss AI. This node looks more closely at what they say. Start with this essay by tech journalist Casey Newton, written in late 2024. He sorts skeptics into two camps, "AI is fake and sucks" and "AI is real and dangerous". Notice which question each camp is answering.

- [The phony comforts of AI skepticism (Platformer)](https://platformer.news/ai-skeptics-gary-marcus-curve-conference)

Within days came a reply from Gary Marcus, a cognitive scientist and leading critic of language models. Notice which parts of Newton's description he rejects, what he still claims about language models, and what he says about whether AI could be dangerous.

- [Hard-forked! Casey Newton's distorted portrait of Gary Marcus and AI skepticism (Gary Marcus)](https://garymarcus.substack.com/p/hard-forked-casey-newtons-distorted)

If you haven't met the argument that "just predicting the next token" puts no limit on what a model can do, watch this short video. Look for the difference that Robert Miles draws between the task and the system doing it.

- Optional: [[../Lenses/robert-miles-ai-safety-just-predicting-tokens|Just Predicting Tokens (Robert Miles)]]

Several of the other views have debates of their own. The cards below take up four of these debates: next-token prediction and understanding, reasoning versus pattern matching, benchmarks, and the bubble.

- Going further: [When "technically true" becomes "actually misleading" (The Argument)](https://www.theargumentmag.com/p/when-technically-true-becomes-actually): Kelsey Piper argues that calling chatbots next-word guessers or stochastic parrots was accurate for early base models but misleads about today's assistants, which are shaped by instruction tuning and reinforcement learning. She grants that they are not the same kind of entity as people.
- Going further: [Is AI Reasoning Right for the Wrong Reasons? (Quanta)](https://quantamagazine.org/is-ai-reasoning-right-for-the-wrong-reasons-20260731): researchers including Melanie Mitchell, Subbarao Kambhampati and OpenAI's Sébastien Bubeck disagree about whether reasoning models reason or lean on learned patterns, with Apple's "Illusion of Thinking" paper among the evidence. The essay concludes that the models' results are real but their written reasoning may say little about how they reach them.
- Going further: [[../Lenses/metr-measuring-the-impact-of-early-2025-ai-on-experienced-open-source-developer-productivity|Measuring the Impact of Early-2025 AI on Developer Productivity (METR)]]: in a 2025 trial, experienced developers took longer with AI tools while believing they were faster, and METR discusses why benchmark scores and real-world use can come apart. The page itself says the results are out of date, so read it for the kind of gap, not the figure. Read "Motivation", "Core Result" and "Discussion".
- Going further: [I Tried to Prove AI Was a Bubble (CFA Institute)](https://rpc.cfainstitute.org/blogs/enterprising-investor/2026/i-tried-to-prove-ai-was-a-bubble): an investor tests the bubble view against past manias and finds rising financing risk but no broad bubble, noting that market excesses can coexist with a lasting technology. Read the opening, up to "1. AI Is Not Another Sector Trade", the short section "Ten Indicators: Testing the Broad-Bubble Thesis", and the sections from "Where I Think AI Is Today" to the end.

## Tests
#### Question: Open
id:: b4223a92-79ad-413a-88c6-1b84fe106798
level:: basic
content:: Name two common arguments that current AI is overhyped. Why could someone accept both and still be concerned about risks from future AI?
example-answer:: Two common arguments are that AI is an investment bubble and that benchmark scores overstate how well models do real work. Both are claims about today's systems or today's market, while concern about AI risk is mainly about more capable systems that may be built in the coming years or decades, so both could be true and the concern would still stand.
assessment-instructions:: Target mental model: Common arguments that current AI is overhyped include that it "just" predicts the next token, that models don't understand what they say (the "stochastic parrots" critique), that they match patterns rather than reason, that they are too unreliable to trust with real work, that benchmark scores overstate real-world ability, that companies overstate what their models can do, that AI is an investment bubble, and that language models are a dead end on the way to general intelligence. Most of these are claims about today's AI, how it is measured and marketed, or the market around it, while concern about AI risk is mainly about more capable systems that may be built later. So they can be largely true without showing that future AI won't be dangerous; at most, some (such as the dead-end view) would push back when such systems arrive.

#### Question: Open
id:: 7a3a18b1-17ec-4985-b4df-a3e7b80a7007
content:: "It just predicts the next token" is an accurate description of the task a language model is first trained on. What does the phrase leave out about what a system trained on that task can end up able to do? Give one concrete example of text whose next words are hard to predict without real knowledge or reasoning. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: The training task doesn't limit what the system learns to do: predicting text well can require learning the knowledge, reasoning or models of the people and processes that produced the text, so the phrase describes the training objective, not the system's abilities. Any one of: "the task is simple, but doing it well isn't"; "to predict the text you have to model what produced it"; "it describes the task, not the system". Doesn't count if the answer says next-token prediction limits models to repeating or recombining their training data.
- 40: An example of text whose continuation depends on knowledge or reasoning, such as the answer at the end of a hard maths problem, the fix after a bug report, the culprit named at the end of a detective story, or the next move in a strong chess game. An example that word frequencies alone could predict doesn't count.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It describes the training task, not what the model learns: predicting text well can require knowing the facts and doing the reasoning behind it. For example, predicting the last line of a worked maths problem means solving the problem."

#### Question: Open
id:: 2e51e14d-b122-4fea-8e67-c16139774584
content:: The "stochastic parrots" critique of language models is often summed up as "they just repeat their training data". In terms its authors would accept, what does the critique claim about what language models do? Then name one fair point in it that still applies to today's chatbots. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Language models produce text by stitching together forms of language seen in their training data, following statistical patterns of how words go together, without any grasp of meaning or communicative intent: fluent output is not understanding. The claim is about lacking meaning, not about copying training text word for word. Doesn't count if the answer says the critique claims models only reproduce their training text verbatim.
- 40: Any one of: people read meaning, understanding or authority into fluent text, so they over-trust it or are misled by it; models absorb and repeat biases and harmful views from huge, poorly documented training data; the financial and environmental costs of ever-larger models; those costs and harms falling on people who don't share the benefits.

The critique comes from "On the Dangers of Stochastic Parrots" (Bender, Gebru, McMillan-Major and Mitchell, 2021).
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It claims language models stitch together word sequences from statistical patterns in their training data without any grasp of meaning, so fluent output isn't understanding. One concern that still applies: people read understanding and authority into fluent text and trust it too much."

#### Question: Open
id:: 59e36314-17dd-4cdd-b3c3-ffc5956c0412
content:: Suppose the critics are right that language models have no real understanding of what they say. How much would that reduce concern that AI agents built on such models could cause serious harm? Give the reason, saying what the potential for harm depends on. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Little or not at all, because the potential for harm depends on what a system can do (its capabilities, and the access or power it is given), not on whether it understands in a human sense. Any one of these also counts as the reason: code that breaks into a network does the damage whether or not its writer understood it; a chess engine beats every human without understanding chess the way humans do. Also accept that lacking understanding would matter only insofar as it limits what the systems can do. Doesn't count if the answer says lacking understanding would make such systems much safer.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Hardly at all: harm depends on what a system can do and what it's given access to, not on whether it understands. Code that breaks into a network does the damage either way."

#### Question: Choice
id:: f1969b94-99a5-4bd3-873a-36aa2386bdd0
content:: One view holds that AI "reasoning" models match patterns from their training data rather than reason. What kind of result do its holders often point to as evidence?
options::
- [x] Accuracy drops when familiar problems get trivial changes, like new numbers
- Models score below most adults on standard tests of logical reasoning
- Models solve only problems that appear word for word in their training data
- Models produce their reasoning one token at a time, like the rest of their text
shuffle:: true

#### Question: Choice
id:: 18a76dce-f05e-4e5f-9909-c62ce7baedc8
content:: When researchers warn that an AI benchmark may be "contaminated", what problem do they mean?
options::
- [x] Its test questions, or close copies of them, were in the model's training data
- Its answer key contains errors, so some correct answers are marked wrong
- Its makers report only the best of many runs of each model
- Its questions are so easy that leading models score near the top
shuffle:: true

#### Question: Open
id:: d451b06d-bccf-4a36-a64b-d7d5cd0189d3
content:: AI benchmark scores have often risen faster than AI's usefulness in real jobs. Apart from test questions leaking into training data, give one reason benchmark scores can overstate real-world ability. Then say what a common version of this skeptical view concludes that the evidence doesn't support. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason, any one of: benchmarks use well-specified tasks with clear, checkable answers, while real work is messy, open-ended or needs context and judgment; real jobs chain many steps over long periods, where errors add up and reliability matters; developers tune models to do well on popular benchmarks; benchmarks test isolated skills, not working inside an organisation with its tools and people.
- 50: The overreach, any one of: that AI capabilities aren't really improving; that benchmark results are meaningless; that the abilities are fake or AI can't do real work. Measures closer to real work have also risen, so overstated scores need discounting, not dismissing.

As of December 2026, independent measures closer to real work, such as METR's measurements of how long the tasks AI agents can complete are, have kept rising, and AI tools are widely used in real software work.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Benchmarks use neat tasks with checkable answers, while real jobs are messy and need judgment. But the common conclusion that AI isn't really improving goes too far: measures closer to real work have risen too."

#### Question: Open
id:: 397730b5-5e9f-4a0d-8ed0-c27f3b42534b
content:: AI companies have strong commercial reasons to overstate what their models can do, and some launch claims haven't held up. When a company announces that its new model can do a task well, how should its incentive to exaggerate change how you treat the claim? And what kind of evidence would test the claim? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The incentive makes the announcement weaker evidence and worth checking, but doesn't make the claim false or the ability fake: neither accept it at face value nor dismiss it. Doesn't count if the answer says such claims should be assumed false or ignored, or taken at face value.
- 50: Any one of: evaluations by independent third parties (such as METR or government AI safety institutes); outside researchers reproducing the results; reports from many users trying the model on their own tasks; results that can be checked directly, such as a machine-checked proof or working software.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It makes the claim weaker evidence, so I'd want it checked, but it doesn't make the ability fake. Independent evaluations, or users testing it on their own tasks, would settle it."

#### Question: Open
id:: b8381184-2271-4a4f-b53b-2210129d9d4d
content:: Suppose AI company shares crash next year and several AI firms go bust, as internet companies did in 2000–2002. Name one way this could bear on risks from future AI, and one reason it wouldn't show that the technology won't matter. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Any one of: less money for chips, data centres and training runs could slow progress and push back when powerful AI arrives; the field could consolidate into fewer, larger developers; safety work could be cut along with other spending; pressure to earn revenue fast could push companies to cut corners.
- 50: A bubble is about prices and investment running ahead of returns, not about whether the technology works: the capabilities already built remain and research goes on, and past bubbles burst while the technology went on to transform the economy (for example the internet after the dot-com crash, or railways after Britain's 1840s railway mania). Doesn't count if the answer says a crash would show the abilities were fake.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "A crash could slow AI progress by cutting money for data centres, which would push risks further out. But the internet changed the world after the dot-com crash; a crash is about prices, not whether the technology works."

#### Question: Open
id:: eee49ffc-2a1a-494b-8eb0-5c800b18f62a
content:: Suppose AI systems stay too unreliable, for years, to be trusted with important work unchecked. Name one way this would lower risks from AI, and one way unreliable systems could still contribute to serious harm. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Any one of: organisations would be slower to give AI high-stakes or autonomous roles; AI would take over less of AI research, slowing progress; human checking would catch more problems before they did damage.
- 50: Any one of: unreliable systems may be put in important roles anyway, under competitive or cost pressure, and fail there; someone misusing AI, such as an attacker, can retry many times and needs only one success, so unreliability does little to stop misuse; errors in widely used systems can add up or spread; a system can be unreliable at its assigned tasks and still capable of harmful actions.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Companies would be slower to give AI autonomous, high-stakes jobs. But an attacker using AI can try many times and needs only one success, so unreliability doesn't stop misuse."
