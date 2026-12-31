# Diesel engine fault diagnosis from sensor signals

How well can a classifier distinguish component faults from signal features? This study uses a Haar wavelet transform, singular value decomposition and statistical descriptors. The Python script compares classifiers including random forests, SVMs, k-nearest neighbors and a multilayer perceptron.

## Start with the Python experiment

Use a fresh virtual environment and a **disposable copy** of the repository. The script writes CSV files with the same names as tracked artifacts. Run from the repository root.

```bash
python -m pip install numpy pandas scipy PyWavelets scikit-learn matplotlib seaborn
python "Defect diagnosis of diesel engine components.py"
```

| Stage | What to inspect |
|---|---|
| Input | The script reads `data_60db.csv`. The 0, 15 and 30 dB files are separate inputs. |
| Features | Inspect `combined_feature_vectors.csv` before assigning classes. |
| Labels | Check the row order and per-class counts against the recording records before using `combined_feature_vectors_with_class.csv`. |
| Evaluation | Examine the confusion matrix and class-level metrics alongside overall accuracy. |

The [notebook](Defect%20diagnosis%20of%20diesel%20engine%20components.ipynb) refers to `data.csv`, which is absent from the repository root. Set its input path explicitly and record the selected noise condition.

## Interpreting the comparison

Class labels depend on row order. A random row split can place segments from one recording in both sets. For a generalization study, split by recording or engine before fitting any data-dependent transform and report each noise condition separately.
