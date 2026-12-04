# Three Decades of Air Pollution and Temperature in Vienna (1992–2024)

**Long-term trends of NO₂ and ozone and their relationship to meteorological conditions**

Péter Sorosánszki, TU Wien · ORCID: [0009-0009-5046-347X](https://orcid.org/0009-0009-5046-347X)
Course: 058.005 Introduction to Research Data Management, TU Wien, WS 2026
DOI: [10.70124/t7ht5-4ee73](https://doi.org/10.70124/t7ht5-4ee73) (TU Wien Research Data, test instance)

## Contents

1. [Overview](#overview)
2. [Research question](#research-question)
3. [Reused data (input)](#reused-data-input)
4. [Produced data and code (output)](#produced-data-and-code-output)
5. [Repository structure](#repository-structure)
6. [How to reproduce](#how-to-reproduce)
7. [Processing rules](#processing-rules)
8. [Data dictionary](#data-dictionary)
9. [Results](#results)
10. [Known issues and limitations](#known-issues-and-limitations)
11. [Licences](#licences)
12. [Contact and responsibilities](#contact-and-responsibilities)
13. [How to cite](#how-to-cite)

## Overview

This project combines hourly air quality measurements of the European Environment Agency (EEA) with daily weather data of GeoSphere Austria for three paired stations in Vienna, 1992–2024. It **reuses** two external datasets (section 3) and **produces** a processed dataset, analysis results and the code that creates them (section 4).

## Research question

How have nitrogen dioxide (NO₂) and ozone (O₃) concentrations in Vienna changed between 1992 and 2024, and how are they related to air temperature and other meteorological conditions (wind speed, precipitation, relative humidity)?

## Reused data (input)

Two external datasets from two independent providers are reused. They were **downloaded manually** via the providers' web interfaces on 2026-12-02 and are **not redistributed** in this repository, they can be downloaded again from the sources below. Download settings, file names, sizes and SHA-256 checksums are documented in [`data/raw_data/PROVENANCE.md`](data/raw_data/PROVENANCE.md), and `preprocess.ipynb` checks these checksums before it processes anything.

|                      | European Environment Agency (EEA)                                                                                                                       | GeoSphere Austria                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Dataset              | Air Quality Download Service: Historical (AirBase, up to 2012) and Verified (E1a, from 2013) data                                                       | Station Data-v2 (1 d): quality-checked station data for Austria in daily resolution                                          |
| Content used         | hourly NO₂ and O₃ concentrations of three Vienna stations                                                                                             | daily temperature (mean, max, min), precipitation, relative humidity, wind speed, global radiation of three weather stations |
| Selection            | Austria, Vienna, NO₂ and O₃, hourly                                                                                                                   | stations 31, 105, 5925, 1990-01-01 to 2024-12-31                                                                             |
| Format               | Apache Parquet, one file per sampling point                                                                                                             | CSV, timestamps in UTC                                                                                                       |
| Size used            | 12 files, about 28 MB                                                                                                                                   | 1 file, about 2.4 MB                                                                                                         |
| Identifier           | no persistent identifier, landing page https://www.eea.europa.eu/en/datahub/datahubitem-view/778ef9f5-6293-4846-badd-56a29c70880d (accessed 2026-12-02) | DOI [10.60669/gs6w-jd70](https://doi.org/10.60669/gs6w-jd70) (accessed 2026-12-02)                                            |
| Licence              | CC BY 4.0                                                                                                                                               | CC BY 4.0                                                                                                                    |
| Required attribution | European Environment Agency (EEA)                                                                                                                       | *Data source: GeoSphere Austria – https://data.hub.geosphere.at*                                                          |

### Station pairs

| Air quality station | ID   | EEA code | Area type        | Weather station (GeoSphere ID) | Distance   |
| ------------------- | ---- | -------- | ---------------- | ------------------------------ | ---------- |
| Wien Stephansplatz  | STEF | AT9STEF  | city centre      | Wien Innere Stadt (5925)       | about 1 km |
| Wien Hohe Warte     | ZA   | AT900ZA  | urban background | Wien Hohe Warte (105)          | same site  |
| Wien Lobau          | LOB  | AT90LOB  | green outer area | Groß-Enzersdorf (31)          | a few km   |

`ZA` is the local station code of the Hohe Warte site in the Vienna air quality network, as used in the EEA file names.

## Produced data and code (output)

| Output                                              | Files                                                                                  | Format                                                                                                                       | Licence   |
| --------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | --------- |
| **1. Processed dataset** (machine-actionable) | daily, monthly and annual tables in `data/processed/`                                | CSV (UTF-8), described by `datapackage.json` ([Frictionless Data](https://specs.frictionlessdata.io/) Tabular Data Package) | CC BY 4.0 |
| **2. Analysis results**                       | 6 tables and 5 figures in `results/`, and the notebook `analyse.ipynb`             | CSV, PNG, Jupyter notebook                                                                                                   | CC BY 4.0 |
| **Code**                                      | `preprocess.ipynb`, `analyse.ipynb`, `requirements.txt`                          | Jupyter notebooks (Python 3)                                                                                                 | MIT       |
| **Documentation and provenance**              | `README.md`, `data/raw_data/PROVENANCE.md`, `data/processed/processing_log.json` | Markdown, JSON                                                                                                               | CC BY 4.0 |

The processed dataset is open, non-proprietary and structured (three stars in the [5-star open data model](https://5stardata.info/en/)). `processing_log.json` is written by `preprocess.ipynb` on every run and records the number of values removed by each rule, the checksums of all input and output files, and the Python and package versions used.

## Repository structure

```
├── README.md                  this file
├── LICENSE                    MIT licence (code)
├── LICENSE-DATA               CC BY 4.0 (processed data, results, documentation)
├── requirements.txt           Python packages
├── preprocess.ipynb           step 1: checksum check, cleaning, daily means, merging, aggregation
├── analyse.ipynb              step 2: trends, comparison, correlations, regression
├── data/
│   ├── raw_data/              reused input data (not published, see PROVENANCE.md)
│   │   ├── PROVENANCE.md      sources, settings, dates, checksums
│   │   ├── eea/Airbase/       EEA Historical, Parquet
│   │   ├── eea/E1a/           EEA Verified, Parquet
│   │   └── geosphere/         GeoSphere daily data, CSV
│   └── processed/             output 1: processed dataset
│       ├── vienna_air_weather_daily_1992-2024.csv
│       ├── vienna_air_weather_monthly_1992-2024.csv
│       ├── vienna_air_weather_annual_1992-2024.csv
│       ├── datapackage.json   machine-readable description of the three tables
│       └── processing_log.json  record of the last processing run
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

1. Download the raw data as described in `data/raw_data/PROVENANCE.md`, extract the EEA archives and place the files in the folders shown above (rename the GeoSphere file as listed in PROVENANCE.md).
2. Install Python 3 and the packages: `pip install -r requirements.txt`
3. Run `preprocess.ipynb` from top to bottom (Restart & Run All). It first checks the SHA-256 checksums of the 13 input files, then writes the three CSV files and `processing_log.json` to `data/processed/`.
4. Run `analyse.ipynb` from top to bottom. It writes the tables and figures to `results/`.

The exact package versions of the published run are recorded in `data/processed/processing_log.json`.

## Processing rules

| Step                    | Rule                                                                                                                                                                                                                                                            | Reason / source                                                                            |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Input check             | SHA-256 checksums of all 13 input files compared with PROVENANCE.md, the notebook stops on a mismatch                                                                                                                                                           | provenance, data integrity                                                                 |
| Station selection       | 6 sampling points (3 stations × NO₂, O₃) read from both EEA datasets and stacked                                                                                                                                                                             |                                                                                            |
| Value conversion        | EEA `Value` is stored as decimal/text and converted to a number                                                                                                                                                                                               |                                                                                            |
| Validity                | only hourly values with `Validity > 0` are kept, 87,595 hourly values removed                                                                                                                                                                                 | EEA validity flag                                                                          |
| Negative values         | negative hourly concentrations are removed, 18 such values were found                                                                                                                                                                                           | physically impossible                                                                      |
| Units                   | all values in µg/m³, the Historical files carry no unit, but continue seamlessly into the Verified data (µg/m³)                                                                                                                                             |                                                                                            |
| Daily mean              | mean of the hourly values of a calendar day, only if at least 18 of 24 hourly values (75 %) are valid, otherwise the daily mean is set to missing (the row is kept, the number of hours is given in `no2_n_hours` / `o3_n_hours`), 445 daily means affected | Directive 2008/50/EC, Annex XI, Section A                                                  |
| Time                    | EEA hours are grouped by the calendar day of the hour start, GeoSphere dates are in UTC (time zone removed)                                                                                                                                                     | GeoSphere metadata                                                                         |
| Precipitation           | `rr = -1` means "no precipitation" and is set to 0 mm (20,248 station-days)                                                                                                                                                                                   | GeoSphere metadata                                                                         |
| Global radiation        | taken from Wien Hohe Warte (105) for all three pairs                                                                                                                                                                                                            | about 23 % missing at Wien Innere Stadt                                                    |
| Merge                   | each air quality station merged with its weather station by date (left join: all air quality days kept)                                                                                                                                                         |                                                                                            |
| Period                  | 1992-01-01 to 2024-12-30                                                                                                                                                                                                                                        | O₃ measurements start in April–June 1991                                                 |
| Monthly / annual values | means of the valid daily values, precipitation summed only if no day is missing                                                                                                                                                                                 |                                                                                            |
| Valid year              | an annual value is flagged valid if at least 90 % of the days have a valid daily mean                                                                                                                                                                           | based on the 90 % criterion for annual values in Directive 2008/50/EC, Annex XI, Section A |
| Output format           | CSV, UTF-8, comma-separated, Unix line endings, 2 decimal places                                                                                                                                                                                                | identical files and checksums on every operating system                                    |

## Data dictionary

All files: CSV, UTF-8, comma-separated, decimal point `.`, missing values as empty fields, dates as `YYYY-MM-DD`. The same information is available in machine-readable form in [`data/processed/datapackage.json`](data/processed/datapackage.json) (field names, types, units, descriptions, primary keys).

### `vienna_air_weather_daily_1992-2024.csv`

One row per air quality station and day. 36,156 rows (3 stations × 12,052 days). Primary key: `station_id`, `date`.

| Column                    | Description                                                                                                      | Unit / format                 |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| `station_id`            | air quality station: `STEF`, `ZA` or `LOB` (see station pairs)                                             | text                          |
| `date`                  | calendar day                                                                                                     | YYYY-MM-DD                    |
| `no2_mean_ugm3`         | daily mean NO₂ concentration, empty if fewer than 18 valid hours                                                | µg/m³                       |
| `o3_mean_ugm3`          | daily mean O₃ concentration, empty if fewer than 18 valid hours                                                 | µg/m³                       |
| `no2_n_hours`           | number of valid hourly NO₂ values used for the daily mean                                                       | hours (0–24), integer        |
| `o3_n_hours`            | number of valid hourly O₃ values used for the daily mean                                                        | hours (0–24), integer        |
| `weather_station_id`    | paired GeoSphere weather station: 5925, 105 or 31                                                                | GeoSphere station ID          |
| `temp_mean_c`           | daily mean air temperature at 2 m, (max + min) / 2 (GeoSphere `tl_mittel`)                                     | °C                           |
| `temp_max_c`            | daily maximum air temperature at 2 m, 18:10 UTC previous day to 18:00 UTC (`tlmax`)                            | °C                           |
| `temp_min_c`            | daily minimum air temperature at 2 m, 18:10 UTC previous day to 18:00 UTC (`tlmin`)                            | °C                           |
| `precip_mm`             | precipitation sum, 06:01 UTC to 06:00 UTC next day, -1 in the source set to 0 (`rr`)                           | mm                            |
| `rel_humidity_pct`      | relative humidity, mean of the 06, 13 and 18 UTC observations (`rf_mittel`)                                    | %                             |
| `wind_speed_ms`         | wind speed, mean of the 06, 13 and 18 UTC observations (`vv_mittel`)                                           | m/s                           |
| `substation`            | GeoSphere measuring point of a combined station (105: 5901 until 1992, 5904 from 1993, 31: 5972), empty for 5925 | GeoSphere station ID, integer |
| `global_radiation_jcm2` | daily sum of global radiation, from Wien Hohe Warte (105) for all rows (`cglo_j`)                              | J/cm²                        |
| `year`                  | year of `date`                                                                                                 | integer                       |
| `month`                 | month of `date`                                                                                                | integer (1–12)               |

### `vienna_air_weather_monthly_1992-2024.csv`

One row per station and month. 1,188 rows. Primary key: `station_id`, `year`, `month`.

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
| `precip_sum_mm`                               | precipitation sum, empty if any day is missing | mm             |

### `vienna_air_weather_annual_1992-2024.csv`

One row per station and year. 99 rows. Primary key: `station_id`, `year`. Same columns as the monthly file without `month`, plus:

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
- On summer days, +1 °C daily maximum temperature goes with about +1.5 to +1.7 µg/m³ ozone, the weather explains about 43–49 % of the day-to-day variation.

## Known issues and limitations

- The EEA data have no persistent identifier, they are cited by URL and access date.
- The EEA Historical (AirBase) files carry no unit, µg/m³ is assumed because the values continue seamlessly into the Verified data.
- The downloaded Verified data end on 2024-12-30 23:00, 2024-12-31 is missing.
- Years with less than 90 % valid days (e.g. STEF NO₂ 1996, ZA O₃ 2017) are flagged and excluded from the trend analysis.
- Measuring-point changes: Hohe Warte (105) from 5901 to 5904 on 1993-01-01, Groß-Enzersdorf (31) from 5970 to 5972 on 1991-01-01.
- The two sources define a "day" differently (EEA: calendar day, GeoSphere precipitation 06–06 UTC, temperature extremes 18–18 UTC, humidity and wind from the 06, 13 and 18 UTC observations), so day-to-day relations may be slightly blurred.
- Only three stations, results describe these sites, not the whole city. The regression shows associations, not causes.

## Licences

- **Code** (`*.ipynb`): MIT licence, see [`LICENSE`](LICENSE).
- **Processed data, results and documentation** (`data/processed/`, `results/`, `*.md`): Creative Commons Attribution 4.0 International (CC BY 4.0), see [`LICENSE-DATA`](LICENSE-DATA).
- The **reused source data** keep their own licences (see [Reused data](#reused-data-input)). When reusing the processed data, please also cite the EEA and GeoSphere Austria.

## Contact and responsibilities

Péter Sorosánszki (TU Wien, ORCID [0009-0009-5046-347X](https://orcid.org/0009-0009-5046-347X)) is responsible for data collection, processing, analysis, documentation and publication. Questions and error reports: please open an issue in the repository or contact the author via TU Wien.

## How to cite

Sorosánszki, P. (2026). *Three Decades of Air Pollution and Temperature in Vienna: Long-Term Trends of NO₂ and Ozone and Their Relationship to Meteorological Conditions (1992–2024)* [Data set and code]. TU Wien Research Data (test instance). https://doi.org/10.70124/t7ht5-4ee73
