# National Park Visitation Forecasting

**Author:** Amber Marquiss

## Project overview

This project investigates whether monthly visitation to U.S. national parks can be predicted using historical visitation, weather, seasonality, holidays, and travel patterns. The objective is to help visitors identify potentially less crowded travel periods and provide park managers with information to support staffing, transportation, campground planning, and visitor services.

The analysis examines 63 national park visitation series over ten complete calendar years (2016–2025). Rather than assuming that every park follows the same seasonal pattern, the project compares regression models separately for each park.

## Research question

How accurately can monthly recreation visits be estimated using historical visitation, weather conditions, seasonal patterns, and calendar-related features?

## Data sources

| Source | Purpose |
| --- | --- |
| [National Park Service Visitor Use Statistics](https://irma.nps.gov/Stats/) | Historical monthly Total Recreation Visits (TRV) by park. [Original study extract](https://irma.nps.gov/DataStore/DownloadFile/756959?Reference=2317666). |
| [National Park Service Developer API](https://developer.nps.gov/api/v1/parks) | Park metadata, names, and geographic coordinates used for weather matching. |
| [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) | Daily temperature, precipitation, and snowfall, aggregated to park-month observations. |
| Engineered calendar and historical features | Month, season, holiday and peak travel periods, COVID-period indicator, prior visitation, and rolling averages. |

Each observation represents one park in one month. Monthly visits are counts of recreation visits, not necessarily unique individuals.

## Analytical approach

1. **Data collection and preparation:** Filter NPS records to the official national park series and TRV statistics, standardize fields, remove invalid values, and join park-level weather. Cache weather downloads so interrupted requests can resume.
2. **Exploratory data analysis:** Examine monthly and seasonal patterns, missing data, park-level variation, visitation trends, weather relationships, and the disruption in 2020.
3. **Feature engineering:** Create calendar and holiday indicators, seasonal variables, the prior month's visits, same-month visits from the prior year, and a shifted three-month rolling average. Shifting historical features prevents the current month's visitor count from predicting itself.
4. **Model development:** Compare Linear Regression, Random Forest Regression, and Gradient Boosting Regression independently for each park.
5. **Time-based evaluation:** Select each park's model using the lowest validation mean absolute error (MAE), then evaluate the selected model on the held-out test year.

| Dataset | Period | Purpose |
| --- | --- | --- |
| Training | 2016–2023 | Learn the historical relationships, subject to feature availability. |
| Validation | 2024 | Select the best model for each park using MAE. |
| Test | 2025 | Evaluate predictions on later observations. |

## Key findings

- **Seasonality differs by park.** Forty-six of the 63 park series peaked in summer, while others peaked in spring, fall, or winter.
- **60 park series were successfully modeled.** Kings Canyon, Sequoia, and Virgin Islands were skipped because required weather data were unavailable in the original modeling file.
- **No single regression model performed best for every park.** Random Forest was selected most often in the reported analysis, but simpler Linear Regression and Gradient Boosting were also useful for individual parks.
- **Model performance varied considerably.** The final project presentation reported the following averages across the 60 completed park models:

| Metric | Average held-out 2025 performance |
| --- | ---: |
| Mean Absolute Error (MAE) | 17,556 visits |
| Root Mean Squared Error (RMSE) | 22,949 visits |
| R-squared (R²) | 0.64 |

Thirty-seven of the 60 park models achieved an R² of at least 0.80. However, other parks had weaker or negative test R² values. These averages summarize the original historical analysis and should not be interpreted as the expected accuracy for every park.

## Practical implications

For visitors, park-specific forecasts and seasonal patterns can help identify alternative travel periods, alongside weather conditions and trail access. For park managers, expected visitation can support resource planning and visitor communications. The results are decision-support estimates, not guarantees of crowd size or safe access.

## Project files

- [notebooks/](notebooks/) — Jupyter Notebook code, data preparation, visualizations, modeling, and evaluation.
- [reports/](reports/) — Supporting project documentation and presentation materials.

## Run locally

1. Download or clone the national-park-analytics repository, then open the national-park-visitor-forecasting project.
2. Create a Python environment and install the core dependencies:

   ```bash
   python -m pip install pandas numpy matplotlib requests scikit-learn jupyterlab
   ```

3. Start JupyterLab:

   ```bash
   python -m jupyter lab
   ```

4. Open the forecasting notebook in the notebooks folder. Review the study-year settings, NPS data URL, weather cache paths, and API configuration.
5. Use your own National Park Service API key when park metadata must be retrieved. Obtain a key through the [NPS developer portal](https://www.nps.gov/subjects/developer/index.htm) and supply it locally, preferably through an environment variable. Never publish API keys in notebook code, cell outputs, or Git history.
6. Run the notebook in order. Downloading weather from Open-Meteo for all parks can take time and is subject to service limits. The weather cache is designed to allow resumed downloads; follow the notebook's instructions for enabling or disabling missing-weather requests.

A fresh run may require data retrieval and may yield different results if source records, weather coverage, dependency versions, or analysis-year settings change. The reported results above are historical; this README update does not represent a new model run.

## Limitations and future improvements

- The historical evaluation uses observed weather. Operational forecasts would require weather forecasts or historical climate averages available at the time of prediction.
- Lag and rolling features require recent actual visitation. The historical evaluation does not establish accuracy for a full year of forecasts generated in advance without those observations.
- The models do not directly account for wildfire, road closures, reservation changes, construction, local events, or travel costs.
- Monthly park-level counts do not measure daily crowding, trail congestion, or individual visitor experience.
- Missing weather coverage prevented modeling three park series.
- Future work could compare models with and without weather, benchmark against a seasonal naive forecast, resolve weather gaps, and evaluate prediction uncertainty through rolling-origin backtesting.

## Skills demonstrated

Python · pandas · NumPy · Matplotlib · scikit-learn · Jupyter Notebook · REST APIs · Data integration · Exploratory data analysis · Feature engineering · Regression modeling · Time-based validation · Data visualization · Model evaluation

[Return to the National Park Analytics repository](../README.md) | [View my portfolio](https://amberm28.github.io/)
