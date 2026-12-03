# Zepto Festive Demand Plan — SQL, Python & Spreadsheet Stocking-Risk Review

This repository contains the complete simulated exercise deliverable for the Zepto festive demand planning brief.

## Project files

- `generate_data.py` — deterministic SQLite database generator (seed 2026).
- `zepto_festive.db` — SQLite database with 21 SKUs, 92 calendar weeks, 1,760 weekly sales rows and 20 committed orders.
- `verify.sql` — table and calendar checks.
- `01_foundations.sql` through `06_index.sql` — SQL exercises, plan, hold-back validation and index check.
- `sku_plan.csv` and `focus_weeks.csv` — Part A exports.
- `cross_check.py` and `python_check_output.txt` — independent Python validation.
- `zepto_festive_stocking_review.xlsx` — Part C workbook with Plan, Focus Weeks, Category View and Focus Stats sheets.
- `docs/decision_memo.md` — decision memo for category leads.
- `ai_log.md` — AI drafting prompt, revision notes and validation record.

## Reproduce

Use Python 3.9+ and SQLite (Python's built-in `sqlite3`). Run:

```bash
python3 generate_data.py
python3 cross_check.py > python_check_output.txt
```

The database and sales history are simulated for this exercise and do not represent actual Zepto sales. The workbook is formula-driven; open it in Excel or LibreOffice to recalculate formulas.

## Submission

All deliverables belong on the `main` branch.