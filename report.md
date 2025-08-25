# ML Pipeline Report
Generated on: 2025-08-25 18:15

## Dataset
- File: `Downloads/train.csv`
- Rows, Cols: (891, 8)
- Target: `Survived`
- Split: test_size=0.2, random_state=42

## EDA Highlights
- Class balance (proportions):

Survived
0    0.616162
1    0.383838

- Missing values per column (top):

Age         177
Embarked      2

## Model Comparison (Baseline)

              accuracy  precision  recall      f1
KNN             0.8156     0.8145  0.8156  0.8128
DecisionTree    0.8156     0.8141  0.8156  0.8136
RandomForest    0.8156     0.8145  0.8156  0.8128

## Model Comparison (Tuned)

                    accuracy  precision  recall      f1
KNN_tuned             0.7933     0.7937  0.7933  0.7873
DecisionTree_tuned    0.7877     0.8016  0.7877  0.7743
RandomForest_tuned    0.8045     0.8057  0.8045  0.7988

## Best Model Overall
- Name: **DecisionTree**
- Metrics: {'accuracy': 0.8156424581005587, 'precision': 0.8141275936374153, 'recall': 0.8156424581005587, 'f1': 0.8135593920858897, 'version': 'baseline'}

## Feature Importance (Random Forest — Top 10)

   feature  importance
      Fare     0.25876
       Age     0.24395
  Sex_male     0.15861
Sex_female     0.13146
    Pclass     0.08536
     SibSp     0.04686
     Parch     0.04016
Embarked_S     0.01406
Embarked_C     0.01275
Embarked_Q     0.00803

## Conclusions
- Which model performed best and why? See 'Best Model Overall' (by F1 and tie-breakers).
- Key features influencing Random Forest predictions are listed above.
- Hyperparameter tuning results vs baseline are shown in comparison tables; note changes in F1/Accuracy.
