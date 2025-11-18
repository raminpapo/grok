# scripts/compute_sharpness.py Documentation

## File Metadata
- **File Path**: `scripts/compute_sharpness.py`
- **Lines of Code**: 17
- **Purpose**: Compute sharpness for saved checkpoints

## Overview
Loads model checkpoints and computes loss landscape sharpness using L-BFGS-B optimization.

## Key Points
- Hardcoded checkpoint paths for specific seed experiments
- Uses `grok.training.compute_sharpness()`
- Saves results to pickle files

## Related Files
- [grok/measure.py](../grok/measure.py_docs.md) - Sharpness computation
- [grok/training.py](../grok/training.py_docs.md) - Model loading
