# scripts/create_metrics_for_epochs.py Documentation

## File Metadata
- **File Path**: `scripts/create_metrics_for_epochs.py`
- **Lines of Code**: 75
- **Purpose**: Batch process metrics calculation for multiple experiments

## Overview
Wrapper script that calls `create_partial_metrics.py` for different epoch ranges.

## Process
1. Divides full epoch range into chunks
2. Calls subprocess for each chunk
3. Aggregates results

## Related Files
- [scripts/create_partial_metrics.py](create_partial_metrics.py_docs.md) - Worker script
