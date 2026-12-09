## Design Decisions
- **uv** for reproducible environments locally and in CI.
- **DuckDB first, BigQuery later** to develop without cloud costs.
- **Olist dataset**: real marketplace data, suitable for RFM and forecasting.
- **Type casting in dbt staging**, not during ingestion, so all transformations are tested.