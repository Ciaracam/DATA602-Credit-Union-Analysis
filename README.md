# DATA602 Credit Union Delinquency Prediction

## Topic

This project looks at whether historical credit quality, financial performance, balance-sheet characteristics, and delinquency trends can be used to predict whether a U.S. credit union will have elevated loan delinquency 12 months later.

## Group Members

- Ciara Cameron
- Brandon Nguyen

## Research Question

Can historical credit quality, financial performance, balance-sheet characteristics, and delinquency trends predict whether a credit union will experience elevated loan delinquency over the next 12 months?

## Data

The project uses quarterly NCUA Call Report data from Q1 2018 through Q2 2026.

**Data Source:** [NCUA Quarterly Call Report Data](https://ncua.gov/analysis/credit-union-corporate-call-report-data/quarterly-data)

The main files used are:

- `FS220.txt`
- `FS220A.txt`

To keep the data consistent over time, the analysis was limited to credit unions with complete observations across all 34 quarters. Credit unions with fewer than 100 members in any quarter were also removed.

The final analysis includes:

- 4,127 credit unions
- 140,318 quarterly observations
- 34 quarters of data for each credit union

## Prediction Target

The goal is to predict whether a credit union's loan delinquency ratio will be above 1.25% four quarters, or 12 months, in the future.

The target is defined as:

- **1:** Future delinquency ratio is greater than 1.25%
- **0:** Future delinquency ratio is 1.25% or below

About 24.6% of the observations were classified as elevated future delinquency.

## Features

The final model uses 31 predictors based on each credit union's current financial condition and recent history.

The features include:

- Current delinquency ratio
- Prior-quarter delinquency ratios
- Four-quarter delinquency trends
- Net worth and profitability
- Loans-to-assets and loans-to-deposits
- Credit union size
- Historical 12-month growth
- Quarter-over-quarter growth
- Growth momentum

All features were created using current or historical information only.

## Modeling Approach

The data were split by time instead of randomly so the model would be trained using earlier information and evaluated on later periods.

- **Training predictors:** through Q2 2021
- **Validation predictors:** Q3 2022 through Q2 2023
- **Test predictors:** Q3 2024 through Q2 2025

Because the target looks 12 months ahead, these periods correspond to outcomes through Q2 2022 for training, Q3 2023 through Q2 2024 for validation, and Q3 2025 through Q2 2026 for testing.

Selected continuous features were capped at the 1st and 99th percentiles. The limits were calculated using the training data only and then applied to the validation and test sets.

The final model is a Gradient Boosting classifier using:

- 200 estimators
- Learning rate of 0.05
- Maximum depth of 3

Different probability thresholds were tested on the validation set. A threshold of 0.10 had the highest validation F1 score and was used for the final test evaluation.

## Baseline

A persistence baseline was also used for comparison.

The baseline assumes that if a credit union's delinquency ratio is above 1.25% now, it will still be above 1.25% 12 months later.

### Baseline Test Results

- Accuracy: 79.9%
- Precision: 66.3%
- Recall: 67.2%
- F1 Score: 66.8%

## Final Model Results

The final Gradient Boosting model achieved:

- Accuracy: 72.9%
- Precision: 52.9%
- Recall: 85.4%
- F1 Score: 65.4%
- ROC-AUC: 0.855

The Gradient Boosting model had lower accuracy, precision, and F1 score than the persistence baseline, but it had much higher recall.

The biggest difference was recall. The model identified about 85% of the credit unions that actually experienced elevated delinquency 12 months later, compared with about 67% for the baseline.

## Key Findings

Current and historical delinquency were the most important predictors in the final model.

The strongest features were:

1. Current delinquency ratio
2. Four-quarter rolling average delinquency
3. Delinquency ratio four quarters earlier
4. Prior-quarter delinquency ratio
5. Four-quarter maximum delinquency

Overall, current delinquency and recent delinquency trends were the most useful for predicting which credit unions would have elevated delinquency 12 months later.

## Repository Files

- `Credit_Union_Delinquency_Prediction.ipynb` - main analysis notebook
- `download_data.ipynb` - downloads and extracts the NCUA Call Report data
- `requirements.txt` - required Python packages
- `README.md` - project overview and results

## Reproducing the Analysis

1. Clone or download the repository.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Open `download_data.ipynb` and run all cells to download and extract the NCUA data.
4. Open `Credit_Union_Delinquency_Prediction.ipynb`.
5. Run the notebook from top to bottom.

## Limitations

This project only uses variables available in the NCUA Call Reports. Other factors that may affect future delinquency, such as local economic conditions, borrower-level information, or changes in lending standards, were not included.

The analysis also only includes credit unions with complete data across all 34 quarters and at least 100 members in every quarter. Because of that, the results may not represent very small, newly formed, merged, or closed credit unions.

The model can identify patterns connected to future elevated delinquency, but it does not show that any individual feature directly causes delinquency to increase.