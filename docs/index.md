# Grok Repository Documentation Index

## Overview
Complete documentation for the OpenAI Grok grokking phenomenon research codebase.

**Repository**: Grok Curve Experiments  
**Paper**: [Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets](https://arxiv.org/abs/2201.02177)  
**Authors**: Alethea Power, Yuri Burda, Harri Edwards, Igor Babuschkin, Vedant Misra  
**License**: MIT  

## Root Files
- [.gitignore](.gitignore_docs.md) - Version control exclusions
- [LICENSE](LICENSE_docs.md) - MIT License
- [README.md](README.md_docs.md) - Project introduction
- [setup.py](setup.py_docs.md) - Package configuration

## Module Directories

### [grok/](grok/index.md)
Core Python package implementing grokking experiments.

**Key Files**:
- [data.py](grok/data.py_docs.md) - Dataset generation
- [transformer.py](grok/transformer.py_docs.md) - Model architecture
- [training.py](grok/training.py_docs.md) - Training infrastructure
- [metrics.py](grok/metrics.py_docs.md) - Generalization measures
- [visualization.py](grok/visualization.py_docs.md) - Plotting utilities
- [measure.py](grok/measure.py_docs.md) - Sharpness computation

### [scripts/](scripts/index.md)
Executable scripts for running experiments.

**Key Files**:
- [train.py](scripts/train.py_docs.md) - Main training script
- [make_data.py](scripts/make_data.py_docs.md) - Data generation
- [compute_sharpness.py](scripts/compute_sharpness.py_docs.md) - Sharpness analysis

### [nbs/](nbs/index.md)
Jupyter notebooks for analysis.

**Key Files**:
- [flatness.ipynb](nbs/flatness.ipynb_docs.md) - Flatness visualization

## Global Documentation
- [Comprehensive Book](comprehensive_book.md) - Complete codebase walkthrough
- [Keywords Index](keywords.md) - A-Z keyword reference
- [Verification Report](verification_report.md) - Link validation and file checksums

## Repository Statistics
- **Total Files**: 18
- **Python Files**: 16
- **Shell Scripts**: 1
- **Notebooks**: 1
- **Documentation Files**: 60+

## Quick Start
1. Read [README.md](README.md_docs.md) for project overview
2. Explore [grok/data.py](grok/data.py_docs.md) to understand datasets
3. Review [grok/transformer.py](grok/transformer.py_docs.md) for model architecture
4. See [grok/training.py](grok/training.py_docs.md) for training loop
5. Run experiments via [scripts/train.py](scripts/train.py_docs.md)
