# snowflake-optimization-playbook
A Practical Guide to Performance, Cost, and Governance at Enterprise Scale

## Overview

This repository contains practical patterns, scripts, and architectural guidance for optimizing Snowflake environments across:

- Query performance tuning
- Warehouse sizing and cost control
- Data modeling best practices (ELT / dbt aligned)
- Governance, RBAC, and access design
- Monitoring and observability strategies

Designed for data engineering teams operating at scale.

---

## Topics Covered

- 🔹 Query Profile Analysis & Bottleneck Identification
- 🔹 Clustering & Micro-Partition Optimization
- 🔹 Warehouse Strategy (Auto-Suspend, Multi-Cluster, Sizing)
- 🔹 Cost Attribution & Usage Monitoring
- 🔹 Role-Based Access Control (RBAC) Patterns
- 🔹 Secure Data Sharing & Governance Controls
- 🔹 Performance Anti-Patterns

---

## Target Audience

- Senior Data Engineers
- Analytics Engineers
- Snowflake Platform Owners
- Principal / Staff Level Engineers

---

## Why This Matters

Snowflake makes scaling easy — but without deliberate performance and governance design, costs can spiral and workloads degrade.

This playbook provides structured, repeatable optimization patterns that can be applied in enterprise environments.

---

## 1. Query Performance Diagnostics

Optimizing Snowflake starts with understanding query behavior at the micro-partition and execution level.

- Overuse of large warehouse sizes instead of fixing logic

---

## 1. Query Performance Diagnostics

Optimizing Snowflake starts with understanding query behavior at the micro-partition and execution level.

### Step 1: Use Query Profile

Always inspect:

- Scan volume (bytes scanned)
- Partition pruning effectiveness
- Join distribution (broadcast vs repartition)
- Spill to local or remote disk
- Aggregation and sort bottlenecks

### Step 2: Identify Common Anti-Patterns

- SELECT *
- Unbounded joins
- Missing clustering on high-cardinality filters
- Repeated CTE recalculation
- Overuse of large warehouse sizes instead of fixing logic

### Step 3: Baseline Before Optimizing

Before making changes:

1. Capture execution time
2. Capture bytes scanned
3. Capture warehouse size
4. Store results for comparison

Optimization without baseline measurement is guesswork.

---

### Example Diagnostic Query

```sql
SELECT
    query_id,
    total_elapsed_time/1000 AS seconds,
    bytes_scanned/1024/1024 AS mb_scanned,
    warehouse_size,
    rows_produced
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD(hour, -24, CURRENT_TIMESTAMP())
ORDER BY total_elapsed_time DESC;

---
> Note: ACCOUNT_USAGE views have latency (~45–90 minutes). For near real-time analysis, use INFORMATION_SCHEMA.QUERY_HISTORY.

 
---

## 2. Micro-Partitions & Clustering Strategy

Snowflake stores table data in **micro-partitions**. Query performance depends heavily on whether Snowflake can **prune** (skip) micro-partitions during scans.

### What “Good” Looks Like

A well-optimized table enables Snowflake to:

- Prune large portions of data during filtering
- Avoid full table scans on common access patterns
- Reduce bytes scanned and elapsed time

### How to Diagnose Pruning

Use the query profile and look for:

- High bytes scanned relative to rows returned
- Low partition pruning
- Heavy spilling during joins/sorts due to scanning too much data

### When to Consider Clustering

Clustering is useful when all are true:

- The table is large (typically 100s of GB+ to TB)
- Queries repeatedly filter on the same columns
- Filters are selective (e.g., date ranges, tenant_id, member_id)
- You observe poor pruning in query profile

Avoid clustering if the table is small or query patterns are inconsistent.

### Practical Clustering Guidance

Choose clustering keys that match real query filters:

- Date filters: `service_date`, `load_date`
- Tenant filters: `client_id`, `payer_id`, `org_id`
- Entity filters: `member_id`, `provider_id`

Prefer 1–2 columns. Over-clustering reduces benefit and increases maintenance.

### Measuring Clustering Health

Use clustering metrics to assess whether keys are helping:

---

## 3. Warehouse Sizing & Cost Control

Warehouse strategy directly impacts both performance and cost. Scaling compute without understanding workload behavior leads to unnecessary spend.

### Core Principle

Increase warehouse size only after confirming the bottleneck is compute-bound — not poor query design or poor partition pruning.

---

### When to Scale Up

Consider increasing warehouse size when:

- Query profile shows CPU saturation
- Significant spilling occurs despite good pruning
- Queries are compute-heavy (large joins, aggregations, transformations)
- Workloads are latency-sensitive

---

### When NOT to Scale

Do not scale warehouse size if:

- Queries are scanning excessive data due to poor filtering
- SELECT * is used unnecessarily
- Tables lack proper clustering
- Join logic is inefficient
- Query logic can be optimized first

Scaling bad SQL just makes bad SQL expensive.

---

### Multi-Cluster Warehouses

Use multi-cluster when:

- Concurrency is the bottleneck
- Many users are running simultaneous queries
- BI workloads overlap with transformation workloads

Avoid multi-cluster for batch-only environments with predictable scheduling.

---

### Cost Governance Best Practices

- Enable auto-suspend (60 seconds recommended for most workloads)
- Enable auto-resume
- Separate warehouses by workload type:
  - ETL
  - BI
  - Ad hoc
  - Data science
- Monitor warehouse credit usage daily

---

### Monitor Credit Usage

```sql
SELECT
    warehouse_name,
    SUM(credits_used) AS total_credits
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
GROUP BY warehouse_name
ORDER BY total_credits DESC;




So it becomes:

```md
```sql
SELECT
  SYSTEM$CLUSTERING_INFORMATION('MY_DB.MY_SCHEMA.MY_TABLE', '(service_date, client_id)') AS clustering_info;

 
