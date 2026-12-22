---
sidebar_position: 2
---

# Embeddings

Large Language Models (LLMs) operate on numerical representations rather than directly processing human-readable text. Neural networks perform mathematical operations on numbers, so language must be represented in a numerical form before it can be processed by the model.

Embeddings provide this numerical representation by mapping discrete identifiers to dense, continuous vectors. These vectors are learned during model training and become the representations that the neural network processes.

However, representing the identity of a token is only part of the problem. Language also contains relationships between words, contextual meaning, and positional information. A model must understand not only which tokens are present but also how they relate to one another and where they occur in a sequence.

This note explores how embeddings work, how they are learned, and how modern Transformers incorporate positional information through learned positional embeddings, sinusoidal positional encoding, and Rotary Position Embeddings (RoPE).

The discussion begins with the embedding mechanisms used in NLP and progresses towards the positional representations used in modern LLM architectures.

## Representing Words Numerically

### Why Do We Need Numerical Representations?

Consider a vocabulary containing the following words:

```text
[cat, dog, apple, car, computer]
```

A computer can distinguish these words as separate identifiers, but their textual representation does not directly provide a useful numerical representation for mathematical operations.

A neural network needs numerical inputs because its operations involve matrix multiplication, addition, activation functions, and other mathematical transformations.

One straightforward approach is to assign an integer to every word.

| Word | Assigned ID |
| --- | ---: |
| cat | 0 |
| dog | 1 |
| apple | 2 |
| car | 3 |
| computer | 4 |

This approach gives every word a unique identifier, but the assigned integers do not represent the meaning of the words.

For example, assigning `cat = 0` and `dog = 1` does not mean that a dog is numerically closer to a cat than an apple. The numerical difference between identifiers is arbitrary and has no semantic significance.

Treating these identifiers as continuous numerical inputs would introduce an artificial relationship between words that does not exist in the language.

We therefore need a representation that preserves token identity while allowing a neural network to learn meaningful relationships between tokens.

### One-Hot Encoding

One-hot encoding represents each token using a vector whose length equals the vocabulary size. Exactly one element is set to 1, while every other element is set to 0.

For a vocabulary of five words:

| Word | One-hot representation |
| --- | --- |
| cat | `[1, 0, 0, 0, 0]` |
| dog | `[0, 1, 0, 0, 0]` |
| apple | `[0, 0, 1, 0, 0]` |
| car | `[0, 0, 0, 1, 0]` |
| computer | `[0, 0, 0, 0, 1]` |

Each word has a unique vector, so the representation successfully distinguishes between vocabulary items.

Mathematically, if the vocabulary contains $V$ tokens, the one-hot representation of token $i$ is a vector:

$$
x_i \in \mathbb{R}^{V}
$$

The vector contains a 1 at index $i$ and 0 at every other index.

### Limitations of One-Hot Encoding

Although one-hot encoding provides a unique numerical representation, it has several important limitations.

#### High dimensionality

The vector dimension is equal to the vocabulary size. A vocabulary containing 100,000 tokens requires a 100,000-dimensional vector for every token.

#### Sparsity

Every one-hot vector contains exactly one non-zero value. The remaining elements are zero, making these representations extremely sparse.

#### No semantic similarity

Consider the one-hot representations of `cat` and `dog`:

$$
cat = [1,0,0,0,0]
$$

$$
dog = [0,1,0,0,0]
$$

Their cosine similarity is zero because their non-zero elements occur at different positions.

This means one-hot encoding cannot naturally express that cats and dogs are more semantically related than cats and cars.

#### No meaningful relationships between tokens

Every pair of distinct one-hot vectors has the same Euclidean distance:

$$
d(x_i,x_j)=\sqrt{2}, \quad i\neq j
$$

The representation treats every pair of different tokens identically, regardless of their meanings.

These limitations motivate the use of dense vector representations called embeddings.

## Understanding Embeddings

### What Are Embeddings?

An embedding is a dense, low-dimensional numerical representation of a discrete object, such as a word or token.

Instead of representing a token using a vector whose dimension equals the entire vocabulary size, an embedding represents it using a much smaller vector containing learned numerical values.

For example:

$$
E(cat)=[0.21,-0.42,0.87,0.15]
$$

$$
E(dog)=[0.19,-0.38,0.81,0.22]
$$

$$
E(car)=[-0.65,0.72,-0.11,0.54]
$$

These vectors are illustrative rather than actual pretrained embeddings.

Unlike one-hot vectors, these representations are dense because most or all dimensions contain non-zero values. Their numerical values are learned by a neural network during training.

An embedding transforms a discrete identifier into a continuous vector that can be processed by mathematical operations.

### Embedding Dimensions

The number of elements in an embedding vector is called its embedding dimension.

For example:

$$
E(cat)=[0.21,-0.42,0.87,0.15]
$$

The embedding dimension in this example is 4.

A real LLM may use an embedding dimension of several thousand. For example, a model with a hidden dimension of 4096 may represent every input token using a 4096-dimensional vector.

The embedding dimension determines how many numerical values are available to represent each token. A larger dimension provides more representational capacity but also increases the number of model parameters and the computational cost of processing them.

The embedding dimension is a model architecture parameter, not the number of tokens in the vocabulary.

### Semantic Meaning in Vector Space

Embeddings allow a model to learn relationships between tokens through their numerical representations.

For example, tokens that occur in similar linguistic contexts can develop similar embedding representations. This allows relationships between concepts to emerge from training data rather than being manually specified.

Consider the following illustrative vectors:

$$
E(cat)=[0.8,0.7,0.1]
$$

$$
E(dog)=[0.75,0.72,0.12]
$$

$$
E(car)=[-0.4,0.1,0.9]
$$

The vectors for `cat` and `dog` are similar, whereas the vector for `car` points in a different direction.

This can be measured using cosine similarity.

$$
\operatorname{cosine}(A,B)=
\frac{A\cdot B}{\|A\|\|B\|}
$$

Here:

- $A$ and $B$ are embedding vectors.
- $A\cdot B$ is their dot product.
- $\|A\|$ and $\|B\|$ are their Euclidean magnitudes.

Cosine similarity measures the angle between two vectors. A value closer to 1 indicates that the vectors point in similar directions, while a value closer to 0 indicates that they are approximately orthogonal.

A negative value indicates that the vectors point in broadly opposite directions.

It is important to understand that embeddings do not necessarily assign one human-interpretable meaning to every dimension. A dimension may participate in representing several overlapping linguistic features, and meaningful information is generally distributed across the vector.

### Embeddings as Learned Representations

Embeddings are not usually designed by manually assigning meanings to individual dimensions.

Instead, a neural network learns the numerical values during training. The training objective determines how the vectors should change to improve the model's predictions.

For example, if a language model repeatedly encounters a token in different linguistic contexts, the model adjusts its parameters so that its representations become useful for predicting subsequent tokens.

The resulting embeddings are learned representations that encode statistical patterns from the training data.

## The Embedding Matrix

### What Is an Embedding Matrix?

An embedding matrix is a trainable parameter matrix that stores an embedding vector for every token in the vocabulary.

Let:

- $V$ represent the vocabulary size.
- $d$ represent the embedding dimension.

The embedding matrix is represented as:

$$
E\in\mathbb{R}^{V\times d}
$$

Each row corresponds to one token, and each column corresponds to one embedding dimension.

For example, consider a vocabulary containing five tokens with an embedding dimension of four.

$$
E=
\begin{bmatrix}
0.21 & -0.42 & 0.87 & 0.15\\
0.19 & -0.38 & 0.81 & 0.22\\
0.65 & 0.11 & -0.32 & 0.74\\
-0.65 & 0.72 & -0.11 & 0.54\\
0.31 & 0.28 & 0.91 & -0.45
\end{bmatrix}
$$

The matrix contains five rows and four columns.

Each row represents one token's embedding:

| Token ID | Embedding |
| ---: | --- |
| 0 | `[0.21, -0.42, 0.87, 0.15]` |
| 1 | `[0.19, -0.38, 0.81, 0.22]` |
| 2 | `[0.65, 0.11, -0.32, 0.74]` |
| 3 | `[-0.65, 0.72, -0.11, 0.54]` |
| 4 | `[0.31, 0.28, 0.91, -0.45]` |

These values are illustrative.

### Embedding Lookup

When a model receives a token ID, it uses that identifier to retrieve the corresponding row from the embedding matrix.

Suppose the input token ID is:

$$
token\_id=2
$$

The embedding lookup retrieves row 2:

$$
E[2]=[0.65,0.11,-0.32,0.74]
$$

This operation is called an embedding lookup.

The model does not need to calculate a new vector from scratch for every occurrence of a token. It retrieves the vector associated with that token ID from the embedding matrix.

In practice, embedding lookup is implemented as an efficient indexing operation.

### Embedding Lookup as Matrix Multiplication

Embedding lookup can also be understood mathematically through one-hot encoding.

Let $x$ be a one-hot vector representing a token ID. Multiplying it by the embedding matrix retrieves the corresponding embedding.

$$
e=x^TE
$$

For example, if the third token is represented by:

$$
x=[0,0,1,0,0]
$$

Then:

$$
e=
[0,0,1,0,0]
\begin{bmatrix}
0.21 & -0.42 & 0.87 & 0.15\\
0.19 & -0.38 & 0.81 & 0.22\\
0.65 & 0.11 & -0.32 & 0.74\\
-0.65 & 0.72 & -0.11 & 0.54\\
0.31 & 0.28 & 0.91 & -0.45
\end{bmatrix}
$$

The multiplication selects the third row:

$$
e=[0.65,0.11,-0.32,0.74]
$$

Actual implementations generally use direct indexing rather than explicitly constructing a one-hot vector and performing dense matrix multiplication.

### Embedding Matrix Parameter Count

The embedding matrix contains:

$$
Parameters=V\times d
$$

For example, consider a model with:

- Vocabulary size: 50,000.
- Embedding dimension: 4,096.

The embedding matrix contains:

$$
50,000\times4,096=204,800,000
$$

This is approximately 204.8 million trainable parameters.

The embedding matrix can therefore account for a substantial number of parameters in an LLM, particularly when the vocabulary or embedding dimension is large.

## How Embeddings Are Learned

### Initializing Embedding Weights

At the beginning of training, the embedding matrix must contain numerical values.

These values are typically initialized using a random initialization scheme. The initial vectors generally have no meaningful semantic interpretation.

For example, an initially assigned vector might look like:

$$
E(cat)=[0.013,-0.027,0.008,0.019]
$$

The values are not manually chosen to represent the concept of a cat. They are initial parameter values that will be adjusted during training.

Initialization schemes are designed to keep parameter scales suitable for stable optimization. Depending on the architecture, initialization may use methods such as normal or uniform distributions with appropriately chosen variances.

### Learning Through Training

During training, the model processes examples and attempts to predict the correct target tokens.

For an autoregressive language model, the training objective is generally to predict the next token based on the preceding context.

The model produces a probability distribution over the vocabulary, compares its predictions with the actual target tokens, and calculates a loss.

The loss is then propagated backwards through the network using backpropagation.

The gradients indicate how the trainable parameters should change to reduce the loss. An optimizer such as Adam or AdamW uses these gradients to update the parameters, including the embedding matrix.

The overall process can be represented as follows:

<div style={{textAlign: 'center'}}>

```mermaid
flowchart TD
    A["Initialize embedding matrix"] --> B["Retrieve token embeddings"]
    B --> C["Forward pass through model"]
    C --> D["Calculate prediction loss"]
    D --> E["Backpropagation"]
    E --> F["Calculate parameter gradients"]
    F --> G["Optimizer updates parameters"]
    G --> H["Updated embedding matrix"]
    H --> B
```

</div>

### Gradient-Based Embedding Updates

Let the embedding matrix be $E$, and let the training loss be $L$.

Backpropagation calculates:

$$
\frac{\partial L}{\partial E}
$$

This gradient describes how changes to the embedding matrix affect the training loss.

An optimizer updates the embedding parameters using the gradients. A simplified gradient descent update is:

$$
E_{new}=E_{old}-\eta
\frac{\partial L}{\partial E}
$$

Where:

- $E_{old}$ is the previous embedding matrix.
- $E_{new}$ is the updated embedding matrix.
- $\eta$ is the learning rate.
- $\frac{\partial L}{\partial E}$ is the gradient of the loss with respect to the embedding matrix.

Modern LLMs typically use more sophisticated optimizers, but the underlying principle remains the same.

Only the embedding rows involved in the computation receive direct embedding-lookup gradients in a particular batch, although the rest of the model's parameters are also updated according to their gradients.

### Are Embeddings Trained Independently?

In a modern LLM, the input embedding matrix is generally trained as part of the entire neural network.

The embedding layer does not need a separate training objective that teaches it the meaning of every word. Instead, it receives gradients from the overall language-modeling objective.

This is an important distinction between learning embeddings using dedicated methods such as Word2Vec and learning input embeddings as part of an end-to-end Transformer language model.

## Word2Vec: Learning Word Embeddings

### Introduction to Word2Vec

Word2Vec is a family of neural-network architectures introduced by Tomas Mikolov and colleagues in 2013 to learn dense vector representations of words from large text datasets.

Its central idea is that words appearing in similar contexts tend to have similar meanings or linguistic roles.

For example, consider these sentences:

```text
The cat is sleeping on the sofa.
The dog is sleeping on the sofa.
```

The words `cat` and `dog` appear in similar contexts. A model trained to predict words from their surrounding context can learn representations that capture this similarity.

This idea is commonly associated with the distributional hypothesis.

Word2Vec introduced two important architectures:

- Continuous Bag of Words (CBOW).
- Skip-gram.

Both architectures learn word representations by exploiting relationships between words and their surrounding context.

### Distributional Hypothesis

The distributional hypothesis states that words occurring in similar linguistic contexts tend to have similar meanings.

For example, consider:

```text
The doctor treated the patient.
The physician treated the patient.
```

The words `doctor` and `physician` occur in similar contexts. A model trained on sufficiently large text data can learn that these words have related representations.

Word2Vec uses this statistical relationship to learn vector representations without requiring manually labelled semantic relationships.

### CBOW: Continuous Bag of Words

CBOW predicts a target word using its surrounding context words.

Consider:

```text
The cat sat on the mat.
```

If the target word is `sat`, the surrounding context might be:

```text
The, cat, on, the
```

CBOW uses these surrounding words to predict the missing target word.

The simplified architecture is:

<div style={{textAlign: 'center'}}>

```mermaid
flowchart LR
    A["Context word 1"] --> C["Embedding lookup"]
    B["Context word 2"] --> C
    D["Context word 3"] --> C
    E["Context word 4"] --> C
    C --> F["Combine context vectors"]
    F --> G["Prediction layer"]
    G --> H["Predicted target word"]
```

</div>

The context words are converted into their embedding vectors. These vectors are typically summed or averaged to produce a combined context representation.

The combined representation is then passed through a prediction layer to estimate the probability of each vocabulary word being the target.

The training objective is to maximize the probability assigned to the actual target word.

### Skip-gram

Skip-gram performs the opposite task.

Instead of predicting the target word from its surrounding context, it uses the target word to predict the surrounding context words.

Consider:

```text
The cat sat on the mat.
```

If the target word is `sat`, the model uses it to predict surrounding words such as:

```text
cat, on, The, the
```

The simplified architecture is:

<div style={{textAlign: 'center'}}>

```mermaid
flowchart LR
    A["Target word"] --> B["Embedding lookup"]
    B --> C["Target embedding"]
    C --> D["Prediction layer"]
    D --> E["Predicted context word 1"]
    D --> F["Predicted context word 2"]
    D --> G["Predicted context word 3"]
    D --> H["Predicted context word 4"]
```

</div>

The model learns to assign higher probabilities to words that actually occur around the target word.

A common training objective maximizes the probability of the surrounding context words given the target word.

### CBOW vs. Skip-gram

| Characteristic | CBOW | Skip-gram |
| --- | --- | --- |
| Input | Surrounding context words | Target word |
| Prediction | Target word | Surrounding context words |
| Direction | Context → Target | Target → Context |
| Context representation | Combined context vectors | Individual context predictions |
| Typical behavior | Efficient training | Often useful for learning representations of less frequent words |

### Negative Sampling

Predicting a word across an entire vocabulary can be computationally expensive.

Word2Vec introduced efficient training approaches, including negative sampling, to avoid calculating a full probability distribution over the entire vocabulary for every training example.

Negative sampling trains the model to distinguish between genuine target-context pairs and randomly sampled negative pairs.

For example:

- Positive pair: `(cat, sleeping)`.
- Negative pair: `(cat, automobile)`.

The model learns to assign higher compatibility scores to positive pairs and lower scores to negative pairs.

This allows Word2Vec to learn useful vector representations without requiring an expensive full-vocabulary softmax for every training example.

### Limitations of Word2Vec

Word2Vec produces static embeddings.

A word receives the same learned vector regardless of the sentence in which it appears.

Consider:

```text
I deposited money in the bank.
I sat near the river bank.
```

The word `bank` has different meanings in these sentences, but Word2Vec assigns it the same embedding vector in both cases.

This limitation becomes particularly important when representing language in modern LLMs, where a token's meaning depends heavily on its surrounding context.

## Static and Contextual Embeddings

### Static Embeddings

Static embeddings assign one fixed vector to each vocabulary item.

Word2Vec, GloVe, and FastText are examples of approaches that produce static word representations.

For example:

$$
E(bank)=
[0.21,-0.35,0.62,0.18]
$$

This vector remains the same regardless of how the word is used.

Static embeddings can capture useful semantic and syntactic relationships, but they cannot directly represent the different meanings of an ambiguous word in different sentences.

### Contextual Embeddings

Contextual embeddings represent tokens based on their surrounding context.

Instead of assigning one fixed representation to `bank`, a Transformer can generate different contextual representations depending on the sentence.

Consider:

```text
I deposited money in the bank.
```

The model receives the token embeddings and processes the entire sequence through its Transformer layers.

The representation of `bank` can incorporate information from words such as `deposited` and `money`.

For:

```text
I sat near the river bank.
```

The representation can incorporate information from `river` and `sat`.

The resulting contextual representations can therefore differ even though the token identity is the same.

This is one of the fundamental differences between traditional static embeddings and the representations produced inside modern Transformer models.

### How Does a Transformer Produce Contextual Representations?

A Transformer starts with input token embeddings and processes them through multiple layers.

Within these layers, self-attention allows each token to incorporate information from other tokens in the sequence.

For example, when processing the representation of `bank`, self-attention can assign different attention weights to words such as `money`, `deposited`, and `river`.

The resulting representation is transformed using the attention output, feed-forward networks, residual connections, and normalization operations.

After several Transformer layers, each token has a contextual hidden representation that reflects information from the sequence.

The original embedding is therefore not the final representation used for every subsequent computation. It is the initial learned representation from which contextual representations are constructed.

## Token Embeddings in LLMs

### From Token IDs to Embedding Vectors

Assume the model has already received token IDs.

Consider the following sequence:

```text
[101, 205, 309, 412]
```

The model uses these IDs to retrieve the corresponding rows from its embedding matrix.

If the embedding dimension is four, the resulting sequence of embeddings might be:

$$
X=
\begin{bmatrix}
0.21 & -0.42 & 0.87 & 0.15\\
0.19 & -0.38 & 0.81 & 0.22\\
0.65 & 0.11 & -0.32 & 0.74\\
-0.65 & 0.72 & -0.11 & 0.54
\end{bmatrix}
$$

The resulting matrix has four rows and four columns.

More generally, if a sequence contains $n$ tokens and the embedding dimension is $d$, the input embedding matrix has the shape:

$$
X\in\mathbb{R}^{n\times d}
$$

Here:

- $n$ represents the sequence length.
- $d$ represents the embedding dimension.
- Each row represents one token's embedding.

For a batch containing $B$ sequences, the corresponding tensor typically has the shape:

$$
X\in\mathbb{R}^{B\times n\times d}
$$

This is the numerical representation that enters the Transformer input pipeline.

### Input Embeddings vs. Hidden States

These terms describe different stages of the Transformer computation.

#### Input embeddings

The vectors retrieved from the embedding matrix using the input token IDs are called input token embeddings.

They provide the initial learned representation of each token.

#### Hidden states

Hidden states are the representations produced as information passes through the Transformer layers.

Each layer transforms the representations using attention and feed-forward operations.

The hidden states become increasingly contextualized as information is exchanged between tokens through self-attention.

The distinction can be summarized as:

| Representation | Description |
| --- | --- |
| Token ID | Discrete identifier of a token |
| Input embedding | Learned vector retrieved from the embedding matrix |
| Hidden state | Representation produced inside a Transformer layer |
| Final hidden state | Contextual representation after the final Transformer layer |

Input embeddings and hidden states may have the same dimensionality, but they represent different stages of computation.

### The Input Pipeline

<div style={{textAlign: 'center'}}>

```mermaid
flowchart TD
    A["Token IDs"] --> B["Embedding Matrix"]
    B --> C["Embedding Lookup"]
    C --> D["Input Token Embeddings"]
    D --> E["Positional Information"]
    E --> F["Transformer Layers"]
    F --> G["Contextual Hidden States"]
```

</div>

The model retrieves token embeddings before incorporating positional information and processing the sequence through Transformer layers.

The exact positional mechanism depends on the Transformer architecture. Some architectures add positional vectors directly to the input embeddings, while RoPE-based architectures apply positional rotations to Query and Key vectors inside attention.

## Positional Embeddings and Positional Encoding

### Why Does a Transformer Need Positional Information?

A Transformer uses self-attention to allow tokens to exchange information with one another.

However, self-attention does not inherently know the original positions of tokens in a sequence.

Consider these two sequences:

```text
The dog chased the cat.
The cat chased the dog.
```

Both sequences contain the same tokens, but their meanings are different because the token order is different.

If a Transformer receives only token embeddings without any positional information, self-attention has no direct representation of the original sequence positions.

This is because the self-attention operation is permutation-equivariant: permuting the input token representations permutes the corresponding outputs in the same way, rather than independently understanding the original order.

To understand this property, consider the simplified self-attention operation:

$$
Attention(Q,K,V)=
\operatorname{softmax}
\left(
\frac{QK^T}{\sqrt{d_k}}
\right)V
$$

Here:

- $Q$ represents Query vectors.
- $K$ represents Key vectors.
- $V$ represents Value vectors.
- $d_k$ represents the dimension of the Key vectors.

The attention operation calculates relationships between tokens based on their representations. It does not automatically receive an explicit numerical indication of whether a token occurred at position 1, 2, or 10.

Positional information is therefore necessary to give the model information about token order.

### What Is Positional Encoding?

Positional encoding is a mechanism used to incorporate information about a token's position in a sequence.

It provides a representation of where a token occurs, allowing the Transformer to distinguish between otherwise identical token embeddings occurring at different positions.

For example, consider:

```text
Position 0: The
Position 1: cat
Position 2: chased
Position 3: the
Position 4: dog
```

Each position can be represented numerically.

$$
P_0,\ P_1,\ P_2,\ P_3,\ P_4
$$

These position representations can then be incorporated into the model's token representations.

There are multiple ways to achieve this, including learned positional embeddings, fixed sinusoidal encodings, relative positional representations, and rotary positional embeddings.

### Absolute vs. Relative Positional Representations

Positional representations can be broadly classified based on whether they encode absolute positions or relationships between positions.

#### Absolute positional representations

An absolute representation identifies the specific position of a token in the sequence.

For example:

- Token at position 0 receives the representation for position 0.
- Token at position 5 receives the representation for position 5.
- Token at position 100 receives the representation for position 100.

Learned positional embeddings and sinusoidal positional encoding are examples of absolute positional representations.

#### Relative positional representations

A relative representation focuses on the distance or positional relationship between two tokens.

For example, if a token occurs at position 10 and another occurs at position 13, their relative distance is:

$$
13-10=3
$$

A relative positional mechanism represents information about this relationship rather than relying only on the absolute positions 10 and 13.

This distinction is important because language models frequently need to understand relationships such as the previous token, the next token, or a token occurring several positions earlier.

## Learned Positional Embeddings

### What Are Learned Positional Embeddings?

Learned positional embeddings are trainable vectors assigned to sequence positions.

Similar to token embeddings, they are stored in a matrix and updated during model training.

If the maximum supported sequence length is $L$ and the model dimension is $d$, the positional embedding matrix is:

$$
P\in\mathbb{R}^{L\times d}
$$

Each row corresponds to a position in the sequence.

For example:

$$
P=
\begin{bmatrix}
0.12 & 0.31 & -0.42 & 0.18\\
0.15 & 0.28 & -0.39 & 0.22\\
0.19 & 0.25 & -0.35 & 0.27\\
0.23 & 0.21 & -0.30 & 0.31
\end{bmatrix}
$$

This illustrative matrix contains four position vectors, each with four dimensions.

The first row represents position 0, the second row represents position 1, and so on.

### Combining Token and Positional Embeddings

In the original Transformer architecture, positional encodings are added directly to the token embeddings.

Let:

- $X_i$ represent the token embedding at position $i$.
- $P_i$ represent the positional embedding at position $i$.

The resulting input representation is:

$$
H_i=X_i+P_i
$$

For an entire sequence:

$$
H=X+P
$$

Both matrices must have compatible dimensions for element-wise addition.

Consider:

$$
X_i=[0.2,0.4,0.6,0.8]
$$

$$
P_i=[0.1,0.3,-0.2,0.1]
$$

The combined representation is:

$$
H_i=[0.3,0.7,0.4,0.9]
$$

The resulting vector contains information from both the token identity and its position.

The Transformer then processes this combined representation through its layers.

### How Are Learned Positional Embeddings Trained?

Learned positional embeddings are initialized as trainable parameters, typically using a suitable random initialization scheme.

During training, the model receives sequences containing tokens at different positions. The positional vectors participate in the forward computation, and the training loss generates gradients for the positional embedding matrix.

The optimizer updates these vectors along with the other model parameters.

As a result, the model learns position representations that help it perform its language-modeling objective.

### Advantages and Limitations

#### Advantages

- The model can learn positional representations directly from training data.
- The mechanism is straightforward to implement.
- Position vectors can adapt to the specific model and its training objective.

#### Limitations

- The positional embedding matrix has a fixed number of learned positions.
- Positions beyond the trained range do not have corresponding learned vectors.
- Extending the supported context length may require additional training or changes to the positional mechanism.

The fixed position table makes learned absolute positional embeddings less convenient for extending a pretrained model to substantially longer sequence lengths.

## Sinusoidal Positional Encoding

### Motivation

The original Transformer architecture introduced by Vaswani and colleagues in 2017 used sinusoidal positional encoding.

Instead of learning a separate positional vector for every position, it constructs positional representations using mathematical sine and cosine functions.

The central idea is to assign different frequencies to different embedding dimensions. Each position is therefore represented by a combination of periodic signals.

This produces a deterministic positional representation that does not require a learned positional embedding matrix.

### The Mathematical Formulation

The original Transformer defines sinusoidal positional encoding as:

$$
PE_{(pos,2i)}=
\sin\left(
\frac{pos}{10000^{2i/d_{\text{model}}}}
\right)
$$

$$
PE_{(pos,2i+1)}=
\cos\left(
\frac{pos}{10000^{2i/d_{\text{model}}}}
\right)
$$

Where:

- $pos$ is the token's position in the sequence.
- $i$ is the index of a pair of embedding dimensions.
- $d_{\text{model}}$ is the model's embedding dimension.
- $2i$ identifies an even dimension.
- $2i+1$ identifies the corresponding odd dimension.

The even dimensions use sine, while the odd dimensions use cosine.

Each pair of dimensions uses the same frequency.

### Understanding the Frequency

The denominator:

$$
10000^{2i/d_{\text{model}}}
$$

determines the frequency used by a particular dimension pair.

Equivalently, define:

$$
\omega_i=10000^{-2i/d_{\text{model}}}
$$

The encoding becomes:

$$
PE_{(pos,2i)}=\sin(pos\cdot\omega_i)
$$

$$
PE_{(pos,2i+1)}=\cos(pos\cdot\omega_i)
$$

The frequency decreases as the dimension index increases.

This means different dimension pairs change at different rates as the position increases.

Lower-indexed pairs have higher frequencies and complete more oscillations over a given positional interval. Higher-indexed pairs have lower frequencies and change more slowly.

The combination of these frequencies creates a distinctive representation for each position.

### Why Use Both Sine and Cosine?

Sine and cosine provide two complementary components of a periodic signal.

For a given frequency, the pair:

$$
[\sin(\theta),\cos(\theta)]
$$

represents a point on the unit circle.

As the position increases, the point moves around the circle.

Using both functions allows the encoding to represent the phase of the signal more completely than using either function alone.

The two-dimensional representation also has a useful mathematical property: moving from one position to another can be expressed using a rotation matrix.

This property is important because it allows a fixed positional offset to be represented through a linear transformation.

### Numerical Example

Consider a model with:

$$
d_{\text{model}}=4
$$

There are two pairs of dimensions:

- Dimensions 0 and 1.
- Dimensions 2 and 3.

For the first pair, $i=0$:

$$
\omega_0=10000^{-0}=1
$$

For the second pair, $i=1$:

$$
\omega_1=10000^{-2/4}=0.01
$$

The positional encoding for position 0 is:

$$
PE(0)=[0,1,0,1]
$$

For position 1:

$$
PE(1)=
[\sin(1),\cos(1),\sin(0.01),\cos(0.01)]
$$

Approximately:

$$
PE(1)=
[0.8415,0.5403,0.0100,0.99995]
$$

For position 2:

$$
PE(2)=
[\sin(2),\cos(2),\sin(0.02),\cos(0.02)]
$$

Approximately:

$$
PE(2)=
[0.9093,-0.4161,0.0200,0.9998]
$$

Notice how the first pair changes much more rapidly than the second pair.

The different frequencies allow the encoding to capture positional variation at different scales.

### Wavelengths and Frequencies

The wavelength of a sinusoidal signal is the distance required for it to complete one full cycle.

For a frequency $\omega_i$, the wavelength is:

$$
\lambda_i=\frac{2\pi}{\omega_i}
$$

Substituting the frequency definition:

$$
\lambda_i=
2\pi\cdot10000^{2i/d_{\text{model}}}
$$

The wavelengths form a geometric progression from approximately $2\pi$ to $10000\cdot2\pi$.

This gives the model access to both short-range and long-range positional patterns.

Higher-frequency dimensions change quickly, making them sensitive to relatively small positional changes. Lower-frequency dimensions change slowly, providing information across larger positional intervals.

### Why Can Sinusoidal Encoding Represent Relative Position?

One of the important mathematical properties of sinusoidal encoding is that the encoding at position $pos+k$ can be calculated from the encoding at position $pos$ using a linear transformation that depends on the offset $k$.

Consider the trigonometric identities:

$$
\sin(a+b)=\sin(a)\cos(b)+\cos(a)\sin(b)
$$

$$
\cos(a+b)=\cos(a)\cos(b)-\sin(a)\sin(b)
$$

For one frequency, define:

$$
PE(pos)=
\begin{bmatrix}
\sin(pos\omega)\\
\cos(pos\omega)
\end{bmatrix}
$$

Then:

$$
PE(pos+k)=
\begin{bmatrix}
\cos(k\omega) & \sin(k\omega)\\
-\sin(k\omega) & \cos(k\omega)
\end{bmatrix}
PE(pos)
$$

The transformation matrix depends on the relative offset $k$, not on the absolute starting position.

This means that a fixed positional displacement can be represented using the same linear transformation regardless of where the original token occurs.

This property was one of the motivations for the sinusoidal formulation in the original Transformer paper.

### Adding Sinusoidal Encoding to Token Embeddings

Sinusoidal positional encoding is added to token embeddings in the same way as learned positional embeddings.

$$
H_i=X_i+PE_i
$$

Where:

- $X_i$ is the token embedding.
- $PE_i$ is the sinusoidal positional encoding.
- $H_i$ is the resulting Transformer input representation.

The positional encoding is generated mathematically, so there is no need to learn a separate positional embedding matrix.

### Advantages and Limitations

#### Advantages

- No trainable positional embedding matrix is required.
- Positional vectors can be calculated for positions beyond the training range.
- Different frequencies represent positional patterns at different scales.
- Fixed positional offsets have a useful linear transformation property.

#### Limitations

- The model must learn how to use the sinusoidal signals through its attention and other layers.
- Extrapolating to longer sequences does not guarantee that the model will perform well at those lengths.
- The fixed frequency scheme may not be optimal for every architecture or task.

It is important to distinguish mathematical extrapolation from effective language-model extrapolation. Being able to calculate a positional vector for a new position does not automatically mean the trained model can use that position reliably.

## Relative Positional Encoding

### Why Relative Position Matters

Absolute position identifies where a token occurs in a sequence, but many linguistic relationships depend more directly on the distance between tokens.

For example, consider:

```text
The dog chased the cat.
```

The relationship between `chased` and `dog` may be more important than the fact that `dog` occurs at a particular absolute position.

Relative positional representations allow a model to incorporate information about the distance or direction between tokens.

If token $i$ occurs at position $m$ and token $j$ occurs at position $n$, their relative displacement can be represented as:

$$
r=n-m
$$

The model can use this relative displacement when calculating interactions between tokens.

### Absolute and Relative Position Comparison

| Property | Absolute position | Relative position |
| --- | --- | --- |
| Represents | Specific sequence position | Distance or direction between tokens |
| Example | Position 10 | Three positions ahead |
| Main information | Where a token occurs | How two tokens are positioned relative to each other |
| Examples | Learned embeddings, sinusoidal encoding | Relative attention biases, RoPE |

Relative positional encoding is particularly useful for understanding how relationships between tokens can remain meaningful even when an entire sequence is shifted to different absolute positions.

## Rotary Position Embeddings (RoPE)

### Introduction to RoPE

Rotary Position Embedding (RoPE) is a positional encoding mechanism introduced in the paper *RoFormer: Enhanced Transformer with Rotary Position Embedding* by Jianlin Su and colleagues in 2021.

RoPE became particularly influential in modern decoder-only LLM architectures because it incorporates positional information directly into the Query and Key representations used by self-attention.

Unlike traditional additive positional embeddings, RoPE applies position-dependent rotations to vectors.

The central idea is to rotate pairs of vector dimensions by angles determined by the token's position.

Although the rotation is defined using absolute positions, the resulting Query-Key dot product naturally incorporates relative positional information.

This combination of absolute position encoding and relative position dependence is the defining mathematical property of RoPE.

### The Intuition Behind RoPE

Consider a two-dimensional vector:

$$
x=
\begin{bmatrix}
x_1\\
x_2
\end{bmatrix}
$$

A rotation in a two-dimensional plane transforms this vector by an angle $\theta$.

The rotation matrix is:

$$
R(\theta)=
\begin{bmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{bmatrix}
$$

Applying the rotation:

$$
x'=R(\theta)x
$$

Expanding:

$$
x'=
\begin{bmatrix}
x_1\cos\theta-x_2\sin\theta\\
x_1\sin\theta+x_2\cos\theta
\end{bmatrix}
$$

The vector's direction changes, but its Euclidean magnitude remains unchanged.

$$
\|x'\|=\|x\|
$$

RoPE uses this rotational operation to encode the position of a token.

A token at position 0 receives no positional rotation, while a token at position 1 receives a rotation determined by its frequency. A token at position 2 receives twice that rotation angle, and so on.

### Position-Dependent Rotation

For a token at position $m$, the rotation angle for a particular dimension pair is:

$$
\theta_m=m\omega
$$

Where:

- $m$ is the token position.
- $\omega$ is the frequency associated with the dimension pair.

The rotation becomes:

$$
R(m\omega)=
\begin{bmatrix}
\cos(m\omega) & -\sin(m\omega)\\
\sin(m\omega) & \cos(m\omega)
\end{bmatrix}
$$

The vector is rotated according to its position.

Different dimension pairs use different frequencies, allowing the representation to encode position at multiple scales.

### RoPE Frequency Schedule

RoPE uses a frequency schedule closely related to the sinusoidal positional encoding scheme.

For a head dimension $d$, the frequency associated with pair $i$ is:

$$
\omega_i=
\frac{1}{10000^{2i/d}}
$$

Equivalently:

$$
\omega_i=10000^{-2i/d}
$$

Here:

- $d$ is the dimension of the attention head.
- $i$ identifies the dimension pair.
- $\omega_i$ is the rotation frequency for that pair.

For a position $m$, the rotation angle becomes:

$$
\theta_{m,i}=m\omega_i
$$

Higher-frequency pairs rotate more quickly as positions increase, while lower-frequency pairs rotate more slowly.

This gives RoPE multiple positional scales within the same vector.

### Applying RoPE to Query and Key Vectors

A Transformer attention layer first projects its input hidden states into Query, Key, and Value vectors.

For an input representation $x_m$ at position $m$:

$$
q_m=W_qx_m
$$

$$
k_m=W_kx_m
$$

$$
v_m=W_vx_m
$$

Where:

- $W_q$ is the Query projection matrix.
- $W_k$ is the Key projection matrix.
- $W_v$ is the Value projection matrix.

RoPE applies position-dependent rotations to the Query and Key vectors.

$$
q'_m=R_mq_m
$$

$$
k'_m=R_mk_m
$$

The rotation is performed on pairs of dimensions, with each pair using its corresponding frequency.

The Value vector is not directly rotated by the standard RoPE mechanism.

This is an important distinction: RoPE modifies the Query-Key interaction used to calculate attention scores rather than adding a positional vector to the original input embedding.

### RoPE in Multi-Dimensional Vectors

The previous explanation used a two-dimensional vector to make the rotation understandable.

In an actual Transformer attention head, the Query and Key vectors typically have many dimensions. RoPE divides these dimensions into pairs and applies a different rotation to each pair.

For example, consider an eight-dimensional attention head:

$$
q=[q_0,q_1,q_2,q_3,q_4,q_5,q_6,q_7]
$$

The dimensions are paired as:

$$
(q_0,q_1),\quad
(q_2,q_3),\quad
(q_4,q_5),\quad
(q_6,q_7)
$$

Each pair is rotated using a different frequency.

For position $m$, the transformed vector becomes:

$$
q'_m=
\begin{bmatrix}
R(m\omega_0)
\begin{bmatrix}q_0\\q_1\end{bmatrix}\\
R(m\omega_1)
\begin{bmatrix}q_2\\q_3\end{bmatrix}\\
R(m\omega_2)
\begin{bmatrix}q_4\\q_5\end{bmatrix}\\
R(m\omega_3)
\begin{bmatrix}q_6\\q_7\end{bmatrix}
\end{bmatrix}
$$

The same transformation is applied to the Key vector.

In practice, implementations use efficient element-wise operations rather than constructing a large dense rotation matrix.

### How Does RoPE Introduce Relative Position Information?

This is the most important mathematical property of RoPE.

Consider two tokens:

- Token at position $m$.
- Token at position $n$.

After applying RoPE, their Query-Key attention score is:

$$
(q'_m)^Tk'_n
$$

Substituting the rotation operations:

$$
(q'_m)^Tk'_n
=
(R_mq_m)^T(R_nk_n)
$$

Using the transpose property:

$$
=
q_m^TR_m^TR_nk_n
$$

Rotation matrices have the property:

$$
R_m^T=R_{-m}
$$

And rotations compose according to:

$$
R_aR_b=R_{a+b}
$$

Therefore:

$$
R_m^TR_n=R_{n-m}
$$

Substituting:

$$
\boxed{
(q'_m)^Tk'_n
=
q_m^TR_{n-m}k_n
}
$$

The resulting attention score depends on the relative positional displacement $n-m$.

Although RoPE applies rotations based on absolute token positions, the interaction between two rotated vectors naturally contains their relative positional relationship.

This is why RoPE is often described as a mechanism that encodes absolute position while incorporating relative position information into self-attention.

### Visualizing RoPE

<div style={{textAlign: 'center'}}>

```mermaid
flowchart TD
    A["Input Hidden States"] --> B["Query Projection"]
    A --> C["Key Projection"]
    A --> D["Value Projection"]

    B --> E["Query Vectors"]
    C --> F["Key Vectors"]

    E --> G["Apply Position-Dependent Rotation"]
    F --> H["Apply Position-Dependent Rotation"]

    G --> I["Rotated Queries"]
    H --> J["Rotated Keys"]

    I --> K["Query-Key Dot Product"]
    J --> K

    D --> L["Value Vectors"]
    K --> M["Attention Scores"]
    M --> N["Softmax and Weighted Values"]
    L --> N
```

</div>

### Why Is RoPE Applied to Query and Key Rather Than Value?

The attention score determines how strongly one token should attend to another.

The Query vector represents what a token is looking for, while the Key vector represents the information against which that Query is compared.

Their dot product determines the attention score.

By rotating Query and Key vectors, RoPE incorporates positional relationships directly into this comparison.

The Value vector contains the information that is aggregated after attention weights are calculated. Standard RoPE does not need to rotate this information because positional relationships have already influenced the attention weights.

This design incorporates positional information into attention without requiring an additive positional vector to be inserted into the input embeddings.

### RoPE and Attention Scores

Standard scaled dot-product attention is:

$$
Attention(Q,K,V)=
\operatorname{softmax}
\left(
\frac{QK^T}{\sqrt{d_k}}
\right)V
$$

With RoPE, the Query and Key matrices are replaced by their position-rotated versions:

$$
Attention(Q',K',V)=
\operatorname{softmax}
\left(
\frac{Q'K'^T}{\sqrt{d_k}}
\right)V
$$

The positional information therefore influences the attention scores before the softmax operation.

This allows the model to learn which tokens should attend to other tokens while taking their relative positions into account.

### Advantages of RoPE

#### Relative positional information

RoPE incorporates relative positional relationships naturally through the Query-Key dot product.

#### No additive positional vector required

RoPE does not need to add a positional vector directly to the token embeddings.

#### Multi-scale positional representation

Different dimension pairs use different rotation frequencies, allowing the model to represent positional relationships at different scales.

#### Efficient implementation

The rotation can be implemented efficiently using element-wise operations on pairs of dimensions.

#### Compatibility with autoregressive attention

RoPE fits naturally into decoder-only Transformer architectures, where tokens attend to preceding positions according to a causal attention mask.

### Limitations of RoPE

RoPE can be evaluated at positions beyond those encountered during training, but this does not guarantee that a pretrained model will perform well at arbitrarily long context lengths.

The model learns attention patterns over the positional ranges represented during training. At substantially larger positions, the rotation angles and their relationships may become unfamiliar to the trained model.

This can cause degradation in language-modeling performance.

Context extension methods modify the RoPE frequency schedule or positional interpolation strategy to improve the model's ability to operate over longer sequences.

## RoPE Variants and Context-Length Extension

### Why Do We Need RoPE Scaling?

Consider an LLM trained with a context length of 4,096 tokens.

Its positional mechanism has been optimized during training for sequences within that range.

If the same model is provided with 32,768 tokens, the model must process positions that extend far beyond the original training range.

Although RoPE can mathematically calculate rotations for these positions, the model has not necessarily learned how to use them effectively.

The problem is therefore not simply calculating positional vectors. It is maintaining the positional relationships that the model learned during training.

RoPE scaling methods address this problem by modifying the positional frequency schedule or interpolating positions so that longer sequences can be represented more effectively.

### Position Interpolation (PI)

Position Interpolation was introduced by Chen and colleagues as a method for extending the context window of pretrained models using RoPE.

The central idea is to scale down position indices so that a longer sequence maps into the positional range encountered during pretraining.

Suppose:

- Original context length is $L$.
- Target context length is $L'$.
- Extension factor is $s=L'/L$.

Instead of directly using position $m$, Position Interpolation uses:

$$
m'=\frac{m}{s}
$$

For example, consider a model trained with a context length of 4,096 tokens and an intended context length of 16,384 tokens.

The extension factor is:

$$
s=\frac{16384}{4096}=4
$$

The original position 12,000 becomes:

$$
m'=\frac{12000}{4}=3000
$$

The new position is mapped back into the original positional range.

Since RoPE rotation angles depend on position, the corresponding angle becomes:

$$
\theta'_{m,i}=
\frac{m}{s}\omega_i
$$

This reduces the rate at which positional rotations change across the extended sequence.

#### Advantages

- Simple to implement.
- Keeps interpolated positions within the original positional range.
- Can extend context windows without changing the fundamental Transformer architecture.

#### Limitations

- Compresses positional distances.
- May reduce the ability to distinguish fine-grained positional relationships.
- Large extension factors can cause positional information loss.

Position Interpolation is particularly useful as a baseline for understanding other RoPE scaling approaches.

### NTK-Aware RoPE Scaling

NTK-aware scaling is motivated by the observation that different RoPE dimensions operate at different frequencies.

Simply scaling every dimension equally may not preserve the positional behavior that the model learned during pretraining.

The NTK-aware approach modifies the RoPE frequency base so that different dimensions experience different effective changes in their frequencies.

Recall the original frequency definition:

$$
\omega_i=
\frac{1}{\theta^{2i/d}}
$$

Here, $\theta$ is the RoPE base, commonly 10,000 in the original formulation.

NTK-aware scaling changes this base:

$$
\omega'_i=
\frac{1}{\theta'^{2i/d}}
$$

The effective frequency change depends on the dimension index.

This means that different dimension pairs are scaled differently rather than all receiving the same linear interpolation factor.

The motivation is to preserve more useful positional behavior across frequency bands while extending the context range.

NTK-aware scaling is an important conceptual step towards more sophisticated RoPE extension methods.

### Dynamic NTK Scaling

Dynamic NTK scaling extends the NTK-aware idea by adapting the effective RoPE base according to the sequence length.

Instead of using one fixed scaling configuration for every input length, the scaling factor changes when the sequence exceeds the original context length.

A commonly used Dynamic NTK formulation is:

$$
\theta'=
\theta
\left(
s\frac{L'}{L}-(s-1)
\right)^{\frac{d}{d-2}}
$$

Where:

- $\theta$ is the original RoPE base.
- $\theta'$ is the adjusted base.
- $L$ is the original context length.
- $L'$ is the current or target sequence length.
- $s$ is the scaling factor configured for extension.
- $d$ is the attention head dimension.

This formula is associated with a particular Dynamic NTK implementation; implementations and parameter conventions can differ.

The adjusted base changes the frequencies used to calculate positional rotations.

The objective is to extend the positional range while retaining more of the original model's useful positional behavior.

#### Advantages

- Adapts positional scaling to longer sequence lengths.
- Treats different frequency dimensions differently.
- Can provide better long-context behavior than straightforward linear interpolation in suitable models.

#### Limitations

- The effective positional representation changes as sequence length changes.
- Performance depends on the scaling configuration and model architecture.
- It does not guarantee that a model will understand arbitrarily long contexts.

### YaRN: Yet Another RoPE Extension

YaRN, introduced by Peng and colleagues in 2023, is a method for extending the context window of pretrained LLMs using RoPE.

Its main motivation is to improve the efficiency and quality of context extension while reducing the amount of additional training required.

YaRN combines ideas from different RoPE scaling methods, particularly Position Interpolation and NTK-aware interpolation.

Its central observation is that different frequency dimensions should not necessarily be interpolated in the same way.

Some dimensions benefit from retaining more of their original frequencies, while others benefit from stronger interpolation.

YaRN divides the frequency dimensions into different regions and applies different scaling behaviors.

At a high level:

- Higher-frequency dimensions can retain more of their original behavior.
- Lower-frequency dimensions can receive more interpolation.
- Intermediate dimensions transition between these behaviors.

YaRN also introduces attention scaling to compensate for changes in the attention-score distribution caused by RoPE scaling.

The method therefore combines frequency-dependent interpolation with an adjustment to attention computation.

#### Advantages

- More sophisticated than uniform positional interpolation.
- Uses frequency-dependent scaling.
- Designed to reduce the training cost of context extension.
- Can support substantial context extensions with relatively limited additional training.

#### Limitations

- Requires carefully chosen scaling parameters.
- Performance depends on the model and the target context length.
- Additional fine-tuning may still be necessary for reliable long-context behavior.

### LongRoPE

LongRoPE, introduced by researchers at Microsoft and published at ICML 2024, explores extending pretrained LLMs to extremely long context lengths.

Its central insight is that positional interpolation is non-uniform in two important ways:

- Different RoPE dimensions can benefit from different interpolation factors.
- Different token positions can also benefit from different interpolation behavior.

Previous approaches often applied relatively simple interpolation strategies across dimensions. LongRoPE instead searches for more effective rescaling factors that account for these non-uniformities.

The method introduces three important ideas.

#### Non-uniform positional interpolation

LongRoPE uses different rescaling factors across RoPE dimensions and token positions.

This allows it to preserve useful positional information more effectively than uniform interpolation.

#### Progressive context extension

Instead of extending a pretrained model directly to an extremely large context length, LongRoPE uses a progressive extension strategy.

The model is first extended and fine-tuned at an intermediate context length. The resulting model is then extended further using another round of positional interpolation.

#### Short-context recovery

Extending a model to a much larger context can also affect performance on shorter sequences.

LongRoPE includes a readjustment strategy to recover short-context performance after extension.

The original LongRoPE paper demonstrated extensions to 2,048k tokens using LLaMA 2 and Mistral models under its experimental setup.

This result should be understood as a reported experimental achievement, not as a guarantee that any pretrained model can be extended to that length without substantial engineering and training.

### Comparison of RoPE Scaling Methods

| Method | Main idea | Scaling behavior |
| --- | --- | --- |
| Original RoPE | Position-dependent rotations | Fixed frequency schedule |
| Position Interpolation | Compress positions into original range | Uniform interpolation |
| NTK-aware | Modify frequency base | Frequency-dependent |
| Dynamic NTK | Adjust frequency base with sequence length | Dynamic frequency scaling |
| YaRN | Combine interpolation strategies and attention scaling | Frequency-dependent interpolation |
| LongRoPE | Search non-uniform scaling across dimensions and positions | Non-uniform interpolation |

### Understanding the Evolution

<div style={{textAlign: 'center'}}>

```mermaid
flowchart TD
    A["Original RoPE"] --> B["Position Interpolation"]
    A --> C["NTK-Aware Scaling"]

    B --> D["NTK-by-parts Interpolation"]
    C --> D

    D --> E["YaRN"]
    E --> F["LongRoPE and Further Context Extension Research"]
```

</div>

This diagram illustrates the conceptual relationships between several RoPE extension approaches rather than a strict chronological or implementation dependency graph.

## Complete Embedding Pipeline in Modern LLMs

### Putting Everything Together

A modern LLM begins with token IDs and converts them into dense numerical representations using its input embedding matrix.

The resulting token embeddings are then incorporated into a positional representation mechanism, depending on the model architecture.

For architectures using additive positional embeddings, positional vectors are added directly to the token embeddings.

For RoPE-based architectures, the initial token embeddings are processed through Transformer layers, and positional rotations are applied to Query and Key vectors inside the attention mechanism.

The Transformer layers then repeatedly transform the representations through self-attention and feed-forward networks.

The final hidden states contain contextual information that the language-modeling head uses to calculate predictions over the vocabulary.

### Complete Flow

<div style={{textAlign: 'center'}}>

```mermaid
flowchart TD
    A["Token IDs"] --> B["Input Embedding Matrix"]
    B --> C["Token Embeddings"]

    C --> D["Transformer Input"]

    D --> E["Query Projection"]
    D --> F["Key Projection"]
    D --> G["Value Projection"]

    E --> H["Apply RoPE"]
    F --> I["Apply RoPE"]

    H --> J["Position-Aware Queries"]
    I --> K["Position-Aware Keys"]

    J --> L["Self-Attention"]
    K --> L
    G --> L

    L --> M["Attention Output"]
    M --> N["Feed-Forward Network"]
    N --> O["Updated Hidden States"]

    O --> P["Additional Transformer Layers"]
    P --> Q["Final Hidden States"]
    Q --> R["Language Modeling Head"]
    R --> S["Next-Token Probabilities"]
```

</div>

The diagram illustrates a RoPE-based architecture. In a model using learned or sinusoidal additive positional embeddings, positional information would be incorporated before the Transformer layers instead of being introduced through RoPE inside attention.

### A Practical Distinction Between the Different Representations

| Concept | What it represents | Where it is used |
| --- | --- | --- |
| Token ID | Identity of a token | Embedding lookup |
| Token embedding | Learned representation of token identity | Input embedding layer |
| Learned positional embedding | Trainable representation of absolute position | Added to token embeddings |
| Sinusoidal positional encoding | Fixed mathematical representation of absolute position | Added to token embeddings |
| RoPE | Position-dependent rotation of Query and Key vectors | Self-attention |
| Hidden state | Contextual representation of a token | Transformer layers |
| Final hidden state | Final contextual representation | Language-modeling head |

## Key Mathematical Concepts

### Cosine Similarity

Measures the angular similarity between two vectors.

$$
\operatorname{cosine}(A,B)=
\frac{A\cdot B}{\|A\|\|B\|}
$$

### Embedding Matrix

Stores learned representations for all vocabulary items.

$$
E\in\mathbb{R}^{V\times d}
$$

### Embedding Lookup

Retrieves the vector corresponding to a token identifier.

$$
e=x^TE
$$

### Learned Positional Embeddings

Adds trainable positional vectors to token embeddings.

$$
H_i=X_i+P_i
$$

### Sinusoidal Positional Encoding

Generates deterministic positional representations using sine and cosine functions.

$$
PE_{(pos,2i)}=
\sin\left(
\frac{pos}{10000^{2i/d_{\text{model}}}}
\right)
$$

$$
PE_{(pos,2i+1)}=
\cos\left(
\frac{pos}{10000^{2i/d_{\text{model}}}}
\right)
$$

### RoPE Rotation

Rotates a two-dimensional vector according to its position.

$$
R(\theta)=
\begin{bmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{bmatrix}
$$

### Position-Dependent Rotation

$$
q'_m=R_mq_m
$$

$$
k'_n=R_nk_n
$$

### Relative Position Property of RoPE

$$
(q'_m)^Tk'_n
=
q_m^TR_{n-m}k_n
$$

This equation expresses how the Query-Key dot product incorporates the relative positional displacement between two tokens.

## Glossary

| Term | Definition |
| --- | --- |
| Embedding | Dense numerical representation of a discrete object |
| Vocabulary | Collection of tokens supported by a model |
| One-hot encoding | Sparse vector representation with exactly one non-zero element |
| Dense vector | Vector containing many non-zero numerical values |
| Embedding dimension | Number of dimensions in an embedding vector |
| Embedding matrix | Trainable matrix containing token embeddings |
| Embedding lookup | Retrieving a vector using a token ID |
| Word2Vec | Neural-network approach for learning word representations |
| CBOW | Predicts a target word from surrounding context |
| Skip-gram | Predicts surrounding context from a target word |
| Negative sampling | Efficient training technique using positive and negative examples |
| Static embedding | Fixed vector for a vocabulary item |
| Contextual embedding | Representation influenced by surrounding context |
| Token embedding | Initial learned vector representing a token |
| Hidden state | Intermediate representation produced by a neural network layer |
| Positional encoding | Mechanism for incorporating sequence-position information |
| Absolute position | Specific position within a sequence |
| Relative position | Distance or direction between two positions |
| Learned positional embedding | Trainable vector associated with a sequence position |
| Sinusoidal encoding | Fixed positional representation based on sine and cosine |
| RoPE | Rotary Position Embedding |
| Query | Attention representation used to retrieve relevant information |
| Key | Attention representation used to determine compatibility with a Query |
| Value | Representation containing information aggregated by attention |
| Rotation matrix | Matrix that rotates a vector by a specified angle |
| Frequency | Rate at which a sinusoidal signal or rotation changes |
| Wavelength | Positional interval required for one complete cycle |
| Position Interpolation | Method that compresses positional indices to extend context |
| NTK-aware scaling | Frequency-dependent RoPE scaling approach |
| Dynamic NTK | RoPE scaling that adapts to sequence length |
| YaRN | Method combining RoPE interpolation strategies and attention scaling |
| LongRoPE | Method using non-uniform positional interpolation for long-context extension |
