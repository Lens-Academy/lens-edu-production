---
id: 95d58fee-6763-44e1-8418-a9a645e77ef3
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the basic idea of machine learning: instead of following rules that someone wrote, a system is shown data, and its parameters are adjusted over and over until it does better on an objective. Know that the result is called a model, in the mathematical sense rather than the product sense, and that the values its parameters end up with are called its weights. Whoever has a copy of the weights has the model itself.

Because a model is its weights, anyone who gets hold of the weights can run the model and change it, whether they got them through an open release or by theft. That's why so much discussion of AI security and openness comes down to who holds the weights.

**What you'll be able to do:**
- When asked, explain in two or three sentences how a machine learning system comes to do a task, using the **key terms** to say what the system is given, what gets adjusted, and what it's adjusted toward.
- Given one of the **key terms**, or a sentence that uses one, say in a sentence what it means there.
- Given a scenario in which a model's weights are released openly, stolen, copied or kept secret, say what the people who now hold the weights can do with them, and what the weights alone don't give them.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- training data
- objective
- parameters
- training
- model (in the mathematical sense)
- weights

**Common confusions:**
- "ChatGPT is the model." (a product treated as the model it runs)
- "Chatting with a model changes its weights."
- "Open weights means you get the training data and training code too."

%% Not covered here: why nobody writes or fully understands a model's behavior ([[Built vs. grown]]); what models are made of and why deep learning took over ([[Neural networks]]); learning from rewards (Reinforcement learning). %%

%% Why this node, and why these parts: We're including this node because nearly everything later in the course, from how models are trained (Module 3) to weight security and open release, assumes a learner knows that AI behavior comes from adjusting parameters against an objective, and that the result is a file of numbers. The key terms are the vocabulary people use without explaining; recognizing them is enough. The weights scenario is the ability that matters most for x-risk: it's what makes theft, open release and proliferation real issues, and learners should see both what weights give (the model, to run and modify) and what they don't (training data, training code). The confusions are the three mistakes about models and weights that most often derail conversations about deployment and openness, and all sides would agree they're mistakes. We left out gradient descent, loss curves and the supervised/unsupervised taxonomy, per the scope note, and generalization and overfitting, which aren't named there and aren't needed for the weights point. %%

## Self-check
How well could you explain how a machine learning system learns, and what a model's weights are?
- Easily. I could teach it to a newcomer, including what someone could and couldn't do with a model's leaked weights. → mastered
- I know the basic idea of learning from data, but I'm vague on what weights are or why they matter. → check
- I've heard terms like "training" and "weights", but I couldn't explain how the learning happens. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Compute]]

## Lenses
Nobody programs a chatbot's behavior rule by rule. Its behavior comes from training, in which a huge set of numbers is adjusted again and again. Start with this short 3Blue1Brown video on how a language model is trained, and watch up to where it introduces the transformer. It shows what the model is given, which numbers change, and what they are changed toward.

- [[../Lenses/3blue1brown-large-language-models-explained-briefly|Large Language Models explained briefly (3Blue1Brown)]]

Machine learning took over from an older approach in which researchers wrote the rules themselves. If that contrast is new to you, read the first section of Richard Ngo's introduction, "Paradigms of artificial intelligence". He explains what he means by "free parameters".

- Optional: [[../Lenses/ngo-a-short-introduction-to-machine-learning|A short introduction to machine learning (Alignment Forum)]]

What does someone get when a company releases a model's weights? Read this article on OpenAI's open-weight models up to the heading "Open or no, GPT-OSS turns up the heat". It explains what the release leaves out.

- [[../Lenses/smith-openais-new-model-challenges-metas-open-source-dominance|OpenAI's GPT-OSS Challenges Meta's Leadership in Open-Weight AI (IEEE Spectrum)]]

Whoever holds the weights holds the model, so the question of who gets access to them is central to AI security. The cards below look at how developers control access, and at the threat of theft.

- Going further: [[../Lenses/AI Safety Atlas - Strategies - Misuse Prevention Strategies|Misuse Prevention Strategies (AI Safety Atlas)]]: the range of ways to give access to a model, from internal use only, through an API, to fully open weights, and why stolen weights make controls on access irrelevant. Read from the start to the Ajeya Cotra quote, and the first paragraph of "Internal Access Controls".
- Going further: [[../Lenses/nevo-securing-ai-model-weights-preventing-theft-and-misuse-of-frontier-models|Securing AI Model Weights (RAND)]]: why weights are the "crown jewels" of an AI developer, the range of attackers from opportunistic criminals to nation states, and what labs should do first. Read "Summary" and "Recommendations".

## Tests
#### Question: Open
id:: 9c22ee65-4ffd-44fb-9bc2-acac4fe5b73f
level:: basic
content:: How does a machine learning system learn to do a task, and what are the resulting model's weights?
example-answer:: Nobody writes rules for the task. The system is given training data, and a huge set of numbers inside it, its parameters, is adjusted over and over so that it does better on an objective, such as predicting the next word of a text. The weights are the values those parameters end up with: together they are the trained model, so a copy of the weights is a copy of the model.
assessment-instructions:: Target mental model: In machine learning, nobody writes the rules for the task. The system is shown training data, and its parameters (numbers inside it) are adjusted again and again so that it does better on an objective, a target such as predicting the next word or labelling images correctly. The weights are the values the parameters end up with after training; they are the trained model itself, so whoever has a copy of the weights has the model.

#### Question: Open
id:: c11707d4-531d-413c-9290-c278563f0403
content:: Criminals steal the weights of a frontier AI model that cost its developer a very large sum to train. Do they have to repeat that training, or anything like it, before they can use the model? Say why or why not, and name what they would need in order to run it. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says no: the weights are the result of the training (they are the trained model), so whoever has them can use the model without training it again. Accept "the expensive part is already done" or "the training is in the weights". Doesn't count if it says they would need the training data, or would have to retrain the model or redo a large part of the training.
- 50: Names computing hardware to run the model: chips or GPUs, servers, a data center, or rented cloud computing. For a frontier model this is a substantial amount, but far less than training took. Also accept software or code to run the model.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "No: the weights are the trained model, so the training is already done. They just need enough chips or servers to run it."

#### Question: Open
id:: 200c8967-7aa0-4b9b-b89c-3ccaadb2b5f6
content:: Alex tells a chatbot that its answer to a maths question was wrong, and in the same chat it corrects itself. The next day Sam, a different user, asks the same question and gets the original wrong answer. Why didn't Alex's correction carry over to Sam? And what would have to happen to the model itself for corrections like Alex's to change its answers for everyone? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says that chatting with a model doesn't change its weights: they stay fixed while it is being used, so Alex's correction existed only in that conversation (its context), which Sam's chat doesn't share. Accept "the model doesn't learn from conversations as they happen". Don't mark down an answer that also mentions memory features (kept outside the weights, usually per user) or that companies may later use conversations to train new models; both are true. Doesn't count if it says the model learned from Alex but the change hasn't reached Sam yet, or that Alex's correction is stored in the weights only for Alex.
- 50: Says the model would have to be trained further, or a new version trained, so that its weights change: for example, with conversations or corrections like Alex's included in the training data. Accept "fine-tune it on such corrections" or "update the weights". Doesn't count if the only change named is adding the correction to a database or list the model looks up.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Using a model doesn't change its weights, so the correction only lived in Alex's conversation. The developer would have to train the model further on corrections like that, changing its weights."

#### Question: Open
id:: ae5669ec-4ead-4065-8080-ee0111f949e2
content:: A company that runs a popular chatbot app publishes the weights of the model behind it. People who download the weights and run the model on their own computers find it doesn't behave quite like the app. Name two things the app adds, outside the model's weights, that could explain the difference. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Names one thing the app adds outside the weights. Any one of: hidden instructions given to the model with each conversation (a system prompt); filters or classifiers that check what goes in or comes out; memory of a user's earlier conversations; tools such as web search, running code or reading files; routing some requests to other models; settings for how answers are generated, such as how random they are or how long they can be.
- 50: Names a second, different one from the same list.

Doesn't count as one of the two: that the app's model has more training data, or that it keeps learning from its users.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The app gives the model hidden instructions (a system prompt) and tools like web search, and neither is part of the weights."

#### Question: Choice
id:: 06150cce-1cc6-492b-8dcb-301c1b154d57
content:: Some companies have released models as open weights, such as Meta's Llama models and Alibaba's Qwen models: anyone can download the weights and the code to run them. Which of these can a downloader do with such a release?
options::
- [x] Train it further on data of their own
- See which documents it was trained on
- Rerun the training that produced it
- Read the rules that set its behavior
shuffle:: true

#### Question: Open
id:: 9bf336fe-9acf-4af4-bf01-5dd73d24d162
content:: A developer wants its model to give helpful, honest answers. Why can't the words "be helpful and honest" themselves serve as the training objective? Say what an objective has to be for training to work, and name one thing the developer could use as the objective instead. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says that an objective has to give a score that can be computed for each output or training example, because training works by adjusting the parameters to improve that score; a goal stated in words doesn't give a number by itself. Accept "it has to be measurable", "something the system can be scored against automatically" or "a number training can push up or down". Doesn't count if it says the model can simply be told the goal and training will follow it.
- 50: Names a measurable stand-in. Any one of: ratings of answers by human judges (or a model trained to predict those ratings); scores from another AI model that grades answers against written principles; how closely answers match example answers written by people; predicting the next word of text, which is how models first learn language. Accept any other target that gives a computed score.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Training needs a score it can calculate for each answer, so it can adjust the numbers to raise it; 'be helpful' isn't a score. The developer could use people's ratings of how helpful answers are."

#### Question: Choice
id:: d4125fe2-b58a-44c7-a595-e7308d786488
content:: A lab offers its model only through its own app and online service, running on its own servers. An attacker steals the model's weights and runs the model on their own servers. Which of these safety measures is in place when the attacker uses this copy?
options::
- [x] Refusals the model learned during training
- Filters that screen requests before they reach the model
- Monitoring that flags suspicious use to the lab
- None of the lab's safety measures
shuffle:: true

#### Question: Open
id:: 7845782a-1c22-49c8-a3c9-58333251933b
content:: A researcher argues: "If a lab offers its model only through its own app and online service, it can fix a dangerous behavior after release, and the fix reaches every user. If it releases the weights openly, it can't." How far is that right? Explain why in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says the claim is right, or largely right. An answer may add caveats and still get full marks: the fix may be imperfect; the closed lab's control holds only while its weights aren't stolen or leaked; the open lab can publish a fixed version. Doesn't count if it says the claim is mostly wrong, for example that the lab can push updates to, or switch off, copies people have downloaded, or that a lab can't change a model it has already deployed.
- 50: Gives the reason: with a closed model, the only running copies are the lab's own, so changing them (training further, adding filters, or withdrawing the model) changes it for every user; with open weights, copies already downloaded keep the old weights, and the lab can't change, recall or monitor them, only publish a fixed version that people may not use. Accept an answer that explains either side clearly.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: a closed model runs only on the lab's servers, so changing it there changes it for everyone. Downloaded weights are copies the lab can't reach; it can only release a new version, which people may ignore."

#### Question: Choice
id:: 5f82d297-7d7f-49d2-ab5b-d210d9e6bb13
content:: In machine learning, the trained system is called a "model". What does "model" mean here?
options::
- [x] A function, set by training, that turns inputs into outputs
- A scaled-down simulation of how the human brain works
- One release in a company's line of AI products and apps
- A simplified description of the task, written by its developers
shuffle:: true

#### Question: Open
id:: 6d11847b-b4b5-4624-aa09-8149db239e99
content:: A company's spam filter is a machine learning model. A new kind of spam starts getting through. How would the team get the model to catch it? Say what they would give the system, and what would change in the model as a result. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: Says they would collect examples of the new spam, marked as spam (alongside ordinary email), and add them to the training data.
- 50: Says they would then train the model again or further on that data, so that its parameters (weights) are adjusted until it does better at telling spam from other email, giving new weights. Doesn't count if the only change named is programmers writing or editing a rule for the new spam. An answer may also mention a hand-written rule as a stopgap, as long as it describes the retraining.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They'd add examples of the new spam, labelled as spam, to the training data and train the model further, which adjusts its weights until it flags that kind of email."
