# AWS EC2 Configuration Automation Using Ansible

## Project Overview

This project automates the configuration of multiple AWS EC2 Ubuntu servers using Ansible.

It uses dynamic AWS inventory to discover running EC2 instances and Ansible roles to install common packages, deploy Nginx, and configure a custom website.

Ansible Vault is used to encrypt sensitive variables and securely deploy a project secret.

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Ansible
- Ansible Vault
- YAML
- Nginx
- AWS CLI
- WSL Ubuntu

## Key Features

- Dynamic AWS EC2 inventory
- Automated server configuration
- Reusable Ansible roles
- Nginx installation and service management
- Custom website deployment
- Encrypted secrets using Ansible Vault
- Secure file permissions
- Idempotent automation

## Project Structure

```text
ansible-aws-project/
├── ansible.cfg
├── inventory/
│   └── aws_ec2.yml
├── group_vars/
│   └── role_web/
│       └── vault.yml
├── roles/
│   ├── common/
│   └── web/
├── site.yml
└── README.md
```
