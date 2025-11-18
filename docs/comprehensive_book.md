# Grok Repository Comprehensive Book

## Table of Contents
1. Introduction
2. Repository Structure
3. Core Modules
4. Scripts
5. Analysis Notebooks
6. Appendix

## 1. Introduction

This comprehensive book documents the complete OpenAI Grok research codebase for the paper "Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets".

### The Grokking Phenomenon

Grokking refers to a delayed generalization behavior where neural networks suddenly transition from memorization to true understanding after extended training, long after traditional overfitting would occur.

### Repository Purpose

This codebase provides:
- Dataset generation for algorithmic tasks (modular arithmetic, permutations)
- Transformer model implementation
- Training infrastructure supporting very long runs (100k+ steps)
- Metrics and visualization for analyzing grokking dynamics

## 2. Repository Structure

```
grok/
├── .gitignore          # Version control exclusions
├── LICENSE             # MIT License
├── README.md           # Quick start guide
├── setup.py            # Package configuration
├── grok/               # Core Python package
│   ├── __init__.py
│   ├── data.py        # Dataset generation (480 lines)
│   ├── measure.py     # Sharpness measurement (140 lines)
│   ├── metrics.py     # Generalization metrics (272 lines)
│   ├── training.py    # Training infrastructure (1072 lines)
│   ├── transformer.py # Model architecture (380 lines)
│   └── visualization.py # Plotting utilities (517 lines)
├── scripts/            # Executable scripts
│   ├── train.py       # Main training script
│   ├── make_data.py   # Data file generation
│   └── [6 more scripts]
└── nbs/                # Jupyter notebooks
    └── flatness.ipynb  # Flatness visualization
```

## 3. Core Modules

### 3.1 grok/data.py - Dataset Generation

Generates synthetic algorithmic datasets for grokking experiments.

**Key Classes**:
- `ArithmeticTokenizer`: Bidirectional equation ↔ token mapping
- `ArithmeticDataset`: Dataset creation and management
- `ArithmeticIterator`: Batched iteration for training

**Supported Operations**:
- Modular arithmetic (+, -, *, / mod 97)
- Polynomial operations
- Symmetric group S5 permutations
- Conditional operations
- List operations (sort, reverse, copy)

**Dataset Characteristics**:
- Complete enumeration: all possible (a, b, c) where a op b = c
- Addition mod 97: 97² = 9,409 equations
- Small training fractions (5-50%) to induce grokking
- Tokenized representation for transformer input

### 3.2 grok/transformer.py - Model Architecture

Decoder-only Transformer for sequence prediction.

**Architecture**:
```
Input Tokens
  ↓ Embedding (vocab → d_model)
  ↓ Positional Encoding (sinusoidal)
  ↓ Decoder Block 1
  ↓ Decoder Block 2
  ↓ ...
  ↓ Output Projection (d_model → vocab)
Output Logits
```

**Decoder Block**:
- Multi-head self-attention (4 heads typical)
- Position-wise feed-forward (d_model × 4 hidden)
- Layer normalization
- Residual connections

**Default Configuration**:
- Layers: 2
- Heads: 4
- d_model: 128
- Parameters: ~162K

### 3.3 grok/training.py - Training Infrastructure

PyTorch Lightning-based training with custom optimizers.

**TrainableTransformer**: Main training class
- Handles data loading
- Implements training/validation loops
- Logs metrics (loss, accuracy, learning rate)
- Saves checkpoints at powers of 2

**CustomAdamW Optimizer**:
Four weight decay variants:
1. `to_zero`: Standard L2 decay
2. `to_init`: Decay toward initialization (hypothesis: aids grokking)
3. `jiggle`: Multiplicative noise
4. `honest`: True AdamW formulation

**Learning Rate Schedule**:
- Warmup: Linear increase to max_lr
- Optional cosine annealing
- Typical: lr=1e-3, warmup=10 steps

**Key Hyperparameters**:
- train_data_pct: 5-50% (small for grokking)
- max_steps: 100,000 (long training essential)
- batchsize: Auto-calculated
- weight_decay: 0-1 (regularization)

### 3.4 grok/metrics.py - Generalization Measures

Implements complexity measures from learning theory.

**Measures Computed**:
- Frobenius norm of weights
- Spectral norm (largest singular value)
- Trace norm (sum of singular values)
- Distance from initialization
- Various L_pq norms

**Generalization Bounds**:
Based on papers by Neyshabur, Bartlett, et al.

Formula example:
```
Gen. Error ≤ α × ∏(Spectral Norms) × Distance / √n
```

Lower complexity correlates with better generalization.

### 3.5 grok/measure.py - Sharpness

Computes loss landscape sharpness (Keskar et al. 2016).

**Sharpness φ**:
```
φ = (f_max - f_min) / (1 + f_min) × 100
```

Where:
- f_min: Loss at current parameters
- f_max: Maximum loss in ε-neighborhood

**Method**: L-BFGS-B constrained optimization

**Hypothesis**: Flatter minima (lower φ) generalize better.

### 3.6 grok/visualization.py - Plotting

Generate publication-quality plots.

**Visualization Types**:
- Training/validation loss curves
- Accuracy over time
- Performance vs. training data percentage
- Attention heatmaps
- Inflection point detection

## 4. Scripts

### 4.1 scripts/train.py

Main entry point for experiments.

**Usage**:
```bash
./scripts/train.py --math_operator "+" --train_data_pct 50 --max_steps 100000
```

### 4.2 Other Scripts

- `make_data.py`: Generate tokenizer vocabulary
- `compute_sharpness.py`: Calculate landscape sharpness
- `create_metric_graphs.py`: Generate paper figures
- `create_partial_metrics.py`: Evaluate checkpoints

## 5. Analysis Notebooks

### nbs/flatness.ipynb

Visualizes sharpness across different random seed experiments.

**Output**: `phi-by-ckpt.png` showing φ values

## 6. Appendix

### Installation

```bash
pip install -e .
./scripts/train.py
```

### Dependencies

- PyTorch & PyTorch Lightning
- NumPy, SciPy
- Matplotlib
- blobfile, tqdm, mod

### Reproducibility

- Fixed random seeds
- Deterministic data generation
- Checkpoint saving for analysis

### Paper Reference

Power, A., Burda, Y., Edwards, H., Babuschkin, I., & Misra, V. (2022). Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets. arXiv:2201.02177

---

**Generated**: 2025-11-18  
**Generator Version**: 1.0.0  
**Repository**: https://github.com/openai/grok
