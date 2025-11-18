# grok/measure.py Documentation

## File Metadata
- **File Path**: `grok/measure.py`
- **File Type**: Python module
- **Lines of Code**: 140
- **Purpose**: Compute sharpness of loss landscapes around model parameters
- **Language**: Python 3
- **Dependencies**: torch, numpy, scipy.optimize, logging

## High-Level Overview

Implements sharpness measurement as defined in Keskar et al. (2016) "On Large-Batch Training for Deep Learning". Sharpness quantifies how "sharp" or "flat" the loss landscape is around a model's parameters - flatter minima often correlate with better generalization.

**Core Functions:**
1. **`get_loss_and_grads()`**: Compute loss and gradients for a parameter vector
2. **`get_weights()`**: Extract weights from model as flat vector
3. **`get_sharpness()`**: Main function to compute sharpness metric

**Formula (Keskar et al. Eq. 4)**:
```
φ = (f_max - f_min) / (1 + f_min) × 100
```
Where f_min is loss at current params, f_max is maximum loss in constrained neighborhood.

## Key Functions

### `get_loss_and_grads(x, model, data_loader)` (Lines 8-46)
**Purpose**: Evaluate loss and gradients at specific parameter vector.

**Parameters**:
- `x`: Parameter vector (numpy array)
- `model`: Neural network model
- `data_loader`: Data to evaluate on

**Returns**: `(mean_loss, mean_grads)` tuple

**Process**:
1. Reshape flat vector `x` into model parameter shapes
2. Load parameters into model
3. Run forward pass on all batches
4. Compute mean loss and gradients across dataset

### `get_weights(model)` (Lines 49-59)
**Purpose**: Flatten all model parameters into single vector.

**Implementation**: Concatenates all parameter tensors using `torch.cat()` and converts to numpy.

### `get_sharpness(data_loader, model, subspace_dim=10, epsilon=1e-3, maxiter=10)` (Lines 62-139)
**Purpose**: Main sharpness computation using constrained optimization.

**Algorithm**:
1. Get current parameters x₀ and loss f(x₀)
2. Define constrained search space: 
   - If `subspace_dim=0`: Full parameter space within ε-ball
   - If `subspace_dim>0`: Random subspace projection (for efficiency)
3. Use L-BFGS-B to find maximum loss f_max in neighborhood
4. Compute sharpness: φ = (f_max - f_min) / (1 + f_min) × 100

**Subspace Projection** (Lines 94-101):
- Projects high-dimensional space onto random `subspace_dim` dimensions
- Enables tractable optimization for large models
- Uses random normalized vectors for projection

**Bounds Construction** (Lines 83-84 or 99-101):
```python
bounds = x₀ ± ε × (|x₀| + 1)
```
Ensures search stays in local neighborhood.

## Usage Example

```python
from grok.measure import get_sharpness
from grok.training import TrainableTransformer

# Assume trained model and dataloader
model = TrainableTransformer(hparams)
train_loader = model.train_dataloader()

# Compute sharpness
phi = get_sharpness(
    data_loader=train_loader,
    model=model,
    subspace_dim=10,  # Search in 10D subspace
    epsilon=1e-3,  # Neighborhood size
    maxiter=10  # Optimization iterations
)

print(f"Sharpness φ = {phi:.2f}")
# Lower values → flatter minima → better generalization (hypothesis)
```

## Mathematical Background

### Sharpness and Generalization
**Hypothesis**: Models that converge to flatter minima generalize better.
- **Sharp minima**: Loss increases rapidly when parameters perturbed
- **Flat minima**: Loss relatively stable under perturbation

### Constrained Optimization
Uses `scipy.optimize.fmin_l_bfgs_b` to solve:
```
max f(x) subject to |x - x₀| ≤ ε
```
Where f(x) is the loss function.

## Performance Considerations

### Subspace Dimensionality
- **subspace_dim=0**: Full parameter space (slow, exact)
- **subspace_dim=10-100**: Tractable for large models (fast, approximate)
- Trade-off between accuracy and computational cost

### Number of Iterations
`maxiter=10` is relatively low - may not find true maximum. Higher values increase accuracy but computation time.

### Memory Usage
Stores gradients for entire dataset - can be memory-intensive for large datasets.

## Related Files
- [scripts/compute_sharpness.py](../scripts/compute_sharpness.py_docs.md) - Script using this module
- [grok/training.py](training.py_docs.md) - Provides TrainableTransformer models

## References
- Keskar et al. (2016): https://arxiv.org/pdf/1609.04836.pdf
- Related implementations:
  - https://gist.github.com/arthurmensch/c55ac413868550f89225a0b9212aa4cd
  - https://github.com/keskarnitish/large-batch-training

