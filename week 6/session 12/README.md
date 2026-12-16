# ACCESS 7.0
# Session 12: Building Introductory Machine Learning Models

## Session Overview

In this session, we move from exploring and understanding data to using it to make predictions.

We will introduce practical machine learning using the Sample Superstore retail dataset. Students will learn how to prepare data for modelling, train introductory machine learning algorithms, and generate predictions.

We will explore two types of machine learning problems:

- **Regression:** Predicting numerical values, such as Sales.
- **Classification:** Predicting categories, such as whether an order is profitable or not.

The session builds on the data preparation, exploratory data analysis and visualisation skills developed in previous sessions.

## Learning Objectives

By the end of this session, you should be able to:

- Explain the difference between features and target variables.
- Identify suitable features for a prediction problem.
- Explain why categorical variables need encoding.
- Understand standardisation and normalisation.
- Split data into training and testing datasets.
- Train introductory regression and classification models.
- Generate predictions using trained models.
- Explain the basic differences between Linear Regression, Decision Trees, Random Forests and Logistic Regression.

## Topics Covered

1. Introduction to practical machine learning.
2. Features and target variables.
3. Numerical and categorical features.
4. Categorical encoding using One-Hot Encoding.
5. Standardisation and normalisation.
6. Training and testing datasets.
7. Introduction to machine learning pipelines.
8. Linear Regression.
9. Decision Tree Regression.
10. Random Forest Regression.
11. Introduction to Gradient Boosting.
12. Logistic Regression for classification.
13. Generating and comparing predictions.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Practical Activities

During the session, we will:

- Prepare the Superstore dataset for machine learning.
- Select features and target variables for a sales prediction task.
- Encode categorical variables.
- Apply numerical scaling techniques.
- Split the dataset into training and testing sets.
- Train different regression models to predict Sales.
- Compare predictions from different algorithms.
- Create a profitability classification target.
- Train a Logistic Regression model to predict profitability.

---

## Assignment: Predicting Sales Using the Retail Dataset

### Background

Over the past few sessions, you have worked with the Sample Superstore retail dataset.

You have investigated its data quality, cleaned and prepared the data, explored patterns and relationships, and communicated insights through visualisations.

Now, you will take the next step: **build a machine learning model that predicts Sales using the retail dataset.**

This assignment brings together the skills you have developed throughout the course, from working with raw data to building a predictive model.

### Your Task

Using the cleaned retail dataset you have been working with, develop a machine learning solution to predict Sales.

Your notebook should contain the following sections:

**1. Problem Definition**
- Clearly state the problem you are trying to solve.
- Explain why predicting Sales could be useful in a retail business.

**2. Dataset Preparation**
- Load your cleaned retail dataset.
- Inspect the dataset and its structure.
- Identify your target variable and explain your choice of input features.
- Identify numerical and categorical features.

**3. Data Preprocessing**
- Apply appropriate encoding to categorical features.
- Apply standardisation or another appropriate scaling method where necessary.
- Split your dataset into training and testing sets.
- Ensure preprocessing steps are fitted using training data only.

**4. Model Development**
- Build a Linear Regression model to predict Sales.
- Train the model using your training data.
- Generate predictions using your testing data.

**5. Model Exploration**
- If possible, experiment with another regression algorithm covered in class, such as Decision Tree Regression or Random Forest Regression.
- Observe how its predictions differ from those of Linear Regression.

**6. Interpretation and Reflection**

Write a brief explanation addressing:

- What information did you use to predict Sales?
- What did your model learn from the training data?
- What did you observe when comparing actual and predicted Sales?
- What challenges did you encounter?
- What is one limitation of your approach?

### Expected Deliverables

Submit:

1. A Google Colab notebook or Jupyter Notebook (`.ipynb`) containing your work.
2. Clearly labelled sections explaining the steps you followed.
3. Code cells with outputs visible.
4. A brief interpretation of your results.

Your notebook should be organised, readable and reproducible.

**Note:** We will cover formal model evaluation metrics, including MAE, MSE and RMSE, in the next session. For this assignment, focus on building your model, generating predictions and explaining your approach.

---

## Additional Learning Resources

The following resources can help you understand the concepts covered in this session and practise beyond the classroom.

### 1. Introduction to Machine Learning

- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) – A practical introduction to machine learning concepts and workflows.
- [IBM: What is Machine Learning?](https://www.ibm.com/think/topics/machine-learning) – An introduction to machine learning and its applications.

### 2. Data Preprocessing

- [Scikit-learn: Preprocessing Data](https://scikit-learn.org/stable/modules/preprocessing.html) – Learn about scaling, encoding and preparing data for machine learning.
- [Scikit-learn: ColumnTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html) – Understand how to apply different preprocessing techniques to different columns.
- [Scikit-learn: Pipeline](https://scikit-learn.org/stable/modules/compose.html) – Learn how to combine preprocessing steps and machine learning models.

### 3. Regression Models

- [Scikit-learn: Linear Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)
- [Scikit-learn: Decision Trees](https://scikit-learn.org/stable/modules/tree.html)
- [Scikit-learn: Ensemble Methods](https://scikit-learn.org/stable/modules/ensemble.html)

### 4. Classification

- [Scikit-learn: Logistic Regression](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression)

### 5. Practical Learning

- [Scikit-learn: Getting Started](https://scikit-learn.org/stable/getting_started.html) – A useful guide to building your first machine learning workflows.

---

## Looking Ahead: Session 13

**Topic: Model Evaluation and Responsible Practice**

In our next session, we will learn how to determine whether a machine learning model is performing well.

We will explore:

- Regression evaluation metrics: MAE, MSE and RMSE.
- Classification evaluation: confusion matrix, accuracy, precision, recall and F1-score.
- Understanding overfitting.
- Recognising data leakage and bias.
- Privacy and responsible use of machine learning.

You will build on the models developed in this session and learn how to assess their performance.

**Remember:** Building a model is only one part of machine learning. Understanding how well it performs, where it can fail and whether its predictions can be trusted is equally important.
