# Cleaning Log

Short notes on decisions I made while cleaning the data.

## Day 1 - Setup
- Created repo folders and initial files.
- No cleaning decisions yet.

## Day 2 - data profiling
- created .venv and installed Python Libraries
- loaded the data and performed some actions to view and undestand the data
- incorrect data types and different value_counts messy data


## Day 3 - Categorical cleaning
- Lowercased and stripped all categorical columns before mapping.
- Mapped messy spellings to standard labels using dictionaries in `src/cleaning.py`.
- Unmatched and missing categorical values were filled as `"Unknown"` instead of dropping rows, so we keep the other useful columns from those employees.
- for col in ["Gender", "Attrition", "Payment_Method", "Region",
            "Education", "Department", "Job_Title"]:
    df[col] = df[col].cat.add_categories("Unknown").fillna("Unknown")
- if sum of nan is equal to mapping nan means our dict is correct