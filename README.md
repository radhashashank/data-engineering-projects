# Data Engineering Projects 🚀

Production-grade data engineering pipelines using Databricks, dbt, SQL, and Apache Airflow.

## Tech Stack
- Databricks (PySpark + Delta Lake)
- dbt
- Apache Airflow
- SQL
- Docker

## Architecture
Raw → Bronze → Silver → Gold → dbt → Analytics

## Projects
1. Sales ETL Pipeline (Databricks)
2. Analytics Engineering (dbt)
3. Full Orchestrated Pipeline (Airflow)

## How to Run
1. Start Airflow:
   docker-compose up
2. Trigger DAG: `full_data_pipeline`
3. Run dbt models

Dependency management using pinned versions for Airflow, dbt, PySpark, and Databricks SDK to ensure production stability.
