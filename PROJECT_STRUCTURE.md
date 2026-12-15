# Project Directory Structure

```text
ansible/
├── inventory/
│   ├── hosts.ini
│   └── hosts.ini.example
├── playbooks/
├── templates/
├── reports/
├── logs/
├── group_vars/
└── roles/
```

## Description

- inventory: Managed server definitions.
- playbooks: Ansible automation tasks.
- templates: Jinja2 report templates.
- reports: Generated health reports.
- logs: Monitoring and alert logs.
- group_vars: Group-level variables.
- roles: Reusable Ansible roles.
