# Gold Recovery Prediction

Machine learning project to predict gold recovery rates in an industrial gold extraction process using data preprocessing, time-series cross-validation, and regression models.

## Project Overview

This project analyzes data from a gold extraction and purification process and develops regression models to predict recovery at two stages:

- **Rougher recovery:** `rougher.output.recovery`
- **Final recovery:** `final.output.recovery`

The objective is to evaluate how well process measurements can predict gold recovery and compare different regression algorithms using a validation strategy that preserves the chronological order of observations.

## Industrial Process

The ore is processed through flotation and two purification stages. The workflow produces a rougher concentrate and rougher tails during flotation, followed by a final concentrate and additional tails after purification. The notebook explores changes in metal concentrations throughout these stages and uses process measurements as model features.

## Repository Structure

```text
gold-recovery-prediction/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── gold_recovery_prediction.ipynb
└── images/
```

## Dataset

The analysis uses three datasets:

- `gold_recovery_train.csv` — training observations.
- `gold_recovery_test.csv` — test observations.
- `gold_recovery_full.csv` — the complete dataset, including training and test observations.

The CSV files are loaded directly from the dataset URLs in the notebook. They are not included in this repository.

## Workflow

1. **Data loading and validation:** inspect dataset dimensions, data types, missing values, duplicate dates, and feature availability.
2. **Recovery validation:** independently calculate recovery and compare it with the supplied target values using mean absolute error (MAE).
3. **Exploratory data analysis:** examine metal concentrations, feed characteristics, reagent distributions, and differences between training and test data.
4. **Preprocessing:** sort observations chronologically, forward-fill missing predictor values, and exclude records that do not meet the concentration threshold.
5. **Model development:** train linear regression, decision tree, and random forest regressors.
6. **Model selection:** use five-fold `TimeSeriesSplit` cross-validation and a combined sMAPE metric.
7. **Final evaluation:** evaluate the selected model on the filtered test observations.

## Evaluation Metric

The project uses symmetric Mean Absolute Percentage Error (sMAPE) for both targets. The combined score weights rougher recovery at 25% and final recovery at 75%:

\[
sMAPE_{combined}=0.25(sMAPE_{rougher})+0.75(sMAPE_{final})
\]

Lower values indicate better predictive performance.

## Results

| Model | Best configuration | Cross-validation sMAPE |
|---|---|---:|
| Linear Regression | Default | 11.46 |
| Decision Tree Regressor | `max_depth=1` | 9.20 |
| Random Forest Regressor | `max_depth=1`, `n_estimators=50` | **9.05** |

The `RandomForestRegressor` achieved the best cross-validation result. Its combined sMAPE on the filtered test set was **7.13**.

## Methodological Consideration

The test dataset does not contain the output-concentration columns used in the observation-cleaning criterion. To apply the same criterion to both datasets, the notebook retrieves those columns from the full dataset by matching records on `date`. They are used only to select test observations and are not included as model features.

This means that test-set selection depends on information that would not ordinarily be available at prediction time. Consequently, the reported test sMAPE of 7.13 describes performance on a retrospectively filtered sample; it should not be interpreted as a fully deployment-realistic estimate. This limitation is considered when discussing the results.

## Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/<your-username>/gold-recovery-prediction.git
   cd gold-recovery-prediction
   ```

2. Create and activate a virtual environment (recommended).

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/gold_recovery_prediction.ipynb` and run the cells in order.

## Author

**Dilan Soriano**

[GitHub](https://github.com/)
