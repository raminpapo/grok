# grok/data.py Documentation

## File Metadata
- **File Path**: `grok/data.py`
- **File Type**: Python module
- **Lines of Code**: 480
- **Purpose**: Generate and manage algorithmic datasets for grokking experiments
- **Language**: Python 3
- **Dependencies**: torch, numpy, itertools, sympy, mod, blobfile, tqdm

## High-Level Overview

This module implements the data generation pipeline for the grokking experiments. It creates synthetic algorithmic datasets including modular arithmetic, permutation groups, and list operations. The code provides a complete framework for:
1. **Dataset Generation**: Create equations for various algorithmic operations
2. **Tokenization**: Convert equations to/from token sequences
3. **Data Iteration**: Efficient batching and shuffling for training

**Core Classes:**
- **`ArithmeticTokenizer`**: Maps equation strings ↔ token IDs
- **`ArithmeticDataset`**: Stores and manages equation datasets
- **`ArithmeticIterator`**: Provides batched iteration over datasets

## Original Source

```python
# [Full 480-line source code as read from file]
import itertools
import math
import os
import sys
import random

import torch
from torch import Tensor, LongTensor
import numpy as np
from typing import Tuple, List, Dict, Any, Union, Optional
from tqdm import tqdm

from sympy.combinatorics.permutations import Permutation
from mod import Mod

import blobfile as bf


VALID_OPERATORS = {
    "+": "addition",
    "-": "subtraction",
    "*": "muliplication",  # [sic - typo in original]
    "/": "division",
    "**2+": "squarepoly",
    "**3+": "cubepoly",
    "x**2+y**2_mod_97": "quad1",
    "x**2+y**2+x*y_mod_97": "quad2",
    "x**2+y**2+x*y+x_mod_97": "quad3",
    "x**3+x*y_mod_97": "cube1",
    "x**3+x*y**2+y_mod_97": "cube2",
    "(x._value//y)if(y._value%2==1)else(x-y)_mod_97": "mix1",
    "s5": "s5",
    "s5conj": "s5conj",
    "s5aba": "s5aba",
    "+*": "even-addition_odd-multiplication",
    "+-": "even-addition_odd-subtraction",
    "sort": "sort",
    "reverse": "reverse",
    "copy": "copy",
}
EOS_TOKEN = "<|eos|>"
EQ_TOKEN = "="
MODULUS = 97
NUMS = list(range(MODULUS))

DEFAULT_DATA_DIR = "data"
# [Remaining implementation...]
```

## Detailed Walkthrough

### Global Constants (Lines 19-46)

**`VALID_OPERATORS` Dictionary**:
- Maps operator strings to human-readable names
- **Arithmetic**: `+`, `-`, `*`, `/` (modulo 97)
- **Polynomials**: `**2+`, `**3+` (quadratic/cubic)
- **Modular Expressions**: Complex algebraic operations mod 97
- **Permutations**: `s5` (symmetric group S5 operations)
- **Conditional**: `+*`, `+-` (even/odd conditional operations)
- **List Operations**: `sort`, `reverse`, `copy`

**Special Tokens**:
- **`EOS_TOKEN = "<|eos|>"`**: End-of-sequence marker
- **`EQ_TOKEN = "="`**: Separates left-hand side from result
- **`MODULUS = 97`**: Prime modulus for arithmetic (chosen for being prime and manageable size)
- **`NUMS = list(range(97))`**: All possible operands [0, 96]

### Helper Functions

#### `render(operand, join_str="")` (Lines 49-61)
Converts various operand types to string representation:
- **Lists/tuples/arrays**: Joined with `join_str`
- **Permutations**: Array form representation
- **Mod objects**: Extract underlying value
- **Others**: Standard string conversion

#### `create_data_files(data_dir)` (Lines 64-66)
High-level function to generate all data files for an experiment.

### ArithmeticTokenizer Class (Lines 69-132)

**Purpose**: Bidirectional mapping between equation strings and token ID sequences.

**Key Methods**:
1. **`__init__(data_dir)`**: Loads/creates token vocabulary
2. **`encode(obj)`**: String/list → Tensor of token IDs
3. **`decode(tensor)`**: Token IDs → String
4. **`get_tokens()`** (classmethod): Generates complete vocabulary

**Vocabulary Composition**:
```python
tokens = (
    [EOS_TOKEN, EQ_TOKEN]  # Special tokens
    + sorted(VALID_OPERATORS.keys())  # Operators
    + list(map(render, NUMS))  # Numbers 0-96
    + list(map(render, itertools.permutations(range(5))))  # All 120 S5 permutations
)
```
Total vocabulary size: ~2 + 20 + 97 + 120 = ~239 tokens

### ArithmeticDataset Class (Lines 135-387)

**Purpose**: Generate, store, and manage datasets of algorithmic equations.

**Key Methods**:

1. **`splits(train_pct, operator, operand_length)`** (classmethod, lines 138-165)
   - Creates train/validation split
   - **Parameters**:
     - `train_pct`: Percentage for training (e.g., 5, 50)
     - `operator`: Which operation to use
     - `operand_length`: For list operations
   - **Returns**: (train_dataset, val_dataset)

2. **`make_data(operator, operands, shuffle, seed)`** (classmethod, lines 336-359)
   - **Core data generation function**
   - Dispatches to binary or unary operation generators
   - Adds EOS tokens: `<|eos|> equation <|eos|>`
   - Shuffles with fixed seed for reproducibility
   - Supports noise injection for robustness testing

3. **`_make_binary_operation_data(operator, operands)`** (classmethod, lines 200-255)
   - Generates all possible (a, b, c) tuples where `a op b = c`
   - **Examples**:
     - Addition: `(5, 7, 12 mod 97)` → "5 + 7 = 12"
     - S5: Permutation composition
     - Conditional: `(4, 3, 7)` with +* → "4 +* 3 = 7" (4 even → addition)

4. **`_make_unary_operation_data(operator, operands)`** (staticmethod, lines 262-294)
   - For list operations: sort, reverse, copy
   - **Example**: [3, 1, 2] → [1, 2, 3] for sort

**Dataset Size Examples**:
- **Addition mod 97**: 97² = 9,409 equations
- **Division mod 97**: ~9,312 equations (excluding division by zero)
- **S5 operations**: 120² = 14,400 permutation compositions

### ArithmeticIterator Class (Lines 389-480)

**Purpose**: Efficient batched iteration over datasets with shuffling.

**Key Features**:
- **Batch Size Calculation**: Smart defaults based on dataset size
- **Shuffling**: Optional per-epoch shuffling for training
- **Device Management**: Automatically moves batches to GPU/CPU
- **Automatic Reset**: Restarts iteration when dataset exhausted

**Batch Size Logic** (lines 418-441):
```python
if batchsize_hint == -1:  # Entire dataset
    return ds_size
elif batchsize_hint == 0:  # Auto
    return min(512, ceil(ds_size / 2))
elif 0 < batchsize_hint < 1:  # Fraction
    return ceil(ds_size * batchsize_hint)
else:  # Explicit size
    return min(batchsize_hint, ds_size)
```

**Data Format** (line 469-471):
```python
batch = {
    "text": text.to(device),      # Input sequence (without last token)
    "target": target.to(device),  # Target sequence (without first token)
}
```
This shift enables next-token prediction training.

## Key Implementation Details

### Modular Arithmetic (MODULUS = 97)
**Why 97?**
- Prime number (important for algebraic properties)
- Small enough for complete enumeration
- Large enough to be non-trivial
- Used in paper's experiments

### Permutation Groups (S5)
**Symmetric Group S5**:
- All permutations of 5 elements
- 5! = 120 elements
- Three operations implemented:
  1. **`s5`**: Array indexing (composition)
  2. **`s5conj`**: Conjugation (aba⁻¹)
  3. **`s5aba`**: Product aba

### Dynamic Expression Evaluation
Line 246:
```python
expression = operator.split("_mod_")[0]
function = eval(f"lambda x, y: ({expression})")
c = function(a, b)
```
**Security Note**: Uses `eval()` on operator strings. Safe here because operators are from a fixed set, but would be dangerous with user input.

### Noise Injection (Lines 349-356)
Supports adding noisy labels for robustness experiments:
```python
if noise_level > 0:
    random_answer_eqns = rng.choice(data, size=noise_level)
    random_answers = [eq.split(" = ")[1] for eq in random_answer_eqns]
    for i in range(noise_level):
        data[i] = data[i].split(" = ")[0] + " = " + random_answers[i]
```

## Usage Examples

### Create Dataset
```python
from grok.data import ArithmeticDataset

# Create 50/50 train/val split for addition
train_ds, val_ds = ArithmeticDataset.splits(
    train_pct=50,
    operator="+",
    data_dir="./data"
)

print(f"Training equations: {len(train_ds)}")  # ~4,705
print(f"Validation equations: {len(val_ds)}")  # ~4,704
```

### Iterate Over Batches
```python
from grok.data import ArithmeticIterator
import torch

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

iterator = ArithmeticIterator(
    train_ds,
    device=device,
    batchsize_hint=512,
    shuffle=True
)

for batch in iterator:
    text = batch["text"]      # Shape: (batchsize, seq_len-1)
    target = batch["target"]  # Shape: (batchsize, seq_len-1)
    # Train model...
    break  # Just one batch for example
```

### Generate Custom Data
```python
# Generate all division equations
equations = ArithmeticDataset.make_data(
    operator="/",
    shuffle=False,
    seed=42
)
print(equations[0])  # "<|eos|> 0 / 1 = 0 <|eos|>"
```

## Performance Considerations

### Memory Efficiency
- Entire dataset stored in memory as token tensors
- For 9,409 addition equations × ~15 tokens = ~141,135 tokens
- As LongTensor: ~564 KB (very manageable)

### Generation Speed
- S5 dataset generation slowest (120² combinations with complex objects)
- Uses `tqdm` for progress tracking on large datasets
- Could use multiprocessing for very large datasets (commented out, lines 291-292)

### Reproducibility
- Fixed seeds ensure identical datasets across runs
- Shuffling uses `np.random.RandomState(seed=seed)` not global random state

## Related Files
- [grok/training.py](training.py_docs.md) - Uses these datasets for training
- [grok/transformer.py](transformer.py_docs.md) - Model that processes these tokens
- [scripts/make_data.py](../scripts/make_data.py_docs.md) - Script to generate data files
- [scripts/train.py](../scripts/train.py_docs.md) - Main training script

## Testing and Verification

### Equation Correctness
All equations are mathematically correct by construction:
```python
# Verify addition
a, b = 45, 67
c = (a + b) % 97  # = 15
# Equation: "45 + 67 = 15" ✓
```

### Token Consistency
Vocabulary must be consistent across train/test:
- Saved to `tokens.txt` file
- Loaded from file to ensure consistency

### Edge Cases Handled
- **Division by zero**: Excluded (line 223-224)
- **Empty datasets**: Not possible (all operators have ≥1 equation)
- **Very large operand lengths**: Memory-limited only

## Security and Safety Notes

**eval() Usage**: Line 246 uses `eval()` but only on pre-defined operator strings from `VALID_OPERATORS`. Not a security risk in this context.

**Input Validation**: Assumes valid operators from fixed set. Adding user-defined operators would require sanitization.

## Extensibility

### Adding New Operators
1. Add to `VALID_OPERATORS` dict
2. Implement in `_make_binary_operation_data` or `_make_unary_operation_data`
3. Ensure result generation is correct

### Custom Tokenization
Subclass `ArithmeticTokenizer` and override `get_tokens()` for custom vocabularies.

### Larger Moduli
Change `MODULUS` constant, but note dataset size scales quadratically (97² = 9,409; 997² = 994,009).
