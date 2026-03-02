# UPI Transaction Fraud Analysis

## Project Overview
A focused exploratory data analysis of a UPI (Unified Payments Interface) transactions dataset to investigate patterns associated with fraudulent activity. The analysis uses Python (pandas, matplotlib, seaborn) and is intentionally EDA-only (no ML models) to extract insights and derive simple rule-based observations.

## Files
- `upiFraudAnalysis.ipynb` — Jupyter notebook with data cleaning, visualizations and findings.
- `upi.csv` — dataset used for the analysis.

## What I did
- Loaded and cleaned transaction data (renamed columns, filtered outliers).
- Created derived balance fields and inspected sender/receiver activity.
- Calculated fraud vs non-fraud ratios and examined distribution of amounts.
- Visualised transaction type distributions and fraud rate by type.
- Presented top senders/receivers and basic summary statistics.

## Key Findings (examples you can include in the notebook)
- The dataset is highly imbalanced: fraud events are a small fraction of total transactions.
- Certain transaction types show higher fraud rates (see the "Fraud rate by transaction type" chart).
- Large transaction amounts and unexpected balance changes are worth further investigation.

## How to run
1. Create a Python 3.8+ environment.
2. Install requirements:

```bash
pip install pandas matplotlib seaborn
```

3. Open `upiFraudAnalysis.ipynb` in Jupyter or VS Code and run the cells.

## Resume Blurb (short)
UPI Transaction Fraud Analysis — performed end‑to‑end exploratory analysis of UPI transaction data using Python (pandas, matplotlib, seaborn); cleaned data, engineered balance change features, visualized transaction patterns and fraud rates, and summarized actionable insights.

## Next Steps / Improvements
- Add time‑series analysis of sender/receiver behavior.
- Implement rule‑based flagging or lightweight anomaly detection (no ML if preferred).
- Aggregate historical metrics per sender/receiver (average amount, frequency).
- Create a short report (PDF) summarizing visual insights for stakeholders.

## License
This repository is for demonstration and learning purposes.
