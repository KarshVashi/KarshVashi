# Karsh Vashi

**Data Engineer, London.** I build cloud-native data platforms and production pipelines at Curve Analytics, a consumer-insights consultancy working with global brands. I own systems end to end — proof of concept and solution design through implementation, orchestration, deployment and observability.

Mostly Python and PySpark on AWS and Azure Databricks, with infrastructure as code in Terraform. I have a bias toward building things extensible enough that the next use case doesn't mean rewriting the last one.

### Selected work

**[movie-ratings-analytics](https://github.com/KarshVashi/movie-ratings-analytics)** — Layered dbt project on Snowflake over the 20M-row MovieLens dataset. Staging → dimensions/facts → marts, with materialisations chosen per model, SCD Type 2 snapshots with hard-delete invalidation, source freshness monitoring, and 106 tests including a custom generic test asserting snapshot validity-window integrity. CI runs `dbt build` on every PR against an isolated per-PR schema; Airflow orchestrates production at per-model task granularity. → [Browse the dbt docs](https://karshvashi.github.io/movie-ratings-analytics/)

**[Spark-Ethereum-Analysis](https://github.com/KarshVashi/Spark-Ethereum-Analysis)** — PySpark jobs over multi-file Ethereum datasets in S3: transaction trends, top contracts and miners, and wash-trading detection. Distributed cleaning, joins and aggregation at scale.

**[twitter-airflow-data-engineering-project](https://github.com/KarshVashi/twitter-airflow-data-engineering-project)** — Scheduled ETL with Airflow DAGs on EC2, extracting via the Twitter API, transforming in Python, landing to S3.

### Stack

`Python` `SQL` `PySpark` `Pandas` · `AWS` `Azure Databricks` `Snowflake` · `dbt` `Airflow` `Step Functions` · `Terraform` `GitHub Actions` `CI/CD`

### Background

MSc Big Data Science, Queen Mary University of London — Distinction

---

📍 London, UK · [LinkedIn](https://linkedin.com/in/karshvashi)
