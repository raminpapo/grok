# grok/transformer.py Documentation

## File Metadata
- **File Path**: `grok/transformer.py`
- **Lines of Code**: 380
- **Purpose**: Implement decoder-only Transformer architecture
- **Dependencies**: torch, torch.nn, numpy

## High-Level Overview

Implements a standard decoder-only Transformer model for sequence prediction tasks. Used in grokking experiments to learn algorithmic patterns. Architecture follows "Attention Is All You Need" (Vaswani et al., 2017) with some modifications.

**Key Components**:
1. **Transformer**: Main model class
2. **Decoder**: Stack of decoder blocks
3. **DecoderBlock**: Self-attention + feedforward
4. **MultiHeadAttention**: Parallel attention heads
5. **AttentionHead**: Single attention mechanism
6. **FFN**: Position-wise feed-forward network

## Architecture Details

### Custom Layers (Lines 17-78)
Modified PyTorch layers to support weight noise injection:
- **Linear**: nn.Linear with optional noise
- **LayerNorm**: nn.LayerNorm with optional noise
- **Embedding**: nn.Embedding with optional noise

**Weight Noise** (Lines 23-25 example):
```python
if self.weight_noise > 0 and self.training:
    weight = self.weight + torch.randn_like(self.weight) * self.weight_noise
```
Adds Gaussian noise during training for regularization.

### AttentionHead (Lines 81-129)
Implements scaled dot-product attention for one head.

**Forward Pass**:
1. Project queries, keys, values: Q=Wq(x), K=Wk(x), V=Wv(x)
2. Compute attention scores: A = softmax(QK^T / √d_k)
3. Apply causal mask (prevent attending to future)
4. Weight values: output = AV

**Causal Masking**: Ensures position i can only attend to positions ≤ i (autoregressive property).

### MultiHeadAttention (Lines 132-174)
Runs multiple attention heads in parallel and concatenates results.

**Formula**:
```
MultiHead(Q,K,V) = Concat(head_1, ..., head_h)W^O
where head_i = Attention(QW^Q_i, KW^K_i, VW^V_i)
```

### FFN - Feed-Forward Network (Lines 177-198)
Two-layer MLP applied position-wise:
```python
FFN(x) = activation(xW_1 + b_1)W_2 + b_2
```
**Hidden dimension**: 4 × d_model (standard Transformer ratio)
**Activation**: ReLU or GELU (configurable)

### DecoderBlock (Lines 201-236)
Single Transformer decoder layer with residual connections:
1. Self-attention with residual: x + Attention(x)
2. Layer normalization
3. Feed-forward with residual: x + FFN(x)
4. Layer normalization

**No dropout on attention** (line 229 commented out) - unusual choice, possibly for cleaner grokking dynamics.

### Decoder (Lines 239-277)
Stack of N decoder blocks.

### Transformer (Lines 280-379)
Main model class.

**Components**:
- Token embedding (vocab_size → d_model)
- Positional encoding (sinusoidal, fixed)
- Decoder stack
- Output projection (d_model → vocab_size)

**Positional Encoding** (Lines 325-339):
```python
PE(pos, 2i) = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```
Standard sinusoidal encoding from original Transformer paper.

## Model Configuration

**Default Parameters** (typical for grokking experiments):
- n_layers: 2
- n_heads: 4
- d_model: 128
- dropout: 0.0 (often disabled)
- max_context_len: 50
- vocab_len: ~239
- non_linearity: "relu"

**Parameter Count Example**:
For d_model=128, n_heads=4, n_layers=2, vocab=239:
- Embedding: 239 × 128 = 30,592
- Per layer: ~4 × 128² ≈ 65,536
- Total: ~162K parameters

## Usage Example

```python
from grok.transformer import Transformer
import torch

model = Transformer(
    n_layers=2,
    n_heads=4,
    d_model=128,
    dropout=0.0,
    max_context_len=50,
    vocab_len=239,
    non_linearity="relu"
)

# Forward pass
x = torch.randint(0, 239, (32, 20))  # batch_size=32, seq_len=20
y_hat, attentions, values = model(x, save_activations=False)
# y_hat shape: (32, 20, 239) - logits for each position
```

## Key Design Choices

### Decoder-Only Architecture
No encoder-decoder cross-attention - pure autoregressive model like GPT.

### No Bias Terms
Most linear layers use `bias=False` (lines 89-91, 142, 192, 194, 318). Reduces parameters and may improve training dynamics.

### Fixed Positional Encodings
Sinusoidal encodings are pre-computed and fixed (not learned). Standard choice from original Transformer.

### Activation Saving
Optional `save_activations` parameter allows extracting attention patterns and values for analysis (important for research).

## Related Files
- [grok/training.py](training.py_docs.md) - Wraps this in TrainableTransformer
- [grok/data.py](data.py_docs.md) - Provides tokenized inputs
- [grok/visualization.py](visualization.py_docs.md) - Visualizes attention patterns

## References
- Vaswani et al. (2017): "Attention Is All You Need"
- Architecture follows standard Transformer decoder design

