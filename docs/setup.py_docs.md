# setup.py Documentation

## File Metadata
- **File Path**: `setup.py`
- **File Type**: Python package configuration
- **Lines of Code**: 18
- **Purpose**: Define package metadata and dependencies for installation
- **Language**: Python 3
- **Package Manager**: setuptools

## Original Source

```python
from setuptools import find_packages, setup

setup(
    name="grok",
    packages=find_packages(),
    version="0.0.1",
    install_requires=[
        "pytorch_lightning",
        "blobfile",
        "numpy",
        "torch",
        "tqdm",
        "scipy",
        "mod",
        "matplotlib",
    ],
)
```

## High-Level Overview

This `setup.py` file is a minimal setuptools configuration that enables the Grok research codebase to be installed as a Python package. It specifies package metadata, auto-discovers Python modules, and lists all required dependencies.

**Key Functions:**
1. **Package Definition**: Names the package "grok" with version 0.0.1
2. **Module Discovery**: Automatically finds all Python packages in the directory
3. **Dependency Management**: Specifies 8 required external libraries
4. **Installation Interface**: Enables `pip install -e .` as described in README

The file follows a minimal configuration pattern common in research code, omitting many optional fields present in production packages.

## Detailed Walkthrough

### Imports (Line 1)
```python
from setuptools import find_packages, setup
```

- **`setuptools`**: Python packaging library (more features than distutils)
- **`find_packages()`**: Function to automatically discover sub-packages
- **`setup()`**: Main configuration function

### Package Configuration (Lines 3-17)

#### Package Name and Version (Lines 4-6)
```python
name="grok",
packages=find_packages(),
version="0.0.1",
```

- **`name="grok"`**: Package name used for imports (`import grok`)
- **`find_packages()`**: Scans for directories containing `__init__.py`
  - Discovers: `grok/` package automatically
  - Avoids manually listing packages
  - Excludes `scripts/` and `nbs/` (no `__init__.py`)
- **`version="0.0.1"`**: Semantic versioning (MAJOR.MINOR.PATCH)
  - `0.0.1` indicates early development / research code
  - Not intended for production use

#### Dependencies (Lines 7-16)
```python
install_requires=[
    "pytorch_lightning",
    "blobfile",
    "numpy",
    "torch",
    "tqdm",
    "scipy",
    "mod",
    "matplotlib",
],
```

**Each dependency serves specific purposes:**

1. **`pytorch_lightning`**
   - **Purpose**: High-level PyTorch training framework
   - **Usage**: Trainer class in `grok/training.py` (line 19, 731)
   - **Features**: Handles training loops, logging, checkpointing automatically
   - **Version**: Not pinned (will install latest compatible version)

2. **`blobfile`**
   - **Purpose**: Cross-platform file I/O library
   - **Usage**: File operations in `grok/data.py` (line 16)
   - **Benefit**: Consistent API for local and cloud storage
   - **Note**: Relatively uncommon dependency; used for `bf.join()`

3. **`numpy`**
   - **Purpose**: Numerical computing library
   - **Usage**: Throughout codebase for array operations
   - **Core to**: Data generation, metric calculations
   - **Ubiquitous**: Standard in Python scientific computing

4. **`torch`**
   - **Purpose**: PyTorch deep learning framework
   - **Usage**: Core ML framework throughout
   - **Note**: `pytorch_lightning` depends on this, but explicitly listed
   - **Critical**: All model definitions, tensor operations

5. **`tqdm`**
   - **Purpose**: Progress bar library
   - **Usage**: `grok/data.py` line 11, progress tracking in data generation
   - **UX**: Provides visual feedback during long operations
   - **Lightweight**: Minimal overhead

6. **`scipy`**
   - **Purpose**: Scientific computing library
   - **Usage**: `grok/measure.py` line 5, specifically `scipy.optimize`
   - **Function**: Sharpness calculation via L-BFGS-B optimization
   - **Dependencies**: Requires BLAS/LAPACK libraries

7. **`mod`**
   - **Purpose**: Modular arithmetic library
   - **Usage**: `grok/data.py` line 14, for modulo operations
   - **Context**: Algorithmic datasets use modular arithmetic
   - **Note**: Less common library, specific to this research

8. **`matplotlib`**
   - **Purpose**: Plotting and visualization library
   - **Usage**: `grok/visualization.py` throughout
   - **Function**: Generate training curves, attention visualizations
   - **Output**: PNG files for analysis

## Missing Configuration Options

This minimal setup omits many standard setuptools fields:

### Metadata Fields (Not Included)
- **`author`**: Could be "OpenAI" or individual researchers
- **`author_email`**: Contact information
- **`description`**: One-line summary
- **`long_description`**: From README.md
- **`url`**: GitHub repository or paper link
- **`license`**: Should reference "MIT" from LICENSE file
- **`classifiers`**: PyPI metadata (Python versions, topics)
- **`keywords`**: Search terms (e.g., ["deep learning", "grokking"])

### Advanced Options (Not Included)
- **`python_requires`**: Minimum Python version (e.g., ">=3.7")
- **`extras_require`**: Optional dependencies
- **`entry_points`**: Console scripts
- **`package_data`**: Non-Python files to include
- **`zip_safe`**: Whether package can be zipped

**Why omitted?** Research code prioritizes simplicity over comprehensive metadata. The package won't be published to PyPI, so most fields are unnecessary.

## Dependency Analysis

### Version Pinning Philosophy
**No versions specified** - all dependencies use latest compatible versions:
- **Pros**: Easy to install, gets latest features/fixes
- **Cons**: Reproducibility issues, potential breaking changes

**Better practice for reproducibility:**
```python
install_requires=[
    "pytorch_lightning>=1.5.0,<2.0.0",
    "torch>=1.10.0",
    # ...
]
```

### Dependency Graph
```
grok
├── torch (core ML framework)
│   ├── numpy (transitively required)
│   └── [CUDA libraries if GPU]
├── pytorch_lightning (depends on torch)
│   ├── torch
│   └── [tensorboard, other optional]
├── scipy (depends on numpy)
├── matplotlib (depends on numpy)
├── tqdm (standalone)
├── blobfile (standalone)
└── mod (standalone)
```

### Installation Size
Approximate download/install sizes:
- torch: 700+ MB (CPU), 2+ GB (with CUDA)
- pytorch_lightning: ~5 MB (+ dependencies)
- scipy: ~50 MB
- matplotlib: ~30 MB
- Others: <10 MB combined
- **Total**: ~1-3 GB depending on torch configuration

## Installation Workflow

### What Happens During `pip install -e .`

1. **Parse setup.py**: Pip executes this file to get configuration
2. **Resolve Dependencies**: Checks what's already installed
3. **Download Packages**: Fetches missing dependencies from PyPI
4. **Install Dependencies**: Installs in order (satisfying dependency graph)
5. **Editable Install**: Creates `.egg-link` file pointing to source directory
6. **Make Importable**: Adds to Python path via `site-packages`

### Post-Installation State
```python
# Can now import from anywhere:
import grok
from grok.data import ArithmeticDataset
from grok.transformer import Transformer
# etc.
```

### Editable Mode Benefits
- Code changes immediately reflected (no reinstall needed)
- Debugging easier (can modify and re-run)
- Essential for research/development workflow

## Comparison to Production Setup

### Research Setup (Current)
```python
setup(
    name="grok",
    version="0.0.1",
    packages=find_packages(),
    install_requires=[...],
)
```

### Production Setup (Example)
```python
setup(
    name="grok",
    version="1.0.0",
    author="OpenAI Research",
    description="Grokking experiments codebase",
    long_description=open("README.md").read(),
    long_description_content_type="text/markdown",
    url="https://github.com/openai/grok",
    license="MIT",
    packages=find_packages(exclude=["tests", "docs"]),
    python_requires=">=3.7",
    install_requires=[
        "torch>=1.10.0",
        "pytorch-lightning>=1.5.0,<2.0.0",
        # ... with versions
    ],
    extras_require={
        "dev": ["pytest", "black", "flake8"],
        "vis": ["seaborn", "plotly"],
    },
    entry_points={
        "console_scripts": [
            "grok-train=grok.training:main",
        ],
    },
    classifiers=[
        "Development Status :: 3 - Alpha",
        "Intended Audience :: Science/Research",
        "License :: OSI Approved :: MIT License",
        "Programming Language :: Python :: 3.7",
        "Programming Language :: Python :: 3.8",
        "Programming Language :: Python :: 3.9",
    ],
)
```

## Related Files
- [README.md](README.md_docs.md) - References installation with this file
- [grok/__init__.py](grok/__init__.py_docs.md) - Package initialization
- [requirements.txt](#) - MISSING but could complement this file
- All files in `grok/` - The package being configured

## Testing and Verification

### Installation Test
```bash
# Create clean environment
python -m venv test_env
source test_env/bin/activate

# Install and verify
pip install -e .
python -c "import grok; print(grok.__file__)"
python -c "from grok.data import ArithmeticDataset"
```

### Dependency Check
```bash
pip list  # Verify all dependencies installed
pip check  # Verify no dependency conflicts
```

### Expected Warnings
May encounter:
- PyTorch GPU warnings if CUDA not available
- Matplotlib backend warnings on headless systems
- Version compatibility messages (usually safe to ignore)

## Potential Issues

### Common Installation Problems

1. **`mod` Package Not Found**
   - Less common package, may need alternate source
   - Could be typo for `sympy.mod` or similar

2. **PyTorch Installation**
   - Large download, may timeout
   - CUDA version mismatches
   - Solution: Install torch separately first

3. **scipy Compilation**
   - Requires C compilers on some systems
   - Missing BLAS libraries on Linux
   - Solution: Use conda instead of pip

4. **Python Version**
   - No minimum version specified
   - Likely requires Python 3.7+
   - PyTorch has strict version requirements

## Security Considerations

### Dependency Vulnerabilities
- No version pins means could install vulnerable versions
- Should periodically audit: `pip-audit` or `safety check`
- Research code less critical than production, but still important

### Supply Chain
- All dependencies from PyPI (trusted but not immune)
- No hash verification
- Could add `requirements.txt` with hashes for reproducibility

## Best Practices Recommendations

### For Reproducibility
1. Generate `requirements.txt` after installation:
   ```bash
   pip freeze > requirements.txt
   ```

2. Pin major versions at minimum:
   ```python
   "torch>=1.10,<2.0"
   ```

3. Document Python version:
   ```python
   python_requires=">=3.7,<4"
   ```

### For Collaboration
1. Add development dependencies
2. Include testing framework
3. Document system dependencies (CUDA version, etc.)

### For Distribution
1. Complete metadata fields
2. Add license field
3. Include classifiers for discoverability
