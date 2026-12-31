Section 6: Distributed Spark Architecture & Lakehouse Design

This module breaks down how production Lakehouse pipelines scale and stay secure. It covers how Apache Spark processes data across clusters, connects to cloud storage, and enforces centralized governance through Unity Catalog.
Refer to your course portal for video lectures and lab schedules.

Module Overview

• Duration: 36 minutes (4 lessons)
• Key Topics: Spark execution internals, Medallion data modeling, decoupled cloud storage, and Unity Catalog security.

Lesson Breakdown


31. Distributed ETL & Query Optimization (3 min)

• Cluster Topology: A central Driver node coordinates execution by assigning parallel tasks across Executor (worker) nodes, pooling cluster CPU and memory.
• ETL Pipeline Flow:
	• Extract: Reads batch files (JSON, Parquet, CSV, ORC), queries external databases via JDBC, and ingests live streams using Structured Streaming.
	• Transform: Builds lazy-evaluated Directed Acyclic Graphs (DAGs) via the DataFrame API. The Catalyst Optimizer selects the best physical execution plan, while Project Tungsten compiles code into whole-stage Java bytecode to reduce JVM garbage collection overhead.
	• Load: Persists data as ACID-compliant, columnar Delta Lake tables in cloud storage.

32. Medallion Architecture Patterns (5 min)

• Layered Data Quality: Pipelines refine data across three progressive stages:
	1. Bronze (Raw): Ingests unmodified, append-only source data for complete auditability without strict schema checks.
	2. Silver (Validated): Enforces schemas, casts data types, deduplicates records, handles nulls, and flattens nested fields into clean tables.
	3. Gold (Business-Ready): Aggregates metrics into star schemas and dimensional models built for BI dashboards and ML workloads.

33. Cloud Storage Decoupling & Authentication (11 min)

• Compute-Storage Separation: Data lives permanently in cloud object storage (ADLS Gen2, AWS S3, or GCS), letting compute clusters resize or shut down independently without losing data.
• Credential-Free Access: Replaces hardcoded keys in notebooks with OAuth 2.0 apps, Microsoft Entra ID Service Principals, or cloud IAM roles.
• Spark Storage Properties: Injects filesystem drivers and authentication settings directly into cluster configurations (e.g., setting spark.hadoop.fs.azure.account.auth.type alongside OAuth endpoints).

34. Unity Catalog Governance & Access Modes (17 min)

• Centralized Metastore: Links workspaces to a single Unity Catalog metastore to unify permissions, capture automated lineage, and manage external locations.
• Three-Level Namespace: Organizes all governed objects under catalog.schema.table (including views and non-tabular volumes).
• Cluster Access Modes: mode to access Unity Catalog assets and apply row/column security (legacy No Isolation Shared clusters are blocked).
					Lakehouse Architecture Stack
← Previous: Section 5: Introduction to Unity Catalog | Next: Section 7:
