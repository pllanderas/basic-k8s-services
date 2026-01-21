# Kubernetes Platform Infrastructure Setup Guide

This guide provides step-by-step instructions to set up a complete Kubernetes platform engineering stack from scratch.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Infrastructure Overview](#infrastructure-overview)
3. [OS & Network Configuration](#os--network-configuration)
4. [K3s Cluster Installation](#k3s-cluster-installation)
5. [NGINX Ingress Controller](#nginx-ingress-controller)
6. [Cert-Manager (SSL/TLS)](#cert-manager-ssltls)
7. [Dex (Identity Provider)](#dex-identity-provider)
8. [Harbor (Container Registry)](#harbor-container-registry)
9. [ArgoCD (GitOps)](#argocd-gitops)
10. [Verification](#verification)

---

## Prerequisites

### Infrastructure Requirements

- **Master Node**: 2 vCPU, 4GB RAM, Public IP
- **Worker Node**: 4 vCPU, 8GB RAM, Internal Network Only
- **Operating System**: Ubuntu 22.04 LTS
- **Google OAuth Credentials**: For Dex SSO integration

### DNS Strategy

This setup uses **nip.io** for automatic DNS resolution:
- Format: `https://<service>.<PUBLIC_IP>.nip.io`
- Example: `https://argocd.193.146.210.202.nip.io`

---

## Infrastructure Overview

**Stack Components:**
- **K3s**: Lightweight Kubernetes distribution
- **NGINX Ingress**: Traffic routing with SSL termination
- **Cert-Manager**: Automated Let's Encrypt SSL certificates
- **Dex**: OpenID Connect provider for Google SSO
- **Harbor**: Container image registry with vulnerability scanning
- **ArgoCD**: GitOps continuous delivery

**Architecture:**
```
Internet → Master Node (Public IP) → NGINX Ingress → Services
                ↓
         Worker Node (Private)
```

---

## OS & Network Configuration

### Step 1: Update System (Both Nodes)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git unzip nano open-iscsi
```

### Step 2: Fix Asymmetric Routing (Critical for OpenStack)

Edit Netplan configuration:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Add route-metric overrides:

```yaml
network:
    version: 2
    ethernets:
        ens3: # PUBLIC INTERFACE
            dhcp4: true
            dhcp4-overrides:
                route-metric: 100
        ens4: # PRIVATE INTERFACE
            dhcp4: true
            dhcp4-overrides:
                route-metric: 200
```

Apply changes:

```bash
sudo netplan apply
```

### Step 3: Configure Hostnames

**Master Node:**
```bash
sudo hostnamectl set-hostname <MASTER_HOSTNAME>
```

**Worker Node:**
```bash
sudo hostnamectl set-hostname <WORKER_HOSTNAME>
```

### Step 4: Update /etc/hosts (Both Nodes)

```bash
sudo nano /etc/hosts
```

Add:
```
<MASTER_INTERNAL_IP>  <MASTER_HOSTNAME>
<WORKER_INTERNAL_IP>  <WORKER_HOSTNAME>
```

---

## K3s Cluster Installation

### Step 5: Install K3s Master

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --tls-san <MASTER_PUBLIC_IP> --disable traefik" sh -

# Allow workloads on master node
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

### Step 6: Get Node Token

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Copy the token for worker installation.

### Step 7: Install K3s Worker

On the worker node:

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<MASTER_INTERNAL_IP>:6443 K3S_TOKEN=<NODE_TOKEN> sh -
```

### Step 8: Configure kubectl (Master Node)

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
chmod 600 ~/.kube/config

# Add alias
echo 'alias k=kubectl' >> ~/.bashrc
source ~/.bashrc
```

### Step 9: Verify Cluster

```bash
kubectl get nodes
```

Expected output:
```
NAME            STATUS   ROLES                  AGE   VERSION
<MASTER_NAME>   Ready    control-plane,master   1m    v1.28.x+k3s1
<WORKER_NAME>   Ready    <none>                 1m    v1.28.x+k3s1
```

---

## NGINX Ingress Controller

### Step 10: Create NGINX Values File

Create `nginx-values.yaml` (see template file in this directory).

### Step 11: Install NGINX Ingress

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  -f nginx-values.yaml
```

### Step 12: Verify Installation

```bash
kubectl get pods -n ingress-nginx
```

Wait until the pod is `Running`.

---

## Cert-Manager (SSL/TLS)

### Step 13: Install Cert-Manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```

### Step 14: Create Cluster Issuer

Apply `cluster-issuer.yaml` (see template file in this directory):

```bash
kubectl apply -f cluster-issuer.yaml
```

---

## Dex (Identity Provider)

### Step 15: Create Google OAuth Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Navigate to **APIs & Services → Credentials**
3. Create **OAuth 2.0 Client ID**
4. Add authorized redirect URI: `https://auth.<MASTER_PUBLIC_IP>.nip.io/callback`
5. Save **Client ID** and **Client Secret**

### Step 16: Create Dex Values File

Edit `dex-values.yaml` (see template file in this directory) with your Google OAuth credentials.

### Step 17: Install Dex

```bash
helm repo add dex https://charts.dexidp.io
helm repo update

helm upgrade --install dex dex/dex \
  --namespace auth \
  --create-namespace \
  -f dex-values.yaml
```

### Step 18: Verify Dex

```bash
kubectl get pods -n auth
kubectl get ingress -n auth
```

Wait for certificate to be issued (~2 minutes):

```bash
kubectl get certificate -n auth
```

---

## Harbor (Container Registry)

### Step 19: Create Harbor Values File

Edit `harbor-values.yaml` (see template file in this directory) with your configuration.

### Step 20: Install Harbor

```bash
helm repo add harbor https://helm.goharbor.io
helm repo update

helm upgrade --install harbor harbor/harbor \
  --namespace harbor \
  --create-namespace \
  -f harbor-values.yaml
```

### Step 21: Configure Harbor OIDC (Manual Step)

After Harbor pods are running:

1. Navigate to `https://harbor.<MASTER_PUBLIC_IP>.nip.io`
2. Login as `admin` (password from values file)
3. Go to **Administration → Configuration → Authentication**
4. Set **Auth Mode**: `OIDC`
5. Set **OIDC Endpoint**: `https://auth.<MASTER_PUBLIC_IP>.nip.io`
6. Set **OIDC Client ID**: `harbor-client`
7. Set **OIDC Client Secret**: `harbor-secret-key`
8. Set **OIDC Scope**: `openid,profile,email`
9. Set **Username Claim**: `email`
10. Uncheck **Verify Certificate** (for testing with self-signed certs)
11. Click **Test OIDC Server** to verify
12. Click **Save**

---

## ArgoCD (GitOps)

### Step 22: Install ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### Step 23: Create ArgoCD Ingress

Apply `argocd-ingress.yaml` (see template file in this directory):

```bash
kubectl apply -f argocd-ingress.yaml
```

### Step 24: Configure ArgoCD OIDC

Edit ArgoCD ConfigMap:

```bash
kubectl edit configmap argocd-cm -n argocd
```

Add under `data:`:

```yaml
data:
  url: https://argocd.<MASTER_PUBLIC_IP>.nip.io
  oidc.config: |
    name: Dex
    issuer: https://auth.<MASTER_PUBLIC_IP>.nip.io
    clientID: argocd-client
    clientSecret: argocd-secret-key
    requestedScopes: ["openid", "profile", "email"]
```

### Step 25: Configure ArgoCD RBAC

Edit RBAC ConfigMap:

```bash
kubectl edit configmap argocd-rbac-cm -n argocd
```

Add under `data:`:

```yaml
data:
  policy.csv: |
    g, <YOUR_EMAIL@gmail.com>, role:admin
```

### Step 26: Restart ArgoCD Server

```bash
kubectl rollout restart deployment argocd-server -n argocd
```

### Step 27: Get Initial Admin Password (Optional)

If you need local admin access:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

---

## Verification

### Step 28: Verify All Services

Check all namespaces:

```bash
kubectl get pods -A
```

Check ingresses:

```bash
kubectl get ingress -A
```

Check certificates:

```bash
kubectl get certificates -A
```

### Step 29: Access Services

- **Dex**: `https://auth.<MASTER_PUBLIC_IP>.nip.io`
- **Harbor**: `https://harbor.<MASTER_PUBLIC_IP>.nip.io`
- **ArgoCD**: `https://argocd.<MASTER_PUBLIC_IP>.nip.io`

### Step 30: Test SSO Login

1. Navigate to ArgoCD UI
2. Click **"Log in via Dex"**
3. Click **"Log in with Google"**
4. Authorize with your Google account
5. Verify you have admin access

---

## Troubleshooting

### Certificate Issues

If certificates are stuck in "Pending":

```bash
# Restart cert-manager
kubectl scale deployment cert-manager -n cert-manager --replicas=0
kubectl scale deployment cert-manager -n cert-manager --replicas=1

# Delete failed certificates
kubectl delete certificate --all -A
kubectl delete orders --all -A
kubectl delete challenges --all -A
```

### Ingress Not Accessible

Check NGINX controller logs:

```bash
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

Verify firewall rules allow ports 80 and 443.

### Dex SSO Not Working

Check Dex logs:

```bash
kubectl logs -n auth -l app.kubernetes.io/name=dex
```

Verify Google OAuth redirect URI matches exactly.

---

## Next Steps

1. **Set up GitOps Repository**: Create a Git repository for ArgoCD applications
2. **Configure Image Push**: Set up Docker to push to Harbor registry
3. **Deploy Applications**: Create ArgoCD Application manifests
4. **Set up Monitoring**: Install Prometheus and Grafana
5. **Configure Backups**: Set up Velero for cluster backups

---

## Security Recommendations

- [ ] Change default Harbor admin password
- [ ] Restrict Harbor project access
- [ ] Enable Harbor vulnerability scanning
- [ ] Configure ArgoCD SSO with proper RBAC
- [ ] Set up network policies
- [ ] Enable audit logging
- [ ] Configure regular backups
- [ ] Review and harden all service configurations

---

## Maintenance

### Update Services

```bash
# Update Helm repositories
helm repo update

# Upgrade NGINX Ingress
helm upgrade ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx -f nginx-values.yaml

# Upgrade Cert-Manager
helm upgrade cert-manager jetstack/cert-manager -n cert-manager --set crds.enabled=true

# Upgrade Dex
helm upgrade dex dex/dex -n auth -f dex-values.yaml

# Upgrade Harbor
helm upgrade harbor harbor/harbor -n harbor -f harbor-values.yaml

# Upgrade ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### Backup Critical Data

```bash
# Export Harbor data
kubectl exec -n harbor deploy/harbor-database -- pg_dump -U postgres registry > harbor-backup.sql

# Export ArgoCD applications
kubectl get applications -n argocd -o yaml > argocd-apps-backup.yaml

# Export all secrets (encrypted)
kubectl get secrets -A -o yaml > secrets-backup.yaml
```
