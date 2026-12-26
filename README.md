# 🛒 Online Retail Sales & Customer Behavior – EDA

Exploratory Data Analysis of the **UCI Online Retail** dataset to uncover revenue trends, top-performing products, international market demand, and customer purchasing behavior, built with **Python**.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Plots-11557C) ![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## 📌 Project Overview

* **Dataset:** [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)
* **Size:** 541,909 raw records → cleaned to **536,641 rows × 9 columns**
* **Data Quality:** Dropped `5,268` exact duplicate rows (`0` remaining duplicates), imputed missing `Description` via `StockCode` mapping with `"Unknown"` fallback, preserved guest checkouts (`CustomerID` filled as `"Unknown"`), and created `clean_sales` subset.
* **Feature Engineering:** Computed `revenue = Quantity * UnitPrice` and split timelines into `First_Half` vs. `Second_Half` to measure product demand momentum.

---

## 🔄 Analytical Pipeline

```mermaid
flowchart LR
    A[1. Load & Inspect<br/>541,909 raw rows] --> B[2. Data Cleaning<br/>Drop 5,268 duplicates<br/>Impute nulls]
    B --> C[3. Feature Engineering<br/>revenue, Period split]
    C --> D[4. Market & Product EDA<br/>Country & SKU groupby]
    D --> E[5. Time-Series & Corr<br/>Monthly, weekly, price-qty]
    E --> F[6. Business Insights<br/>Q4 & expansion plan]
```

---

## 📊 Key Findings & Visualizations

### 1. Top International Markets by Revenue (Excl. UK)

The **United Kingdom** generates the vast majority of revenue (`8,167,128.18`), while the **Netherlands**, **EIRE**, **Germany**, and **France** lead international markets.

```mermaid
xychart-beta
    title "Top 5 International Markets by Revenue (Excl. UK)"
    x-axis ["Netherlands", "EIRE", "Germany", "France", "Australia"]
    y-axis "Revenue" 0 --> 300000
    bar [284662, 262993, 221509, 197317, 137010]
```

### 2. Weekly Revenue Trend

**Thursday** and **Tuesday** consistently drive the highest weekly order revenue.

```mermaid
xychart-beta
    title "Revenue by Day of Week"
    x-axis ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Sunday"]
    y-axis "Revenue" 0 --> 2200000
    bar [1584895, 1965704, 1730088, 2108702, 1537959, 798659]
```

---

## 📈 Key Results Summary

| Measure | Value |
| --- | --- |
| Clean Records | **536,641** (0 remaining duplicates) |
| Missing `CustomerID` (Guest Checkouts) | **\~25%** (135,037 rows) |
| Top Market (Revenue) | **United Kingdom** (8,167,128.18) |
| Peak Month (Revenue) | **November 2011** (1,456,145.80) |
| Peak Day of Week | **Thursday** (2,108,701.53) |
| Largest Single-Item Quantity | **PAPER CRAFT , LITTLE BIRDIE** (80,995 units) |
| Price–Quantity Correlation | **-0.0038** (near-zero) |

## 💡 Recommendations

1. **Inventory & Q4 Readiness:** Ramp up safety stock and supplier reorders ahead of the September–November peak, prioritizing high-momentum second-half SKUs.
2. **International Market Expansion:** Launch targeted promotions and regional shipping incentives in top non-UK markets (**Netherlands, EIRE, Germany, France**).
3. **Guest-to-Member Conversion:** Offer checkout incentives (loyalty points or discounts) to capture `CustomerID` on the \~25% untracked guest orders.
4. **Tiered Wholesale Discounts:** Introduce volume-based discount tiers across popular SKUs to raise Average Order Value.

## 🛠️ How to Run

1. Download the dataset from UCI and place `Online_Retail_Clean.csv` in this folder.

2. Install libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```

3. Open and run all cells in `Project-01.ipynb`.

## 📂 Repository Files

* `Project-01.ipynb` — Full Python EDA notebook
* `Online_Retail_Clean.csv` — Cleaned transaction dataset

---

## Author

**Mohamed Riyaz** | [GitHub](https://github.com/MOHAMEDRIYAZ31) | [Email](mailto:riyaz312005@gmail.com)
