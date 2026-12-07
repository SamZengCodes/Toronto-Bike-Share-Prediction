# Toronto Bike Share Predictiion

Predicting when Bike Share Toronto stations will run out of bikes, using historical trip data and like station status.

## Status
Four years of trip data (2023–2026) are cleaned and loaded into SQLite, and an hourly demand table covering every station is built, including hours with no trips. Next: adding hourly weather, social ecenomic region then features and a first forecasting model.

## Data
- Trip history: [Bike Share Toronto Ridership Data](https://open.toronto.ca/dataset/bike-share-toronto-ridership-data/) (Toronto Open Data)
- Live station status: Bike Share Toronto GBFS feed

Data files are not included in this repo. Download the trip CSVs into `data/raw/`.

## Setup
    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt

## Data Pipeline
![Data pipeline](reports/figures/pipeline.svg)

*Pipeline diagram created with Claude (Anthropic).*

1. **Collection.** Trip records for 2023–2026 come from the Bike Share Toronto Ridership dataset on Toronto Open Data, published as monthly or yearly CSVs.

2. **Cleaning.** Each year is cleaned in its own notebook with the same rules,
   then appended to one `trips` table in SQLite:
   - Removed trips under 60 seconds (glitches and redocks).
   - Removed trips over 3.6 hours (12,875 s, the 99.9th percentile of 2026), which are likely lost or unreturned bikes. The same cutoff is applied to every year for consistency.
   - Removed round trips under 2 minutes (undocking and redocking a bad bike).
   - Kept trips with no end station: they still left a real station, so they count as departures, but not as arrivals.

3. **Hourly demand.** Built separate tables of hourly departures and arrivals per station, then combined them into one table with both counts side by side.

4. **Filling quiet hours.** The hourly tables only contained hours with trips, so quiet hours were missing rather than zero. I built a full grid of every station × every hour it was active, then attached the counts and filled the gaps with 0. This grew the table from 11.8M to 28.5M station-hours; about 59% of station-hours have no trips.

## Weather data

Hourly weather comes from Environment and Climate Change Canada (ECCC), station **Toronto City**, downloaded through the Climate Data Extraction Tool as four CSV files covering 2023–2026.

**Columns kept:** temperature (°C), precipitation (mm), relative humidity (%). Wind speed and the text weather description were empty for this station and period, so they were dropped.

**Time zone.** ECCC times are in UTC, while trip times are Toronto local time (UTC−5 in winter, UTC−4 in summer). Times were parsed as UTC and converted to `America/Toronto` before formatting into the same `hour` text used by the demand table (`YYYY-MM-DD-HH:00`). Joining without this conversion would have attached weather from the wrong hour, 4–5 hours off.

**Daylight saving.**
- *Fall back:* the 1 a.m. hour occurs twice each November, giving duplicate `hour` labels (4 pairs). Each pair was combined: temperature and humidity averaged, precipitation summed, since trip counts for that hour also cover both real hours.
- *Spring forward:* the 2 a.m. hour each March doesn't exist in Toronto time. These four hours were removed.

**Missing hours.** After trimming to Jan 1, 2023 – Oct 1, 2026, 34 real hours had no reading: mostly single hours plus a few 4–5 hour blocks (several on weekdays at 10:00–14:00, likely station maintenance). The longest gap was 5 hours.
- Temperature and humidity were filled by linear interpolation (limit 6 hours).
- Precipitation in those hours was set to 0.
- A `weather_filled` column marks every estimated hour.

## Results

**Question:** can historical ridership, calendar and weather features improve
one-hour-ahead forecasts of citywide hourly departures over seasonal naive baselines?

**Setup.** Hourly citywide departures (sum over all stations), 2023-01-08 to
2026-09-30. Train on 2023–2024, validate on 2025, and test once on Jan–Sep 2026
(the final model is refit on 2023–2025). Evaluation is rolling one-step-ahead:
each forecast uses the observed previous hour.

**Model.** Linear regression on lags (1, 24 and 168 hours), the previous-24-hour
mean, temperature, precipitation, humidity, month, and day-type × hour-of-day
indicators (Tue–Thu, Mon/Fri and weekends each get their own daily profile).
Negative predictions are clipped to 0.

| Model (test, 2026) | MAE | RMSE | MAE % of mean demand |
|---|---|---|---|
| Baseline: same hour last hour | 303.6 | 481.2 | 29.3 |
| Baseline: same hour yesterday | 301.9 | 545.8 | 29.2 |
| Baseline: same hour last week | 272.2 | 507.6 | 26.3 |
| **Linear regression** | **160.4** | **258.5** | **15.5** |

The model's MAE is 41% lower than the best baseline (37% on 2025 validation).

![Actual vs predicted, one test week](reports/figures/test_week_actual_vs_predicted.png)

**Where it misses.** Sharp one-hour morning peaks are underpredicted, and
sudden drops in demand (likely rain) are overpredicted.

**Limitations.**
- Uses observed weather, i.e. assumes a perfect weather forecast.
- No holiday or event features (e.g. the Toronto Islands and Exhibition spikes).
- Snow on the ground isn't captured: ridership stayed low for days after the
  record January 25–26, 2026 storm.
- Citywide only; station-level forecasting is future work.

## Robustness

- **Uncertainty:** the MAE reduction versus the best baseline is 111.8 trips/hour,
  with a 95% interval of 83–141 (block bootstrap over weeks, 5,000 resamples,
  so that correlated hours are kept together). Relative reduction: about 41%
  (31–52%).
- **Stability across the test year:** the model beats the baseline in 8 of 9
  months. Gains are largest in spring (55–59%), when demand rises quickly and
  last week's values lag behind, and smaller in summer (22–39%). February is
  the exception (5.6% worse), possibly because snow from the record late-January
  storm suppressed ridership in a way the features don't capture.

## What this shows

1. For one-hour-ahead citywide demand, combining lags, calendar and weather
   features beats every simple seasonal rule tested, by about 41% on a
   held-out year, and the uncertainty interval excludes zero.
2. The gain isn't driven by a few periods: it holds in 8 of 9 months, under
   very different conditions (a record snowstorm, a spring ramp-up, peak summer).
3. The model adds the most value when demand changes quickly, which is when
   naive rules are weakest.

## What this does not show

- **Real-world forecast accuracy.** The model uses observed weather and the true
  previous hour; a deployed system would rely on weather forecasts, so these
  results are an upper bound.
- **That linear regression is the best model.** It was compared only against
  baselines, not against other models.
- **Station-level accuracy.** Results are for the citywide total.
- **Causal effects.** Coefficients describe associations (e.g. humidity largely
  reflects time of day and season), not what would happen if conditions changed.
- **Performance beyond the 2023–2026 period** or in other cities.