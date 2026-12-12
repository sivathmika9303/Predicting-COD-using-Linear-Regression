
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
Test multiple process variables using multivariable linear regression and compare performance with time-series cross-validation.\



## Dataset Source and Attribution

The data used in this project comes from the Water Treatment Plant dataset, published by Manel Poch in 1993 and hosted by the UCI Machine Learning Repository.

**Original dataset citation:**

Poch, M. (1993). *Water Treatment Plant* [Dataset]. UCI Machine Learning Repository.

- Dataset page: https://archive.ics.uci.edu/dataset/106/water+treatment+plant
- DOI: https://doi.org/10.24432/C5FS4C
- Licence: Creative Commons Attribution 4.0 International (CC BY 4.0)

**Data preparation:** The dataset used in this experiment was cleaned and prepared for modelling. The resulting dataset contains 487 rows and 8 columns. The original UCI dataset contains 527 instances.
