# Retail Sales Analysis (Global Superstore)

A concise, interview-ready analysis of Global Superstore retail sales. The notebook cleans the data, explores trends, computes core KPIs, and produces in-notebook charts. A Power BI guide is included for building a dashboard from the cleaned data.

## Project Structure
- `Retail Sales Analysis.ipynb` — main analysis notebook (cleaning, EDA, KPIs, visuals)
- `Superstore.csv` — raw data (place in project root or `data/`)
- `Superstore_cleaned.csv` — cleaned/exported dataset (created by the notebook)
- `requirements.txt` — minimal Python dependencies
- `.gitignore` — ignore caches, venvs, large data files
- `data/` — optional folder to store local CSVs (not tracked by git)

## Setup
1) Create and activate a virtual environment
```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Mac/Linux
```

2) Install dependencies
```bash
pip install -r requirements.txt
```

3) Launch Jupyter
```bash
jupyter notebook
```
Open `Retail Sales Analysis.ipynb` and run all cells.

## Data
- Place `Superstore.csv` in the project root (or `data/`).
- The notebook loads with robust encoding fallbacks (utf-8, utf-8-sig, cp1252, latin1).
- The notebook writes `Superstore_cleaned.csv` for reuse (e.g., in Power BI).

## What the Notebook Does
- Data Cleaning: duplicates removal, missing values handling, date parsing, helper time columns (Year/Quarter/Month)
- EDA: numeric summary, monthly trends, category profitability, region/segment performance
- KPIs: Total Sales, Total Profit, Profit Margin, AOV, Monthly Growth (avg)
- Visuals: time trends, category/region bars, segment donut, top customers, category–region margin heatmap
- Export: saves a cleaned CSV for BI or further analysis

## Power BI (Optional)
- Use `Superstore_cleaned.csv` for a quick dashboard
- Include slicers (Region, Category, Time), a line chart for trends, bars for category/region, a map by State, a donut for Segment, and a Top 10 Customers table

## Reproducibility
- The notebook prints Python and package versions
- `requirements.txt` pins core libs for consistent environments

## License
MIT
