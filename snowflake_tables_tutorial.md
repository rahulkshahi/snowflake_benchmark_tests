# Snowflake Table Types: Hands-On Benchmark Tutorial

A practical guide to understanding all Snowflake table types through a common benchmark dataset. Each section reveals real pros/cons through measurable results.

---

## Prerequisites

- Snowflake account with ACCOUNTADMIN privileges
- Access for a few days (for Time Travel testing)
- Willingness to incur some compute/storage costs

---

## Part 1: Environment Setup

### 1.1 Create Dedicated Resources

```sql
-- Create a dedicated database for testing
CREATE DATABASE IF NOT EXISTS TABLE_BENCHMARK_DB;
USE DATABASE TABLE_BENCHMARK_DB;

-- Create schemas to organize table types
CREATE SCHEMA IF NOT EXISTS permanent_tables;
CREATE SCHEMA IF NOT EXISTS transient_tables;
CREATE SCHEMA IF NOT EXISTS temp_tables;
CREATE SCHEMA IF NOT EXISTS external_tables;
CREATE SCHEMA IF NOT EXISTS dynamic_tables;
CREATE SCHEMA IF NOT EXISTS iceberg_tables;
CREATE SCHEMA IF NOT EXISTS hybrid_tables;

-- Create warehouses of different sizes for benchmark testing
CREATE WAREHOUSE IF NOT EXISTS BENCH_XS WITH WAREHOUSE_SIZE = 'X-SMALL' AUTO_SUSPEND = 60 AUTO_RESUME = TRUE;
CREATE WAREHOUSE IF NOT EXISTS BENCH_S WITH WAREHOUSE_SIZE = 'SMALL' AUTO_SUSPEND = 60 AUTO_RESUME = TRUE;
CREATE WAREHOUSE IF NOT EXISTS BENCH_M WITH WAREHOUSE_SIZE = 'MEDIUM' AUTO_SUSPEND = 60 AUTO_RESUME = TRUE;

USE WAREHOUSE BENCH_XS;
```

### 1.2 Create the Benchmark Dataset Generator

We'll create a common dataset with 10 million rows that we'll use across all table types.

```sql
-- Create a sequence for generating IDs
CREATE OR REPLACE SEQUENCE bench_seq START = 1 INCREMENT = 1;

-- Create a procedure to generate benchmark data
CREATE OR REPLACE PROCEDURE generate_benchmark_data(target_table VARCHAR, row_count NUMBER)
RETURNS VARCHAR
LANGUAGE SQL
AS
$$
BEGIN
    EXECUTE IMMEDIATE '
    INSERT INTO ' || target_table || '
    SELECT 
        SEQ4() AS id,
        UUID_STRING() AS transaction_id,
        DATEADD(day, -UNIFORM(0, 365, RANDOM()), CURRENT_DATE()) AS transaction_date,
        ARRAY_CONSTRUCT(''Electronics'', ''Clothing'', ''Food'', ''Home'', ''Sports'', ''Books'', ''Toys'', ''Auto'')[UNIFORM(0, 7, RANDOM())] AS category,
        ARRAY_CONSTRUCT(''Widget'', ''Gadget'', ''Tool'', ''Device'', ''Item'', ''Product'')[UNIFORM(0, 5, RANDOM())] || '' '' || UNIFORM(1000, 9999, RANDOM())::VARCHAR AS product_name,
        ROUND(UNIFORM(1, 10000, RANDOM()) * 0.01 + 0.99, 2) AS unit_price,
        UNIFORM(1, 100, RANDOM()) AS quantity,
        ARRAY_CONSTRUCT(''US'', ''UK'', ''DE'', ''FR'', ''JP'', ''AU'', ''CA'', ''BR'', ''IN'', ''MX'')[UNIFORM(0, 9, RANDOM())] AS country,
        ARRAY_CONSTRUCT(''Online'', ''Store'', ''Mobile'', ''Partner'')[UNIFORM(0, 3, RANDOM())] AS channel,
        ''Customer_'' || UNIFORM(1, 100000, RANDOM())::VARCHAR AS customer_id,
        OBJECT_CONSTRUCT(
            ''browser'', ARRAY_CONSTRUCT(''Chrome'', ''Firefox'', ''Safari'', ''Edge'')[UNIFORM(0, 3, RANDOM())],
            ''device'', ARRAY_CONSTRUCT(''Desktop'', ''Mobile'', ''Tablet'')[UNIFORM(0, 2, RANDOM())],
            ''campaign_id'', UNIFORM(1, 50, RANDOM())
        ) AS metadata,
        CURRENT_TIMESTAMP() AS created_at
    FROM TABLE(GENERATOR(ROWCOUNT => ' || row_count || '))';
    RETURN 'Generated ' || row_count || ' rows in ' || target_table;
END;
$$;
```

---

## Part 2: Permanent Tables (Standard)

### 2.1 Create and Populate

```sql
USE SCHEMA permanent_tables;

-- Create permanent table with clustering
CREATE OR REPLACE TABLE sales_permanent (
    id NUMBER,
    transaction_id VARCHAR(36),
    transaction_date DATE,
    category VARCHAR(50),
    product_name VARCHAR(100),
    unit_price NUMBER(10,2),
    quantity NUMBER,
    country VARCHAR(10),
    channel VARCHAR(20),
    customer_id VARCHAR(50),
    metadata VARIANT,
    created_at TIMESTAMP_NTZ
)
CLUSTER BY (transaction_date, category);

-- Generate 10M rows (takes 2-5 minutes on X-SMALL)
CALL generate_benchmark_data('permanent_tables.sales_permanent', 10000000);

-- Verify row count
SELECT COUNT(*) AS row_count FROM sales_permanent;
```

### 2.2 Benchmark Queries

```sql
-- Query 1: Full table scan
ALTER SESSION SET USE_CACHED_RESULT = FALSE;
SELECT COUNT(*), SUM(unit_price * quantity) AS total_revenue 
FROM sales_permanent;
-- Note the execution time in Query History

-- Query 2: Filtered aggregation (benefits from clustering)
SELECT 
    category,
    country,
    COUNT(*) AS transactions,
    SUM(unit_price * quantity) AS revenue,
    AVG(quantity) AS avg_quantity
FROM sales_permanent
WHERE transaction_date >= DATEADD(month, -3, CURRENT_DATE())
GROUP BY category, country
ORDER BY revenue DESC;

-- Query 3: Point lookup
SELECT * FROM sales_permanent WHERE id = 5000000;

-- Query 4: Complex join (self-join for comparison)
SELECT 
    a.category,
    COUNT(DISTINCT a.customer_id) AS unique_customers,
    COUNT(*) AS repeat_purchases
FROM sales_permanent a
JOIN sales_permanent b ON a.customer_id = b.customer_id AND a.id != b.id
WHERE a.transaction_date >= DATEADD(month, -1, CURRENT_DATE())
GROUP BY a.category;
```

### 2.3 Examine Storage and Metadata

```sql
-- Check table storage details
SELECT 
    TABLE_NAME,
    ROW_COUNT,
    BYTES / (1024*1024*1024) AS SIZE_GB,
    ACTIVE_BYTES / (1024*1024*1024) AS ACTIVE_GB,
    TIME_TRAVEL_BYTES / (1024*1024*1024) AS TIME_TRAVEL_GB,
    FAILSAFE_BYTES / (1024*1024*1024) AS FAILSAFE_GB,
    CLUSTERING_KEY
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'PERMANENT_TABLES';

-- Check clustering effectiveness
SELECT SYSTEM$CLUSTERING_INFORMATION('sales_permanent');
```

### 2.4 Time Travel Demonstration

```sql
-- Update some records
UPDATE sales_permanent 
SET unit_price = unit_price * 1.1 
WHERE category = 'Electronics' AND transaction_date >= DATEADD(day, -7, CURRENT_DATE());

-- Query data as it was before the update (Time Travel)
SELECT AVG(unit_price) AS avg_price_now FROM sales_permanent WHERE category = 'Electronics';

SELECT AVG(unit_price) AS avg_price_before 
FROM sales_permanent AT(OFFSET => -60) -- 60 seconds ago
WHERE category = 'Electronics';

-- Or use timestamp
SELECT AVG(unit_price) AS avg_price_historical
FROM sales_permanent AT(TIMESTAMP => DATEADD(minute, -5, CURRENT_TIMESTAMP()))
WHERE category = 'Electronics';
```

### 2.5 Permanent Table Summary

| Aspect | Observation |
|--------|-------------|
| **Time Travel** | Up to 90 days (Enterprise) or 1 day (Standard) |
| **Fail-safe** | 7 days additional protection |
| **Storage Cost** | Highest (active + time travel + fail-safe) |
| **Best For** | Production data requiring recovery options |
| **Clustering** | Fully supported |

---

## Part 3: Transient Tables

### 3.1 Create and Populate

```sql
USE SCHEMA transient_tables;

-- Create transient table (note the TRANSIENT keyword)
CREATE OR REPLACE TRANSIENT TABLE sales_transient (
    id NUMBER,
    transaction_id VARCHAR(36),
    transaction_date DATE,
    category VARCHAR(50),
    product_name VARCHAR(100),
    unit_price NUMBER(10,2),
    quantity NUMBER,
    country VARCHAR(10),
    channel VARCHAR(20),
    customer_id VARCHAR(50),
    metadata VARIANT,
    created_at TIMESTAMP_NTZ
)
CLUSTER BY (transaction_date, category)
DATA_RETENTION_TIME_IN_DAYS = 1;  -- Max for transient

-- Generate same 10M rows
CALL generate_benchmark_data('transient_tables.sales_transient', 10000000);
```

### 3.2 Benchmark Queries (Same as Permanent for Comparison)

```sql
ALTER SESSION SET USE_CACHED_RESULT = FALSE;

-- Query 1: Full table scan
SELECT COUNT(*), SUM(unit_price * quantity) AS total_revenue 
FROM sales_transient;

-- Query 2: Filtered aggregation
SELECT 
    category,
    country,
    COUNT(*) AS transactions,
    SUM(unit_price * quantity) AS revenue
FROM sales_transient
WHERE transaction_date >= DATEADD(month, -3, CURRENT_DATE())
GROUP BY category, country
ORDER BY revenue DESC;
```

### 3.3 Compare Storage

```sql
-- Compare permanent vs transient storage
SELECT 
    TABLE_SCHEMA,
    TABLE_NAME,
    ROW_COUNT,
    BYTES / (1024*1024*1024) AS SIZE_GB,
    TIME_TRAVEL_BYTES / (1024*1024*1024) AS TIME_TRAVEL_GB,
    FAILSAFE_BYTES / (1024*1024*1024) AS FAILSAFE_GB,
    (BYTES + TIME_TRAVEL_BYTES + FAILSAFE_BYTES) / (1024*1024*1024) AS TOTAL_STORAGE_GB
FROM TABLE_BENCHMARK_DB.INFORMATION_SCHEMA.TABLES
WHERE TABLE_NAME IN ('SALES_PERMANENT', 'SALES_TRANSIENT')
ORDER BY TABLE_SCHEMA;
```

### 3.4 Transient Table Summary

| Aspect | Observation |
|--------|-------------|
| **Time Travel** | 0-1 day only |
| **Fail-safe** | None (this is the key difference!) |
| **Storage Cost** | ~30-50% less than permanent over time |
| **Best For** | ETL staging, development, data you can recreate |
| **Performance** | Identical to permanent tables |

---

## Part 4: Temporary Tables

### 4.1 Create and Populate

```sql
USE SCHEMA temp_tables;

-- Create temporary table (session-scoped)
CREATE OR REPLACE TEMPORARY TABLE sales_temporary (
    id NUMBER,
    transaction_id VARCHAR(36),
    transaction_date DATE,
    category VARCHAR(50),
    product_name VARCHAR(100),
    unit_price NUMBER(10,2),
    quantity NUMBER,
    country VARCHAR(10),
    channel VARCHAR(20),
    customer_id VARCHAR(50),
    metadata VARIANT,
    created_at TIMESTAMP_NTZ
);

-- Generate 1M rows (smaller for temp table demo)
CALL generate_benchmark_data('temp_tables.sales_temporary', 1000000);

-- Verify it exists
SHOW TABLES LIKE 'sales_temporary' IN SCHEMA temp_tables;
```

### 4.2 Session Scope Demonstration

```sql
-- In current session, table is visible
SELECT COUNT(*) FROM sales_temporary;

-- Note: If you open a NEW worksheet/session and run:
-- SELECT COUNT(*) FROM temp_tables.sales_temporary;
-- You'll get an error: table does not exist
```

### 4.3 Temporary Table Summary

| Aspect | Observation |
|--------|-------------|
| **Scope** | Session only (disappears when session ends) |
| **Time Travel** | 0-1 day |
| **Fail-safe** | None |
| **Visibility** | Only creating session can see it |
| **Best For** | Intermediate calculations, CTEs at scale |
| **Note** | Cannot be cloned or shared |

---

## Part 5: External Tables

### 5.1 Setup External Stage (Using Snowflake Sample Data)

```sql
USE SCHEMA external_tables;

-- First, let's export some data to a stage to simulate external data
CREATE OR REPLACE STAGE benchmark_external_stage;

-- Export permanent table data to stage
COPY INTO @benchmark_external_stage/sales_data/
FROM permanent_tables.sales_permanent
FILE_FORMAT = (TYPE = PARQUET)
MAX_FILE_SIZE = 100000000;

-- List files in stage
LIST @benchmark_external_stage/sales_data/;
```

### 5.2 Create External Table

```sql
-- Create external table pointing to staged data
CREATE OR REPLACE EXTERNAL TABLE sales_external (
    id NUMBER AS (VALUE:id::NUMBER),
    transaction_id VARCHAR AS (VALUE:transaction_id::VARCHAR),
    transaction_date DATE AS (VALUE:transaction_date::DATE),
    category VARCHAR AS (VALUE:category::VARCHAR),
    product_name VARCHAR AS (VALUE:product_name::VARCHAR),
    unit_price NUMBER(10,2) AS (VALUE:unit_price::NUMBER(10,2)),
    quantity NUMBER AS (VALUE:quantity::NUMBER),
    country VARCHAR AS (VALUE:country::VARCHAR),
    channel VARCHAR AS (VALUE:channel::VARCHAR),
    customer_id VARCHAR AS (VALUE:customer_id::VARCHAR),
    metadata VARIANT AS (VALUE:metadata::VARIANT),
    created_at TIMESTAMP_NTZ AS (VALUE:created_at::TIMESTAMP_NTZ)
)
WITH LOCATION = @benchmark_external_stage/sales_data/
FILE_FORMAT = (TYPE = PARQUET)
AUTO_REFRESH = FALSE;

-- Refresh metadata
ALTER EXTERNAL TABLE sales_external REFRESH;
```

### 5.3 Benchmark External Table Performance

```sql
ALTER SESSION SET USE_CACHED_RESULT = FALSE;

-- Query 1: Full scan (MUCH slower than native tables)
SELECT COUNT(*), SUM(unit_price * quantity) AS total_revenue 
FROM sales_external;

-- Query 2: Filtered query
SELECT 
    category,
    COUNT(*) AS transactions,
    SUM(unit_price * quantity) AS revenue
FROM sales_external
WHERE country = 'US'
GROUP BY category;

-- Compare execution time with permanent table
SELECT 
    category,
    COUNT(*) AS transactions,
    SUM(unit_price * quantity) AS revenue
FROM permanent_tables.sales_permanent
WHERE country = 'US'
GROUP BY category;
```

### 5.4 External Table with Partitioning

```sql
-- Export partitioned data
COPY INTO @benchmark_external_stage/sales_partitioned/
FROM (
    SELECT 
        *,
        DATE_TRUNC('month', transaction_date) AS partition_month
    FROM permanent_tables.sales_permanent
)
PARTITION BY (partition_month)
FILE_FORMAT = (TYPE = PARQUET);

-- Create partitioned external table
CREATE OR REPLACE EXTERNAL TABLE sales_external_partitioned (
    partition_month DATE AS TO_DATE(SPLIT_PART(METADATA$FILENAME, '/', 3), 'YYYY-MM'),
    id NUMBER AS (VALUE:id::NUMBER),
    transaction_id VARCHAR AS (VALUE:transaction_id::VARCHAR),
    transaction_date DATE AS (VALUE:transaction_date::DATE),
    category VARCHAR AS (VALUE:category::VARCHAR),
    product_name VARCHAR AS (VALUE:product_name::VARCHAR),
    unit_price NUMBER(10,2) AS (VALUE:unit_price::NUMBER(10,2)),
    quantity NUMBER AS (VALUE:quantity::NUMBER),
    country VARCHAR AS (VALUE:country::VARCHAR)
)
WITH LOCATION = @benchmark_external_stage/sales_partitioned/
FILE_FORMAT = (TYPE = PARQUET)
PARTITION BY (partition_month);

ALTER EXTERNAL TABLE sales_external_partitioned REFRESH;

-- Query with partition pruning (should be faster)
SELECT 
    category,
    SUM(unit_price * quantity) AS revenue
FROM sales_external_partitioned
WHERE partition_month = '2024-01-01'
GROUP BY category;
```

### 5.5 External Table Summary

| Aspect | Observation |
|--------|-------------|
| **Data Location** | Outside Snowflake (S3, Azure Blob, GCS) |
| **Performance** | 2-10x slower than native tables |
| **Storage Cost** | Only metadata in Snowflake; data in your storage |
| **Best For** | Data lake access, rarely queried archives |
| **Limitations** | Read-only, no clustering, no Time Travel |
| **Partitioning** | Critical for acceptable performance |

---

## Part 6: Dynamic Tables

### 6.1 Create Base Tables and Dynamic Table

```sql
USE SCHEMA dynamic_tables;

-- Create source tables
CREATE OR REPLACE TABLE orders (
    order_id NUMBER AUTOINCREMENT,
    customer_id VARCHAR,
    order_date DATE,
    status VARCHAR,
    created_at TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);

CREATE OR REPLACE TABLE order_items (
    item_id NUMBER AUTOINCREMENT,
    order_id NUMBER,
    product_name VARCHAR,
    quantity NUMBER,
    unit_price NUMBER(10,2),
    created_at TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);

-- Insert initial data
INSERT INTO orders (customer_id, order_date, status)
SELECT 
    'CUST_' || UNIFORM(1, 1000, RANDOM()),
    DATEADD(day, -UNIFORM(0, 90, RANDOM()), CURRENT_DATE()),
    ARRAY_CONSTRUCT('pending', 'shipped', 'delivered', 'cancelled')[UNIFORM(0, 3, RANDOM())]
FROM TABLE(GENERATOR(ROWCOUNT => 100000));

INSERT INTO order_items (order_id, product_name, quantity, unit_price)
SELECT
    UNIFORM(1, 100000, RANDOM()),
    'Product_' || UNIFORM(1, 500, RANDOM()),
    UNIFORM(1, 10, RANDOM()),
    ROUND(UNIFORM(10, 500, RANDOM()) + RANDOM(), 2)
FROM TABLE(GENERATOR(ROWCOUNT => 500000));

-- Create dynamic table with automatic refresh
CREATE OR REPLACE DYNAMIC TABLE order_summary
TARGET_LAG = '1 minute'  -- Refresh within 1 minute of source changes
WAREHOUSE = BENCH_XS
AS
SELECT 
    o.customer_id,
    DATE_TRUNC('month', o.order_date) AS order_month,
    o.status,
    COUNT(DISTINCT o.order_id) AS total_orders,
    COUNT(oi.item_id) AS total_items,
    SUM(oi.quantity * oi.unit_price) AS total_revenue,
    AVG(oi.quantity * oi.unit_price) AS avg_order_value
FROM orders o
LEFT JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY o.customer_id, DATE_TRUNC('month', o.order_date), o.status;
```

### 6.2 Monitor Dynamic Table Refresh

```sql
-- Check dynamic table status
SHOW DYNAMIC TABLES LIKE 'order_summary';

-- View refresh history
SELECT * 
FROM TABLE(INFORMATION_SCHEMA.DYNAMIC_TABLE_REFRESH_HISTORY())
WHERE NAME = 'ORDER_SUMMARY'
ORDER BY REFRESH_START_TIME DESC
LIMIT 10;

-- Query the dynamic table
SELECT * FROM order_summary WHERE order_month = DATE_TRUNC('month', CURRENT_DATE());
```

### 6.3 Test Incremental Refresh

```sql
-- Insert new data into source tables
INSERT INTO orders (customer_id, order_date, status)
SELECT 
    'CUST_' || UNIFORM(1, 1000, RANDOM()),
    CURRENT_DATE(),
    'pending'
FROM TABLE(GENERATOR(ROWCOUNT => 1000));

-- Wait 1-2 minutes, then check if dynamic table updated
SELECT 
    COUNT(*) AS orders_today,
    SUM(total_revenue) AS revenue_today
FROM order_summary
WHERE order_month = DATE_TRUNC('month', CURRENT_DATE());

-- Check refresh history again
SELECT 
    NAME,
    REFRESH_START_TIME,
    REFRESH_END_TIME,
    REFRESH_TRIGGER,
    STATE
FROM TABLE(INFORMATION_SCHEMA.DYNAMIC_TABLE_REFRESH_HISTORY())
WHERE NAME = 'ORDER_SUMMARY'
ORDER BY REFRESH_START_TIME DESC
LIMIT 5;
```

### 6.4 Dynamic Table Chain (Downstream Dependencies)

```sql
-- Create a second-level dynamic table
CREATE OR REPLACE DYNAMIC TABLE monthly_customer_metrics
TARGET_LAG = '5 minutes'
WAREHOUSE = BENCH_XS
AS
SELECT 
    order_month,
    COUNT(DISTINCT customer_id) AS unique_customers,
    SUM(total_orders) AS total_orders,
    SUM(total_revenue) AS total_revenue,
    SUM(total_revenue) / NULLIF(SUM(total_orders), 0) AS revenue_per_order
FROM order_summary
WHERE status != 'cancelled'
GROUP BY order_month;

-- Query the downstream table
SELECT * FROM monthly_customer_metrics ORDER BY order_month DESC;
```

### 6.5 Dynamic Table Summary

| Aspect | Observation |
|--------|-------------|
| **Refresh** | Automatic, declarative (no scheduling needed) |
| **Lag Options** | Downstream, 1 minute to any interval |
| **Use Case** | Materialized views that auto-update |
| **Best For** | ETL pipelines, real-time dashboards |
| **Storage** | Like permanent tables (with Time Travel) |
| **Cost** | Compute for refreshes + storage |

---

## Part 7: Iceberg Tables

### 7.1 Setup External Volume (Required for Iceberg)

```sql
USE SCHEMA iceberg_tables;

-- Note: Iceberg tables require an external volume
-- This example uses Snowflake-managed storage for simplicity

-- Create external volume (adjust for your cloud provider)
-- For AWS:
CREATE OR REPLACE EXTERNAL VOLUME iceberg_volume
STORAGE_LOCATIONS = (
    (
        NAME = 'iceberg-storage'
        STORAGE_PROVIDER = 'S3'
        STORAGE_BASE_URL = 's3://your-bucket/iceberg/'
        STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::YOUR_ACCOUNT:role/snowflake-iceberg-role'
    )
);

-- Check volume status
DESCRIBE EXTERNAL VOLUME iceberg_volume;
```

### 7.2 Create Iceberg Table

```sql
-- Create Iceberg table (Snowflake-managed catalog)
CREATE OR REPLACE ICEBERG TABLE sales_iceberg (
    id NUMBER,
    transaction_id VARCHAR(36),
    transaction_date DATE,
    category VARCHAR(50),
    product_name VARCHAR(100),
    unit_price NUMBER(10,2),
    quantity NUMBER,
    country VARCHAR(10),
    channel VARCHAR(20),
    customer_id VARCHAR(50),
    metadata VARIANT,
    created_at TIMESTAMP_NTZ
)
CATALOG = 'SNOWFLAKE'
EXTERNAL_VOLUME = 'iceberg_volume'
BASE_LOCATION = 'sales_iceberg/';

-- Insert data (note: generator doesn't work directly with Iceberg)
INSERT INTO sales_iceberg
SELECT * FROM permanent_tables.sales_permanent LIMIT 1000000;
```

### 7.3 Benchmark Iceberg Performance

```sql
ALTER SESSION SET USE_CACHED_RESULT = FALSE;

-- Query 1: Full scan
SELECT COUNT(*), SUM(unit_price * quantity) AS total_revenue 
FROM sales_iceberg;

-- Query 2: Filtered aggregation
SELECT 
    category,
    COUNT(*) AS transactions,
    SUM(unit_price * quantity) AS revenue
FROM sales_iceberg
WHERE country = 'US'
GROUP BY category;
```

### 7.4 Iceberg Interoperability Demo

```sql
-- View Iceberg metadata
SELECT 
    SYSTEM$GET_ICEBERG_TABLE_INFORMATION('sales_iceberg') AS iceberg_info;

-- The Parquet files can be read by Spark, Trino, etc.
-- List the actual data files
SELECT * 
FROM TABLE(
    INFER_SCHEMA(
        LOCATION => '@iceberg_volume/sales_iceberg/data/',
        FILE_FORMAT => 'PARQUET'
    )
);
```

### 7.5 Iceberg Table Summary

| Aspect | Observation |
|--------|-------------|
| **Format** | Open Apache Iceberg format |
| **Interoperability** | Readable by Spark, Trino, Flink, etc. |
| **Performance** | ~10-20% slower than native tables |
| **Storage** | External (your cloud storage) |
| **Best For** | Multi-engine architectures, avoiding vendor lock-in |
| **Limitations** | No clustering, some feature gaps vs native |

---

## Part 8: Hybrid Tables

### 8.1 Create Hybrid Table

```sql
USE SCHEMA hybrid_tables;

-- Hybrid tables require primary key and are optimized for OLTP
CREATE OR REPLACE HYBRID TABLE customer_accounts (
    account_id NUMBER PRIMARY KEY,
    customer_name VARCHAR(100),
    email VARCHAR(200) UNIQUE,
    balance NUMBER(15,2),
    status VARCHAR(20),
    last_transaction_date TIMESTAMP_NTZ,
    created_at TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP(),
    updated_at TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP(),
    INDEX idx_status (status),
    INDEX idx_last_txn (last_transaction_date)
);

-- Insert data row by row (simulating OLTP workload)
INSERT INTO customer_accounts (account_id, customer_name, email, balance, status, last_transaction_date)
SELECT 
    SEQ4() + 1,
    'Customer ' || (SEQ4() + 1),
    'customer' || (SEQ4() + 1) || '@example.com',
    ROUND(UNIFORM(100, 100000, RANDOM()) * 0.01, 2),
    ARRAY_CONSTRUCT('active', 'inactive', 'pending')[UNIFORM(0, 2, RANDOM())],
    DATEADD(hour, -UNIFORM(0, 720, RANDOM()), CURRENT_TIMESTAMP())
FROM TABLE(GENERATOR(ROWCOUNT => 100000));
```

### 8.2 OLTP-Style Operations (Point Lookups & Updates)

```sql
ALTER SESSION SET USE_CACHED_RESULT = FALSE;

-- Point lookup by primary key (should be very fast)
SELECT * FROM customer_accounts WHERE account_id = 50000;

-- Point lookup by index
SELECT * FROM customer_accounts WHERE email = 'customer50000@example.com';

-- Single row update (OLTP pattern)
UPDATE customer_accounts 
SET balance = balance + 100.00, 
    updated_at = CURRENT_TIMESTAMP()
WHERE account_id = 50000;

-- Batch of individual updates (simulating concurrent OLTP)
BEGIN
    UPDATE customer_accounts SET balance = balance - 50 WHERE account_id = 1;
    UPDATE customer_accounts SET balance = balance + 50 WHERE account_id = 2;
    UPDATE customer_accounts SET balance = balance - 25 WHERE account_id = 3;
    UPDATE customer_accounts SET balance = balance + 25 WHERE account_id = 4;
END;
```

### 8.3 Compare Hybrid vs Regular Table for OLTP

```sql
-- Create equivalent permanent table for comparison
CREATE OR REPLACE TABLE customer_accounts_regular (
    account_id NUMBER,
    customer_name VARCHAR(100),
    email VARCHAR(200),
    balance NUMBER(15,2),
    status VARCHAR(20),
    last_transaction_date TIMESTAMP_NTZ,
    created_at TIMESTAMP_NTZ,
    updated_at TIMESTAMP_NTZ
);

INSERT INTO customer_accounts_regular
SELECT * FROM customer_accounts;

-- Benchmark: Point lookup on hybrid
SELECT * FROM customer_accounts WHERE account_id = 75000;
-- Note execution time

-- Benchmark: Point lookup on regular (no index)
SELECT * FROM customer_accounts_regular WHERE account_id = 75000;
-- Note execution time - should be slower
```

### 8.4 Hybrid Table Summary

| Aspect | Observation |
|--------|-------------|
| **Storage Engine** | Row-based (vs columnar for others) |
| **Primary Key** | Required, enforced |
| **Secondary Indexes** | Supported |
| **Point Lookups** | Sub-millisecond |
| **Best For** | OLTP workloads, operational apps |
| **Limitations** | Less efficient for analytics, no Time Travel |
| **Unique Feature** | Real ACID transactions at row level |

---

## Part 9: Comprehensive Benchmark Comparison

### 9.1 Create Unified Benchmark Script

```sql
-- Create results table
CREATE OR REPLACE TABLE benchmark_results (
    test_id NUMBER AUTOINCREMENT,
    table_type VARCHAR,
    test_name VARCHAR,
    row_count NUMBER,
    execution_time_ms NUMBER,
    bytes_scanned NUMBER,
    partitions_scanned NUMBER,
    warehouse_size VARCHAR,
    test_timestamp TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);

-- Function to capture query stats
-- Run each benchmark manually and insert results
```

### 9.2 Run Comparative Benchmarks

```sql
USE WAREHOUSE BENCH_S;  -- Use consistent warehouse
ALTER SESSION SET USE_CACHED_RESULT = FALSE;

-- Test 1: Full Table Scan Aggregation
-- Run each query and note stats from Query History

-- Permanent
SELECT 'Full Scan', COUNT(*), SUM(unit_price * quantity) 
FROM permanent_tables.sales_permanent;

-- Transient  
SELECT 'Full Scan', COUNT(*), SUM(unit_price * quantity)
FROM transient_tables.sales_transient;

-- External
SELECT 'Full Scan', COUNT(*), SUM(unit_price * quantity)
FROM external_tables.sales_external;

-- Test 2: Filtered Aggregation (3-month window)
-- Permanent
SELECT category, SUM(unit_price * quantity) AS revenue
FROM permanent_tables.sales_permanent
WHERE transaction_date >= DATEADD(month, -3, CURRENT_DATE())
GROUP BY category;

-- Repeat for each table type...
```

### 9.3 Query History Analysis

```sql
-- Analyze recent query performance by table
SELECT 
    QUERY_TEXT,
    TOTAL_ELAPSED_TIME / 1000 AS elapsed_seconds,
    BYTES_SCANNED / (1024*1024) AS mb_scanned,
    ROWS_PRODUCED,
    PARTITIONS_SCANNED,
    PARTITIONS_TOTAL,
    WAREHOUSE_SIZE
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY())
WHERE QUERY_TEXT ILIKE '%sales_%'
    AND QUERY_TYPE = 'SELECT'
    AND START_TIME >= DATEADD(hour, -2, CURRENT_TIMESTAMP())
ORDER BY START_TIME DESC;
```

---

## Part 10: Storage Cost Comparison

### 10.1 Analyze Storage by Table Type

```sql
-- Comprehensive storage analysis
SELECT 
    TABLE_CATALOG,
    TABLE_SCHEMA,
    TABLE_NAME,
    TABLE_TYPE,
    ROW_COUNT,
    BYTES / POWER(1024, 3) AS active_storage_gb,
    TIME_TRAVEL_BYTES / POWER(1024, 3) AS time_travel_gb,
    FAILSAFE_BYTES / POWER(1024, 3) AS failsafe_gb,
    (BYTES + COALESCE(TIME_TRAVEL_BYTES, 0) + COALESCE(FAILSAFE_BYTES, 0)) / POWER(1024, 3) AS total_storage_gb,
    CLUSTERING_KEY,
    CASE 
        WHEN TABLE_TYPE = 'EXTERNAL TABLE' THEN 'Metadata only in Snowflake'
        WHEN IS_TRANSIENT = 'YES' THEN 'No Fail-safe'
        ELSE 'Full protection'
    END AS storage_note
FROM TABLE_BENCHMARK_DB.INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA NOT IN ('INFORMATION_SCHEMA')
    AND TABLE_TYPE IN ('BASE TABLE', 'EXTERNAL TABLE', 'DYNAMIC TABLE')
ORDER BY total_storage_gb DESC;
```

### 10.2 Cost Projection (30-day estimate)

```sql
-- Estimate monthly storage cost (assuming $23/TB compressed)
WITH storage_summary AS (
    SELECT 
        TABLE_TYPE,
        COUNT(*) AS table_count,
        SUM(BYTES) / POWER(1024, 4) AS active_tb,
        SUM(TIME_TRAVEL_BYTES) / POWER(1024, 4) AS tt_tb,
        SUM(FAILSAFE_BYTES) / POWER(1024, 4) AS fs_tb
    FROM TABLE_BENCHMARK_DB.INFORMATION_SCHEMA.TABLES
    WHERE TABLE_SCHEMA NOT IN ('INFORMATION_SCHEMA')
    GROUP BY TABLE_TYPE
)
SELECT 
    TABLE_TYPE,
    table_count,
    ROUND(active_tb, 4) AS active_tb,
    ROUND(tt_tb, 4) AS time_travel_tb,
    ROUND(fs_tb, 4) AS failsafe_tb,
    ROUND((active_tb + tt_tb + fs_tb) * 23, 2) AS estimated_monthly_cost_usd
FROM storage_summary;
```

---

## Part 11: Final Summary Matrix

| Table Type | Time Travel | Fail-safe | Performance | Storage Cost | Best Use Case |
|------------|-------------|-----------|-------------|--------------|---------------|
| **Permanent** | 0-90 days | 7 days | Excellent | Highest | Production data |
| **Transient** | 0-1 day | None | Excellent | ~30% less | ETL staging, dev |
| **Temporary** | 0-1 day | None | Excellent | Lowest | Session calculations |
| **External** | None | None | 2-10x slower | Metadata only | Data lake, archives |
| **Dynamic** | Inherited | Inherited | Good | Standard | Auto-updating pipelines |
| **Iceberg** | Limited | None | ~10-20% slower | External | Multi-engine access |
| **Hybrid** | None | None | Best for OLTP | Standard | Operational apps |

---

## Part 12: Cleanup

```sql
-- When done testing, clean up to avoid ongoing storage costs

-- Drop database (removes all tables and schemas)
DROP DATABASE IF EXISTS TABLE_BENCHMARK_DB;

-- Drop warehouses
DROP WAREHOUSE IF EXISTS BENCH_XS;
DROP WAREHOUSE IF EXISTS BENCH_S;
DROP WAREHOUSE IF EXISTS BENCH_M;

-- Drop external volume if created
DROP EXTERNAL VOLUME IF EXISTS iceberg_volume;
```

---

## Key Takeaways

1. **Permanent vs Transient**: Use transient for any data you can recreate; saves ~30% on storage over time
2. **Temporary Tables**: Perfect for complex CTEs at scale; disappear automatically
3. **External Tables**: Only for data lake access; always partition for acceptable performance
4. **Dynamic Tables**: Game-changer for ETL; declarative pipelines with automatic refresh
5. **Iceberg Tables**: Choose when multi-engine access is required; accept slight performance trade-off
6. **Hybrid Tables**: Only for OLTP workloads; don't use for analytics

Run these benchmarks on your own data patterns to make informed decisions!
