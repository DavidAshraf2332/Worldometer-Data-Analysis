# Worldometer COVID-19 Data Analysis

**Author:** David Ashraf  
**Project type:** Exploratory Data Analysis (EDA)

## Overview

An exploratory analysis of a historical, country-level COVID-19 dataset. The project uses Python to inspect data quality, compare cumulative case and death totals, examine cases per million people, and summarize patterns across WHO regions.

> **Data limitation:** This is a historical snapshot, not live data. The dataset has no observation-date column, so it cannot be used for time-series analysis or current public-health decisions.

## Dataset

- **File:** `data/worldometer_data.csv`
- **Rows:** 209 country/region records
- **Columns:** 16
- **Key fields:** Country/Region, Continent, Population, TotalCases, TotalDeaths, TotalRecovered, ActiveCases, per-million indicators, testing indicators, and WHO Region.
- Some columns contain missing values. Missing measurements are retained as missing rather than assumed to be zero.

## Project structure

```text
Worldometer-Data-Analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── worldometer_data.csv
└── notebooks/
    └── worldometer-data-analysis.ipynb
```

## Analysis workflow

1. Load and inspect the dataset.
2. Assess missing values, duplicate rows, and category coverage.
3. Preserve country and region labels as categorical text.
4. Compare the top countries/regions by cumulative confirmed cases.
5. Compare cases per million people to account for population size.
6. Aggregate cumulative indicators by WHO region where the region is available.
7. Explore the relationship between confirmed cases and reported deaths.
8. Summarize findings and document limitations.

## Setup and execution

```bash
git clone https://github.com/DavidAshraf2332/Worldometer-Data-Analysis.git
cd Worldometer-Data-Analysis
python -m venv .venv
```

Activate the environment, then install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Open `notebooks/worldometer-data-analysis.ipynb` and run all cells from top to bottom. The notebook reads the dataset from `../data/worldometer_data.csv` when run from its repository location.

## Tools and skills

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Exploratory data analysis
- Data-quality assessment
- Grouped aggregation and descriptive statistics
- Data visualization

## Important limitations

- The data is a historical snapshot, not a current feed.
- No date column is available; trends over time cannot be calculated.
- Missing WHO Region values are excluded from regional aggregation only. Regional sums use available reported values; missing country-level measurements can make regional totals incomplete.
- Daily-change fields are mostly missing and are not used for conclusions.
- Reported totals and rates are descriptive and should not be interpreted as causal evidence.

## Author

**David Ashraf**

- GitHub: [DavidAshraf2332](https://github.com/DavidAshraf2332)
- LinkedIn: [David Ashraf](https://www.linkedin.com/in/david-ashraf-368132252/)
