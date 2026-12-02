# ACCESS 7.0 – Session 6: Data Cleaning and Preparation

## Introduction

Welcome to Session 6 of **Introduction to Data Science with Python: From Data to Insights**!

In our previous session, we learned how to identify and investigate data quality problems. We explored missing values, duplicate records, inconsistent text, incorrect data types, date issues, and unusual values.

In this session, we move from identifying problems to addressing them.

Real-world datasets are rarely perfect. Before analysing data or building models, we need to prepare it by making appropriate cleaning decisions and checking that those decisions have not introduced new problems.

We will also take our first steps into Exploratory Data Analysis (EDA), where we begin asking questions and using data to find useful information.

## Learning Objectives

By the end of this session, you should be able to:

- Handle missing values using appropriate approaches.
- Identify and remove true duplicate records.
- Standardise inconsistent text values.
- Convert columns to appropriate data types.
- Parse date columns into usable date formats.
- Validate cleaning decisions.
- Prepare a dataset for analysis.
- Understand the purpose of Exploratory Data Analysis.
- Use summary statistics and grouping to begin answering questions about data.

## Topics Covered

### 1. Handling Missing Values
- Understanding why values may be missing.
- Removing records or columns where appropriate.
- Using mean, median, or mode to fill missing values when justified.
- Knowing when it is better to leave values missing.
- Understanding why missing values should not automatically be replaced with zero.

### 2. Removing Duplicate Records
- Identifying exact duplicate rows.
- Removing genuine duplicates.
- Understanding why repeated identifiers do not always mean duplicate records.

### 3. Standardising Text Values
- Identifying inconsistent spelling, capitalisation, and spacing.
- Making category values consistent.
- Understanding why consistent categories matter during analysis.

### 4. Converting Data Types
- Identifying columns stored using inappropriate data types.
- Converting numerical columns into appropriate numeric formats.
- Understanding why identifiers should not automatically be treated as numerical measurements.
- Investigating values that prevent successful conversion.

### 5. Working with Dates
- Converting date columns into datetime formats.
- Understanding different date formats.
- Identifying invalid or ambiguous dates.

### 6. Validating Cleaning Decisions
- Checking whether missing values have been handled as intended.
- Confirming that duplicates have been removed correctly.
- Checking data types and standardised values.
- Comparing the cleaned dataset with the original.
- Ensuring that cleaning decisions make sense in the context of the data.

### 7. Introduction to Exploratory Data Analysis (EDA)
- Understanding what EDA means and why it is important.
- Developing analytical questions.
- Using descriptive statistics to understand data.
- Grouping and aggregating data.
- Beginning to identify patterns and useful information.

## Practical Activities

We will continue working with the Superstore dataset used in our previous session.

During the practical exercises, we will:

- Handle selected missing values.
- Remove genuine duplicate records.
- Standardise inconsistent category names.
- Convert numerical columns and date columns into appropriate formats.
- Validate our cleaning decisions.
- Prepare a cleaned dataset for analysis.
- Use summary statistics and grouping to investigate questions about sales and profit.

## Tools and Libraries

We will use:

- **Google Colab:** Our cloud-based environment for writing and running Python code.
- **Python:** The programming language used throughout the course.
- **Pandas:** For loading, cleaning, preparing, and analysing tabular data.
- **NumPy:** For working with numerical data.

## Additional Resources

Use these resources to review the concepts covered in this session and practise working with Pandas.

1. **[Pandas Documentation – Working with Missing Data](https://pandas.pydata.org/docs/user_guide/missing_data.html)**  
   Learn how to identify, handle, and work with missing values in Pandas.

2. **[Pandas Documentation – Duplicate Data](https://pandas.pydata.org/docs/user_guide/indexing.html#duplicate-data)**  
   Understand how to identify and remove duplicate records.

3. **[Pandas Documentation – Text Data](https://pandas.pydata.org/docs/user_guide/text.html)**  
   Explore how to clean and standardise text values in a DataFrame.

4. **[Pandas Documentation – Working with Dates and Time](https://pandas.pydata.org/docs/user_guide/timeseries.html)**  
   Learn how Pandas handles date and time data.

5. **[Pandas Documentation – Group By: Split-Apply-Combine](https://pandas.pydata.org/docs/user_guide/groupby.html)**  
   Understand how to group data and calculate summary statistics.

6. **[Kaggle – Learn Pandas](https://www.kaggle.com/learn/pandas)**  
   Practise using Pandas through interactive exercises and beginner-friendly explanations.

## Assignment

Using the retail dataset and the techniques covered in this session, complete a Jupyter Notebook that demonstrates your data-cleaning process. [Dataset](https://github.com/Odeyiany2/ACCESS_7.0_SAP_Data-Science/blob/main/week%203/session%205/dataset/01_Retail_Sales_Messy.csv)

Your notebook should:

1. Load and inspect the dataset.
2. Identify and handle appropriate missing values.
3. Remove genuine duplicate records.
4. Standardise inconsistent text values.
5. Convert columns to appropriate data types.
6. Parse date columns where necessary.
7. Validate your cleaning decisions.
8. Include brief explanations of the decisions you made and why.

As an introductory analysis exercise, use your cleaned dataset to investigate:

**How do total sales differ across product categories?**

Use an appropriate summary or grouped analysis to answer the question.

### Submission

Submit your completed notebook (`.ipynb`) with your explanations and analysis.

You may upload it to your GitHub repository and share the repository link.

## Important Reminder

Data cleaning is not simply about making a dataset look neat. Every cleaning decision should have a reason.

For example, a negative profit value may represent a genuine business loss, while a negative quantity may require investigation to determine whether it represents a product return.

Always consider what the data represents before changing or removing values.

**Remember: Good analysis begins with data that has been carefully prepared and understood.**

Happy learning!
