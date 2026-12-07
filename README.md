
# Climate Risk and Health Prediction

## Project Overview

This project applies machine learning classification techniques to investigate patterns associated with climate sensitivity using demographic, geographic, and climate-related data.

The objective is to develop a model that predicts whether a record is classified as climate-sensitive (`1`) or non-climate-sensitive (`0`) based on the available features.

The project covers data exploration, preprocessing, feature engineering, model development, hyperparameter tuning, and evaluation.

## Problem Statement

Climate conditions and demographic characteristics may be associated with differences in health outcomes. Identifying patterns within available records can help support further investigation into climate-related health risks.

This project explores the use of supervised machine learning to classify climate-sensitive records using the supplied dataset.

## Dataset

The analysis uses the provided `Train (1).csv` dataset.

- **Number of records:** 3,146
- **Number of features:** 13
- **Target variable:** `is_climate_sensitive`
- **Classification type:** Binary classification

### Target Distribution

| Class | Description | Percentage |
|---|---|---:|
| 0 | Not climate-sensitive | 34.9% |
| 1 | Climate-sensitive | 65.1% |

### Features

The dataset contains the following information:

- **Demographic:** Age and gender
- **Geographic:** Zone, location, latitude, and longitude
- **Climate:** Average, maximum, and minimum temperature, and precipitation
- **Temporal:** Death date, from which cyclical month features were engineered

The `ID` column serves as an identifier rather than a predictive feature.

## Project Workflow

The project followed these major stages:

1. **Business Understanding:** Defined the classification objective and target variable.
2. **Data Inspection:** Examined dataset structure, feature types, distributions, and target balance.
3. **Data Cleaning:** Checked for missing values, duplicate records, and duplicate identifiers.
4. **Exploratory Data Analysis:** Investigated demographic, geographic, and climate-related patterns using visualizations.
5. **Feature Engineering:** Extracted month information from the date field and created cyclical features using sine and cosine transformations.
6. **Data Preprocessing:** Applied numerical feature scaling and categorical encoding through a preprocessing pipeline.
7. **Model Development:** Trained and evaluated multiple classification algorithms.
8. **Class Imbalance Handling:** Applied balanced sample weights to Gradient Boosting and examined the resulting performance trade-offs.
9. **Hyperparameter Tuning:** Used GridSearchCV with five-fold cross-validation to optimize Gradient Boosting.
10. **Model Evaluation:** Compared models using accuracy, precision, recall, F1-score, ROC-AUC, and Log Loss.

## Models Evaluated

Six model configurations were evaluated:

- Logistic Regression
- Random Forest
- Gradient Boosting
- Support Vector Machine (SVM)
- Class-balanced Gradient Boosting
- Tuned Gradient Boosting

## Model Performance

The following results were obtained on the held-out validation set.

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC | Log Loss |
|---|---:|---:|---:|---:|---:|---:|
| Tuned Gradient Boosting | 0.7381 | 0.7590 | 0.8756 | 0.8131 | **0.7878** | **0.5236** |
| Gradient Boosting | **0.7413** | 0.7667 | 0.8659 | 0.8133 | 0.7805 | 0.5343 |
| Balanced Gradient Boosting | 0.7270 | **0.8051** | 0.7659 | 0.7850 | 0.7712 | 0.5598 |
| Logistic Regression | 0.7349 | 0.7495 | **0.8902** | **0.8138** | 0.7441 | 0.5514 |
| Random Forest | 0.7190 | 0.7484 | 0.8561 | 0.7986 | 0.7366 | 0.5658 |
| SVM | 0.7302 | 0.7564 | 0.8634 | 0.8064 | 0.7312 | 0.5575 |

## Selected Model

**Tuned Gradient Boosting** was selected based on its overall evaluation results, particularly its ROC-AUC and Log Loss.

The best hyperparameters identified through GridSearchCV were:

| Parameter | Selected Value |
|---|---:|
| `n_estimators` | 100 |
| `learning_rate` | 0.05 |
| `max_depth` | 2 |

### Final Validation Performance

- Accuracy: 73.81%
- Precision: 75.90%
- Recall: 87.56%
- F1-score: 81.31%
- ROC-AUC: 78.78%
- Log Loss: 0.5236

The model achieved a reasonable ability to distinguish between the two classes. However, it did not outperform every other model on every metric.

## Feature Importance

Feature importance analysis using the baseline Gradient Boosting model identified the following leading predictors:

1. Age
2. Minimum temperature
3. Maximum temperature
4. Precipitation
5. Average temperature

Age accounted for approximately 65% of the model's feature importance, making it the dominant predictive feature in this analysis.

These importance scores represent predictive contribution within the model and should not be interpreted as evidence of causation.

## Limitations

- The analysis is based on 3,146 records, which may limit generalizability.
- The available project documentation does not fully explain the criteria used to assign the target labels.
- The selected model has relatively low recall for class 0 (48.18%), despite achieving 87.56% recall for class 1.
- Age dominates the feature importance results, suggesting considerable dependence on demographic information.
- The model identifies patterns in the available records but does not establish causal relationships between climate conditions and health outcomes.
- Evaluation was performed using a held-out validation set from the supplied dataset. Independent external validation is still required.

## Conclusion

This project demonstrates the application of machine learning techniques to climate-related health classification.

Among the evaluated models, Tuned Gradient Boosting achieved the highest ROC-AUC and lowest Log Loss, making it the selected model for this analysis.

The results highlight the predictive contribution of demographic and climate-related features while also revealing limitations in class-specific performance and generalizability.

Further work could explore additional validated data, improved target definitions, threshold optimization, and independent model validation.


## Interpreting the Model Performance

The evaluation results reveal different strengths across the models, depending on the performance metric considered.

- **Tuned Gradient Boosting** achieved the highest ROC-AUC (0.7878) and the lowest Log Loss (0.5236), indicating the strongest overall class discrimination and probability prediction performance among the evaluated models.
- **Logistic Regression** achieved the highest recall (0.8902), making it particularly effective at identifying climate-sensitive records. This may be important in applications where missing potentially climate-sensitive cases is a major concern.
- **Balanced Gradient Boosting** recorded the highest precision (0.8051), indicating that a larger proportion of its positive predictions were correct.
- **Baseline Gradient Boosting** achieved the highest accuracy (0.7413), although its performance was close to that of the tuned model.

### Key Insight

No single model performed best across all evaluation metrics. The results demonstrate the importance of selecting a model based on the intended application rather than accuracy alone.

For this project, Tuned Gradient Boosting was selected because of its ROC-AUC and Log Loss performance. However, Logistic Regression may be worth considering where identifying as many climate-sensitive records as possible is the priority.

These findings should be interpreted as predictive patterns within the available dataset and not as evidence that the identified demographic or climate variables directly cause health outcomes.
