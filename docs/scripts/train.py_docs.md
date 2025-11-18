# scripts/train.py Documentation

## File Metadata
- **File Path**: `scripts/train.py`
- **Lines of Code**: 15
- **Purpose**: Main entry point for training experiments

## Overview
Simple wrapper script that parses arguments and calls `grok.training.train()`.

## Source
```python
#!/usr/bin/env python

import grok
import os

parser = grok.training.add_args()
parser.set_defaults(logdir=os.environ.get("GROK_LOGDIR", "."))
hparams = parser.parse_args()
hparams.datadir = os.path.abspath(hparams.datadir)
hparams.logdir = os.path.abspath(hparams.logdir)

print(hparams)
print(grok.training.train(hparams))
```

## Usage
```bash
./scripts/train.py --math_operator "+" --train_data_pct 50 --max_steps 100000
```

## Related Files
- [grok/training.py](../grok/training.py_docs.md) - Core training logic
