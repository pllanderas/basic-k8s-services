# Infrastructure Alternatives Guide

This document explains alternative configurations for different deployment scenarios.

## Table of Contents

1. [DNS Alternatives](#dns-alternatives)
2. [Ingress Controller Alternatives](#ingress-controller-alternatives)
3. [High Availability Considerations](#high-availability-considerations)

---

## DNS Alternatives

### Option 1: Using nip.io (Default - Easiest)
**Configuration:** No changes needed - this is the default in the templates.

---

### Option 2: Real Domain with Wildcard DNS (Recommended for Production)
**Setup Steps:**

1. **Purchase a domain** (e.g., `example.com`)

2. **Configure DNS with wildcard A record:**
   ```
   Type: A
   Name: *.k8s
   Value: <MASTER_PUBLIC_IP>
   TTL: 300
   ```

3. **Update all configuration files** - Replace all instances of:
   ```
   <MASTER_PUBLIC_IP>.nip.io
   ```
   with:
   ```
   k8s.example.com
   ```

4. **Example replacements:**
   - Dex: `https://auth.k8s.example.com`
   - Harbor: `https://harbor.k8s.example.com`
   - ArgoCD: `https://argocd.k8s.example.com`

5. **Update cluster-issuer.yaml email** to match your domain administrator.

6. **Update Google OAuth redirect URI** in Google Console:
   ```
   https://auth.k8s.example.com/callback
   ```

**Quick sed replacement:**
```bash
# Replace in all YAML files
find . -name "*.yaml" -type f -exec sed -i \
  "s/<MASTER_PUBLIC_IP>.nip.io/k8s.example.com/g" {} +
```

---

### Option 3: Direct IP Access (No DNS)
**Setup Steps:**

1. **Remove Cert-Manager and ClusterIssuer**
   - Skip Steps 13-14 in the main README

2. **Option A: Self-Signed Certificates**

   Generate certificates for each service:
   ```bash
   # Create self-signed cert
   openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout tls.key -out tls.crt \
     -subj "/CN=<MASTER_PUBLIC_IP>"
   
   # Create Kubernetes secret
   kubectl create secret tls dex-tls \
     --cert=tls.crt --key=tls.key -n auth
   
   kubectl create secret tls harbor-tls \
     --cert=tls.crt --key=tls.key -n harbor
   
   kubectl create secret tls argocd-secret-tls \
     --cert=tls.crt --key=tls.key -n argocd
   ```

3. **Option B: HTTP Only (Not Recommended)**

   Modify all ingress files to remove TLS sections:
   
   **Example for argocd-ingress.yaml:**
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: argocd-server-ingress
     namespace: argocd
     annotations:
       nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
   spec:
     ingressClassName: nginx
     rules:
     - host: <MASTER_PUBLIC_IP>
       http:
         paths:
         - path: /argocd
           pathType: Prefix
           backend:
             service:
               name: argocd-server
               port:
                 number: 443
     - host: <MASTER_PUBLIC_IP>
       http:
         paths:
         - path: /harbor
           pathType: Prefix
           backend:
             service:
               name: harbor
               port:
                 number: 443
   ```

   **Note:** You'll need path-based routing instead of host-based, which requires additional configuration for each service.

4. **OAuth Limitation:**
   - Google OAuth and most OAuth providers **require HTTPS with valid certificates**
   - You'll need to use basic authentication or skip SSO integration

---

## Ingress Controller Alternatives

### Option 1: NGINX Ingress Controller (Default)
**Installation:** Already covered in main README (Steps 10-12).

---

### Option 2: HAProxy Ingress Controller
**Setup Steps:**

1. **Remove NGINX Ingress** (if already installed):
   ```bash
   helm uninstall ingress-nginx -n ingress-nginx
   ```

2. **Create HAProxy values file** (`haproxy-values.yaml`):
   ```yaml
   controller:
     kind: DaemonSet
     hostNetwork: true
     service:
       type: ClusterIP
     nodeSelector:
       kubernetes.io/hostname: "<MASTER_HOSTNAME>"
     config:
       ssl-redirect: "true"
       use-forwarded-headers: "true"
   ```

3. **Install HAProxy Ingress**:
   ```bash
   helm repo add haproxy-ingress https://haproxy-ingress.github.io/charts
   helm repo update
   
   helm upgrade --install haproxy-ingress haproxy-ingress/haproxy-ingress \
     --namespace ingress-haproxy \
     --create-namespace \
     -f haproxy-values.yaml
   ```

4. **Update all Ingress resources** - Change `ingressClassName`:
   ```yaml
   spec:
     ingressClassName: haproxy  # Changed from 'nginx'
   ```

5. **Update annotations** in all ingress files:

   **Remove NGINX-specific annotations:**
   ```yaml
   nginx.ingress.kubernetes.io/proxy-body-size: "0"
   nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
   ```

   **Add HAProxy-specific annotations:**
   ```yaml
   haproxy.org/request-set-header: "X-Forwarded-Proto https"
   haproxy.org/timeout-tunnel: "3600s"
   haproxy.org/ssl-redirect: "true"
   ```

6. **Example HAProxy Ingress for ArgoCD:**
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: argocd-server-ingress
     namespace: argocd
     annotations:
       cert-manager.io/cluster-issuer: letsencrypt-prod
       haproxy.org/ssl-redirect: "true"
       haproxy.org/backend-protocol: "h1-ssl"
   spec:
     ingressClassName: haproxy
     tls:
     - hosts:
       - argocd.<MASTER_PUBLIC_IP>.nip.io
       secretName: argocd-secret-tls
     rules:
     - host: argocd.<MASTER_PUBLIC_IP>.nip.io
       http:
         paths:
         - path: /
           pathType: Prefix
           backend:
             service:
               name: argocd-server
               port:
                 number: 443
   ```

7. **Verify HAProxy installation:**
   ```bash
   kubectl get pods -n ingress-haproxy
   kubectl get ingressclass
   ```

**Common HAProxy Annotations:**
- `haproxy.org/ssl-redirect: "true"` - Redirect HTTP to HTTPS
- `haproxy.org/backend-protocol: "h1-ssl"` - Backend uses HTTPS
- `haproxy.org/timeout-tunnel: "3600s"` - WebSocket timeout
- `haproxy.org/whitelist: "10.0.0.0/8"` - IP whitelist
- `haproxy.org/rate-limit: "100"` - Rate limiting

---
## High Availability Considerations

### Multiple Master Nodes

For production HA setup:

### Multiple Worker Nodes

For Harbor and other stateful applications:

1. **Use shared storage** (remove nodeSelector):
   ```yaml
   persistence:
     enabled: true
     persistentVolumeClaim:
       registry:
         storageClass: "nfs-client"  # Or ceph-rbd, longhorn, etc.
         size: 20Gi
   ```

2. **Or use pod anti-affinity** for HA:
   ```yaml
   affinity:
     podAntiAffinity:
       requiredDuringSchedulingIgnoredDuringExecution:
       - labelSelector:
           matchExpressions:
           - key: app
             operator: In
             values:
             - harbor
         topologyKey: kubernetes.io/hostname
   ```

3. **Multiple replicas** for Harbor components:
   ```yaml
   portal:
     replicas: 2
   core:
     replicas: 2
   registry:
     replicas: 2
   ```