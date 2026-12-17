# Dataset: `data/smard_final.csv`

Hourly data for the German power market, used in Part B of `pls_vs_pcr.ipynb`.

| Item | Value |
|---|---|
| Rows | 26,232 (one per hour) |
| Columns | 44 (first column is the timestamp index) |
| Period | 2023-12-04 00:00 to 2026-11-30 23:00 (Europe/Berlin time, with UTC offset) |
| Target | `price_DE_LU` (day-ahead price, Germany-Luxembourg, EUR/MWh) |
| Sources | SMARD (Bundesnetzagentur) for generation, consumption, prices and forecasts; Open-Meteo for weather; the `holidays` package for German public holidays |

The notebook rebuilds this file by itself when it is missing. Keeping it here lets you run the notebook without downloading anything.

## Columns

### Generation, in MW (`gen_*`)

`gen_lignite`, `gen_hard_coal`, `gen_gas`, `gen_other_conventional`, `gen_wind_onshore`, `gen_wind_offshore`, `gen_solar`, `gen_biomass`, `gen_hydro`, `gen_pumped_storage`, `gen_other_renewables`

### Consumption, in MW (`cons_*`)

| Column | Meaning |
|---|---|
| `cons_actual_load` | Total electricity consumption |
| `cons_residual_load` | Load minus wind and solar generation (can be negative) |
| `cons_pumped_storage` | Electricity used to fill pumped storage |

### Prices, in EUR/MWh (`price_*`)

| Column | Meaning |
|---|---|
| `price_DE_LU` | **Target**: Germany-Luxembourg day-ahead price |
| `price_neighbours_avg` | Average price of neighbouring zones |
| `price_AT`, `price_BE`, `price_CH`, `price_CZ`, `price_DK1`, `price_DK2`, `price_FR`, `price_NL`, `price_NO2` | Day-ahead price in each neighbouring zone |

The neighbouring prices are only used in the side analysis (Section 5.5). The main analysis leaves them out.

### Forecasts, in MW (`forecast_*`)

`forecast_wind_offshore`, `forecast_wind_onshore`, `forecast_solar`, `forecast_wind_solar`, `forecast_gen_total`

Note: `forecast_solar` is stored with a negative sign in this file (all its values are below zero). The notebook does not use the forecast columns as predictors.

### Weather (`weather_*`, Open-Meteo)

| Column | Unit |
|---|---|
| `weather_temperature` | degrees C |
| `weather_humidity` | % |
| `weather_precipitation` | mm |
| `weather_wind_speed` | km/h |
| `weather_cloud_cover` | % |
| `weather_solar_radiation` | W/m2 |

### Calendar

`hour`, `day`, `day_of_week` (0 = Monday), `month`, `year`, `day_of_year`, `is_weekend` (0/1), `is_holiday` (0/1, German public holidays)

## Missing values

Gaps of up to 3 hours in generation, consumption and weather were interpolated. Prices are never filled. What remains is small:

| Block | Missing hours per column |
|---|---|
| Generation and consumption | 33 to 34 |
| Forecasts | 24 |
| Weather | 95 |
| `price_DE_LU`, `price_NL`, `price_neighbours_avg` | 48 |
| Other neighbouring prices | 168 (`price_FR`: 192) |

The notebook drops every row that still has a gap in the columns it uses.

## Load it

    import pandas as pd
    df = pd.read_csv("data/smard_final.csv", index_col=0)
    df.index = pd.to_datetime(df.index, utc=True).tz_convert("Europe/Berlin")
