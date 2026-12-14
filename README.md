# Retail Order Data Quality and Sales Analysis

A self-directed practice project using Excel, Python with pandas, and SQLite. I audited a retail order dataset, cross-checked the cleaned results, and evaluated how uncertain dates affected the monthly ranking.

## What I did

1. Profiled 312 raw rows and checked missing values, identifiers, text, categories, regions, prices, quantities, and dates in Excel.
2. Removed 12 exact duplicate rows, leaving 300 orders. Kept unresolved date and quantity cases visible in the audit.
3. Cross-checked all 312 parsed prices and the hyphen-date checks with pandas. Reconciled all four category order counts between Excel and SQLite.
4. Used SQLite to rank categories by sales units within each region and tested a plausible reassignment of ambiguous dates.

## Findings

- Stationery led with 87 of 300 orders. Usable positive quantities totaled 912 units across all categories.
- The regional leaders by units were Furniture in East (62) and North (58), Electronics in South (81), and Stationery in West (73).
- January led the 222 orders with confirmed dates, at 43 orders. The other 78 dates were unresolved. In one valid assignment of those orders to candidate dates, February led with 58. The overall peak month remains unresolved.

The next step would be to confirm ambiguous dates using source timestamps and export settings. A stock decision would also require inventory, sales velocity, and replenishment lead times.

## Project files

- [Excel workbook](Order%20Analysis%20Portfolio.xlsx) — download and open in Excel. Start at **Findings**, then use **Practice Notes** and the individual audit sheets to review the workflow. Findings and practice notes are available in English and Korean.
- [Colab notebook](DATA_CHECK_Portfolio.ipynb) — open in Colab, upload the Excel workbook to the session files, and run all cells. English explanations alongside the Korean notes and output labels guide you through the checks. The SQLite database is recreated in memory on each full run.

Customer names and emails in this public copy are fictitious replacements. The workbook retains the practice data's cleaning cases, formulas, pivot, and analysis.
