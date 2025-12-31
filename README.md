# Iceberg CLI

A powerful, unified command-line interface for Apache Iceberg REST catalogs. This tool extends the capabilities of the [PyIceberg](https://py.iceberg.apache.org/) library by adding profile management, DataFusion-powered SQL querying, and comprehensive catalog administrative commands.

## Installation

Install directly from PyPI:

```bash
pip install iceberg-cli
```

### Storage Extras

To interact with catalogs backed by specific storage systems, install the appropriate extras:

```bash
pip install "iceberg-cli[s3]"   # AWS S3
pip install "iceberg-cli[adls]" # Azure Data Lake
pip install "iceberg-cli[gcs]"  # Google Cloud Storage
pip install "iceberg-cli[all]"  # Install all supported storage backends
```

## Feature Matrix

This CLI mixes direct PyIceberg SDK usage with custom implementations to provide a seamless experience.

| Command | Description | Implementation Details |
| :--- | :--- | :--- |
| `iceberg profile ...` | Manage local configuration (`~/.pyiceberg.yaml`) | **Custom Implementation** (Preserves comments/formatting) |
| `iceberg query` | Run SQL queries on Iceberg tables | **Custom Implementation** (Uses embedded DataFusion engine) |
| `iceberg list` | List namespaces and tables | SDK Wrapper (`pyiceberg.catalog`) |
| `iceberg describe` | Show table schema and partition spec | SDK Wrapper (`pyiceberg.table`) |
| `iceberg create table` | Create tables with schema parsing | SDK Wrapper + **Custom Schema Parser** |
| `iceberg drop` | Drop namespaces and tables | SDK Wrapper |
| `iceberg maintenance` | expire-snapshots, etc. | SDK Wrapper |

## Usage Guide

### 1. Profile Management

Manage your catalog connections. Configuration is stored in `~/.pyiceberg.yaml`.

#### Commands

- `iceberg profile list`: View all configured profiles.
- `iceberg profile add <name> --uri <uri> ...`: Create or overwrite a profile.
- `iceberg profile update <name> ...`: Partially update a profile.
- `iceberg profile rename <old> <new>`: Rename a profile.
- `iceberg profile remove <name>`: Delete a profile.

#### Examples: Connecting to a Catalog

**Scenario A: Using an OAuth Token (e.g., Dremio Cloud)**

```bash
iceberg profile add dremio \
  --uri https://catalog.dremio.cloud/api/iceberg \
  --set token=eyJ0eXAi... \
  --set warehouse=my-warehouse-id \
  --set type=rest
```

**Scenario B: Using Client Credentials (e.g., Tabular, Polaris)**

```bash
iceberg profile add polaris \
  --uri https://my-polaris-catalog/api \
  --set credential=client-id:client-secret \
  --set warehouse=warehouse_name \
  --set scope=princpal_role:my-role
```

### 2. Catalog Operations

Interact with namespaces and tables. Optional `--profile` flag serves to select which catalog to use (defaults to creating/reading `~/.pyiceberg.yaml`).

**Listing Resources:**

```bash
# List top-level namespaces
iceberg list

# List tables in a namespace
iceberg list my_namespace
```

**Creating Resources:**

```bash
# Create a namespace
iceberg create namespace new_analysis_layer

# Create a table (Custom syntax allows simple schema strings)
iceberg create table new_analysis_layer.customer_metrics \
  --schema "customer_id int, total_spend float, last_visit date"
```

**Dropping Resources:**

```bash
iceberg drop table new_analysis_layer.customer_metrics
iceberg drop namespace new_analysis_layer
```

### 3. SQL Querying with DataFusion

Run fast, read-only SQL queries directly against your Iceberg tables without spinning up a full engine like Spark.

```bash
iceberg query "SELECT * FROM star_wars.characters WHERE faction = 'Rebel' LIMIT 5"
```

### 4. Maintenance & Metadata

**Expire Snapshots:**

```bash
# Keep only the last 5 snapshots
iceberg maintenance expire-snapshots my_db.my_table --retain-last 5
```

**Inspect Metadata:**

```bash
# View table history
iceberg metadata history my_db.my_table

# View snapshot log
iceberg metadata snapshots my_db.my_table
```

## Built-in Help

For a quick reference of these commands directly in your terminal, run:

```bash
iceberg docs
```
