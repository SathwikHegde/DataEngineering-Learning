
Section 24: Databricks SQL — Warehouses, Dashboards & Alerts

This section covers the analytics and BI serving layer of the Lakehouse using Databricks SQL (DB SQL). In 34 minutes, you will learn how to launch SQL Warehouses and build native dashboards directly on top of Delta tables—eliminating the need to copy data into separate external data warehouses.
(Refer to image_5de8a2.png on the course dashboard for the full lesson order and dependency graph.)

Section Overview

• Total Duration: 34 minutes
• Total Modules: 4
• Core Topics: Serverless SQL compute, vertical and horizontal scaling, native BI visualizations, and automated SQL alerts.

Curriculum Breakdown

151. Databricks SQL Warehouse Overview (7 min)
• Unified Serving Layer: Connects your Lakehouse Delta tables directly to external BI tools (such as Power BI and Tableau) via built-in JDBC and ODBC drivers.
• Built for Low Latency: Unlike all-purpose clusters designed for heavy ETL processing, SQL Warehouses are tuned for fast interactive queries, high concurrency, and rapid aggregations.
• Serverless Compute: Runs on Databricks-managed cloud infrastructure, starting up in seconds with zero manual cluster management.
152. Create SQL Warehouse (11 min)
• Endpoint Configuration: Walks through provisioning and tuning a SQL Warehouse inside the Databricks SQL workspace.
• Vertical Scaling (T-Shirt Sizes): Choose compute tiers from 2X-Small to 4X-Large to automatically allocate the right CPU and memory for complex queries.
• Horizontal Scaling & Auto-Stop:
	• Multi-Cluster Scaling: Set minimum and maximum cluster limits so Databricks automatically adds warehouse replicas during peak query traffic.
	• Auto-Termination: Configure short idle timeouts (such as 5–10 minutes) to shut down inactive compute and save Databricks Units (DBUs).
153. Databricks SQL — Query & Visualization (8 min)
• SQL Editor: Write and run queries in a dedicated workspace featuring live schema browsers, reusable snippets, multi-tab editing, and full execution history.
• Native Visualizations: Turn query results directly into interactive charts—including bar graphs, line charts, funnels, and maps—without leaving Databricks.
154. Databricks — SQL Alerts (8 min)
• Automated Monitoring: Set scheduled threshold checks on saved queries to catch anomalies (for example, alerting when error_count > 50 in an hour).
• Real-Time Notifications: Send alerts automatically to email, Slack, Microsoft Teams, or PagerDuty for rapid incident response.

Key Exam Takeaways

• Scaling Up vs. Scaling Out: Exam questions often test which scaling type solves a specific bottleneck:
	• Vertical Scaling (T-Shirt Size): Moving from Medium to Large adds more CPU and RAM per cluster to speed up single, complex queries.
	• Horizontal Scaling (Scaling Factor): Increasing the maximum cluster count adds parallel replicas to prevent queuing when many users run queries at the same time.
• Unity Catalog Access Requirements: To query a table in Databricks SQL, a user needs USAGE on both the parent Catalog and Schema, plus SELECT on the target Table or View.
• Dashboard Credential Modes:
	• Run as Owner: Runs queries using the dashboard creator's permissions, letting viewers see charts without direct SELECT access to the underlying tables.
	• Run as Viewer: Runs queries using each viewer's own permissions, enforcing individual row-level filters and column masks.
← Back to Section 23: Databricks Automation Bundles (DABs) | Next Section: Section 25: Certification Exam Guide & Practice Exam →
Would you like me to adjust the tone or length (for example, turning this into a quick cheat sheet or flashcards), or do you have another section README you want rewritten?
Sponsored
Open Lakehouse Query Engines
To query lakehouse data across open storage layers, distributed query engines provide flexible vendor-neutral alternatives.
Starburst provides a Trino-powered distributed query engine for Apache Iceberg tables across AWS, Azure, and Google Cloud storage.
Starburst Data, Inc.
https://www.starburst.io
SQL Analytics on S3 & ADLS - Lakehouse Built for Big Data - No Lock-In, Any Storage
Data lakehouse built on Apache Iceberg and Trino. Open at every layer, down to the catalog
Medallion Architecture
Embedded Analytics
AI can make mistakes, so double-check responses. Conversations aren't shared with advertisers, and they don't control AI responses.
