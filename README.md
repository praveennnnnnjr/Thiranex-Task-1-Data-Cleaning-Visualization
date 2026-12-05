# Task 1: Data Cleaning and Visualization

This repository contains the Python workflow for the Thiranex Task 1 assignment.

## Project status
The repository structure and starter notebook are published. The original Excel dataset still needs to be added to `data/raw/` before the notebook can be executed against the assignment data. No dataset-specific results are claimed yet.

## Folder structure
```
data/
  raw/       # Place the original Excel dataset here
  cleaned/   # Cleaned CSV output is saved here
notebooks/
  Task_1_Data_Cleaning_Visualization.ipynb
visualizations/ # Charts are saved here
```

## Setup
1. Clone or download this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Put the provided Excel file inside `data/raw/` and rename it to `task1_dataset.xlsx`.
4. Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
5. Run all cells from top to bottom.

## Workflow
- Load and inspect the dataset
- Check missing values and duplicates
- Clean text fields and handle missing values
- Inspect numeric outliers using the IQR rule
- Convert date-like columns when detected
- Encode categorical columns for a separate modelling-ready export
- Create bar, histogram, line, and scatter visualizations where suitable
- Export cleaned data to `data/cleaned/`

## Notes
Cleaning decisions are documented in the notebook. Outlier capping and categorical encoding are performed on derived data, while the original raw file remains unchanged.
