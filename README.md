# HR Attrition Data Cleaning

Practice project using a synthetic HR dataset with 13,000 rows and 18 columns.
The raw file is messy, so the main work here is cleaning it, checking the result,
and doing a quick EDA.

## What is messy in the raw data

- Categorical columns have many spellings: `fm`, `fmale`, `FEMALE` for Gender;
  `YES`, `Yes`, `Stayed`, `Left` for Attrition.
- Salary is mixed: `25,000`, `$25000`, `57.0k`, and a few `TBD`.
- Hire_Date has several formats: `2021/01/11`, `27-Jun-2011`, `10-29-2016`, and `--`.
- Some missing values are hidden as `--`, `NULL`, `N/A`, or `na`.
- Age has non-numeric junk in a few rows.

## Files

- `data/raw/hr_attrition_messy.csv` - original file. I do not edit this.
- `data/processed/hr_attrition_clean.csv` - cleaned output.
- `notebooks/01_data_profiling.ipynb` - checks on the raw file.
- `notebooks/02_data_cleaning.ipynb` - cleaning steps.
- `notebooks/03_exploratory_analysis.ipynb` - charts and findings.
- `src/cleaning.py` - small helpers used in notebooks.
- `docs/cleaning_log.md` - notes on what I changed and why.

## Setup

I use VS Code and a local virtual environment.

1. Create the venv: `python -m venv .venv`
2. Activate: `.venv\Scripts\activate`
3. Install packages: `pip install -r requirements.txt`
4. Open the notebook and pick the `.venv` kernel.

## Status

Still in progress. I will update results after the cleaning and EDA notebooks are done.