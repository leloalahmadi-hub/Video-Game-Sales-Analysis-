# 🎮 Video Game Sales Analysis

## 📌 Overview

This project analyzes a dataset of over 16,000 video games released between 1980 and 2016, investigating what actually drives commercial success in the gaming industry — genre, publisher strength, regional demand, or critical/user reception.

## 📊 Dataset

- **Source:** [Video Games Sales dataset](https://www.kaggle.com/) (Kaggle)
- **Size:** 16,719 rows × 16 columns (raw) → 16,447 rows × 19 columns (cleaned)
- **Fields:** Name, Platform, Year of Release, Genre, Publisher, Developer, Regional & Global Sales (NA/EU/JP/Other), Critic Score/Count, User Score/Count, Rating
- **Note:** Data was collected as of December 22, 2016 — years beyond that have negligible records and are excluded from trend analysis.

## 🛠️ Tools Used

- **Python** (pandas, NumPy, matplotlib, seaborn) — data cleaning, processing, and exploratory visualization
- **Jupyter Notebook** — analysis environment
- **Power BI** — interactive dashboard and DAX measures
- **Canva** — process documentation report

- ## 🔄 Project Workflow

**1. Data Understanding** — shape, structure, data types, and missing-value audit.

**2. Data Cleaning** — removed rows missing critical fields (Name, Genre, Year), converted `User_Score` to numeric, cast `Year_of_Release` to integer.

**3. Data Processing** — six key decisions:
- Merged legacy rating value (`K-A` → `E`)
- Filled missing `Publisher`/`Developer` with `"Unknown"`, missing `Rating` with `"Not Rated"`
- Deliberately left `Critic_Score`/`User_Score` (and counts) as null rather than imputing, due to high missingness
- Flagged statistical outliers in sales (IQR method, ~11% of rows) via an `Is_Outlier` column instead of deleting them — these represent genuine top-selling titles
- Engineered two new features: `Decade` and `Sales_Category` (Low/Medium/High)
- Investigated duplicate game names across platforms (expected behavior) and resolved one genuine duplicate row

**4. Exploratory Analysis (Python)** — sales trend over time, top genres, top publishers, critic score vs. sales relationship, full correlation heatmap.

**5. Interactive Dashboard (Power BI)** — KPI cards, trend line, genre/publisher rankings, regional sales breakdown, critic-vs-sales scatter, and interactive slicers (Genre, Decade, Platform).

## 💡 Key Insights

- **Reviews don't guarantee sales.** Critic score correlates weakly with global sales (r ≈ 0.245); user score correlates even less. Brand strength and marketing outweigh review scores.
- **One publisher dominates.** Nintendo alone outsold the second- and third-largest publishers combined, driven by owning both the hardware and its flagship franchises.
- **Physical sales declined — the industry didn't.** Boxed sales peaked in 2008 (~672M units) and declined afterward, reflecting the shift to digital and mobile gaming rather than an industry collapse.

- ## 📁 Repository Contents

| File | Description |
|---|---|
| `Video_Games_Sales_as_at_22_Dec_2016.csv` | Raw dataset |
| `notebook.ipynb` | Full Python analysis (cleaning, processing, visualizations) |
| `Video_Games_Sales_Cleaned_Final.csv` | Cleaned & processed dataset (19 columns) |
| `DataAnalysis_Final_P.pbix` | Power BI interactive dashboard |
| `Presentation_Script.docx` | Slide-by-slide presentation script |

## 📈 Dashboard Preview

<img width="1600" height="1003" alt="Screenshot 2026-08-10 230000" src="https://github.com/user-attachments/assets/ce4c22ad-2e17-45cd-96f5-e814255d5648" />


## ✍️ Author

**Lana Alahmadi**
