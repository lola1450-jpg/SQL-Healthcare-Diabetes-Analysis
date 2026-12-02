# SQL Diabetes Patient Analysis

## Project Overview
This healthcare analytics project uses SQLite, SQL, Python, and pandas to analyze 2,768 diabetes dataset records across 10 variables. The project investigates diabetes outcomes, patient characteristics, health measurements, and data quality.

## Project Objectives
- Analyze diabetes outcomes and patient characteristics.
- Identify trends in glucose, BMI, insulin, and blood pressure.
- Develop reusable SQL queries and database views.
- Perform data profiling and validation.
- Identify data quality issues and recommend improvements.

## Tools and Technologies
- SQL
- SQLite
- Python
- pandas
- Jupyter Notebook
- Google Colab

## SQL Skills Demonstrated
- SELECT and WHERE
- GROUP BY and ORDER BY
- Aggregate functions
- CASE statements
- Subqueries
- Window functions (RANK)
- CREATE VIEW
- LEFT JOIN
- Common Table Expressions (CTEs)
- Relational database querying
- Data quality validation

## Dataset Overview

| Metric | Value |
|---|---:|
| Total records | 2,768 |
| Variables | 10 |
| Positive diabetes outcomes | 952 |
| Negative diabetes outcomes | 1,816 |
| Positive outcome percentage | 34.39% |

## Key Findings
- 1,386 records had above-average BMI.
- 537 records met the project's defined glucose and BMI thresholds.
- 744 records had both glucose and BMI above dataset averages.
- Records with positive diabetes outcomes had higher average glucose, BMI, blood pressure, and insulin measurements.

## Data Quality Assessment

| Validation Check | Result |
|---|---:|
| Unique record IDs | 2,768 |
| Explicit missing values | 0 |
| Invalid outcome codes | 0 |
| Repeated records excluding ID | 1,990 |
| Zero insulin values | 1,330 |
| Zero skin thickness values | 800 |
| Zero blood pressure values | 125 |
| Zero BMI values | 39 |
| Zero glucose values | 18 |

## Recommendations
- Investigate repeated records before removing them.
- Evaluate potentially invalid zero measurements.
- Verify the original data collection methodology.
- Preserve raw data to support reproducibility.
- Validate data quality before further statistical analysis.

## Project Deliverables
- Ten original SQL analytical exercises
- Reusable SQL database views
- Data quality validation
- Relational JOIN exercise
- CTE exercise
- Documented findings and recommendations

[View the SQL Analysis Notebook](SQL_Diabetes_PUBLIC_PORTFOLIO_FINAL.ipynb)

## How to Run
1. Download the Jupyter Notebook.
2. Obtain the original dataset with appropriate permission.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Update the dataset file path if necessary.
5. Run the notebook cells in sequence.

## Data Privacy and Limitations
The original dataset, source link, and individual record outputs are excluded because redistribution permission has not been verified. Aggregate analytical results are retained.

The dataset contains repeated records and potentially invalid zero measurements. These limitations may affect analytical results. Findings are descriptive and are not intended for clinical diagnosis or population-level conclusions.

## Author
Ojeta R. Oke

Data Analytics | Healthcare Analytics | SQL | Python | Power BI | Data Quality

[GitHub Portfolio](https://github.com/lola1450-jpg)
