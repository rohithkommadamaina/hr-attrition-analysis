# HR Attrition — Data Cleaning & Preprocessing Pipeline

Turns a messy synthetic HR dataset (13,000 rows × 18 columns) into a validated, analysis-ready CSV.

## Problem
The raw file mixes categorical spellings (`fm`, `fmale`, `FEMALE`), salary formats (`25,000`, `$25000`, `57.0k`, `TBD`), date formats (`2021/01/11`, `27-Jun-2011`, `10-29-2016`, `--`), and hidden missing tokens (`--`, `NULL`, `N/A`, `na`).

## Dataset
`data/raw/hr_attrition_messy.csv` — synthetic, safe to commit. Column dictionary in `data/README.md`.

## Project Structure
```
hr-attrition-analysis/
├── data/          # raw + processed datasets
├── notebooks/     # exploratory analysis
├── src/           # reusable cleaning code
├── scripts/       # CLI entrypoint
├── tests/         # unit tests
├── outputs/       # figures + quality reports
└── docs/          # cleaning decisions log
```

## Setup
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Usage
*To be added on Day 6 — `python scripts/run_pipeline.py`*

## Results
*To be added on Day 5 — before/after summary + figures.*

## Cleaning Decisions
See `docs/cleaning_log.md`.

## Limitations
- Synthetic data; findings may not generalize.
- No modeling — cleaning + light EDA only.

## License
MIT (added Day 7).