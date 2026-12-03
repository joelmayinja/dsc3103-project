# Agricultural Price and Rainfall Data Pipeline

Coursework for DSC3103 — Data Science (Systems and Technologies), Uganda Christian University.

This project explores how agricultural commodity prices and rainfall observations can be combined into an analytical dataset.

## Pipeline

The Python pipeline ingests the two sources, cleans price records, merges prices with rainfall observations and writes the resulting dataset to Parquet. Additional modules explore DuckDB analytics and distributed processing with PySpark.

| Directory | Purpose |
| --- | --- |
| `src/ingest/` | Source ingestion |
| `src/validate/` | Validation rules and profiling |
| `src/transform/` | Cleaning and merging |
| `src/analytics/` | DuckDB analytics |
| `src/spark_jobs/` | Spark processing exercises |
| `tests/` | Validation and merge tests |
| `docs/` | Lab notes and validation report |

## Running locally

From the repository root, create a virtual environment and install the packages used by the core pipeline and tests:

```bash
python -m venv .venv
# Activate the environment for your operating system.
python -m pip install -r requirements.txt
python -m pytest
```

The Spark exercises additionally require PySpark and a compatible Java installation.

The pipeline expects `data/raw/prices.csv` and rainfall data. See `src/common/config.py` for input paths and rainfall-source configuration. Raw input availability and dependency compatibility must be checked before running:

```bash
python -m src.run_pipeline
```

The runner writes `data/processed/merged_prices_with_rain.parquet`.

## Validation

The [recorded validation report](docs/validation_report.md) documents non-positive prices, duplicate IDs, invalid dates and missing market values, alongside cleaning decisions. Tests cover positive-price validation, missing and non-numeric prices, negative rainfall and preservation of price rows during merging.

## Status

Academic practical project. The repository includes outputs from earlier runs; the installation procedure and tests still need to be verified in a clean environment.
