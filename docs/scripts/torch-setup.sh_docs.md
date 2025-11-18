# scripts/torch-setup.sh Documentation

## File Metadata
- **File Path**: `scripts/torch-setup.sh`
- **Lines of Code**: 23
- **Purpose**: Build PyTorch from source with MAGMA support

## Overview
Bash script for compiling PyTorch with GPU acceleration support.

## Process
1. Install conda dependencies
2. Install MAGMA (matrix algebra on GPU)
3. Clone PyTorch repository
4. Build from source

## Usage
```bash
./scripts/torch-setup.sh
```

## Notes
- Requires conda environment
- Compiles for CUDA 11.0
- May take hours to complete
