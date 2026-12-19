# Hi, I'm Varun Patel

Data Engineer building lakehouse pipelines with Databricks, PySpark, dbt and AWS, plus governed AI tooling with MCP.

## Current focus

- Production retail data pipelines on a Bronze/Silver/Gold (Medallion) lakehouse
- Config-driven API ingestion with idempotent loads, data-quality and parity checks
- Spark performance tuning and dimensional modeling (SCD Type 2, late-arriving facts)
- Governed data access for AI agents: MCP servers with grants, masking, row filters and audit

## Featured projects

- [warded](https://github.com/varunpatel11/warded): Governed semantic layer for AI agents. One MCP and REST gateway over SQLite, DuckDB and Postgres with role grants, column masking, row filters, a read-only SQL guard, sandboxed query workers and an audit log. 1,651 passing tests, 20/20 semantic evals, a 239-case security eval corpus (0 leaks, 0 over-blocks) and five iterative adversarial security review passes.
- [github-events-spark](https://github.com/varunpatel11/github-events-spark): PySpark batch pipeline over 16.2M GH Archive events (59 GB JSON) with reproducible CI benchmarks measuring broadcast joins, small-file compaction, partition pruning and AQE skew handling.
- [nyc-taxi-star-schema](https://github.com/varunpatel11/nyc-taxi-star-schema): dbt + DuckDB star schema over 9.4M NYC TLC taxi trips with SCD Type 2 zones (simulated change), an idempotent load-time incremental `MERGE` fact keeping late-arriving trips, 87 dbt reconciliation tests and an Airflow DAG.
- [api-ingestion-kit](https://github.com/varunpatel11/api-ingestion-kit): Python toolkit for config-driven REST API ingestion. YAML connectors, rate limits and quotas, conditional S3 landing (`IfNoneMatch`/`IfMatch` CAS), DuckDB data-quality checks and Temporal orchestration, all tested offline.
- [streaming-lakehouse-rag](https://github.com/varunpatel11/streaming-lakehouse-rag): Streaming lakehouse on Apache Iceberg with Kafka, PySpark and dbt on DuckDB, plus a LanceDB hybrid search index kept in sync from Iceberg snapshot diffs (synthetic benchmark).
- [lakehouse-ai-copilot](https://github.com/varunpatel11/lakehouse-ai-copilot): LangGraph workflow guarding, tracing and repairing SQL over DuckDB with SQLGlot read-only guardrails, column-level lineage and data-quality checks via FastAPI and MCP (deterministic rule-based SQL planner for offline CI).
- [spine](https://github.com/victorlou/spine): Internal YAML-driven ETL framework built at ZURU with 3 teammates and later open-sourced (public history includes the Snapchat Ads connector).

## Tech stack

- Data engineering: Python, SQL, PySpark, Databricks, Delta Lake, Apache Iceberg, dbt, DuckDB, Kafka, PostgreSQL, SQLite
- Cloud and infrastructure: AWS (S3, ECS, Secrets Manager, VPC), Terraform, Docker, Airflow, Temporal, GitHub Actions
- AI and backend: Model Context Protocol (MCP), LangGraph, SQLGlot, FastAPI

## Connect

- LinkedIn: [linkedin.com/in/varun-patel-481931212](https://www.linkedin.com/in/varun-patel-481931212)
