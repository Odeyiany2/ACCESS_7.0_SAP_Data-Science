# ACCESS 7.0 – Mid-Term Assignment

**Course:** Introduction to Data Science with Python: From Data to Insights  
**Total Marks:** 10

## General Instructions

1. Complete both Part A and Part B.
2. Use Google Colab to write and run your code.
3. Include brief explanations of important decisions and findings.
4. Ensure your notebooks are clearly organised and your code runs correctly.
5. Submit your completed work through a GitHub repository.

---

## Part A: Python Programming

**Scenario: A Small Retail Shop**

A retail shop sells three products: notebooks, pens and backpacks. The shop owner wants a simple program to calculate the cost of purchases and keep track of product prices.

Using Python:

1. Create variables to store the names and prices of the three products.
2. Store the product information in an appropriate Python data structure.
3. Write a function that calculates the total cost of purchasing a given quantity of a product.
4. Use a conditional statement to apply a 10% discount when a purchase exceeds ₦20,000.
5. Use NumPy to calculate the average price of the three products.

---

## Part B: Data Analysis and Machine Learning

**Dataset: Palmer Penguins**

**Dataset source:** Load the dataset this way in your notebook

```
import pandas as pd

url = "https://raw.githubusercontent.com/allisonhorst/palmerpenguins/main/inst/extdata/penguins.csv"

df = pd.read_csv(url)

df.head()
```

### Problem Statement

A wildlife research team wants to understand the physical characteristics of different penguin species and investigate whether these characteristics can be used to predict a penguin's species.

Using the Palmer Penguins dataset, carry out the following tasks.

### 1. Data Understanding and Preparation

1. Load the dataset using Pandas and examine its structure, including its rows, columns and data types.
2. Investigate the dataset for missing values, duplicates and other potential data-quality issues.
3. Address the issues you identify and briefly explain your cleaning decisions.

### 2. Exploratory Data Analysis and Visualisation

Use descriptive statistics and visualisations to investigate the dataset.

1. Calculate descriptive statistics for the numerical variables.
2. Compare the average body mass and flipper length across the different penguin species.
3. Investigate the relationship between bill length and bill depth.

Create the following visualisations:

- A bar chart showing the number of penguins in each species.
- A histogram showing the distribution of penguin body mass.
- A scatter plot showing the relationship between bill length and bill depth, distinguished by species.

Briefly explain two interesting findings from your analysis.

### 3. Machine Learning and Model Evaluation

The research team wants to predict penguin species using their physical characteristics.

1. Identify the target variable and select appropriate features for the prediction task.
2. Prepare the data for modelling, addressing missing values and applying encoding or scaling where necessary.
3. Split the dataset into training and testing sets.
4. Build a Logistic Regression classification model to predict penguin species.
5. Evaluate the model using a confusion matrix, accuracy, precision, recall and F1-score.
6. Briefly interpret the model's performance and identify one limitation of your model or dataset.

### 4. Conclusion

Write a short conclusion summarising your key findings, how well your model performed and one limitation to consider when interpreting its predictions.

---

## Submission Requirements

Submit a link to the assignment in your GitHub repository containing:

1. **Part A:** Your completed Python programming notebook.
2. **Part B:** Your completed data analysis and machine learning notebook.
3. **README.md:** A brief description of the assignment and the contents of your repository.

SUBMIT THE LINK TO YOUR ASSIGNMENT HERE - https://forms.gle/zCtAyHoVLvfkzXGw7

Ensure that your notebooks contain your code, relevant outputs and brief explanations.
/

**Important:** This is an individual assignment. Your code, analysis and interpretations should be your own work.
