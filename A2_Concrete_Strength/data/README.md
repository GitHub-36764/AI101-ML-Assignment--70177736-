# Task A2 Dataset — Concrete Compressive Strength

## Source
- **UCI Machine Learning Repository (ID 165):** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Size & Shape:** 1,030 samples × 8 numeric inputs; target: compressive strength (MPa, ~2–83)
- **Licence:** CC BY 4.0

## Citation
Yeh, I-Cheng (1998). *Concrete Compressive Strength* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5PK67

## How to Load
`A2_notebook.ipynb` loads the dataset directly via `ucimlrepo`:

```python
from ucimlrepo import fetch_ucirepo

concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```
