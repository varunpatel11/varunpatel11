# Hi, I'm Varun Patel

Data Engineer building lakehouse pipelines with Databricks, PySpark, dbt and AWS, plus governed AI tooling with MCP.

## Current focus

- Production retail data pipelines on a Bronze/Silver/Gold (Medallion) lakehouse
- Config-driven API ingestion with idempotent loads, data-quality and parity checks
- Spark performance tuning and dimensional modeling (SCD Type 2, late-arriving facts)
- Governed data access for AI agents: MCP servers with grants, masking, row filters and audit

## Featured projects

- [github-events-spark](https://github.com/varunpatel11/github-events-spark): PySpark batch pipeline over 16.2M GH Archive events (59 GB uncompressed JSON / 547 MB Parquet, `local[*]` mode on 4 cores) with reproducible CI benchmarks measuring broadcast joins, small-file compaction, partition pruning and AQE skew handling.
- [nyc-taxi-star-schema](https://github.com/varunpatel11/nyc-taxi-star-schema): dbt + DuckDB star schema over 9.4M NYC TLC taxi trips with SCD Type 2 zones (simulated change), an idempotent load-time incremental `MERGE` fact keeping late-arriving trips, 87 dbt reconciliation tests and CI parity checks (on a 4.9K-row edge-case sample).
- [api-ingestion-kit](https://github.com/varunpatel11/api-ingestion-kit): Python toolkit for config-driven REST API ingestion. YAML connectors, rate limits and quotas, conditional S3 landing (`IfNoneMatch`/`IfMatch` CAS), DuckDB data-quality checks and Temporal orchestration, all tested offline.
- [warded](https://github.com/varunpatel11/warded): Governed semantic layer for AI agents (designed and directed; AI-assisted implementation). One MCP and REST gateway over SQLite, DuckDB and Postgres with role grants, column masking, row filters, a read-only SQL guard, sandboxed query workers and an audit log. 20/20 semantic evals, 239-case security eval corpus (0 leaks, 0 over-blocks) and five security review passes.
- [spine](https://github.com/victorlou/spine): Internal YAML-driven ETL framework co-built at ZURU with 3 teammates (later open-sourced via single-commit import; public PRs include REST parser/auth fixes).

## Tech stack

- Data engineering: Python, SQL, PySpark, Databricks, Delta Lake, dbt, DuckDB, PostgreSQL, SQLite
- Cloud and infrastructure: AWS (S3, ECS, Secrets Manager, VPC), Terraform, Docker, Airflow, Temporal, GitHub Actions
- AI and backend: Model Context Protocol (MCP), SQLGlot, FastAPI

## Connect

- LinkedIn: [linkedin.com/in/varun-patel-481931212](https://www.linkedin.com/in/varun-patel-481931212)

*Portfolio repos are designed and directed by me; AI tools (Claude) assisted with drafting code, tests and docs under review.*
