# grok/training.py Documentation

## File Metadata
- **File Path**: `grok/training.py`
- **Lines of Code**: 1072
- **Purpose**: Training infrastructure for grokking experiments
- **Dependencies**: pytorch_lightning, torch, numpy

## High-Level Overview

Core training module implementing the experimental infrastructure for grokking research. Provides TrainableTransformer class (PyTorch Lightning wrapper) and custom optimizers (CustomAdamW, SAM).

**Key Components**:
1. **TrainableTransformer**: LightningModule for training
2. **CustomAdamW**: Modified AdamW with custom weight decay options
3. **SAM**: Sharpness-Aware Minimization optimizer
4. **train()**: Main training function

## TrainableTransformer Class (Lines 39-666)

PyTorch Lightning module wrapping Transformer for training.

**Initialization** (Lines 44-66):
- Loads datasets via `prepare_data()`
- Creates Transformer model
- Initializes metrics tracking

**Key Methods**:
- `train_dataloader()`, `val_dataloader()`: Data loading
- `_scheduler_lr()`: Learning rate scheduling (warmup + optional cosine annealing)
- `configure_optimizers()`: Sets up CustomAdamW
- `training_step()`: Single training batch forward pass
- `validation_step()`: Single validation batch
- `_step()`: Shared forward logic with loss/accuracy calculation

**Loss Calculation** (Lines 305-314):
Only computes loss on right-hand side of equation (after "=" token):
```python
eq_position = find("=")
y_rhs = y[..., eq_position+1:]
y_hat_rhs = y_hat[..., eq_position+1:]
loss = F.cross_entropy(y_hat_rhs, y_rhs)
```

**Accuracy** (Lines 251-267):
Equation correct only if ALL tokens after "=" match exactly:
```python
row_accuracy = torch.min((y_hat == y), dim=-1).values
```
This all-or-nothing metric is key to observing grokking.

**Learning Rate Schedule** (Lines 190-215):
```python
if step <= warmup_steps:
    lr = (step / warmup_steps) * max_lr
elif anneal_lr:
    lr = min_lr + (max_lr - min_lr) * cos(π * t) / 2
else:
    lr = max_lr
```
Warmup followed by optional cosine annealing.

**Logging Strategy** (Lines 481-520):
- Sparse training logging (exponential spacing: epochs 0, 1, 2, 3, 5, 6, ...)
- Validation every ~2% increase in epoch count
- Reduces logging overhead for very long runs

## CustomAdamW Optimizer (Lines 852-1001)

Modified AdamW with 4 weight decay variants:

1. **to_zero** (standard): θ ← (1 - λη)θ - η·grad
2. **to_init**: Decay toward initialization, not zero
3. **jiggle**: Multiplicative noise
4. **honest**: Add weight decay to gradient (AdamW vs Adam difference)

**Usage**:
```python
optimizer = CustomAdamW(
    params,
    lr=1e-3,
    weight_decay=0.01,
    weight_decay_form="to_zero",  # or "to_init", "jiggle", "honest"
    noise_factor=0.0  # Optional gradient noise
)
```

**Weight Decay to Init** (Lines 938-940, 949-952):
```python
# Store initial params
if group["weight_decay_form"] == "to_init":
    state["init"] = p.detach().clone()
    
# Decay toward init
p.add_((state["init"] - p) * (lr * weight_decay))
```
Hypothesis: Decaying toward init may help grokking by preventing drift.

## SAM Optimizer (Lines 1004-1071)

Implements Sharpness-Aware Minimization (Foret et al., 2020).

**Algorithm**:
1. Compute gradient at current params
2. Perturb params in direction of gradient (ascent)
3. Compute gradient at perturbed params
4. Update using gradient from perturbed location (descent)

**Purpose**: Find flatter minima that generalize better.

## Training Function (Lines 669-753)

Main experiment entry point:
```python
def train(hparams):
    # Setup
    model = TrainableTransformer(hparams)
    torch.save(model, "init.pt")  # Save initialization
    trainer = Trainer(...)
    trainer.fit(model)
    return logdir
```

**Checkpoint Saving** (Lines 602-612):
Saves at powers of 2: epochs 1, 2, 4, 8, 16, 32, 64, 128, ...

## Hyperparameters

**Model** (Lines 87-93):
- n_layers: 2
- n_heads: 4
- d_model: 128
- dropout: 0.0
- max_context_len: 50

**Training** (Lines 102-111):
- train_data_pct: 5 (use only 5% for training)
- max_lr: 1e-3
- weight_decay: 0
- warmup_steps: 10
- max_steps: 100000

**Data** (Lines 95-100):
- math_operator: "+" (or -, *, /, s5, etc.)
- batchsize: 0 (auto-calculate)

## Usage Example

```bash
# From command line
./scripts/train.py --math_operator "+" --train_data_pct 50 --max_steps 100000

# From Python
import grok.training as training
parser = training.add_args()
hparams = parser.parse_args()
logdir = training.train(hparams)
```

## Key Insights for Grokking

1. **Small Training Sets**: train_data_pct=5-50% creates memorization phase
2. **Long Training**: max_steps=100k allows grokking to occur
3. **No Dropout**: Cleaner dynamics to observe phenomenon
4. **All-or-Nothing Accuracy**: Makes transition from 0% to 100% stark
5. **Weight Decay**: Regularization helps reach generalization

## Related Files
- [grok/transformer.py](transformer.py_docs.md) - Model architecture
- [grok/data.py](data.py_docs.md) - Dataset generation
- [scripts/train.py](../scripts/train.py_docs.md) - Training script

## References
- PyTorch Lightning: https://pytorch-lightning.readthedocs.io/
- AdamW: Loshchilov & Hutter (2019)
- SAM: Foret et al. (2020)

