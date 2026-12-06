# AI-101 Machine Learning Assignment — Three Data Modalities (All 9 Tasks)

**Course:** Introduction to Artificial Intelligence (AI-101) — Fall 2026  
**Institution:** Department of Intelligent Systems, The University of Lahore  
**Instructor:** Dr. Muhammad Awais  

## Student Information

| Field | Details |
| :--- | :--- |
| **Student Name** | **Usman Zaheer Butt** |
| **Roll Number / SAP ID** | **70177736** |
| **Section** | `[Your Section]` |
| **GitHub Repository** | `https://github.com/<username>/AI101-ML-Assignment-70177736` |
| **Graded Tasks (1 per Pool)** | `A1`, `B3`, `C1` |
| **Bonus Tasks Completed** | `A2`, `A3`, `B1`, `B2`, `C2`, `C3` (All 9 Tasks) |

## All Nine Tasks

| Pool | Task ID | Role | Task Title | Notebook | Report PDF | TeX Source |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **Pool A** | **A1** | Graded | Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [70177736_A1_Report.pdf](A1_Breast_Cancer_Diagnosis/report/70177736_A1_Report.pdf) | [TeX](A1_Breast_Cancer_Diagnosis/report/source/70177736_A1_Report.tex) |
| **Pool A** | **A2** | Bonus | Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177736_A2_Report.pdf](A2_Concrete_Strength/report/70177736_A2_Report.pdf) | [TeX](A2_Concrete_Strength/report/source/70177736_A2_Report.tex) |
| **Pool A** | **A3** | Bonus | Dry Bean Variety Recognition | [A3_notebook.ipynb](A3_Dry_Bean_Varieties/A3_notebook.ipynb) | [70177736_A3_Report.pdf](A3_Dry_Bean_Varieties/report/70177736_A3_Report.pdf) | [TeX](A3_Dry_Bean_Varieties/report/source/70177736_A3_Report.tex) |
| **Pool B** | **B1** | Bonus | Fraudulent Job-Posting Detection | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177736_B1_Report.pdf](B1_Fake_Job_Postings/report/70177736_B1_Report.pdf) | [TeX](B1_Fake_Job_Postings/report/source/70177736_B1_Report.tex) |
| **Pool B** | **B2** | Bonus | Wine Critic-Score Prediction | [B2_notebook.ipynb](B2_Wine_Review_Scores/B2_notebook.ipynb) | [70177736_B2_Report.pdf](B2_Wine_Review_Scores/report/70177736_B2_Report.pdf) | [TeX](B2_Wine_Review_Scores/report/source/70177736_B2_Report.tex) |
| **Pool B** | **B3** | Graded | Clothing Review Star Rating | [B3_notebook.ipynb](B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [70177736_B3_Report.pdf](B3_Clothing_Review_Ratings/report/70177736_B3_Report.pdf) | [TeX](B3_Clothing_Review_Ratings/report/source/70177736_B3_Report.tex) |
| **Pool C** | **C1** | Graded | English-to-Urdu Neural MT | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177736_C1_Report.pdf](C1_English_Urdu_Translation/report/70177736_C1_Report.pdf) | [TeX](C1_English_Urdu_Translation/report/source/70177736_C1_Report.tex) |
| **Pool C** | **C2** | Bonus | Abstractive News Summarisation (XSum) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177736_C2_Report.pdf](C2_News_Summarisation/report/70177736_C2_Report.pdf) | [TeX](C2_News_Summarisation/report/source/70177736_C2_Report.tex) |
| **Pool C** | **C3** | Bonus | Image Captioning (Flickr8k) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177736_C3_Report.pdf](C3_Image_Captioning/report/70177736_C3_Report.pdf) | [TeX](C3_Image_Captioning/report/source/70177736_C3_Report.tex) |

## Environment Setup & How to Run

1. **Create and activate a Python 3.11 virtual environment** (or course `ai-lab` environment):
   ```bash
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1   # Windows PowerShell
   pip install -r requirements.txt
   ```
2. **Datasets:** See each task folder's `data/README.md` for dataset access:
   - `A1`: built-in `sklearn.datasets.load_breast_cancer()`
   - `A2`, `A3`: auto-loaded via `ucimlrepo` (`fetch_ucirepo`)
   - `B1`, `B2`, `B3`, `C3`: Kaggle datasets (download to `<TaskFolder>/data/` or attach on Kaggle)
   - `C1`, `C2`: auto-loaded via Hugging Face `datasets`
3. **Execution:** Run Pool A and Pool B notebooks locally on CPU; run Pool C notebooks (`C1`, `C2`, `C3`) on Google Colab / Kaggle T4 GPU, download executed `.ipynb` files, populate observed outputs into the `.tex` reports, and recompile PDFs.
