Overview

Aligned with the Databricks Certified Data Engineer Associate exam blueprint, this module covers centralized governance in the Databricks Lakehouse. It breaks down how Unity Catalog enforces fine-grained access control (FGAC), regulatory compliance, and asset discovery across an entire organization—contrasting this unified approach with legacy, workspace-isolated governance.
• Duration: 40 minutes (5 lessons)
• Core Themes: Centralized metastore governance, privilege inheritance, automated column-level lineage, and Role-Based Access Control (RBAC).

Lesson Breakdown


122. Introduction to Data Governance (6 min)

• Solving Governance Silos: Managing separate permissions across disconnected cloud storage buckets and isolated workspaces creates administrative bottlenecks and security blind spots.
• Satisfying Compliance Standards: Enterprise data platforms require centralized oversight of data quality, row- and column-level confidentiality, and tamper-proof audit logs to meet regulations like GDPR, CCPA, and HIPAA.

123. Data Governance using Unity Catalog (7 min)

• Account-Level Control Plane: Unity Catalog sits above individual workspaces as a single governance layer, centralizing user identities and access rules across the organization.
• Three-Level Namespace: Data objects follow a strict hierarchy where permissions flow downward:
Catalog → Schema (Database) → Table / View / Volume
• Comprehensive Asset Coverage: In addition to tables and views, Unity Catalog secures unstructured files (Volumes), MLflow models, Storage Credentials, External Locations, and Delta Sharing recipients/shares.

124. Data Discovery, Audit & Lineage Demo (11 min)

• Catalog Explorer Discovery: Search governed assets, review schema metadata, and inspect Attribute-Based Access Control (ABAC) tags directly in the UI.
• Zero-Config Column Lineage: Unity Catalog automatically captures and maps data dependencies from raw Bronze ingestion to Gold reporting tables down to the individual column—requiring no extra code or instrumentation.
• Audit Logging via System Tables: Query built-in system tables to track user queries, data modifications (DML), and permission changes for security auditing.

125. Data Access Control & Security (15 min)

• ANSI SQL Security Commands: Manage access for account groups and users using standard SQL GRANT and REVOKE statements:sql
-- Grant read access to a specific Gold table
GRANT USAGE ON CATALOG market_intelligence TO `finance-consumers`;
GRANT USAGE ON SCHEMA market_intelligence.gold TO `finance-consumers`;
GRANT SELECT ON TABLE market_intelligence.gold.monthly_summaries TO `finance-consumers`;

-- Allow engineers to create tables and views in a Silver schema
GRANT CREATE TABLE, CREATE VIEW ON SCHEMA ecom_analytics.silver TO `data-engineers`;
Use code with caution.
• Runtime Data Masking & Filtering: Implement Row-Level Security (RLS) and Column Masks using built-in identity functions (such
