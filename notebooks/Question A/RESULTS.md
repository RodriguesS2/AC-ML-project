# Results — Question 1

## 1. Experimental Setup

All model fitting, KNN imputation and feature selection use only data from before the evaluated season. The evaluation uses chronological splits:

| Stage | Seasons |
|---|---|
| Hyperparameter tuning | 1993–2001 |
| Model-family validation | 2002–2006 (2004–05 cancelled) |
| Historical test | 2007, 2008, 2009 |
| Official prediction | 2010 |

Each test season is evaluated using an expanding training window. **Model selection uses validation MRE, not the test seasons.** The 2008 season was already examined in the earlier version of this project, so the new three-season evaluation is an expanded historical assessment rather than a completely untouched blind test.

## 2. Model Validation

| Algorithm | Mean validation MRE | Mean RMSE | Mean R² |
|---|---:|---:|---:|
| **Random Forest** | **3.0500** | **0.8145** | **0.3116** |
| Gradient Boosting | 3.1000 | 0.8144 | 0.3116 |
| Linear Regression | 3.1500 | 0.8250 | 0.2923 |
| KNN Regressor | 3.3333 | 0.8351 | 0.2768 |

Random Forest is selected based on the lowest validation Mean Rank Error (MRE). Its validation MRE was 3.0500, versus 3.3667 for the persistence baseline, outperforming it in 3 of 4 validation seasons. The paired t-test (p = 0.2252) and Wilcoxon test (p = 0.3750) do not provide evidence of a statistically significant difference.

## 3. Historical Test — Three Seasons

| Season | Random Forest MRE | Baseline MRE | MRE improvement | RF Spearman | Baseline Spearman | RF Top 8 | Baseline Top 8 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2007 | 4.0667 | 4.1333 | +1.61% | 0.3286 | 0.2750 | 11/16 | 11/16 |
| 2008 | 3.4667 | 3.1333 | −10.64% | 0.4911 | 0.5464 | 10/16 | 11/16 |
| 2009 | 3.8667 | 3.5333 | −9.43% | 0.4679 | 0.4929 | 10/16 | 9/16 |
| **Mean** | **3.8000** | **3.6000** | **−5.56% overall** | **0.4292** | **0.4381** | **10.33/16** | **10.33/16** |
| **Standard deviation** | **0.3055** | **0.5033** | — | **0.0879** | **0.1438** | **0.5774** | **1.1547** |

The standard deviations are **sample standard deviations across the three seasonal values** (ddof=1), and describe variability rather than statistical significance. The overall improvement compares the two mean MRE values, not the mean of the three percentage changes.

The model beat the persistence baseline in **1 of 3** test seasons. Its MRE was more stable across those three seasons, but its average error was higher than the baseline's. The baseline had slightly better mean Spearman, while average Top 8 identification was identical.

Other regression metrics for the selected model:

| Season | RMSE | R² |
|---|---:|---:|
| 2007 | 0.8683 | 0.2201 |
| 2008 | 0.8294 | 0.2884 |
| 2009 | 0.8732 | 0.2113 |

The original detailed 2008 example remains in the Evaluation notebook for feature importance, train/test comparisons, fit times, rankings and diagnostic interpretation. The expanded evaluation tables and model-vs-baseline plot use all three test years.

## 4. Official 2010 Prediction

Random Forest was retrained on historical data through 2009 to predict the final conference rankings for **30 teams** in 2010. The official predictions are **unchanged** from the original project after this evaluation-only modification.

**Predicted Eastern Conference Top 3:** Washington Capitals, New Jersey Devils, Buffalo Sabres.

**Predicted Western Conference Top 3:** San Jose Sharks, Chicago Blackhawks, Vancouver Canucks.

Complete ranking: `outputs/taskA/official_2010_ranking.csv`.

## 5. Conclusions and Limitations

Random Forest retains the lowest average validation MRE of the four tuned algorithms. However, the expanded 2007–2009 historical test shows that **the simple persistence baseline has lower average MRE (3.6000 vs 3.8000)**. Consequently, the additional complexity of Random Forest is not justified by superior average test accuracy in these seasons.

The Random Forest test MRE has lower season-to-season standard deviation (0.3055 vs 0.5033), but **three observations are too few** to infer stable long-term superiority from that difference. No statistical superiority is claimed. The 2008 results were already inspected in earlier versions, so the current assessment is not entirely blind. Historical NHL rule changes and roster/league evolution may also affect generalization.

The official 2010 test-season dataset does not provide the completed standings, so final-season error metrics for 2010 cannot be calculated from the supplied data.
