# NHL Ranking Prediction: Question 1

## Objective

Predict the final NHL regular season ranking before the season starts using historical information. Compare standardized points per game and negative standardized rank as regression targets. Reconstruct the conference rankings using the existing division rules.

## Methodology

The project follows CRISP-DM and contains five notebooks:

1. Business Understanding: requirements and objectives.
2. Data Understanding: statistical and visual analysis.
3. Data Preparation: integration, cleaning, historical features and selection.
4. Modelling: model comparison and Optuna tuning.
5. Evaluation: validation, historical tests and official 2010 prediction.

Linear Regression, KNN Regressor, Random Forest and Gradient Boosting retain the original eight lagged candidate features, correlation filtering and RFE. Ridge Regression is an alternative pipeline that replaces six lagged predictors with averages of the last two observed franchise seasons. It keeps the two season points lag and momentum, skips correlation filtering and uses RFE to select five features. Both preparations fit KNN imputation and feature selection only on training data. The two targets and both baselines are retained.

## Experimental setup

| Stage | Seasons |
|---|---|
| Tuning | 1993 to 2001 |
| Validation | 2002 to 2006 (2004 excluded) |
| Historical test | 2007 to 2009 |
| Official prediction | 2010 |

Optuna uses separate studies for each target and model. The original search spaces and trial budgets are retained. The Ridge study evaluates alpha values 1, 10 and 30. There are 152 trials in total. The original models use TPE with seed 42, so trials may repeat. The model and target are selected by mean validation MRE. Ties are resolved by preferring interpretable linear models, then lower tuning MRE, then alphabetical order. This rule was introduced in a retrospective revision after earlier test results had been seen. The test is not a new independent assessment.

## How to run

Install dependencies:

```bash
python3 -m pip install -r requirements.txt
```

If the notebook kernel reports `ModuleNotFoundError: No module named 'optuna'`, run the following in a notebook cell, restart the kernel and run all cells again:

```python
%pip install optuna==4.8.0
```

Open `notebooks/taskA/05_evaluation.ipynb` in Jupyter and run all cells. It runs `04_modelling.ipynb`, which runs `03_data_preparation.ipynb`. Notebooks 01 and 02 document the earlier phases.

The tuning results, validation comparison, test summary and conference errors are displayed as tables in the notebooks instead of separate CSV files.

Outputs in `outputs/taskA`:

- `q1_processed.csv`: prepared historical data.
- `historical_test_2007_2009.csv`: annual metrics and both baselines.
- `historical_backtest_all_years.csv`: additional retrospective comparison of both models and baselines.
- `official_2010_ranking.csv`: 30 official team predictions.

## Results

The selected configuration is Ridge Regression with the points target (alpha=30), with validation MRE 3.0500. The historical test mean MRE is 3.4889, compared with 3.6000 for the previous season baseline and 4.1556 for the three season baseline. It beats the previous season baseline in 2/3 seasons and the three season baseline in 3/3 seasons. These are retrospective results. The 2010 outcomes are not supplied, so the project does not calculate the official prediction error. See `RESULTS.md` for the detailed results and limitations.

The additional historical check covers 82 seasons from 1927 to 2009. With fixed configurations, the mean annual MRE is 1.8669 for Ridge and 1.9100 for Random Forest. This retrospective comparison is not used to select the official model.
