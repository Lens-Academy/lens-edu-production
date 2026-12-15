---
id: '8a3e2c6d-d935-4753-9187-77ba1d1240d3'
title: "Steganography"
duration_minutes: 30
upstream_key: "iliad-online#THU-5"
upstream_commit: '5f42530397a09f663973f38c5c76367de5ed5b4f'
synced_from:
  source: "iliad-online"
  url: "https://iliad-intensive.org/safety/steganography/"
authors:
  - "Stephan Wäldchen (Independent)"
  - "Louis Jaburi (EleutherAI)"
  - "Julian Schulz (Meridian Research)"
source_url: "https://iliad-intensive.org/safety/steganography/"
---

#### Text
content::
*Europe and India 13:30-14:00 CET / 18:00-18:30 IST · Americas 12:30-13:00 PT / 15:30-16:00 ET · on your own, 30 minutes*

Read the four sections below on your own. They skip the Stego Game, which needs a group in one room.

Post your questions about **Steganography** in [its thread in #online-intensive](https://discord.com/channels/1376305163777605774/1582119977949995223) on Iliad's Discord.

#### Text
content::
\### 4.1 Introduction to steganography

Steganography is the art and science of hidden communication. Unlike cryptography, which protects the content of a message by making it unreadable to outsiders, steganography seeks to conceal the very existence of the message itself. A secret note may be embedded in an innocent-looking image, a line of text, a sound file, or even a network protocol, so that an observer sees only ordinary communication. At its core, steganography asks a subtle question: how can information be transmitted without revealing that communication is taking place at all?

A steganographic setup typically consists of:

- **A sender and a receiver**, often called the encoder and decoder, who share a secret key.
- **A communication channel**, through which messages are transmitted.
- **A distribution of innocent messages**, describing what ordinary communication over the channel looks like.
- **A message space**, containing the secret messages that the sender may wish to transmit.
- **An encoding procedure**, which embeds a secret message into an apparently innocent message.
- **A decoding procedure**, which recovers the secret message from the received communication.
- **A correctness condition**, requiring that decoding succeeds with high probability.
- **An adversary**, or warden, who observes the communication and tries to distinguish ordinary messages from steganographic ones.
- **A security condition**, requiring that the adversary's distinguishing advantage is small.

#### Text
content::
\### 4.3 Perfect Steganography vs Computational Steganography

Perfect steganography, or information-theoretic steganography, means that without the secret key, the attacker doesn't have enough information to retrieve the secret payload message, no matter how much computational power they have. We included here a short proof of the entropy of the message being lower-bounded by the entropy of the key. This explains why perfect security would be cumbersome in practice, as it needs the key length to scale linearly with message length.

A short shared key cannot give unbounded perfect IT indistinguishability, so one typically settles for **computational indistinguishability**. Under standard cryptographic assumptions such as the existence of **one-way functions** (hence Pseudo-Random Functions), any **efficient** attacker cannot distinguish the stego-text from the innocent one except with negligible advantage. This does **not** protect against an attacker with unlimited computation, but the generic attack is exhaustive search over the key space, so the effort is at most about $$2^{\lambda}$$, and security aims to be of that order.

#### Text
content::
\### 4.4 A practical strategy for Steganography with LLMs

**Core Idea**: At every generation step, a language model produces a probability distribution over the next token. For example: cat: 0.5, dog: 0.3, fox: 0.2. Normally, the model samples a random number $$u \in [0,1]$$ and chooses the token according to cumulative probability intervals:

- cat if $$u < 0.5$$
- dog if $$0.5 \leq u < 0.8$$
- fox if $$0.8 \leq u < 1$$

The paper keeps this exact sampling procedure, but instead of using fresh randomness, it generates the random value using a secret-keyed pseudorandom function (PRF). The authors describe their universal steganographic scheme in the following way:

1. **Sample exactly like the original LLM**. At each step, the LLM gives a next-token distribution. The scheme draws a uniform value from a secret-keyed PRF and uses it to sample from that distribution. Since the value is uniform-looking, the token distribution is unchanged.
2. **Make the PRF depend on the hidden symbol**. To transmit a code symbol $$\sigma \in \{\texttt{0},\texttt{1},\leftarrow\}$$, the generator uses randomness like $$F_{k}(r,i,\sigma)$$ where $$k$$ is the secret key, $$i$$ is the token position, and $$r$$ is a response-specific random prefix. Generate tokens while "pushing" one symbol. For several consecutive tokens, the generator samples using the PRF stream corresponding to the current symbol $$\sigma$$. The visible text still follows the normal LLM distribution.
3. **Decoder scores all candidate symbols.** The decoder knows $$k$$, so for the observed tokens it computes scores for each candidate symbol: $$\sigma = \texttt{0},\texttt{1},\leftarrow$$ The correct symbol's score tends to grow faster. Once one score crosses a threshold, the decoder records that symbol and resets the scores.
4. Use dynamic error correction. Because the decoder can occasionally pick the wrong symbol, the hidden payload is first encoded with a dynamic error-correcting code over $$\{\texttt{0},\texttt{1},\leftarrow\}$$. The symbol $$\leftarrow$$ acts like a backspace, letting the code repair earlier decoding errors.
5. **Repeat until the response ends.** The generated response contains as many hidden code symbols as its length and entropy allow. Longer, higher-entropy responses carry more payload.
6. **Avoid reuse across many queries.** For full security, the model first generates a natural high-entropy prefix $$r$$. This prefix is included in later PRF inputs, making each response use effectively fresh keyed randomness.

#### Text
content::
\### 4.5 Relevance for AI Safety

- Chain-of-Thought monitoring is, at the moment, the only really practical approach to find out how LLMs reason. Using steganography, models can however hide what they are thinking from monitors. This can arise naturally and quickly, as soon as there is any optimisation pressure on the COT to censor certain thoughts: [Models can hide COT with steganography](https://arxiv.org/html/2506.01926v2)
- Models can collude with each other for nefarious purposes and scheme without human overseers noticing. [Steganography can arise and not easily prevented by paraphrasing](https://arxiv.org/pdf/2410.03768)
- Crucial information could be smuggled out of frontier labs, such as model weights ([Model weight extractions](https://arxiv.org/pdf/2511.02620)) which allows either bad actors to run strong models, the model to proliferate copies of itself to run independently.

Julian Schulz's lecture deck (Slides row, "Steganography") covers the theory, LLM steganography via minimum-entropy coupling, AI-safety relevance, learned steganography and backdoors. Exercise: [Watermarking](https://colab.research.google.com/github/wusche1/Iliad_steganography_and_backdoors/blob/main/exercises/watermarking/notebook.ipynb).

#### Text
content::
**Discuss:** Post questions in [the Steganography thread](https://discord.com/channels/1376305163777605774/1582119977949995223).
