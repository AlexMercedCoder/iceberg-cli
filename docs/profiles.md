# Profile Management

The `iceberg` CLI manages connections to varied Iceberg REST catalogs using profiles stored in `~/.pyiceberg.yaml`.

## Commands

### List Profiles
View all configured profiles.
```bash
iceberg profile list
```

### Add/Update Profile
Create or update a profile. You can set arbitrary configuration keys supported by PyIceberg.

**Syntax:**
```bash
iceberg profile add <name> --uri <uri> [--set key=value]...
```

**Examples:**

*OAuth Token (e.g., Dremio Cloud):*
```bash
iceberg profile add dremio \
  --uri https://catalog.dremio.cloud/api/iceberg \
  --set token=eyJ0eXAi... \
  --set warehouse=my-warehouse-id \
  --set type=rest
```

*Client Credentials (e.g., Polaris):*
```bash
iceberg profile add polaris \
  --uri https://my-polaris-catalog/api \
  --set credential=client-id:client-secret \
  --set warehouse=warehouse_name \
  --set scope=princpal_role:my-role
```

### Rename Profile
Safely rename a profile without losing configuration.
```bash
iceberg profile rename old_name new_name
```

### Remove Profile
Delete a profile from configuration.
```bash
iceberg profile remove profile_name
```
