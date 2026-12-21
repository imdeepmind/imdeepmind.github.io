---
sidebar_position: 1
---

# Tokenization

Before a Large Language Model (LLM) can process text, the text must be converted into a numerical representation that the neural network can understand.

Neural networks operate on numerical data, specifically tensors. They cannot directly process raw text such as sentences, paragraphs, or documents.

**Tokenization** is the process of breaking input text into smaller units called _tokens_, which are subsequently mapped to unique numerical identifiers called _token IDs_.

Consider the following sentence:

```text
Input:
"Transformers are powerful language models."
```

A tokenizer might split this sentence into:

```text
Tokens:
["Transformers", " are", " powerful", " language", " models", "."]
```

Each token is then assigned a unique integer ID:

```text
Token IDs:
[18234, 527, 8932, 1284, 4521, 13]
```

_Note: The token IDs above are illustrative and do not correspond to a specific tokenizer._

The important thing to understand is that tokens are not necessarily complete words. Depending on the tokenizer, a token can represent:

- An entire word.
- A part of a word (subword).
- An individual character.
- A byte or sequence of bytes.
- Punctuation or whitespace.
- Special structural information.

The output of tokenization is a sequence of discrete tokens, which can subsequently be converted into numerical representations through an embedding layer.

## Why Do We Need Tokenization?

There are three fundamental reasons why tokenization is necessary:

1. **Numerical representation:** Neural networks require numerical inputs rather than raw text.
2. **Vocabulary management:** A tokenizer provides a manageable vocabulary of reusable text units instead of requiring a separate entry for every possible word.
3. **Computational efficiency:** Tokenization determines the number of tokens in an input sequence, which directly influences Transformer computational requirements.

The third reason is particularly important.

Transformers process sequences of tokens. The number of tokens in a sequence determines the amount of computation required by the self-attention mechanism.

For standard full self-attention, the computational complexity with respect to sequence length is:

$$
O(n^2 \cdot d)
$$

Where:

- $n$ = Number of tokens in the input sequence.
- $d$ = Hidden dimension of the Transformer.

Consider two tokenization strategies for the same sentence:

```text
Sentence:
"Transformers are powerful."
```

| Tokenization strategy | Number of tokens |
| --------------------- | ---------------- |
| Word-level            | 3                |
| Character-level       | 26               |
| Subword-level         | 4–6              |

The exact number depends on the tokenizer.

Character-level tokenization creates considerably longer sequences than word-level tokenization.

Since self-attention compares tokens against other tokens, increasing the sequence length increases computational and memory requirements.

Therefore, tokenization is not simply about splitting text. It is also about finding an efficient representation of language.

## Different Tokenization Strategies

There are three fundamental approaches to tokenization:

1. Word-level tokenization.
2. Character-level tokenization.
3. Subword-level tokenization.

Each approach makes a different trade-off between vocabulary size, sequence length, and the ability to represent previously unseen words.

### Word-Level Tokenization

In word-level tokenization, input text is split into individual words.

For example:

```text
Input:
"Transformers are powerful language models."

Tokens:
["Transformers", "are", "powerful", "language", "models", "."]
```

Each distinct word gets its own entry in the vocabulary.

**How does it work?**

1. Split the input text using spaces and punctuation rules.
2. Collect unique words from the training corpus.
3. Build a vocabulary containing those words.
4. Assign a unique integer ID to each vocabulary entry.

For example:

| Word         | Token ID |
| ------------ | -------- |
| Transformers | 101      |
| are          | 102      |
| powerful     | 103      |
| language     | 104      |
| models       | 105      |

#### Problem: Vocabulary Explosion

Consider the following words:

```text
play
playing
played
player
playful
```

A word-level tokenizer treats all five as separate vocabulary entries.

It does not inherently understand that they share the same root.

The vocabulary can become extremely large when we account for:

- Different word forms and inflections.
- Multiple languages.
- Names and uncommon words.
- Technical terminology.
- Misspellings and newly created words.

#### Problem: Out-of-Vocabulary (OOV) Words

Suppose the tokenizer was trained with the following vocabulary:

```text
["play", "playing", "played"]
```

Now it encounters:

```text
"playfully"
```

If this word does not exist in the vocabulary, the tokenizer cannot represent it as a known word.

A traditional solution is to replace unknown words with a special `[UNK]` token.

However, this loses information about the original word.

This is one of the major limitations of word-level tokenization.

### Character-Level Tokenization

Character-level tokenization takes the opposite approach.

Instead of splitting text into words, it splits text into individual characters.

For example:

```text
Input:
"Hello World"

Tokens:
["H", "e", "l", "l", "o", " ", "W", "o", "r", "l", "d"]
```

#### Advantages

1. Very small vocabulary.
2. Almost no out-of-vocabulary problem, provided the character set is covered.
3. Can represent previously unseen words.
4. Naturally handles new word combinations and many spelling variations.

For example, even if the tokenizer has never encountered the word `unbelievable`, it can still represent it using individual characters.

#### Disadvantages

1. Much longer token sequences.
2. Higher computational cost for Transformers.
3. Individual characters carry less semantic information than complete words or meaningful subwords.
4. The model must learn meaningful word patterns from sequences of individual characters.

Consider:

```text
"Transformers"
```

A word-level tokenizer might represent this as one token, whereas a character-level tokenizer requires twelve character positions.

This makes character-level tokenization inefficient for many language-model applications.

### Subword-Level Tokenization

Subword tokenization attempts to solve the problems associated with both word-level and character-level tokenization.

Instead of treating every word as an independent unit or splitting everything into individual characters, it breaks words into smaller, reusable pieces.

For example:

```text
Input:
"playing"

Possible tokens:
["play", "ing"]
```

Another example:

```text
Input:
"unbelievable"

Possible tokens:
["un", "believ", "able"]
```

These are illustrative decompositions. Actual boundaries depend on the tokenizer.

The idea is to identify frequently occurring character sequences and reuse them across different words.

For example:

```text
play
playing
played
player
```

A subword tokenizer can reuse the token `play` across all these words.

This provides several advantages:

- Smaller vocabulary than word-level tokenization.
- Shorter sequences than character-level tokenization.
- Better handling of previously unseen words.
- Reuse of common word fragments.
- Ability to represent rare words through combinations of smaller units.

**Key takeaway:** Subword tokenization provides a practical middle ground between vocabulary size and sequence length. This is why it is widely used in modern language models.

| Property                       | Word-level     | Character-level              | Subword-level |
| ------------------------------ | -------------- | ---------------------------- | ------------- |
| Vocabulary size                | Large          | Small                        | Moderate      |
| Sequence length                | Short          | Long                         | Moderate      |
| OOV handling                   | Poor           | Strong                       | Strong        |
| Semantic information per token | Generally high | Generally low                | Variable      |
| Modern LLM usage               | Uncommon       | Uncommon as primary approach | Widely used   |

## Byte Pair Encoding (BPE)

Now that we understand why subword tokenization is useful, let's understand how we actually create a subword vocabulary.

One of the widely used approaches is **Byte Pair Encoding (BPE)**.

BPE originated as a data-compression algorithm. It was later adapted for Natural Language Processing (NLP) to construct subword vocabularies.

The fundamental idea behind BPE is:

> Repeatedly identify the most frequent adjacent pair of symbols and merge them into a new symbol.

Let's understand this with an example.

### Initial Vocabulary

Suppose our training corpus contains these words:

```text
low
lower
newest
widest
```

Initially, we represent every word as individual characters.

For simplicity, let's append an end-of-word marker `</w>`.

```text
low     → l o w </w>
lower   → l o w e r </w>
newest  → n e w e s t </w>
widest  → w i d e s t </w>
```

At this point, our vocabulary consists of individual characters and the end-of-word marker.

### Count Adjacent Pairs

Next, we examine the corpus and count how frequently adjacent symbols occur.

For example:

```text
low:
l-o, o-w

lower:
l-o, o-w, w-e, e-r

newest:
n-e, e-w, w-e, e-s, s-t

widest:
w-i, i-d, d-e, e-s, s-t
```

We identify the most frequently occurring adjacent pair.

In this example:

| Pair        | Frequency |
| ----------- | --------- |
| l + o       | 2         |
| o + w       | 2         |
| w + e       | 2         |
| e + s       | 2         |
| s + t       | 2         |
| Other pairs | 1         |

There is a tie. Any of the most frequent pairs can be selected according to the implementation's tie-breaking rule.

Let's choose `e + s`.

### Merge the Most Frequent Pair

We merge `e + s` into a new symbol `es`.

Our vocabulary now contains the new subword token `es`.

The corpus becomes:

```text
low:
l o w </w>

lower:
l o w e r </w>

newest:
n e w es t </w>

widest:
w i d es t </w>
```

We repeat this process.

Suppose we next merge `es` and `t`:

```text
newest → n e w est </w>
widest → w i d est </w>
```

Then we continue identifying frequent adjacent pairs and merging them until we reach our desired vocabulary size or merge count.

Eventually, frequent sequences can become larger subword units.

### BPE Training Process

The complete process can be represented as follows:

<div style={{textAlign: 'center'}}>

```mermaid
flowchart TD
    A["Training Corpus"] --> B["Split words into individual symbols"]
    B --> C["Count adjacent symbol pairs"]
    C --> D["Find most frequent pair"]
    D --> E["Merge pair into a new symbol"]
    E --> F{"Vocabulary / merge limit reached?"}
    F -->|No| C
    F -->|Yes| G["Save vocabulary and merge rules"]
```

</div>

The final vocabulary contains a mixture of:

- Individual characters or bytes.
- Frequently occurring character sequences.
- Common subwords.
- Frequently occurring complete words.

For example, a learned vocabulary might contain:

```text
["play", "ing", "ed", "un", "happy"]
```

Then:

```text
playing → ["play", "ing"]
played  → ["play", "ed"]
unhappy → ["un", "happy"]
```

**Important:** The exact tokens depend on the training corpus, vocabulary size, and merge rules. BPE does not understand linguistic roots in the way a human does; it learns statistically frequent combinations.

### BPE During Inference

There are two distinct stages in the lifecycle of a BPE tokenizer.

#### Stage 1: Training the Tokenizer

1. Collect a representative text corpus.
2. Initialize the vocabulary using individual symbols.
3. Count adjacent symbol pairs.
4. Merge frequent pairs iteratively.
5. Save the resulting vocabulary and merge rules.

#### Stage 2: Using the Tokenizer

When a user provides new text:

1. Apply the tokenizer's initial text or byte processing.
2. Apply the learned merge rules in their prescribed order.
3. Produce a sequence of tokens.
4. Look up the corresponding token IDs.

The tokenizer does not learn new merge rules every time a user submits text. It uses the vocabulary and rules established during tokenizer training.

### Byte-Level BPE

Modern tokenizers often use byte-level BPE rather than directly starting with Unicode characters.

In byte-level BPE, text is first represented as a sequence of bytes, and BPE merges adjacent byte sequences.

For example, UTF-8 represents English characters and many other characters using bytes.

The initial vocabulary can cover all 256 possible byte values.

This provides an important advantage: arbitrary text can be represented without requiring a dedicated unknown token for every previously unseen character.

Byte-level BPE is used by models such as GPT-2.

It is important to distinguish between traditional character-level BPE and byte-level BPE. Their initial symbol representations are different, even though both use the same fundamental merging principle.

## Token IDs — Converting Tokens into Numbers

We now understand how text is broken into tokens. However, neural networks still cannot directly process a list of text strings. We need to convert each token into a numerical representation. This is done using **token IDs**.

Every token in the tokenizer's vocabulary is assigned a unique integer. For example, imagine the following vocabulary:

| Token    | Token ID |
| -------- | -------- |
| The      | 101      |
| cat      | 102      |
| is       | 103      |
| sleeping | 104      |
| .        | 105      |
| dog      | 106      |

Consider this sentence:

```text
"The cat is sleeping."
```

After tokenization:

```text
["The", "cat", "is", "sleeping", "."]
```

After converting tokens into IDs:

```text
[101, 102, 103, 104, 105]
```

This numerical sequence is what gets passed to the embedding layer.

### What Exactly Is a Token ID?

A token ID is simply an index pointing to a particular entry in the tokenizer's vocabulary.

It is important to understand that:

- Token IDs are not embeddings.
- Token IDs do not inherently represent semantic meaning.
- A higher token ID does not mean a token is more important.
- The IDs are identifiers, not numerical measurements.

For example, token ID `102` being numerically close to token ID `103` does not mean their corresponding words have similar meanings.

The model uses these IDs to retrieve learned vector representations from an embedding table.

## Special Tokens

So far, we have discussed tokens representing ordinary text. However, language models also need tokens that communicate structural information. These are called **special tokens**. Unlike ordinary text tokens, special tokens have specific meanings within a model's input and output format.

Some commonly encountered examples are:

| Special token | Meaning               | Purpose                                                                             |
| ------------- | --------------------- | ----------------------------------------------------------------------------------- |
| `[UNK]`       | Unknown               | Represents an unrecognized token when the tokenizer uses an unknown-token fallback. |
| `[BOS]`       | Beginning of Sequence | Marks the beginning of a sequence.                                                  |
| `[EOS]`       | End of Sequence       | Marks the end of a sequence.                                                        |
| `[PAD]`       | Padding               | Fills unused positions to make sequences the same length.                           |

The exact spelling and availability of these tokens depend on the model and tokenizer.

### Unknown Token — UNK

Suppose a word-level tokenizer encounters a word that does not exist in its vocabulary. It may replace that word with `[UNK]`.

Example:

```text
Input:
"The cat is sleeping."

Tokens:
["The", "cat", "is", "[UNK]", "."]
```

This indicates that the tokenizer could not represent the unknown word. Modern byte-level and byte-fallback tokenizers can represent arbitrary text without necessarily requiring an `[UNK]` token.

### Beginning of Sequence — BOS

BOS indicates the beginning of a sequence.

For example:

```text
[BOS] The cat is sleeping.
```

It can be used to indicate the starting point for sequence generation, depending on the model architecture and training setup.

### End of Sequence — EOS

EOS indicates that a sequence has ended.

For example:

```text
The cat is sleeping. [EOS]
```

During autoregressive generation, a model can generate tokens until it produces an EOS token or encounters another configured stopping condition.

### Padding — PAD

Consider two sentences:

```text
Sentence 1: The cat is sleeping.
Sentence 2: The dog runs.
```

Their token sequences have different lengths. However, neural networks often process multiple sequences together in batches. To make their dimensions consistent, shorter sequences can be padded.

For example:

```text
Sentence 1:
[101, 102, 103, 104, 105]

Sentence 2:
[101, 106, 107, 0, 0]
```

Here, `0` is assumed to represent the padding token ID. The padding positions are generally excluded from relevant attention computations using an attention mask.

**Important:** Padding is a batching convenience, not part of the original sentence.

### Other Special Tokens

Modern LLMs may use additional special tokens to represent structural information.

For example, some model families use special tokens to distinguish:

- User messages.
- Assistant messages.
- Tool calls.
- Tool responses.
- Message boundaries.
- Channels such as analysis and final responses.

These tokens are particularly important in chat-based LLMs because a conversation is not simply a concatenation of ordinary sentences. The model needs to understand who is speaking and how different messages relate to one another. The exact special-token format is model-specific.

## Vocabulary Size in Modern LLMs

An important design decision when building a tokenizer is determining its vocabulary size. Vocabulary size refers to the total number of distinct tokens that the tokenizer knows.

For example:

```text
Vocabulary size = 50,000
```

This means the tokenizer has 50,000 distinct token entries, including any special tokens counted in that vocabulary. The vocabulary size creates an important trade-off.

### Smaller Vocabulary

Advantages:

- Smaller embedding table.
- Smaller output vocabulary projection.
- More compositional representations.

Disadvantages:

- Longer token sequences.
- More Transformer computation.
- Potentially higher inference costs.

### Larger Vocabulary

Advantages:

- Frequently occurring words can be represented using fewer tokens.
- Shorter sequences.
- Potentially lower attention computation.

Disadvantages:

- Larger embedding and output projection matrices.
- More vocabulary entries to learn.
- Less vocabulary capacity available for each language when supporting many languages under a fixed vocabulary budget.

### Vocabulary Size and Embedding Parameters

Vocabulary size also directly influences the number of parameters in the embedding layer.

Suppose we have:

- Vocabulary size = 50,000.
- Embedding dimension = 768.

The embedding matrix has the following dimensions:

$$
W_E \in \mathbb{R}^{50000 \times 768}
$$

The total number of parameters is:

$$
50,000 \times 768 = 38,400,000
$$

That means the embedding matrix alone contains 38.4 million parameters. Increasing vocabulary size increases the number of parameters required by the embedding matrix. This is another reason why vocabulary size is an important architectural decision.

## Multilingual Tokenization

Modern LLMs are trained on text from many different languages.

A single tokenizer may need to support:

- English.
- Hindi.
- Bengali.
- Chinese.
- Japanese.
- Arabic.
- Spanish.
- And many more.

This introduces an interesting challenge.

Suppose we have a fixed vocabulary budget of 100,000 tokens. The tokenizer must allocate vocabulary entries across all supported languages. English may have many frequent sequences represented by individual tokens, while less-represented languages may require more subword pieces to represent the same amount of text.

For example, a sentence in English might require 10 tokens, while its translation into another language might require 20 or more tokens.

This is not necessarily because the second language contains more information. It can simply be a consequence of how the tokenizer's vocabulary was learned.

**Why does this matter?**

More tokens mean:

1. Longer input sequences.
2. More attention computation.
3. Higher memory requirements.
4. Potentially higher inference costs.

Therefore, multilingual tokenizer design is an important consideration when building LLMs. A tokenizer's efficiency across languages is often measured using metrics such as bytes per token or characters per token. A tokenizer that requires significantly more tokens to represent one language can make that language more expensive to process.

## Complete Tokenization Pipeline

Let's put everything together.

Consider the following input:

```text
"Transformers are powerful."
```

The complete process looks like this:

<div style={{textAlign: 'center'}}>

```mermaid
flowchart TD
    A["Raw Text: Transformers are powerful."] --> B["Tokenizer"]
    B --> C["Text Preprocessing"]
    C --> D["Tokenization: Split into subword tokens"]
    D --> E["Token ID Conversion"]
    E --> F["Token ID Sequence: [18234, 527, 8932, 13]"]
    F --> G["Embedding Lookup"]
    G --> H["Learned Token Embeddings"]
    H --> I["Add Positional Information"]
    I --> J["Transformer Layers"]
```

</div>

One important distinction:

**Tokenization and embedding are two different operations.**

- Tokenization converts text into discrete tokens.
- Token ID conversion assigns numerical identifiers to those tokens.
- Embedding lookup converts those identifiers into dense numerical vectors.

The embedding vectors are learned during model training. Token IDs themselves are not learned semantic representations.

## Important Takeaways

1. Tokenization converts raw text into discrete units called tokens.
2. Tokens can represent complete words, subwords, characters, bytes, or special structural markers.
3. Word-level tokenization suffers from vocabulary explosion and out-of-vocabulary problems.
4. Character-level tokenization avoids most OOV problems but produces long sequences.
5. Subword tokenization balances vocabulary size and sequence length.
6. BPE constructs a vocabulary by repeatedly merging frequent adjacent symbols.
7. Byte-level BPE operates on bytes rather than directly on Unicode characters.
8. Every vocabulary token has an associated integer token ID.
9. Token IDs are identifiers, not semantic vectors.
10. Special tokens provide structural information to language models.
11. Vocabulary size influences embedding parameters and output projection size.
12. Tokenization affects Transformer computational requirements, particularly through sequence length.
13. Multilingual tokenization introduces additional vocabulary allocation and efficiency challenges.
