# Task 1: Data Cleaning and Visualization

Completed Python workflow for the Thiranex Task 1 assignment.

## Dataset
The supplied Excel worksheet was exported to `data/raw/task1_dataset.csv` for reproducibility.
- Original size: 43 rows × 5 columns
- Missing values: Age (4), Salary (7)
- Exact duplicate rows: 1

## Cleaning
- Trimmed text fields and standardized data types.
- Removed one exact duplicate row, leaving 42 rows.
- Filled missing Age with median 36.
- Filled missing Salary with median 71,841.
- Flagged six potential Salary outliers using IQR. They remain in the cleaned data pending validation.

## Files
- `data/raw/task1_dataset.csv`: supplied source data exported to CSV
- `data/cleaned/cleaned_dataset.csv`: cleaned output
- `notebooks/Task_1_Data_Cleaning_Visualization.ipynb`: analysis notebook
- `TASK1_RESULTS.md`: findings and summary

## Run
Install packages with `pip install -r requirements.txt`, open the notebook, and run all cells. Charts are generated in `visualizations/`.
