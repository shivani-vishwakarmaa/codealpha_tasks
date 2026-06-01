# Unemployment Analysis with Python

## Introduction

This project looks at unemployment trends in India using simple Python tools. It uses real datasets to explore how unemployment changes over time and across states.

## Objectives

- Load and clean unemployment datasets
- Explore trends over time (monthly and yearly)
- Compare regions / states
- Visualize patterns with charts to make insights easier to understand

## Technologies Used

- Python
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook

## Dataset Information

- `Unemployment_in_India.csv`: State-level unemployment data with dates and estimated rates.
- `Unemployment_Rate_upto_11_2020.csv`: National/state monthly rates up to November 2020 (used for comparison/validation).

Place the CSV files in the `data/` folder next to the notebook.

## Steps Performed

1. Read the CSV files using `pandas`.
2. Clean and format columns (parse dates, trim names, drop missing values).
3. Create summary statistics and check for missing data.
4. Plot time series of unemployment rates.
5. Compare averages by state/region and plot top/bottom states.
6. Add deeper visuals: distribution plot, boxplots, state-level small multiples, year–month heatmap, COVID-era comparison, and rolling averages.

## Key Insights
- The national unemployment rate rose sharply in 2020 during the COVID-19 shock, then started to stabilize.
- A few states consistently have higher unemployment and larger month-to-month swings compared to others.
- Monthly averages show some seasonal patterns — certain months tend to be higher across years.


## How to Run the Project

1. Install Python (3.8+ recommended).
2. Install required packages. You can run:

```bash
pip install pandas numpy matplotlib seaborn jupyter
# Or if you have a requirements.txt:
pip install -r requirements.txt
```

3. Open the notebook `Unemployment_analysis.ipynb` in Jupyter:

```bash
jupyter notebook
# then open the file Unemployment_analysis.ipynb from the browser
```

4. Run the cells in order. If a cell fails, check column names and that the CSVs are in `data/`.

## Conclusion

This project  look at unemployment data for India. The notebook shows how to load data, clean it, and create useful visualizations. You can extend it by adding maps, statistical tests, or more interactive plots.


