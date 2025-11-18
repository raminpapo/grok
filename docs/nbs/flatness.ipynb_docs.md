# nbs/flatness.ipynb Documentation

## File Metadata
- **File Path**: `nbs/flatness.ipynb`
- **File Type**: Jupyter Notebook
- **Cells**: 2
- **Purpose**: Analyze and visualize sharpness (phi) values across checkpoints

## Overview
Jupyter notebook for analyzing flatness/sharpness measurements from checkpoint experiments.

## Cell 1: Helper Functions
```python
import os
import pickle
import matplotlib.pyplot as plt

def paired_sort(list1, list2):
    list1, list2 = zip(*sorted(zip(list1, list2)))
    return list1, list2

def plot_phi_by_ckpt():
    nums = []
    flatness = []
    
    for f in sorted(os.listdir("../results/")):
        if "pkl" in f:
            num = int(f.split("-")[1].split(".pkl")[0])
            dat = pickle.load(open(os.path.join("../results/", f), "rb"))
            nums.append(num)
            flatness.append(dat[list(dat.keys())[0]].item())
    
    nums, flatness = paired_sort(nums, flatness)
    plt.plot(nums, flatness)
    plt.xticks(range(len(nums)))
    plt.ylabel("phi")
    plt.xlabel("SD-{n} checkpoint")
    plt.savefig("phi-by-ckpt.png")
```

## Cell 2: Execution
```python
plot_phi_by_ckpt()
```

## Purpose
Visualizes how loss landscape sharpness (φ) changes across different random seed experiments. Lower φ indicates flatter minima.

## Output
Generates `phi-by-ckpt.png` showing sharpness values across checkpoint numbers.

## Related Files
- [scripts/compute_sharpness.py](../scripts/compute_sharpness.py_docs.md) - Generates input pkl files
- [grok/measure.py](../grok/measure.py_docs.md) - Sharpness computation
