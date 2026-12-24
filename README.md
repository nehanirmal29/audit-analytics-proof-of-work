# Audit Analytics Exception Dashboard — Proof of Work

**By:** Neha Nirmal · 2026 B.Tech CSE graduate · Data Analyst (Python · SQL · Excel · Power BI)
**LinkedIn:** https://www.linkedin.com/in/neha-nirmal-1416522b7 · **GitHub:** https://github.com/nehanirmal29

> Honest labels: this is a self-built proof-of-work project using **clearly labelled sample data generated for this project** (5,073 transactions). No company or client data was used. Every number below was computed from that sample dataset with Python/Pandas + SQLite.

## The business problem
Audit/assurance teams test large transaction datasets, reconcile totals, and spot anomalies — duplicates, missing approvals, outliers — while cutting manual spreadsheet work and producing evidence-ready reporting. This project builds the automated exception checks behind that workflow.

## Approach
1. Generated a realistic messy sample ledger (5,073 transactions, Jan–Nov 2026, 40 vendors, 6 categories) with planted audit issues: duplicate transaction IDs, missing PO numbers/approvers/vendors, inflated amounts.
2. Loaded it into SQLite and ran SQL-style checks (duplicates by `txn_id`, missing-field counts, category/vendor aggregation, ledger vs approved-only reconciliation), mirrored in Pandas.
3. Flagged amount outliers with the IQR rule (above Q3 + 1.5×IQR) as "review" items — a flag is not proof of error or fraud.
4. Summarised exceptions in two charts that map directly to a Power BI exception dashboard: KPI cards, category slicer, vendor drill-down, exception table with owner/status.

## Findings (computed from the sample data)
1. **Duplicates:** 73 duplicate transaction IDs (1.44% of 5,073 rows) — traced to source before any total is reported, to rule out double-counted spend.
2. **Missing controls:** 394 rows (7.77%) had no PO number, 247 had no approver, 41 had no vendor — the biggest exception class, caught by an automated completeness check before sampling.
3. **Reconciliation gap:** ledger total ₹6,68,63,056 vs approved-only total ₹6,35,92,633 — ₹32,70,424 (4.89% of value) sat in rows with no approver, so "total spend" changes materially with the approval filter. Documenting that definition is part of the deliverable.
4. **Outliers dominate value:** 373 rows above the IQR threshold of ₹30,720 are only 7.4% of rows but 34.07% of total value — audit sampling should stratify these separately.
5. **Concentration:** IT Services is the largest category at 28.44% of sample spend; top 5 vendors together are 15.79% — reviewing a short vendor list covers a meaningful share of value.

## Charts
![Exception flags](exception-flags.jpeg)
![Spend by category](spend-by-category.jpeg)

## Limitations
- Sample data is synthetic; patterns do not describe any real company.
- IQR flags are a screening step; legitimate large invoices flag too and need human review with source documents.
- No statistical testing, Benford analysis or ML was claimed or used — tools stay within verified skills: Python, Pandas, SQL/SQLite, Excel, Power BI concepts.

## Next steps with real data
Agree exception definitions with the audit team, add ageing and duplicate-payment (same vendor + amount + date) checks, automate the refresh, and build the Power BI version with row-level drill-through to source documents.
