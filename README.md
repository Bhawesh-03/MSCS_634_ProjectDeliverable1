# MSCS_634_ProjectDeliverable_1 — Deliverable 1: Data Collection, Cleaning & EDA (Online Retail I)

**Author:** Bhawesh Shrestha  
**Date:** November 02, 2025

This repository contains Deliverable 1 of the *Advanced Data Mining for Data-Driven Insights and Predictive Modeling* project.  
Dataset: **UCI Online Retail I** (2010–2011 transactions for a UK-based online retailer).

---

## Contents
- `Deliverable1_OnlineRetailI.ipynb` — Jupyter Notebook with data loading, cleaning, and exploratory data analysis (EDA).
- `Deliverable1_Report.docx` — APA-style report summarizing methods and findings.
- `screenshots/` — Place your run screenshots here (see checklist below).

---

## Dataset Summary
- **Records:** ~541,909  
- **Attributes:** `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`  
- **Target use cases:** Customer segmentation (RFM), sales analytics, forecasting, association rules/market basket analysis.

**Why this dataset?**  
- Exceeds the 500+ records and 8–10+ attributes requirement.  
- Real-world e-commerce context supports multiple downstream tasks (regression, classification, clustering, association rules).

---

## Major Steps (What the Notebook Does)
1. **Load the data**
   - Option A: Direct download from UCI (requires internet).
   - Option B: Local Excel file (`Online Retail.xlsx` in the project folder).

2. **Initial inspection**
   - Shapes, data types, missingness overview.

3. **Cleaning**
   - Remove duplicate rows.  
   - Coerce data types for `InvoiceDate`, `Quantity`, `UnitPrice`.  
   - Create `TotalPrice = Quantity * UnitPrice`.  
   - Create **customer-focused** subset by dropping missing `CustomerID` → `df_cust`.  
   - Create **sales-only** subset excluding returns (`Quantity > 0`) → `df_sales`.

4. **Noisy data & outliers**
   - IQR bounds for `UnitPrice`, `Quantity`, `TotalPrice`.  
   - Optional **capped** copy to reduce extreme values → `df_capped`.

5. **EDA & Visualizations** *(clearly titled axes and figures)*
   - Histograms: `UnitPrice`, `Quantity`, `TotalPrice`.  
   - Top 10 countries by revenue.  
   - Top 10 products by revenue.  
   - Monthly revenue trend.  
   - Scatter: `UnitPrice` vs `Quantity`.  
   - Correlation (numeric features) heatmap.

---

## Key Insights (Concise)
- **Returns:** Negative `Quantity` indicates returns; use `df_sales` for sales modeling, analyze returns separately if needed.  
- **Revenue concentration:** A small set of products/countries dominates revenue (long tail).  
- **Skewness:** `UnitPrice`, `Quantity`, `TotalPrice` are right‑skewed → consider log/robust scaling.  
- **Customer IDs:** Many missing `CustomerID` rows limit customer-level analysis; `df_cust` mitigates this.  
- **Seasonality:** Clear monthly patterns suggest adding calendar/time features for predictive models.

---

## Challenges & How They Were Addressed
- **Missing `CustomerID`:** Kept a filtered customer-only subset (`df_cust`) for analyses requiring IDs.  
- **Negative quantities (returns):** Maintained two views—`df_sales` (sales only) and full data for return analysis.  
- **Outliers:** Calculated IQR bounds and produced a clipped dataset (`df_capped`) for models sensitive to extremes.  
- **Duplicates & types:** Dropped exact duplicates and enforced correct dtypes for stable computations.

---

## How to Run (VS Code or Jupyter)
1. Open `Deliverable1_OnlineRetailI.ipynb`.  
2. If packages are missing, run the first cell’s `%pip install ...` line.  
3. In **Section 1**, uncomment either:
   - **URL load** (needs internet), or
   - **Local load** and place `Online Retail.xlsx` beside the notebook.
4. Run cells top‑to‑bottom and save figures/screens in `screenshots/`.

---

## Screenshot Checklist (place under `/screenshots`)
- `head.png` — First few rows preview.  
- `missing_values.png` — Missing values summary output (or screenshot).  
- `hist_unitprice.png`, `hist_quantity.png`, `hist_totalprice.png` — Distributions.  
- `top_countries.png`, `top_products.png` — Revenue leaderboards.  
- `monthly_trend.png` — Monthly revenue trend.  
- `scatter_up_vs_qty.png` — UnitPrice vs Quantity.  
- `corr_heatmap.png` — Numeric correlation heatmap.

---

## Citation
UCI Machine Learning Repository. (n.d.). *Online Retail Data Set*. https://archive.ics.uci.edu/

---

## License
Educational use only; verify any data licensing before redistribution.