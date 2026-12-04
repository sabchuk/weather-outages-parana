# Notebooks

Run in numeric order. Each notebook reads the files saved by the previous ones in `data/processed/`.

| Notebook | Purpose |
|---|---|
| `01_aneel_preparation.ipynb` | Load, filter, validate and classify the ANEEL interruption records |
| `02_meteorological_preparation.ipynb` | Prepare the INMET station data and build daily indicators |
| `03_daily_series_and_join.ipynb` | Build daily outage series and join them with the weather |
| `04_analysis.ipynb` | Severe-day definition, regression models, excess outages, robustness and figures |
