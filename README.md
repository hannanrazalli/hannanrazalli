## Featured projects

### Multi-Asset Correlation Pipeline

Three implementations of the same analytical project for equity indices, Bitcoin, a gold ETF and USD/MYR exchange rates, with models for daily returns and rolling correlations over 30 shared observations.

#### [PySpark & Redshift implementation →](https://github.com/hannanrazalli/assets-correlation-pipeline-pyspark-redshift)

- **Pipeline:** Python → S3 bronze → PySpark on AWS Glue → S3 silver Parquet → Redshift COPY → dbt marts, orchestrated with Airflow.
- **Processing:** Column standardization, type casting, required-field filtering, natural-key deduplication and MD5 key generation in PySpark, with separate daily and historical processing scripts.
- **Modeling:** Incremental Redshift fact table with MERGE, plus materialized returns, correlation and reporting tables.
- **Engineering:** 29 configured dbt tests; S3 file checks before COPY; GitHub Actions CI/CD workflow files; Astro and Docker runtime with EC2 as the deployment host.

#### [Athena implementation →](https://github.com/hannanrazalli/assets-correlation-pipeline)

- **Pipeline:** Python → S3 → Glue crawlers and Data Catalog → dbt on Athena, orchestrated with Airflow.
- **Modeling:** Incremental Apache Iceberg fact table with MERGE, plus returns and correlation views.
- **Engineering:** 36 configured dbt tests; GitHub Actions for linting, DAG import checks, dbt parsing and EC2 deployment. Airflow runs through Astro and Docker.

#### [Redshift implementation →](https://github.com/hannanrazalli/assets-correlation-pipeline-redshift)

- **Pipeline:** Python → S3 → Redshift COPY → dbt on Redshift, orchestrated with Airflow.
- **Modeling:** Incremental Redshift fact table with MERGE, plus materialized returns, correlation and reporting tables.
- **Engineering:** 36 configured dbt tests; S3 file checks before COPY; GitHub Actions CI/CD workflow files; Astro and Docker runtime with EC2 as the deployment host.

The three versions explore the same analytical question using different processing and query stacks. Test counts describe configured checks, rather than verified passing runs. See each repository for implementation details.

## Core stack

**Languages:** Python · SQL  
**Data processing:** PySpark · Apache Spark · dbt Core  
**Orchestration:** Apache Airflow  
**AWS:** S3 · Glue · Athena · Redshift · EC2  
**Infrastructure as code:** Terraform (foundational AWS configuration; [practice repository](https://github.com/hannanrazalli/terraform-tutorial))  
**Development & deployment:** Docker · Astro CLI · Git · GitHub Actions
