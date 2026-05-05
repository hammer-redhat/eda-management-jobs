# eda_database_cleanup

Cleans up Event-Driven Ansible (EDA) controller database by removing audit event records and non-running rulebook process data.

## Purpose

This role performs database maintenance operations on an EDA controller PostgreSQL database to:
- Remove audit event records (audit actions, events, rules)
- Clean up terminated rulebook processes and their associated data (activation instances, logs, queue entries)

## Requirements

- Ansible 2.11 or higher
- PostgreSQL database with EDA controller schema
- Collections:
  - `community.general` (for `postgresql_query` module)
  - `community.postgresql` (for `postgresql_query` module)

## Role Variables

### Required Variables

None. All variables have sensible defaults.

### Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `eda_database_cleanup_database` | `eda_controller` | Name of the PostgreSQL database containing EDA controller data |
| `eda_database_cleanup_audit_tables` | See below | List of audit tables to clean up (in order) |

**Default audit tables:**
```yaml
eda_database_cleanup_audit_tables:
  - core_audit_event_audit_actions
  - core_audit_event
  - core_audit_action
  - core_audit_rule
```

## Capabilities

- **Idempotent**: Yes. The role reports changes only when rows are actually deleted.
- **Check Mode**: Partial. PostgreSQL queries support check mode, but will not show accurate change predictions.
- **Tags**:
  - `eda_database_cleanup`: All cleanup tasks
  - `eda_database_cleanup_audit`: Only audit table cleanup
  - `eda_database_cleanup_processes`: Only rulebook process cleanup

## Dependencies

None.

## Example Playbooks

### Basic usage

```yaml
---
- name: Clean up EDA database
  hosts: eda_controllers
  become: true
  roles:
    - eda_database_cleanup
```

### Custom database name

```yaml
---
- name: Clean up custom EDA database
  hosts: eda_controllers
  become: true
  roles:
    - role: eda_database_cleanup
      vars:
        eda_database_cleanup_database: my_eda_db
```

### Clean only audit tables

```yaml
---
- name: Clean up EDA audit tables only
  hosts: eda_controllers
  become: true
  roles:
    - role: eda_database_cleanup
  tags:
    - eda_database_cleanup_audit
```

### FQCN usage (collection)

```yaml
---
- name: Clean up EDA database
  hosts: eda_controllers
  become: true
  roles:
    - role: your_namespace.your_collection.eda_database_cleanup
```

## Cleanup Operations

The role performs the following operations in order:

1. **Audit table cleanup**: Deletes all records from audit tables (respects foreign key order)
2. **Activation instance cleanup**: Removes activation instance job instances for non-running processes
3. **Process log cleanup**: Removes logs for non-running rulebook processes
4. **Queue cleanup**: Removes queue entries for non-running processes
5. **Process cleanup**: Removes rulebook process records with status other than 'running'

## Rollback

This role performs DELETE operations with no built-in rollback mechanism. Ensure you have:
- Database backups before running
- Appropriate retention policies for audit data
- Understanding that deleted data cannot be recovered

## Notes

- The role preserves running rulebook processes and their associated data
- Audit tables are cleaned completely (all records removed)
- Tasks report accurate change status based on rows affected
- Variable names follow the pattern `eda_database_cleanup_*` as per redhat-cop guidelines

## License

MIT

## Author Information

Created for EDA controller database maintenance.
