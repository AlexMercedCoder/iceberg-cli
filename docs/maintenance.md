# Maintenance & Metadata

Inspect table details and perform maintenance tasks.

## Describe Table
Show schema, partition spec, table properties, and current snapshot summary.

```bash
iceberg describe my_db.my_table
```

## Inspect Metadata
View internal metadata tables.

**History:**
View snapshot history (timestamp, snapshot_id).
```bash
iceberg metadata history my_db.my_table
```

**Snapshots:**
View detailed snapshot log (manifest lists, etc.).
```bash
iceberg metadata snapshots my_db.my_table
```

## Expire Snapshots
Remove old snapshots to clean up metadata and free space (if configured).

```bash
# Keep only the last 5 snapshots
iceberg maintenance expire-snapshots my_db.my_table --retain-last 5
```
