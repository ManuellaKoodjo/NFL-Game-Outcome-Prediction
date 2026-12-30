# Predicting NFL Game Outcomes Using Machine Learning

**Fall 2025 · Python for Data Science · Kennesaw State University**

**Team:** Geselle Coleman, Wasif Mostofa, and Manuella Naoussi

## Project Overview

This collaborative academic project explores whether historical NFL performance data can help explain and classify game outcomes. The target is a binary indicator of whether the home team wins. The study compares Logistic Regression, Linear Support Vector Machine (SVM), and Random Forest.

## My Contribution — Data Cleaning and Random Forest

My contributions to this group project focused on two stages of the analytical workflow:

- **Data cleaning and preparation:** I contributed to preparing and cleaning the historical NFL play-by-play and game-score data for analysis and modeling.
- **Random Forest:** I worked on developing and exploring the classifier, evaluating its performance, and examining feature importance to identify influential predictors within the model.

The archived experiment used 200 trees and produced a saved classification report and feature-importance visualization. The final team report describes a separate 300-tree model; its final implementation is not available here.

## Data Sources

The team combined four datasets covering the 2023 and 2024 NFL seasons:

- Play-by-play data: [NFLsavant](https://nflsavant.com/about.php)
- Game scores: [ESPN](https://www.espn.com/nfl/scoreboard)

Dates and team identifiers were standardized and matched across sources. The team created a home-win target and explored offensive and defensive indicators.

## Methodology

1. **Data preparation:** merge play-by-play and score data, standardize identifiers, and handle missing values.
2. **Feature engineering:** construct team-level metrics such as average points, turnovers, success rate, yards per play and big plays.
3. **Exploratory analysis:** examine yardage distributions and team performance patterns.
4. **Classification:** evaluate Logistic Regression, Linear SVM and Random Forest.
5. **Evaluation:** examine accuracy, precision, recall, F1-score and reported ROC-AUC.

## Selected Visualizations

### Random Forest feature importance — preliminary experiment

![Random Forest feature importance](figures/random_forest_feature_importance.png)

*In my archived experiment, average points scored, average yards allowed per play, and average yards per play ranked highest by impurity-based feature importance. This plot belongs to the preliminary 200-tree experiment (80% accuracy on ten held-out observations), not the final model reported below. These importance scores are descriptive, not causal.*

### Yardage distribution by down

![Distribution of yards by down](figures/yards_by_down.png)

*Original exploratory boxplot comparing yards gained across downs.*

### Successful plays by team

![Successful plays by team](figures/successful_plays.png)

*Original engineered success-rate visualization. A successful play is defined using down-specific yardage thresholds (50% on first down, 70% on second, and 100% on third or fourth).*

### Logistic regression ROC curve

![Logistic regression ROC curve](figures/logistic_regression_roc.png)

*Game-level logistic regression ROC curve reproduced from the original report (AUC approximately 0.66).*

## Original Reported Results

| Model | Accuracy | F1-score |
| --- | ---: | ---: |
| Logistic Regression | 64.2% | 0.667 |
| Linear SVM | 71.0% | 0.707 |
| Random Forest | 95.8% | 0.958 |

Random Forest had the highest reported score in the original study. However, the models used different data representations and evaluation setups, so the results are not directly comparable or independently validated. The archived Random Forest experiment available during the portfolio review is not the final model used in this table.

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, Jupyter Notebook.

## Repository Contents and Reproducibility

- `nfl_analysis.ipynb` — archived data preparation, exploratory analysis and Linear SVM notebook with saved outputs.
- `random_forest_experiment.ipynb` — my archived exploratory Random Forest checkpoint, including saved feature-importance outputs.
- `figures/` — selected figures extracted from the original notebooks and report.

The original notebook expects the following input files in its working directory:

- `pbp-2023.csv` and `pbp-2024.csv`
- `2023 NFL Scores.csv` and `2024 NFL Scores.csv`
- `2025_upcoming_games.csv`

The Random Forest checkpoint additionally references `team_features_complete.xlsx` and `all_data_2023_and_2024.xlsx`, which are not included. Its feature/target setup is incomplete and a saved file-loading error is retained. The source data and final Logistic Regression and Random Forest notebooks were not supplied for this archive. Both notebooks are historical records with saved outputs, not a complete reproducible implementation of all three models; they have not been rerun. The main notebook also includes a saved exploratory feature-selection error.

## Limitations and Future Improvements

This was an exploratory project. Team-level features calculated over the full dataset and row-level train/test splitting can introduce information leakage, including shared games across the train and test sets. Some historical metrics are weighted by play counts rather than distinct games. Consequently, the original metrics should not be interpreted as validated pregame forecasting accuracy.

A future version would construct features using only information available before each game, aggregate to one observation per game, use chronological holdout or game-grouped validation, and compare all models on the same test set.

## Learning Outcomes

The project provided experience in integrating multi-source sports data, engineering domain-specific features, comparing supervised classification approaches, and communicating model performance and limitations.
