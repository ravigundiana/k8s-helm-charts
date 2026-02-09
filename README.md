# K3s GitOps Tooling (Argo CD + Octopus Deploy)

This folder contains Helm values for installing Argo CD and Octopus Deploy on a local K3s cluster using the `local-path` StorageClass.

## Prereqs
- `kubectl` configured for your K3s cluster
- `helm` installed

## Quick Start

### ✅ Argo CD (Already Deployed)

Access the Argo CD UI immediately:

**URL:** `http://192.168.31.13:30080`

**Login:**
```bash
Username: admin
Password: (run command below)
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

**Alternative (HTTPS):** `https://192.168.31.13:30443` (ignore SSL certificate warning)

### ✅ Octopus Deploy (Deployed)

**URL:** `http://192.168.31.13:30839` or HTTPS: `https://192.168.31.13:30746`

**Login Credentials:**
```bash
Username: admin
Password: (run command below)
kubectl -n octopus get secret octopus-adminpassword -o jsonpath='{.data.secret}' | base64 -d; echo
```

**Alternative - get both:**
```bash
kubectl -n octopus get secret octopus-adminusername -o jsonpath='{.data.secret}' | base64 -d; echo
kubectl -n octopus get secret octopus-adminpassword -o jsonpath='{.data.secret}' | base64 -d; echo
```

---

## Detailed Installation Instructions

### Argo CD (Helm)
Values: `argocd/values.yaml`

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace \
  -f argocd/values.yaml
```

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

### Option 1: Temporary Port-forward

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Open `http://localhost:8080` and log in with `admin` + the password above.

### Option 2: Permanent NodePort Exposure (Recommended)

Access permanently (already configured):

**Argo CD:**
- **HTTP:** `http://192.168.31.13:30080`
- **HTTPS:** `https://192.168.31.13:30443` (ignore cert warning)

Login with `admin` + password from:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

### Octopus Deploy (Helm - Official Chart)
Values: `octopus/values.yaml`

✅ **Deployed!** Using official chart from: https://github.com/OctopusDeploy/helm-charts

**Current Status:**
- Helm Release: `octopus` (namespace: `octopus`)
- Pods: Initializing (may take 2-5 minutes)
- HTTP Port: 30839
- HTTPS Port: 30746

**Installation Command (for reference):**
```bash
# Clone official Octopus Deploy Helm charts
git clone https://github.com/OctopusDeploy/helm-charts.git

# Install release
helm install octopus ./helm-charts/charts/octopus-deploy \
  --namespace octopus \
  --create-namespace \
  -f octopus/values.yaml
```

**Access URLs:**
- HTTP: `http://192.168.31.13:30839`
- HTTPS: `https://192.168.31.13:30746` (ignore SSL warnings)

**Retrieve Auto-Generated Credentials:**
```bash
kubectl -n octopus get secret octopus-octopus-deploy -o jsonpath='{.data}' | jq .
```

**IMPORTANT:** Change credentials immediately after first login.

## Configuration & Storage

**Storage:** Both services use `local-path` StorageClass for local K3s clusters. Adjust PVC sizes in the values files if needed:
- [argocd/values.yaml](argocd/values.yaml) – Default: 8Gi (redis), 8Gi (repo-server), 4Gi (controller)
- [octopus/values.yaml](octopus/values.yaml) – Default: 20Gi (octopus), 20Gi (mssql)

**Custom Values:** To check chart parameters before installation:
```bash
helm show values argo/argo-cd | less
helm show values octopusdeploy/octopusdeploy | less
```

## Verify Persistence (Single-Node K3s)
Check that PVCs are bound:

```bash
kubectl -n argocd get pvc
kubectl -n octopus get pvc
```

Inspect the backing PV and its node path:

```bash
kubectl get pv
kubectl describe pv <pv-name>
```

For K3s `local-path`, data is stored on the node filesystem (commonly under `/var/lib/rancher/k3s/storage`). Confirm the exact path via the PV `spec.local.path`.

## Troubleshooting PVCs
If PVCs stay in `Pending`, check:
- The StorageClass exists:

```bash
kubectl get storageclass
```

- The PVC events for errors:

```bash
kubectl -n argocd describe pvc
kubectl -n octopus describe pvc
```

- That your values reference the correct StorageClass name (`local-path` by default).

## Troubleshooting Helm Installation Conflicts

### "unable to continue with install: CustomResourceDefinition/ClusterRole exists and cannot be imported"

This error occurs when Argo CD (or Octopus) resources exist from a previous installation that lack proper Helm ownership metadata. Helm 3 requires specific labels and annotations to adopt existing resources.

**Error example:**
```
Error: INSTALLATION FAILED: Unable to continue with install: CustomResourceDefinition 
"applications.argoproj.io" in namespace "" exists and cannot be imported into the 
current release: invalid ownership metadata; label validation error: missing key 
"app.kubernetes.io/managed-by": must be set to "Helm"
```

**Resolution (clean slate approach):**

1. Delete the namespace (cascades to all namespaced resources):
```bash
kubectl delete namespace argocd --ignore-not-found
sleep 2
```

2. Delete cluster-scoped resources (CRDs, ClusterRoles, ClusterRoleBindings):
```bash
# Delete CRDs and related cluster resources
kubectl delete crd applications.argoproj.io applicationsets.argoproj.io appprojects.argoproj.io --ignore-not-found

# Delete ClusterRoles and ClusterRoleBindings
kubectl get clusterrole,clusterrolebinding -o name 2>/dev/null | grep argocd | xargs -r kubectl delete
```

3. Retry the Helm install:
```bash
helm install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace \
  -f argocd/values.yaml
```

**Note:** Only use this approach if you're certain there are no ArgoCD ApplicationSets or other resources in the cluster that should be preserved.

## Troubleshooting

### Octopus returns HTTP 401 (Unauthorized)

This is **normal**—Octopus is running but requires authentication.

**Login with these credentials:**
```bash
Username: admin
Password: (retrieve with)
kubectl -n octopus get secret octopus-adminpassword -o jsonpath='{.data.secret}' | base64 -d; echo
```

### Pods stuck in "ContainerCreating"

This is normal during initial deployment. SQL Server and Octopus Docker images are large (2-3GB). 

**To force a fresh restart:**
```bash
kubectl delete pod octopus-octopus-deploy-0 -n octopus
```

StatefulSet will recreate it with a fresh image pull.

**Monitor progress:**
```bash
kubectl get pods -n octopus -w
kubectl logs -n octopus octopus-octopus-deploy-0 -f
```

### Octopus pods keep restarting

Check logs for errors:
```bash
kubectl logs -n octopus octopus-octopus-deploy-0 -f
kubectl logs -n octopus mssql-0 -f
```

Check PVC status:
```bash
kubectl get pvc -n octopus
kubectl describe pvc -n octopus
```

### Cannot connect to Octopus UI

Ensure pods are `Running` and `Ready`:
```bash
kubectl get pods -n octopus
```

Try port-forward if NodePort is not accessible:
```bash
kubectl -n octopus port-forward svc/octopus-octopus-deploy 8080:80
```

Then access at `http://localhost:8080`
