# SWYNEX – Prepare Time Series

## 1. Project Overview

This project focuses on preparing a fictional time series dataset for a demand forecasting task.

The objective is to organize the data by SKU and date, detect missing dates, validate input data, and produce a clean dataset.

## 2. Input Files

- `practice-data.csv`: Original practice dataset.
- `data-dictionary.csv`: Description of dataset columns.
- `validation-template.csv`: Template used to document validation tests.

## 3. Dataset Description

The dataset contains 160 records and 4 columns:

| Column | Description |
|---|---|
| date | Date of observation |
| sku | Synthetic product identifier |
| units | Number of units |
| promotion | Promotion indicator (0 or 1) |

## 4. Data Preparation

The following steps were performed:

1. Loaded the dataset using Pandas.
2. Converted the `date` column to datetime format.
3. Checked the dataset shape, data types, and missing values.
4. Sorted records by SKU and date.
5. Checked duplicate SKU-date combinations.
6. Detected missing dates for each SKU.
7. Checked constraints on units and promotion.
8. Saved the cleaned dataset as `clean-time-series.csv`.

## 5. Assumptions

- Daily frequency was assumed for missing-date detection because the data dictionary does not specify the observation frequency.
- Missing dates were checked only between the first and last observed dates for each SKU.
- No future values were used to fill missing dates or estimate missing demand.
- Original units and promotion values were not modified.

## 6. Validation Results

Three validation tests were performed:

- T01 – Normal input: Valid data was accepted.
- T02 – Empty input: Empty input was correctly rejected.
- T03 – Constraint violation: Invalid promotion values were correctly rejected.

All three validation tests passed.

## 7. Final Output

Output file: `clean-time-series.csv`

Final dataset:
- Rows: 160
- Columns: 4
- Missing values: 0
- Duplicate SKU-date combinations: 0

## 8. Limitations

- The dataset is fictional and intended for practice.
- Daily frequency is an assumption, not a confirmed property of the source data.
- No forecasting model was trained in this preparation task.