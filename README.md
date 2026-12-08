# SWYNEX – Prepare Time Series & Build Chronological Baseline

## 1. Project Overview

This project is part of the SWYNEX Machine Learning Engineer internship simulation.

It focuses on preparing a fictional time series dataset and building a simple chronological baseline for demand forecasting.

The project is divided into two tasks:

- **Task 1 – Prepare Time Series:** Inspect, validate, and clean the dataset.
- **Task 2 – Build Chronological Baseline:** Split the data chronologically, generate naive forecasts, and evaluate their performance.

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

## 4. Task 1 – Prepare Time Series

### Data Preparation

The following steps were performed:

1. Loaded the dataset using Pandas.
2. Converted the `date` column to datetime format.
3. Checked the dataset shape, data types, and missing values.
4. Sorted records by SKU and date.
5. Checked duplicate SKU-date combinations.
6. Detected missing dates for each SKU.
7. Checked constraints on units and promotion.
8. Saved the cleaned dataset as `clean-time-series.csv`.

### Assumptions

- Daily frequency was assumed for missing-date detection because the data dictionary does not specify the observation frequency.
- Missing dates were checked only between the first and last observed dates for each SKU.
- No future values were used to fill missing dates or estimate missing demand.
- Original units and promotion values were not modified.

### Validation Results

Three validation tests were performed:

- T01 – Normal input: Valid data was accepted.
- T02 – Empty input: Empty input was correctly rejected.
- T03 – Constraint violation: Invalid promotion values were correctly rejected.

All three validation tests passed.

### Final Output

Output file: `clean-time-series.csv`

Final dataset:
- Rows: 160
- Columns: 4
- Missing values: 0
- Duplicate SKU-date combinations: 0

## 5. Task 2 – Build Chronological Baseline

### Objective

Build a simple naive forecasting baseline to predict demand (`units`) for each SKU and evaluate its performance.

### Chronological Train/Test Split

The cleaned dataset was sorted by SKU and date.

An 80/20 chronological split was applied separately to each SKU:

- Training records: 127
- Testing records: 33
- Training data contains earlier observations.
- Testing data contains later observations.
- Data was not shuffled.

### Baseline Method

A naive forecasting method was used.

For each SKU, the last observed `units` value in the training set was used as the prediction for every date in that SKU's test set.

The predictions remain constant throughout the test period.

### Evaluation Metrics

Two evaluation metrics were calculated:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **RMSE (Root Mean Squared Error):** Measures the square root of the average squared prediction errors.

Lower values indicate better prediction accuracy.

### Baseline Results

| SKU | MAE | RMSE |
|---|---:|---:|
| SKU-01 | 6.18 | 7.03 |
| SKU-02 | 3.64 | 4.51 |
| SKU-03 | 4.64 | 5.20 |
| **OVERALL** | **4.82** | **5.68** |

The overall metrics were calculated using all 33 test observations.

### Visualization

Actual demand was compared with predicted demand for each SKU using separate charts.

### Output Files

- `baseline_predictions.csv`: Actual and predicted demand values for the test period.
- `baseline_metrics.csv`: MAE and RMSE evaluation results for each SKU and overall.

## 6. Limitations

- The dataset is fictional and intended for practice.
- Daily frequency is an assumption, not a confirmed property of the source data.
- The naive baseline uses only the last training observation.
- Predictions remain constant throughout the test period.
- The baseline does not account for trends, seasonality, or promotion effects.
- The baseline is a reference point for evaluating more advanced forecasting models.

## 7. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Git and GitHub