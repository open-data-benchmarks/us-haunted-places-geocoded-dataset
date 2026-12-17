# US Geocoded Folklore & Haunted Places Historical Index

> 10,900+ geocoded US local history and folklore locations with city, state, coordinates, and narrative descriptions — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-10,992-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`10,992` total rows, `1.7 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/us-haunted-places-geocoded-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `haunted_places.parquet` | 10,992 | 1.71 MB | [Download Parquet](https://github.com/open-data-benchmarks/us-haunted-places-geocoded-data |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `haunted_places.parquet` | 10,992 | 1.71 MB | city, country, description, location, state |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/us-haunted-places-geocoded-dataset/releases/download/v2026.12/haunted_places.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("haunted_places.parquet")
```

## Schema Preview (`haunted_places.parquet`)

| Column | Parquet Type |
| --- | --- |
| `city` | `VARCHAR` |
| `country` | `VARCHAR` |
| `description` | `VARCHAR` |
| `location` | `VARCHAR` |
| `state` | `VARCHAR` |
| `state_abbrev` | `VARCHAR` |
| `longitude` | `VARCHAR` |
| `latitude` | `VARCHAR` |
| `city_longitude` | `VARCHAR` |
| `city_latitude` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-haunted-d&utm_source=github&utm_medium=dataset&utm_campaign=us-haunted-places-geocoded-dataset) for structured `google_maps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset sujaykapadnis/haunted-places and original public platform records) and enriched with reproducible refresh tooling._
