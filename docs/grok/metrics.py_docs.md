# grok/metrics.py Documentation

## File Metadata
- **File Path**: `grok/metrics.py`
- **Lines of Code**: 272
- **Purpose**: Compute generalization complexity measures and bounds
- **Dependencies**: torch, math, copy

## High-Level Overview

Implements various norm-based complexity measures from machine learning theory papers. Used to analyze generalization properties of trained neural networks. Based on work by Neyshabur, Bartlett, Golowich, and others.

## Core Functions

### `compute_measure(model, init_model, measure_func, operator, kwargs, p)` (Lines 13-62)
Computes layer-wise measures and aggregates using specified operator.

**Operators**:
- `"product"`: Product across layers
- `"log_product"`: Sum of logs (numerically stable)
- `"sum"`: Sum across layers
- `"max"`: Maximum across layers
- `"norm"`: L^p norm

### Measure Functions

1. **`norm(module, init_module, p=2, q=2)`** (Lines 65-71)
   - L_pq norm of weight matrix
   - p-norm of incoming weights, q-norm over hidden units

2. **`op_norm(module, init_module, p=float("Inf"))`** (Lines 74-79)
   - Spectral norm (largest singular value when p=Inf)
   - Uses SVD decomposition

3. **`dist(module, init_module, p=2, q=2)`** (Lines 82-95)
   - Distance from initialization
   - Measures how far weights have moved during training

4. **`h_dist(module, init_module, p=2, q=2)`** (Lines 98-105)
   - Hidden unit normalized distance
   - Scales by number of hidden units

### `calculate(trained_model, init_model, device, dataset_size, margin, input_dim)` (Lines 153-271)
Main function computing all measures and generalization bounds.

**Returns**: `(measures, bounds)` dictionaries

**Measures Computed**:
- L_{1,inf} norm
- Frobenius norm
- L_{3,1.5} norm
- Spectral norm
- L_1.5 operator norm
- Trace norm

**Bounds Computed**:
- L1_max Bound (Bartlett-Mendelson 2002)
- Frobenius Bound (Neyshabur 2015)
- L_{3,1.5} Bound (Neyshabur 2015)
- Spec_L_{2,1} Bound (Bartlett 2017)
- Spec_Fro Bound (Neyshabur 2018)

## Mathematical Background

These measures attempt to predict generalization error based on model complexity. Generally, lower complexity measures correlate with better generalization.

**Example Bound**:
```
Generalization Error ≤ α × (Product of Spectral Norms) × (Distance from Init) / √n
```
Where α includes depth and dimension factors, n is dataset size.

## Usage Example

```python
from grok.metrics import calculate
import torch

# Assume trained_model and init_model (model at initialization)
measures, bounds = calculate(
    trained_model=model,
    init_model=initial_model,
    device=torch.device('cuda'),
    dataset_size=9409,
    margin=0.1,
    input_dim=128
)

print(f"Spectral norm: {measures['Spectral norm']:.4f}")
print(f"Frobenius bound: {bounds['Frobenius Bound']:.4f}")
```

## Related Files
- [grok/training.py](training.py_docs.md) - Calls these metrics during training
- Paper references in code comments (lines 7-10, 220-268)

## References
- Neyshabur et al. (2015): https://arxiv.org/pdf/1706.08947.pdf
- Bartlett et al. (2017)
- Golowich et al. (2018): https://arxiv.org/pdf/1712.06541.pdf
