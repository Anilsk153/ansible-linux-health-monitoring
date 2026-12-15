# Centralized Linux Server Health Monitoring

## Project Overview

This project uses Ansible to centrally monitor Linux servers.

## Managed Servers

- CentOS Stream 9
- Rocky Linux 9

## Control Node

- Ubuntu 26.04 LTS
- Ansible Core

## Monitoring Parameters

- Hostname and operating system
- CPU information
- Memory utilization
- Root filesystem utilization
- SSH service status

## Features

- Centralized monitoring using Ansible
- Automated health reports using Jinja2
- Warning and critical alerts
- Historical health reports
- Automated execution using systemd timers

## Execution

Run the following command from the project directory:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/save_health_history.yml

Project maintained using Git and GitHub.
