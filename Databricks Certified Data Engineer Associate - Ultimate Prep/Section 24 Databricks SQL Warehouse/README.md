This guide explores the analytics and serving layer of the Lakehouse powered by Databricks SQL (DB SQL). Over 34 minutes, you will learn how to deploy SQL Warehouses and create native business intelligence (BI) dashboards directly on top of Delta tables—removing the need to replicate data into separate external warehouses.
(See image_5de8a2.png for the full lesson order and dependency diagram.)

Section Snapshot

• Total Length: 34 minutes
• Module Count: 4
• Key Topics: Serverless SQL compute, warehouse scaling, native BI dashboards, and automated SQL alerts.

Module Breakdown


151. Databricks SQL Warehouse Overview (7 min)

• Unified Analytics Layer: Databricks SQL links your Lakehouse tables directly to external BI platforms (such as Power BI and Tableau) using native JDBC and ODBC drivers.
• Optimized for Fast Queries: Unlike general-purpose clusters designed for heavy batch ETL workloads, SQL Warehouses are tuned for low-latency queries, high user concurrency, and rapid aggregations.
• Serverless Compute: Serverless SQL Warehouses run on Databricks-managed cloud infrastructure, launching in seconds without requiring manual cluster administration.

152. Create SQL Warehouse (11 min)

• Warehouse Setup: Step through provisioning and configuring a SQL endpoint inside the Databricks SQL workspace.
• Vertical Sizing (T-Shirt Sizes): Select compute capacity using intuitive T-shirt sizes (XX-Small through 4X-Large) to automatically allocate the right virtual machine CPU and memory for demanding queries.
• Horizontal Scaling & Auto-Stop:
	• Scaling Factor: Define minimum and maximum cluster limits so the warehouse automatically spins up additional replicas during peak traffic.
	• Auto-Termination: Set short idle timeouts (such as 5–10 minutes) to shut down inactive warehouses and conserve Databricks Units (DBUs).

153. Databricks SQL — Query & Visualization (8 min)

• SQL Editor: Author and execute queries in a dedicated SQL workspace complete with live schema browsing, reusable code snippets, multi-tab support, and full query history.
• Built-In Visualizations: Convert query outputs directly into interactive charts—including line graphs, funnel charts, maps, and bar charts—without leaving Databricks.

154. Databricks — SQL Alerts (8 min)

• Automated Threshold Checks: Configure background rules on saved queries to monitor data health (such as triggering an alert if error_count exceeds 50 within an hour).
• Instant Notifications: Route alert notifications straight to email, Slack, Microsoft Teams, or PagerDuty so teams can respond immediately to anomalies.

Key Exam Takeaways

• Vertical vs. Horizontal Scaling: Certification questions frequently test when to scale up versus scale out:
	• Vertical Scaling (T-Shirt Size): Upgrading from Medium to Large adds more CPU and RAM per cluster, accelerating individual, complex queries.
	• Horizontal Scaling (Scaling Factor): Increasing the maximum cluster count adds parallel warehouse replicas, maintaining fast response times when many users run queries concurrently.
• Unity Catalog Permissions: To query a table in Databricks SQL, a user must have USAGE privileges on both the parent Catalog and Schema, along with SELECT privileges on the specific Table or View.
• Dashboard Sharing Modes:
	• Run as Owner: Executes queries using the dashboard author's credentials, letting viewers inspect aggregated charts without direct SELECT permissions on the underlying tables.
	• Run as Viewer: Executes queries using each individual viewer's credentials, strictly enforcing per-user row-level filters and column masks.
← Back to Section 23: Databricks Automation Bundles (DABs) | Next Section: Section 25: Certification Exam Guide & Practice Exam →
