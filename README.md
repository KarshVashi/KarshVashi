I'm Karsh, a data engineer at Curve Analytics in London. In my own time I build data pipelines and the infrastructure that runs them, and write up how they work at [karshvashi.com](https://karshvashi.com).

**Personal projects**

- **[mind-the-data](https://github.com/KarshVashi/mind-the-data):** the data behind the [Tube League Table](https://karshvashi.com/tube/), a weekly ranking of London's rail lines, and the [interactive map](https://karshvashi.com/tube/map/) built on it. A Lambda polls TfL's API every minute, dbt on Athena builds Iceberg tables daily, and the results are published weekly.
- **sleeplab** (private for now, public soon): records each night on a Raspberry Pi, joins audio and video features with WHOOP data in an AWS data lake, and reports what is hurting sleep and whether each habit tried helps. Raw footage never leaves the Pi.
- **[wiki-stream-lake](https://github.com/KarshVashi/wiki-stream-lake):** a streaming and batch data lake on AWS, fed by the live stream of Wikipedia edits, with four experiments that measure the trade-offs.
- **[movie-ratings-analytics](https://github.com/KarshVashi/movie-ratings-analytics):** a layered dbt project on Snowflake over the MovieLens 20M dataset, with SCD Type 2 snapshots, incremental models and CI on pull requests. The [dbt docs](https://karshvashi.github.io/movie-ratings-analytics/) are published.

**Open source:** contributions to Apache Airflow's AWS provider, including fixes to the [Batch](https://github.com/apache/airflow/pull/67508) and [Redshift](https://github.com/apache/airflow/pull/67876) deferrable triggers.

**Elsewhere:** [karshvashi.com](https://karshvashi.com) · [LinkedIn](https://www.linkedin.com/in/karshvashi)
