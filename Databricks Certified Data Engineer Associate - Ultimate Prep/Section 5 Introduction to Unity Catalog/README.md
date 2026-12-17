Here is a clean, restructured rephrasing of the Section 15 README:

Section 15: Lakeflow Spark Declarative Pipelines (SDP) — Project

In this hands-on capstone project, you will build a production-grade Lakeflow Spark Declarative Pipeline (SDP)—formerly Delta Live Tables (DLT). Spanning 2 hours and 40 minutes, the lab walks you through constructing an end-to-end Medallion architecture from raw cloud ingestion to Gold-tier business reporting, complete with automated data quality rules, Change Data Capture (CDC), and Unity Catalog governance.
(See image_08e047.png for the full lesson dependency map and execution sequence.)

Quick Overview

• Duration: 2 Hours 40 Minutes (14 Modules)
• Core Objectives:
	• Build polyglot Medallion DAGs using declarative SQL and Python.
	• Enforce row-level data validation rules (Expectations).
	• Automate SCD Type 1 and Type 2 tracking with APPLY CHANGES INTO.
	• Route outputs across multiple Unity Catalog schemas.

Module Roadmap


Module	Topic	Time	Lang	Focus Area
104	Project Overview	2 min	—	Architecture blueprint, schema contracts, and latency SLAs.
105	Cluster Setup & Azure Quotas	12 min	—	Sizing dedicated compute, worker cores, and Azure VM limits.
106	Environment Setup	14 min	—	Configuring cloud staging paths, checkpoints, and sample data.
107	Intro to Streaming Tables	10 min	SQL	Building incremental ingestion tables via CREATE OR REFRESH STREAMING TABLE.
108	UI Walkthrough	2 min	—	Exploring the DAG graph, live telemetry, and event log monitoring.
109	Create CircuitBox Pipeline	25 min	—	Compiling pipelines, binding target schemas, and resolving DAG dependencies.
110	Intro to SDP Expectations	19 min	SQL	Enforcing row-level quality rules (ALLOW, DROP, FAIL).
111	Intro to Apply Changes	17 min	SQL	Automating CDC ingestion and state updates for SCD Type 1.
112	Creating SDP Datasets	12 min	Python	Extending DAGs in Python with @dlt.table and @dlt.view.
113	Implementing Expectations	11 min	Python	Adding validation rules using @dlt.expect_* decorators.
114	Implementing SCD Type 2	10 min	Python	Tracking full historical versions via dlt.apply_changes().
115	Process Orders Data (Lab)	10 min	Polyglot	Hands-on exercise building Silver-tier order cleansing pipelines.
116	Intro to Materialized Views	16 min	Polyglot	Computing incremental Gold-tier aggregations.
117	Multi-Catalog Publishing	1 min	—	Routing outputs across dev, staging, and prod Unity Catalog namespaces.


Key Technical Concepts


1. Data Quality Enforcement (Expectations)

Expectations validate rows inline without interrupting Structured Streaming jobs. You define how the pipeline responds to bad records using three violation modes:
• Allow (ON VIOLATION ALLOW): Logs rule violations to the event log while letting bad rows pass downstream for auditing.sql
CONSTRAINT valid_timestamp EXPECT (event_timestamp <= current_timestamp()) ON VIOLATION ALLOW
Use code with caution.
• Drop (ON VIOLATION DROP): Silently discards invalid rows before writing to the target table.sql
CONSTRAINT positive_price EXPECT (unit_price > 0) ON VIOLATION DROP
Use code with caution.
• Fail (ON VIOLATION FAIL): Immediately aborts the pipeline run with a runtime exception when a violation occurs.sql
CONSTRAINT valid_id EXPECT (order_id IS NOT NULL) ON VIOLATION FAIL
Use code with caution.

2. Automated CDC (APPLY CHANGES INTO)

Instead of writing complex MERGE INTO logic, APPLY CHANGES INTO automatically handles out-of-order events, late arrivals, and schema evolution:
• SCD Type 1 (Latest State Only): Overwrites existing records in place based on a chronological sequence column.sql
APPLY CHANGES INTO live.dim_customers
FROM stream(live.stage_customers)
KEYS (customer_id)
APPLY AS DELETE WHEN operation = 'DELETE'
SEQUENCE BY event_timestamp
COLUMNS * EXCEPT (operation);
Use code with caution.
• SCD Type 2 (Full History): Tracks every historical version by automatically maintaining __START_AT and __END_AT timestamp columns (where active records have __END_AT = NULL).python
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

• Streaming Tables (STREAMING TABLE): Built on Structured Streaming with state checkpoints. Best for high-throughput, append-only ingestion requiring exactly-once processing.
• Materialized Views (MATERIALIZED VIEW): Cache pre-computed query results and incrementally process only net-new upstream changes during refreshes—ideal for fast, cost-effective BI reporting.

Exam & Architecture Takeaways

• One Language Per File: While a single SDP pipeline can orchestrate both SQL and Python notebooks in the same DAG, individual files cannot mix languages. Putting Python code in a SQL notebook (or vice versa) causes a compilation failure.
• Three-Tier Namespace Routing: Unity Catalog pipelines support full catalog.schema.table paths, allowing one pipeline to publish Bronze, Silver, and Gold datasets into separate catalogs and permission boundaries.
• Queryable Event Logs: Operational metrics, lineage graphs, cluster scaling telemetry, and expectation drop counts are stored in an internal Delta table that you can query directly via Spark SQL.
← Back to Section 14: Lakeflow Declarative Pipelines Overview | Next Section: Section 16: Lakeflow Jobs & Workflow Orchestration →
Would you like me to adjust this version (for example, make it shorter and more concise or format it as an exam-focused study guide), or do you have another section README you want to rewrite?
