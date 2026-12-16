# Pima diabetes analysis

Open this folder in JupyterLab and run all cells in `pima_analysis.ipynb`. The notebook reads the workbook from the neighbouring `data` folder and writes the PNGs to `charts`. The charts include eight individual confusion matrices and hatched positive rates by glucose and BMI band. The scores, model settings and feature ranks are in `results_summary.json`.

To run the notebook as a batch, execute this Python snippet from the same folder.

```python
from pathlib import Path

import nbformat
from nbconvert.preprocessors import ExecutePreprocessor

file = Path("pima_analysis.ipynb")
notebook = nbformat.read(file, as_version=4)
runner = ExecutePreprocessor(timeout=900, kernel_name="python3")
runner.preprocess(notebook, {"metadata": {"path": "."}})
nbformat.write(notebook, file)
```

The cleaning step counts text placeholders before masking implausible measurements. Exact copies stay together. Each outer cut has its own reserved curve slice, and the five group folds use the remaining training rows. Balanced Accuracy and ROC AUC are the primary scores for comparing the fitted forests and boosters on each outer test set.
