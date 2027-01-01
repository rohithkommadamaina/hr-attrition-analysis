# Raw Data Profile

Ran on data/raw/hr_attrition_messy.csv.

## Basic info

- 13000 rows, 18 columns.
- 0 duplicate rows.
- 14 columns load as string, 4 as float64.
- Age, Salary and Hire_Date are string even though they should be numbers/dates.
  The mixed formats are why.

## Missing values (pandas isna)

Region is the worst column with 1074 missing. Then Phone 665, Email 659,
Salary 567, Hire_Date 541, Age 534, Education 503. The rest sit between
366 and 416. Only Employee_ID and Full_Name have no missing rows.

## Missing values hidden as text

Pandas converts NULL, N/A and similar to NaN while reading, so they don't
show up here anymore. These are the ones still readable as text:

- Age: "--" 48, "na" 40
- Hire_Date: "--" 27, "tbd" 25
- Salary: "--" 42, "na" 30, "tbd" 20


## Columns that need fixing

- Gender: 10 unique values, should be 2.
- Attrition: 10 unique values, should be 2.
- Payment_Method: 12, should be 4.
- Region: 17, should be 5.
- Education: 19, should be 5.
- Department: 25, should be 8.
- Job_Title: 27, should be around 10.
- Age: 44 unique values but dtype is string.
- Salary: 9514 unique values as strings, because of commas, $, k and TBD.
- Hire_Date: 9770 unique values as strings, because of mixed date formats.

## Next

Standardise the categorical columns, clean Salary and Hire_Date, convert
Age and the four rating columns to numbers, and handle the hidden tokens
before doing any type conversion.