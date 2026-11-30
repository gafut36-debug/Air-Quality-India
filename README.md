# Air Quality in India: Pollution Zones and Forecast

Programming Fundamentals · Smart Cities — Arkansas State University, Campus Querétaro (Prof. Hugo Flores)
Author: Gael Maravilla Andrade

## What it does
Analyzes India's daily Air Quality Index (AQI) to answer: **when and where is the air worst, and where is it heading?**

- Cleans the data (unique city key = area + state; keeps cities with at least 365 days: 272 cities, 31 states).
- Charts: monthly mean AQI, top-10 most polluted cities, seasonality by year.
- Decomposes the monthly series into trend + seasonal + residual.
- Groups cities into 3 pollution zones (Low 77, Medium 126, High 69) with KMeans.
- Forecasts the next 12 months with Holt-Winters (RMSE 8.8 vs 14.6 for the same-month-last-year baseline).
- Maps average AQI and zones by state.

## Data
Kaggle: [India Air Quality Index (AQI) Dataset](https://www.kaggle.com/datasets/saikiranudayana/india-air-quality-index-aqi-dataset-20232025?select=aqi.csv) — download `aqi.csv` and put it next to the notebook.

## How to use it
1. Clone this repository and install the libraries:
   `pip install -r requirements.txt`
2. Put `aqi.csv` in the same folder as the notebook.
3. Open `Air_Quality_Project.ipynb` in Jupyter and choose **Run All**.

## The three main Python libraries
**pandas** — data cleaning and reshaping: `read_csv`, `to_datetime`, `groupby`, `pivot_table` (one row per city, 12 monthly AQI columns), `resample('MS')` for the monthly series.

**geopandas** — maps: builds a GeoDataFrame from state coordinates (`points_from_xy`) and draws them over India's outline, colored by AQI or by pollution zone.

**scikit-learn** — city grouping: `KMeans` (k = 3) on each city's 12-month AQI profile, and `silhouette_score` to compare numbers of clusters.

Also used: matplotlib and seaborn (charts), statsmodels (seasonal decomposition and Holt-Winters), numpy, shapely.

## Files
- `Air_Quality_Project.ipynb` — main notebook
- `requirements.txt` — libraries
- `README.md` — this file
- `aqi.csv` — data (from Kaggle; not included if the repo is size-limited)
