# Task B3 Dataset — Women's E-Commerce Clothing Reviews

## Source
- **Kaggle Dataset:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- **Expected File:** `Womens Clothing E-Commerce Reviews.csv`
- **Size & Shape:** 23,486 reviews × 10 columns (plus unnamed index column in the CSV)
- **Target:** `Rating` (1–5 stars)

## Citation
Agarap, A. F. / Brooks, N. (`nicapotato`). *Women's E-Commerce Clothing Reviews* [Dataset]. Kaggle. https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews

## How to Download
1. **Via Kaggle CLI** (requires `~/.kaggle/kaggle.json` API token):
   ```bash
   kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p B3_Clothing_Review_Ratings/data/
   ```
2. **Manual Download:**
   - Visit the Kaggle link above, download the archive, and extract `Womens Clothing E-Commerce Reviews.csv` into:
     `B3_Clothing_Review_Ratings/data/Womens Clothing E-Commerce Reviews.csv`
3. **On Kaggle Notebooks:**
   - Click **Add Input** and search for `nicapotato/womens-ecommerce-clothing-reviews`. The notebook automatically checks both `./data/` and `/kaggle/input/`.

> **Leakage Warning:** Never use `Recommended IND` as an input feature; the customer enters it simultaneously with `Rating`.  
> **Git Policy:** Do not commit the CSV file to GitHub (`data/*` except this `README.md` is ignored by `.gitignore`).
