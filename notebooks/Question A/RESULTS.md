# Results: Question 1

## 1. Experimental setup

Tuning uses 1993 to 2001, validation uses 2002, 2003, 2005 and 2006, and the historical test uses 2007 to 2009. Each season is evaluated using training data from earlier seasons. KNN imputation and RFE are fitted only on training data. The original four models also use the correlation filter. Ridge uses six averages of the last two observed franchise seasons plus the original two season points lag and momentum, with RFE selecting up to five features. This evaluates an alternative pipeline, not the isolated effect of regularization.

Optuna runs 76 trials per target (152 total), with the original categorical search spaces and TPE seed 42. The three Ridge alpha values (1, 10 and 30) are queued once each. TPE may revisit configurations for the other models. The two targets use higher scores for better performance.

## 2. Validation

| Model | Points target MRE | Ranking target MRE |
|---|---:|---:|
| Linear Regression | 3.1500 | 3.1500 |
| Ridge Regression | 3.0500 | 3.0833 |
| KNN Regressor | 3.3333 | 3.2667 |
| Random Forest | 3.0500 | 3.1500 |
| Gradient Boosting | 3.1000 | 3.0833 |

Selected configuration: **Ridge Regression with the points target (alpha=30)**, validation MRE 3.0500. Validation ties are resolved by preferring a linear model, then tuning MRE, then alphabetical order. This selection rule was introduced during retrospective development, after earlier test results had been examined. The same seasons are not an independent test of the revised pipeline.

The previous season baseline has validation MRE 3.3667. The three season baseline has validation MRE 3.4333. The selected configuration beats the previous season baseline in 3/4 validation seasons. The paired t-test gives p = 0.1790 and the Wilcoxon test gives p = 0.2500.

## 3. Historical test

The previous season baseline uses standardized points per game from the last recorded franchise season. The additional baseline averages standardized points per game from the previous three observed franchise seasons. Both use zero for teams without history and the same ranking rules as the model.

| Season | Model MRE | Baseline 1 | Baseline 3 | Improvement vs B1 | Improvement vs B3 |
|---|---:|---:|---:|---:|---:|
| 2007 | 3.5333 | 4.1333 | 4.3333 | +14.52% | +18.46% |
| 2008 | 3.4667 | 3.1333 | 4.2667 | -10.64% | +18.75% |
| 2009 | 3.4667 | 3.5333 | 3.8667 | +1.89% | +10.34% |
| Mean | 3.4889 | 3.6000 | 4.1556 | +3.09% | +16.04% |
| Standard deviation | 0.0385 | 0.5033 | 0.2524 | | |

The selected model beats the previous season baseline in 2/3 seasons (0 ties) and the three season baseline in 3/3 seasons (0 ties). The standard deviations use ddof=1 and describe variation across the three seasonal errors, not uncertainty intervals.

| Season | Model RMSE | Model R² | Model Spearman | B1 Spearman | B3 Spearman | Model Top 8 | B1 Top 8 | B3 Top 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 2007 | 0.8493 | 0.2538 | 0.4232 | 0.2750 | 0.2143 | 12/16 | 11/16 | 10/16 |
| 2008 | 0.8702 | 0.2166 | 0.4696 | 0.5464 | 0.2089 | 10/16 | 11/16 | 9/16 |
| 2009 | 0.8567 | 0.2408 | 0.5500 | 0.4929 | 0.3732 | 10/16 | 9/16 | 10/16 |

## 4. Conference errors

| Season | Conference | Model MRE | Baseline 1 | Baseline 3 |
|---|---|---:|---:|---:|
| 2007 | EC | 4.9333 | 5.4667 | 5.8667 |
| 2007 | WC | 2.1333 | 2.8000 | 2.8000 |
| 2008 | EC | 2.9333 | 2.1333 | 4.5333 |
| 2008 | WC | 4.0000 | 4.1333 | 4.0000 |
| 2009 | EC | 2.8000 | 3.2000 | 3.2000 |
| 2009 | WC | 4.1333 | 3.8667 | 4.5333 |

Conference results show differences hidden by the overall MRE. With only three seasons, they do not demonstrate persistent conference effects.

## 5. Official 2010 prediction

The selected model is refitted with 1265 historical team season observations through 2009. Its final features are `h2_league_pts_per_game`, `h2_goal_diff_per_game`, `h2_num_coaches`, `prev_2y_league_pts_per_game`, `pts_momentum`. The 30 predictions are generated using the same feature preparation as historical folds. No completed 2010 outcomes are supplied.

**EC Top 3:** Washington Capitals, New Jersey Devils, Boston Bruins.
**WC Top 3:** Chicago Blackhawks, San Jose Sharks, Vancouver Canucks.

Full ranking: `outputs/taskA/official_2010_ranking.csv`.

## 6. Conclusions and limitations

Ridge Regression was selected as the final model, using five features and L2 regularization with alpha = 30. The model achieved a Mean Rank Error of 3.0500 on validation and 3.4889 on the historical test seasons, improving upon the baseline of 3.6000. The historical evaluation across 82 seasons resulted in an average Mean Rank Error of 1.8669.

The results should be interpreted with caution due to the limited number of validation and test seasons, overlapping training periods and changes in league structure. Since exploratory experiments included the historical test seasons, further evaluation on unseen seasons is needed to confirm the generalization of the model. The official 2010 prediction error cannot be calculated from the supplied data.

## 7. Additional historical check

The two fixed points target configurations are refitted using only data before each of the 82 eligible seasons (1927 to 2009). The first seasons are excluded until 50 training observations exist.

| Period | Seasons | Random Forest | Ridge Regression | Baseline 1 | Baseline 3 |
|---|---:|---:|---:|---:|---:|
| All eligible seasons | 82 | 1.9100 | 1.8669 | 1.9563 | 2.0402 |
| 1993 to 2001 | 9 | 2.6763 | 2.6806 | 2.7934 | 2.8538 |
| 2002 to 2006 | 4 | 3.0500 | 3.0500 | 3.3667 | 3.4333 |
| 2007 to 2009 | 3 | 3.8000 | 3.4889 | 3.6000 | 4.1556 |
| 1993 to 2009 | 16 | 2.9804 | 2.9245 | 3.0880 | 3.2428 |

Pooled team level MRE: Random Forest 2.2765, Ridge Regression 2.2420, Baseline 1 2.3556, Baseline 3 2.4609.

This check is retrospective because the fixed configurations were chosen during development using seasons that follow some of the early evaluation years. Older seasons also had fewer teams and different ranking structures.
