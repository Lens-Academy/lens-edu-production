---
id: a870343f-bd51-455a-8ecb-9988a941b3f0
priority: low
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a non-technical picture of what a neural network is: many simple units arranged in layers, each passing numbers to the next through connections whose strengths are set by training. The design is loosely inspired by the brain, but it isn't a copy of one. Know that "deep learning" means using networks with many layers. And know why neural networks, a decades-old idea, only took over AI once there was enough compute and data to train large ones.

Nearly every frontier AI system today is a large neural network, including the language models that most worries about AI risk center on. With a rough picture of what that means, you can follow technical talk about AI, and later topics on how AI models are trained and studied, without leaning on the misleading image of an artificial brain.

**What you'll be able to do:**
- When asked, say in two or three plain sentences what a neural network is, using the **key terms**.
- Given one of the **key terms**, or a sentence that uses it, say in a sentence what it means.
- When asked, name the **reasons neural networks took over**, and say in a sentence or two why the idea existed for decades before it worked well.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- neural network
- unit (artificial neuron)
- layer
- weights: the strengths of the connections
- deep learning
- architecture, such as the transformer

**Reasons neural networks took over:**
- more compute, especially GPUs
- much larger datasets
- AlexNet's 2012 image-recognition result as the turning point
- results that kept improving as networks and data grew
- one general method replacing many hand-built, task-specific systems

**Common confusions:**
- "Neural networks are simulations of the brain."
- "Neural networks are a recent invention."
- "Deep learning means the AI understands things deeply."
- "Language models are a different kind of AI from neural networks."
- "All AI is neural networks."

%% Not covered here: how training adjusts the weights ([[Machine learning]]); why modern AI is grown rather than programmed ([[Built vs. grown]]); how performance improves with compute and data ([[Scaling laws]]). %%

%% Why this node, and why these parts: We're including this node because nearly all the AI that the course worries about is a large neural network, and Module 3's nodes on training, and later interpretability, assume learners have a rough picture of one; many learners use "neural network" and "deep learning" without being able to say what they are. The key terms are the minimum vocabulary for that picture, at the level of saying what each means, with the transformer only as an example of an architecture since language models are their own node. The reasons for the takeover answer the scope note's "why they took over once there was enough compute and data", and are worth knowing because they show that progress came from scale and general methods more than from new insight into intelligence; we kept them as recall rather than history, so no dates beyond AlexNet. The confusions are the ones that most often distort non-technical talk: the brain analogy taken literally, the idea that this is new, reading "deep" as depth of understanding, and mixing up the categories of AI, neural network and language model. We left out how training works (Machine learning), why nobody fully understands the result (Built vs. grown), and the quantitative link between scale and performance, including the bitter lesson (Scaling laws). %%

## Self-check
How well could you explain to a friend what a neural network is, and why it became the main way to build AI?
- Easily. I could explain how one is put together and how training shapes it, and tell the story of how it took over. → mastered
- I could say roughly what one is, but not why it took over AI. → check
- I've heard of neural networks and deep learning, but I couldn't say what they are. → prime
- It's new to me. → learn

## Requires
- [[Machine learning]]

## Helpful first
- [[Compute]]

## Lenses
Nearly every frontier AI system is a neural network, but the name can mislead. Start with Grant Sanderson's illustrated lesson, which builds a small network that reads handwritten digits. It shows how little a single "neuron" does, and that the network's behaviour is stored in its weights and biases. Read up to "More Compact Notation", and check the footnote on how far the comparison with the brain goes.

- [[../Lenses/sanderson-but-what-is-a-neural-network|But what is a Neural Network? (3Blue1Brown)]]

The idea is decades old, yet it only took over AI after 2012. In the next piece, Timothy B. Lee tells how the work of three people came together in AlexNet's result: what each one supplied, and why it had been missing before.

- [[../Lenses/lee-why-the-deep-learning-boom-caught-almost-everyone-by-surprise|Why the deep learning boom caught almost everyone by surprise (Understanding AI)]]

The language models behind today's chatbots are neural networks too. If you're unsure how they relate to the digit network, watch the opening of this video on the transformer, the architecture that language models use. Stop at 12:35 ("With all of that as foundation"). Much stays the same as in the first lens: layers of simple units whose behaviour comes from learned weights.

- Optional: [[../Lenses/3blue1brown-transformers-the-tech-behind-llms-deep-learning-chapter-5|Transformers, the tech behind LLMs (3Blue1Brown)]]

The cards below go further into how the weights get their values, and into the longer history of the idea.

- Going further: [[../Lenses/3blue1brown-gradient-descent-how-neural-networks-learn-deep-learning-chapter-2|Gradient descent, how neural networks learn (3Blue1Brown)]]: the sequel to the first lens, on how training sets the digit network's 13,000 weights and biases, and on the finding that its hidden layers don't pick out the edges and loops that the first lesson hoped for.
- Going further: [[../Lenses/larry-hardesty-mit-news-office-explained-neural-networks|Explained: Neural networks (MIT News)]]: a short account of neural networks going in and out of fashion for more than 70 years, from their first proposal in 1944 and the first trainable network in 1957 to the revival driven by GPUs, and what the "deep" in deep learning refers to.

## Tests
#### Question: Open
id:: 3a4e7e8c-143d-4e28-8392-9eb045ba29a4
level:: basic
content:: What is a neural network, in plain terms? What are its weights, and what sets them?
example-answer:: A neural network is made of many simple units arranged in layers: each unit takes in numbers from the layer before, combines them and passes a number on to the next layer. Its weights are the strengths of the connections between units. They aren't written by hand but set during training, and they determine what the network does.
assessment-instructions:: Target mental model: A neural network is made of many simple units (artificial neurons) arranged in layers, each passing numbers on to units in the next layer through connections. The weights are the strengths of those connections. They are numbers set by training rather than by hand, and they determine what the network computes.

#### Question: Open
id:: e609b999-53db-488f-8472-579b5550c90f
content:: Neural networks are often said to be "inspired by the brain". What idea did they take from the brain, and what is one important way a unit in a neural network differs from a neuron in a brain? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Names the borrowed idea: many simple units connected in a network, each passing signals on to others, with the strengths of the connections shaping what the whole does. Accept "neurons linked by connections of different strengths" or "learning by adjusting the strengths of connections".
- 50: Names one real difference. Any one of: a unit is far simpler than a neuron (it combines the numbers coming in, using its weights, and passes on a single number, while a neuron is a complex living cell with chemical and electrical signalling and timing); networks are trained by a mathematical procedure on data, not the way brains learn; networks are arranged in neat layers and run as calculations on chips, unlike the brain's tangled, constantly active wiring. Doesn't count if the answer also says the network simulates or copies the brain.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They took the idea of lots of simple connected units whose connection strengths change with learning; but an artificial unit just adds up weighted numbers and passes one number on, far simpler than a real neuron."

#### Question: Open
id:: 516a03b4-9863-41de-9645-776df7c0a1eb
content:: A colleague says: "The language models behind today's chatbots are basically the same kind of thing as a small network that reads handwritten digits: layers of simple units passing numbers through weighted connections. They're just vastly bigger." How far is that right? Say what the two have in common, and name one real difference apart from size. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Agrees the claim is largely right and says what they share: both are neural networks made of units in layers, passing numbers through connections whose weights were set by training. Doesn't count if the answer says language models aren't neural networks, or that they work by looking up stored answers or following hand-written rules.
- 50: Names one real difference other than size. Any one of: the architecture (language models use the transformer, a different arrangement of layers that includes attention); what they're trained on and for (huge amounts of text, to predict what comes next, rather than labelled images of digits); what goes in and comes out (text broken into tokens rather than pixel brightnesses; a prediction of the next piece of text rather than a digit).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: both are neural networks, layers of units with weights set by training. But language models use a different architecture, the transformer, and are trained on text to predict the next word."

#### Question: Choice
id:: ac6f92ee-a61b-4279-a367-6b86dcd57da5
content:: A company says its new product is built with "deep learning". What does that term tell you about the product?
options::
- [x] It uses a network with many layers of simple units.
- It models what its inputs mean, not just surface patterns.
- It was trained on an unusually large, varied dataset.
- It keeps learning from its users after release.
shuffle:: true

#### Question: Choice
id:: 6164a7fe-5d00-4d23-91c9-3fa91054c7c6
content:: The transformer, introduced in 2017, underlies today's large language models. What kind of thing is it?
options::
- [x] A particular arrangement of a neural network's layers and connections
- A training method that took the place of neural networks for language
- A collection of text, gathered from the web, used to train chatbots
- A type of computer chip built to run language models quickly
shuffle:: true

#### Question: Open
id:: dcf5b909-94c5-4053-af5d-9d58cded1b42
content:: The first trainable neural network was built in the late 1950s, and the method still used to train them was popularised in 1986. Yet neural networks only took over AI after a network called AlexNet won an image-recognition contest by a wide margin in 2012. What had been missing before? Name two things. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Enough computing power to train large networks. Accept GPUs (graphics chips) doing many calculations in parallel, or simply much faster or cheaper computers.
- 50: Much larger datasets to train on. Accept ImageNet's million-plus labelled images, the growth of the internet as a source of images and text, or "big data".

Neither element counts if the only thing named is a new theory of intelligence or a better understanding of the brain. Don't take marks off for also naming improved training techniques.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Computers powerful enough to train big networks, mainly GPUs, and large labelled datasets like ImageNet."

#### Question: Open
id:: cab2c6c2-e6d2-48ca-ba76-1c29a19a7dfb
content:: Before neural networks took over, systems for recognising speech, recognising objects in photos and translating text were mostly built separately, each relying on features or rules that experts in that task had designed by hand. How did neural networks change this, and why did that change speed up progress across AI? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says one general method, a neural network trained on examples, came to be used for all these tasks, with the network learning what to pay attention to from data instead of experts designing it.
- 50: Any one of: an improvement to the general method, the hardware or the scale helps every task at once; a new task needs data and compute rather than years of task-specific expert design; progress no longer depended on slow, separate hand-engineering in each field.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "One method, training a neural network on lots of examples, replaced the hand-built systems in every field, so better methods, more compute or more data helped all tasks at once."

#### Question: Open
id:: dd1317a4-2280-458e-8d1e-c1b5ba1e4889
content:: Each unit in a neural network does something very simple: it combines the numbers coming in, using its weights, and passes a single number on. Yet frontier language models built from such units can write working computer code. What accounts for that? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says the ability lies in the whole network, not in any one unit: very many simple units (billions of weights) combined across many layers can compute very complex things, and what they compute is set by the values training gave the weights. A short answer passes if it makes clear the complexity comes from how a huge number of simple parts are combined and tuned by training. Doesn't count if it says some other component, such as hand-written rules or a database of stored answers, does the complex work.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's the combination: billions of weights across many layers, tuned by training on huge amounts of text and code, add up to something far more capable than any single unit."

#### Question: Open
id:: 914562bd-086d-4728-9b12-d624f9cbf182
content:: A speaker says: "With AI, you can't check why a system made a decision, because nobody wrote its rules: they came out of training." A listener objects that this isn't true of every kind of AI. What kind of AI could the listener have in mind, and why doesn't the speaker's point apply to it? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: A kind of AI that isn't a trained neural network: AI whose rules or procedures people wrote by hand. The description alone is enough; examples aren't needed, and naming a particular system earns nothing extra.
- 50: Why the point doesn't apply: its rules or procedures were written by people, so they can be read and the steps behind a decision traced. Doesn't count if it says only that such systems are simpler, with nothing on their rules being written and readable.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "AI built from rules that people wrote by hand rather than learned in training. Since people wrote the rules, you can read them and trace why it made a decision."
