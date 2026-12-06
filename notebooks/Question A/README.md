# NHL Ranking Prediction — Question 1

## Objective

The goal is to predict the final NHL regular-season ranking before the season begins, using only historical data.

Regression models predict team performance, which is then converted into conference rankings according to NHL division rules.

## Methodology

The project follows **CRISP-DM** and is divided into five notebooks:

1. **Business Understanding:** problem definition and requirements.
2. **Data Understanding:** statistical analysis and visualization.
3. **Data Preparation:** data integration, cleaning, feature engineering and selection.
4. **Modelling:** algorithm comparison and hyperparameter tuning.
5. **Evaluation:** validation, three-season historical test, baseline comparison and official 2010 prediction.

The models are Linear Regression, KNN Regressor, Random Forest and Gradient Boosting. Feature selection combines correlation filtering and Recursive Feature Elimination (RFE), fitted chronologically without using future evaluation seasons.

## Experimental Setup

| Stage | Seasons |
|---|---|
| Hyperparameter tuning | 1993–2001 |
| Model selection | 2002–2006 (excluding cancelled 2004–05) |
| Historical test | 2007–2009 |
| Official prediction | 2010 |

The test uses expanding historical windows for each evaluated season, with the baseline computed separately for each year. Random Forest is selected from validation only. The evaluation reports year-by-year MRE, RMSE, R², Spearman, Top 8, persistence baseline, and across-year MRE mean and sample standard deviation. The original 2008 detailed diagnostics (fit time, feature importance and overfitting) are retained.

## How to Run

Install dependencies:

```bash
python3 -m pip install -r requirements.txt
```

Open `notebooks/taskA/05_evaluation.ipynb` in Jupyter and run all its cells. It runs `04_modelling.ipynb`, which in turn runs `03_data_preparation.ipynb`. Notebooks `01` and `02` document the earlier CRISP-DM phases.

The evaluation writes:

- `outputs/taskA/historical_test_2007_2009.csv` — annual metrics and baseline comparison.
- `outputs/taskA/historical_test_summary.csv` — mean and sample standard deviation.
- `outputs/taskA/official_2010_ranking.csv` — official predicted rankings.

## Results and Limitations

The selected Random Forest has validation MRE 3.0500. Over the three historical test seasons it achieves mean MRE 3.8000 (SD 0.3055), compared with baseline MRE 3.6000 (SD 0.5033), and beats the baseline in 1/3 years. **A more complex model is not necessarily more accurate than the baseline.** The 2008 season was examined in an earlier version, so the expanded historical test is not a completely untouched blind evaluation.

The official 2010 ranking remains unchanged; no completed 2010 standings are supplied to evaluate its true error. Detailed figures and conclusions are in `RESULTS.md`.
