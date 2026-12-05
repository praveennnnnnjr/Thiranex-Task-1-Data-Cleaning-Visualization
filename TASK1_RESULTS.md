# Task 1 Results: Data Cleaning & Visualization

## 1. Dataset overview
- Source: supplied Excel workbook, worksheet `Sample_data_cleaning_project`
- Original size: **43 rows × 5 columns**
- Columns: `Name`, `Age`, `Salary`, `Join_Date`, `Department`

## 2. Initial data quality
| Column | Missing values |
|---|---:|
| Name | 0 |
| Age | 4 |
| Salary | 7 |
| Join_Date | 0 |
| Department | 0 |

Exact duplicate rows: **1**.

## 3. Cleaning steps
1. Trimmed whitespace in text fields.
2. Converted Age and Salary to numeric values and Join_Date to datetime.
3. Removed one exact duplicate row: **43 → 42 rows**.
4. Filled missing Age values with median **36**.
5. Filled missing Salary values with median **71,841**.
6. Checked Salary outliers using the IQR rule. Potential outliers were flagged, not removed, because unusual values require domain validation.

After cleaning, the dataset has **42 rows** and **0 missing cells**.

## 4. Salary outlier check
- Q1: **68,500**
- Q3: **77,421**
- IQR: **8,921**
- Lower bound: **55,118.50**
- Upper bound: **90,802.50**
- Potential outliers: **6**

## 5. Department summary
| Department | Employees | Average salary | Average age |
|---|---:|---:|---:|
| Finance | 10 | 65,614.10 | 34.70 |
| HR | 22 | 95,294.00 | 33.77 |
| IT | 10 | 245,670.60 | 36.70 |

## 6. Visualizations
Charts are saved in `visualizations/`:
- Age distribution
- Average salary by department
- Age vs salary by department

## 7. Output
The cleaned file is saved as `data/cleaned/cleaned_dataset.csv`. The raw source export remains unchanged in `data/raw/`.
