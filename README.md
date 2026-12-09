# Shop Analytics

Analytics platform for an e-commerce marketplace: from raw data through
tested dbt models to customer segmentation and revenue forecasting.

## Goal and Business Questions
<!-- Define after first data exploration -->


## Architecture
<!-- Diagram to follow once the pipeline and dbt layers are in place -->
Olist CSV → dlt → DuckDB (local) / BigQuery (later) → dbt → Data Studio

## Tech Stack
| Area | Tool |
| --- | --- |
| Ingestion | dlt |
| Storage | DuckDB, later BigQuery |
| Transformation | dbt Core |
| Quality | dbt tests, Ruff, SQLFluff |
| CI | GitHub Actions |
| Visualization | Data Studio |
| Environment | uv, Python 3.12 |

## Quickstart
<!-- Complete at a later stage-->
git clone https://github.com/ptz-t/shop-analytics.git


## Project Structure
.github/workflows/  CI
data/               raw (not versioned), sample (CI sample)
docs/               decisions log
ingestion/          dlt pipeline
transform/          dbt project

## Status
- [ ] Project scaffold and lint CI
- [ ] Raw data ingestion with dlt
- [ ] dbt staging models with tests
- [ ] Marts, dashboard, segmentation, forecast

## Data Source and License
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce),
licensed under CC BY-NC-SA 4.0. The sample in data/sample/ is shared under the same license.

## Working with AI
Claude Code assists with scaffolding, tests, CI and debugging.
The data model, metric definitions and model choices are the author's own
and are documented in docs/decisions.md. Agent rules: CLAUDE.md.

## Documentation
- [Architecture decisions](docs/decisions.md)