# Iceberg CLI Specification and Implementation Plan

## Overview
This document outlines the specification and plan for `iceberg-cli`, a Python-based command-line tool designed to provide a comprehensive interface for Iceberg REST catalogs. It wraps the `pyiceberg` library and integrates `datafusion` to enable SQL querying capabilities directly from the CLI.

## Goal
To create a unified CLI (`iceberg`) that allows users to:
1.  **Manage Profiles**: Easily create, update, and remove catalog configurations stored in `~/.pyiceberg.yaml`, with support for arbitrary key-value pairs (e.g., for custom S3 endpoints or auth tokens).
2.  **Manage Resources**: Perform standard catalog operations (create/drop/list tables and namespaces) using PyIceberg's functionality.
3.  **Query Data & Metadata**: Execute SQL queries and inspect metadata tables (history, snapshots, etc.) via the CLI.


## Command Specification Matrix

The following matrix details the mapping between the proposed CLI commands and the underlying PyIceberg/DataFusion functionality.

| Functionality Category | Proposed Command Syntax | Underlying Mechanism | Status |
| :--- | :--- | :--- | :--- |
| **Profile Management** | `iceberg profile list` | Reads `~/.pyiceberg.yaml` | [ ] |
| | `iceberg profile add <name> --uri <uri> --set key=value ...` | Updates `~/.pyiceberg.yaml`. Supports flexible config. | [ ] |
| | `iceberg profile get <name>` | Reads `~/.pyiceberg.yaml` | [ ] |
| | `iceberg profile remove <name>` | Updates `~/.pyiceberg.yaml` | [ ] |
| **SQL Querying** | `iceberg query "SELECT * FROM ..."` | `pyiceberg` + `datafusion` | [ ] |
| **Catalog Structure** | `iceberg list [namespace]` | `catalog.list_namespaces()` / `list_tables()` | [ ] |
| | `iceberg create namespace <ns>` | `catalog.create_namespace()` | [ ] |
| | `iceberg drop namespace <ns>` | `catalog.drop_namespace()` | [ ] |
| **Table Management** | `iceberg create table <name> ...` | `catalog.create_table()` | [ ] |
| | `iceberg drop table <table>` | `catalog.drop_table()` | [ ] |
| | `iceberg describe <table>` | `table.schema()` / `table.metadata` | [ ] |
| | `iceberg rename <old> <new>` | `catalog.rename_table()` | [ ] |
| | `iceberg location <table>` | `table.location()` | [ ] |
| | `iceberg properties <table>` | `table.properties` | [ ] |
| **Metadata & Maintenance** | `iceberg schema <table>` | `table.schema()` | [ ] |
| | `iceberg spec <table>` | `table.spec()` | [ ] |
| | `iceberg uuid <table>` | `table.metadata.table_uuid` | [ ] |
| | `iceberg maintenance expire-snapshots <table>` | `table.expire_snapshots()` | [ ] |
| | `iceberg maintenance remove-orphans <table>` | Internal implementation (if API missing) | [ ] |
| **Metadata Inspection** | `iceberg metadata <type> <table>` | Queries metadata tables (snapshots, history, files, manifests, etc.) | [ ] |

## Storage Dependencies
Users interact with various storage layers (S3, GCS, ADLS, etc.). The CLI will rely on `pyiceberg` extras for this.
- To avoid "missing dependency" errors, the installation guide will clearly instruct users to install the necessary extras, e.g., `pip install iceberg-cli[s3fs]` or `pip install iceberg-cli[adlfs]`.
- The CLI packaging (`pyproject.toml`) will expose these same extras effectively proxies to `pyiceberg`'s extras.


## Implementation Plan

### Phase 1: Project Setup & Core Structure
- [ ] Initialize Python project with `poetry` or `pip`.
- [ ] Define dependencies: `pyiceberg[datafusion]`, `click` (or `typer`), `ruamel.yaml`, `rich`.
- [ ] create `iceberg_cli` package structure.

### Phase 2: Profile Management
- [ ] Implement `iceberg_cli/profiles.py` to handle safe reading/writing of YAML configuration.
- [ ] Implement `profile` command group in CLI.

### Phase 3: Catalog & Table Operations
- [ ] Implement `iceberg_cli/catalog.py` wrapper.
- [ ] Implement `list`, `describe`, `create`, `drop` commands for tables and namespaces.
- [ ] Add rich output formatting for lists and schemas.

### Phase 4: DataFusion Integration (Querying)
- [ ] Implement `iceberg_cli/sql.py`.
- [ ] Implement `query` command that:
    1. Loads the PyIceberg table.
    2. Registers it with a DataFusion context.
    3. Executes the user-provided SQL.
    4. Prints results using `rich` tables.

### Phase 5: Packaging & Distribution
- [ ] Configure `pyproject.toml` for PyPI distribution as `iceberg-cli`.
- [ ] Verify entry point `iceberg` works globally.

## Technical Notes
- **Configuration**: Uses `ruamel.yaml` to ensure comments in the user's `~/.pyiceberg.yaml` are preserved during programmatic edits.
- **Output**: Uses `rich` library for beautiful, readable terminal output (tables, JSON highlighting).
- **Engine**: Relies on `pyiceberg` integration with `datafusion` for zero-copy query execution where possible.
