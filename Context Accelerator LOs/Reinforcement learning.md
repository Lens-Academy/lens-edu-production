---
id: abb56265-f7dc-4084-9157-aadf6707cf6d
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand reinforcement learning: training a system by letting it try things and rewarding what works, instead of showing it examples to copy (supervised learning). Know how game-playing systems learned this way to go past human level: AlphaGo beat one of the world's best Go players, and AlphaZero then beat AlphaGo and the top chess and shogi programs. Also know where the rewards come from when language models are trained this way, and why the reward used in training isn't necessarily the goal that the trained system ends up with.

Since 2024, AI companies have greatly expanded their use of reinforcement learning on their newest models. Many worries about training going wrong turn on what a system really learns from being rewarded. If you know how this kind of training works, you can judge those worries, and see how training can produce behaviour that nobody demonstrated.

**What you'll be able to do:**
- When asked, explain in two or three sentences how reinforcement learning trains a system, using the **key terms** to say what the system does, what it gets back and what changes as a result.
- Given one of the **key terms**, or a sentence that uses one, say in a sentence what it means there.
- Given one of the differences listed under **how reinforcement learning differs from learning from examples**, say in a sentence or two what it means and what it makes easier or harder. For example, a system that learns only from its own attempts can find better ways of doing a task than any it was shown, but learns little until some of its attempts earn a reward.
- Given a task, say in a sentence or two whether reinforcement learning or learning from examples would suit it better, and why, considering whether good examples exist and whether attempts can be scored cheaply.
- When asked, say in two or three sentences how AlphaGo and AlphaZero learned to play, what each learned from, and why reinforcement learning could take them past the level of the best human players.
- Given a description of a step in training a language model, say whether it is reinforcement learning or learning from examples, and if it is reinforcement learning, which of the **sources of reward in training language models** it uses.

**Key terms:**
- environment
- action
- reward
- episode
- policy
- self-play

**How reinforcement learning differs from learning from examples:**
- the feedback is a score for what the system did, not a correct answer to copy
- the system learns from its own attempts, so it has to try things out, including ones that fail
- the reward may come only after a long series of actions, so the system has to learn which of them earned it

**Sources of reward in training language models:**
- ratings by people, through a reward model trained to predict them (reinforcement learning from human feedback)
- judgments by an AI model, for example against written principles or a grading rubric
- automatic checks of the result, such as whether a maths answer is right, code passes its tests or a task in a software environment was completed

%% Not covered here: how RLHF works and its limits ([[Post-training]]); training models to reason step by step on checkable answers ([[Reasoning models]]); systems exploiting a flawed reward ([[Specification gaming]]). %%

%% Why this node, and why these parts: Post-training, Reasoning models, Specification gaming and Goal misgeneralization all assume learners know what learning from rewards is, and it's the part of training that has grown fastest since 2024, so learners need the basic picture before those nodes. The core is the contrast with learning from examples (Machine learning and Pretraining teach that side): the differences list gives the three standard ones, and the task-suitability ability turns them into a judgement learners can use when they hear that some skill will or won't be trained with RL. AlphaGo and AlphaZero are the scope note's classic case and the clearest demonstration that RL can go past human examples; AlphaGo started from human games and AlphaZero didn't, which makes the contrast concrete. Other game systems (Atari, Dota, StarCraft) are left out as more of the same. For language models the list is where the reward comes from, not the post-training methods themselves, so it doesn't reteach Post-training's methods list; the ability is to recognise RL in a described training step. The reward-vs-goal point is a line in the outcome text, worded with "not necessarily", as the scope note asks: enough to set up Goal misgeneralization (whose basic question tests it) and Specification gaming without teaching the debate over whether trained systems become reward-seekers (Turner's "Reward is not the optimization target" vs. replies, and recent reward-seeking findings). Left out: algorithms (Q-learning, policy gradients, value functions), exploration–exploitation as a term, and whether RL on language models adds new abilities or mainly draws out what pretraining learned, which is contested and belongs nearer Reasoning models. The key terms are the vocabulary of safety writing about RL ("RL environments", "the policy", "per episode"); "agent" is left out because Agents and goals already covers its senses. %%

## Self-check
How well could you explain how reinforcement learning trains an AI system, and how it's used on today's language models?
- I could teach it in depth: how AlphaGo learned, how language models are trained with rewards, and what a reward does and doesn't teach. → mastered
- I know the basic idea of learning from rewards, but couldn't say much about how it's used on language models. → check
- I've heard of reinforcement learning, but couldn't say how it differs from other ways of training. → prime
- It's new to me. → learn

## Requires
- [[Machine learning]]

## Helpful first
- [[Large language models]]
- [[Pretraining]]

## Lenses
Reinforcement learning trains a system by scoring what it does, not by giving it answers to copy. Andrej Karpathy, a founding member of OpenAI, shows how it works for language models and for AlphaGo. The lens shows two parts of his long video, skipping a stretch on reasoning models in between.

- [[../Lenses/Karpathy - Deep Dive into LLMs, reinforcement learning and AlphaGo (video only)|Deep Dive into LLMs: reinforcement learning (Andrej Karpathy)]]

AlphaGo started from human games. AlphaZero came after it; if you don't know what AlphaZero learned from, read DeepMind's page on it.

- Optional: [AlphaZero: Shedding new light on chess, shogi, and Go (Google DeepMind)](https://deepmind.google/research/breakthroughs/alphazero/)

Language models are now trained this way inside "RL environments": software in which a model attempts tasks and is graded. If that term is new to you, read this FAQ from Epoch AI; the lens shows its first two questions.

- Optional: [[../Lenses/Denain - What RL environments are and how labs use them|An FAQ on reinforcement learning environments (Epoch AI)]]

The cards below give the standard terms more formally, and one view of what a reward does and doesn't teach.

- Going further: [[../Lenses/Atlas - Reinforcement learning basics (Primer to Policies)|Reinforcement Learning (AI Safety Atlas)]]: a short textbook-style recap of the basic terms, including environment, action, reward and policy, with notation you can skip. The lens shows the sections from "Primer" to the end of "Policies".
- Going further: [[../Lenses/Turner - Reward is not the optimization target (opening)|Reward is not the optimization target (Alex Turner)]]: a 2022 essay on whether a system trained with rewards comes to pursue the reward itself; one side of a live debate. The lens shows the opening, up to the heading The siren-like suggestiveness of the word “reward”.

## Tests
#### Question: Open
id:: adde04b2-0112-4409-b8fa-9cafa78f6ee6
level:: basic
content:: How does reinforcement learning train an AI system, and how does it differ from training it on examples to copy?
example-answer:: The system tries actions, such as moves in a game or answers to problems, and gets a reward that scores how well it did. Training then makes the actions that earned more reward more likely, so the system improves by trial and error. Training on examples shows it the right output to copy; reinforcement learning gives it only a score for what it did itself.
assessment-instructions:: Target mental model: In reinforcement learning a system acts in an environment (it takes actions, for example over a game or a task, called an episode) and gets back a reward, a score for how well it did. Training adjusts the system (its policy, the way it chooses actions) so that behaviour that earned more reward becomes more likely, so it learns by trial and error from its own attempts, failed ones included. Learning from examples instead gives the correct output to imitate; reinforcement learning gives only a score, so the system has to find for itself what works.

#### Question: Choice
id:: 1a215b4e-4f00-4926-8859-36d02c2728b5
content:: A report on a reinforcement learning run says: "We updated the policy after every batch of 64 episodes." What does "the policy" mean here?
options::
- [x] The model's way of choosing an action in each situation, which training changes
- The developer's written rules on what the model may do
- The scoring rule that decides how much reward each attempt gets
- The researchers' plan for how the training run should proceed
shuffle:: true

#### Question: Open
id:: 244f278b-ef14-459d-82be-9b418a35267e
content:: AlphaGo first learned Go by training to predict the moves people played in a large collection of human games. It then kept improving by reinforcement learning, playing many games against versions of itself and being rewarded for wins. Why could learning from rewards take it beyond the best human players, when learning from human games was unlikely to? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Why learning from human games has a limit: it trains the system to play like the people in the games, mistakes included, so at best it gets roughly as good as the play it copies. Accept "it can only be as good as its teachers" or similar.
- 60: Why rewards can go further, any one of: the reward depends on winning, not on matching human moves, so any move that helps win gets reinforced, including moves no human would play (such as AlphaGo's "move 37" against Lee Sedol); playing itself gives an unlimited supply of games, against opponents that get stronger as it does, so it isn't held back by the level of human players; it can practise far more games than any human ever plays and learn from each result.

AlphaGo beat Lee Sedol, one of the strongest players, 4–1 in March 2016. Mentioning that its search over possible moves also helped is fine but not required.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Copying human games can at best make it about as good as the people it copies. Rewards depend only on winning, so any move that wins gets reinforced, even moves no human would play, and playing itself keeps giving it stronger opponents."

#### Question: Choice
id:: 5454d6e5-7664-4edc-aff9-8229cd8dab25
content:: AlphaZero, which DeepMind built after AlphaGo, came to play Go better than the 2016 version of AlphaGo. What did AlphaZero learn from?
options::
- [x] Games against itself, starting from random moves and the rules alone
- Human games first, then games it played against itself
- Games against AlphaGo, learning from the moves that beat it
- Strategy principles written by expert players, then games against itself
shuffle:: true

#### Question: Open
id:: eb1d3ca3-16b1-4baf-bb87-852ae589fb55
content:: A system learns Go by reinforcement learning. The only reward comes at the end of each game: a win or a loss after a couple of hundred moves. Training makes every move played in a won game a little more likely and every move in a lost game a little less likely, though a won game can contain poor moves. Why does this still teach good moves? And why does it take a very large number of games to do so? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it still works: across many games, a good move tends to turn up in won games more often than in lost ones, and a poor move the other way round, so on balance good moves are pushed up and poor ones down; the luck of any one game averages out. Also accept that the system can learn to estimate which positions tend to lead to wins, which tells it about individual moves before the game ends.
- 50: Why it needs so many games: a single result is shared among hundreds of moves, many of which didn't matter or were poor, so one game says very little about any particular move; the signal is weak and noisy and only becomes reliable when added up over very many games. Accept "the system has to work out which moves earned the win, and it can only do that statistically".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Over many games, good moves show up in wins more often than in losses, so on balance they get reinforced. But one win says little about any single move among hundreds, so it takes a huge number of games for that to add up."

#### Question: Choice
id:: 69cc30d4-6bee-40d7-b0d5-8795882a8e1b
content:: A lab is deciding how to train its language model on each of these tasks. For which would it most likely rely mainly on training from examples rather than on reinforcement learning?
options::
- [x] Answering customers in house style, with thousands of approved replies
- Fixing bugs in code so that a project's existing test suite passes
- Solving maths competition problems whose final answers are already known
- Playing a strategy game in a simulator that reports who won each match
shuffle:: true

#### Question: Open
id:: f2e13858-ee98-4ca6-a1be-15a895f8a9bc
content:: When labs train a language model by reinforcement learning on a new kind of task, where a program can check each attempt, they usually first train it on examples of the task done well. Why not use reinforcement learning from the start, since the check could in principle teach the task on its own? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: reinforcement learning learns only from attempts that earn reward, and a model that hasn't learned the task yet rarely succeeds, so nearly all its attempts score nothing and it has little to learn from (or learns very slowly, wasting compute); training on examples first gets it to where some attempts succeed, so there is something to reinforce; examples teach the basics (such as the format of a good answer) far more cheaply than trial and error would; starting close to good examples keeps the model's attempts sensible, so reinforcement learning is less likely to drift into strange strategies. Don't mark down an answer that adds that a strong enough pretrained model may already succeed sometimes, so reinforcement learning can then work without the examples step.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Until some attempts succeed, the model gets no reward to learn from, and a model that hasn't seen the task done rarely succeeds. Training on good examples first gets it to where some attempts pass the check, so there's something to reinforce."

#### Question: Choice
id:: f17a2051-6741-45bb-9f19-af6cfb2c162d
content:: Which of these steps in training a language model is reinforcement learning?
options::
- [x] A grader model scores the model's own answers against a rubric, and training favours high scorers
- The model is trained to reproduce answers that a stronger AI model wrote to the same questions
- The model is trained on maths solutions written by experts, each with its checked final answer
- The model is trained on replies written by staff, each approved by a reviewer before use
shuffle:: true

#### Question: Open
id:: 9ece8436-a0a5-4f2d-a5a5-44fdedeec89e
content:: A lab wants to use reinforcement learning to train its model on two tasks: proving maths theorems, and writing bedtime stories that young children enjoy. For each task, what could score the model's attempts, and why does that suit the task? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Theorems: an automatic check, such as a proof checker that confirms a formal proof is valid, or a comparison with known answers; it suits because correctness can be checked exactly, cheaply and at scale. Also accept an AI model judging the proofs (for example against a rubric), with a sound reason, such as that informal proofs can't be checked by a program.
- 50: Stories: people's judgments, either rating stories directly or through a reward model trained to predict their ratings, or an AI model judging stories against a rubric or written guidance; it suits because whether children enjoy a story can't be checked by a program, so it needs judgment. Doesn't count if the only source given for stories is a simple automatic measure such as length or reading level.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "For theorems, a proof checker can tell automatically and exactly whether each proof is valid. For stories there's no such check, so the score has to come from people's ratings, through a reward model trained on them, or from an AI judge with a rubric."

#### Question: Open
id:: 233f84c6-73d4-44ee-8811-6cc64ed450f2
content:: A safety researcher says: "If a model was trained only to imitate examples, looking at the examples gives you a fair idea of what kinds of thing it will do. If it was trained mainly by reinforcement learning, its training data tells you much less." How far is this right? Give a reason from how reinforcement learning trains a system. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Says it is largely right, or partly right while still saying reinforcement learning's data tells you less. Adding that imitation-trained models can also generalise in surprising ways, so their examples give only a rough idea, is fine. Doesn't count if it says a reinforcement-learning-trained model is as predictable from its training data as an imitation-trained one, or more.
- 60: A reason, any one of: in reinforcement learning the data is tasks and a reward, which say what gets rewarded but not how to earn it; the system finds its own ways by trial and error, and whatever earned reward is reinforced, including strategies nobody wrote, demonstrated or expected (such as a game move no human would play, or an unintended shortcut to the reward); with imitation, the examples themselves show the behaviour being trained.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Largely right. An imitating model is trained toward the behaviour in its examples, but reinforcement learning only says what gets rewarded, so the model can be pushed toward any strategy it finds that earns reward, including ones nobody showed it or expected."
