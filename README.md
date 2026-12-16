# Discourse Developer & Community Forums AI Discussions Dataset

> Public Discourse community forum threads discussing AI tools, policies, and workflows — cleaned into ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-640,110-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`640,110` total rows, `145.9 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/discourse-ai-forums-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `discourse_ai_forums.parquet` | 640,110 | 145.94 MB | [Download Parquet](https://github.com/everyinfra/discourse-ai-forums-dataset/releases/down |

## Top 15 Breakdown by Disclosure

| Disclosure | Records |
| --- | --- |
| unknown | 640,110 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/discourse-ai-forums-dataset/releases/download/v2026.12/discourse_ai_forums.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("discourse_ai_forums.parquet")
```

## Schema Preview (`discourse_ai_forums.parquet`)

| Column | Parquet Type |
| --- | --- |
| `source` | `VARCHAR` |
| `id` | `VARCHAR` |
| `record_kind` | `VARCHAR` |
| `disclosure` | `VARCHAR` |
| `forum` | `VARCHAR` |
| `score` | `DOUBLE` |
| `reactions` | `VARCHAR[]` |
| `text` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Collect fresh developer forum and community threads across 121 platforms via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-disc-a&utm_source=github&utm_medium=dataset&utm_campaign=discourse-ai-forums-dataset
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/ai-content-reception (discourse subset) and public platform feeds) and enriched with reproducible refresh tooling._
