# 6BUIS017W CWK2 – Predicting Microsoft (MSFT) Stock Prices

Notebook for Task A of 6BUIS017W Coursework 2: next-day MSFT price prediction using moving averages, EMA and RSI, with linear regression and random forest models.

## Files

| File | What it is |
| --- | --- |
| `msft_cwk2.ipynb` | Main notebook (Tasks A1–A7) |
| `requirements.txt` | Package versions used |
| `data/msft_daily_2021-01-01_2026-01-01.csv` | Saved Yahoo Finance snapshot used for the results |
| `data/metadata.json` | Extraction time and package versions |
| `outputs/features_dataset.csv` | Features and next-day target |
| `outputs/test_predictions.csv` | 2025 test-set predictions |
| `outputs/results_summary.json` | All reported metrics |
| `figures/` | Figures 1–4 used in the report |

## Setup

- Data: MSFT daily prices from Yahoo Finance (`yfinance`), 1 Jan 2021 to 31 Dec 2025. Adjusted Close is the price field.
- Train: 2021–2024. Test: 2025 (chronological split, no shuffling).
- Random seed: 42.
- Python 3.13.18. Package versions are in `requirements.txt`.

## How to run

1. Open `msft_cwk2.ipynb` in Google Colab or Jupyter.
2. Install packages: `pip install -r requirements.txt`
3. Run all cells from top to bottom.

If Yahoo Finance is unavailable, the notebook loads the saved CSV in `data/`, so the results can be reproduced exactly.
