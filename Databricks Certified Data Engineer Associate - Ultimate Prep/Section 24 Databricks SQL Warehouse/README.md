
Section 24: Databricks SQL Warehouses & Serving Layers

This section covers the serving and analytics layer of the Lakehouse using Databricks SQL (DB SQL). Across 34 minutes, you will learn how to set up SQL Warehouses and build native business intelligence (BI) dashboards directly on top of Delta tables—eliminating the need to copy data into separate external data warehouses.
Check image_5de8a2.png for the full lesson order and dependency diagram.

Section Overview

• Total Duration: 34 minutes
• Total Modules: 4
• Core Focus: Serverless SQL compute, warehouse scaling, built-in BI dashboards, and automated SQL alerts.

Curriculum Breakdown


151. Databricks SQL Warehouse Overview (7 min)

• Unified Analytics Layer: Databricks SQL connects your Lakehouse tables directly to BI tools (like Power BI and Tableau) through native JDBC and ODBC drivers.
• Built for Fast Queries: Unlike general-purpose clusters built for heavy batch ETL jobs, SQL Warehouses are tuned for low-latency queries, many concurrent users, and fast aggregations.
• Serverless Compute: Serverless SQL Warehouses run on Databricks-managed cloud infrastructure, starting up in seconds with zero manual cluster management.

152. Create SQL Warehouse (11 min)

• Warehouse Setup: Walk through creating and configuring a SQL endpoint in the Databricks SQL workspace.
• Vertical Sizing (T-Shirt Sizes): Choose compute power using simple T-shirt sizes (XX-Small to 4X-Large), which automatically allocates the right virtual machine CPU and memory for complex queries.
• Horizontal Scaling & Auto-Stop:
	• Scaling Factor: Set minimum and maximum cluster counts so the warehouse can spin up extra replicas automatically during busy periods.
	• Auto-Termination: Configure short idle timeouts (such as 5–10 minutes) to shut down unused warehouses and save Databricks Units (DBUs).

153. Databricks SQL — Query & Visualization (8 min)

• SQL Editor: Write and run queries in a dedicated SQL editor featuring live schema browsing, reusable snippets, multiple tabs, and full query history.
• Built-In Visualizations: Turn query results directly into interactive charts—including line graphs, funnel charts, maps, and bar charts—right inside Databricks.

154. Databricks — SQL Alerts (8 min)

• Automated Threshold Checks: Set up background rules on saved queries to watch for data issues (for example, triggering an alert if error_count goes above 50 in an hour).
• Instant Notifications: Send alert notifications directly to email, Slack, Microsoft Teams, or PagerDuty so teams can react quickly to anomalies.

Key Exam Takeaways

• Vertical vs. Horizontal Scaling: Exam questions often test when to scale up versus scale out:
	• Vertical Scaling (T-Shirt Size): Increasing from Medium to Large adds more CPU and RAM per cluster, making single, complex queries run faster.
	• Horizontal Scaling (Scaling Factor): Raising the maximum cluster count adds parallel warehouse replicas, keeping queries fast when many users query at the same time.
• Unity Catalog Permissions: To query a table in Databricks SQL, a user needs USAGE permission on both the parent Catalog and Schema, plus SELECT permission on the target Table or View.
• Dashboard Sharing Modes:
	• Run as Owner: Queries run using the dashboard creator's permissions, allowing viewers to see aggregated charts without direct SELECT access to the underlying tables.
	• Run as Viewer: Queries run using each viewer's own permissions, strictly enforcing row-level filters and column masks per user.
← Back to Section 23: Databricks Automation Bundles (DABs) | Next Section: Section 25: Certification Exam Guide & Practice Exam →
Would you like to adjust the tone (such as an ultra-compact cheat sheet or deeper technical phrasing), or paste another section README to rephrase?
