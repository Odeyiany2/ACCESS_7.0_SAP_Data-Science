# ACCESS 7.0 — Session 8: Statistics for Data Science

## Overview

Statistics provides tools for understanding data, describing patterns, measuring variation, and making informed decisions.

In this session, we explore some of the statistical concepts used in Data Science. We learn how to summarise datasets using measures of central tendency and spread, understand percentiles and probability, distinguish between a population and a sample, and get an introduction to hypothesis testing and p-values.

The emphasis is on understanding what statistical results mean and knowing when they are useful.

## Learning Objectives

By the end of this session, students should be able to:

- Explain why statistics is important in Data Science.
- Calculate and interpret the mean, median, and mode.
- Explain the range, variance, and standard deviation.
- Interpret percentiles and quartiles.
- Explain basic probability using simple examples.
- Distinguish between a population and a sample.
- Understand the basic idea behind hypothesis testing.
- Interpret a p-value at an introductory level.
- Use descriptive statistics to answer questions about a dataset.

## Topics Covered

1. **Measures of central tendency**
   - Mean
   - Median
   - Mode
   - When to use each measure

2. **Measures of spread**
   - Range
   - Variance
   - Standard deviation
   - Understanding how spread describes variation in data

3. **Percentiles and distributions**
   - Understanding percentiles
   - Quartiles
   - Interpreting the position of observations within a dataset

4. **Introduction to probability**
   - What probability means
   - Possible outcomes and favourable outcomes
   - Simple probability calculations
   - Interpreting proportions in a dataset

5. **Population and sampling**
   - Understanding a population
   - Understanding a sample
   - Why Data Scientists work with samples
   - The importance of representative samples

6. **Introduction to hypothesis testing**
   - What a hypothesis is
   - Null and alternative hypotheses
   - The significance level
   - Understanding p-values
   - Basic interpretation of statistical evidence

## Tools and Dataset

- Python
- Google Colab
- Pandas
- NumPy
- Superstore cleaned dataset (`Superstore_Cleaned.csv`)

**Dataset reminder:** Upload the cleaned Superstore CSV file to your Google Colab environment before running the notebook.

## Assignment: Using Statistics to Understand Data

Using the retail dataset you cleaned, carry out a short statistical investigation of the `Sales` variable.

### Your task

1. Calculate the mean, median, and mode of Sales.
2. Calculate the minimum, maximum, and range.
3. Calculate the variance and standard deviation.
4. Find the 25th, 50th, and 75th percentiles.
5. Calculate the proportion of transactions with Sales greater than 500.
6. Explain what your results reveal about the Sales data.

### Reflection Questions

Answer the following questions in your notebook:

- Is the mean higher or lower than the median? What might this suggest about the distribution?
- Which measure of central tendency would you use to represent a typical sale, and why?
- What does the standard deviation tell you about the Sales values?
- What does the 75th percentile tell you about the dataset?
- Why should we be careful when drawing conclusions from a sample?

### Additional Conceptual Questions

1. In your own words, explain the difference between a population and a sample.
2. What is the purpose of hypothesis testing?
3. If a test produces a p-value of 0.02 and the significance level is 0.05, what would you conclude?
4. If a p-value is greater than the significance level, does that prove the null hypothesis is true? Explain briefly.

### Your submission should include:

- A Google Colab notebook (`.ipynb`).
- The Python code used to calculate the statistical measures.
- The outputs of your calculations.
- Written interpretations of your results.
- Answers to the reflection and conceptual questions.

Remember that the assignment is not just about calculating statistics. You should be able to explain what each result tells you about the data.

## Additional Learning Resources

- [Khan Academy — Statistics and Probability](https://www.khanacademy.org/math/statistics-probability)
- [NumPy — Statistics](https://numpy.org/doc/stable/reference/routines.statistics.html)
- [Pandas — Descriptive Statistics](https://pandas.pydata.org/docs/user_guide/basics.html#descriptive-statistics)
- [StatQuest — Statistics Fundamentals](https://www.youtube.com/@statquest)

## Important Reminder

Statistics helps us describe data and reason about uncertainty, but statistical results must be interpreted carefully.

A high or low average does not tell the whole story. Always consider the distribution, variation, context, and limitations of the data before drawing conclusions.

**The goal is to move beyond calculating numbers and understand what those numbers tell us.**
