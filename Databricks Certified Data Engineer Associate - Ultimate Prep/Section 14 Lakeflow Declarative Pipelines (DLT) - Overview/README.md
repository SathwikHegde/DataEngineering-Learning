Section 14: Lakeflow Declarative Pipelines (DLT) — Overview

This module introduces Delta Live Tables (DLT), the declarative data engineering framework inside Databricks Lakeflow. Instead of writing complex, boilerplate-heavy scripts that manually track streaming offsets, checkpoints, and retry logic, DLT lets you define what your target tables and data quality rules should look like. Databricks automatically handles infrastructure scaling, dependency graph (DAG) generation, and end-to-end column lineage behind the scenes.
Refer to image_628c04.png for the visual dependency graph and lesson sequence.

Section Overview

• Total Duration: 20 minutes
• Module Count: 3
• Primary Focus: Declarative ETL design, automated DAG resolution, stateful streaming ingestion, and building DLT pipelines in SQL and Python.

Curriculum Breakdown


Module #	Title	Duration	Key Learning Objective
100
	Introduction to Delta Live Tables	8 min	Compare the operational simplicity and cost efficiency of declarative DLT pipelines against manual Spark Structured Streaming jobs.
101
	DLT Architecture	4 min	Understand how the Lakeflow compiler inspects pipeline code to construct visual execution DAGs and autoscale compute resources.
102
	Programming with DLT	9 min	Build foundational ingestion and transformation pipelines using declarative ANSI SQL and Python @dlt decorators.

Curriculum BreakdownExport to Sheets

Core Architectural Concepts


1. Declarative vs. Imperative Pipelines

Traditional imperative streaming workflows require you to manually configure stream readers, trigger intervals, and checkpoint paths (such as .readStream, .writeStream, and .option("checkpointLocation", path)). Lakeflow Declarative Pipelines abstract away this boilerplate. The DLT engine analyzes your pipeline definitions, automatically resolves table dependencies, and compiles an optimized execution DAG.

2. Multi-Language Support (SQL & Python)

DLT supports both declarative SQL and Python within the same pipeline. While you can combine separate SQL and Python notebooks or files inside a single DLT pipeline deployment, each individual file must use only one language.
• SQL Example:
sql
-- Ingest data incrementally using Auto Loader in declarative SQL
CREATE OR REFRESH STREAMING LIVE TABLE bronze_customers
AS SELECT * FROM cloud_files("abfss://raw-zone@storageaccount.dfs.core.windows.net/customers", "json");
Use code with caution.
• Python Example:
python
import dlt

# Define a managed streaming table using the @dlt.table decorator
@dlt.table(name="bronze_customers")
def bronze_customers():
    return (spark.readStream
        .format("cloudFiles")
        .option("cloudFiles.format", "json")
        .load("abfss://raw-zone@storageaccount.dfs.core.windows.net/customers"))
Use code with caution.

3. Table Types & State Management

• Streaming Live Tables (STREAMING LIVE TABLE): Built for incremental, append-only data ingestion. DLT tracks state via the transaction log so only newly arrived records since the last update are processed.
• Materialized Views / Live Tables (LIVE TABLE): Batch-style tables that recompute full aggregations, joins, and transformations whenever the pipeline executes.

Key Exam Takeaways

• No Interactive Notebook Execution: A common certification exam topic is how DLT code is run. You cannot execute DLT cells interactively one-by-one on an all-purpose cluster—doing so triggers a runtime error. All DLT code must be attached to and executed through a Lakeflow Pipeline job.
• Data Quality Guardrails (Expectations): DLT enforces inline data quality checks using three violation handling modes:
	• ON VIOLATION ALLOW: Records the invalid rows in the pipeline event log while still writing them to the target table.
	• ON VIOLATION DROP: Silently filters out invalid rows before writing data to the destination table.
	• ON VIOLATION FAIL: Immediately stops the pipeline run when invalid records are detected so corrupted data never reaches downstream tables.
• Automated Column-Level Lineage: Referencing upstream pipeline datasets with the LIVE.<table_name> syntax enables the Lakeflow compiler to automatically map and display column-level lineage without extra configuration.
← Back to Section 13: Delta Lake Architecture & Internal Mechanics | Next Section: Section 15: Lakeflow Spark Declarative Pipelines Project →
