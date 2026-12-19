# S&P 500 Volatility Forecasting with Transformers

FinTech portfolio project exploring whether macroeconomic event information can improve forecasts of S&P 500 volatility. The research combines market time-series features with event text representations and evaluates Transformer-based forecasting against baseline models.

## Project structure

```text
.
??? docs/
?   ??? content_redacted.docx   # Thesis document copy with student ID removed
??? notebooks/
?   ??? Data_Collection.ipynb  # Market and macro-event data collection / preparation
?   ??? Model.ipynb            # Feature engineering, model training, and evaluation
??? presentations/
?   ??? KLTN - Ph?m Nguy?n Nh?t Duy.pdf
??? README.md
??? requirements.txt
??? .gitignore
```

## Research workflow

1. Collect S&P 500 market data and volatility-related inputs.
2. Prepare macroeconomic event records and generate text embeddings with FinBERT.
3. Align event features with the market time series.
4. Train and evaluate Transformer and baseline forecasting models.

## Setup

Use Python 3.10 or 3.11 and install the packages below:

```bash
python -m venv .venv
# Activate the virtual environment, then:
pip install -r requirements.txt
```

Open the notebooks in Jupyter and run cells in order. Data files are intentionally excluded from this portfolio snapshot; provide the datasets at the paths expected by the notebooks before running the modeling workflow. Data collection may also require a compatible Chrome installation for browser-based event retrieval.

## Scope and limitations

This repository presents an academic prototype for research and portfolio review. Forecasts are not investment advice. Results depend on data availability, event timestamp alignment, and the selected evaluation period; they should not be interpreted as evidence of tradable performance without further out-of-sample validation.

## Data and attribution

Review the data providers? terms and cite the sources used for market prices, volatility data, and macroeconomic event records when redistributing datasets or derived outputs.
