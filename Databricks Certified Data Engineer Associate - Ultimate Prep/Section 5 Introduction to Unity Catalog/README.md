
Section 15: Lakeflow Spark Declarative Pipelines (SDP) — Project

This hands-on project guides you through building a complete Lakeflow Spark Declarative Pipeline (SDP)—formerly Delta Live Tables (DLT). Over 160 minutes, you will construct an end-to-end Medallion architecture from multi-source raw ingestion to Gold reporting tables while enforcing row-level data quality rules, Change Data Capture (CDC) syncing, and Unity Catalog governance.
Refer to image_08e047.png for the full execution sequence and lesson dependency map.

Section Overview

• Total Duration: 2 Hours 40 Minutes
• Total Modules: 14
• Core Focus: Building multi-language Medallion DAGs using declarative SQL and Python, applying data validation rules, automating Slowly Changing Dimensions (SCD Type 1 and Type 2) via APPLY CHANGES INTO, and publishing across multiple Unity Catalog schemas.

Project Implementation Breakdown


Module	Title	Duration	Language	Key Learning Scope
104	Project Overview	2 min	—	System architecture, schema contracts, and downstream latency SLAs.
105	Cluster Configuration & Azure VM Quota	12 min	—	Sizing dedicated pipeline compute, configuring worker cores, and managing Azure VM quotas.
106	Project Environment Set-up	14 min	—	Configuring cloud storage staging directories, seeding sample payloads, and setting checkpoint paths.
107	Intro to Streaming Tables	10 min	SQL	Creating incremental, append-only ingestion tables with CREATE OR REFRESH STREAMING TABLE.
108	Recent Changes to the UI	2 min	—	Navigating the pipeline DAG view, live compute telemetry, and event log monitoring.
109	Create CircuitBox Pipeline	25 min	—	Compiling pipelines, binding target schemas, and resolving table dependencies automatically.
110	Intro to SDP Expectations	19 min	SQL	Enforcing row-level data quality constraints in SQL (ALLOW, DROP, FAIL).
111	Intro to Apply Changes	17 min	SQL	Automating CDC ingestion and state updates for SCD Type 1 tables.
112	Creating SDP Datasets	12 min	Python	Extending pipeline DAGs in Python using @dlt.table and @dlt.view decorators.
113	Implementing SDP Expectations	11 min	Python	Adding programmatic data validation rules with @dlt.expect_* decorators.
114	Implementing Slowly Changing Dimensions	10 min	Python	Tracking full historical row versions with dlt.apply_changes() for SCD Type 2 tables.
115	Process Orders Data — Assignment	10 min	Polyglot	Hands-on exercise building Silver-tier order cleansing and normalization pipelines.
116	Intro to Materialized Views	16 min	Polyglot	Incrementally computing Gold-tier business aggregations using Materialized Views.
117	Publish to Multiple Catalogs/Schemas	1 min	—	Routing pipeline outputs across dev, staging, and production Unity Catalog namespaces.


Core Architectural Implementation Concepts


1. Declarative Data Quality Enforcement (Expectations)

Expectations embed row-level validation checks directly into your pipeline DAG without disrupting Spark Structured Streaming execution. Each rule applies one of three actions when invalid records appear:
• ON VIOLATION ALLOW (Audit & Retain): Logs invalid rows to the pipeline event log while still allowing them to pass downstream for inspection.sql
CONSTRAINT valid_timestamp EXPECT (event_timestamp <= current_timestamp()) ON VIOLATION ALLOW
Use code with caution.
• ON VIOLATION DROP (Filter & Discard): Silently filters out invalid rows before writing to the target Delta table, keeping downstream tables clean.sql
CONSTRAINT positive_price EXPECT (unit_price > 0) ON VIOLATION DROP
Use code with caution.
• ON VIOLATION FAIL (Abort Transaction): Halts the pipeline run immediately upon detecting an invalid row, throwing a runtime exception.sql
CONSTRAINT valid_id EXPECT (order_id IS NOT NULL) ON VIOLATION FAIL
Use code with caution.

2. Change Data Capture via APPLY CHANGES INTO

The declarative APPLY CHANGES INTO engine replaces complex manual MERGE INTO queries by automatically handling out-of-order records, late-arriving events, and schema updates:
• SCD Type 1 (Overwrite with Latest State): Retains only the newest version of each record by updating matching KEYS in chronological order using a sequence column.sql
APPLY CHANGES INTO live.dim_customers
FROM stream(live.stage_customers)
KEYS (customer_id)
APPLY AS DELETE WHEN operation = 'DELETE'
SEQUENCE BY event_timestamp
COLUMNS * EXCEPT (operation);
Use code with caution.
• SCD Type 2 (Full Historical Tracking): Preserves every historical version of a record over time. It automatically maintains validity windows with __START_AT and __END_AT columns, marking the current active row with __END_AT = NULL.python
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

• Streaming Tables (STREAMING TABLE): Powered by Spark Structured Streaming and state checkpoints. Built for high-volume, append-only ingestion to guarantee exactly-once processing across incoming micro-batches.
• Materialized Views (MATERIALIZED VIEW): Cache pre-computed query results over upstream tables. During refreshes, the incremental engine processes only net-new changes—lowering latency and compute costs for BI dashboards and analytics.

Key Exam Takeaways

• Single-Language Files Rule: Although an SDP pipeline can combine multiple SQL and Python notebooks into one unified DAG, each individual file must use only one language. Mixing Python cells inside a SQL notebook (or vice versa) triggers a compilation error.
• Multi-Catalog Unity Catalog Routing: Unity Catalog pipelines support explicit 3-tier target paths (catalog.schema.table), enabling you to publish Bronze, Silver, and Gold tables to separate catalogs, storage layers, and permission groups from one pipeline configuration.
• Queryable DLT Event Log: Pipeline metrics, DAG dependencies, cluster scaling events, and expectation pass/drop counts are written automatically to an internal DLT Event Log Delta table—which you can query directly with Spark SQL for auditing and troubleshooting.
← Back to Section 14: Lakeflow Declarative Pipelines Overview | Next Section: Section 16: Lakeflow Jobs & Workflow Orchestration →
Would you like to adjust the tone or format (such as an ultra-compact exam cheat sheet or bullet-only summary), or paste another section README to rephrase?
