<div align="center">

# MPOX Analysis & Forecasting

Exploratory analysis of historical mpox case data with ARIMA and seasonal ARIMA forecasts.

[![Python](https://img.shields.io/badge/Python-notebook-3776AB?logo=python&logoColor=white)](Mpox_Analysis_and_Forecasting.ipynb)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](Mpox_Analysis_and_Forecasting.ipynb)
[![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)](requirements.txt)
[![statsmodels](https://img.shields.io/badge/statsmodels-time%20series-336699)](requirements.txt)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Open the notebook](Mpox_Analysis_and_Forecasting.ipynb) · [View plots](Plots_and_Forecastings) · [Read the report](Mpox_Analysis_Forecasting_Report.pdf)

</div>

> **Scope:** This is an exploratory notebook based on a fixed dataset in the repository. Its forecasts are examples tied to that historical data, not live case estimates or public-health guidance.

## At a glance

| Component | What is included |
| --- | --- |
| Data | [<code>monkeypox.csv</code>](monkeypox.csv), with date, location, case, death, per-million, and annotation fields |
| Analysis | [<code>Mpox_Analysis_and_Forecasting.ipynb</code>](Mpox_Analysis_and_Forecasting.ipynb) |
| Models | ARIMA and SARIMA/SARIMAX examples in the notebook; archived model files in [<code>MODELS/</code>](MODELS) |
| Visuals | Saved figures in [<code>Plots_and_Forecastings/</code>](Plots_and_Forecastings) and model diagrams in [<code>MODELS/</code>](MODELS) |
| Reports | [Project report (PDF)](Mpox_Analysis_Forecasting_Report.pdf), [project report (DOCX)](Mpox_Analysis_Forecasting_Report.docx), and [analysis PDF](Mpox_Analysis_and_Forecast.pdf) |

## Analysis workflow

~~~mermaid
flowchart TD
    CSV["monkeypox.csv"] --> Inspect["Inspect dates, fields, and missing values"]
    Inspect --> Prepare["Convert dates, fill selected fields, remove duplicates and outliers"]
    Prepare --> EDA["Explore daily trends, locations, and relationships"]
    EDA --> Series["Aggregate new cases by date"]
    Series --> Diagnose["ADF, ACF, and PACF checks"]
    Diagnose --> ARIMA["Fit ARIMA examples"]
    Diagnose --> SARIMA["Fit seasonal SARIMAX example"]
    ARIMA --> Forecast["Generate forecasts and plots"]
    SARIMA --> Forecast
~~~

The notebook explores global cases and deaths over time, leading locations by cases and cases per million, case fatality ratios, correlations, geographic views, and selected country series. It fits an ARIMA example with order <code>(5, 1, 0)</code> and a seasonal SARIMAX example with order <code>(5, 1, 0)</code> and seasonal order <code>(1, 1, 1, 7)</code>. Forecast cells illustrate multiple horizons; these are notebook examples rather than a deployed forecasting service.

## Repository figures

The following images are referenced directly from this repository:

| ARIMA model | Seasonal model |
| --- | --- |
| ![Repository ARIMA block diagram](MODELS/ARIMA_Block_diagram.jpeg) | ![Repository SARIMAX block diagram](MODELS/SARIMAX_Block_diagram.jpeg) |

| Saved visualization | Saved visualization |
| --- | --- |
| ![Repository plot 1](Plots_and_Forecastings/plot1.png) | ![Repository plot 10](Plots_and_Forecastings/plot10.png) |

[Browse all 14 saved plots](Plots_and_Forecastings).

## Run the notebook

1. Clone the repository and create an environment. Python 3.10 is a practical choice for the pinned dependencies.

   ~~~bash
   git clone https://github.com/itzdineshx/MPOX_Analysis_Forecasting.git
   cd MPOX_Analysis_Forecasting
   python -m venv .venv
   # macOS/Linux: source .venv/bin/activate
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ~~~

2. The notebook also imports <code>geopandas</code> and <code>folium</code> for map-related cells; these packages are **not** listed in <code>requirements.txt</code>. Install them if you intend to run those cells:

   ~~~bash
   python -m pip install geopandas folium
   ~~~

3. Open the notebook:

   ~~~bash
   jupyter notebook Mpox_Analysis_and_Forecasting.ipynb
   ~~~

4. Before running the CSV load cell locally, change <code>pd.read_csv("/content/monkeypox.csv")</code> to <code>pd.read_csv("monkeypox.csv")</code>. The committed path is for Google Colab. Alternatively, [open in Colab](https://colab.research.google.com/github/itzdineshx/MPOX_Analysis_Forecasting/blob/main/Mpox_Analysis_and_Forecasting.ipynb) and upload or copy the CSV to <code>/content/monkeypox.csv</code>.

The geography cell downloads a Natural Earth ZIP file during execution, so that part requires network access. Some cells write HTML or display plots when run; the repository already contains saved figures for browsing without rerunning the notebook.

## Files

~~~text
MPOX_Analysis_Forecasting/
├── Mpox_Analysis_and_Forecasting.ipynb   # analysis and forecast cells
├── monkeypox.csv                         # committed historical dataset
├── requirements.txt                      # pinned core Python packages
├── Plots_and_Forecastings/               # 14 saved PNG figures
├── MODELS/                               # diagrams and ZIP model archives
├── Mpox_Analysis_Forecasting_Report.pdf  # project report
├── Mpox_Analysis_Forecasting_Report.docx # editable report
├── Mpox_Analysis_and_Forecast.pdf        # additional analysis document
└── LICENSE
~~~

Model ZIP archives also appear in the repository root. The notebook itself is the source of the analysis steps; there is no separate <code>src/</code>, <code>data/</code>, or <code>notebooks/</code> directory.

## Interpretation and limitations

- The committed CSV is a snapshot. The README does not establish a verified original publisher or update cadence for this particular file; check the dataset provenance and date range before reuse.
- The notebook uses filtering and selected missing-value fills. Review their effect on totals and country comparisons before interpreting plots.
- An in-sample or misaligned metric does not establish forecast performance. Use a dated holdout or rolling-origin evaluation before comparing models or reporting accuracy.
- Longer forecast horizons are especially sensitive to reporting changes, missing observations, and shifting outbreak dynamics. Treat the charts as exploratory examples.

## License

Code is provided under the [MIT License](LICENSE). Check the provenance and terms of the dataset and any included third-party assets separately.
