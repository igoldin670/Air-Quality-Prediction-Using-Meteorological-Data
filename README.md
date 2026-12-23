# Middlesex Air Quality (PM2.5) - 2020 and 2021

Daily PM2.5/AQI from EPA AQS for Middlesex County, NJ, paired with daily weather from Open-Meteo. The notebook pulls data, cleans/merges on `date_local`, explores patterns, and fits baseline linear checks plus tree-based regressors (RandomForest, Gradient Boosting, Extra Trees), including an out-of-time test on 2021.

## Results

Weather alone explained only part of the change in daily PM2.5, and the model did worse on a new year.

| Model | Tested on | R² | MSE |
| --- | --- | ---: | ---: |
| Extra trees | Held-out 20% of 2020 | **0.326** | 16.92 |
| Random forest | Held-out 20% of 2020 | 0.317 | 17.15 |
| Gradient boosting | Held-out 20% of 2020 | 0.251 | 18.79 |
| Random forest trained on all of 2020 | 2021 | 0.151 | 21.28 |

A linear model with the same six weather features reached an R² of 0.113 on the data it was fitted to.

These figures come from a re-run on the included JSON files. The extra trees output saved in the notebook shows 0.306 and 18.92, which did not reproduce. The other models matched.

## Data
- `pm25_middlesex_2020_daily.json`: EPA AQS daily PM2.5/AQI for 2020 (Middlesex County).
- `pm25_middlesex_2021_daily.json`: EPA AQS daily PM2.5/AQI for 2021.
- `meteo_middlesex_2020_daily.json`: Open-Meteo daily weather for 2020.
- `meteo_middlesex_2021_daily.json`: Open-Meteo daily weather for 2021.

## Notebook workflow (main.ipynb)
1. Fetch PM2.5/AQI (EPA AQS) and weather (Open-Meteo) for Middlesex County.
2. Merge on `date_local`; clean: dedupe by date, coerce numerics, drop negatives, drop rows with missing modeling fields.
3. EDA: correlation heatmaps, PM2.5 vs temp/humidity plots, residuals, feature importances.
4. Models:
   - Linear fits on single features.
   - Multivariate models
   - RandomForest/Gradient Boosting/Extra Trees with 2020 train/test split for in-year metrics.
   - RandomForest trained on all 2020, tested on 2021 (out-of-time).
5. Outputs: R^2/MSE, feature importances, and plots.

## Requirements
- Python 3, pandas, numpy, matplotlib, seaborn, scikit-learn, requests.
- Install via pip:
  ```
  pip install pandas numpy matplotlib seaborn scikit-learn requests
  ```

## Running
- Open `main.ipynb` in Jupyter/VS Code.
- Run cells in order; network access is needed for the API fetch steps, or use the provided JSON files to skip fetching.

## Video
https://drive.google.com/file/d/1wiPq_1ecoi5814Xc-KCNbfhsvyVmm_IR/view?usp=sharing
