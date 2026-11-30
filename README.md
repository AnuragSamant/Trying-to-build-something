# Project Documentation

> ⚠️ This document may contain outdated information and implementation details that have changed over time. It is not guaranteed to be 100% accurate.

---

# Table of Contents

1. Training Workflow
2. Tokenizer Training
3. Tokenization Process
4. Embedding Layer
5. Weight Initialization
6. Sum Layer
7. ReLU Layer

---

# 1. Training Workflow

## Retrain Prompt

```text
Train model again? [Y/N]
```

### If YES

1. Open `data.txt`
2. Add new training data
3. Ask user for iteration count
4. If not specified, use default value:

```python
iterations = 1500
```

### If NO

Load previously trained data from:

```text
training.json
```

---

# 2. Tokenizer Training

## Data Loading

```
data.txt
```

### Steps

1. Read data
2. Split data into words
3. Process every word individually

---

## Word Processing

Example:

```text
Hello
```

becomes

```python
["H", "e", "l", "l", "o", "</w>"]
```

Where:

```text
</w>
```

represents the end of a word.

---

## Building Word Dictionary

Example:

```python
{
    ("H","e","l","l","o","</w>"): 5,
    ("W","o","r","l","d","</w>"): 3
}
```

The dictionary stores:

- Word token tuple
- Frequency count

---

## Building Vocabulary

Create:

```python
vocab = []
```

Add all unique characters.

Insert unknown token:

```python
vocab.insert(0, "<unk>")
```

Example:

```python
[
    "<unk>",
    "H",
    "e",
    "l",
    "o"
]
```

---

# Frequency Calculation

Create:

```python
frequencies = {}
```

For every word:

```python
("H","e")
("e","l")
("l","l")
("l","o")
("o","</w>")
```

Count occurrences.

---

# Pair Selection

Find pair with maximum count.

Example:

```python
("l", "l")
```

Store selected pairs in:

```python
all_merge = []
```

---

# Merge Function

Selected pair:

```python
first = "l"
second = "l"
```

Becomes:

```python
"ll"
```

Example:

```python
("H","e","l","l","o")
```

becomes

```python
("H","e","ll","o")
```

---

## Vocabulary Update

If merged token does not exist:

```python
vocab.append("ll")
```

---

## Training Output

Save:

```python
{
    "vocab": vocab,
    "all_merge": all_merge
}
```

to

```text
training.json
```

---

# 3. Tokenization Process

Load:

```python
vocab
all_merge
```

Rename:

```python
res  = vocab
amer = all_merge
```

---

## Token ID Creation

Create:

```python
deco = {}
```

Example:

```python
{
    "<unk>": 0,
    "H": 1,
    "e": 2,
    "ll": 3
}
```

---

## Encoding User Input

Input:

```text
Hello World
```

Split words:

```python
["Hello", "World"]
```

Apply all merges:

```python
for merge_rule in amer:
    apply_merge()
```

Convert tokens to IDs:

```python
encid = [1,2,3,...]
```

Return:

```python
encid
```

---

# 4. Embedding Layer

Generate embedding matrix.

```python
embedding = []
```

Rows:

```python
len(vocab)
```

Columns:

```python
10
```

Example:

```python
[
 [0.12,0.44,...],
 [0.91,0.21,...]
]
```

---

## User Embedding

For each token ID:

```python
eov[token_id]
```

Store in:

```python
ret_embed
```

Return:

```python
ret_embed
```

---

# 5. Weight Initialization

Create weight matrix.

Example:

```python
10 x 10
```

Initialize using:

```python
random.uniform(-0.5, 0.5)
```

Store in:

```python
initial
```

---

# 6. Sum Layer

Inputs:

```python
eov
initial
```

Computation:

```python
sum += embedding * weight
```

Store output in:

```python
sum_list
```

Return:

```python
sum_list
```

---

# 7. ReLU Layer

Input:

```python
sums
```

Activation:

```python
if value > 0:
    value = value
else:
    value = 0
```

Output:

```python
h_calc
```

---

# Pipeline Overview

```mermaid
flowchart TD

A[Load Data] --> B[Word Processing]
B --> C[Build Vocabulary]
C --> D[Frequency Counting]
D --> E[Pair Selection]
E --> F[Merge Tokens]
F --> G[Save Training JSON]

G --> H[Tokenization]
H --> I[Embedding Layer]
I --> J[Weight Matrix]
J --> K[Sum Layer]
K --> L[ReLU Activation]
```

---
