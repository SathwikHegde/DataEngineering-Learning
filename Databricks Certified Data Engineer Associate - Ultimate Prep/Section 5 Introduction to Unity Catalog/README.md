Section 15: Lakeflow Spark Declarative Pipelines (SDP) — Capstone Project

Build a production-grade Lakeflow Spark Declarative Pipeline (SDP) (formerly Delta Live Tables) from scratch. Across 14 modules, you will implement an end-to-end Medallion architecture—from raw cloud ingestion to Gold-tier reporting—enforced by automated data quality rules, Change Data Capture (CDC), and Unity Catalog governance.
(Refer to image_08e047.png for the full lesson dependency map and execution sequence.)

At a Glance

• Total Duration: 2 Hours 40 Minutes (14 Modules)
• Key Outcomes:
	• Orchestrate polyglot Medallion DAGs using declarative SQL and Python.
	• Enforce row-level data quality gates with Expectations.
	• Automate SCD Type 1 and Type 2 history tracking via APPLY CHANGES INTO.
	• Publish datasets across isolated Unity Catalog namespaces.

Curriculum & Module Breakdown


Module	Topic	Duration	Language	Core Focus
104
	Project Overview	2 min	—	Architecture blueprint, schema contracts, and latency SLAs
105
	Cluster Setup & Azure Quotas	12 min	—	Sizing dedicated compute, worker cores, and Azure VM quotas
106
	Environment Setup	14 min	—	Configuring cloud staging paths, checkpoints, and sample data
107
	Intro to Streaming Tables	10 min	SQL	Incremental ingestion using CREATE OR REFRESH STREAMING TABLE
108
	UI Walkthrough	2 min	—	Navigating the DAG graph, live telemetry, and event logs
109
	Create CircuitBox Pipeline	25 min	—	Compiling pipelines, binding schemas, and resolving DAG dependencies
110
	Intro to SDP Expectations	19 min	SQL	Enforcing row-level validation (ALLOW, DROP, FAIL)
111
	Intro to Apply Changes	17 min	SQL	Automating CDC ingestion and state updates for SCD Type 1
112
	Creating SDP Datasets	12 min	Python	Defining DAG assets in Python with @dlt.table and @dlt.view
113
	Implementing Expectations	11 min	Python	Adding validation rules via @dlt.expect_* decorators
114
	Implementing SCD Type 2	10 min	Python	Tracking full historical versions using dlt.apply_changes()
115
	Process Orders Data (Lab)	10 min	Polyglot	Hands-on lab building Silver-tier order cleansing pipelines
116
	Intro to Materialized Views	16 min	Polyglot	Computing incremental Gold-tier aggregations
117
	Multi-Catalog Publishing	1 min	—	Routing outputs across dev, staging, and prod Unity Catalogs

Export to Sheets

Core Architecture & Patterns


Certification & Architecture Takeaways

• Strict Single-Language Files: While an SDP pipeline can combine SQL and Python notebooks in one DAG, individual source files cannot mix languages. Mixing Python and SQL in
