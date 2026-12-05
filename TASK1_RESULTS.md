# Task 1 Results: Data Cleaning & Visualization

## Dataset overview
- Source: supplied Excel workbook, worksheet `Sample_data_cleaning_project`
- Original size: **43 rows × 5 columns**
- Columns: `Name`, `Age`, `Salary`, `Join_Date`, `Department`

## Data quality findings
- Missing Age values: **4**
- Missing Salary values: **7**
- Exact duplicate rows: **1**
- No missing values in Name, Join_Date, or Department.

## Cleaning performed
1. Trimmed whitespace in text fields.
2. Converted Age and Salary to numeric values and Join_Date to datetime.
3. Removed one exact duplicate, leaving **42 rows**.
4. Filled missing Age values with median **36**.
5. Filled missing Salary values with median **71,841**.
6. Kept potential salary outliers and flagged them for review rather than deleting or capping them without business context.

## IQR outlier check
- Q1: **68,500**
- Q3: **77,421**
- Lower bound: **55,118.50**
- Upper bound: **90,802.50**
- Potential salary outliers flagged: **6**

Outliers are potential unusual values, not confirmed errors. They remain in the cleaned data pending validation.

## Department summary
| Department | Employees | Average salary | Average age |
|---|---:|---:|---:|
| Finance | 10 | 65,614.10 | 34.70 |
| HR | 22 | 95,294.00 | 33.77 |
| IT | 10 | 245,670.60 | 36.70 |

## Files
- `data/raw/task1_dataset.csv`: original worksheet exported to CSV
- `data/cleaned/cleaned_dataset.csv`: cleaned dataset
- `notebooks/Task_1_Data_Cleaning_Visualization.ipynb`: executable analysis notebook

## Run
Install requirements with `pip install -r requirements.txt`. Open the notebook and run all cells. It reads the raw CSV using a relative path and regenerates the cleaned CSV and charts.
