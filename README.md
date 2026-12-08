# Market Analysis and Stock Segmentation Using RFM

6BUIS017W CRM & CM with Business Intelligence: Individual Coursework

## How to run
1. Open `Stock_Market_Analysis.ipynb` in Google Colab, or in Jupyter.
2. Keep the `data/` folder next to the notebook. The notebook uses these saved files and does not download again.
3. Run all cells. Results are written to `outputs/`.

To download fresh data instead, delete the files in `data/`. The notebook will then use yfinance (`pip install yfinance`).

## Study settings
- Price period: 1 January 2021 to 1 January 2025 (end date exclusive)
- Benchmark: S&P 500 (^GSPC)
- Data source: yfinance, with `auto_adjust=False` and `actions=True`
- Observation date: 31 December 2024
- RFM window: latest 60 trading sessions (7 October 2024 to 31 December 2024)
- K-means: `random_state=42`, `n_init=20`

## Files
| Folder / file | Contents |
|---|---|
| `data/sp500_tickers.csv` | S&P 500 ticker list snapshot |
| `data/stock_prices_raw.csv.gz` | Daily share prices and volume (compressed CSV, which pandas reads directly) |
| `data/benchmark_raw.csv` | Daily ^GSPC prices |
| `outputs/final_feature_table.csv` | One row per included share: return, beta, R, F, M, sector |
| `outputs/four_clustering_solutions.csv` | Cluster labels for all four baseline solutions |
| `outputs/exclusion_log.csv` | Excluded tickers and reasons |
| `outputs/rfm_monetary_removal_comparison.csv` | Full RFM compared with R and F only (Ward) |
| `outputs/*_sector_composition.csv` | Sector share of each cluster |
| `requirements.txt` | Package versions used |
