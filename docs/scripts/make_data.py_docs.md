# scripts/make_data.py Documentation

## File Metadata
- **File Path**: `scripts/make_data.py`
- **Lines of Code**: 10
- **Purpose**: Generate tokenizer vocabulary file

## Overview
Creates tokens.txt file containing all vocabulary tokens for the tokenizer.

## Source
```python
#!/usr/bin/env python

from argparse import ArgumentParser
from grok.data import create_data_files, DEFAULT_DATA_DIR

parser = ArgumentParser()
parser.add_argument("-d", "--data_directory", type=str, default=DEFAULT_DATA_DIR)
args = parser.parse_args()
create_data_files(args.data_directory)
```

## Usage
```bash
./scripts/make_data.py -d ./data
```

## Related Files
- [grok/data.py](../grok/data.py_docs.md) - Dataset generation logic
