# n8n Platform Deployment

Ansible automation for deploying the n8n workflow automation platform on Kubernetes.

## Overview

This Ansible role deploys n8n with PostgreSQL database on a Kubernetes cluster, including:
- n8n deployment with persistent storage
- PostgreSQL database for data persistence
- Ingress configuration for HTTPS access
- Resource limits and health checks

## Prerequisites

- Kubernetes cluster running
- `kubectl` configured and working
- SSH access to cluster node (or run from cluster node)
- Ansible 2.14+
- Ingress controller (nginx recommended)
- Storage class available (local-path or other)

## Quick Start

1. **Copy example variables:**
   ```bash
   cp extra_vars.yml.example extra_vars.yml
   ```

2. **Edit `extra_vars.yml`:**
   - `n8n_namespace`: Kubernetes namespace (default: `n8n`)
   - `n8n_hostname`: Hostname for n8n ingress (e.g., `n8n.example.com`)
   - `n8n_postgresql_password`: Strong password for database

3. **Configure inventory (`inventory/hosts.yml`):**
   ```yaml
   all:
     children:
       kubernetes:
         hosts:
           k8s-cluster:
             ansible_host: 192.168.122.100
             ansible_user: ai
             ansible_ssh_private_key_file: ~/.ssh/id_ed25519
   ```

4. **Install Ansible collections:**
   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

5. **Deploy n8n:**
   ```bash
   ansible-playbook -i inventory/hosts.yml playbooks/deploy-n8n.yml -e @extra_vars.yml
   ```

6. **Wait for deployment** (~5-10 minutes)

7. **Access n8n:**
   - URL: `https://<n8n_hostname>`
   - Add to `/etc/hosts` if using local deployment without DNS

## Configuration

### Required Variables

- `n8n_namespace`: Kubernetes namespace where n8n will be deployed
- `n8n_hostname`: Hostname for n8n ingress (must be valid DNS or in /etc/hosts)
- `n8n_postgresql_password`: Strong password for PostgreSQL database

### Optional Variables

See `extra_vars.yml.example` for all available configuration options including:
- Image configuration
- Replica count
- Storage settings
- Resource limits
- Ingress settings

## Files Structure

```
n8n-platform/
├── README.md                    # This file
├── extra_vars.yml.example       # Configuration template
├── requirements.yml             # Ansible collection requirements
├── inventory/
│   └── hosts.yml               # Kubernetes cluster inventory
├── playbooks/
│   └── deploy-n8n.yml          # Main deployment playbook
└── roles/
    └── n8n/                     # n8n deployment role
        ├── defaults/
        │   └── main.yml        # Default variables
        ├── meta/
        │   └── main.yml        # Role metadata
        └── tasks/
            ├── main.yml        # Main task file
            ├── present.yml     # Deployment tasks
            ├── absent.yml      # Removal tasks
            ├── postgresql.yml  # PostgreSQL deployment
            └── postgresql_absent.yml  # PostgreSQL removal
```

## Usage

### Deploy n8n

```bash
ansible-playbook -i inventory/hosts.yml playbooks/deploy-n8n.yml -e @extra_vars.yml
```

### Remove n8n

```bash
ansible-playbook -i inventory/hosts.yml playbooks/deploy-n8n.yml \
  -e @extra_vars.yml \
  -e n8n_state=absent
```

## Verification

After deployment, verify the installation:

```bash
# Check deployments
kubectl get deployments -n n8n

# Check pods
kubectl get pods -n n8n

# Check services
kubectl get svc -n n8n

# Check ingress
kubectl get ingress -n n8n

# Check pod logs
kubectl logs -n n8n -l app=n8n
```

## Notes

- n8n is deployed with PostgreSQL for data persistence
- Ingress is configured automatically with TLS
- Storage uses the default storage class (configure via `n8n_storage.storage_class`)
- The playbook is idempotent and can be run multiple times safely
- Sensitive values should be encrypted using Ansible Vault

## Troubleshooting

### Pod not starting

```bash
kubectl describe pod -n n8n -l app=n8n
kubectl logs -n n8n -l app=n8n
```

### Database connection issues

```bash
kubectl logs -n n8n -l app=postgresql
kubectl exec -it -n n8n deployment/postgresql -- psql -U n8n -d n8n
```

### Ingress not working

```bash
kubectl get ingress -n n8n
kubectl describe ingress -n n8n
# Verify DNS or /etc/hosts entry
```

## License

This Ansible role is provided as-is for deploying n8n on Kubernetes.
