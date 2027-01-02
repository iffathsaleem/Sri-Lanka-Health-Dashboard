# Sri Lanka Health Dashboard

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://srilankahealthdashboard.streamlit.app/) · [View the dataset](Sri%20Lanka%20Health%20Statistics.csv) · [Data preparation notebook](Data_Pre_Processing/Data_Pre_Processing.ipynb)

How have health outcomes in Sri Lanka changed since 1960? This interactive dashboard helps policymakers and researchers explore **252 indicators across 12 health categories**. It brings together 8,095 annual observations spanning 1960–2023, with coverage varying by indicator.

## Explore the dashboard

- **Overview** shows data coverage and animated trends. Use the category tabs and play or pause the charts to inspect individual years.
- **Data Analysis** lets you choose a topic such as maternal and child health, infectious diseases, health expenditure or demographics. Each page shows trends, recent values and the underlying records.
- **Comparative Insights** lets you select indicators and a year range. Use trend lines for related measures, small multiples for different units, or the correlation matrix to examine how series move together.
- **Executive Summary** highlights key findings. **About** provides geographic context through an interactive Folium map of Sri Lanka.

## What the data shows

| Indicator | First observation | Latest observation |
| --- | ---: | ---: |
| Life expectancy at birth | 60.7 years (1960) | 76.6 years (2022) |
| Infant mortality per 1,000 live births | 68.1 (1960) | 5.6 (2022) |
| DPT immunisation among children aged 12–23 months | 46% (1980) | 99% (2023) |

To verify the table, open the [CSV](Sri%20Lanka%20Health%20Statistics.csv) and filter `Indicator_Code` to `IND_157` for life expectancy, `IND_154` for infant mortality or `IND_038` for DPT immunisation. Sort by `Year` from oldest to newest and read the first and last `Value` for each code. Life expectancy is rounded to one decimal place.

The latest year differs across series. For example, the 2023 DPT figure has no matching 2023 infant mortality observation in this dataset.

## Data and methods

The source is the [World Bank health indicators for Sri Lanka](https://data.humdata.org/dataset/world-bank-health-indicators-for-sri-lanka), distributed through the Humanitarian Data Exchange. The [preparation notebook](Data_Pre_Processing/Data_Pre_Processing.ipynb) cleans the source records, removes rows missing a year or value and assigns indicator codes. The app uses [categories.py](categories.py) to group indicators by name and caches the processed data.

In **Comparative Insights**, the forecasting view fits an ARIMA(1,1,1) model to one selected series and projects five years beyond its last observation in the chosen range. If the model fails to fit, the app uses a linear trend. These projections are exploratory. Correlations alone cannot establish causation.

## Run locally

Use Python 3.12 and run these commands from the repository root. The app reads the included CSV directly.

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS or Linux
# source .venv/bin/activate

python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Development and testing

I built the dashboard in stages, starting with time-series charts and navigation before adding comparisons and forecasting. The coursework test log records five manual checks covering category navigation, indicator comparisons, year selection, the About page and map, and animation playback.

Developed by Iffath Saleem for Data Science Project Lifecycle at the University of Westminster (2024–25).
