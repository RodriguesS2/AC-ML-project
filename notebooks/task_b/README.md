# Task B: Predicting In-Season Coach Changes

Before an NHL season starts, flag the teams most likely to change head coach during that season. The work follows the CRISP-DM phases, one folder per phase:

| Folder | Notebook | Contents |
|---|---|---|
| `1_business_understanding` | `business_understanding.ipynb` | Business goal, data-mining objective and modeling approach |
| `2_data_understanding` | `data_understanding.ipynb` | Coach changes against momentum, prior performance, franchise prestige, coach tenure, playoff results, coaching history and playoff droughts |
| `3_data_preparation` | `data_preparation.ipynb` | Data integration, target construction and audit, data quality, feature engineering and predictor checks |
| `4_predictive_modeling` | `predictive_modeling.ipynb` | Modeling iterations 4.1–4.8, the evaluation of the final model (Section 5) and the 2010 test-season forecast (Section 6) |

## Run order

1. `2_data_understanding/data_understanding.ipynb` runs on its own.
2. `3_data_preparation/data_preparation.ipynb` writes `q2_processed.csv` (1917–2009, with the target), `q2_test_season.csv` (the 2010 test season, features only) and `q2_feature_groups.json` to the repository root.
3. `4_predictive_modeling/predictive_modeling.ipynb` reads those files, so run it after the Data Preparation notebook. Its last section writes the 2010 forecast to `q2_test_season_predictions.csv`.

The Business Understanding notebook has no code.
