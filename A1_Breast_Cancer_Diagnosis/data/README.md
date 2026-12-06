# Task A1 Dataset — Breast Cancer Wisconsin (Diagnostic)

## Source
- **Built-in loader:** `sklearn.datasets.load_breast_cancer(as_frame=True)`
- **UCI Machine Learning Repository (ID 17):** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Licence:** CC BY 4.0 (UCI ML Repository)

## Citation
Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). *Breast Cancer Wisconsin (Diagnostic)* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B

## How to Load
No manual download is required. `A1_notebook.ipynb` loads the dataset directly via `scikit-learn`:

```python
from sklearn.datasets import load_breast_cancer

data = load_breast_cancer(as_frame=True)
df = data.frame
```

Alternatively, using `ucimlrepo`:
```python
from ucimlrepo import fetch_ucirepo

breast_cancer = fetch_ucirepo(id=17)
X = breast_cancer.data.features
y = breast_cancer.data.targets
```

> **Note:** Do not commit raw dataset files to GitHub. `data/*` (except this `README.md`) is ignored by `.gitignore`.
