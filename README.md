# Financial Risk Analysis with Python

Analyzed customer transaction and account data to identify patterns in account performance, transaction behavior, and balance volatility, with the goal of flagging potentially risky or anomalous financial activity.

## What this project does

- **Hypothesis testing & exploratory analysis:** Investigated patterns in account performance and transaction sizes across the customer base.
- **Anomaly / outlier detection:** Built a detection pass over transaction records to surface unusual account activity that could indicate fraud risk.
- **Visualization:** Produced exploratory visualizations of transaction trends and balance volatility to make risk patterns interpretable for a non-technical audience.

The analysis was carried out task-by-task in Jupyter; the six exported task notebooks in `notebook_exports/` walk through the process from data preparation through to the final risk visualizations.

## Tech stack

Python · Pandas · NumPy · Seaborn · Statistical hypothesis testing

## Files

| File | Description |
|---|---|
| `notebook_exports/task1_data_cleaning.html` – `task6.html` | Step-by-step notebook exports (data prep → hypothesis testing → anomaly detection → visualization) |
| `customer_transactions.csv` | Transaction-level dataset |
| `barclays_transactional_data.xlsx` | Account/transactional source data |
| `project_report.pdf` | Written project report/summary |

## Key takeaway

Combining statistical hypothesis testing with an outlier-detection pass gives a more defensible view of "risky" accounts than either method alone — the visualizations were built specifically to make that risk profile legible to a business stakeholder, not just a data scientist.
