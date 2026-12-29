# Titanic Survival Prediction

Predicting whether a Titanic passenger survived, using supervised machine learning.

## Dataset
The Titanic dataset, loaded from the Seaborn library.

## Steps
1. Loaded and cleaned the data
2. Split it into 80% training and 20% testing data
3. Trained three models
4. Evaluated them with accuracy, confusion matrices and ROC curves
5. Checked feature importance

## Results
| Model | Accuracy | AUC |
|---|---|---|
| Logistic Regression | 80% | 0.85 |
| Random Forest | 79% | 0.84 |
| Decision Tree | 77% | 0.82 |

## Conclusion
Logistic Regression performed best, though the differences were small. In the Random Forest model, sex, fare and age were the most important inputs.

## Tools
Python, Pandas, Seaborn, Matplotlib, Scikit-learn, Google Colab

## How to run
Open `titanic_predictive_modeling.ipynb` in Google Colab and choose **Runtime → Run all**.
