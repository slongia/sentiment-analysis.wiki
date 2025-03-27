# Cosine Similarity in Text Analysis

## Vectors and Cosine Similarity in Text Analysis

In text analysis, documents are often represented as vectors in a high-dimensional space, where each dimension corresponds to a unique word or feature from the vocabulary. The value in each dimension typically indicates how frequently or significantly a word occurs in a document.

## How Vectors Represent Text

Consider two simple documents:

- **Document 1**: "I love artificial intelligence"
- **Document 2**: "I enjoy machine learning"

To convert these documents into vector form, we first identify a vocabulary consisting of all unique words from both documents:

["I", "love", "enjoy", "artificial", "intelligence", "machine", "learning"]


We then represent each document by counting the frequency of each word:

| Word         | Doc 1 | Doc 2 |
|--------------|-------|-------|
| I            | 1     | 1     |
| love         | 1     | 0     |
| enjoy        | 0     | 1     |
| artificial   | 1     | 0     |
| intelligence | 1     | 0     |
| machine      | 0     | 1     |
| learning     | 0     | 1     |

Thus, the document vectors are:

Doc 1 Vector = [1, 1, 0, 1, 1, 0, 0]

Doc 2 Vector = [1, 0, 1, 0, 0, 1, 1]


## Cosine Similarity

Cosine similarity measures how similar two vectors are by calculating the cosine of the angle between them. The formula for cosine similarity is:

```math
\text{Cosine Similarity} = \frac{A \cdot B}{\|A\| \|B\|} = \frac{\sum_{i=1}^{n} A_i B_i}{\sqrt{\sum_{i=1}^{n} A_i^2} \sqrt{\sum_{i=1}^{n} B_i^2}}
```

Where:

A and B are vectors.

A · B is the dot product.

||A|| and ||B|| are magnitudes (Euclidean lengths) of vectors A and B.

## Calculating Cosine Similarity (Example):

Using the vectors we defined earlier:

Doc 1 Vector = [1,1,0,1,1,0,0]

Doc 2 Vector = [1,0,1,0,0,1,1]

Let's compute cosine similarity step-by-step:

Step 1: Dot Product

```math
(1 \times 1) + (1 \times 0) + (0 \times 1) + (1 \times 0) + (1 \times 0) + (0 \times 1) + (0 \times 1) = 1
```