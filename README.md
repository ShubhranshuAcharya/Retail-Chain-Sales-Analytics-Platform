# Retail Chain Sales Analytics Platform

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

An end-to-end enterprise data engineering and business intelligence solution designed to ingest, transform, govern, and visualize multi-store retail transactional data. Built using **Python, Apache Spark, Snowflake, Advanced SQL, and Power BI**, the platform transitions fragmented CSV reporting into a governed, low-latency Star Schema data warehouse.

---

## Architecture & Data Flow

The platform implements a decoupled, multi-stage medallion-style pipeline supporting both historical batch loads and simulated real-time order streams:

1. **Ingestion Layer (`Raw data/`, `ETL Pipeline/`)**: Validates raw retail CSV extracts for schema compliance, data types, and null anomalies before staging.
2. **Distributed Processing (`Apache_Spark_batch + streaming/`)**:
   - **Batch Engine**: Standardizes attributes, deduplicates records, and computes historical store- and category-level aggregations.
   - **Structured Streaming**: Simulates continuous point-of-sale (POS) event ingestion for near real-time KPI updates.
3. **Enterprise Data Warehouse (`Star Schema SQL/`, `Warehouse/`)**: Loads curated datasets into a dimensional **Star Schema** in Snowflake optimized for analytical read performance.
4. **Optimization & Governance (`snowflake_optimization.sql`, `Security_RBAC_Data Masking_ Governance.sql`)**: Enforces Role-Based Access Control (RBAC), dynamic PII masking, table clustering, and compute cost controls.
5. **Analytics & BI Layer (`Data Visualization (POWER BI)/`)**: Connects Power BI directly to Snowflake analytical views to surface executive KPIs.

---
<img src="Data Visualization (POWER BI)/Dashboard Image.png" alt="Power BI Executive Dashboard" width="100%">

## Dimensional Data Model (Star Schema)

To eliminate complex multi-table joins and accelerate BI query execution, the warehouse is modeled around a central transactional fact table surrounded by four conformed dimensions:

| Table Name | Type | Key Attributes & Grain |
| :--- | :--- | :--- |
| **`FACT_SALES`** | Fact | Grain: One row per line item per order. Tracks `Sales_Amount`, `Quantity`, `Discount`, and `Profit` linked via foreign keys (`Product_ID`, `Customer_ID`, `Store_ID`, `Date_ID`). |
| **`DIM_CUSTOMER`** | Dimension | Customer demographics, loyalty tier, and geographic segmentation attributes (protected via Dynamic Data Masking). |
| **`DIM_PRODUCT`** | Dimension | Product SKU, item name, category, sub-category, and unit cost metadata. |
| **`DIM_STORE`** | Dimension | Store location, region, store size, and operational manager details. |
| **`DIM_DATE`** | Dimension | Calendar hierarchy (`Day`, `Week`, `Month`, `Quarter`, `Year`, `Is_Weekend`) for time-intelligence calculations. |

---

## Key Engineering Implementations

### 1. Advanced Analytical SQL (`Advanced_sql_analytics.sql`)
Engineered complex analytical queries using Common Table Expressions (CTEs) and window functions (`ROW_NUMBER()`, `RANK()`, `LAG()`, `LEAD()`, `NTILE()`) to solve core retail business questions:
- **Revenue Trends & Growth**: Month-over-Month (MoM) and Year-over-Year (YoY) revenue variance and cumulative running totals.
- **Product Performance**: Top-performing SKUs partitioned by product category and fiscal year.
- **Customer Segmentation**: Revenue-based decile segmentation (`NTILE(10)`) and customer lifetime value (CLV) ranking.

### 2. Snowflake Performance Optimization (`snowflake_optimization.sql`)
- **Micro-Partition Pruning**: Applied composite clustering keys on `(ORDER_DATE, STORE_ID)` within `FACT_SALES` to minimize full table scans on time-series queries.
- **Compute & Cost Governance**: Configured virtual warehouse auto-suspend policies (60s idle timeout) and resource monitors to prevent credit overruns.
- **Resilience & Semi-Structured Support**: Enabled Snowflake Time Travel for point-in-time recovery and `VARIANT` parsing for nested JSON operational metadata.

### 3. Enterprise Security & Governance (`Security_RBAC_Data Masking_ Governance.sql`)
- **Role-Based Access Control (RBAC)**: Implemented a least-privilege role hierarchy (`DATA_ENGINEER`, `BI_ANALYST`, `EXECUTIVE_VIEWER`) separating DDL/DML ownership from read-only reporting access.
- **Dynamic Data Masking**: Applied conditional masking policies on sensitive customer columns (e.g., email, phone, address) so PII is obfuscated at query runtime for non-privileged roles.

---

## Executive BI Dashboard (`Data Visualization (POWER BI)/`)

The Power BI reporting suite connects directly to Snowflake curated views, providing stakeholders with drill-down visibility across:
- **Core KPIs**: Total Revenue, Net Profit Margin, Average Order Value (AOV), Total Order Volume, and YoY Growth %.
- **Trend & Mix Analysis**: Monthly revenue trajectories, category/sub-category revenue contribution, and regional store performance.
- **Customer & Product Insights**: Top 5 revenue-generating products and customer segment purchasing behavior.

---

## Repository Structure

```text
Retail-Chain-Sales-Analytics-Platform/
├── Apache_Spark_batch + streaming/   # PySpark batch aggregation & Structured Streaming scripts
├── Cleaned data/                     # Standardized datasets post-ETL validation
├── Data Visualization (POWER BI)/    # Power BI (.pbix) executive dashboard files
├── ETL Pipeline/                     # Python extraction, cleaning, and Snowflake loader modules
├── Raw data/                         # Source retail transactional CSV files
├── Star Schema SQL/                  # DDL scripts for FACT_SALES and Dimension tables
├── Warehouse/                        # Warehouse staging and schema configuration scripts
├── Advanced_sql_analytics.sql        # Window functions, CTEs, YoY growth, and ranking queries
├── Project Presentation.pdf          # Architectural walkthrough and project deck
├── Security_RBAC_Data Masking_ Governance.sql  # RBAC roles and PII masking policies
└── snowflake_optimization.sql        # Clustering keys, caching, and resource monitors
```

---

## Setup & Execution Workflow

### Prerequisites
- Python 3.9+ (`pandas`, `pyspark`, `snowflake-connector-python`)
- Apache Spark 3.x
- Snowflake Account (with `ACCOUNTADMIN` or `SYSADMIN` privileges for initial setup)
- Power BI Desktop

### Step-by-Step Execution
1. **Provision Warehouse & Schema**: Execute the DDL scripts in `Star Schema SQL/` and `Warehouse/` inside your Snowflake worksheet to initialize the database, virtual warehouse, and Star Schema tables.
2. **Apply Security & Optimization**: Run `Security_RBAC_Data Masking_ Governance.sql` and `snowflake_optimization.sql` to configure roles, masking policies, and clustering keys.
3. **Run Python ETL Pipeline**: Execute the ingestion scripts inside `ETL Pipeline/` to validate `Raw data/` and output standardized records to `Cleaned data/`.
4. **Execute Spark Jobs**: Run the batch and structured streaming notebooks/scripts in `Apache_Spark_batch + streaming/` to process aggregations and load curated records into Snowflake.
5. **Run Analytical Queries & BI**: Execute `Advanced_sql_analytics.sql` to verify KPI views, then open the `.pbix` file in `Data Visualization (POWER BI)/` and refresh the Snowflake data source connection.

---

## Author
**Shubhranshu Acharya**
