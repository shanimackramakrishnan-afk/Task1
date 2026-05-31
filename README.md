# Customer Personality Analysis - Data Cleaning and Preprocessing

## Overview

This project focuses on cleaning and preprocessing the **Customer Personality Analysis** dataset. Data cleaning is an essential step in the data analysis process because raw datasets often contain missing values, duplicate records, inconsistent formatting, and incorrect data types.

The objective of this task is to prepare the dataset for further analysis and machine learning by ensuring data quality, consistency, and usability.

---

## Objective

The main objectives of this task are:

- Identify and handle missing values.
- Remove duplicate records.
- Standardize column names.
- Standardize text data formats.
- Convert date columns into a consistent format.
- Verify and correct data types.
- Detect potential outliers.
- Export a cleaned dataset ready for analysis.

---

## Dataset Information

**Dataset Name:** Customer Personality Analysis

**Original File:** `marketing_campaign.csv`

The dataset contains customer demographic information, purchasing behavior, campaign responses, and other marketing-related attributes.

---

## Tools and Libraries Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

### Python Libraries

```python
import pandas as pd
import numpy as np
```

---

## Data Cleaning Steps Performed

### 1. Dataset Loading

The dataset was loaded into a Pandas DataFrame using:

```python
pd.read_csv()
```

The tab-separated format (`sep="\t"`) was specified while reading the dataset.

---

### 2. Dataset Inspection

Initial exploration was performed using:

```python
df.head()
df.info()
df.shape
```

This helped in understanding:

- Number of rows and columns
- Data types
- Missing values
- General dataset structure

---

### 3. Missing Value Detection

Missing values were identified using:

```python
df.isnull().sum()
```

The dataset was checked column-wise to determine which fields contained missing values.

---

### 4. Handling Missing Values

#### Numerical Columns

Missing numerical values were replaced using the median value of the respective column:

```python
df[column].fillna(df[column].median())
```

#### Categorical Columns

Missing categorical values were replaced using the mode value:

```python
df[column].fillna(df[column].mode()[0])
```

This approach preserves the distribution of the data while preventing information loss.

---

### 5. Duplicate Record Removal

Duplicate rows were identified using:

```python
df.duplicated().sum()
```

Duplicates were removed using:

```python
df.drop_duplicates()
```

Removing duplicate records improves data quality and prevents biased analysis.

---

### 6. Column Name Standardization

Column names were standardized by:

- Removing leading and trailing spaces
- Converting all names to lowercase
- Replacing spaces with underscores

Example:

| Original Column | Updated Column |
|---------------|---------------|
| Dt Customer | dt_customer |
| Year Birth | year_birth |

Implementation:

```python
df.columns = (
    df.columns
    .str.strip()
    .str.lower()
    .str.replace(" ", "_")
)
```

---

### 7. Date Format Conversion

The customer enrollment date column was converted into datetime format using:

```python
pd.to_datetime()
```

Example:

```python
df['dt_customer'] = pd.to_datetime(
    df['dt_customer'],
    errors='coerce'
)
```

This ensures consistency and enables date-based analysis.

---

### 8. Text Data Standardization

Text-based columns were cleaned by:

- Removing unnecessary spaces
- Converting values to title case

Example:

```python
df[column] = (
    df[column]
    .astype(str)
    .str.strip()
    .str.title()
)
```

This improves consistency across categorical data.

---

### 9. Data Type Verification

All columns were inspected to verify that the appropriate data type was assigned.

Examples:

| Column | Data Type |
|----------|----------|
| Income | Numeric |
| Year_Birth | Integer |
| Dt_Customer | Datetime |

Verification was performed using:

```python
df.dtypes
```

---

### 10. Outlier Detection

Potential outliers were identified using the Interquartile Range (IQR) method.

Formula:

```text
IQR = Q3 - Q1

Lower Limit = Q1 - 1.5 × IQR
Upper Limit = Q3 + 1.5 × IQR
```

Outlier counts were reported for numerical columns.

---

### 11. Exporting the Cleaned Dataset

The cleaned dataset was exported as:

```text
marketing_campaign_cleaned.csv
```

using:

```python
df.to_csv()
```

---

## Summary of Changes

The following preprocessing operations were successfully completed:

 Missing values identified and handled

 Duplicate records removed

 Column names standardized

 Date formats converted

 Text values standardized

 Data types verified and corrected

 Outliers detected

 Cleaned dataset exported

---

## Output Files

| File Name | Description |
|------------|------------|
| marketing_campaign.csv | Original Dataset |
| marketing_campaign_cleaned.csv | Cleaned Dataset |
| task1.ipynb | Jupyter Notebook Source Code |
| README.md | Project Documentation |

---

## Results

After preprocessing:

- Dataset contains consistent formatting.
- Duplicate records have been removed.
- Missing values have been handled appropriately.
- Date columns are properly formatted.
- Data quality has been improved significantly.
- Dataset is ready for exploratory data analysis, visualization, and machine learning applications.

---

## Conclusion

Data cleaning and preprocessing were successfully performed on the Customer Personality Analysis dataset. The cleaned dataset is now structured, consistent, and suitable for further analytical tasks. This task provided practical experience in handling real-world data quality issues using Python and Pandas.

---