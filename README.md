# Solar Power Generation & Performance Analysis

EDA of generation and weather sensor data from two solar plants (from 15 May 2020, 15-minute readings).

## What is covered
- Data cleaning and feature extraction
- Univariate, bivariate and multivariate analysis (Plant 1)
- Plant 1 vs Plant 2 comparison, time trends, inverter ranking and downtime check

## Key findings (Plant 1)
- AC power is closely linked to solar irradiation (r = 0.99).
- Module temperature is strongly correlated with AC power (r = 0.95).
- Average DC power is about 10x average AC power, which suggests a scaling issue in the data.

## Plant 1 vs Plant 2
- AC/DC ratio in sunny readings: 9.8% (Plant 1, likely a DC scaling issue) and 97.8% (Plant 2).
- Zero output in sunny readings: 0.2% (Plant 1) and 13.1% (Plant 2).
- Plant 2 inverters vary much more in average daily yield.
- Missing 15-minute rows: 3,030 (Plant 1) and 4,110 (Plant 2).

## Dataset
[Solar Power Generation Data (Kaggle)](https://www.kaggle.com/datasets/anikannal/solar-power-generation-data)

## Run
1. `pip install -r requirements.txt`
2. Put the 4 CSV files in a `Datasets/` folder next to the notebook.
3. Open `solar_power_analysis.ipynb` and choose Run All.
