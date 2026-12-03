# Three Decades of Air Pollution and Temperature in Vienna (1992–2024)

**Long-term trends of NO₂ and ozone and their relationship to meteorological conditions**

Péter Sorosánszki, TU Wien · ORCID: 0009-0009-5046-347X
Course: 058.005 Introduction to Research Data Management, TU Wien, WS 2026

## Contents

1. [Overview](#overview)
2. [Research question](#research-question)
3. [Source data](#source-data)
4. [Repository structure](#repository-structure)
5. [How to reproduce](#how-to-reproduce)
6. [Processing rules](#processing-rules)
7. [Data dictionary](#data-dictionary)
8. [Results](#results)
9. [Known issues and limitations](#known-issues-and-limitations)
10. [Licences](#licences)
11. [How to cite](#how-to-cite)

## Overview

This project combines hourly air quality measurements of the European Environment Agency (EEA) with daily weather data of GeoSphere Austria for three paired stations in Vienna, 1992–2024. It provides two outputs:

1. **Processed dataset** (machine-actionable): cleaned and merged daily, monthly and annual time series of NO₂, O₃ and weather as CSV files (`data/processed/`).
2. **Analysis results**: long-term trends, a city centre vs. outer area comparison, seasonal cycles, correlations and a regression of summer ozone on the weather, as tables and figures (`results/`) and in the notebook `analyse.ipynb`.

## Research question

How have nitrogen dioxide (NO₂) and ozone (O₃) concentrations in Vienna changed between 1992 and 2024, and how are they related to air temperature and other meteorological conditions (wind speed, precipitation, relative humidity)?

## Source data

The raw input data were **downloaded manually** and are **not redistributed** here. Sources, download settings, dates and SHA-256 checksums are documented in [`data/raw_data/PROVENANCE.md`](data/raw_data/PROVENANCE.md).

| Source                            | Dataset                                                                                                                          | Identifier                                                                                                                                               | Licence                                                                          |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| European Environment Agency (EEA) | Air Quality Download Service: Historical (AirBase, up to 2012) and Verified (E1a, from 2013) data, Austria, NO₂ and O₃, hourly | No persistent identifier. Landing page: https://www.eea.europa.eu/en/datahub/datahubitem-view/778ef9f5-6293-4846-badd-56a29c70880d (accessed 2026-12-02) | EEA standard re-use policy: re-use permitted with acknowledgement of the source  |
| GeoSphere Austria                 | Station Data-v2 (1 d): quality-checked station data for Austria in daily resolution                                              | DOI: [10.60669/gs6w-jd70](https://doi.org/10.60669/gs6w-jd70) (accessed 2026-12-02)                                                                       | CC BY 4.0                                                                        |

Required attribution for the weather data: *Data source: GeoSphere Austria – https://data.hub.geosphere.at*

### Station pairs

| Air quality station | ID   | EEA code | Area type        | Weather station (GeoSphere ID) | Distance   |
| ------------------- | ---- | -------- | ---------------- | ------------------------------ | ---------- |
| Wien Stephansplatz  | STEF | AT9STEF  | city centre      | Wien Innere Stadt (5925)       | about 1 km |
| Wien Hohe Warte     | ZA   | AT900ZA  | urban background | Wien Hohe Warte (105)          | same site  |
| Wien Lobau          | LOB  | AT90LOB  | green outer area | Groß-Enzersdorf (31)          | a few km   |

`ZA` is the local station code of the Hohe Warte site in the Vienna air quality network, as used in the EEA file names.

## Repository structure

```
├── README.md                  this file
├── LICENSE                    MIT licence (code)
├── LICENSE-DATA               CC BY 4.0 (processed data and results)
├── requirements.txt           Python packages
├── preprocess.ipynb           step 1: cleaning, daily means, merging, aggregation
├── analyse.ipynb              step 2: trends, comparison, correlations, regression
├── data/
│   ├── raw_data/              raw input (not published, see PROVENANCE.md)
│   │   ├── PROVENANCE.md      sources, settings, dates, checksums
│   │   ├── eea/Airbase/       EEA Historical, Parquet
│   │   ├── eea/E1a/           EEA Verified, Parquet
│   │   └── geosphere/         GeoSphere daily data, CSV
│   └── processed/             output 1: processed dataset
│       ├── vienna_air_weather_daily_1992-2024.csv
│       ├── vienna_air_weather_monthly_1992-2024.csv
│       └── vienna_air_weather_annual_1992-2024.csv
└── results/                   output 2: analysis results
    ├── annual_trends.csv
    ├── city_vs_outer.csv
    ├── seasonal_cycle.csv
    ├── correlation_all_days.csv
    ├── correlation_summer.csv
    ├── regression_summer_o3.csv
    └── figures/               PNG figures
```

## How to reproduce

1. Download the raw data as described in `data/raw_data/PROVENANCE.md` and place them in the folders shown above. Check the SHA-256 checksums (Windows PowerShell: `Get-FileHash <file> -Algorithm SHA256`).
2. Install Python 3 and the packages: `pip install -r requirements.txt`
3. Run `preprocess.ipynb` from top to bottom (Restart & Run All). It writes the three CSV files to `data/processed/`.
4. Run `analyse.ipynb` from top to bottom. It writes the tables and figures to `results/`.

## Processing rules

| Step                    | Rule                                                                                                                       | Reason / source                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Station selection       | 6 sampling points (3 stations × NO₂, O₃) read from both EEA datasets and stacked                                        |                                                                                            |
| Value conversion        | EEA `Value` is stored as decimal/text and converted to a number                                                          |                                                                                            |
| Validity                | only hourly values with `Validity > 0` are kept                                                                          | EEA data flag; 87,595 hourly values removed                                                |
| Negative values         | negative concentrations are removed                                                                                        | physically impossible; 18 hourly values removed                                            |
| Units                   | all values in µg/m³; the Historical files carry no unit, but continue seamlessly into the Verified data (µg/m³)        |                                                                                            |
| Daily mean              | mean of the hourly values of a calendar day, **only if at least 18 of 24 hours (75 %) are valid**, otherwise missing | Directive 2008/50/EC, Annex XI, Section A                                                  |
| Time                    | EEA hours are grouped by the calendar day of the hour start; GeoSphere dates are in UTC (time zone removed)                | GeoSphere metadata                                                                         |
| Precipitation           | `rr = -1` means "no precipitation" and is set to 0 mm (20,248 days)                                                      | GeoSphere metadata                                                                         |
| Global radiation        | taken from Wien Hohe Warte (105) for all three pairs                                                                       | about 23 % missing at Wien Innere Stadt                                                    |
| Merge                   | each air quality station merged with its weather station by date (left join: all air quality days kept)                    |                                                                                            |
| Period                  | 1992-01-01 to 2024-12-30                                                                                                   | O₃ measurements start in April–June 1991                                                 |
| Monthly / annual values | means of the valid daily values; precipitation summed only if no day is missing                                            |                                                                                            |
| Valid year              | an annual value is flagged valid if at least 90 % of the days have a valid daily mean                                      | based on the 90 % criterion for annual values in Directive 2008/50/EC, Annex XI, Section A |

## Data dictionary

All files: CSV, UTF-8, comma-separated, decimal point `.`, missing values as empty fields, dates as `YYYY-MM-DD`.

### `vienna_air_weather_daily_1992-2024.csv`

One row per air quality station and day. 36,156 rows (3 stations × 12,052 days).

| Column                    | Description                                                                                                      | Unit / format        |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------- |
| `station_id`            | air quality station: `STEF`, `ZA` or `LOB` (see station pairs)                                             | text                 |
| `date`                  | calendar day                                                                                                     | YYYY-MM-DD           |
| `no2_mean_ugm3`         | daily mean NO₂ concentration; empty if fewer than 18 valid hours                                                | µg/m³              |
| `o3_mean_ugm3`          | daily mean O₃ concentration; empty if fewer than 18 valid hours                                                 | µg/m³              |
| `no2_n_hours`           | number of valid hourly NO₂ values used for the daily mean                                                       | hours (0–24)        |
| `o3_n_hours`            | number of valid hourly O₃ values used for the daily mean                                                        | hours (0–24)        |
| `weather_station_id`    | paired GeoSphere weather station: 5925, 105 or 31                                                                | GeoSphere station ID |
| `temp_mean_c`           | daily mean air temperature at 2 m, (max + min) / 2 (GeoSphere `tl_mittel`)                                     | °C                  |
| `temp_max_c`            | daily maximum air temperature at 2 m, 18:10 UTC previous day to 18:00 UTC (`tlmax`)                            | °C                  |
| `temp_min_c`            | daily minimum air temperature at 2 m, 18:10 UTC previous day to 18:00 UTC (`tlmin`)                            | °C                  |
| `precip_mm`             | precipitation sum, 06:01 UTC to 06:00 UTC next day; -1 in the source set to 0 (`rr`)                           | mm                   |
| `rel_humidity_pct`      | relative humidity, mean of 06, 13 and 18 UTC (`rf_mittel`)                                                     | %                    |
| `wind_speed_ms`         | wind speed, mean of 06, 13 and 18 UTC (`vv_mittel`)                                                            | m/s                  |
| `substation`            | GeoSphere measuring point of a combined station (105: 5901 until 1992, 5904 from 1993; 31: 5972); empty for 5925 | GeoSphere station ID |
| `global_radiation_jcm2` | daily sum of global radiation, from Wien Hohe Warte (105) for all rows (`cglo_j`)                              | J/cm²               |
| `year`                  | year of `date`                                                                                                 | integer              |
| `month`                 | month of `date`                                                                                                | integer (1–12)      |

### `vienna_air_weather_monthly_1992-2024.csv`

One row per station and month. 1,188 rows.

| Column                                          | Description                                    | Unit           |
| ----------------------------------------------- | ---------------------------------------------- | -------------- |
| `station_id`, `weather_station_id`          | as in the daily file                           |                |
| `year`, `month`                             | calendar year and month                        | integer        |
| `no2_mean_ugm3`, `o3_mean_ugm3`             | mean of the valid daily means                  | µg/m³        |
| `temp_mean_c`, `temp_max_c`, `temp_min_c` | mean of the daily values                       | °C            |
| `rel_humidity_pct`                            | mean of the daily values                       | %              |
| `wind_speed_ms`                               | mean of the daily values                       | m/s            |
| `global_radiation_jcm2`                       | mean of the daily sums                         | J/cm² per day |
| `n_days`                                      | number of days in the period with data         | days           |
| `no2_n_valid_days`, `o3_n_valid_days`       | number of days with a valid daily mean         | days           |
| `precip_sum_mm`                               | precipitation sum; empty if any day is missing | mm             |

### `vienna_air_weather_annual_1992-2024.csv`

One row per station and year. 99 rows. Same columns as the monthly file without `month`, plus:

| Column                                | Description                                                   | Unit    |
| ------------------------------------- | ------------------------------------------------------------- | ------- |
| `no2_valid_year`, `o3_valid_year` | `True` if at least 90 % of the days have a valid daily mean | boolean |

### Results (`results/`)

| File                                                     | Content                                                                                                                                                                                                          |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `annual_trends.csv`                                    | per station and pollutant: first and last annual mean, linear OLS trend in µg/m³ per decade, p-value, number of valid years                                                                                    |
| `city_vs_outer.csv`                                    | difference STEF − LOB: mean 1992–2001 and 2015–2024, trend per decade, p-value                                                                                                                                |
| `seasonal_cycle.csv`                                   | mean NO₂, O₃ and temperature per station and calendar month, 1992–2024                                                                                                                                        |
| `correlation_all_days.csv`, `correlation_summer.csv` | Spearman correlation matrices of the daily values, all days and June–August                                                                                                                                     |
| `regression_summer_o3.csv`                             | OLS regression of summer daily O₃ on max. temperature, wind speed, humidity, precipitation and global radiation, per station, with HAC (Newey–West) standard errors: coefficient, p-value, R², number of days |
| `figures/*.png`                                        | annual trends, city vs. outer area, seasonal cycle, correlation matrices, summer ozone vs. temperature                                                                                                           |

## Results

Main findings (details in `analyse.ipynb`, sections 7–8):

- NO₂ decreased at all three stations, fastest in the city centre (Stephansplatz: 33.6 µg/m³ in 1992, 14.6 µg/m³ in 2024, about −7 µg/m³ per decade).
- O₃ increased in the city (Stephansplatz about +5 µg/m³ per decade) but not significantly in the green outer area.
- On summer days, +1 °C daily maximum temperature goes with about +1.5 to +1.7 µg/m³ ozone; the weather explains about 43–49 % of the day-to-day variation.

## Known issues and limitations

- The EEA data have no persistent identifier; they are cited by URL and access date.
- The EEA Historical (AirBase) files carry no unit; µg/m³ is assumed because the values continue seamlessly into the Verified data.
- The downloaded Verified data end on 2024-12-30 23:00; 2024-12-31 is missing.
- Years with less than 90 % valid days (e.g. STEF NO₂ 1996, ZA O₃ 2017) are flagged and excluded from the trend analysis.
- Measuring-point changes: Hohe Warte (105) from 5901 to 5904 on 1993-01-01, Groß-Enzersdorf (31) from 5970 to 5972 on 1991-01-01.
- Only three stations; results describe these sites, not the whole city. The regression shows associations, not causes.

## Licences

- **Code** (`*.ipynb`): MIT licence, see [`LICENSE`](LICENSE).
- **Processed data and results** (`data/processed/`, `results/`): Creative Commons Attribution 4.0 International (CC BY 4.0), see [`LICENSE-DATA`](LICENSE-DATA).
- The **source data** keep their own licences (see [Source data](#source-data)). When reusing the processed data, please also cite the EEA and GeoSphere Austria.

## How to cite

Sorosánszki, P. (2026). *Three Decades of Air Pollution and Temperature in Vienna: Long-Term Trends of NO₂ and Ozone and Their Relationship to Meteorological Conditions (1992–2024)* [Data set and code]. TU Wien. https://doi.org/xxxxx
