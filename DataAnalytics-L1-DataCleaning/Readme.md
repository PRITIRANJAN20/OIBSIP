# Data Cleaning Project

Cleaning a synthetic, messy HR dataset (1,020 records) using Python and pandas.

## Steps
- Checked missing values, duplicates, data types and value ranges
- Split Department_Region into Department and Region
- Removed the minus sign from phone numbers and standardised text
- Converted Join_Date to datetime and corrected other data types
- Filled missing Age and Salary with the median and flagged those rows
- Checked outliers with the IQR method (none found)

## Before vs After
| Metric | Before | After |
|---|---|---|
| Null values | 235 | 0 |
| Duplicate rows | 0 | 0 |
| Rows | 1020 | 1020 |
| Correct dtypes (5 key columns) | 1/5 | 5/5 |

## Files
- `data_cleaning.ipynb`: code and decisions
- `Messy_Employee_dataset.csv`: raw data
- `cleaned_employee_data.csv`: cleaned data

## Tools
Python, pandas, numpy, Google Colab

Dataset: [Messy Employee Dataset (Kaggle)](https://www.kaggle.com/datasets/desolution01/messy-employee-dataset)
