# Catalog Operations

Manage your Iceberg namespace and table hierarchy.

**Note:** All commands accept a `--profile <name>` flag to select the catalog.

## Listing Resources

### List Namespaces
List top-level namespaces.
```bash
iceberg list
```

### List Tables
List tables within a specific namespace.
```bash
iceberg list my_namespace
```

**JSON Output:**
Use `--json` for machine-readable output.
```bash
iceberg list my_namespace --json
```

## Creating Resources

### Create Namespace
```bash
iceberg create namespace new_analysis_layer
```

### Create Table
Create a table with a simple schema string.
```bash
iceberg create table new_analysis_layer.customer_metrics \
  --schema "customer_id int, total_spend float, last_visit date"
```

## Dropping Resources

### Drop Table
```bash
iceberg drop table new_analysis_layer.customer_metrics
```

### Drop Namespace
Note: Namespace must usually be empty.
```bash
iceberg drop namespace new_analysis_layer
```
