Section 7: Apache Spark — Querying Data (SQL)
This module covers the Extract and Transform stages of the data engineering lifecycle using Spark SQL, showing how to query common file formats (JSON, TSV, CSV, Binary) and structure storage using Views, Managed Tables, and External Tables under modern Unity Catalog governance.
Refer to image_b9238b.png (or your course dashboard) for the complete lesson sequence.

Section Overview

• Total Duration: 1 hour 25 minutes
• Total Lessons: 11
• Core Topics: Direct cloud file querying, schema definitions, file metadata tracking via read_files(), and Unity Catalog governance rules.

Curriculum Breakdown


Lesson #	Title	Duration	Key Learning Goal
35	Simple JSON Extraction	13 min	Query flat JSON files directly from object storage using file paths.
36/37	Views & Temporary Views	13 min	Build reusable virtual tables across session-level and shared global scopes.
38	Complex JSON as Text	8 min	Traverse nested JSON structures and extract semi-structured fields.
39/40	Binary File Extraction	5 min	Ingest raw binary files and configure the required cluster parameters.
41	read_files Function (TSV)	9 min	Use the built-in table-valued function to query tab-separated files.
42	CSV via External Table	15 min	Define explicit schemas and external storage paths for CSV datasets.
43	Mandatory Security Update	1 min	Review required Unity Catalog security defaults in modern workspaces.
44	SQL Table via External Table	14 min	Configure multi-step extractions from external relational sources.
45	Querying via PySpark	8 min	Combine SQL queries with the PySpark DataFrame API.


Key Technical Concepts


1. The read_files() Table-Valued Function

A core part of the updated curriculum, read_files() replaces older path-based syntax (like SELECT * FROM json.`path` ). This native SQL function reads files directly from cloud object storage (AWS S3, Azure ADLS, or GCP GCS) inside standard queries.
• Example Syntax:
sql
SELECT * FROM read_files(
  'abfss://raw-zone@storageaccount.dfs.core.windows.net/orders/',
  format => 'tsv',
  header => 'true'
);
Use code with caution.
• Why It Matters: It automatically exposes hidden file-level metadata fields (such as _metadata.file_name, _metadata.file_size, and _metadata.file_block_start), letting you track and audit source files directly inside your SELECT statements.

2. Table Objects: Managed vs. External

• Managed Tables: Unity Catalog controls both the table metadata and the underlying Parquet files inside your workspace's default storage root. Running DROP TABLE permanently deletes both the metadata and the physical data files.
• External Tables: You specify an external cloud path with the LOCATION clause, so Databricks manages only the table metadata. Running DROP TABLE removes only the catalog entry while keeping your physical data files safe in cloud storage—making External Tables the standard choice for raw Bronze-layer data.

3. Unity Catalog Enforcement Rules (Lesson 43)

Modern workspaces enforce governance boundaries by disabling legacy, unmanaged workflows by default:
• Hive Metastore Disabled: The legacy hive_metastore catalog is restricted; all new tables must be created inside a Unity Catalog metastore.
• DBFS Root Locked Down: Direct access to the un-governed dbfs:/ root is blocked. Storage paths must use Unity Catalog Volumes or governed External Locations.
• Cluster Access Modes: Legacy "No Isolation" clusters cannot access governed assets. Clusters must run in Shared or Single User access mode to enforce data security.

Practical Tips for Data Engineers

• Use the Colon Operator (:) for Nested JSON: Skip complex regex parsing when querying JSON strings. Use inline colon notation to pull out nested keys cleanly:
sql
SELECT payload:user:identity:email_address AS user_email FROM bronze.raw_events;
Use code with caution.
• Choose the Right View Scope: Use CREATE OR REPLACE TEMPORARY VIEW for intermediate steps needed only during your active notebook session. When a view needs to persist across users or clusters, create a permanent view inside a shared Unity Catalog schema.
• Write Idempotent Table Creation Scripts: When building automated landing pipelines, use CREATE TABLE IF NOT EXISTS or CREATE OR REPLACE TABLE (CTAS) rather than plain CREATE TABLE statements so jobs don't fail when a table already exists.
← Back to Section 6: Data Objects in the Lakehouse | Next Section: Section 8: Apache Spark — Transforming Data (SQL) →
Would you like to adjust the tone or length (such as an ultra-compact exam cheat sheet or bullet-only summary), or paste another section README to rephrase?
