# Task C2 Dataset — XSum (Extreme Summarisation)

## Source
- **Hugging Face Dataset:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Size & Shape:** 226,711 BBC articles with one-sentence summaries (`204,045` train / `11,332` val / `11,334` test). We sample `20,000 / 1,000 / 1,000` with `SEED = 42`.

## How to Load
Auto-downloaded by `C2_notebook.ipynb` via `datasets.load_dataset("EdinburghNLP/xsum")`.
