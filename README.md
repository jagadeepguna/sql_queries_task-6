# Data Cleaning Using Python – Titanic Dataset

## Project Overview
This project focuses on identifying and handling common data quality issues in a public dataset using Python and Pandas.

The Titanic dataset is used to perform basic data cleaning techniques and improve data quality.

## Dataset
- **Dataset Name:** Titanic Passenger Dataset
- **Source:** Seaborn Public Dataset
- **Dataset Link:** https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv
- **Tools Used:** Python, Pandas, NumPy, Jupyter Notebook

## Objectives
The main objectives of this project are:

1. Identify and handle missing values.
2. Detect and analyze outliers.
3. Identify and remove duplicate records.
4. Find and correct inconsistent categories.
5. Verify the dataset after cleaning.

## Data Cleaning Checklist

### 1. Missing Values
- Check missing values in all columns.
- Calculate missing value percentages.
- Fill missing numerical values using the median.
- Fill missing categorical values using the mode.
- Remove columns with excessive missing values when appropriate.
- Verify missing values after cleaning.

### 2. Outliers
- Identify numerical columns.
- Calculate Q1 and Q3.
- Calculate the Interquartile Range (IQR).
- Identify values outside the IQR limits.
- Investigate unusual values.
- Remove or handle outliers only when necessary.

### 3. Duplicate Records
- Check for duplicate rows.
- Count duplicate records.
- Display duplicate records.
- Remove confirmed duplicate rows.
- Verify duplicates after cleaning.

### 4. Inconsistent Categories
- Identify categorical columns.
- Check unique category values.
- Remove unnecessary spaces.
- Convert text categories into lowercase.
- Standardize inconsistent category names.
- Verify categories after cleaning.

## Implementation

### Step 1: Import Libraries

```python
import pandas as pd
import numpy as np
```

### Step 2: Load Dataset

```python
url = "https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv"

df = pd.read_csv(url)

print(df.head())
print(df.info())
```

### Step 3: Handle Missing Values

```python
print(df.isnull().sum())

df = df.drop(columns=['deck'])

df['age'] = df['age'].fillna(df['age'].median())

for col in ['embarked', 'embark_town']:
    df[col] = df[col].fillna(df[col].mode()[0])

print(df.isnull().sum())
```

### Step 4: Detect Outliers

```python
for col in ['age', 'fare']:

    Q1 = df[col].quantile(0.25)
    Q3 = df[col].quantile(0.75)

    IQR = Q3 - Q1

    lower_limit = Q1 - 1.5 * IQR
    upper_limit = Q3 + 1.5 * IQR

    outliers = df[
        (df[col] < lower_limit) |
        (df[col] > upper_limit)
    ]

    print("Column:", col)
    print("Outliers:", len(outliers))
```

### Step 5: Remove Duplicate Records

```python
print("Duplicates:", df.duplicated().sum())

df = df.drop_duplicates()

print("Duplicates after cleaning:", df.duplicated().sum())
```

### Step 6: Handle Inconsistent Categories

```python
categorical_columns = [
    'sex', 'embarked', 'class',
    'who', 'embark_town', 'alive'
]

for col in categorical_columns:
    df[col] = df[col].astype('string').str.strip().str.lower()

print(df[categorical_columns].head())
```

### Step 7: Final Verification

```python
print("Missing Values:")
print(df.isnull().sum().sum())

print("Duplicate Records:")
print(df.duplicated().sum())

print("Final Dataset Shape:")
print(df.shape)

print(df.head())
```

## Results
The following data cleaning activities were performed:

| Data Issue | Cleaning Method |
|---|---|
| Missing Values | Median, Mode and Column Removal |
| Outliers | IQR Method |
| Duplicates | Duplicate Detection and Removal |
| Inconsistent Categories | Lowercase and Strip |

## Conclusion
This project demonstrates the importance of data cleaning before performing data analysis.

The Titanic dataset was used to identify missing values, detect outliers, remove duplicate records and standardize inconsistent categories.

Python and Pandas helped improve the dataset quality and prepare it for further analysis.

## Skills Learned
- Python Programming
- Pandas
- NumPy
- Data Cleaning
- Missing Value Handling
- Outlier Detection
- Duplicate Removal
- Data Standardization

## Author
**Name:** Your Name

**Project:** Data Cleaning Using Python
