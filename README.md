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
## Installation and Execution

### 1. Install Ansible

```bash
sudo apt update
sudo apt install ansible -y
```

### 2. Install AWS Collection

```bash
ansible-galaxy collection install amazon.aws
```

### 3. Configure AWS Credentials

Configure your AWS CLI profile:

```bash
aws configure --profile new-aws
```

### 4. Check Dynamic Inventory

```bash
ansible-inventory -i inventory/aws_ec2.yml --graph
```

### 5. Test Server Connectivity

```bash
ansible -i inventory/aws_ec2.yml role_web -m ping
```

### 6. Check Playbook Syntax

```bash
ansible-playbook -i inventory/aws_ec2.yml site.yml --syntax-check
```

### 7. Run Ansible Playbook

```bash
ansible-playbook -i inventory/aws_ec2.yml site.yml --ask-vault-pass
```

Enter your Ansible Vault password when prompted.

### 8. Verify Idempotency

Run the playbook again:

```bash
ansible-playbook -i inventory/aws_ec2.yml site.yml --ask-vault-pass
```

Expected result: `changed=0` on all configured servers.

## Security

- Sensitive variables are encrypted using Ansible Vault.
- SSH private keys and AWS credentials must never be committed to GitHub.
- The deployed secret file uses root-only permissions (`0600`).
- Keep your Vault password private.
