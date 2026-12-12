
Section 19: Delta Sharing & Lakehouse Federation

This guide covers how Delta Sharing and Lakehouse Federation work inside the Databricks Data Intelligence Platform. Governed by Unity Catalog, these features enable zero-copy data sharing across organizations and allow you to query external databases directly from Databricks without copying data first.
Check image_1105ec.png for the full lesson timeline and execution flow.

Section Overview

• Total Duration: 52 minutes
• Total Lessons: 5
• Core Focus: Delta Sharing REST protocol, temporary pre-signed URLs, zero-copy data exchange, and query pushdown across external databases using Lakehouse Federation.

Curriculum Breakdown


131. Introduction to Delta Sharing (11 min)

• Open Sharing Protocol: Delta Sharing uses an open, REST-based protocol to securely share read-only data across different clouds and computing platforms—removing the need to build physical data replication pipelines.
• How Token Vending Works: Unity Catalog acts as the central gatekeeper. When a recipient queries shared data, the provider's metastore verifies permissions and issues temporary, pre-signed cloud storage URLs (such as AWS S3 pre-signed URLs or Azure ADLS SAS tokens). The recipient's compute engine then reads the underlying Parquet files directly from the provider's cloud storage.
• Supported Assets: Shares can include Delta Lake tables, Materialized Views, dynamic Views, and Unity Catalog Volumes (for unstructured files).

132 & 133. Databricks-to-Databricks & Open Delta Sharing Demo (17 min + 6 min)

• Databricks-to-Databricks Zero-Copy Sharing: Recipients connect using a secure Unity Catalog sharing identifier. They mount the provider's shared assets into their own three-level namespace (CREATE CATALOG USING SHARE provider_name.share_name), gaining full Unity Catalog governance without moving any files.
• Open Delta Sharing Clients: External tools outside Databricks read shared data using open-source connectors (such as Python delta-sharing, Apache Spark, or Pandas). Providers distribute a .share credential file containing the endpoint URL and a bearer token:
python
import delta_sharing

# Connect using the .share credential file and list available tables
profile_path = "config/production_provider.share"
client = delta_sharing.SharingClient(profile_path)

# Read shared table data directly via temporary pre-signed URLs
tables = client.list_all_tables()
df = delta_sharing.load_as_pandas(tables[0])
Use code with caution.

134 & 135. Introduction to Lakehouse Federation & Demo (7 min + 12 min)

• Querying External Databases Without Moving Data: Lakehouse Federation lets Unity Catalog query external databases (such as PostgreSQL, MySQL, Snowflake, Amazon Redshift, Azure SQL, and Google BigQuery) in place without ingesting the data first.
• Catalyst Query Pushdown: Unity Catalog maps external databases into your workspace using CONNECTION objects. During query planning, the Catalyst Optimizer translates Spark SQL into the target database's native SQL dialect—pushing filters, column projections, and aggregations down to the remote database to minimize network traffic and memory usage.
• Setting Up a Foreign Catalog:
sql
-- 1. Create a connection to an external PostgreSQL database
CREATE CONNECTION postgres_prod
TYPE POSTGRESQL
OPTIONS (
  host 'db.internal.network',
  port '5432',
  user secret('jdbc-scope', 'username'),
  password secret('jdbc-scope', 'password')
);

-- 2. Expose the remote database inside Unity Catalog
CREATE FOREIGN CATALOG postgres_finance
USING CONNECTION postgres_prod
OPTIONS (database 'finance_db');
Use code with caution.

Key Exam Takeaways

• Strict Zero-Copy Design: Delta Sharing never copies physical Parquet files to the recipient. All reads pull directly from the provider's cloud storage using short-lived pre-signed URLs issued by Unity Catalog.
• Core Delta Sharing Terms:
	• Share: A read-only container created by a provider that groups together tables, views, or volumes to share.
	• Recipient: An object representing an external user or organization authorized to access specific Shares.
	• Provider: An entity representing the source metastore sharing the data.
• When to Use Federation vs. Ingestion: Use Lakehouse Federation for ad-hoc exploration, quick lookups, and low-volume queries. For heavy ETL workloads, high-concurrency BI dashboards, or large-scale analytics, ingest the data into Delta Lake using Lakeflow Connect or Auto Loader so you don't overload the source database.
← Back to Section 18: Data-Level Security — Row Filters & Column Masks | Next Section: Section 20: Spark Performance Optimization →
Would you like to adjust the format (such as a compact exam cheat sheet or bullet-only summary), or paste another section README to rephrase?
