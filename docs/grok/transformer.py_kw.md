# grok/transformer.py Keywords

## A

### Attention
**Description**: Mechanism for weighting input elements by relevance
**References**: [transformer.py_docs.md#attentionhead-lines-81-129](transformer.py_docs.md#attentionhead-lines-81-129)

### Autoregressive
**Description**: Predicting next token based only on previous tokens
**References**: [transformer.py_docs.md#causal-masking](transformer.py_docs.md#causal-masking)

## C

### Causal Mask
**Description**: Prevents attention to future positions
**References**: [transformer.py_docs.md#attentionhead-lines-81-129](transformer.py_docs.md#attentionhead-lines-81-129)

## D

### Decoder
**Description**: Stack of transformer decoder blocks
**References**: [transformer.py_docs.md#decoder-lines-239-277](transformer.py_docs.md#decoder-lines-239-277)

### DecoderBlock
**Description**: Single layer with self-attention and feedforward
**References**: [transformer.py_docs.md#decoderblock-lines-201-236](transformer.py_docs.md#decoderblock-lines-201-236)

## E

### Embedding
**Description**: Maps token IDs to continuous vectors
**References**: [transformer.py_docs.md#transformer-lines-280-379](transformer.py_docs.md#transformer-lines-280-379)

## F

### Feed Forward Network
**Description**: Position-wise two-layer MLP
**References**: [transformer.py_docs.md#ffn---feed-forward-network-lines-177-198](transformer.py_docs.md#ffn---feed-forward-network-lines-177-198)

## M

### Multi-Head Attention
**Description**: Parallel attention mechanisms with different projections
**References**: [transformer.py_docs.md#multiheadattention-lines-132-174](transformer.py_docs.md#multiheadattention-lines-132-174)

## P

### Positional Encoding
**Description**: Sinusoidal position embeddings
**References**: [transformer.py_docs.md#positional-encoding-lines-325-339](transformer.py_docs.md#positional-encoding-lines-325-339)

## R

### Residual Connection
**Description**: Skip connections (x + Layer(x))
**References**: [transformer.py_docs.md#decoderblock-lines-201-236](transformer.py_docs.md#decoderblock-lines-201-236)

## S

### Self-Attention
**Description**: Attention mechanism where Q, K, V all come from same input
**References**: [transformer.py_docs.md#decoderblock-lines-201-236](transformer.py_docs.md#decoderblock-lines-201-236)

## T

### Transformer
**Description**: Neural network architecture based on attention mechanisms
**References**: [transformer.py_docs.md#high-level-overview](transformer.py_docs.md#high-level-overview)

## W

### Weight Noise
**Description**: Gaussian noise added to weights during training
**References**: [transformer.py_docs.md#weight-noise-lines-23-25-example](transformer.py_docs.md#weight-noise-lines-23-25-example)

