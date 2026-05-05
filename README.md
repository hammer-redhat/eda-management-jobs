# EDA Management Jobs

Ansible playbook and role for managing Event-Driven Ansible (EDA) controller database maintenance.

## Overview

This repository provides automation for cleaning up EDA controller PostgreSQL databases, removing:
- Audit event records (actions, events, rules)
- Terminated rulebook processes and their associated data

## Structure

This project follows [Red Hat Community of Practice (redhat-cop)](https://github.com/redhat-cop/automation-good-practices) guidelines for Ansible best practices.

```
.
├── ansible.cfg                 # Ansible configuration
├── playbook.yml               # Main playbook (simple role invocation)
├── inventory/                 # Inventory directory
│   ├── hosts.yml             # Inventory hosts file
│   ├── group_vars/           # Group-level variables
│   │   ├── all.yml          # Variables for all hosts
│   │   └── eda_controllers.yml  # Variables for eda_controllers group
│   └── host_vars/            # Host-specific variables
├── roles/
│   └── eda_database_cleanup/ # Database cleanup role
│       ├── README.md         # Role documentation
│       ├── defaults/         # Role default variables
│       ├── meta/             # Role metadata and argument specs
│       └── tasks/            # Role tasks
└── rh-ansible-cop/           # Red Hat CoP best practices skill
```

## Requirements

- Ansible 2.11+
- PostgreSQL database with EDA controller schema
- Required collections:
  - `community.general`
  - `community.postgresql`

Install collections:
```bash
ansible-galaxy collection install community.general community.postgresql
```

## Usage

### Basic Usage

1. Update the inventory file with your EDA controller hosts:
   ```bash
   vim inventory/hosts.yml
   ```

2. Run the playbook:
   ```bash
   ansible-playbook playbook.yml
   ```

### Advanced Usage

Run only audit table cleanup:
```bash
ansible-playbook playbook.yml --tags eda_database_cleanup_audit
```

Run only process cleanup:
```bash
ansible-playbook playbook.yml --tags eda_database_cleanup_processes
```

Limit to specific hosts:
```bash
ansible-playbook playbook.yml --limit eda-controller-01
```

Check mode (dry run):
```bash
ansible-playbook playbook.yml --check
```

### Custom Variables

Override defaults in `inventory/group_vars/eda_controllers.yml`:

```yaml
# Use a different database name
eda_database_cleanup_database: my_eda_db

# Customize audit tables
eda_database_cleanup_audit_tables:
  - core_audit_event_audit_actions
  - core_audit_event
```

## Role Documentation

See [roles/eda_database_cleanup/README.md](roles/eda_database_cleanup/README.md) for detailed role documentation.

## Best Practices

This repository follows Red Hat Community of Practice guidelines:
- ✅ Role variables prefixed with role name (`eda_database_cleanup_*`)
- ✅ Internal variables prefixed with `__`
- ✅ Idempotent tasks with proper change detection
- ✅ Simple playbook (just role invocation)
- ✅ Inventory directory structure with `group_vars/` and `host_vars/`
- ✅ Role-level tags for selective execution
- ✅ Comprehensive documentation
- ✅ Argument validation via `meta/argument_specs.yml`

## License

MIT

## Contributing

Contributions welcome! Please ensure changes follow the [redhat-cop automation good practices](https://redhat-cop.github.io/automation-good-practices/).
