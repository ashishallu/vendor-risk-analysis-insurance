# Vendor Contribution and Risk Analysis — Insurance Agency Performance

A case study analyzing vendor concentration risk across an insurance agency portfolio, using aggregation, Pareto analysis, and the Herfindahl-Hirschman Index (HHI) to quantify dependency on top vendors.

## Objective

Assess how dependent the business is on its top-performing vendors, and identify concentration risk that could threaten business continuity if a key vendor relationship were disrupted.

## Dataset

**Source:** [Insurance Data - Agency Performance Model](https://www.kaggle.com/datasets/moneystore/agencyperformance) (Kaggle, by MoneyStore)

The dataset covers a regional property and casualty insurance group operating across a multi-state region, with agency-level performance data including written premium, policies in force, loss ratios, and retention rates across 9 vendors.

The raw dataset (`finalapi.csv`) is **not included in this repo** due to Kaggle's dataset licensing terms. To reproduce this analysis:
1. Download the dataset from the [Kaggle link above](https://www.kaggle.com/datasets/moneystore/agencyperformance)
2. Place `finalapi.csv` in the project root
3. Run the notebook

## What's covered

- Schema validation and null/duplicate audits
- Vendor-level aggregation of written premium, new business premium, and policies in force
- Percentage contribution analysis and Top-3 vendor identification
- Pareto chart and HHI concentration risk scoring
- Loss ratio and retention rate comparison across vendors
- Business risk interpretation with mitigation recommendations

## Key findings

| Metric | Value | Implication |
|---|---|---|
| Top vendor share | ~40.8% | Single point of failure |
| Top 3 vendors combined | ~85.1% | Oligopoly-level dependency |
| HHI Index | ~2,400+ | Moderately-to-highly concentrated |
| Vendors needed for 80% coverage | 3 of 9 | Severe Pareto skew |

The analysis flags a critical single-vendor concentration risk, recommends capping exposure at 25-30% per vendor, and highlights a data governance gap where roughly 38% of records had no vendor assignment.

## Files

- `Case_Study_4_Vendor_Risk_Analysis.ipynb` — full analysis notebook
- `Vendor_Risk_Analysis_Presentation.pptx` — summary slide deck of findings and recommendations

## Tech stack

- Python (Pandas, NumPy)
- Matplotlib, Seaborn (visualization)
- Jupyter Notebook
