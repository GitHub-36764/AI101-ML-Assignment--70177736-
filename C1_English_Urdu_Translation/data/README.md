# Task C1 Dataset — OPUS-100 English–Urdu (`en-ur`)

## Source
- **Hugging Face Dataset:** https://huggingface.co/datasets/Helsinki-NLP/opus-100 (config: `en-ur`)
- **Pretrained Comparison Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Size & Shape:** ~753,913 raw training pairs; 2,000 validation pairs; 2,000 test pairs. Following the assignment specification, we apply cleaning filters and train Model 1 on a cleaned 50k–100k training subset.

## Citation
Zhang, B., Williams, P., Titov, I., & Sennrich, R. (2020). *Improving Massively Multilingual Neural Machine Translation and Zero-Shot Translation*. ACL 2020.  
Tiedemann, J. (2012). *Parallel Data, Tools and Interfaces in OPUS*. LREC 2012.

## How to Load
No manual download is required. `C1_notebook.ipynb` downloads and caches the dataset automatically via Hugging Face `datasets`:

```python
from datasets import load_dataset

en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```

> **Git Policy:** Do not commit cached Hugging Face datasets or saved PyTorch checkpoints (`*.pt`, `*.model`, `> 50 MB`) to GitHub. They are excluded via `.gitignore`.
