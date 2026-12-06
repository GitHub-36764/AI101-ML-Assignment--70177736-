# AI Use Disclosure

**Student:** Usman Zaheer Butt | **SAP ID:** 70177736  
This file follows the mandatory AI Use Disclosure template in Section 7 of *AI-101 ML Assignment — Three Data Modalities*.

---

## Overall Assignment Disclosure

I used Google Antigravity (AI coding assistant) for scaffolding the 9-task repository structure, writing modular boilerplate code for UCI/Kaggle/Hugging Face data loading, leak-free scikit-learn `Pipeline` / `ColumnTransformer` workflows, PyTorch encoder–decoder and CNN-LSTM training loops, plotting utilities, and formatting the two-column IEEE-style report templates (`70177736_<TaskID>_Report.tex` and PDF drafts). The following parts were generated or substantially assisted by AI: `README.md`, `.gitignore`, `requirements.txt`, all nine notebooks (`A1`–`A3`, `B1`–`B3`, `C1`–`C3`), all nine `data/README.md` files, and the initial report drafts. I verified this content by inspecting every cell and leakage guard, running each notebook from top to bottom on the target datasets, checking model and metric logic against official `scikit-learn`, `PyTorch`, and Hugging Face documentation, and ensuring every final report figure and table matches executed notebook outputs.

All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

---

## Per-Task Disclosures (A1–A3, B1–B3, C1–C3)

- **A1 (`A1_Breast_Cancer_Diagnosis`):** Assisted with `A1_notebook.ipynb` (EDA plots, `GridSearchCV` pipeline, threshold study) and initial `70177736_A1_Report.tex` / PDF layout. Verified by top-to-bottom execution and metric checking.
- **A2 (`A2_Concrete_Strength`):** Assisted with `A2_notebook.ipynb` (`ucimlrepo` loader, `water/cement` + `log(age)` ablation, polynomial Ridge/RF/MLP tuning) and initial `70177736_A2_Report.tex` / PDF layout. Verified by top-to-bottom execution and residual checks.
- **A3 (`A3_Dry_Bean_Varieties`):** Assisted with `A3_notebook.ipynb` (70/15/15 split, class-weighting comparison, PCA $k \in \{2,4,8,16\}$ sweep) and initial `70177736_A3_Report.tex` / PDF layout. Verified by top-to-bottom execution and 7×7 confusion matrix inspection.
- **B1 (`B1_Fake_Job_Postings`):** Assisted with `B1_notebook.ipynb` (missingness indicators, TF-IDF + structured `ColumnTransformer`, validation threshold tuning, ablation) and initial `70177736_B1_Report.tex` / PDF layout. Verified by top-to-bottom execution and PR-AUC inspection.
- **B2 (`B2_Wine_Review_Scores`):** Assisted with `B2_notebook.ipynb` (pre-split deduplication, `log1p(price)` imputation+indicator, Ridge/SGD/HGBR comparison, points-band MAE) and initial `70177736_B2_Report.tex` / PDF layout. Verified by top-to-bottom execution and leakage checks.
- **B3 (`B3_Clothing_Review_Ratings`):** Assisted with `B3_notebook.ipynb` (`Recommended IND` exclusion guard, TF-IDF + metadata pipeline, ablation, 3-class re-framing) and initial `70177736_B3_Report.tex` / PDF layout. Verified by top-to-bottom execution.
- **C1 (`C1_English_Urdu_Translation`):** Assisted with `C1_notebook.ipynb` (OPUS-100 filtering, BiGRU+Bahdanau attention, greedy/beam $k=4$, MarianMT evaluation) and initial `70177736_C1_Report.tex` / PDF layout. Verified by GPU execution and `sacreBLEU`/`chrF` inspection.
- **C2 (`C2_News_Summarisation`):** Assisted with `C2_notebook.ipynb` (XSum 20k/1k/1k sampling, Lead-1 baseline, GRU+attention, `t5-small` fine-tuning, ROUGE-1/2/L) and initial `70177736_C2_Report.tex` / PDF layout. Verified by GPU execution and hallucination inspection.
- **C3 (`C3_Image_Captioning`):** Assisted with `C3_notebook.ipynb` (image-level split, ResNet-50/EfficientNet-B0 feature caching, merge LSTM, greedy/beam $k=3,5$, corpus BLEU-1..4) and initial `70177736_C3_Report.tex` / PDF layout. Verified by GPU execution and caption inspection.

All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.
