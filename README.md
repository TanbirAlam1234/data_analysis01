# Seasonal Agriculture Performance Analysis

Exploratory data analysis of 4,000 farms across the Kharif, Rabi and Zaid seasons

## Question
How do season and crop affect yield, profit and water efficiency?

## Method
- Python: pandas, NumPy, matplotlib, seaborn, SciPy
- Cleaning: dropped duplicates, filled missing numeric values with the median
- Grouped comparisons, boxplots, scatterplots, a correlation heatmap and outlier checks (IQR)
- One-way ANOVA for yield and profit across seasons

## Findings
- Profit differs significantly by season (p < 0.001). Yield does not (p = 0.21).
- Kharif had the highest average profit; Zaid averaged a loss.
- Crop mattered more than season: sugarcane and chilli led on profit, while rice, wheat and maize averaged a loss.
- Limitation: sugarcane yields far exceed other crops, so cross-crop yield averages are skewed. A within-crop comparison is the next step.

## Run it
Open the notebook in Google Colab, upload `seasonal_agriculture_performance_dataset.csv` and run all cells.
Dataset source: provided during the AICTE and VOIS for Tech Data Analytics internship (Edunet Foundation)
