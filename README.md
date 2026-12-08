# SWYNEX – ORIGINAL-TO-OUTPUT WORKFLOW
## Machine Learning Engineer Internship

==================================================
TASK 1 – PREPARE TIME SERIES
==================================================

### INPUT FILES
- practice-data.csv
- data-dictionary.csv

### PROCESS

1. Load the original dataset.
2. Inspect rows, columns, data types and dataset dimensions.
3. Check missing values.
4. Convert the date column to datetime.
5. Sort records by SKU and date.
6. Check duplicate SKU-date combinations.
7. Check missing dates for each SKU.
8. Validate units and promotion constraints.
9. Run validation cases:
   - T01: Normal input.
   - T02: Empty input.
   - T03: Invalid promotion value.
10. Export the cleaned dataset and validation results.

### OUTPUT FILES
- output/task 1/clean-time-series.csv
- output/task 1/validation-results.csv

==================================================
TASK 2 – BUILD CHRONOLOGICAL BASELINE
==================================================

### INPUT FILE
- output/task 1/clean-time-series.csv

### PROCESS

1. Load the cleaned dataset.
2. Validate the input:
   - Check that the dataset is not empty.
   - Check required columns: date, sku and units.
   - Check missing values in required columns.
3. Convert date to datetime.
4. Sort observations by SKU and date.
5. Split each SKU chronologically:
   - First 80%: Training set.
   - Last 20%: Testing set.
   - No shuffling.
6. Build the Last-Value Baseline:
   - Get the last units value from each SKU's training set.
   - Repeat that value for the SKU's test observations.
7. Build the Moving-Average Baseline:
   - Calculate the mean of the last 7 training observations for each SKU.
   - Repeat that mean for the SKU's test observations.
8. Compare both baselines on the same test set.
9. Calculate evaluation metrics:
   - MAE per SKU and overall.
   - RMSE per SKU and overall.
10. Visualize actual demand versus both baseline predictions for each SKU.
11. Run input-validation cases:
    - T01: Valid input – expected PASS.
    - T02: Empty input – expected FAIL.
    - T03: Missing required column – expected FAIL.
12. Record expected result, observed result and evidence.
13. Export predictions, metrics and validation results.
14. Verify exported files.

### OUTPUT FILES
- output/task 2/baseline_predictions.csv
- output/task 2/baseline_metrics.csv
- output/task 2/validation-results-task2.csv

==================================================
TASK 2 – OVERALL RESULTS
==================================================

**Last-Value Baseline:**
- MAE: 4.82
- RMSE: 5.68

**Moving-Average Baseline (7 observations):**
- MAE: 4.52
- RMSE: 5.33

The Moving-Average Baseline achieved lower overall MAE and RMSE on the chronological test set.

==================================================
TASK 3 – COMPARE FORECAST ERRORS
==================================================

### INPUT FILE
- output/task 2/baseline_predictions.csv

### PROCESS

1. Load the baseline predictions dataset.
2. Validate the input:
   - Check that the dataset is not empty.
   - Check required columns: date, sku, units and promotion.
   - Check missing values.
3. Verify prediction columns for both baseline models.
4. Calculate prediction errors:
   - Error = Actual units - Predicted units.
   - Absolute error.
   - Squared error.
5. Calculate MAE and RMSE for each SKU and each baseline.
6. Compare forecast errors between:
   - Last-Value Baseline.
   - Moving-Average Baseline.
7. Analyze errors by promotion status:
   - Promotion = 0.
   - Promotion = 1.
8. Compare the error metrics between promotion and non-promotion records.
9. Interpret the results and identify which baseline performs better for each SKU.
10. Run input-validation cases:
    - T01: Normal input – expected PASS.
    - T02: Empty input – expected FAIL.
    - T03: Invalid promotion value – expected FAIL.
11. Record expected result, observed result and evidence.
12. Export SKU comparison, promotion analysis and validation results.
13. Verify exported files.

### OUTPUT FILES
- output/task3/sku_error_comparison.csv
- output/task3/promotion_error_analysis.csv
- output/task3/validation-results.csv

==================================================
TASK 3 – RESULTS
==================================================

### Per-SKU Comparison

| SKU | Last-Value MAE | Last-Value RMSE | Moving-Average MAE | Moving-Average RMSE |
|---|---:|---:|---:|---:|
| SKU-01 | 6.18 | 7.03 | 5.48 | 6.25 |
| SKU-02 | 3.64 | 4.51 | 3.34 | 4.23 |
| SKU-03 | 4.64 | 5.20 | 4.73 | 5.30 |

### Promotion Error Analysis

| Promotion | Records | Last-Value MAE | Last-Value RMSE | Moving-Average MAE | Moving-Average RMSE |
|---|---:|---:|---:|---:|---:|
| 0 | 17 | 4.12 | 4.86 | 3.62 | 4.24 |
| 1 | 16 | 5.56 | 6.44 | 5.46 | 6.27 |

### Interpretation

- Moving Average performed better for SKU-01 and SKU-02.
- Last Value performed slightly better for SKU-03.
- Both baselines showed higher errors on promotion records.
- This is a descriptive observation and does not establish that promotions caused higher forecasting errors.

==================================================
TASK 4 – PACKAGE REPRODUCIBLE FORECAST
==================================================

### INPUT FILE
- output/task 1/clean-time-series.csv

### PROCESS

1. Load the cleaned dataset from Task 1.
2. Inspect the dataset:
   - Check dimensions and data types.
   - Check missing values.
   - Check duplicate records.
   - Check unique SKU values.
   - Check promotion constraints.
3. Convert date to datetime.
4. Sort observations by SKU and date.
5. Create a model configuration containing:
   - Project name.
   - Training ratio (80%).
   - Moving-average window (7 observations).
   - Selected model for each SKU.
   - Dataset column names.
6. Save the configuration as `model_config.json`.
7. Reload the saved configuration to verify that it can be reused.
8. Recreate the chronological train-test split using the saved configuration:
   - First 80%: Training set.
   - Last 20%: Testing set.
   - Split each SKU independently.
9. Generate predictions using the configured baseline for each SKU:
   - SKU-01: Moving Average 7.
   - SKU-02: Moving Average 7.
   - SKU-03: Last Value.
10. Calculate overall evaluation metrics:
    - MAE.
    - RMSE.
11. Calculate per-SKU evaluation metrics:
    - MAE.
    - RMSE.
12. Export the reproducible forecast.
13. Run input-validation cases:
    - T01: Normal input – expected PASS.
    - T02: Empty input – expected FAIL.
    - T03: Invalid promotion value – expected FAIL.
14. Record expected results, observed results and evidence.
15. Document assumptions, decisions and limitations.
16. Verify exported files.

### MODEL CONFIGURATION

| Setting | Value |
|---|---|
| Training ratio | 0.8 |
| Moving-average window | 7 |
| SKU-01 model | Moving Average 7 |
| SKU-02 model | Moving Average 7 |
| SKU-03 model | Last Value |

### FORECAST EVALUATION RESULTS

**Overall results:**
- MAE: 4.48
- RMSE: 5.29

**Per-SKU results:**

| SKU | Selected Model | MAE | RMSE |
|---|---|---:|---:|
| SKU-01 | Moving Average 7 | 5.48 | 6.25 |
| SKU-02 | Moving Average 7 | 3.34 | 4.23 |
| SKU-03 | Last Value | 4.64 | 5.20 |

### REPRODUCIBILITY

The forecasting configuration is stored separately from the notebook code.

To reproduce the forecast:

1. Use the same cleaned input dataset.
2. Load `model_config.json`.
3. Run the notebook cells in order.
4. Recreate the chronological train-test split.
5. Generate predictions using the configured models.
6. Recalculate MAE and RMSE.
7. Compare the regenerated forecast with the saved output.

With the same input data, configuration, code and execution environment, the deterministic baseline methods are expected to produce identical predictions and evaluation metrics across repeated runs.

### VALIDATION

Three validation cases were performed:

| Test | Test Case | Expected Behavior | Observed Behavior | Verdict |
|---|---|---|---|---|
| T01 | Normal input | PASS | PASS | PASS |
| T02 | Empty input | FAIL | FAIL | PASS |
| T03 | Invalid promotion | FAIL | FAIL | PASS |

All three tests passed because the observed results matched the expected behavior.

### ASSUMPTIONS

- The dataset contains synthetic demand data.
- Each SKU is processed independently.
- Observations are sorted chronologically before splitting.
- The training set contains 80% of each SKU's records.
- The testing set contains the remaining 20%.
- Promotion values must be 0 or 1.
- Forecasting models use training data only.
- Predictions remain fixed throughout each SKU's test period.

### DECISIONS

- Used an 80/20 chronological train-test split.
- Selected Moving Average 7 for SKU-01.
- Selected Moving Average 7 for SKU-02.
- Selected Last Value for SKU-03.
- Saved model settings in `model_config.json`.
- Generated predictions using the saved configuration.
- Evaluated predictions using MAE and RMSE.

### LIMITATIONS

- The dataset is synthetic and may not represent real-world demand.
- Only simple baseline forecasting methods were used.
- The forecasts use fixed predictions based on training data.
- Promotional effects were not modeled separately.
- Evaluation covers only the test period in the supplied dataset.
- Model selection is based on the comparison performed in Task 3 and is illustrative rather than production-grade.
- The results are not intended for production use.

### OUTPUT FILES
- output/task4/model_config.json
- output/task4/reproducible_forecast.csv
- output/task4/validation-results-task4.csv

==================================================
TOOLS AND TECHNOLOGIES
==================================================

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Git
- GitHub

==================================================
GENERAL ASSUMPTIONS AND LIMITATIONS
==================================================

- The practice dataset is synthetic.
- Each SKU is processed independently.
- The chronological split is performed separately for each SKU.
- The moving average uses the last seven training observations.
- Test-period actual values are not used to update predictions.
- The baselines do not explicitly model trend, seasonality or promotion effects.
- Promotion analysis describes observed error differences and does not prove causation.
- Results are based on one chronological holdout period.

END OF WORKFLOW