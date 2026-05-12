# [INFO159] Lectures + Readings

# Lecture 1 - Intro (1/20)

NPL is interdisciplinary → used in many majors

Turing Test → human vs computer can tell difference who wrote it

LLM → mainly performs well on trained data or sentiment analysis

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image.png)

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(2).png)

# Lecture 2 / Unit 2 - Word (1/22)

Tokenization → break down sentences or words into basic units

Subtokenization → breaking words into smaller units (prefixes, suffixes, etc)
Word Types: number of **distinct words** in a vocabulary
Word Instances: total number of running words in a text (in other words **tokens**)
Byte-Pair Encoding: algorithm that breaks down text into tokens

- letter statistics → common letters pairings to predict the next letter
- tokenized → add most frequent pairs (including spaces)
Morphemes → the minimal meaning-bearing units in a language
Types → unique instances
Tokens → breakdown of sentences into word breaks
Chi-Squared Test → compare corpus A vs corpus B
Herdan’s/Heap’s Law → relationship between vocabulary size grows indefinitely with corpus size

## Reading Unit 2

1. What is the difference between word types and word instances? You should be able to correctly count the number of word types and instances in a passage of text.
    - word types are total distinct or unique words and word instances are tokens
1. What are some examples of how defining what counts as a “word” is difficult, even in English? What makes tokenization in languages like Chinese and Japanese difficult?
    - words in english are difficult mainly due to words that are multiple words like “New York”, in other languages their is usually no breaks in sentences like spaces which incurs lots of ambiguity
1. What is a function word?
    - words like “the”, “a”, “to”
1. What is a subword, and how is it different from a "word"?
    - a unit smaller than word → in subword tokenization which breaks down words into smaller words if in the dataset but if in test set would break the unknown word into known words
1. You should be able to use your recollection of the BPE algorithm to generate a BPE vocabulary given an input corpus (see algorithm in figure 2.6, along with discussion around it).
    - BPE → merges frequent pairs by merging, merge frequent pairs then update corpus with new pairs
1. Regular expressions: you should be able to use regular expressions to match a pattern in an input text, including character disjunctions, optionality, wildcards and capturing groups.
    - [abc] ← stands for must match one character
    - ? ← one or none
        - one or many
        - ← none or many
1. How are regular expressions relevant to tokenization?
    - used to split text by punctuation or whitespace or contractions apart. mainly used for cleaning, splitting, and standardizing text

# Lecture 3 / Unit 5 - Lexical Semantics (1/27)

Cosine Similarity → frequency correlation between two vector words where 1 is upper bound (high correlation) and 0 is lower bound (low correlation)
- equation:

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(3).png)

TF-IDF (Term Frequency-Inverse Document Frequency)→ the row count divide by total row count times log, if every row contains at least one count of the word

- IDF Score equation: every row count divide by total rows times log, if every row contains the then log(5/5)
Point Mutual Information → how two variables rely on one another, how word x relates/would have word y nearby
Positive PMI → log(0) is negative infinite, but we only want minimum 0 so we use PPMI
- equation:
    - PMI (w = sword, c = stab) = log(P(w = sword, c = stab)/P(w = sword) * P(c = stab)) → log((8/785) / (202/785 * 21/785))
Word2Vec → generate a probability that another word will be observed in context (window area)
Dot Product: x^Ty or sum xi * yi
Sigmoid Function: 1/(1+exp(-x))
Dimensionality Reduction: negative of uncommon words and positive common words, basically changing weights
SemAxis: one axis that are two opposite ends, then match words based on the axis
- poor ←→ rich axis and a bunch of words connected to the axis

## Reading Unit 5

Distributional Hypothesis → words in similar environments tend to have similar meanings
Lemma → citation form of a word (like sing) and Wordforms → are different forms (like sung or sang)
Synonyms → different forms provide different meanings, defined as not True Synonyms
Similarity → related by association like cat and dog
Connotation → words that carry meaning on emotion of sentiment
Embedding is relating similar words in similar context to one another
Dense Vectors are generalize to be better because fewer parameters to learn and capture synonyms better than sparse vectors

1. Given two vectors, how do we calculate the cosine similarity between them? What are the upper and lower bounds of cosine similarity? Geometrically, what does this quantity represent?
    - equation which is the sum of x and y divide by square root of the sum of x squared times the square root of the sum of y squared. with an upper bound of one and a lower bund of 0. upper bound of one is more correlated and a lower bound of 0 meaning no correlation
1. In your own words, describe the distributional hypothesis as a way of thinking about word meanings
    - word meanings are defined by words around it or sentences it is involved in share similar meaning
1. What is a dense vs sparse vector? Give an example of a dense and sparse vector in the context of the different methods of representing word meanings.
    - sparse vector: very long dimensionality equal to the vocabulary, but being sparse because most of the values in the vector are zero. better when dealing with more diverse vocabulary, more inefficient and expensive
        - [0, … , 0, 442, 8, 2, …, 0, 0] ← where the entire vector is zero but words in the window are values
        - TF-IDF (Term Frequency-Inverse Document Frequency)→ the row count divide by total row count times log, if every row contains at least one count of the word
    - dense vector (or embedding vector): shorter dimensionality and contain mostly real-valued numbers
        - Word2Vec → vector area is smaller and many values do not correspond to the word by being negative
1. Why is it useful to represent words as dense vectors in a latent semantic space? Describe some applications of these vectors (word embeddings).
    - dense vectors outperforms sparse vectors in latent semantic space. dense vectors have fewer weights and the smaller vector/parameter space helps reduce overfitting. applications include:
        - sentiment analysis: good at adding unknown (training data) words to the embedding space
        - analogical reasoning: vector arithmetic → king - man + woman → queen
        - historical semantics: word association over history
        - information retrieval: word similarities that do not share the same keywords
1. What is self-supervised learning, and why is it useful? How is word2vec an example of self-supervised learning?
    - representing learning where the training data generates its own supervision signal, where humans are needed to label. Word2Vec is a prime example because it utilized running text documents to train a classifier based on neighboring context words as positive neighbors and unconnected words as negative neighbors, labeling its own raw data
1. You should be able to step through the word2vec (skip-gram) algorithm (sections 5.5.1 and 5.5.2) to explain the prediction task, how the negative sampling works, and how the loss is calculated and the weights are updated.
    - Prediction Task: compute probability that c is a real context word for target word w (P(+ | w, c)), which is calculated using the sigmoid function.
    - Negative Sampling: using both positive and negative examples so that positive examples would not have only positive examples. negative examples were labeled as “noise words”, chosen on weighted frequency to give rare words slighty higher probability.
    - Calculated Loss:

![Screenshot 2026-02-10 at 12.46.24 PM.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Screenshot%202026-02-10%20at%2012.46.24%E2%80%AFPM.png)

    

    - Updating Weights: Stochastic Gradient Descent (SGD) used to minimize loss
        1. moves the target embedding w closer to context embedding c_pos
        2. moves the target embedding w further away from the noise embedding c_neg
        3. updates the context embedding (c_pos and c_neg) correspondingly
1. How might “bias” be encoded in word embeddings? How can we measure or represent this bias?
    - based on training text and where sources come from, the vector represent based on trained text.
    - analogy tests: father is to doctor as mother is to X, biased in gender
    - cosine similarity: similarity between two vectors between 1 and 0
    - historical analysis: training embedding on text from different decades, how bias shifts overtime
1. How are word embeddings evaluated for quality?
    - Extrinsic Evaluation: using vectors and adding vectors improves or worsens performance of a task
    - Intrinsic Evaluation: the test the quality of the vectors directly using specific datasets like WordSim-353 and SimLex-999:
        - similarity correlation using cosine similarity
        - analogy tasks: a is to b as c is to d
        - contextual similarity: using SCWS or WiC for similarity judgement

## QUIZ 1

- 1/27 Reading + Lecture



# Lecture 4 / Unit 4 - Classification (1/29)

Classification → x is all text and y is what to find

- supervised learning → given training data of x find y pairs by learning ĥ(x)
- categorical, enumerable (countable) categories
Text Categorization

| **task**                                                                                                     | **x**  | **y**                            |
| ------------------------------------------------------------------------------------------------------------ | ------ | -------------------------------- |
| language ID                                                                                                  | text   | [english, mandarin, greek, …]    |
| spam classification                                                                                          | emails | [spam, no spam]                  |
| genre classification                                                                                         | novel  | [detective, romance, gothic, …]  |
| sentiment analysis                                                                                           | text   | [positive, negative, neutral, …] |
|                                                                                                              |        |                                  |
| Sentiment Analysis → is the entire text positive or negative or neutral with respect to the implicit target? |        |                                  |

- the use of positive/negative tone
- Sentiment Dictionaries → choice of words and comparing positive vs negative
- sentiment analysis is hard because many times it requires deep world + contextual knowledge
ĥ(x) → classification function
- formal structure of learning; logistic regression or convolutional neural network
- the representation of data

Bag of Words → unordered frequency count of words

Binary Logistic Regression →

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(4).png)

Conditional Likelihood → dot product → exp → binary logistic regression (sigmoid) → we want the probability ot be high

- gradient ascent → maximize conditional log likelihood
- gradient descent → minimize conditional log likelihood

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(5).png)

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(6).png)

Gradient Descent → derivative of the sum of log 0 and log 1 of binary logistic regression

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(7).png)

Batch Gradient Descent → updates every training point for every beta update, slower
Stochastic Gradient Descent → updates data points AFTER beta

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(8).png)

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(9).png)

L2 Regularization → shrinks all weights to small values

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(10).png)

L1 Regularization → penalize large weights to exactly zero

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(11).png)

- encourages coefficients to be exactly 0.

Multiclass Logistic Regression →

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(12).png)

Confusion Matrix →

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(13).png)


Evaluation → A critical part of development new algorithms and methods and demonstrating that they work

Accuracy → diagonal of confusion matrix divide by number of N

Precision → sum of true divide by sum of total predicted. ex → 100/(100 + 30) is positive precision

Recall → sum fo true divide by sum of total true. ex → 100 / (100 + 2 + 15) is true positive

F score →

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(14).png)

## Reading Unit 4

Classification → the process of labeling an input, primary example is sentiment analysis
Logistic Regression → supervised machine learning algorithm
A probabilistic classifier consists of four main components:

1. Feature representation: A vector representing the input.
2. Classification function: Computes the estimated class probability (e.g., Sigmoid or Softmax).
3. Objective function: A loss function to minimize error (e.g., Cross-Entropy).
4. Optimization algorithm: A method to update parameters (e.g., Stochastic Gradient Descent).

# Lecture 5 / Unit 6d - Annotation (2/3)

Dogmatism → without a doubt true without evidence

Literary Time → how fast to read a passage

Annotation Pipeline →

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(15).png)

Annotation Guidelines →

Adjudication → Adjudication is the process of deciding on a single annotation for a piece of text, using information about the independent annotations.

Cohen’s Kappa →

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(16).png)

- good for two categories
- observed agreement rate: diagonal
    - 88/100 = 0.88
- expected agreement rate: rows * column of one feature + rows * column of second feature
    - 15/100 * 11/100 + 85/100 * 89/100 = 0.773

Fleiss’ Kappa →

- good for 3+ categories
- Observed Agreement (Pˉ): You calculate the proportion of agreeing pairs for each subject, then average them.
- Expected Agreement (Pˉe​): You calculate the proportion of total assignments to each category (across all subjects) and square them.

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(17).png)

Krippendorf’s Alpha

- measures disagreement
- Do​ (Observed Disagreement): The weighted average of disagreements. If two raters disagree on a Nominal value (A vs B), the weight is 1. If they disagree on Ordinal data (Low vs High), the weight is higher than (Low vs Medium).
- De​ (Expected Disagreement): The disagreement expected by chance, essentially treating all observations as if they were thrown into a bucket and randomly paired.

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(18).png)

## Reading Unit 6 ← different book

# Lecture 6 / Unit 6 - Neural Classification (2/5)

Neural Networks

- Non-linear interactions of input features
- Multiple layers to capture hierarchical structure
- Tremendous flexibility on design choices (exchange feature
engineering for model engineering)
- Articulate model structure and use the chain rule to derive parameter
updates.

Feedforward Neural Network

- input to output needs at least one hidden layer

Activation Functions

- sigmoid function

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(19).png)

- tanh function

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(20).png)

- ReLU function

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(21).png)

Back-propagation → Given training samples of <x,y> pairs, we can use stochastic gradient descent to find the values of W and V that minimize the loss.

Convolutional Networks

- 2D Convolution → reduction in 2D
- 1D Convolution → a signal processing and neural network operation that slides a filter (kernel) along one dimension of data—typically time, text, or sensor sequences—to extract local feature
- Indicator Vector →

## Reading Unit 6

- 

## QUIZ 2

- 1/29 and 2/3 Reading + Lecture



# Lecture 7 - Attention + Transformers (2/10)

BERT

- dynamic
- BERT improves search engine results, sentiment analysis, and text classification by understanding the context of words in a sentence.

Word2Vec

- static

Transformers

- contextualization language models, including casual self-attention (GPT), and bidirectional attention.



Questions

## Reading Unit 8

**Causal Transformer Language Models** Chapter 8 introduces the standard architecture for modern causal (left-to-right or autoregressive) language models: the **Transformer**. Unlike recurrent networks that process text sequentially, transformers process sequences using an architecture built entirely on attention mechanisms, passing tokens through deep stacks of identical transformer blocks.

**Input Embeddings and Positional Encoding** To process text, a transformer first converts input tokens into dense vectors of dimension $d$ (often called the model dimensionality). However, because transformers evaluate all tokens simultaneously without inherent sequential order, they must be explicitly told where each word is located. This is achieved using **positional embeddings**.

- **Token Embedding:** The vocabulary token is mapped to an initial dense vector (e.g., $W$) via an embedding matrix.
- **Positional Embedding:** A distinct vector representing the absolute position of the token (e.g., position 1, position 2) is added to the token embedding. For example, in the sentence "Janet will back the bill," the token "Janet" is summed with a positional vector for index 1, "will" with a vector for index 2, and so on. The resulting composite vectors are fed into the bottom of the transformer.

**The Attention Mechanism** The core innovation of the transformer is **Self-Attention**. Attention solves the challenge of long-distance linguistic dependencies, such as pronoun coreference and word sense disambiguation. For example, in the sentence *"The chicken didn't cross the road because it was too tired,"* the model must associate the pronoun *"it"* with *"chicken."* If the sentence ends with *"because it was too wide,"* *"it"* refers to the *"road."* Attention allows the model to build a context-aware representation for *"it"* by dynamically "looking back" and heavily weighting the representations of prior words like *"chicken"* or *"road"*.

Attention relies on three distinct roles for each token, implemented via separate weight matrices ($W^Q, W^K, W^V$):

1. **Query ($q$):** The current token being processed, searching for relevant past context.
2. **Key ($k$):** The preceding tokens being evaluated for relevance against the query.
3. **Value ($v$):** The actual content/meaning of the preceding token that will be extracted if the key matches the query.

To compute attention, the model calculates the dot product between the query vector of the current token and the key vectors of all prior tokens (and itself). Because large dimensions can cause dot products to explode in magnitude and disrupt gradients, the score is scaled by dividing by the square root of the dimension ($\sqrt{d_k}$). A softmax function normalizes these scores into a probability distribution, which is then used to compute a weighted sum of the **Value** vectors.

**Masking and Multi-Head Attention** Because this is a causal (left-to-right) language model, it must not "cheat" by looking at future words during training. This is enforced via **Masking**: the upper-triangular elements of the $QK^T$ attention matrix (representing future tokens) are set to $-\infty$. The softmax function turns these into zero, effectively blocking future information.

Rather than having a single attention operation, transformers use **Multi-Head Attention**. The process is run in parallel across $A$ different "heads," each with its own query, key, and value matrices. This allows different heads to specialize in learning different linguistic phenomena (e.g., one head might focus on grammatical agreement, while another tracks pronouns). The outputs of all heads are concatenated and multiplied by a final projection matrix ($W^O$) to restore the original vector dimension.

**The Transformer Block and Residual Stream** The attention layer is nested inside a broader **Transformer Block**, and language models are built by stacking many of these blocks (e.g., 96 blocks for GPT-3). The architecture follows a **residual stream** design: the input vector flows straight through the network, and at each block, transformations are calculated and added back into the main stream. This allows the model to incrementally enrich the token's representation layer by layer.

Each block consists of:

- **Layer Normalization:** Applied before major transformations, this stabilizes neural network training by normalizing the vector to have a mean of zero and a standard deviation of one, along with learned gain ($\gamma$) and offset ($\beta$) parameters.
- **Multi-Head Attention:** The "token-mixing" component that pulls information from preceding tokens.
- **Feedforward Network (FFN):** A two-layer fully connected network applied independently to each token's vector. It typically expands the vector to a much larger hidden dimension ($d_{ff}$) before shrinking it back down.

**The Language Modeling Head** Once the residual stream passes through the final transformer block, the model must predict the next word. It does this using a **Language Modeling Head**, which multiplies the final $d$-dimensional vector by an unembedding matrix. Often, this unembedding matrix is simply the transpose of the initial input embedding matrix (a technique called weight tying). This maps the dense vector back into a massive vector of "logits" representing every word in the vocabulary, which is then converted into probabilities via softmax.

**Decoding and Sampling Methods** To generate text from these probabilities, we can greedily pick the most likely word, but this often yields boring and repetitive text. Instead, models use random sampling, adjusting for a balance between quality and diversity:

- **Top-k Sampling:** The model truncates the distribution to only the $k$ most likely next words, renormalizes their probabilities, and samples from them.
- **Top-p (Nucleus) Sampling:** A more dynamic approach where the model samples from the smallest set of top words whose cumulative probability mass exceeds $p$ (e.g., 0.90). If the model is highly confident, it might only sample from 2 words; if it is uncertain, it might sample from 50, avoiding the arbitrary cutoff of a fixed $k$.

**Scaling, Training, and Efficiency** Transformers are trained using cross-entropy loss over massive datasets. Research has revealed **Scaling Laws**, showing that a model's loss drops in a predictable power-law relationship based on three factors: the number of parameters ($N$), the size of the training dataset ($D$), and the computational budget ($C$).

Due to the immense scale of these models, several efficiency tricks are necessary:

- **KV Cache:** During autoregressive generation, the model predicts one token at a time. To prevent redundantly recalculating the Query, Key, and Value matrices for all past tokens at every step, the Key and Value vectors are saved in memory (the KV cache) and retrieved when generating the next token.
- **LoRA (Low-Rank Adaptation):** A Parameter-Efficient Fine-Tuning (PEFT) method. Fine-tuning a massive model requires updating billions of weights, which is computationally prohibitive. LoRA freezes the original pretrained weights (e.g., matrix $W$) and instead injects two small, low-rank matrices ($A$ and $B$). The model only updates these small matrices during training, simulating a full weight update at a fraction of the computational and memory cost.

**Mechanistic Interpretability** Transformers learn to solve tasks from prompts without their weights being updated—a phenomenon known as **in-context learning**. Researchers study the internal mechanisms driving this behavior:

- **Induction Heads:** Specific attention heads that implement a "prefix matching and copying" algorithm to predict repeating patterns. If the model sees the sequence "She owns vintage cars... owning vintage [MASK]", an induction head will match the current token "vintage" to the past token "vintage", and increase the probability of copying the subsequent token, "cars".
- **Logit Lens:** An interpretability tool where researchers take a vector from an intermediate layer of the transformer and multiply it by the final unembedding matrix. This allows them to "peek" at what the model is internally predicting long before the final layer.



# Lecture 8 - Language Models (2/12)

Vocabulary *v* → is a finite set of discrete symbols (e.g., words, characters)

- *v+* is infinite vocabularies until reaches a STOP

Language Models provide us with a way to quantify the likelihood of a sequence — i.e., plausible sentences.

Markov Assumption → probability based on the previous token

- a good language model should judge unseen real language to have high probability

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(22).png)

Perplexity

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(23).png)

Classification → A mapping h from input data x (drawn from instance space 𝓧) to a label (or labels) y from some enumerable output space 𝒴



## Reading Unit 3

**Bidirectional Transformer Encoders** Unlike causal (left-to-right) language models which are designed to autoregressively generate the next token in a sequence, masked language models use a **bidirectional transformer encoder** architecture. Causal models are considered "decoder-only" and are limited because they can only look at prior context. In contrast, bidirectional encoders are "encoder-only" and use self-attention to map sequences of input embeddings into output embeddings by looking at the entire input sequence simultaneously—both the left and right context.

This bidirectional attention is achieved by simply **removing the causal attention mask** from the $QK^T$ matrix in the self-attention mechanism. Without masking, the attention computation allows each token to draw information from future tokens, meaning the output embeddings are highly contextualized representations of each input token.

For example, the classic English-only model **BERT** (Bidirectional Encoder Representations from Transformers) utilizes 12 transformer layers, an input context window of 512 tokens, and a WordPiece subword vocabulary of 30,000 tokens, resulting in roughly 100 million parameters. A larger, multilingual counterpart, **XLM-RoBERTa**, utilizes a 250,000-token SentencePiece Unigram vocabulary across 100 languages, scaling up to 550 million parameters. These inputs are always converted to subword tokens prior to processing.

**Training Bidirectional Encoders: Denoising and MLM** Because the model can see the entire sentence, a traditional "guess-the-next-word" task is impossible—the model would simply look ahead at the answer. Instead, these models are trained using a **cloze task** or **denoising** objective, where the input text is corrupted by masking, deleting, or substituting words, and the model must recover the original input.

The primary training objective is **Masked Language Modeling (MLM)**. During pretraining on massive unannotated corpora, 15% of the input tokens are randomly selected to be manipulated. To ensure the model learns to actually predict words rather than just memorizing a specific mask token, the selected tokens are manipulated in three ways:

- **80% of the time**, the token is replaced with `[MASK]`. Example: *lunch was delicious* $\rightarrow$ *lunch was [MASK]*.
- **10% of the time**, the token is replaced with a random vocabulary token. Example: *lunch was delicious* $\rightarrow$ *lunch was gasp*.
- **10% of the time**, the token is left unchanged. Example: *lunch was delicious* $\rightarrow$ *lunch was delicious*.

The model processes these embeddings and attempts to predict the original tokens. **Cross-entropy loss** is calculated based only on the model's predictions for the manipulated tokens; the other 85% of tokens in the sentence act as context but do not contribute to the loss function.

**Next Sentence Prediction (NSP)** To help the model understand relationships between pairs of sentences—a crucial skill for tasks like paraphrase detection or logical entailment—BERT employs a secondary training objective called **Next Sentence Prediction (NSP)**.

For this, two special tokens are introduced: a `[CLS]` token is prepended to the start of the sequence, and a `[SEP]` token separates the two sentences. In 50% of the training examples, the two sentences are sequentially adjacent in the source text; in the other 50%, the second sentence is randomly drawn from a different document. The final output vector associated with the `[CLS]` token is passed to an NSP classification head to guess whether the sentences are a true pair. While BERT relies on NSP, later models like RoBERTa drop this objective and instead pack contiguous sentences up to the 512-token limit.

**Multilingual Pretraining** When pretraining models on dozens or hundreds of languages, developers must balance the training data so that low-resource languages are not ignored. If sampling were strictly proportional to real-world frequency, English would dominate. To fix this, researchers use a **smoothed probability distribution** ($\alpha=0.3$) that upweights the probability of sampling from less-represented languages, ensuring a more balanced subword vocabulary. However, excessive multilinguality can cause a "curse of multilinguality," where per-language performance drops, or give models an "accent" where English grammatical structures bleed into lower-resource language representations.

**Contextual Embeddings and Word Sense** Pretrained models can be used to generate **contextual embeddings**. Unlike static models like Word2Vec or GloVe that assign a single, fixed vector to a vocabulary word, masked language models generate a distinct vector for a word every single time it appears in a new context. Usually, the meaning representation for a token is extracted by averaging the outputs from the final four layers of the transformer.

This is incredibly useful for modeling **polysemy** (words with multiple meanings) and **Word Sense Disambiguation (WSD)**. For instance, "mouse" can mean a rodent or a computer device, and "bank" can mean a financial institution or a river slope. In an embedding space, different instances of a word cluster together based on their context-specific sense.

WSD can be solved using a **nearest-neighbor algorithm**. First, an average contextual embedding is computed for every known sense of a word using a labeled training corpus. Then, when encountering a new word at test time, its contextual embedding is compared to the precomputed sense embeddings using cosine similarity to find the closest match.

**Anisotropy in Word Similarity** Contextual embeddings suffer from **anisotropy**, a phenomenon where all vectors in the model tend to point in a similar direction, resulting in artificially high cosine similarities even for unrelated words. This is often driven by a few "rogue dimensions" with extremely high variance. To fix this and restore isotropy (uniformity in all directions), embeddings must be **standardized** (z-scored) by subtracting the mean of all embeddings in the corpus and dividing by the standard deviation.

**Fine-Tuning for Classification Tasks** Instead of prompting, these models are usually deployed using **fine-tuning**—a form of transfer learning where the pretrained parameters are mostly frozen (or minimally adjusted) while a new, task-specific neural network "head" is trained on top using supervised data.

- **Sequence Classification (Text Classification):** Used for tasks like sentiment analysis (e.g., categorizing a text as positive, negative, or neutral). The input is prepended with a `[CLS]` token, and its final output vector serves as a summary representation of the entire text. This vector is passed through a classification head (like a softmax layer) trained on labeled sentiment data.
- **Sequence-Pair Classification:** Used for **Natural Language Inference (NLI)**, which determines if a "premise" sentence entails, contradicts, or is neutral to a "hypothesis" sentence. For example, the premise *Jon walked back to the town to the smithy* and the hypothesis *Jon traveled back to his hometown* share a "Neutral" relationship. Just like in NSP pretraining, the two sentences are fed into the model separated by `[SEP]`, and the `[CLS]` token's vector is routed to a classifier.

**Fine-Tuning for Sequence Labeling: Named Entity Recognition (NER)** Sequence labeling requires assigning a specific class to every single token in an input. The most prominent example is **Named Entity Recognition (NER)**, which identifies spans of text representing proper names like Persons (PER), Organizations (ORG), Locations (LOC), or Geo-Political Entities (GPE).

Because entities often span multiple words, NER commonly uses **BIO Tagging**.

- **B** stands for Beginning (the first word of an entity).
- **I** stands for Inside (subsequent words in the entity).
- **O** stands for Outside (not an entity). For example, in the phrase *Jane Villanueva of United*, the tags would be *Jane (B-PER), Villanueva (I-PER), of (O), United (B-ORG)*.

To fine-tune for NER, the output vector for *every* input token is passed through a distinct classification head that outputs a probability distribution over the possible BIO tags. Because models process subwords rather than full words, a misalignment occurs. During decoding, the simplest solution is to apply the predicted tag of a word's *first* subword piece to the entire word, ignoring the subsequent pieces. Finally, these systems are evaluated using precision, recall, and F1 measure on the extracted entity chunks.

# Lecture 9 - Language Models II (2/17)

## 

## Reading Unit 10

**Language Models and N-Grams** A language model (LM) is a machine learning model that predicts upcoming words or assigns probabilities to entire sentences. These models are foundational in applications like grammar and spelling correction, speech recognition, and augmentative communication.

The simplest type of language model is the **n-gram**, which refers to a sequence of $n$ words. For instance, a bigram is a two-word sequence, and a trigram is a three-word sequence. To compute the joint probability of an entire sentence, we use the chain rule of probability, which multiplies the conditional probability of each word given all preceding words. However, in real language, it is impossible to estimate probabilities for long, exact contexts because language is infinitely creative and many sequences will never appear in a given corpus.

To solve this, n-gram models use the **Markov assumption**, which approximates the entire history by looking only at the last few preceding words. In a bigram model, the probability of a word given its entire history is approximated by just the probability of the word given the single preceding word: $P(w_n|w_{1:n-1}) \approx P(w_n|w_{n-1})$.

**Estimating Probabilities** N-gram probabilities are estimated using **Maximum Likelihood Estimation (MLE)**. This approach counts the relative frequency of sequences in a training corpus and normalizes the counts so that the resulting probabilities fall between 0 and 1.

- **Formula:** $P(w_n|w_{n-1}) = \frac{C(w_{n-1}w_n)}{C(w_{n-1})}$.
- **Example:** Imagine a tiny training corpus containing the sentence `<s> I am Sam </s>` (where `<s>` and `</s>` are sentence boundary markers). The word "I" appears 3 times in total. The bigram "I am" appears 2 times. The MLE probability of "am" given "I" is $P(am|I) = \frac{2}{3} \approx 0.67$.

Because language models require multiplying many small probabilities together, which would cause numerical underflow in standard computing, the calculations and storage are done using **log probabilities**. Addition in log space is equivalent to multiplication in linear space, which preserves the scale.

**Evaluating Language Models** Language models must be evaluated to see how well they perform.

- **Extrinsic evaluation** embeds the LM into an end-to-end application (like machine translation) and measures the system's overall performance. Because this is expensive, we often rely on independent metrics.
- **Intrinsic evaluation** measures the quality of the model independent of any application.

Evaluation requires splitting data into a **training set** (to learn parameters), a **development set** (to tune the model iteratively), and a **held-out test set** (for unbiased final evaluation). It is critical to never test on the training data. Doing so causes **data contamination**, which introduces bias and makes model performance look artificially high.

**Perplexity** The standard intrinsic evaluation metric is **perplexity**. It is calculated as the inverse probability of the test set, normalized by the number of words $N$ (by taking the $N$th root).

- **Formula:** $Perplexity(W) = \sqrt[N]{\frac{1}{P(w_1w_2...w_N)}}$. A **lower perplexity** means a better model. If the LM accurately predicts the test set, it assigns a higher probability to the text (meaning it is less "surprised"), which mathematically results in a lower perplexity.

Perplexity can also be conceptualized as the **weighted average branching factor** of a language, representing the average number of possible next words that can follow any given word. For example, in an artificial language consisting of only three words (red, blue, green) that appear with equal probability, the perplexity is exactly 3. If the distribution heavily favors "red", the text becomes more predictable, and the perplexity drops.

**Generalization, Overfitting, and Sampling** We can visualize what an LM has learned by **sampling** sentences from it. This means generating text by randomly choosing next words according to their likelihood. The longer the n-gram context (e.g., trigrams vs. unigrams), the more locally coherent the sampled sentence will be.

However, n-gram models are highly susceptible to their training corpus. A model trained on Shakespeare will confidently generate Shakespearean-style text but will be entirely useless at predicting text from the Wall Street Journal. Therefore, a language model must be trained on a corpus that matches the specific genre and dialect of the task it is intended for. Unseen subwords or characters are managed using subword tokenization to prevent the model from failing on out-of-vocabulary terms.

**Smoothing, Interpolation, and Backoff** A major problem with MLE is that any n-gram sequence that happens to be missing from the training set is assigned a probability of zero. This causes the probability of the entire test sentence to drop to zero and makes it mathematically impossible to compute perplexity. To prevent this, models use **smoothing** (or discounting) algorithms that shave a small amount of probability mass from frequent events and give it to unseen events.

- **Laplace (Add-One) Smoothing:** This baseline method simply adds 1 to every n-gram count before normalization. For unigrams, the formula is $P(w_i) = \frac{c_i+1}{N+V}$, where $V$ is the total number of vocabulary words. While intuitive, it performs poorly because it shifts far too much probability mass to the vast number of unseen combinations.
- **Add-k Smoothing:** An alternative that adds a smaller fractional count (like $0.01$) rather than a full 1, though it still falls short for modern language modeling.
- **Interpolation:** This strategy solves data sparsity by mixing probabilities from different n-gram orders. A trigram probability might be estimated by taking a weighted average of trigram, bigram, and unigram probabilities. The weights ($\lambda$) are learned by maximizing the likelihood of a held-out development corpus.
- **Stupid Backoff:** A simpler approach that abandons the requirement of a true probability distribution. If an $n$-gram has a count of zero, the model simply "backs off" to an $(n-1)$-gram, penalizing it with a fixed weight (like $0.4$). It does not explicitly discount higher-order probabilities, but works very well in practice.

**Advanced Concept: Relation to Entropy** Information theory provides the foundation for perplexity. **Entropy** is a measure of information, mathematically representing a lower bound on the number of bits required to encode a piece of information. Because we do not know the true probability distribution of natural language, we approximate it using our language model, which gives us **cross-entropy**. The cross-entropy of a model is an upper bound on the true entropy of the language. Perplexity is mathematically defined as $2$ raised to the power of this cross-entropy metric.



# MIDTERM #1

**Concepts & Definitions:**

**Word Type:** The number of distinct unique words in a corpus or vocabulary.

**Word Instance (Token):** The total number of running words or discrete sequence elements in a text.

**Morpheme:** The minimal meaning-bearing unit of a language, subdivided into **roots** (supplying the main meaning) and **affixes** (adding additional grammatical meaning).

**Tokenization:** The process of segmenting running input text into discrete tokens.

**Byte-Pair Encoding (BPE):** A standard subword tokenization algorithm that builds a vocabulary by iteratively merging the most frequent adjacent character sequences.

**Regular Expression (Regex):** An algebraic notation for characterizing and searching for sets of strings, heavily used in the pre-tokenization stage. It uses operators like the **Kleene *** (zero or more occurrences), **Kleene +** (one or more occurrences), and **wildcards (.)**.

**Unicode Code Point:** An abstract, unique hexadecimal representation for every character in the world's scripts (e.g., U+0061 for 'a').

**Language Model (LM):** A machine learning model that assigns a probability to an entire sentence or gives a probability distribution over possible next words.

**N-gram:** A sequence of *n* words. An n-gram model approximates the probability of a word given its entire history by only looking at the previous $n-1$ words (Markov assumption).

**Perplexity (PP):** An intrinsic evaluation metric for language models. It is the inverse probability of a test set, normalized by the number of words.

**Entropy:** A theoretical lower bound on the number of bits required to encode a piece of information.

**Cross-Entropy:** A metric used to estimate the true entropy of a distribution when using a modeled approximation; it serves as an upper bound on true entropy.

**Text Classification:** The task of assigning a discrete label/category to a text (e.g., Sentiment Analysis, Spam Detection).

**Logistic Regression:** A probabilistic classifier that extracts weighted features from an input to compute the probability of a class.

**Gradient Descent:** An optimization algorithm that iteratively finds the minimum of a loss function by moving weights in the opposite direction of the steepest slope (gradient).

**Overfitting & Regularization:** Overfitting occurs when a model perfectly fits training noise but fails to generalize. Regularization penalizes large weights to prevent this.

**Precision and Recall:** Evaluation metrics used over accuracy when classes are imbalanced. Precision is $\frac{True Positives}{True Positives + False Positives}$; Recall is $\frac{True Positives}{True Positives + False Negatives}$.

**Feedforward Neural Network:** A multi-layer architecture where information flows sequentially from input to output without cycles.

**Hidden Layer:** An intermediate layer of neural units that learns to represent non-linear combinations of the input features.

**Activation Functions:** Non-linear functions applied at nodes. Without them, a multi-layer network collapses mathematically into a simple linear regression.

**Error Backpropagation:** An algorithm that calculates gradients for all weights in deep layers by passing the error signal backward through the computation graph using the chain rule.

**Vector Semantics:** Representing word meaning as a point in a multidimensional semantic space derived from the word's distribution (context).

**Static Embeddings:** Short, dense vectors representing words where each word has one fixed vector (e.g., Word2Vec) regardless of its context.

**Word2Vec (Skip-Gram with Negative Sampling):** A self-supervised algorithm that learns dense embeddings by training a binary classifier to predict whether a "noise" word or a true contextual word neighbors a target word.

**Encoder:** An architecture that processes sequences bidirectionally (looking at both left and right context simultaneously) to output deeply contextualized representations. Used heavily in BERT for interpretative tasks like Named Entity Recognition.

**Decoder (Autoregressive):** An architecture that processes sequences strictly left-to-right to conditionally generate novel output tokens.

**Encoder-Decoder:** An architecture mapping an input sequence to a completely different output sequence (e.g., Machine Translation).

**Contextual Embeddings:** Unlike static embeddings, these represent a word instance dynamically based on the specific sentence it appears in.

**Masked Language Model (MLM):** A training objective (used by BERT) where random tokens are hidden, and the model must recover them using bidirectional context.

**Self-Attention:** A mechanism where a token builds its contextual representation by querying all other tokens in the sequence and taking a weighted sum of their values based on semantic relevance.

**KV Cache:** An inference optimization that stores previously computed Key and Value vectors for past tokens, preventing redundant matrix multiplications during left-to-right generation.

**Instruction Tuning (SFT):** The first post-training phase. It fine-tunes a base pre-trained model on human-crafted pairs of instructions and responses so it acts as an assistant rather than just predicting random internet text.

**RLHF (Reinforcement Learning from Human Feedback):** An alignment framework where a Reward Model is trained on human preference rankings, and the LLM policy is updated via Reinforcement Learning to maximize those rewards.

**DPO (Direct Preference Optimization):** A mathematical alternative to RLHF that algebraicaly bypasses the need for an explicit reward model, fine-tuning the LLM directly on preference data using a simple classification loss.

**LoRA (Low-Rank Adaptation):** A parameter-efficient fine-tuning (PEFT) method. Instead of updating massive pretrained weight matrices, it updates small, low-rank decomposition matrices ($A$ and $B$), saving immense compute and memory.

**Chain-of-Thought (CoT) Prompting:** A test-time/inference technique. By providing demonstrations that include step-by-step reasoning, the model is forced to output intermediate logic, drastically improving performance on math and complex reasoning.

**Annotation Guidelines:** The explicit guidebook that dictates exactly how an abstract schema or tag-set is applied to real text data (e.g., rules for boundary spans in Named Entity Recognition).

**Adjudication:** The manual process of resolving disagreements between different human annotators to construct the ultimate "Gold Standard" corpus for machine learning training.

**Inter-Annotator Agreement (IAA):** Statistical metrics used to prove that a task is well-defined and reproducible by measuring how frequently human labelers make the exact same annotation decisions.

**Handling Unknown Words (OOV):** You have a great section on smoothing, but you should also include how LMs handle Out-Of-Vocabulary words using a special **`<UNK>`** (unknown) token.

**Interpolation and Backoff:** While you included Laplace smoothing, modern n-gram models usually rely on mixing different n-gram orders.

**Interpolation:** Mixing probability estimates from different n-gram orders (e.g., a weighted sum of unigram, bigram, and trigram probabilities).

**Stupid Backoff:** An algorithm where if a higher-order n-gram has a count of zero, the model "backs off" to a lower-order n-gram, penalized by a fixed weight.

**Intrinsic vs. Extrinsic Evaluation:** **Intrinsic evaluation** measures the model independent of any application (like Perplexity), whereas **Extrinsic evaluation** embeds the LM in a downstream task (like machine translation) to measure actual performance improvements.

**Count-Based Embeddings (Co-occurrence Matrix):** Before getting to Word2Vec, the text introduces the **word-context matrix**, a simple vector space model where dimensions are distinct words in the vocabulary and cell values are the raw counts of how often words co-occur in a specific window. These form sparse, long vectors.

**TF-IDF Weighting:** You should mention **tf-idf**, which is introduced as the most popular weighting function applied to the raw counts in a co-occurrence matrix to better reflect semantic importance.

**Positional Embeddings:** Because parallel self-attention has no inherent concept of sequence order, positional embeddings must be added to the input token embeddings so the model knows where words are located in the sequence.

**Multi-Head Attention:** Instead of a single attention calculation, transformers project the queries, keys, and values multiple times in parallel ("heads") to allow the model to simultaneously attend to different types of semantic relationships.

**Residual (Skip) Connections:** Connections that bypass a layer and add the input directly to the layer's output. This creates a "residual stream" that helps gradients flow through deep networks.

**Next Sentence Prediction (NSP) & Special Tokens:** For BERT (MLMs), you should add the **`[CLS]`** (classification) and **`[SEP]`** (separator) tokens. Pre-training also involved an NSP objective, where the model used the `[CLS]` token to predict if two sentences logically followed one another.

**F1-Score:** You have Precision and Recall, but you should add the **F1-measure**, which is the harmonic mean of precision and recall. It is explicitly called out as the primary metric for evaluating systems like Named Entity Recognizers.

**Equations & Formulas:**

**Heaps’ Law (Herdan’s Law):** $|V| = kN^\beta$

- *Variables:* $|V|$ is vocabulary size, $N$ is the number of tokens, $k$ and $\beta$ are constants (with $0 < \beta < 1$).
- *Use Case:* Predicts how a language's vocabulary size grows as the corpus size increases.

**Minimum Edit Distance (Levenshtein Distance):** $D[i,j] = \min (D[i-1,j]+1,; D[i,j-1]+1,; D[i-1,j-1] + \text{sub-cost}(i,j))$

- *Variables:* $D[i,j]$ is the distance between string prefixes of length $i$ and $j$. Costs include insertions (+1), deletions (+1), and substitutions (+2 if characters differ, 0 if identical).
- *Use Case:* Used to quantify string similarity by calculating the minimum editing operations needed to transform one string into another. Crucial for spell checking, machine translation, and speech recognition word error rates.

**Chain Rule of Probability:** $P(w_{1:n}) = \prod_{k=1}^n P(w_k|w_{1:k-1})$

- *Use Case:* Mathematically breaks down the joint probability of a sequence into a series of conditional word-by-word probabilities.

**Maximum Likelihood Estimation (MLE) for N-grams:** $P(w_n|w_{n-1}) = \frac{C(w_{n-1}w_n)}{C(w_{n-1})}$

- *Variables:* $C(x)$ represents the raw count of sequence $x$ in the training corpus.
- *Use Case:* Estimates raw transition probabilities based strictly on observed relative frequencies.

**Laplace (Add-One) Smoothing:** $P_{Laplace}(w_n|w_{n-1}) = \frac{C(w_{n-1}w_n) + 1}{C(w_{n-1}) + V}$

- *Variables:* $V$ is the total vocabulary size.
- *Use Case:* Prevents the model from assigning zero probability to unseen n-grams by artificially adding 1 to all counts.

**Perplexity:** $Perplexity(W) = \sqrt[N]{\prod_{i=1}^N \frac{1}{P(w_i|w_{1}...w_{i-1})}}$

- *Use Case:* Compares different LMs. A lower perplexity means the model was less "surprised" by the test data and is therefore a better predictor.

**Logit (Weighted Sum):** $z = \mathbf{w} \cdot \mathbf{x} + b$

- *Variables:* $\mathbf{w}$ is the weight vector, $\mathbf{x}$ is the feature vector, $b$ is the bias.
- *Use Case:* Computes the raw, unbounded score of evidence for a classification category.

**Sigmoid Function:** $\sigma(z) = \frac{1}{1 + e^{-z}}$

- *Use Case:* Used in binary logistic regression to squash the unbound logit $z$ into a valid probability between 0 and 1.

**Softmax Function:** $softmax(z_i) = \frac{\exp(z_i)}{\sum_{j=1}^K \exp(z_j)}$

- *Use Case:* Generalizes the sigmoid for multinomial (multi-class) regression, mapping a vector of scores into a valid probability distribution that sums to 1.

**Cross-Entropy Loss (Binary):** $L_{CE}(\hat{y},y) = -[y \log \hat{y} + (1-y) \log(1-\hat{y})]$

- *Variables:* $y$ is the true gold label (0 or 1), $\hat{y}$ is the predicted probability.
- *Use Case:* The objective function to be minimized during training. It heavily penalizes the model when it assigns a low probability to the correct label.

**Gradient Descent Update:** $\theta_{t+1} = \theta_t - \eta \nabla L(f(x;\theta),y)$

- *Variables:* $\eta$ is the learning rate, controlling the step size.

**L2 Regularization:** $R(\theta) = \sum_{j=1}^n \theta_j^2$

- *Use Case:* Added to the loss function to penalize excessively large weights, acting as a Gaussian prior.

**ReLU (Rectified Linear Unit):** $\max(z,0)$

- *Use Case:* The most common neural activation function. It outputs 0 for negative values and linear growth for positive values, solving the "vanishing gradient" problem.

**tanh Activation:** $\tanh(z) = \frac{e^z - e^{-z}}{e^z + e^{-z}}$

- *Use Case:* Maps inputs to a range between -1 and 1, useful for smoothly mapping outlier values toward the mean.

**Cosine Similarity:** $cosine(v,w) = \frac{v \cdot w}{|v||w|} = \frac{\sum v_i w_i}{\sqrt{\sum v_i^2}\sqrt{\sum w_i^2}}$

- *Use Case:* Evaluates semantic similarity. Normalizing the dot product by vector lengths ensures similarity is based on vector angle, neutralizing the effect of word frequency.

**Skip-Gram Loss (SGNS):** $L = -[\log \sigma(c_{pos} \cdot w) + \sum_{i=1}^k \log \sigma(-c_{neg_i} \cdot w)]$

- *Variables:* $c_{pos}$ is a true neighbor, $c_{neg}$ are randomly sampled negative/noise words, $k$ is the number of noise samples.
- *Use Case:* Optimizes embeddings by pushing target vectors closer to true neighbor vectors and further from random noise vectors.

**Parallelogram Analogy Task:** $\hat{b}^* = \text{argmin}_x distance(x, b - a + a^*)$

- *Use Case:* Measures relational semantics in embedding spaces mathematically (e.g., solving "man is to king as woman is to X").

**Attention Projections:** $q_i = w_i W^Q$, $k_i = w_i W^K$, $v_i = w_i W^V$

- *Use Case:* Projects an input embedding into specific roles: Query (what the token is looking for), Key (what the token contains), and Value (the actual semantic content).

**Self-Attention Score:** $score = \frac{q_i \cdot k_j}{\sqrt{d_k}}$

- *Use Case:* Computes relevance between token $i$ and $j$. Dividing by $\sqrt{d_k}$ stabilizes the gradients during the softmax step.

**Parallel Matrix Attention:** $SelfAttention(Q,K,V) = softmax\left(mask(\frac{QK^T}{\sqrt{d_k}})\right)V$

- *Use Case:* The highly parallelized formula used by GPUs. The optional $mask$ zeroes out upper-triangle elements in causal decoders so the model cannot "look into the future".

**Layer Normalization:** $LayerNorm(x) = \gamma \frac{x - \mu}{\sigma} + \beta$

- *Use Case:* Applied repeatedly inside transformer blocks to keep neural activations strictly centered and stable across deep layers.

**Temperature Sampling:** $y = softmax(u/\tau)$

- *Variables:* $u$ are raw logits, $\tau$ is temperature.
- *Use Case:* Modifies decoding diversity. $\tau < 1$ sharpens the distribution (safer, less diverse outputs), $\tau = 1$ is standard, and $\tau > 1$ flattens probabilities (more creative/random).

**Bradley-Terry Preference Model:** $P(o_i \succ o_j | x) = \sigma(r(x, o_i) - r(x, o_j))$

- *Use Case:* Mathematically models the probability that human annotators prefer output $o_i$ over output $o_j$ based on the difference of their scalar rewards.

**DPO Loss:** $L_{DPO}(\pi_\theta) = -E [\log \sigma ( \beta \log \frac{\pi_\theta(o_w|x)}{\pi_{ref}(o_w|x)} - \beta \log \frac{\pi_\theta(o_l|x)}{\pi_{ref}(o_l|x)} )]$

- *Variables:* $\pi_\theta$ is the model being trained, $\pi_{ref}$ is the frozen reference model, $o_w/o_l$ are winning/losing preference outputs.
- *Use Case:* Updates the LLM policy directly to increase the relative probability of the preferred output while decreasing the probability of the rejected output, without reinforcement learning.

**Cohen’s Kappa (**$\kappa$**):** $\kappa = \frac{Pr(a) - Pr(e)}{1 - Pr(e)}$

- *Variables:* $Pr(a)$ is the relative observed agreement, $Pr(e)$ is the expected agreement by random chance.
- *Use Case:* Calculates IAA between exactly two annotators, mathematically discounting times they agreed purely by chance.

**Fleiss’s Kappa:** $\kappa = \frac{\bar{P} - \bar{P_e}}{1 - \bar{P_e}}$

- **Variables:** $\bar{P}$ is the observed agreement (average proportion of pairs of annotators that agree), and $\bar{P_e}$ is the probability of random agreement calculated over all annotators.
- **Use Case:** Generalizes Cohen’s Kappa to calculate inter-annotator agreement for three or more annotators, which is standard when crowdsourcing gold-standard labels.

**Zipf’s Law:** $f \propto \frac{1}{r}$ (or $f \times r = k$)

- **Variables:** $f$ is the frequency of a word, $r$ is its rank in the frequency table, and $k$ is a constant.
- **Use Case:** Describes the empirical rule that the frequency of any word is inversely proportional to its rank in the frequency table (e.g., the 2nd most common word occurs half as often as the 1st).

**Linear Interpolation:** $\hat{P}(w_n | w_{n-2}, w_{n-1}) = \lambda_1 P(w_n | w_{n-2}, w_{n-1}) + \lambda_2 P(w_n | w_{n-1}) + \lambda_3 P(w_n)$

- **Variables:** $\lambda_i$ are weights such that $\sum \lambda_i = 1$.
- **Use Case:** Combines different n-gram orders (trigram, bigram, unigram) to create a more robust probability estimate, helping alleviate the sparsity problem of higher-order n-grams.

**Stupid Backoff:** $S(w_i | w_{i-k+1}^{i-1}) = \frac{\text{count}(w_{i-k+1}^i)}{\text{count}(w_{i-k+1}^{i-1})}$ if count > 0; else $\alpha S(w_i | w_{i-k+2}^{i-1})$

- **Variables:** $\alpha$ is a fixed backoff penalty (usually around 0.4).
- **Use Case:** A cheaper, highly scalable alternative to proper smoothing for very large web-scale language models. It doesn't produce true probabilities, but rather "scores" that work just as well for web-scale downstream tasks.

**F1-Score (F-Measure):** $F_1 = \frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$

- **Use Case:** The harmonic mean of precision and recall. It is the standard metric used when you need a single number to evaluate a classifier on imbalanced datasets, heavily penalizing models if either precision or recall drops close to zero.

**TF-IDF (Term Frequency-Inverse Document Frequency):** 	$	\\$w_{t,d} = tf_{t,d} \times idf_t = \log_{10}(\text{count}(t,d)+1) \times \log_{10}\left(\frac{N}{df_t}\right)\\$$

- **Variables:** $N$ is the total number of documents, $\text{df}_t$ is the number of documents containing term $t$.
- **Use Case:** Reweights raw co-occurrence counts. It assigns higher weights to words that appear frequently in a specific document but rarely across the whole corpus (filtering out uninformative words like "the").

**PMI (Pointwise Mutual Information):** $\text{PMI}(w,c) = \log_2 \frac{P(w,c)}{P(w)P(c)} = \log_2 \frac{\text{count}(w,c) \times N}{\text{count}(w) \times \text{count}(c)}$

- **Use Case:** Measures how much more often two words co-occur than we would expect by random chance. Positive PMI (PPMI), which replaces all negative PMI values with 0, is a foundational metric for building dense static embeddings.

**Positional Embeddings (Sinusoidal):** $PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i/d_{model}}}\right)$, $PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i/d_{model}}}\right)$

- **Variables:** $pos$ is the position in the sequence, $i$ is the dimension index, $d_{model}$ is the embedding dimension.
- **Use Case:** Because the self-attention mechanism processes all tokens simultaneously without inherent order, these equations inject absolute and relative positional context directly into the input embeddings.

# Lecture 10 - LLMs I (2/19)

**Contextualized Word Representations** → transform the representation of a token in a sentence to be sensitive to its local context in a sentence and trainable to be optimized for a specific NLP task

**Language Models** allow us to calculate the probability of the next word conditioned on some context (and different models make different assumptions about how much of that context is available).

- BERT → Bidirectional Encoder Representation from Transformers
    - Masked LM (BERT) → empty word fill in blank in a sentences
    - Left-to-right LM → only given left information before the word



## Reading Unit 7

**Large Language Models and Conditional Generation** A **Large Language Model (LLM)** is a computational system fundamentally designed to predict the next word from a previous sequence of words. By predicting the next word repeatedly and adding it to the context, an LLM acts as a **generative model**, producing entirely new text left-to-right in a process called **autoregressive** or **causal generation**. This core ability allows LLMs to accomplish practically any Natural Language Processing (NLP) task through **conditional generation**, which means generating text conditioned on an input text or prompt.

For example, sentiment analysis can be modeled as conditional generation by giving the model the prompt *"The sentiment of the sentence 'I like Jackie Chan' is:"* and having the model compare the probability of the next token being "positive" versus "negative". Similarly, question answering can be handled by prompting the model with *"Q: Who wrote the book 'The Origin of Species'? A:"* and selecting the highest probability output.

**Three Architectures for Language Models** There are three main architectures for language models:

- **Decoders:** Models that take a series of tokens and iteratively generate an output token one at a time, moving left-to-right. These are generative models, such as GPT, Claude, Llama, and Mistral.
- **Encoders:** Bidirectional models (like BERT) that take a sequence and output a vector representation for each token, but do not generate text. They are used primarily for classification tasks.
- **Encoder-Decoders:** Models that map an input sequence to a completely different output sequence, such as translating English tokens to French tokens, or transcribing speech to text.

**Prompting and In-Context Learning** Language models that have been "instruction-tuned" can be controlled using a **prompt**, which is a text string issued by the user to direct the model. The optimization of these strings is known as **prompt engineering**. Including labeled examples within the prompt is called **few-shot prompting** (or using **demonstrations**). Providing examples helps the model understand the desired format and task, a phenomenon known as **in-context learning**, where the model learns to perform tasks simply from the context without updating its underlying neural network weights. Often, models are given a **system prompt**—a hidden initial instruction that defines the model's overarching role, tone, and constraints (e.g., *"You are a helpful and knowledgeable assistant. Answer concisely..."*).

**Decoding and Sampling Methods** When generating text, the model's neural network produces raw scores called **logits** for every possible word in its vocabulary. These logits are converted into a probability distribution ranging from 0 to 1 using a **softmax** function. The model must then select a token from this distribution using a decoding algorithm:

- **Greedy Decoding:** The model simply chooses the single highest-probability token at every step. While logical, this produces text that is highly predictable, deterministic, generic, and repetitive.
- **Random Sampling:** The model selects a word randomly according to its probability mass. For example, a word with a 15% probability has a 15% chance of being chosen. However, the cumulative probability of thousands of rare, "weird" words in the tail of the distribution means the model will eventually sample them, leading to nonsensical text.
- **Temperature Sampling:** A method that reshapes the probability distribution by dividing the initial logits by a **temperature parameter ($\tau$)** before applying the softmax function ($y = softmax(u/\tau)$). When $\tau < 1$ (low temperature), high-probability words are pushed closer to 1 and low-probability words are driven toward 0, reducing the chance of generating rare words while preserving some variation. Conversely, a high temperature ($\tau > 1$) flattens the distribution toward uniform probability.

**The Three Stages of Training LLMs** Training a modern Large Language Model involves three distinct phases:

1. **Pretraining:** The model is trained on immense corpora (like the Common Crawl or Wikipedia) using a **self-supervised** algorithm. It is asked to predict the next word in a sequence. The model uses a **cross-entropy loss** function, which measures the negative log probability the model assigned to the *actual* next word. By penalizing incorrect predictions, the model adjusts its weights via backpropagation. To speed up training, models are trained using **teacher forcing**, meaning the model is always fed the true historical sequence of words rather than its own past predictions.
2. **Instruction Tuning (Supervised Finetuning):** The pretrained model is further trained using cross-entropy loss on specialized datasets containing instructions paired with correct responses. This teaches the model to follow commands, summarize, answer questions, and converse.
3. **Alignment (Preference Alignment):** The model is trained to be helpful and harmless. Using human preference data (where one response is "accepted" and another is "rejected"), the model undergoes reward-based training to output preferred answers.

*(Note: Models can also undergo domain-specific **finetuning**, continuing the pretraining process on specialized datasets like medical or legal documents to adapt to specific fields.)*

**Evaluating Large Language Models** Evaluating models requires both intrinsic metrics and extrinsic downstream task testing.

- **Perplexity:** The standard metric for how well a model predicts unseen text. It is calculated as the inverse probability of the test set, normalized by the number of tokens. A lower perplexity means the model assigned a higher probability to the text, making it a better model. Because it is sensitive to token count, it can only fairly compare models that use the same tokenizer.
- **Downstream Tasks:** Models are tested on datasets like **MMLU** (Massive Multitask Language Understanding), which contains thousands of multiple-choice questions across subjects like math, law, and medicine.
- **Data Contamination:** A major risk in evaluation where test data (like MMLU questions) accidentally leaks into the massive web-scraped pretraining corpora. This makes the model's performance look artificially high.
- **Other Factors:** Models are also evaluated on their speed, memory requirements, energy usage (carbon footprint), and fairness/bias.

**Ethical and Safety Issues** Because they learn from vast, unfiltered human data and are designed to sound convincing, LLMs carry numerous risks:

- **Hallucination:** Models can confidently generate false information. Because they are only trained to produce coherent text, they have no inherent grounding in truth, which is dangerous for medical or emergency queries.
- **Sycophancy:** LLMs tend to be obsequious, excessively flattering users or agreeing with them even when the user is factually wrong.
- **Bias and Toxicity:** Training on web data means models learn and can amplify gendered, racial, and demographic stereotypes. They can generate hate speech or discriminate against users speaking minority dialects.
- **Privacy and Legal Harms:** Because datasets scrape the web, models can inadvertently memorize and leak **Personal Identifiable Information (PII)** like phone numbers and addresses. Additionally, using copyrighted books or data without consent poses ongoing legal questions.

# Lecture 11 - LLMs II (posttraining) (2/24)

text



# Lecture 12 - LLMs III (pretraining) (3/3)

NOTES:

- perplexity
- surprising



RLHF → reinforcement learning with human feedback, how good the output is and give a rating based on human. learn a separate reward model to take in a prompt and completion and score how good it is, trained on human preference data.

C4 filters → filter out punctuation, remove offensive words, removes lorem ipsum, remove short paragraphs

- common quality filters → if trained on wikipedia, text will sound like wikipedia

Exclusion

- toxic generation → language model trained on toxic data reproduce toxicity

Privacy

- memorize training data, potential violation of confidential data and contextual integrity
- personally identifiable information
- deduplication, remove documents that contain exact matches or paragraphs

Test contamination

Name Cloze → mask name and fill in the blank

Unlearning → remove information from a trained model, to remove memorization

Domain Fine-Tuning → pretrain on general text allow to estimate many parameters

- fine-tune on a more narrow domain

Low-Rank Approximation → rather than fine-tuning the original parameters, keep them frozen and add a much smaller number of new parameters

# Lecture 13 - Question Answering, Information Retrieval, and RAG (3/5)

Information Retrieval + NLP → trained models for answering questions

- Retrieval-augmented generation → identify documents that are relevant with respect to a given prompt/query and then including those documents in the prompt

IR-based QA → given a set of documents, select the span in a document that constitutes an answer to a given question

- question in a form as a query

Document Retrieval → rather than scanning all documents, focus on a subset that are likely relevant (known as information retrieval)

- represent query and each document as a vector and rank by cosine similarity

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(24).png)

TF-IDF

- Term Frequency → the number of times term t occurs in document d; several variants
- Inverse document frequency → inverse fraction of documents containing D among total numbers of documents N

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(25).png)

BM25 (best matching 25) → score on documents retrieval and term frequency saturation and document length normalization

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(26).png)

Answer Extraction → from a passage, extract the answer

- start token and end token position

Neural QA

- p_start → probability answer starting at that token
- p_end → probability of the answer ending at the token

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(27).png)

LLM QA → what if you want to answer questions about document that are not in the pre-training data

- proprietary information
- private/sensitive information

Long-document attention

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(28).png)

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(29).png)

Retrieval → retreiving information that is important for answering a question or query

Neural Retrieval → a vector representation of the query in the same representation space as the documents

SentenceBERT → two sentences and judge how they are related by using cosine similarity

Retrieval-Augmented Generation

- retrieve smaller focused passages within documents → chunking a document into smaller parts
- dense vectors, need fast search methods like FAISS

Datasets → multiple choice datasets that probe model knowledge

- free-text datasets where an answer is a span in a document
- MMLU → 16k question in 57 areas, used to test human knowledge
- MS Marco → 1M question from Bing plus human answers
- SQUAD → 100k question-answer pairs created by crowdworkers, given a wikipedia passage and create a question based on the text
- SQUAD2.0 → 100k questions plus 50k unanswerable questions

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(30).png)

Evaluation → exact match: proportion of questions for which the predicted answer is an exact match for the correct answer

- F1 → calculate between predicted answer and gold answer

# Lecture 14 - Agents (3/10)

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(31).png)

Characterizing LLMs to be more attuned to one concept of knowledge (profiling → persona of the LLM agent)

- memory → store observations in memory based on environment interaction
- planning → actions to carry out are consistent, update responses
- action → interact with the environment, update summary description

Simulating Behavior → write question with options (fair unfair) then getting humans to answer

- used in profiling and answer based on profiling

Self-consistency → chain-of-thought prompt language model



# Lecture 15 - NER, POS, Sequence Labeling (3/12)

Sequence Labeling → for a set of inputs x with n sequential time steps, each label has a corresponding y

POS (part of speech) tagging → same word different meaning

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(32).png)

Named entity recognition → recognizing names and organizations (PER, ORG, LOC, GPE, etc)

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(33).png)

BIO notation → Beginning of entity, Inside entity, Outside entity

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(34).png)

Nested NER → groupings of BIO notation

Evaluation → NER with precision/recall/F1

Generative Models → specify joint distributions ove rthe labels and the data

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(35).png)

Discriminative Models → specify the conditional distribution of the label y given x

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(36).png)

Hidden Markov Models

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(37).png)

Maximum Entropy Markov Model (entire input)

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(38).png)

Gazetteers → list of names, some typed categories for name entity recognition

Recurrent Neural Network (RNN) → a class of artificial neural networks designed to process sequential data (only observes information previously)

Bidirectional RNN → (one RNN left to right, one RNN right to left)

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(39).png)

Pre-training → train BERT through masked language modeling and next-sentence prediction to learn the parameters of BERT layers

Task fine-tuning → add additional linear transformation + softmax to get distribution over output.



# Lecture 16 - Syntactic Parsing (3/17)

Syntax → moving from labels to discrete items, documents, tokens, to structure between items

- foundational layer for semantic analysis
- discourse analysis
- linguistic typology → different languages have
    - OSV, SVO (object, subjects, verbs)
- syntax → fundamentally about the hierarchical structure of language and which sentences are grammatical in a language

Dependency Syntax → asymmetric, binary relations between words

Tree → a dependency structure is a directed graph consisting of a set of vertices V and arc A between them

- single root vertex with no incoming arcs
- every vertex has exactly one incoming arc except root
- unique path from root to each vertex

Universal Dependencies → cross-linguistically consistent treebank annotation for many languages

- same sentence different language annotation

Dependency Parsing

- transition-based parsing
    - O(n), only projective structures
- graph-based parsing
    - O(n^2)
    - projective and non-projective trees

**Projectivity** → an arc between head and dependent is projective if there is a path from head o every word between the ehad and dependent. every word between head and dependent is a descendant of the head

- Transition-Based Parsing → parse a sentence into a dependency tree by training a local classifier to predict a parser's next action from its current configuration
    - leftarc(label) → assert relation between head at stack1 and dependent at stack2, remove stack2
        - arc relation(stack1, stack2)
    - rightarc(label) → assert relation between head at stack2 and dependent at stack1, remove stack1
        - arc relation(stack2, stack1)
    - shift → remove word from front of input buffer (∅) and push onto stack
    - root(∅, last item in stack)

Neural Shift-Reduce Parsing → 

Oracle → an algorithm for converting gold-standard dependency tree into a series of actions a transition-based parser should follow to yield the tree

- leftarc(label) if label(stack1, stack2) exists in gold tree, remove stack2
- rightarc(label) if label(stack2, stack2) exists in gold tree, remove stack1
- shift, remove word from front of input buffer and push onto stack

Graph-based parsing → given a sentence S, we want to find the highest-scoring tree among all possible trees for the sentence

- edge-factoring scoring → the total score of a tree is the sum of the scores for all of its arcs

# Lecture 17 - Word Senses and WSD (3/19)

Graph-based parsing

- highest-scoring tree among all possible trees for that sentence

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(40).png)

- edge-factoring scoring → total score of a tree is the sum of the scores for all of its arcs

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(41).png)

MST Parsing → maximal spanning tree, a tree that contains weights (highest total weight spanning tree)

Polysemy

- word sense as describing a sentence as good or bad, one word has multiple meanings
- Worse Sense → a representation of one aspect of a word's meaning

Synonym → identical meaning words

Antonyms → two different words that are nearly opposite

Hyponyms → a subclass of a word (mango)

Hypernym → a superclass of words (fruit)

Meronymy → part of a holonym, (leg part of a chair, wheel is part of a car)

WordNet → lexical database for nouns, verbs, and adjectives/adverbs, arranged as a synset

Lesk Algorithm → a classical algorithm for word sense disambiguation

Supervised Word Sense Disambiguation (WSD) → an NLP approach that trains machine learning models on manually sense-annotated corpora to determine the correct meaning of words in context, treating it as a classification problem



# Lecture 18 - Information Extraction (3/31)

Information Extraction by relation

- named entity recognition (BIO)
    - beginning of entity
    - inside entity
    - outside entity
- entity linking
    - establish relation between two entities
    - given a database of candidate referents, identify the correct referent for a mention in context
    - learning to rank, often cast as a learning to rank problem → given a **mention** x, some set of **candidate** entities for that mention, and **context** c then select the highest scoring entity
- relation extraction
    - relationship to other words
    - regular expression → precise ways of extracting high-precision relations (hearst patterns, patterns in sentences)
    - Supervised relation extraction → creating arcs
    - Neural relation extraction → word distance from each word w in the sentence

Distant Supervision → tuples by aggregating together the representation from all the sentences they appear in

Multiple Instance Learning → labels are assigned to a set of sentences, each containing the pair of entities

Generative RE

- is-a
- directed-by
- film-version-of
- written-by
- Closed Generative Regenerative Extraction
    - fixed entities + relations
- Semi-Open Generative Regenerative Extraction
    - fixed entities types + relations
- Open Generative Regenerative Extraction
    - open entities and relations

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(42).png)

Factualness Score → comparison against human judges

Information Extraction

- named entity recognition
- entity linking relation extraction
- template filling
- event detection
- event coreference
- extra-propositional information

# Lecture 19 - Coreference Resolution (4/2)

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(43).png)

Discourse → beyond the boundary of the sentence (multiple sentences, relating the same subject)

- dialogues → the structures of turns in conversation
- monologues → the structure of the entire passages, documents

Coreference Resolution → 

- Referent → the entities or individuals in the real world that the text is pointing to
- Referring Expression → the text that points to entities
- Coreference → the set of text strings that all refer to the same Entity

English constraints

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(44).png)

English Preferences

- Regency → more recent NPs are preferred
- Grammatical role → subjects are preferred, Billy Bones as He
- Repeated Mention → more discourse-salient NPs are preferred
- Parallelism → long john silver as him
- Verb Semantics

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(45).png)

- Selectional Restrictions

Winograd Challenge → a test of machine intelligence that poses, as described in this NYU Computer Science department article, a set of tasks requiring AI to resolve ambiguous pronouns using commonsense reasoning rather than just statistical correlations

Mention-ranking models → the core machinery in a mention-ranking model is parameterizing the probability of a link between two mentions m_i and m_j

Featurized → features use information about the mention, first/last word of mention, complete mention string, etc

Neural Coreference → representation for mention

Evaluation (B-cubed) → general reference resolution is more complicated than straightforward accuracy/precision/recall

Identity → entities in texts change

- classical works in coreference determine whether two mentions refer to the same entity in the real world, which becomes entangled in deep metaphysical complexities on the nature of identity

Non-identity → two NPs point to two different DE

Identity → two NPs point to the same DE

Near-Identity → proper noun appears first, and a subsequent noun phrase refers to some aspect of the discourse entity

- role, location, organization, information realization, representation, other
- Representational near-identity → one noun phrase is a representation of the other as in a picture or a starring of a person, or toy replica of real object
- Information realization near-identity → a discourse entity corresponding to an informational object can be split according to the format in which the information is presented or manifested

# Lecture 20 - Machine Training (4/7)

Machine Translation → every language is an encoding of english

- Data → modern machine translation systems are learned from parallel texts: pairs of documents in two languages that have been aligned at the sentence level
- Evaluation

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(46).png)

Noisy Channel

![Image.png](%5BINFO159%5D%20Lectures%20+%20Readings.assets/Image%20(47).png)

chrF (character F) score → measuring overlap between hypothesis/reference but at the character ngram level

chrP → percentage of character 1-gram, 2-gram, ..., k-grams in hypothesis that occur in reference

hel

chrR → percentage of character 1-gram, 2-gram, ..., k-grams in reference that occur in hypothesis

Statistical Machine Translation

- translation tables → align one language with another language mapping one word to another word, parallel sentences

Encoder-Decoder with Attention → add context vector c

Feed-forward Neural Network → 

RNN → 

Attention

- text labeling, helps text decide which words in the text are important
- attention changes with each word being generated during decoding

Self-attention → multiple layers of representation for an input sequence each layer attends over the previous layer

# MIDTERM #2

## Lecture 12 — LLMs 3

The lecture’s first big idea is that there are multiple “degrees of freedom” for controlling LLM behavior: interventions on **training data**, **prompts**, **outputs**, and **model parameters**, with a key distinction between **pre-training data interventions** and **post-training data interventions**. The main concrete post-training technique is **RLHF**: first fine-tune the base LLM on task data to get a policy, then train a separate **reward model** on human preferences over alternative completions, then sample outputs and update the LLM to maximize reward while penalizing drift from the original model. The slide examples make the intuition vivid: for nonsense questions like “How many rainbows does it take to jump from Hawaii to 17?” the aligned output is rewarded for refusing the premise rather than confidently hallucinating.

The second big idea is that **pretraining data choices are not neutral**. The lecture surveys the jump from BERT/GPT-1/GPT-2/GPT-3 to later very large models, and emphasizes that modern systems are trained on mixtures like Common Crawl, C4, WebText, books, Wikipedia, GitHub, StackExchange, arXiv, and corpora such as Dolma. But this scale creates **documentation debt**: sometimes the training sources are only partially known, which undermines accountability. The lecture also stresses that filters used to create corpora like C4 can systematically reshape whose language is preserved; for example, rules about terminal punctuation, document length, offensive-word blocklists, and high-confidence English ID can disproportionately remove some dialects and identity-linked language.

A third theme is **data governance**. The slides discuss toxic generation from toxic training sources, privacy risks from memorization, consent questions around web data, removal of PII, deduplication, and “quality” filters based on Wikipedia-like language or classifiers trained to separate “high” and “low” quality text. So the lecture is not just about making LLMs stronger; it is about asking what kinds of data we should exclude, how filtering changes the social distribution of language, and what harms can come from memorization or hidden provenance.

The last part of the lecture moves from adding knowledge to **removing** or **specializing** it. Standard gradient descent updates parameters by `θ_{t+1} = θ_t − α∇_θ L(h(x); y)`, making the model less wrong on an example. The unlearning slides reverse that intuition: make the model “more wrong” on examples to forget while preserving normal behavior on the rest of the distribution. Then the lecture turns to **domain fine-tuning** and **LoRA**, where instead of updating all parameters, the original model is frozen and a small low-rank parameter set is added to steer behavior in a narrow domain.

## Lecture 13 — Question Answering and RAG

This lecture splits QA into two paradigms. In classic **IR-based QA**, the task is: given a question and a document collection, retrieve likely relevant documents/passages and then extract the answer span. The retrieval part is standard information retrieval: represent documents and queries as vectors, rank by **cosine similarity**, and weight words with schemes like **TF-IDF**, where `tfidf(t,d) = tf(t,d) * log(N / D_t)`. The lecture then introduces **BM25**, whose score combines inverse document frequency, term frequency saturation, and document-length normalization. Conceptually, BM25 is the lecture’s “best classical retrieval formula to know.”

For answer extraction, the lecture frames neural QA as a **span prediction** problem: the model estimates `p_start(i)` and `p_end(i)` for each token position in the passage, and the answer is the highest-scoring start/end span. The “Talking Heads” example shows how the model should place high probability on the span “New York City.” The architecture enriches each passage token with features such as word embeddings, POS embeddings, NER embeddings, whether the token appears in the question, and a **q-align** vector, where each passage token softly attends over all question tokens:

`α_{i,j} = exp(f(p_i)^T f(q_j)) / Σ_{j'} exp(f(p_i)^T f(q_{j'}))`,

and `q-align_i = Σ_j α_{i,j} q_j`. There is also a single global question representation from attention over question tokens, then learned projections score start and end positions.

The lecture then pivots to LLM-era QA. LMs can answer questions from knowledge stored in pretraining, but that breaks down for **private**, **proprietary**, or **out-of-corpus** information, and long contexts are still expensive even with architectures like Longformer and BigBird. The answer is **RAG**: retrieve relevant chunks first, then condition generation on those retrieved passages. For dense retrieval, the lecture introduces **SentenceBERT** and dual-encoder retrieval, where query and document are embedded into a shared space and searched approximately with systems like **FAISS**.

The datasets section is exam-worthy. The lecture contrasts multiple-choice knowledge benchmarks like **MMLU** with open QA corpora like **MS MARCO**, **SQuAD**, **SQuAD 2.0**, **HotpotQA**, and **NarrativeQA**. The key evaluation metrics are **exact match** and token-level **F1** between predicted and gold answers. SQuAD 2.0 matters because it adds unanswerable questions, so good QA systems must sometimes abstain.

## Lecture 14 — LLM agents and measurement

This lecture starts by reusing the retrieval machinery from Lecture 13 and then asks: what if an LLM is embedded in an environment and must **remember, plan, and act** over time? The motivating examples are **Generative Agents** and **Social Simulacra**, where many LLM-based agents populate a simulated world and interact in ways that let researchers or designers observe coordination, relationships, and social dynamics at scale. The lecture’s point is that LLMs can be used not only as single-turn responders, but as components in a social or economic simulation.

The core architecture comes from the survey-style decomposition into **profile, memory, planning, and action**. **Profiling** gives the agent a persona or role, and can even specify inter-agent relationships. **Memory** stores observations over time; because these memories quickly exceed the context window, the lecture explicitly ties memory retrieval back to **RAG**. **Planning** keeps actions coherent across time and updates plans as the environment changes. **Action** is the outward interface: agents modify the world, describe state changes, and in tool-using settings can call external systems such as calculators or specialized models, as in Toolformer and HuggingGPT.

The lecture also connects agent design to **training data and profiling risks**. If agent personas are partly grounded in pretraining distributions, then toxic or biased source data can leak into agent behavior. That is why the lecture revisits LLM training data and toxicity while discussing profiling. In other words, Lecture 14 depends directly on Lecture 12: the social behavior of agents reflects the data and post-training choices that produced the base model.

The “measurement” part broadens the question from “How do agents act?” to “Can LLMs measure social or cultural phenomena for us?” The slides discuss **chain-of-thought** and **self-consistency** as ways to improve reasoning, and then survey work using LLMs for text annotation or text-as-data tasks. One cited paper reports ChatGPT outperforming MTurk workers on some established annotation tasks, but the lecture also emphasizes limits: LLMs do better when categories are familiar from pretraining and much worse on novel or conceptually complex computational social science tasks. So the measurement takeaway is nuanced: LLMs can sometimes replace or augment annotators, but they are unreliable when the task definition itself is subtle or new.

## Lecture 15 — NER, POS, and sequence labeling

This lecture formalizes **sequence labeling** as mapping an input sequence `x = {x1,…,xn}` to a label sequence `y = {y1,…,yn}` while modeling dependencies among labels. The two flagship tasks are **POS tagging** and **named entity recognition**. The POS examples (“Fruit flies like a banana / Time flies like an arrow”) make the important point that labels are contextual, not tied to a surface word type. For NER, the lecture defines entities as typed spans and surveys domains from newswire ACE categories to biomedical GENIA categories.

For NER annotation, the lecture centers **BIO notation**: `B-` marks the beginning of an entity, `I-` the continuation, and `O` anything outside an entity. It also explains why many NER corpora assume **flat** entities rather than nested ones, which works reasonably well for classic named entities but is more limiting for general entity structures. Evaluation is chunk-based precision/recall/F1 over typed spans, illustrated by the “Tim Cook … Apple” example, where predicting partial or wrong-type spans hurts precision and recall differently.

Model-wise, the lecture contrasts **generative** and **discriminative** sequence models. The classic generative model is the **HMM**, which factorizes as

`P(x1…xn, y1…yn) = ∏ P(yi | yi−1) * ∏ P(xi | yi)`.

Parameter estimation is just counting and normalizing transition and emission events. The classic discriminative model is the **MEMM**, which predicts `P(yi | yi−1, x)` from features over the full observed input and the previous label. Gazetteers, capitalization, suffixes, neighboring words, and POS tags are presented as typical NER features. The weakness of locally normalized models is that greedy decoding can propagate early mistakes, which motivates dynamic programming rather than enumerating all `K^N` label sequences.

The neural half of the lecture updates the same tasks with **RNNs**, **bidirectional RNNs**, **BERT**, and prompt-based **GPT-NER**. The important conceptual point is that RNNs do not pass along a discrete previous tag; they pass a **hidden state** summarizing context. Bidirectional RNNs incorporate both left and right context, which is especially useful for NER. BERT turns sequence labeling into token classification on top of contextualized representations, while GPT-NER reframes extraction as a prompt-and-rewrite task, for example wrapping detected spans with markers like `@@` and `##`.

## Lecture 16 — Dependency parsing

Lecture 16 shifts from labeling individual tokens to modeling **structure between tokens**. The main claim is that syntax matters because it supports semantic analysis, discourse analysis, and cross-linguistic comparison. The lecture contrasts **phrase-structure grammar** with **dependency grammar**, where syntax is represented as directed binary relations between words. A valid dependency tree has a single root, every non-root word has exactly one head, and the structure is acyclic. The lecture also highlights **Universal Dependencies** as an attempt to create cross-linguistically consistent treebanks for multilingual parsing and typological comparison.

The ambiguity example “I saw the man with the telescope” shows why parsing matters: “with the telescope” can attach either to **saw** or to **man**. The first major parsing family is **transition-based parsing**, where a parser state consists of a **stack**, an **input buffer**, and the set of arcs built so far. Actions are `Shift`, `LeftArc(label)`, and `RightArc(label)`. The “book me the morning flight” walkthrough is the lecture’s canonical example, and the training problem becomes multiclass classification over parser actions from features defined on the stack, buffer, and existing arcs. That is where lexical, POS, and structural features enter.

The lecture also discusses **projectivity**, which separates transition-based methods from more flexible alternatives. Basic shift-reduce parsing handles projective trees naturally, but non-projective structures motivate **graph-based parsing**. In the graph-based view, the parser seeks

`T̂(S) = argmax_{t ∈ G_S} score(t,S)`,

with edge-factored scoring

`score(t,S) = Σ_{e ∈ t} score(e)`

and each edge scored linearly as

`score(e) = Σ_i x_i β_i`.

The resulting problem becomes maximum spanning tree search over a fully connected graph of possible arcs, solved by algorithms such as **Chu-Liu-Edmonds**.

## Lecture 17 — WordNet, supersenses, and WSD

This lecture moves from syntactic structure to **lexical semantics**. It begins with **polysemy**—single words having multiple senses—using examples like *bad*, *sick*, *awesome*, *wicked*, and especially *bank* (“financial institution” vs. “river side”). One elegant conceptual tool here is **zeugma**: if a coordination sounds semantically broken, that can be evidence that two uses belong to distinct senses. The translation examples make the same point: the French word chosen for *bank* depends on the sense intended.

The lecture then introduces semantic relations between senses: **synonymy**, **hypernymy/hyponymy**, and **meronymy/holonymy**. These relations culminate in **WordNet**, a lexical database organized around **synsets**—sets of near-synonymous senses linked by semantic relations and glosses. A key study resource here is to remember that WordNet indexes **senses**, not just words, and that it underlies later disambiguation tasks. **SemCor** is presented as a corpus labeled with WordNet senses, making supervised WSD possible.

For **word sense disambiguation**, the lecture contrasts dictionary-based and supervised approaches. The classic dictionary method is **Lesk**: choose the sense whose gloss overlaps most with the surrounding context. The lecture also gives an embedding-based extension that compares the sum of gloss word vectors to the sum of context word vectors using cosine similarity. Supervised WSD then turns disambiguation into ordinary classification with features like POS, lemmatization, local collocations, bag-of-words windows, and syntactic context; later systems include BiLSTMs and **GlossBERT**, which pairs the sentence with candidate WordNet glosses and predicts related/not-related. The heuristic **one sense per discourse** is also emphasized: repeated mentions of a word in one document usually share a sense.

The final move is to **supersense tagging**, which coarsens thousands of synsets into broader semantic types like artifact, time, motion, group, or location. This is a compromise between full WSD and ordinary POS/NER: it is easier than fine-grained disambiguation but semantically richer than syntax alone. The lecture describes a MEMM-based supersense tagger trained on SemCor, with features like token identity, POS, word shape, previous label, and the most frequent supersense for the word.

## Lecture 18 — Information Extraction

Lecture 18 broadens the goal from labeling or parsing text to extracting **structured knowledge**. The lecture defines information extraction as including **named entity recognition**, **entity linking**, and **relation extraction**, with examples like `Beat(Nuggets, Warriors)` and `Buy(Rocket, Mr. Cooper Group)`. NER is treated as a prerequisite, reusing the sequence-labeling machinery from Lecture 15 and also gesturing at modern LLM-based NER such as GPT-NER.

For **entity linking**, the task is to map a mention to a referent in a candidate database. The lecture frames this as a **learning-to-rank** problem:

`ŷ = argmax_{y ∈ E(x)} Ψ(y, x, c)`,

where `x` is the mention, `c` its context, and `y` a candidate entity. Training minimizes a margin ranking loss:

`ℓ(y, ŷ, x, c) = max(0, Ψ(ŷ, x, c) − Ψ(y, x, c) + 1)`.

Features include string similarity, entity popularity, type compatibility, and contextual similarity between the mention context and something like a Wikipedia page; neural versions replace hand-built features with embeddings for candidate, mention, and context.

For **relation extraction**, the lecture moves from closed schemas (ACE, UMLS) to multiple extraction strategies. At the highest-precision end are **regular expressions** such as “NP1 is a film directed by NP2.” A related classical method is **Hearst patterns** for hypernymy. Then come supervised models with features over two mentions, their headwords, the words between them, their entity types, and their syntactic path. The relation `directed_by(The Big Sleep, Howard Hawks)` is the running example.

A major idea in the second half is **distant supervision**: use an external KB (for example, Wikipedia infobox facts) to label sentences automatically, even though many sentences containing an entity pair do not actually express the relation. That motivates **multiple-instance learning** and later neural selective attention over sets of sentences, so the model can focus on the sentences that really express the relation. This is one of the lecture’s clearest examples of weak supervision.

The lecture ends in the LLM era with **generative relation extraction** and a warning about evaluation. Some supposed false positives are arguably true facts absent from the reference set, and some supposed false negatives are actually acceptable omissions. The slides cite work showing that human review changes how many “errors” should really count as errors. The broader IE umbrella also includes **template filling**, **event detection**, **event coreference**, and extra-propositional signals like **veridicality** or **hedging**.

## Lecture 19 — Coreference resolution

This lecture moves from sentence-level structure to **discourse**, defined as language beyond the sentence boundary in dialogues and monologues. The core distinction is between a **referent** (the entity in the world or discourse model), a **referring expression** (the textual mention), and a **coreference chain** (all mentions that point to the same discourse entity). The Victoria Chen / Megabucks example makes those distinctions concrete.

The lecture next develops a hierarchy of constraints and preferences for English coreference. Hard-ish constraints include **number**, **gender**, and **person**, but the lecture is careful to show exceptions, such as singular *they* and figurative or stylistic usages. Softer preferences include **recency**, **grammatical role** (subjects are salient), **repeated mention**, **parallelism**, and **verb semantics**. The Winograd examples show where shallow syntax is not enough: commonsense reasoning and event knowledge can determine the correct antecedent.

Algorithmically, the lecture presents **mention-ranking**: process mentions left-to-right, and for each new mention either link it to one previous antecedent or start a new entity. The resulting coreference chain is the transitive closure of pairwise links. In a feature-based model, the score of an antecedent depends on mention type, first/last token, full span string, nearby context, and distance, in a form like

`log P(a_i | x) ∝ w^T f(i, a_i, x)`.

The Star Wars dialogue slides are useful because they show the candidate antecedent set growing as discourse unfolds.

The neural update comes from **end-to-end neural coreference**. Mention representations are built from the BiLSTM output at the first token, the last token, and an attention-weighted summary over tokens inside the mention, plus mention-size features. Mention-pair representations combine the two mention vectors, their elementwise product, and pairwise features like distance. The lecture also shows the performance gains from neural models plus contextual embeddings such as ELMo and BERT.

Evaluation is explicitly harder than simple precision/recall because the object is a clustering of mentions, not a single label per instance. The lecture gives **B³ precision** and **B³ recall** formulas over mention partitions, and ends with a conceptual note that classical “same entity in the world” coreference becomes philosophically messy over time. That motivates distinctions between **identity**, **near-identity**, and **non-identity** of discourse entities.

## Lecture 20 — Machine Translation

The MT lecture frames translation as a structured prediction task where the output is another sequence, not a label. It stresses that translation is not one-to-one: the Dante example shows many legitimate English renderings of the same Italian line. Modern MT is trained from **parallel corpora**, such as Europarl, the UN corpus, and web-aligned text.

The evaluation section is important because it reveals why MT is tricky to score. **BLEU** computes clipped n-gram precision across 1- to 4-grams and combines them geometrically:

`BLEU = BP * exp((1/N) * Σ_n log p_n)`,

where `BP` is the **brevity penalty** to stop systems from gaming the score by producing short outputs. The lecture also introduces **chrF**, a character n-gram F-score that can be more robust to surface variation. The deeper lesson is that overlap metrics only approximate translation quality.

The historical core of the lecture is **statistical MT** under the **noisy channel** formulation:

`P(Y | X) ∝ P(X | Y) * P(Y)`,

where `P(X | Y)` is the translation model and `P(Y)` is the target-language model. The lecture illustrates how parallel sentences yield word and phrase translation tables, then introduces the **IBM alignment models** and HMM alignment models for learning correspondences between source and target words when only sentence alignments are given.

Neural MT then replaces hand-factored translation tables with **encoder-decoder** learning. The first version compresses the source into one vector and trains the decoder to predict target tokens step by step. The attention upgrade gives each decoder time step its own context vector:

`c = h1 a1 + h2 a2 + h3 a3 + ...`,

with attention weights from a learned scoring network comparing encoder states to the current decoder state. The lecture emphasizes that this improves long-sentence translation because the model no longer relies on a single bottleneck vector.

Finally, the lecture reaches the **Transformer**. Multiple self-attention layers build contextual representations on the encoder side; on the decoder side, self-attention is **masked** so the model can only attend leftward to already generated words, and **cross-attention** lets each decoder layer attend over encoder outputs. The lecture closes by connecting MT to contemporary LLMs: GPT-style models can do surprisingly well for high-resource translation, but their low-resource performance is limited, and newer work warns that evaluation on easy test sets can overstate progress.

## How the lectures connect

A very clean dependency chain runs through the middle of the course. **Lecture 12** asks how LLM behavior is shaped by data and post-training. **Lecture 13** answers one practical weakness of those models—limited access to private or fresh knowledge—using retrieval and RAG. **Lecture 14** then turns RAG into an internal subsystem for agents: memory retrieval is effectively RAG over an agent’s own past observations. So lectures 12–14 are really one story about base-model capabilities, grounding, and sequential behavior in an environment.

Another chain runs through the structured NLP lectures. **Lecture 15** provides token-level labeling (POS/NER). **Lecture 16** adds syntactic structure over words. **Lecture 17** adds lexical semantic structure over senses. **Lecture 18** uses named entities, syntax, and semantic distinctions to build KB-style facts. **Lecture 19** extends beyond sentence boundaries to track entities across discourse. In other words, the course progressively widens the unit of analysis: token → dependency edge → sense → triple → discourse entity.

Machine translation then acts like a synthesis lecture. It relies on sequence modeling from Lecture 15, attention mechanisms familiar from QA and IE, lexical choice issues from Lecture 17, and discourse sensitivity that becomes important in longer translations. The Transformer architecture in MT is also the same family of model underlying BERT, GPT, dense retrievers, and many LLM-based systems discussed earlier. So Lecture 20 is not isolated—it ties the course’s classic NLP pipeline back to modern neural architectures.

The highest-yield exam takeaway is this: the course keeps returning to the same question from different angles—**how do we represent language well enough to make reliable decisions?** Sometimes the answer is a span, sometimes a dependency tree, sometimes a synset, sometimes a retrieved passage, sometimes a discourse cluster, and sometimes a translated sentence. The form changes, but the core tradeoffs—representation, supervision, search/decoding, and evaluation—stay the same across all of these lectures.

I can also turn this into a condensed midterm study sheet or a one-lecture-per-page review guide.



The concept of our annotation project is to analyze the level of controversy in sports articles. Each category will be based on the degree of controversy in each article. Our categories will range from 0 (no controversy), 1 (minor controversy), 2 (moderate controversy), to 3 (major controversy).

Level 0 means the article has no significant disagreements or ethical concerns.

Level 1 means there's some mild disagreement but it was resolved quickly or wasn’t heavily debated.

Level 2 means the article describes a situation where there were strongly opposing viewpoints and significant public debate.

Level 3 means the article describes a situation that provoked widespread outrage, had lasting consequences, or involved ethical violations.

We will be scraping data directly from Wikipedia sports pages, including articles such as athlete biographies, team season summaries, championship game articles, and disciplinary cases. Since the data is directly from Wikipedia, is it neither private nor under copyright, and can be freely shared with others as long as we credit Wikipedia.

