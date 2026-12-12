
# Experiment 01: Single-Variable Linear Regression

## Objective
Predict outlet COD using inlet COD with ordinary least-squares linear regression on real wastewater treatment plant data.

## Dataset
- Observations after cleaning: 487
- Columns: 8
- Training observations: 389
- Test observations: 98
- Split method: Chronological 80/20 split

## Test Results
- R²: 0.071
- MAE: 20.779
- RMSE: 25.405
- Training-mean baseline MAE: 24.277

## Time-Series Cross-Validation
- Folds: 5
- Average MAE: 25.83
- Average R²: -0.216

## Interpretation
Inlet COD alone was not sufficient to predict outlet COD reliably. The model performed better than the training-mean baseline on test MAE, but its low test R² and negative average cross-validation R² indicate limited predictive performance and inconsistency across time periods.

## Next Experiment
Test multiple process variables using multivariable linear regression and compare performance with time-series cross-validation.
