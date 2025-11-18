# grok/visualization.py Documentation

## File Metadata
- **File Path**: `grok/visualization.py`
- **Lines of Code**: 517
- **Purpose**: Visualization and metric analysis utilities
- **Dependencies**: matplotlib, numpy, torch, csv

## High-Level Overview

Provides functions for loading training metrics, processing results, and generating publication-quality plots for the grokking paper.

**Core Functions**:
- `load_metric_data()`: Load CSV metrics from experiments
- `add_metric_graph()`: Plot training/validation curves
- `add_extremum_graph()`: Plot max/min metrics vs training data percentage
- `add_matshow()`: Visualize attention patterns
- `find_inflections()`: Detect phase transitions in curves

## Key Functions

### `load_metric_data(data_dir, epochs, load_partial_data)` (Lines 63-130)

Loads metrics.csv files from experiment directories.

**Returns**: Dict mapping architecture strings to metrics tensors
```python
{
    "L-2_H-4_D-128": {
        "T": [5, 10, 20, 50],  # train_data_pct values
        "metrics": tensor(5, num_pct_values, epochs)
        # Dimension 0: [lr, train_loss, train_acc, val_loss, val_acc]
    }
}
```

**Data Structure**:
- Metrics indexed by (metric_type, train_pct, epoch)
- Handles missing/incomplete experiments gracefully

### `add_metric_graph(fig, ax, metric, metric_data, ...)` (Lines 247-333)

Plots learning curves for a specific metric.

**Features**:
- Log or linear x/y scales
- Color-coded by training data percentage
- Handles multiple architectures
- Optional inflection point marking

**Example Metrics**:
- train_loss, val_loss
- train_accuracy, val_accuracy
- learning_rate

**Visualization**:
- X-axis: Epochs or update steps
- Y-axis: Metric value
- Color: Training data percentage (gradient)

### `add_extremum_graph(ax, metric, kind, metric_data, ...)` (Lines 386-439)

Plots max or min metric value across training vs. training data percentage.

**Purpose**: Show how final performance depends on data availability.

**Example**: Max validation accuracy vs. % training data
- X-axis: Training data percentage (0-100%)
- Y-axis: Maximum validation accuracy achieved
- Reveals grokking threshold: accuracy jumps at certain data %

### `find_inflections(Y, smoothing_steps)` (Lines 168-188)

Detects inflection points in time series (e.g., when grokking occurs).

**Algorithm**:
1. Apply moving average smoothing
2. Compute derivative (direction of change)
3. Find where derivative changes sign
4. Return indices of local min/max

**Use Case**: Identify grokking transition epoch

### `add_matshow(fig, ax, t, name, ...)` (Lines 487-516)

Visualize 2D tensors (e.g., attention patterns, equation accuracy matrices).

**Features**:
- Colormap visualization
- Axis labels
- Optional colorbar

## Typical Workflow

```python
from grok.visualization import load_metric_data, add_metric_graph
import matplotlib.pyplot as plt

# Load experiment results
data = load_metric_data("logs/addition", epochs=10000)

# Create figure
fig, ax = plt.subplots()

# Plot validation accuracy
add_metric_graph(
    fig, ax,
    metric="val_accuracy",
    metric_data=data,
    scales={"x": "log", "y": "linear"}
)

plt.savefig("grokking_curve.png")
```

## Visualization Types

1. **Loss Curves**: Show overfitting then grokking
2. **Accuracy Curves**: Sudden jump from ~0% to ~100%
3. **Max Accuracy vs Data**: Performance saturation curves
4. **Attention Heatmaps**: Which positions attend to which

## Related Files
- [scripts/create_metric_graphs.py](../scripts/create_metric_graphs.py_docs.md) - Uses these functions
- [scripts/visualize_metrics.py](../scripts/visualize_metrics.py_docs.md) - Generates paper figures

