Section 17: Data Governance with Unity Catalog
This module covers the core principles of Data Governance in the Databricks Lakehouse. Mapped to the Data Engineer Associate exam blueprint, it explains how Unity Catalog enforces centralized security, regulatory compliance, and asset discovery at scale—contrasting modern fine-grained access control (FGAC) with legacy, workspace-local governance models.
Refer to image_eeab04.png for the dependency graph and lesson sequence.

Section Overview

• Total Duration: 40 minutes
• Total Modules: 5
• Core Topics: Centralized metastore governance, object privilege inheritance, automated column-level lineage, and Role-Based Access Control (RBAC).

Module Breakdown


122. Introduction to Data Governance (6 min)

• Overcoming Fragmented Governance: Managing separate permissions across disconnected cloud storage buckets and isolated workspaces historically caused operational bottlenecks and security gaps.
• Meeting Regulatory Mandates: Modern data engineering requires centralized control over dataset reliability, row- and column-level confidentiality, and immutable audit logs to satisfy privacy regulations (such as GDPR, CCPA, and HIPAA) across the entire Lakehouse.

123. Data Governance using Unity Catalog (7 min)

• Centralized Control Plane: Unity Catalog provides a unified governance layer above individual Databricks workspaces, centralizing user identities and access policies across the organization.
• Three-Tier Object Hierarchy: Permissions are organized and inherited across a standardized three-level namespace:
\(\text{Catalog}\longrightarrow \text{Schema\ (Database)}\longrightarrow \text{Table\ /\ View\ /\ Volume}\)
• Broad Securable Assets: Beyond tables and views, Unity Catalog governs MLflow registered models, Storage Credentials, External Locations, and Delta Sharing assets.

124. Data Discovery, Audit & Lineage Demo (11 min)

• Asset Discovery: Use the Catalog Explorer UI to search governed tables, inspect schema metadata, and check Attribute-Based Access Control (ABAC) tags.
• Automated Column-Level Lineage: Unity Catalog automatically tracks and visualizes how data flows from raw ingestion through to Gold reporting tables—capturing Catalyst dependencies down to the individual column without manual instrumentation.
• System Audit Logs: Query built-in system tables and audit logs to inspect who accessed specific datasets, ran DML updates, or modified permissions over time.

125. Data Access Control & Security (15 min)

• Standard ANSI SQL Permissions: Grant and revoke access to users and account groups using standard SQL Data Control Language (DCL) commands:
sql
-- Grant read access on a Gold reporting table
GRANT USAGE ON CATALOG market_intelligence TO `finance-consumers`;
GRANT USAGE ON SCHEMA market_intelligence.gold TO `finance-consumers`;
GRANT SELECT ON TABLE market_intelligence.gold.monthly_summaries TO `finance-consumers`;

-- Grant table and view creation rights in a Silver schema
GRANT CREATE TABLE, CREATE VIEW ON SCHEMA ecom_analytics.silver TO `data-engineers`;
Use code with caution.
• Dynamic Security Rules: Build runtime Row-Level Security (RLS) filters and Column Masks using built-in context functions (such as is_account_group_member()) to hide or mask PII dynamically during query execution.

126. Legacy Privilege Model (1 min)

• Modern vs. Legacy Governance: Compare account-level Unity Catalog governance against legacy workspace-local Access Control Lists (ACLs) and the deprecated hive_metastore.
• Upgrading Legacy Workloads: Understand why production workloads should migrate workspace-bound assets into governed Unity Catalog containers.

Key Exam Takeaways

• Compute Requirements for Lineage: Automated lineage tracking works only on clusters running in Unity Catalog-compatible access modes (Shared or Single User). Legacy "No Isolation Shared" clusters do not capture lineage telemetry.
• Downward Privilege Inheritance: Permissions cascade down the three-level hierarchy. Granting USAGE and SELECT at the Catalog level automatically grants read access to all existing and future tables and views within every schema inside that catalog.
• Account-Level Groups First: Unity Catalog uses centralized account-level identity federation. Exam questions consistently favor granting permissions to Account Groups rather than individual workspace-local users.
← Back to Section 16: Lakeflow Jobs & Workflow Orchestration | Next Section: Section 18: Advanced Security - Row Filters & Column Masks →
Would you like to adjust the format (such as an ultra-compact exam cheat sheet or bullet-only summary), or paste another section README to rephrase?
