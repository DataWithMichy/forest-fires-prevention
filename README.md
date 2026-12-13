# forest-fires-prevention
# Forest Fires Prevention

Predicting fire size and risk using the UCI Forest Fires dataset, following CRISP-DM.

**Author:** Michelle Owino

## Objectives
- Identify factors that affect burned area.
- Build regression and classification models.
- Recommend ways to reduce wildfire risk.

## Methods
EDA, Multiple Linear Regression (quadratic, interaction, and dummy terms),
diagnostics, Ridge, Lasso, Logistic Regression, and VIF.

## Key Results
| Model | Result |
|---|---|
| Best OLS model | R² 0.061 |
| Ridge | Test MSE 2.147 |
| Logistic Regression | Accuracy 0.567, recall 0.673, F1 0.609 |

Fire size is hard to predict from weather data alone. The classification model can
support early risk screening but should not replace expert judgement.

## How to Run
    pip install ucimlrepo pandas numpy matplotlib seaborn statsmodels scikit-learn
    jupyter notebook forest_fires_analysis.ipynb

## Data Source
P. Cortez and A. Morais (2007),
[UCI Forest Fires Dataset](https://archive.ics.uci.edu/dataset/162/forest+fires).
