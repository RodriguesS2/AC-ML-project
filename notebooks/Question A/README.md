# NHL Ranking Prediction — Question 1

## Objective

The goal is to predict the final NHL regular-season ranking before the season begins, using only historical data.

Regression models predict team performance, which is then converted into conference rankings according to NHL division rules.

## Methodology

The project follows the **CRISP-DM** methodology and is divided into five notebooks:

1. **Business Understanding:** problem definition and requirements.
2. **Data Understanding:** statistical analysis and visualization.
3. **Data Preparation:** data integration, cleaning, feature engineering and selection.
4. **Modelling:** algorithm comparison and hyperparameter tuning.
5. **Evaluation:** model evaluation and official 2010 ranking prediction.

Four regression algorithms are evaluated: Linear Regression, KNN, Random Forest and Gradient Boosting.

Feature selection combines correlation filtering and Recursive Feature Elimination (RFE).

## Experimental Setup

The evaluation follows a chronological approach to avoid data leakage.

| Stage | Seasons |
|---|---|
| Hyperparameter tuning | 1993–2001 |
| Model selection | 2002–2007 |
| Historical test | 2008 |
| Official prediction | 2010 |

The cancelled 2004–05 NHL season is excluded.

Random Forest was selected based on validation performance.

The evaluation includes MRE, RMSE, R², Spearman correlation, Top 8 overlap, baseline comparison, overfitting analysis, training time and feature importance.

## How to Run

Install the dependencies:

```bash
python3 -m pip install -r requirements.txt
```

Run the five notebooks in order, from `01_business_understanding.ipynb` to `05_evaluation.ipynb`.

The final notebook generates the official prediction in `outputs/taskA/official_2010_ranking.csv`.

## Results

The model is evaluated on the independent historical test season of 2008. It is then retrained using the available historical data through 2009 to predict the 2010 season.

The official 2010 dataset does not contain final standings, so its prediction error cannot be calculated from the supplied data.

Detailed results are available in `RESULTS.md`.

## Limitations

The historical test uses only one season, limiting the conclusions about generalization. All predictive features use information from previous seasons to prevent temporal data leakage.