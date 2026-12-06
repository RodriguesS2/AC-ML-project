# Results — Question 1

## 1. Experimental Setup

The evaluation follows a chronological split to prevent data leakage.

| Stage | Seasons |
|---|---|
| Hyperparameter tuning | 1993–2001 |
| Model validation | 2002–2007 |
| Independent test | 2008 |
| Official prediction | 2010 |

The cancelled 2004–05 NHL season is excluded.

## 2. Model Validation

| Algorithm | MRE | RMSE | R² |
|---|---:|---:|---:|
| **Random Forest** | **3.2533** | **0.8253** | **0.2933** |
| Gradient Boosting | 3.2933 | 0.8259 | 0.2920 |
| Linear Regression | 3.3600 | 0.8335 | 0.2781 |
| KNN Regressor | 3.4533 | 0.8412 | 0.2664 |

Random Forest achieved the lowest validation MRE and was selected as the final model.

- **Random Forest MRE:** 3.2533
- **Baseline MRE:** 3.5200
- **Improvement:** 7.58%
- **Seasons outperforming baseline:** 4/5

The improvement was not statistically significant (paired t-test p = 0.1890; Wilcoxon p = 0.1875).

## 3. Independent Test — 2008

| Model | MRE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest | 3.4667 | 0.8294 | 0.2884 |
| Baseline | **3.1333** | — | — |

The baseline outperformed Random Forest in 2008.

Additional ranking metrics:

| Metric | Random Forest | Baseline |
|---|---:|---:|
| Mean conference Spearman | 0.4911 | 0.5464 |
| Correct Top 8 teams | 10/16 | 11/16 |

## 4. Official 2010 Prediction

The selected Random Forest was retrained using historical data through 2009 to predict the 2010 season.

The prediction includes **30 teams**, ranked separately within the Eastern and Western Conferences.

**Predicted Eastern Conference Top 3:**

1. Washington Capitals
2. New Jersey Devils
3. Buffalo Sabres

**Predicted Western Conference Top 3:**

1. San Jose Sharks
2. Chicago Blackhawks
3. Vancouver Canucks

The complete ranking is saved in `outputs/taskA/official_2010_ranking.csv`.

## 5. Conclusions and Limitations

Random Forest achieved the best validation MRE among the four algorithms and improved upon the baseline in four of five validation seasons.

However, it did not outperform the baseline in the independent 2008 test. The validation improvement was also not statistically significant.

The independent test covers only one historical season, limiting conclusions about generalization.

The official 2010 dataset contains no final standings, so its prediction error cannot be calculated from the supplied data.