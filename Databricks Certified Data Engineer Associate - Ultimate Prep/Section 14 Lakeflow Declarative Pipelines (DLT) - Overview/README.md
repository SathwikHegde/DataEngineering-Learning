Section 14: Lakeflow Declarative Pipelines (DLT) — Overview
This guide introduces Delta Live Tables (DLT), the declarative pipeline engine within Databricks Lakeflow. It explains how teams move away from imperative, boilerplate-heavy scripts—where engineers manually configure streaming offsets, checkpoints, and retry loops—toward a declarative workflow. You simply define your destination tables and data quality expectations, while Databricks automatically manages compute scaling, builds the dependency graph (DAG), and tracks column-level lineage.
Refer to image_628c04.png for the dependency graph and lesson order.

Section Overview

• Total Duration: 20 minutes
• Total Modules: 3
• Core Topics: Declarative ETL design, automated DAG construction, stateful streaming, and writing DLT pipelines in SQL and Python.

Curriculum Breakdown


Module #	Title	Duration	Key Learning Goal
100	Introduction to Delta Live Tables	8 min	Evaluate the cost efficiency and operational advantages of declarative pipelines over manual Spark Structured Streaming jobs.
101	DLT Architecture	4 min	See how the Lakeflow compiler parses pipeline definitions to generate visual DAGs and auto-scale clusters.
102	Programming with DLT	9 min	Write foundational data pipelines using ANSI SQL statements and Python DLT decorators.


Core Architectural Concepts


1. Declarative vs. Imperative Execution

Imperative streaming pipelines force you to manually wire up readers, triggers, and checkpoint directories (e.g., .readStream, .writeStream, and .option("checkpointLocation", path)). Lakeflow Declarative Pipelines eliminate that boilerplate. The engine inspects your pipeline files, resolves table dependencies automatically, and compiles an optimized execution DAG.

2. Multi-Language Support (SQL & Python)

DLT supports both declarative SQL and Python. You can mix separate SQL and Python files inside a single pipeline, though each individual file must stick to one language.
• SQL Example:
sql
-- Create an incremental streaming table using Auto Loader directly in SQL
CREATE OR REFRESH STREAMING LIVE TABLE bronze_customers
AS SELECT * FROM cloud_files("abfss://raw-zone@storageaccount.dfs.core.windows.net/customers", "json");
Use code with caution.
• Python Example:
python
import dlt

# Register a managed pipeline table using the @dlt.table decorator
@dlt.table(name="bronze_customers")
def bronze_customers():
    return (spark.readStream
        .format("cloudFiles")
        .option("cloudFiles.format", "json")
        .load("abfss://raw-zone@storageaccount.dfs.core.windows.net/customers"))
Use code with caution.

3. Table Types & State Behavior

• Streaming Live Tables (STREAMING LIVE TABLE): Designed for incremental, append-only ingestion. DLT tracks offsets in the transaction log and processes only new records that arrived since the previous run.
• Materialized Views / Live Tables (LIVE TABLE): Batch-oriented tables that recompute full aggregations, joins, and business logic whenever the pipeline runs.

Key Exam Takeaways

• No Interactive Notebook Execution: Exam questions regularly test how DLT pipelines are executed. You cannot run DLT cells interactively one-by-one on an all-purpose cluster—doing so throws a runtime error. DLT code must be attached to and triggered via a Lakeflow Pipeline deployment.
• Data Quality Guardrails (Expectations): DLT validates records inline using three violation policies:
	• ON VIOLATION ALLOW: Logs invalid rows to the pipeline event log while still writing them to the target table.
	• ON VIOLATION DROP: Discards invalid rows silently before data is written to the target table.
	• ON VIOLATION FAIL: Halts the pipeline run immediately upon encountering invalid data so bad records never propagate downstream.
• Automated Column-Level Lineage: Referencing upstream datasets with LIVE.<table_name> lets the Lakeflow compiler capture and visualize end-to-end column-level lineage automatically without extra instrumentation.
← Back to Section 13: Delta Lake Architecture & Internal Mechanics | Next Section: Section 15: Lakeflow Spark Declarative Pipelines Project →
Would you like to adjust the format (such as an ultra-compact exam cheat sheet or bullet-only summary), or paste another section README to rephrase?
