![Basic Data Exploration & Cleaning using Pandas](images/banner.png)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Project-Complete-2E7D32)

# Data Cleaning Project — Shopping Dataset

Basic data exploration and cleaning using **Pandas** on a retail shopping dataset. The workflow lives in `notebook/data_cleaning.ipynb` and produces a cleaned CSV at `output/shopping_data_cleaned.csv`.

## ✨ Highlights
- End‑to‑end notebook workflow for beginners
- Clear, reproducible cleaning rules
- Cleaned dataset export for analysis/visualization

## 🔍 Key Insights
- Raw data contained several high‑missing columns that were removed for clarity
- Prices and ratings required numeric conversion for accurate analysis
- Standardizing `category` values improved filtering and grouping
- The derived `calculated_total_amount` enables quick sales-style summaries

## 📌 Objectives
- Load CSV data into a Pandas DataFrame
- Explore data (shape, columns, data types, head/tail)
- Handle missing values and duplicates
- Filter rows and select useful columns
- Create a derived column (`calculated_total_amount`)
- Save a cleaned dataset for downstream analysis

## ✅ Cleaning Rules Applied
- Convert numeric columns to numeric types
- Remove rows where `final_price` is `0` or missing
- Drop complex JSON/list‑like fields and large URL columns
- Normalize `category` formatting (lowercase/trim)
- Fill missing text values with `"Unknown"`
- Fill missing numeric values with `0`
- Keep only important columns for beginner analysis
- Create `calculated_total_amount = initial_price × quantity`

## 📂 Project Structure
```
dataset/
	archive/
notebook/
	data_cleaning.ipynb
output/
	shopping_data_cleaned.csv
images/
	banner.png
	EDA.png
	shape.png
	missing.png
	core_cleaning.png
	1st5row.png
	category.png
	after.png
```

## ▶️ How to Run
1. Open the notebook: `notebook/data_cleaning.ipynb`
2. Run all cells from top to bottom

The cleaned file will be saved to:
- `output/shopping_data_cleaned.csv`

## 🧾 Requirements
See `requirements.txt`.

## 📊 Cleaned Output Columns (overview)
The cleaned dataset keeps the most analysis‑friendly fields such as:
- `product_id`, `category`
- `initial_price`, `discount`, `final_price`
- `quantity`, `rating`
- `calculated_total_amount`

## 🗂️ Dataset Notes
Raw CSV files are stored in `dataset/archive/`. The notebook reads and merges data as needed for cleaning and export.

## 🖼️ Project Gallery

| Step | Preview |
| --- | --- |
| Exploratory Data Analysis | ![EDA](images/EDA.png) |
| Dataset Shape & Columns | ![Shape](images/shape.png) |
| Missing Values Summary | ![Missing](images/missing.png) |
| Core Cleaning Steps | ![Cleaning Steps](images/core_cleaning.png) |
| First 5 Rows Preview | ![First 5 Rows](images/1st5row.png) |
| Category Filtering | ![Category Filtering](images/category.png) |
| Final Output Summary | ![After Cleaning](images/after.png) |

## 🚀 Future Improvements
- Add automated tests for cleaning rules and column validation
- Build interactive dashboards for category‑level insights
- Parameterize category filtering for reusable analysis
- Extend pipeline to handle larger datasets efficiently

## 👤 Author
**Sanni kumar** — Data Cleaning Project (May 2026)
