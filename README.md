# blinkit-sales-analysis
Student: Manideep Jammalpur | Tool used: Python 3 with pandas, NumPy, Matplotlib, seaborn, SciPy and openpyxl, in Jupyter Notebook
The same page is in `screenshots/dashboard.pdf`, and all 17 charts are in `outputs/figures/`.

## Tech Stack

- Python
- Jupyter notebooks
- pandas
- NumPy
- Matplotlib
- seaborn
- SciPy
- openpyxl
- Excel workbooks

## Key Features

- Notebook `dashboard/BlinkIT_Grocery_Sales_Analysis.ipynb` with 22 code cells and 42 markdown cells
- Workbook `data/BlinkIT_Grocery_Data.xlsx` with sheets: BlinkIT Grocery Data
- Dataset `data/blinkit_cleaned.csv`: 8523 rows, 15 columns
- 17 image files in `outputs/figures/`
- 1 image files in `screenshots/`

## Project Structure

```text
dashboard/      dashboard and analysis notebook (1 files)
data/           input and cleaned data files (2 files)
outputs/        generated charts and results (17 files)
screenshots/    dashboard screenshots and exports (2 files)
```

## Local Setup

### Prerequisites

- Python 3

### Environment variables

No environment variables are used.

### Install and run

```bash
# Python environment
python3 -m venv .venv  # on Windows: python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

python -m venv .venv

# install dependencies
pip install IPython matplotlib numpy pandas scipy seaborn
pip install jupyter

# open the notebook and use Run All
jupyter notebook "dashboard/BlinkIT_Grocery_Sales_Analysis.ipynb"
# or run it top to bottom from the terminal (writes a copy to .verify_run/)
jupyter nbconvert --to notebook --execute "dashboard/BlinkIT_Grocery_Sales_Analysis.ipynb" --output-dir .verify_run
```

## Known Limitations

- No automated tests are included, so results must be checked by hand.
- The notebook stores its rendered outputs, which makes it large and slow to diff in Git.
- Charts and dashboard exports are saved files; they are not regenerated automatically.
