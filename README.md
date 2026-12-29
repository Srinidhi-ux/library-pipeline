# Library pipeline

This project cleans one year of data (2025) from a fictional community library and prepares it for a Tableau dashboard.

## Files
- `01_explore.ipynb`: finds the problems in the raw data. It changes nothing.
- `02_pipeline.ipynb`: builds the bronze, silver and gold tables.

## Layers
- **Bronze:** the raw files, plus the file name and load time
- **Silver:** cleaned tables with copies removed
- **Gold:** one table for each business question
  - `gold_branch_month`
  - `gold_late_returns`
  - `gold_age_category`

## How to run it
1. Open `02_pipeline.ipynb` in Google Colab.
2. Upload `members.csv`, `loans.csv`, `items.csv` and `branches.csv`.
3. Check the settings in the first code cell.
4. Choose Runtime > Restart session and run all.
5. Download the three CSV files from the `gold` folder and open them in Tableau.

The pipeline stops with an error message if a check fails. Running it twice gives the same result.

## Data
The data files are not in this repository, because the assignment says not to share them.
