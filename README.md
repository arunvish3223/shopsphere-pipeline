# ShopSphere – Daily Sales Pipeline

An automated, governed and incremental retail data pipeline built on **Azure Databricks**, using Medallion Architecture to transform raw CSV files into trusted, business-ready sales insights.

## 1. Technology Stack

- Azure Databricks
- Python and PySpark
- Delta Lake
- Unity Catalog
- Auto Loader
- Databricks Workflows
- GitHub
- Serverless Compute

## 2. Pipeline Architecture

```mermaid
flowchart TD
    A[Source CSV Files] --> B[Unity Catalog Volume]
    B --> C[Bronze - Auto Loader]
    C --> D[Silver - Cleansing and MERGE]
    D --> E[Data Quality Checks]
    D --> F[Quarantine]
    D --> G[DQ Audit Log]
    E --> H[Gold - Business Aggregations]
    H --> I[Business Analysts]
```

The pipeline follows Medallion Architecture:

- **Bronze:** Incremental raw data ingestion with checkpointing and ingestion metadata.
- **Silver:** Data cleansing, type casting, deduplication, validation and MERGE-based upserts.
- **Gold:** Business-ready sales, product, customer and payment analytics.

## 3. Repository Structure

```text
shopsphere-pipeline/
├── notebooks/
│   ├── 01_unity_catalog_setup
│   ├── 02_bronze_ingestion
│   ├── 03_data_quality
│   ├── 04_silver_transformation
│   ├── 05_gold_aggregation
│   └── 06_dq_checks
├── images/
└── README.md
```

## 4. Unity Catalog and Governance

Unity Catalog provides centralized governance, access control, metadata management and data lineage.

| Group | Access |
|---|---|
| data_engineers | ALL PRIVILEGES on Bronze, Silver and Gold |
| analysts | SELECT on Gold only |

Governance includes PII tagging, Gold table and column comments, and managed volumes for source files.

### Unity Catalog Structure

![Unity Catalog Structure](images/unity_catalog.png)

## 5. Delta Tables

| Layer | Tables |
|---|---|
| Bronze | orders_raw, customers_raw, products_raw |
| Silver | orders, customers, products |
| Gold | daily_sales, top_products, customer_summary, payment_mode_split |
| Quarantine | orders_rejected, customers_rejected, products_rejected |
| Audit | silver.dq_audit_log |

Revenue is calculated as `quantity × unit_price`. Daily sales excludes cancelled and returned orders.

## 6. Data Quality

Data quality is implemented using reusable PySpark functions.

| Data quality rule | Action |
|---|---|
| Missing order ID | Reject |
| Duplicate order ID | Retain latest record |
| Missing customer ID | Quarantine |
| Invalid quantity | Quarantine |
| Invalid order timestamp | Quarantine |
| Unknown product ID | Quarantine |
| Invalid unit price | Quarantine |
| Invalid email | Retain with is_email_valid = false |
| Invalid order status | Quarantine |

### Source Data Issues

Issues addressed by the pipeline include:

- Duplicate order records.
- Negative or invalid quantities.
- Invalid order timestamps.
- Missing identifiers and invalid product references.
- Invalid email formats and unit prices.
- Inconsistent string formatting and order statuses.

Rejected records are stored with a `reject_reason`. The audit log captures the processing date, table name, input count, passed count and rejected count.

### Quarantined Records

![Quarantine Records](images/quarantine_records.png)

### Data Quality Audit Log

![DQ Audit Log](images/dq_audit_log.png)

## 7. Workflow and Automation

The pipeline is orchestrated using a Git-based Databricks multi-task Job.

| Configuration | Value |
|---|---|
| Job name | shopsphere_daily_pipeline |
| Notebook source | GitHub feature branch |
| Schedule | Daily at 6:00 AM IST |
| Time zone | Asia/Kolkata |
| Compute | Serverless |
| Job parameter | run_date |
| Retries | 2 per task |
| Notifications | Email on failure |

Execution order:

```text
bronze_ingestion
       ↓
silver_transformation
       ↓
dq_checks
       ↓
gold_aggregations
```

### Databricks Workflow

![Databricks Workflow](images/job_workflow.png)

### Successful Job Execution

![Job Run History](images/job_run_history.png)

## 8. Incremental Processing and Idempotency

The pipeline is designed to support repeatable execution through:

- Auto Loader checkpoints and transactional Bronze writes.
- MERGE-based Silver order upserts.
- Rebuilt quarantine snapshots.
- Date-based audit log upserts.
- Overwrite-based Gold aggregations.

### Testing

| Test case | Expected outcome |
|---|---|
| Day 1 ingestion | Successful pipeline execution |
| Day 2 incremental ingestion | New data processed |
| Order O1002 | Status updated to returned |
| Order O1004 | Exactly one record |
| Invalid orders O1005–O1008 | Quarantined with reject reasons |
| Day 2 rerun | No change in row counts |

### Incremental Test Results

![Incremental Test Results](images/incremental_test.png)

## 9. Data Lineage

Unity Catalog lineage provides end-to-end visibility into data dependencies across the Bronze, Silver and Gold layers.

![Unity Catalog Lineage](images/gold_lineage.png)

## 10. Key Outcomes

- Automated daily retail data processing.
- Incremental and repeatable ingestion.
- Governed and validated business data.
- Centralized data quality monitoring.
- Git-based version control and workflow execution.
- Business-ready sales analytics with reduced manual intervention.