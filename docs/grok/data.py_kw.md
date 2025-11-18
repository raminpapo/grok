# grok/data.py Keywords

## A

### Algorithmic Dataset
**Description**: Synthetic datasets of algorithmic operations for grokking experiments
**References**: [data.py_docs.md#high-level-overview](data.py_docs.md#high-level-overview)

### ArithmeticDataset
**Description**: Class for generating and managing equation datasets
**References**: [data.py_docs.md#arithmeticdataset-class-lines-135-387](data.py_docs.md#arithmeticdataset-class-lines-135-387)

### ArithmeticIterator
**Description**: Batched iteration class for training loops
**References**: [data.py_docs.md#arithmeticiterator-class-lines-389-480](data.py_docs.md#arithmeticiterator-class-lines-389-480)

### ArithmeticTokenizer
**Description**: Bidirectional mapping between equations and token IDs
**References**: [data.py_docs.md#arithmetictokenizer-class-lines-69-132](data.py_docs.md#arithmetictokenizer-class-lines-69-132)

## B

### Batch
**Description**: Group of equations processed together in training
**References**: [data.py_docs.md#arithmeticiterator-class-lines-389-480](data.py_docs.md#arithmeticiterator-class-lines-389-480)

### Batchsize
**Description**: Number of examples per training batch
**References**: [data.py_docs.md#batch-size-logic-lines-418-441](data.py_docs.md#batch-size-logic-lines-418-441)

## D

### Dataset
**Description**: Collection of training/validation examples
**References**: [data.py_docs.md#arithmeticdataset-class-lines-135-387](data.py_docs.md#arithmeticdataset-class-lines-135-387)

## E

### Encode
**Description**: Convert equation string to token ID sequence
**References**: [data.py_docs.md#arithmetictokenizer-class-lines-69-132](data.py_docs.md#arithmetictokenizer-class-lines-69-132)

### EOS Token
**Description**: End-of-sequence marker token
**References**: [data.py_docs.md#global-constants-lines-19-46](data.py_docs.md#global-constants-lines-19-46)

### Equations
**Description**: Algorithmic problems in form "a op b = c"
**References**: [data.py_docs.md#high-level-overview](data.py_docs.md#high-level-overview)

## M

### Modular Arithmetic
**Description**: Arithmetic operations modulo 97
**References**: [data.py_docs.md#modular-arithmetic-modulus--97](data.py_docs.md#modular-arithmetic-modulus--97)

### Modulus
**Description**: Prime number 97 used for modular arithmetic
**References**: [data.py_docs.md#global-constants-lines-19-46](data.py_docs.md#global-constants-lines-19-46)

## N

### Noise Injection
**Description**: Adding incorrect labels for robustness testing
**References**: [data.py_docs.md#noise-injection-lines-349-356](data.py_docs.md#noise-injection-lines-349-356)

## O

### Operators
**Description**: Mathematical operations (addition, multiplication, permutations, etc.)
**References**: [data.py_docs.md#valid_operators-dictionary](data.py_docs.md#valid_operators-dictionary)

## P

### Permutations
**Description**: S5 symmetric group operations on 5 elements
**References**: [data.py_docs.md#permutation-groups-s5](data.py_docs.md#permutation-groups-s5)

## S

### S5
**Description**: Symmetric group of permutations on 5 elements (120 permutations)
**References**: [data.py_docs.md#permutation-groups-s5](data.py_docs.md#permutation-groups-s5)

### Shuffle
**Description**: Randomize dataset order for training
**References**: [data.py_docs.md#reproducibility](data.py_docs.md#reproducibility)

### Splits
**Description**: Division of data into training and validation sets
**References**: [data.py_docs.md#create-dataset](data.py_docs.md#create-dataset)

## T

### Token
**Description**: Discrete vocabulary element representing part of equation
**References**: [data.py_docs.md#arithmetictokenizer-class-lines-69-132](data.py_docs.md#arithmetictokenizer-class-lines-69-132)

### Tokenization
**Description**: Converting equations to sequence of token IDs
**References**: [data.py_docs.md#high-level-overview](data.py_docs.md#high-level-overview)

## V

### Vocabulary
**Description**: Complete set of tokens (~239 tokens total)
**References**: [data.py_docs.md#vocabulary-composition](data.py_docs.md#vocabulary-composition)
