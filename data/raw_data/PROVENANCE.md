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

---

## 2. GeoSphere Austria: Station Data-v2 (1 d)

- **Provider:** GeoSphere Austria
- **Dataset:** Stationsdaten-v2 (1 d): Stationsdaten für Österreich in täglicher Auflösung mit Qualitätsinformationen
- **DOI:** https://doi.org/10.60669/gs6w-jd70
- **Licence:** CC BY 4.0. Required attribution: "Data source: GeoSphere Austria – https://data.hub.geosphere.at"
- **Access:** GeoSphere Data Hub web form, https://data.hub.geosphere.at [check]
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
| ------------- | -------- |
|               |          |
