# Predicting Delhi Air Quality (AQI)

Delhi has some of the worst air in the world. Using four years of daily pollution data (1,461 days), this project answers two questions:

1. **How accurately can we predict the daily Air Quality Index (AQI)** from pollutant readings?
2. **Can we flag hazardous days (AQI above 300) in advance** so authorities can issue health warnings?

**[View the interactive dashboard](https://meenakshirajeev55.github.io/delhi-aqi/dashboard/)**

*Individual project for INFO 4390, University of Denver. Built in R with tidymodels and published as a Quarto dashboard.*

## Results

### Predicting the AQI value

| Model | RMSE | MAE | R-squared |
|---|---:|---:|---:|
| Linear regression | 38.34 | 28.86 | 0.869 |
| Ridge regression | 38.62 | 29.77 | 0.870 |
| Tuned regression tree | 36.50 | 26.23 | 0.881 |
| **Random forest** | **33.58** | **23.89** | **0.901** |

- **The random forest explains 90% of the variation in AQI** and is off by about 24 AQI points on a typical day. Compared with linear regression, it cuts the error (RMSE) by 12%.
- **Ridge regression didn't help.** Cross-validation picked a penalty close to zero, so overlapping pollutant readings weren't actually a problem.
- **The real issue was nonlinearity.** Residual plots showed a curved pattern at high AQI levels, and the tree-based models fixed it.

### Flagging hazardous days (AQI above 300)

| Model | Cut-off | Sensitivity | Precision | Specificity | ROC AUC |
|---|---:|---:|---:|---:|---:|
| Logistic regression | 0.50 | 72.9% | 86.9% | 96.0% | 0.954 |
| Logistic regression | 0.19 | **94.1%** | 65.7% | 81.9% | 0.954 |
| Random forest | 0.50 | 72.9% | 81.9% | 94.1% | 0.947 |
| **Random forest** | **0.25** | **88.1%** | **71.2%** | 86.9% | 0.947 |

- **The default cut-off misses too many bad days.** At 0.5, both models miss 27% of hazardous days, which is a real problem for a public health warning.
- **Lowering the cut-off fixes most of that.** The random forest at 0.25 catches 88% of hazardous days, and 71% of its alerts are real.
- **If missing a hazardous day is unacceptable,** logistic regression at 0.19 catches 94%, but it raises more false alarms.

### What drives Delhi's AQI

- **PM2.5 and PM10 (fine particulate matter) are the dominant predictors** in every model. That points policy toward traffic, construction dust and industrial emissions.
- **Winter is a significant predictor,** which supports the idea that Delhi's air gets worse in the winter months.
- **SO2 and holidays added almost no predictive value.**

## Approach

1. **Data.** 1,461 days of readings for PM2.5, PM10, NO2, SO2, CO and ozone, plus a holiday flag. I added a winter indicator (December to February).
2. **Exploration.** Distributions, a correlation matrix and pairwise plots. PM2.5 and PM10 are highly correlated with each other.
3. **Fair testing.** Every model was tested on a 70/30 train/test split. Hyperparameters were tuned with 10-fold cross-validation on the training data only.
4. **Models.** For predicting the AQI value, I moved from simple to flexible models: linear regression, ridge regression, a tuned regression tree, then a tuned random forest. For flagging hazardous days, I used logistic regression and a tuned random forest, with a split that keeps the same share of hazardous days in both sets.
5. **Class balance.** 27% of days are hazardous. I tested SMOTE oversampling, but it didn't change the results, so I kept the natural balance and adjusted the cut-off instead.
6. **Avoiding data leakage.** AQI itself was removed when predicting hazardous days, because the hazardous label is calculated from it.

## Files

| File | What it is |
|---|---|
| `analysis/PredictingDelhiAQI.qmd` | Full analysis and dashboard source (Quarto + R) |
| `analysis/add_winter_indicator.qmd` | Data prep: adds the winter flag |
| `analysis/styles.css` | Dashboard styling |
| `dashboard/index.html` | Rendered interactive dashboard |
| `data/README.md` | Where to download the data |

## Run it

1. Download the data (see `data/README.md`).
2. Run `analysis/add_winter_indicator.qmd`.
3. Render the dashboard: `quarto render analysis/PredictingDelhiAQI.qmd`.

R packages: tidymodels, ranger, rpart, glmnet, vip, GGally, ggcorrplot, plotly, performance, knitr.

## Data source

[Delhi Air Quality Dataset](https://www.kaggle.com/datasets/kunshbhatia/delhi-air-quality-dataset), Kaggle.
