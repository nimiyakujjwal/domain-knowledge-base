# Concept: System Design — Scalable Data Pipelines

> **Domain:** Technology  
> **Sub-topic:** Data Engineering & Platforms  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-06-19

---

## Summary

A data pipeline moves data from source systems to a destination (warehouse, lake, feature store, or downstream app), applying transformation and quality checks along the way. Designing pipelines that are scalable, reliable, and maintainable is a core competency tested in data engineering interviews.

---

## Key Principles / How It Works

**Batch vs. Streaming**

| Dimension | Batch (ETL/ELT) | Streaming |
|---|---|---|
| Latency | Minutes to hours | Sub-second to seconds |
| Tools | dbt, Spark, Airflow | Kafka, Flink, Spark Streaming |
| Use cases | Reporting, nightly loads | Fraud detection, real-time dashboards |
| Complexity | Lower | Higher |

**Core Pipeline Components**

1. **Ingestion** — CDC (Change Data Capture), API polling, file drops, Kafka topics
2. **Storage** — raw / bronze zone (source-faithful), cleaned / silver zone, aggregated / gold zone (medallion architecture)
3. **Transformation** — SQL via dbt, PySpark, or in-warehouse compute
4. **Orchestration** — Airflow DAGs, Prefect, Dagster — scheduling and dependency management
5. **Data Quality** — schema validation (Great Expectations, dbt tests), null/uniqueness/freshness checks
6. **Observability** — data lineage (OpenLineage), alerting on SLO breaches

**Design Patterns**

- **Medallion (Bronze/Silver/Gold):** progressive data refinement; Bronze = raw, Silver = cleaned, Gold = business-ready
- **Lambda Architecture:** separate batch and streaming paths, merged at serving layer (complex to maintain)
- **Kappa Architecture:** streaming only, simplifies Lambda by removing batch path
- **Data Mesh:** domain teams own their own data products with standardised contracts; shifts from centralised lake to decentralised ownership

**Scalability Considerations**

- Partition tables by date or key to enable pruning and parallelism.
- Use columnar formats (Parquet, Delta, Iceberg) for analytical query performance.
- Idempotent pipeline steps allow safe reruns without data duplication.
- Backfill strategy: trigger historical reprocessing without breaking incremental loads.

---

## Key Terminology

| Term | Definition |
|---|---|
| CDC | Change Data Capture — streams only changed rows from source DB (via Debezium, Fivetran) |
| SCD | Slowly Changing Dimension — approach to tracking historical changes in dimension tables |
| Idempotency | A pipeline step can run multiple times with the same result — critical for reliability |
| Exactly-once | Delivery/processing guarantee ensuring records are processed neither skipped nor duplicated |
| Watermark | Streaming concept: how far behind event time the system will wait before closing a window |
| Schema registry | Service storing and enforcing Avro/Protobuf schemas for Kafka topics |

---

## Common Interview Angles

- "How would you design a pipeline to load 1 billion rows from a source DB into a warehouse?"
- "How do you handle late-arriving data in a streaming pipeline?"
- "What is the difference between ETL and ELT, and when would you choose each?"
- "How do you ensure data quality in a production pipeline?"
- "Explain the medallion architecture."

---

## Gotchas & Misconceptions

- ELT is not universally better than ETL — it works well when the target warehouse has ample compute (Snowflake, BigQuery). For complex transformations requiring mid-stream logic, ETL may be preferable.
- "Real-time" is often unnecessary — most business problems need near-real-time (minutes), not sub-second streaming.
- Idempotency is not optional at scale — without it, reruns cause duplicates that corrupt downstream reports.

---

## References

- Fundamentals of Data Engineering — Joe Reis & Matt Housley (O'Reilly)
- dbt documentation: docs.getdbt.com
- Delta Lake / Apache Iceberg documentation
