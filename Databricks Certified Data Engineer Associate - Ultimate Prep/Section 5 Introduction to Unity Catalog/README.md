
Section 15: Lakeflow Spark Declarative Pipelines (SDP) — Project

This hands-on project module walks through building a complete Lakeflow Spark Declarative Pipeline (SDP)—formerly known as Delta Live Tables (DLT). Across 160 minutes, you will implement an end-to-end Medallion architecture, moving from raw multi-source ingestion to clean Gold reporting tables while enforcing row-level data quality rules, Change Data Capture (CDC) syncing, and Unity Catalog governance.
Check image_08e047.png for the full execution sequence and lesson dependency map.

Section Overview

• Total Duration: 2 Hours 40 Minutes
• Total Modules: 14
• Core Focus: Building multi-language Medallion pipelines (DAGs) with declarative SQL and Python, enforcing data quality rules, automating Slowly Changing Dimensions (SCD Type 1 and Type 2) via APPLY CHANGES INTO, and publishing across multiple Unity Catalog schemas.

Project Implementation Breakdown


Module	Title	Duration	Language	Key Learning Scope
104	Project Overview	2 min	—	System layout, schema contracts, and downstream latency goals.
105	Cluster Configuration & Azure VM Quota	12 min	—	Sizing dedicated pipeline compute, configuring worker cores, and managing Azure VM quotas.
106	Project Environment Set-up	14 min	—	Preparing cloud storage staging folders, seeding sample data, and configuring checkpoint paths.
107	Intro to Streaming Tables	10 min	SQL	Building incremental, append-only ingestion tables with CREATE OR REFRESH STREAMING TABLE.
108	Recent Changes to the UI	2 min	—	Exploring the pipeline DAG view, live compute metrics, and event log monitoring.
109	Create CircuitBox Pipeline	25 min	—	Compiling pipelines, linking target schemas, and resolving table dependencies automatically.
110	Intro to SDP Expectations	19 min	SQL	Enforcing data quality rules directly in SQL (ALLOW, DROP, FAIL).
111	Intro to Apply Changes	17 min	SQL	Automating CDC ingestion and state updates for SCD Type 1 tables.
112	Creating SDP Datasets	12 min	Python	Extending pipeline DAGs in Python using @dlt.table and @dlt.view decorators.
113	Implementing SDP Expectations	11 min	Python	Adding programmatic data validation rules with @dlt.expect_* decorators.
114	Implementing Slowly Changing Dimensions	10 min	Python	Tracking full historical row changes with dlt.apply_changes() for SCD Type 2 tables.
115	Process Orders Data — Assignment	10 min	Polyglot	Hands-on exercise building Silver-tier order cleaning and normalization pipelines.
116	Intro to Materialized Views	16 min	Polyglot	Incrementally computing Gold-tier business aggregations using Materialized Views.
117	Publish to Multiple Catalogs/Schemas	1 min	—	Routing outputs across dev, staging, and production Unity Catalog namespaces.


Core Architectural Implementation Concepts


1. Declarative Data Quality Enforcement (Expectations)

Expectations embed row-level data quality checks straight into your pipeline DAG without disrupting Spark Structured Streaming execution. Each rule applies one of three actions when invalid data appears:
• ON VIOLATION ALLOW (Audit & Retain): Logs invalid rows to the pipeline event telemetry table while still allowing them to pass downstream for inspection.sql
CONSTRAINT valid_timestamp EXPECT (event_timestamp <= current_timestamp()) ON VIOLATION ALLOW
Use code with caution.
• ON VIOLATION DROP (Filter & Discard): Silently removes invalid rows before they are written to the target Delta table, keeping downstream tables clean.sql
CONSTRAINT positive_price EXPECT (unit_price > 0) ON VIOLATION DROP
Use code with caution.
• ON VIOLATION FAIL (Abort Transaction): Immediately halts the entire pipeline run when an invalid row is detected, raising a runtime exception.sql
CONSTRAINT valid_id EXPECT (order_id IS NOT NULL) ON VIOLATION FAIL
Use code with caution.

2. Change Data Capture via APPLY CHANGES INTO

The declarative APPLY CHANGES INTO engine replaces complex manual MERGE INTO scripts by automatically resolving out-of-order records, late events, and schema updates:
• SCD Type 1 (Overwrite with Latest State): Keeps only the most recent version of each record by updating matching KEYS in chronological order based on a sequence column.sql
APPLY CHANGES INTO live.dim_customers
FROM stream(live.stage_customers)
KEYS (customer_id)
APPLY AS DELETE WHEN operation = 'DELETE'
SEQUENCE BY event_timestamp
COLUMNS * EXCEPT (operation);
Use code with caution.
• SCD Type 2 (Full Historical Tracking): Preserves every historical version of a record over time. It automatically manages validity windows with __START_AT and __END_AT columns, leaving the current active row marked with __END_AT = NULL.python
import dlt

dlt.apply_changes(
    target="dim_customers_scd2",
    source="stage_customers",
    keys=["customer_id"],
    sequence_by="event_timestamp",
    apply_as_deletes="operation = 'DELETE'",
    stored_as_scd_type="2",
)
Use code with caution.

3. Streaming Tables vs. Materialized Views

• Streaming Tables (STREAMING TABLE): Powered by Spark Structured Streaming and state checkpoints. Designed for high-volume, append-only ingestion to guarantee exactly-once processing across incoming micro-batches.
• Materialized Views (MATERIALIZED VIEW): Cache pre-computed query results over upstream tables. During refreshes, the incremental engine processes only net-new changes—lowering latency and compute costs for BI dashboards and analytics.

Key Exam Takeaways

• Single-Language Files Rule: While a single SDP pipeline can combine multiple SQL and Python notebooks into one unified DAG, each individual file must contain only one language. Mixing Python cells inside a SQL notebook (or vice versa) causes a compilation error.
• Multi-Catalog Unity Catalog Routing: Unity Catalog pipelines support explicit 3-tier target paths (catalog.schema.table), letting you route Bronze, Silver, and Gold tables to different catalogs, storage locations, and permission groups from a single pipeline configuration.
• Queryable DLT Event Log: Pipeline metrics, DAG dependencies, cluster scaling events, and expectation pass/drop counts are stored automatically in an internal DLT Event Log Delta table—which you can query directly with Spark SQL for auditing and troubleshooting.
← Back to Section 14: Lakeflow Declarative Pipelines Overview | Next Section: Section 16: Lakeflow Jobs & Workflow Orchestration →
Would you like to adjust the tone (e.g., even shorter or more technical), or paste another section README to rewrite?
