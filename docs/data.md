# Data Operations

Query, Upload, and Inspect data in your Iceberg tables.

## SQL Querying (DataFusion)

Run fast, read-only SQL queries directly against your Iceberg tables using the embedded DataFusion engine. This does not require Spark or Trino.

**Syntax:**
```bash
iceberg query "SQL_QUERY"
```

**Example:**
```bash
iceberg query "SELECT * FROM star_wars.characters WHERE faction = 'Rebel' LIMIT 5"
```

**JSON Output:**
```bash
iceberg query "SELECT count(*) FROM my_table" --json
```

## File Upload

Upload local files to new or existing Iceberg tables. The CLI uses PyArrow to infer the schema from the file and automatically creates the table if it doesn't exist.

**Supported Formats:** CSV, Parquet, JSON.

**Syntax:**
```bash
iceberg upload <file_path> <table_identifier> [--file-format <fmt>]
```

**Examples:**
```bash
# Upload a CSV (creates table 'sales_data' if missing)
iceberg upload ./data/sales.csv sales_ns.sales_data

# Upload Parquet (forcing format)
iceberg upload ./data/logs.parquet logs_ns.app_logs --file-format parquet
```

## List Files

List the data files associated with the current snapshot of a table.

```bash
iceberg files my_db.my_table
```
