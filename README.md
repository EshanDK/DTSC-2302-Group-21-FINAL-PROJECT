# Can Money Buy Wins? (DTSC 2302 Group 21)

**Group:** Ryan Williams, Eshan Khandekar, Will Arboscello

**Research question:** Does a metro area's real GDP per capita improve predictions of an MLB team's season
win % beyond what payroll and population already explain?

## How to run
1. Install Python 3.10+ and, in VS Code, the **Python** and **Jupyter** extensions.
2. Install packages once: `pip install -r requirements.txt`
3. Run `mlb_models.ipynb` top to bottom (it builds `data/team_seasons.csv`), then `eda.ipynb`.
   The first run downloads FRED data (internet needed once, no API key); after that `data/metro_gdp.csv` is reused.

## Files
| File | What it is |
|---|---|
| `mlb_models.ipynb` | Main notebook: builds the dataset → baselines → Ridge Regression, Random Forest, Gradient Boosting → accuracy comparison → feature importance → error analysis → robustness check |
| `eda.ipynb` | Exploratory analysis: summary statistics, correlations, exclusions and missing values, 5 EDA charts |
| `Datasets.md` | Where every dataset comes from and what we use it for |
| `requirements.txt` | Python packages to install |

**`data/`**
| File | What it is |
|---|---|
| `teams.csv` | Input: wins and losses, 2001–2016 (Lahman Baseball Database, SABR) |
| `salaries.csv` | Input: player salaries, 2001–2016 (Lahman) |
| `metro_gdp.csv` | Input: real GDP and GDP per capita by metro, 2001–2017 (FRED/BEA; downloaded on first run, then reused) |
| `team_seasons.csv` | Created: final merged dataset, 432 team-seasons, 2002–2016 |
| `model_results.csv` | Created: test accuracy (MAE, RMSE, R²) of the baselines and three models |
| `feature_importance.csv` | Created: feature importance from Random Forest and Gradient Boosting |
| `ridge_test_errors.csv` | Created: Ridge's prediction and error for each test team-season |

**`figures/`** (300 dpi; `eda` charts come from `eda.ipynb`, `model` charts from `mlb_models.ipynb`, numbered in the order they appear)
| File | What it shows | On poster |
|---|---|---|
| `eda1_payroll_vs_win_pct.png` | Relative payroll vs. win % (r = 0.41) | Fig 1 |
| `eda2_gdp_per_capita_vs_win_pct.png` | Metro GDP per capita vs. win % (r = 0.14) | Fig 2 |
| `eda3_win_pct_distribution.png` | Distribution of season win % | |
| `eda4_population_log_transform.png` | Metro population before and after the log transform | |
| `eda5_correlation_heatmap.png` | Correlations between all model inputs | |
| `model1_ridge_coefficients.png` | Ridge coefficients (effect of each input) | |
| `model2_forest_importance.png` | Random Forest feature importance | |
| `model3_boosting_feature_sets.png` | Gradient Boosting error as variables are added | Fig 4 |
| `model4_accuracy_comparison.png` | Average miss of baselines vs. the three models | Fig 3 |
| `model4_accuracy_table.png` | Same results as a table (MAE, RMSE, R²); made for the poster from `model_results.csv` | Table |
| `model5_feature_importance.png` | Feature importance, Random Forest vs. Gradient Boosting | Fig 5 |
| `model6_ridge_predicted_vs_actual.png` | Ridge predicted vs. actual win %, big vs. small cities | |
| `model7_ridge_rolling_forecast.png` | Ridge error by season with and without GDP per capita | |

## Key decisions
- One row = one team in one season. Toronto and Montreal excluded (no U.S. GDP data): 450 → 432 team-seasons. No missing values remain.
- No leakage: last season's win %, last year's GDP and population, and the season's payroll (mostly set before the season).
- Time-based split: train 2002–2012 (316 rows), test 2013–2016 (116 rows), plus a rolling year-by-year check (2008–2016).
- `random_state=42` for reproducible results.
