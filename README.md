# Data Mining Project: Mental Health in the Workplace

Data-mining study of factors related to mental health in the tech workplace. The main question is which workplace and personal factors are associated with seeking **mental-health treatment**.

## Notebooks

| Notebook | Content |
|---|---|
| `survey_eda_tr.ipynb` | Exploratory analysis of the OSMI survey with commentary in Turkish: missing-value heatmap, workplace factors vs. treatment, feature selection and a Random Forest baseline |
| `survey_treatment_prediction.ipynb` | Treatment prediction on the OSMI survey: preprocessing pipeline, Logistic Regression, Random Forest, MLP, XGBoost, LightGBM, CatBoost and a Voting ensemble; evaluation with accuracy, precision, recall, F1, ROC-AUC and cross-validation; SHAP explanations |
| `remote_work_mental_health.ipynb` | Additional experiment on the *Impact of Remote Work on Mental Health* dataset (5 000 records) with Random Forest and a Keras neural network |

## Data

- `survey.csv`: [OSMI Mental Health in Tech Survey](https://www.kaggle.com/datasets/osmi/mental-health-in-tech-survey) (2014, 1 259 responses), published by Open Sourcing Mental Illness.
- *Impact of Remote Work on Mental Health* (Kaggle): **not included**; place `Impact_of_Remote_Work_on_Mental_Health.csv` under `data/`.

## How to run

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn xgboost lightgbm catboost shap tensorflow jupyter
jupyter notebook survey_treatment_prediction.ipynb
```
