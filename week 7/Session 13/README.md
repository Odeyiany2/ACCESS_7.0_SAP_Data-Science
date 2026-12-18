# ACCESS 7.0 — Session 13
## Model Evaluation and Responsible Practice

Welcome to Session 13 of **Introduction to Data Science with Python: From Data to Insights**!

In this session, we build on the machine learning concepts introduced in the previous class. Having trained introductory regression and classification models, we now focus on understanding how well those models perform, how to interpret their results, and what to consider before using machine learning to support real-world decisions.

The goal is not simply to build a model, but to understand whether its predictions are useful and reliable.

## Learning objectives

By the end of this session, you should be able to:

- Explain why evaluating a machine learning model is important.
- Understand the difference between training and testing data.
- Explain what a baseline model is and why it is useful.
- Evaluate regression models using MAE, MSE, and RMSE.
- Evaluate classification models using a confusion matrix, accuracy, precision, recall, and F1-score.
- Interpret and compare model performance.
- Explain overfitting and underfitting.
- Recognise data leakage and understand how it affects model evaluation.
- Identify potential bias, privacy concerns, and limitations in machine learning applications.
- Explain why responsible data science matters.

## Topics covered

### 1. Model evaluation

Model evaluation helps us understand how well a machine learning model performs on data it has not seen during training.

We explore:

- Training data and testing data.
- Why we evaluate models on unseen data.
- Baseline models and their role in performance comparison.
- Why a model's performance should be interpreted in context rather than judged by its score alone.

### 2. Regression evaluation metrics

We evaluate regression models using three common metrics.

| Metric | What it measures |
|---|---|
| Mean Absolute Error (MAE) | The average absolute difference between actual and predicted values. |
| Mean Squared Error (MSE) | The average squared difference between actual and predicted values. |
| Root Mean Squared Error (RMSE) | The square root of MSE, expressed in the same units as the target variable. |

We also compare model performance against a simple baseline prediction.

**Important:** Lower error values generally indicate better performance when models are evaluated on the same test data. However, there is no universal score that makes a model good or bad. The target variable, scale of the data, intended use, and business context all matter.

### 3. Classification evaluation metrics

For classification, we examine how well a model predicts the correct class.

We cover:

- Confusion matrix.
- Accuracy.
- Precision.
- Recall.
- F1-score.

These metrics help us understand different types of prediction errors and why accuracy alone may not always be sufficient.

### 4. Understanding model performance

We discuss:

- Overfitting: when a model learns the training data too closely and struggles to generalise to unseen data.
- Underfitting: when a model is too simple to capture important patterns in the data.
- Data leakage: when information that should not be available during training or prediction improperly influences the model.

### 5. Responsible machine learning

We consider important questions that arise when machine learning is used in real-world situations:

- Can the data introduce bias into a model?
- Could an inaccurate prediction negatively affect people or business decisions?
- Is the data being collected and used responsibly?
- What limitations should be communicated when presenting model results?

---

## Algorithms and techniques

The following algorithms and techniques are relevant to the practical work in this session and the preceding model-building session.

| Algorithm or technique | Purpose |
|---|---|
| Linear Regression | Predicts numerical values by modelling relationships between features and a target. |
| Decision Tree Regressor | Predicts numerical values using a sequence of decision rules. |
| Random Forest Regressor | Combines multiple decision trees to produce predictions. |
| Logistic Regression | Estimates the probability of an observation belonging to a class. |

### Official algorithm documentation

**Linear Regression**
- [Scikit-learn: Linear Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)

**Decision Tree**
- [Scikit-learn: Decision Trees](https://scikit-learn.org/stable/modules/tree.html)
- [Scikit-learn: DecisionTreeRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html)

**Random Forest**
- [Scikit-learn: Random Forests](https://scikit-learn.org/stable/modules/ensemble.html#forest)
- [Scikit-learn: RandomForestRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html)

**Logistic Regression**
- [Scikit-learn: Logistic Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)

## Additional documentation and learning resources

Use these official resources to reinforce the concepts covered during the session.

### Model evaluation

- [Scikit-learn: Model Evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Regression Metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics)
- [Classification Metrics](https://scikit-learn.org/stable/modules
