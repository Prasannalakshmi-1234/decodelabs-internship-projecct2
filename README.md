Exploratory Data Analysis (EDA) Project

Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a given dataset to identify patterns, trends, missing values, duplicates, and outliers. The project was completed as part of the DecodeLabs Industrial Training Program.

The main objective of this project is to clean the dataset, analyze the data statistically, and visualize important insights using Python libraries.

---

Objectives

- Understand the structure of the dataset
- Handle missing values
- Remove duplicate records
- Generate descriptive statistics
- Detect outliers
- Visualize data using graphs and charts
- Extract meaningful insights from the dataset

---

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook /vscode

---

Project Workflow

1. Import Libraries

Imported required Python libraries for data analysis and visualization.

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

---

2. Load Dataset

The dataset was loaded using Pandas.

df = pd.read_excel("Dataset for Data Analytics.xlsx")

---

3. Data Exploration

Checked:

- First few rows
- Dataset information
- Column names
- Shape of dataset

df.head()
df.info()
df.columns
df.shape

---

4. Missing Value Handling

Missing values were identified and cleaned using:

- Median for numeric columns
- Mode for text columns

for col in df.select_dtypes(include=['int64','float64']).columns:
    df[col] = df[col].fillna(df[col].median())

for col in df.select_dtypes(include=['object']).columns:
    df[col] = df[col].fillna(df[col].mode()[0])

---

5. Duplicate Removal

Duplicate rows were identified and removed.

df = df.drop_duplicates()

---

6. Statistical Analysis

Descriptive statistics were generated using:

df.describe()

This provided:

- Mean
- Median
- Minimum
- Maximum
- Standard Deviation

---

7. Data Visualization

Histogram

Used to understand data distribution.

df.hist(figsize=(10,8))
plt.show()

Boxplot

Used to identify outliers.

numeric_df = df.select_dtypes(include=['int64','float64'])

numeric_df.boxplot(figsize=(12,6))
plt.show()

---

Observations

- Missing values were found in some columns and handled successfully.
- Duplicate records were removed from the dataset.
- Outliers were identified using boxplots.
- Statistical analysis helped understand data distribution and trends.

---

Conclusion

This project helped in understanding the complete process of Exploratory Data Analysis (EDA), including data cleaning, statistical analysis, and visualization techniques. The project improved analytical thinking and practical implementation skills in Python.

