# Provenance of the raw input data

All raw input files in this folder were downloaded **manually** via the providers' web interfaces by Péter Sorosánszki (TU Wien). They are kept unchanged. Times are local time (CET, UTC+1), taken from the file timestamps.

Checksums: SHA-256, computed on the files exactly as downloaded (Windows PowerShell: `Get-FileHash <file> -Algorithm SHA256`).

---

## 1. European Environment Agency (EEA): Air Quality Download Service

- **Provider:** European Environment Agency (EEA)
- **Service:** Air Quality Download Service
- **Landing page:** https://www.eea.europa.eu/en/datahub/datahubitem-view/778ef9f5-6293-4846-badd-56a29c70880d
- **Persistent identifier:** none (cited by URL and access date)
- **Licence:** CC BY 4.0
- **Selection:** country Austria, city Wien, pollutants NO₂ and O₃, hourly values
- **Format:** Parquet files in a ZIP archive, one file per sampling point (`SPO.09.<station>.<id>.<pollutant>.1.parquet`; pollutant code 8 = NO₂, 7 = O₃)

| File (as downloaded)     | Dataset                          | Downloaded       | Files                    | Size (bytes) | SHA-256                                                              |
| ------------------------ | -------------------------------- | ---------------- | ------------------------ | ------------ | -------------------------------------------------------------------- |
| `ParquetFiles.zip`     | Historical (AirBase), up to 2012 | 2026-12-02 19:33 | 23 (folder `Airbase/`) | 20,120,446   | `b490803ee0fb35c458bb2d046a4ed84aac984e020ba01b5b78e1faf008643bce` |
| `ParquetFiles (1).zip` | Verified (E1a), 2013 onwards     | 2026-12-02 19:34 | 21 (folder `E1a/`)     | 19,102,358   | `91f4edd8565f0f88b5025e93ce5030f6db48f57235101c7f6cb0367ccdbda641` |

Sampling points used in the project (present in both archives):

| Station            | EEA code | NO₂                    | O₃                     |
| ------------------ | -------- | ----------------------- | ----------------------- |
| Wien Stephansplatz | AT9STEF  | `SPO.09.STEF.815.8.1` | `SPO.09.STEF.816.7.1` |
| Wien Hohe Warte    | AT900ZA  | `SPO.09.ZA.1552.8.1`  | `SPO.09.ZA.811.7.1`   |
| Wien Lobau         | AT90LOB  | `SPO.09.LOB.826.8.1`  | `SPO.09.LOB.823.7.1`  |

Known issues: historical files carry no unit (values match µg/m³ of the verified data); `Value` is stored as text; only `Validity > 0` is valid.

### Extracted files used in the processing

After download, both ZIP archives were extracted to `eea/Airbase/` and `eea/E1a/`; the ZIP files themselves were not kept (their checksums above document the download). The 12 files below are the ones read by `preprocess.ipynb`. Their checksums are checked automatically at the start of the notebook (section 1b), which stops if a file differs.

| File | Size (bytes) | SHA-256 |
| --- | --- | --- |
| `eea/Airbase/SPO.09.STEF.815.8.1.parquet` | 2,790,756 | `1c19b5f28889e27387ebb48fc5bbf32db2ef8994ac1efc26a6a0e6f4a01ad4fc` |
| `eea/Airbase/SPO.09.STEF.816.7.1.parquet` | 2,700,225 | `0017ca45650a85424e306d554474a77c843e6ce2f41b148d9e624d60dc76e35c` |
| `eea/Airbase/SPO.09.ZA.1552.8.1.parquet` | 2,803,947 | `ce13c11815a7c910d34c36d6a2f8d57455df66c75bb4bee6f51c42a1eeb97d8f` |
| `eea/Airbase/SPO.09.ZA.811.7.1.parquet` | 2,733,404 | `ab85d3f85ea0393ae52339ea46578a5412c8d140380795a98441d0be62a6a629` |
| `eea/Airbase/SPO.09.LOB.826.8.1.parquet` | 2,786,146 | `4c7119b4a9fba886e7e34abce60998a6d338502a0b57958fef47677d373a09c7` |
| `eea/Airbase/SPO.09.LOB.823.7.1.parquet` | 2,814,934 | `40a373b0704d5de2aeaa8e96bc7db0b2f79e9837dfbcad71beaa84fc12eb2eba` |
| `eea/E1a/SPO.09.STEF.815.8.1.parquet` | 1,994,209 | `81415987c4b1883656a0ae89e3846535cdd5c987ade22faa562f50de53d87922` |
| `eea/E1a/SPO.09.STEF.816.7.1.parquet` | 1,991,740 | `344a7be29f4c6984782249234094866f0abdd7aa109bf70708e48b65b161f980` |
| `eea/E1a/SPO.09.ZA.1552.8.1.parquet` | 1,999,695 | `47dd19d2a30ad5a14d4571d39012bcdbda01bf03247f369f2d8153cb10042523` |
| `eea/E1a/SPO.09.ZA.811.7.1.parquet` | 1,871,165 | `73c84f00c86ead594f48a05b9fe1156432ef9e27b028ff5f65e285d755713c10` |
| `eea/E1a/SPO.09.LOB.826.8.1.parquet` | 1,984,034 | `c165c489b1d4d3c75dedb3683115ef2b62be01d9517925eb3f3392bd174e56df` |
| `eea/E1a/SPO.09.LOB.823.7.1.parquet` | 2,007,192 | `e3064d7fbbf480a38478dbeb086603fd08c3208feaa396c287225b3de8898089` |

---

## 2. GeoSphere Austria: Station Data-v2 (1 d)

- **Provider:** GeoSphere Austria
- **Dataset:** Stationsdaten-v2 (1 d): Stationsdaten für Österreich in täglicher Auflösung mit Qualitätsinformationen
- **DOI:** https://doi.org/10.60669/gs6w-jd70
- **Licence:** CC BY 4.0. Required attribution: "Data source: GeoSphere Austria – https://data.hub.geosphere.at"
- **Access:** GeoSphere Data Hub web form, https://data.hub.geosphere.at
- **Selection:**
  - Stations: 31 (Groß-Enzersdorf), 105 (Wien Hohe Warte), 5925 (Wien Innere Stadt); 31 and 105 are combined stations (see `substation` column)
  - Parameters: `tl_mittel`, `tlmax`, `tlmin`, `rr`, `rf_mittel`, `vv_mittel`, `cglo_j`
  - Period: 1990-01-01 to 2024-12-31
  - Format: CSV, timestamps in UTC

| File (as downloaded)                | Downloaded       | Rows                               | Size (bytes) | SHA-256                                                              |
| ----------------------------------- | ---------------- | ---------------------------------- | ------------ | -------------------------------------------------------------------- |
| geosphere_klima-v2-1d_1990-2024.csv | 2026-12-02 18:36 | 38,352 (3 stations × 12,784 days) | 2,429,163    | `a01f3307e699aa153929beac4adae84db43fa772a275ed9cefec87944af370f8` |

Known issues: `rr = -1` means no precipitation (to be set to 0); station 105 changed measuring point on 1993-01-01 (5901 → 5904), station 31 on 1991-01-01 (5970 → 5972).

---

## Renaming

If files are renamed for processing, record it here (the checksum stays the same):

| Original name | New name |
| --- | --- |
| `Stationsdaten-v2 (1 d)_ Stationsdaten für Österreich in täglicher Auflösung mit Qualitätsinformationen dataset_19900101_20241231 (1).csv` | `geosphere/geosphere_klima-v2-1d_1990-2024.csv` |
| `ParquetFiles.zip` (extracted) | `eea/Airbase/` |
| `ParquetFiles (1).zip` (extracted) | `eea/E1a/` |
