# Parking Garage Occupancy | Applied Machine Learning

Predicting hourly occupancy of a large commercial parking facility from calendar, weather and event variables. This repository provides the original academic report (R / Quarto) and a concise guide to the experiment.

## Results at a glance

The original report documents 17,664 training observations (18 columns, including the target `y`, the number of parked cars) and compares linear and nonlinear regressors using private competition leaderboard scores.

| Model in the original report | Reported RMSE (cars) |
| --- | ---: |
| Initial linear model (`mod_l`) | 1,289.76 |
| Linear regression with square-root target transformation (`mod_sqrt`) | 963.78 |
| Robust regression with square-root transformation (`mod_rsqrt`) | 968.48 |
| Initial random forest (`mod_rf`) | 667.17 |
| Best reported random forest (`mod_rf3`) | **578.69** |
| Alternative random forest (`mod_rf4`) | 588.70 |

The reported best random forest reduced RMSE by approximately 55% relative to the initial linear model. These are historical scores from the authors’ report, not a new experimental run or an independently verified leaderboard rank.

## Approach

1. Explore calendar, holiday, weather and event variables and the count target.
2. Fit regression models; inspect nonlinearity, heteroscedasticity, influential points and multicollinearity.
3. Compare transformed, weighted and robust regressions.
4. Fit random forests and explore engineered temporal and weather/event interaction features.
5. Compare predictive performance using competition RMSE (root mean squared prediction error).

The comparison illustrates the trade-off between interpretable linear models and more flexible nonlinear models.

## Read the report

Open [report_AML.html](report_AML.html) after downloading the file. It contains the original report, dated 27 December 2024, including diagnostic plots, model code and results tables. Start with **Methods**, **Results** and **Conclusion**.

## Reproducibility and limitations

The corresponding editable R/Quarto materials and parking datasets are in a [separate private repository](https://github.com/rodrigodacunhaconceicao/parking-occupancy-prediction), not distributed here. This public repository is a report archive, not a turnkey training pipeline; the linked private source snapshot is not the full original experiment.

For a future rerun, use time-aware validation that reflects the intended deployment horizon, ensure rolling/lag features only use inputs available at prediction time, and compare with a seasonal baseline. The leaderboard scores in the original report should not be treated as proof of performance on a later period or on another facility.

## Authors and related projects

Original academic work: **Margarida Reis, Mariana Galego and Rodrigo Conceição**. The report is unchanged. This portfolio README was clarified with AI assistance, based on the original report and its results tables.

[Multivariate Project](https://github.com/rodrigodacunhaconceicao/Multivariate-Project) is a separate academic analysis and is not part of this parking dataset.
