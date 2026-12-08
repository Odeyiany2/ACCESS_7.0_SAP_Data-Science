
# ACCESS 7.0 — Session 7: Exploratory Data Analysis (EDA)

## Overview

Exploratory Data Analysis (EDA) is the process of examining a dataset to understand its structure, identify patterns, discover unusual observations, and investigate relationships between variables.

In this session, we build on the data inspection, cleaning, descriptive statistics, and introductory grouping techniques introduced in the previous class. We continue exploring the Superstore dataset, focusing on distributions, relationships between variables, and correlation.

The goal is not simply to produce numbers. It is to learn how to ask meaningful questions about data and use evidence to answer them.

## Learning Objectives

By the end of this session, students should be able to:

- Explain the purpose of Exploratory Data Analysis.
- Distinguish between numerical and categorical variables.
- Examine distributions using summary statistics and frequency counts.
- Identify unusual values and recognise skewed distributions.
- Investigate relationships between variables.
- Use correlation to describe the strength and direction of linear relationships.
- Group and aggregate data to answer analytical questions.
- Interpret findings without making unsupported conclusions.

## Topics Covered

1. **Understanding distributions**
   - Numerical and categorical distributions
   - Frequency counts
   - Quartiles and the interquartile range (IQR)
   - Skewness and unusual observations

2. **Exploring relationships**
   - Comparing two variables
   - Understanding positive and negative relationships
   - Introducing correlation
   - Correlation versus causation

3. **Grouping and aggregation**
   - Using `groupby()` to compare categories
   - Calculating summary statistics for groups
   - Interpreting differences between groups

4. **Asking analytical questions**
   - Turning observations into questions
   - Using data summaries to investigate those questions
   - Communicating findings based on evidence

## Tools and Dataset

- Python
- Google Colab
- Pandas
- NumPy
- Superstore cleaned dataset

**Dataset reminder:** Upload the cleaned Superstore CSV file to your Google Colab environment before running the notebook.

## Assignment: Investigating a Business Question

Using the retail dataset you cleaned in session 6 assignment, investigate a question that can be answered through summary statistics and grouped analysis.

You may choose one of the following questions or formulate a related question of your own:

- Which product category has the highest average sales?
- Which region records the highest average profit?
- How does average profit differ across customer segments?
- Which product categories have the widest variation in sales?
- Are there noticeable differences in sales or profit across groups?

### Your submission should include:

1. **Your analytical question:** Clearly state what you want to investigate.
2. **Your approach:** Identify the columns and methods you used.
3. **Your analysis:** Include relevant summary statistics and at least one grouped analysis.
4. **Your findings:** Explain what the results reveal in simple language.
5. **Your conclusion:** Answer your original question using evidence from the dataset.

### Expected Output

Submit a Google Colab notebook (`.ipynb`) containing:

- Your analytical question.
- The Python code used for your investigation.
- Relevant outputs and summary statistics.
- A short interpretation of your findings.

Do not simply paste numerical results. Explain what they mean.

## Additional Learning Resources

- [Pandas — Descriptive Statistics](https://pandas.pydata.org/docs/user_guide/basics.html#descriptive-statistics)
- [Pandas — Group By: Split-Apply-Combine](https://pandas.pydata.org/docs/user_guide/groupby.html)
- [Pandas — Correlation and Covariance](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.corr.html)
- [Kaggle — Learn Data Visualization](https://www.kaggle.com/learn/data-visualization)

## Important Reminder

EDA helps us discover patterns and generate questions, but a pattern does not automatically explain why something happened. Be careful not to confuse correlation with causation or make conclusions that the available data cannot support.

**The goal is to explore the data, ask better questions, and let evidence guide your conclusions.**
