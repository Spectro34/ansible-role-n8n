# 02 - n8n Platform Setup

Deploys the n8n workflow automation platform on an existing Kubernetes cluster.

## Prerequisites

- Kubernetes cluster running (from step 01 or existing)
- `kubectl` configured and working
- SSH access to cluster node

## Manual Steps

1. **Copy example variables:**
   ```bash
   cp extra_vars.yml.example extra_vars.yml
   ```

2. **Edit `extra_vars.yml`:**
   - `n8n_namespace`: Kubernetes namespace (default: `n8n`)
   - `n8n_hostname`: Hostname for n8n ingress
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
   - Add to `/etc/hosts` if using local deployment

## Files

- `extra_vars.yml.example` - Template
- `extra_vars.yml` - Your configuration
- `inventory/hosts.yml` - Kubernetes cluster connection
- `playbooks/deploy-n8n.yml` - Deployment playbook
- `roles/n8n/` - n8n deployment role

## Notes

- n8n is deployed with PostgreSQL for data persistence
- Ingress is configured automatically
- Storage uses local-path provisioner by default


