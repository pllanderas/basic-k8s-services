# Configuration Placeholders

This document lists all placeholders that need to be replaced when setting up a new cluster.

## Required Replacements

### Infrastructure
- `<MASTER_PUBLIC_IP>` - Public IP address of the master node
- `<MASTER_INTERNAL_IP>` - Internal/private IP address of the master node
- `<WORKER_INTERNAL_IP>` - Internal/private IP address of the worker node
- `<MASTER_HOSTNAME>` - Hostname for the master node (e.g., `dev-master`)
- `<WORKER_HOSTNAME>` - Hostname for the worker node (e.g., `dev-worker`)

### Credentials
- `<YOUR_EMAIL>` - Your email address for Let's Encrypt notifications
- `<GOOGLE_CLIENT_ID>` - Google OAuth 2.0 Client ID
- `<GOOGLE_CLIENT_SECRET>` - Google OAuth 2.0 Client Secret
- `<HARBOR_ADMIN_PASSWORD>` - Strong password for Harbor admin user
- `<YOUR_EMAIL@gmail.com>` - Your Google email for ArgoCD admin access

### Node Token
- `<NODE_TOKEN>` - K3s node token from master (obtained during installation)

## Files Requiring Updates

### nginx-values.yaml
- `<MASTER_HOSTNAME>`

### cluster-issuer.yaml
- `<YOUR_EMAIL>`

### dex-values.yaml
- `<MASTER_PUBLIC_IP>` (multiple occurrences)
- `<GOOGLE_CLIENT_ID>`
- `<GOOGLE_CLIENT_SECRET>`

### harbor-values.yaml
- `<MASTER_PUBLIC_IP>` (multiple occurrences)
- `<WORKER_HOSTNAME>`
- `<HARBOR_ADMIN_PASSWORD>`

### argocd-ingress.yaml
- `<MASTER_PUBLIC_IP>` (multiple occurrences)

## Example Values

```yaml
# Example for a production setup
MASTER_PUBLIC_IP: 203.0.113.45
MASTER_INTERNAL_IP: 10.20.0.10
WORKER_INTERNAL_IP: 10.20.0.11
MASTER_HOSTNAME: prod-master
WORKER_HOSTNAME: prod-worker
YOUR_EMAIL: admin@example.com
HARBOR_ADMIN_PASSWORD: SuperSecure123!
```

## Quick Replace Command

You can use `sed` to replace all occurrences in all files:

```bash
# Set your variables
export MASTER_PUBLIC_IP="203.0.113.45"
export MASTER_HOSTNAME="prod-master"
export WORKER_HOSTNAME="prod-worker"
export YOUR_EMAIL="admin@example.com"

# Replace in all YAML files
find . -name "*.yaml" -type f -exec sed -i \
  -e "s/<MASTER_PUBLIC_IP>/$MASTER_PUBLIC_IP/g" \
  -e "s/<MASTER_HOSTNAME>/$MASTER_HOSTNAME/g" \
  -e "s/<WORKER_HOSTNAME>/$WORKER_HOSTNAME/g" \
  -e "s/<YOUR_EMAIL>/$YOUR_EMAIL/g" {} +
```

## Verification

After replacing all placeholders, verify the changes:

```bash
# Check for remaining placeholders
grep -r "<.*>" *.yaml

# If no output, all placeholders have been replaced
```
