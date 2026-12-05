# Task 1: Data Cleaning and Visualization

Completed Python workflow for the Thiranex Task 1 assignment, based on the supplied Excel workbook.

## Dataset
- Original size: **43 rows × 5 columns**
- Columns: Name, Age, Salary, Join_Date, Department
- Missing values: Age (**4**), Salary (**7**)
- Exact duplicate rows: **1**

## Cleaning performed
- Trimmed whitespace in text fields and standardized data types.
- Removed one exact duplicate row, leaving **42 rows**.
- Filled missing Age values with median **36**.
- Filled missing Salary values with median **71,841**.
- Flagged **6 potential Salary outliers** using the IQR rule. These are retained pending validation rather than automatically deleted.
- Final cleaned data has no missing cells.

## Visualizations
- [Age distribution](visualizations/age_distribution.svg)
- [Average salary by department](visualizations/average_salary_by_department.svg)
- [Age vs salary by department](visualizations/age_vs_salary.svg)

## Repository contents
- `data/raw/task1_dataset.csv`: original worksheet exported to CSV
- `data/cleaned/cleaned_dataset.csv`: cleaned dataset
- `notebooks/Task_1_Data_Cleaning_Visualization.ipynb`: executable Python notebook
- `visualizations/`: generated charts
- `TASK1_RESULTS.md`: detailed findings

## Run locally
1. Clone or download this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebooks/Task_1_Data_Cleaning_Visualization.ipynb` in Jupyter or VS Code.
4. Run all cells from top to bottom.

The notebook reads the raw CSV using a relative path and regenerates the cleaned CSV and chart images.
