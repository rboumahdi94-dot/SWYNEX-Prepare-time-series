# SWYNEX – Time Series Preparation & Chronological Baseline

**Machine Learning Engineer Internship – SWYNEX Technologies**

## Project Overview

This repository contains two tasks from a simulated demand forecasting project using a synthetic time-series dataset.

- **Task 1:** Prepare and validate time-series data.
- **Task 2:** Build and compare chronological forecasting baselines.

## Repository Structure

```text
SWYNEX-Prepare-time-series/
│
├── data/
│   ├── practice-data.csv
│   └── data-dictionary.csv
│
├── output/
│   ├── task 1/
│   │   ├── clean-time-series.csv
│   │   └── validation-results.csv
│   │
│   └── task 2/
│       ├── baseline_predictions.csv
│       ├── baseline_metrics.csv
│       └── validation-results-task2.csv
│
├── time_series_preparation.ipynb
├── time_series_baseline.ipynb
├── README.md
└── workflow.txt
```

## Task 1 – Prepare Time Series

### Objective

Prepare the original dataset for a demand forecasting task.

### Dataset

The synthetic dataset contains 160 records and four columns:

- `date`: Observation date.
- `sku`: Product identifier.
- `units`: Demand quantity.
- `promotion`: Promotion indicator.

### Steps Performed

1. Loaded and inspected the original dataset.
2. Checked dataset dimensions, data types and missing values.
3. Converted dates to datetime format.
4. Sorted records by SKU and date.
5. Checked duplicate SKU-date combinations.
6. Checked missing dates for each SKU.
7. Validated units and promotion constraints.
8. Exported the cleaned dataset.

### Validation

Three validation cases were performed:

- T01: Normal input.
- T02: Empty input.
- T03: Invalid promotion value.

The tests checked whether the observed behavior matched the expected results.

### Output

- `clean-time-series.csv`
- `validation-results.csv`

The cleaned dataset contains 160 records with no missing values or duplicate SKU-date combinations.

## Task 2 – Build Chronological Baseline

### Objective

Build and compare two simple demand-forecasting baselines for each SKU using the cleaned Task 1 dataset.

### Steps Performed

1. Loaded `clean-time-series.csv`.
2. Validated the input data.
3. Sorted observations chronologically for each SKU.
4. Split each SKU independently into:
   - 80% training data.
   - 20% testing data.
5. Built two forecasting baselines.

### Baseline Methods

**1. Last-Value Baseline**

Uses the last observed demand value in the training set and repeats it for every observation in the test period.

**2. Moving-Average Baseline**

Calculates the average of the last seven training observations for each SKU and repeats this value throughout the test period.

Both methods use training data only and are evaluated on the same chronological holdout.

### Evaluation Metrics

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted demand.
- **RMSE (Root Mean Squared Error):** Penalizes larger prediction errors more strongly.

Lower values indicate better performance.

### Baseline Comparison Results

Overall results on the 33 test observations:

| Baseline | MAE | RMSE |
|---|---:|---:|
| Last-value | 4.82 | 5.68 |
| Moving Average (7 observations) | 4.52 | 5.33 |

The moving-average baseline achieved lower overall MAE and RMSE.

Per-SKU comparison:

| SKU | Last-value MAE | Moving Average MAE |
|---|---:|---:|
| SKU-01 | 6.18 | 5.48 |
| SKU-02 | 3.64 | 3.34 |
| SKU-03 | 4.64 | 4.73 |

The moving average performed better for SKU-01 and SKU-02, while the last-value baseline performed slightly better for SKU-03.

### Validation

Three input-validation cases are included:

- T01: Valid input – expected PASS.
- T02: Empty input – expected FAIL.
- T03: Missing required column – expected FAIL.

The notebook records expected results, observed results and evidence.

### Outputs

- `baseline_predictions.csv`
- `baseline_metrics.csv`
- `validation-results-task2.csv`

The notebook also generates actual-versus-predicted visualizations for each SKU.

## Assumptions

- The cleaned Task 1 dataset is used as the source of truth.
- Each SKU is processed independently.
- Observations are sorted chronologically before splitting.
- The chronological split is 80% training and 20% testing.
- The moving-average window uses the last seven training observations.
- Predictions remain constant throughout each SKU's test period.

## Limitations

- The dataset is synthetic and intended for practice.
- The baselines do not explicitly model trends, seasonality or promotion effects.
- Seven observations do not necessarily represent seven calendar days if dates are missing.
- Evaluation uses one chronological holdout period.
- These baselines are reference methods, not advanced forecasting models.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Git and GitHub

## Reproducibility

1. Clone or download the repository.
2. Open the notebooks in Google Colab.
3. Upload the required input CSV files.
4. Run the notebook cells in order.
5. Review the generated outputs and validation results.

**Note:** All practice data is synthetic and does not represent real customer or business records.