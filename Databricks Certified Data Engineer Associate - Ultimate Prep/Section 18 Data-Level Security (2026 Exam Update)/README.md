Section 18: Data-Level Security
This guide explains how to implement fine-grained access control (FGAC) within the Databricks Lakehouse. Mapped to the Data Engineer Associate exam blueprint, it covers dynamic data masking, row-level filtering, and Attribute-Based Access Control (ABAC) via Unity Catalog—enabling compliance with privacy regulations (GDPR, CCPA, HIPAA) at the metadata layer without duplicating physical Parquet or Delta files across storage containers.
Refer to image_5e6b09.png for the dependency graph and module sequence.

Section Overview

• Total Duration: 54 minutes
• Total Modules: 4
• Core Focus: Multi-tenant dynamic views, deterministic row filters, UDF column masks, and Unity Catalog governed tags for ABAC policies.

Module Breakdown


127. Data-Level Security Overview (6 min)

• Eliminating Data Duplication: Legacy access models required copying restricted datasets into separate storage buckets per user group—causing pipeline latency, wasted storage, and sync complexity.
• Metadata-Layer Enforcement: Modern FGAC decouples access policies from physical files. Unity Catalog evaluates the querying user's identity during query compilation and dynamically filters or masks records at runtime.

128. Data-Level Security Using Dynamic Views (14 min)

• Runtime Identity Checks: Embed native SQL context functions inside standard view definitions so Catalyst evaluates user permissions dynamically when a query executes.
• Core SQL Context Functions:
	• is_account_group_member(): Returns TRUE or FALSE based on whether the active user belongs to a specified account-level group.
	• current_user(): Returns the username or email of the principal running the query.
• Example Implementation:
sql
CREATE OR REPLACE VIEW production.silver.secure_salaries AS
SELECT
  employee_id,
  department,
  CASE 
    WHEN is_account_group_member('hr-managers') THEN raw_salary
    ELSE NULL 
  END AS annual_salary
FROM production.silver.base_payroll;
Use code with caution.

129. Data-Level Security Using Row Filters and Column Masks (13 min)

• Direct Table-Level Policies: Bind security rules straight to table metadata in Unity Catalog so restrictions apply uniformly across notebooks, SQL Warehouses, and REST APIs before data leaves storage.
• Row Filters: Restrict horizontal row visibility using a boolean SQL UDF. Catalyst injects the filter predicate directly into the logical query plan so unauthorized users never access restricted rows.
• Column Masks: Obfuscate sensitive column values using a scalar SQL UDF. Underlying Parquet files remain unchanged while masked values are computed dynamically at query time.
• Example Implementation:
sql
-- 1. Create the masking function
CREATE OR REPLACE FUNCTION governance.policies.mask_ssn(ssn STRING)
RETURN CASE 
  WHEN is_account_group_member('payroll-admins') THEN ssn
  ELSE CONCAT('XXX-XX-', RIGHT(ssn, 4))
END;

-- 2. Apply the mask to a table column
ALTER TABLE production.silver.customer_profiles 
ALTER COLUMN social_security_number SET MASK governance.policies.mask_ssn;
Use code with caution.

130. Data-Level Security Using ABAC Policies and Governed Tags (21 min)

• Attribute-Based Access Control (ABAC): Scale beyond rigid Role-Based Access Control (RBAC) matrices using dynamic, metadata-driven security policies.
• Governed Tags: Assign standardized key-value tags (e.g., Classification = PII or Confidentiality = High) to catalogs, schemas, tables, or columns in Catalog Explorer.
• Tag-Based Policies: Define centralized policies that evaluate tags at runtime—for instance, automatically masking every column tagged Classification = PII unless the user belongs to the Compliance group.

Key Exam Takeaways

• Catalyst Predicate Pushdown: Catalyst evaluates row filters and column masks during logical plan generation and pushes filter predicates down to cloud storage, using Delta/Parquet min/max statistics to avoid full scans and network bottlenecks.
• Table Owner Bypass: A table's owner (the user or group that created it) bypasses row filters and column masks by default unless the underlying SQL UDF explicitly restricts the owner.
• Single Mask Limit Per Column: Unity Catalog allows only one column mask per column. Consolidate any multi-branch or complex conditional logic into a single SQL UDF before attaching it.
← Back to Section 17: Data Governance with Unity Catalog | Next Section: Section 19: Delta Sharing & Lakehouse Federation →
Would you like to adjust the format (such as a compact exam cheat sheet or bullet-only summary), or share another section README to rephrase?
