# Middlesex Air Quality (PM2.5) - 2020 and 2021

Daily PM2.5/AQI from EPA AQS for Middlesex County, NJ, paired with daily weather from Open-Meteo. The notebook pulls data, cleans/merges on `date_local`, explores patterns, and fits baseline linear checks plus tree-based regressors (RandomForest, Gradient Boosting, Extra Trees), including an out-of-time test on 2021.

## Results

Weather alone explained about 16% of the variation in daily PM2.5 at best, on held-out 2020 days and on 2021.

| Model | Tested on | R² | MSE |
| --- | --- | ---: | ---: |
| Random forest | Held-out 20% of 2020 | **0.164** | 13.31 |
| Extra trees | Held-out 20% of 2020 | 0.127 | 13.90 |
| Gradient boosting | Held-out 20% of 2020 | 0.052 | 15.08 |
| Random forest trained on all of 2020 | 2021 | 0.162 | 18.72 |

A linear model with the same six weather features reached an R² of 0.122 on the data it was fitted to.

The held-out set is one random split of 73 days, so small gaps between models may not mean much.

The PM2.5 data comes from one monitoring site with two instruments. On days when both ran (83 in 2020 and 113 in 2021), the notebook averages them. An earlier version kept one arbitrary record per date and lost 69 days of 2020 because that record had no AQI. It scored up to 0.326 on a smaller test set, so the two sets of scores aren't directly comparable.

## Data
- `pm25_middlesex_2020_daily.json`: EPA AQS daily PM2.5/AQI for 2020 (Middlesex County).
- `pm25_middlesex_2021_daily.json`: EPA AQS daily PM2.5/AQI for 2021.
- `meteo_middlesex_2020_daily.json`: Open-Meteo daily weather for 2020.
- `meteo_middlesex_2021_daily.json`: Open-Meteo daily weather for 2021.

## Notebook workflow (main.ipynb)
1. Fetch PM2.5/AQI (EPA AQS) and weather (Open-Meteo) for Middlesex County.
2. Average the two instruments into one PM2.5 and AQI value per date, merge on `date_local`; clean: coerce numerics, drop negatives, drop rows with missing modeling fields.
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
- To use the provided JSON files, run `import json` first, then run the cells in order and skip the four that start with `# Pull`.
- To download the data again, put your own EPA AQS email and key in the first `# Pull` cell and run every cell in order.

## Video
https://drive.google.com/file/d/1wiPq_1ecoi5814Xc-KCNbfhsvyVmm_IR/view?usp=sharing
