# [Comparing Equity Performance with the LSEG Data Library for Python](https://developers.lseg.com/en/article-catalog/article/comparing-equity-performance-lseg-data-library-python)

This sample demonstrates how to retrieve historical equity prices with the LSEG Data Library for Python, normalize prices, and compare historical returns, volatility, and drawdowns for Microsoft, Apple, and IBM.

The runnable example is [`data-lib-comparing-equity-perf.ipynb`](data-lib-comparing-equity-perf.ipynb). For detailed explanations and API guidance, see the [LSEG Data Library for Python documentation](https://developers.lseg.com/en/api-catalog/lseg-data-platform/lseg-data-library-for-python/documentation).

## Requirements

- Python environment with JupyterLab
- LSEG Workspace access with the required data entitlements
- LSEG Data Library for Python configured for your environment

The sample uses daily `TRDPRC_1` prices for `MSFT.O`, `AAPL.O`, and `IBM.N` from January 2024 through December 2025. Actual results depend on data availability, entitlements, and adjustment settings. The analysis is based on historical price data and is not investment advice.

## Setup

Install the dependencies in the active Python environment:

```bash
python -m pip install -r requirements.txt
```

Make sure your LSEG Workspace session and Data Library configuration are ready before running the notebook. See the [official documentation](https://developers.lseg.com/en/api-catalog/lseg-data-platform/lseg-data-library-for-python/documentation) for installation, configuration, and session details.

## Run

Start JupyterLab from this directory:

```bash
jupyter lab
```

Open `data-lib-comparing-equity-perf.ipynb` and run the cells in order. The first code cell opens the LSEG Data Library session; the final code cell closes it.
