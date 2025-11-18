# scripts/create_partial_metrics.py Documentation

## File Metadata
- **File Path**: `scripts/create_partial_metrics.py`
- **Lines of Code**: 141
- **Purpose**: Compute metrics for specific epochs from checkpoints

## Overview
Loads model checkpoints at specified epochs and evaluates on test set.

## Key Features
- Exponentially spaced epoch selection
- Saves results as PyTorch tensors (.pt files)
- Handles missing checkpoints gracefully

## Process
1. Load checkpoint at epoch N
2. Evaluate on test set
3. Store loss, accuracy, and activations
4. Save to `activations/activations_{start}_{end}.pt`

## Related Files
- [grok/training.py](../grok/training.py_docs.md) - Model definition
