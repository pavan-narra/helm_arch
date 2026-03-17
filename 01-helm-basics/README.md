# 01 — Helm Basics

> **Goal**: Understand what Helm is, how to install it, and master the essential CLI commands.

---

## What is Helm?

Helm is a **package manager for Kubernetes**. It packages Kubernetes manifests into reusable units called **Charts** and tracks running installations as **Releases**.

Think of it like:
- `apt` for Debian/Ubuntu
- `brew` for macOS
- `pip` for Python

But for Kubernetes.

---

## Installation

### macOS
```bash
brew install helm
```

### Linux (Script)
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### Windows (winget)
```powershell
winget install Helm.Helm
```

### Verify
```bash
helm version
helm env   # Shows HELM_DATA_HOME, HELM_CACHE_HOME, etc.
```

---

## Core Concepts

| Term | Definition |
|---|---|
| **Chart** | A package of pre-configured Kubernetes resources |
| **Release** | A running instance of a Chart inside a cluster |
| **Revision** | Each upgrade/rollback creates a new revision number |
| **Values** | Configuration parameters that customize a Chart |
| **Repository** | A collection of Charts (HTTP or OCI) |
| **Namespace** | Kubernetes namespace where the release lives |

---

## Essential CLI Commands

```bash
# --- SEARCH & DISCOVER ---
helm search hub nginx           # Search Artifact Hub (public)
helm search repo nginx          # Search added repos

# --- REPO MANAGEMENT ---
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update                # Refresh local index
helm repo list
helm repo remove bitnami

# --- INSTALL & MANAGE ---
helm install my-release bitnami/nginx
helm install my-release ./mychart --namespace dev --create-namespace
helm install my-release ./mychart --values custom-values.yaml
helm install my-release ./mychart --set image.tag=1.21

# --- STATUS & INFO ---
helm list                       # List all releases
helm list --all-namespaces
helm status my-release
helm history my-release         # Show revision history
helm get values my-release      # Show user-supplied values
helm get manifest my-release    # Show rendered manifests

# --- UPGRADE & ROLLBACK ---
helm upgrade my-release bitnami/nginx --set replicaCount=2
helm upgrade --install my-release ./mychart   # Idempotent: install or upgrade
helm rollback my-release 1      # Roll back to revision 1

# --- UNINSTALL ---
helm uninstall my-release
helm uninstall my-release --keep-history  # Keep release record

# --- DEBUGGING ---
helm template ./mychart                    # Render manifests locally
helm install my-release ./mychart --dry-run --debug
helm lint ./mychart
```

---

## Helm Environment Variables

```bash
helm env
```

| Variable | Description |
|---|---|
| `HELM_DATA_HOME` | Where Helm stores data (plugins, repos) |
| `HELM_CACHE_HOME` | Local cache for downloaded charts |
| `HELM_CONFIG_HOME` | Helm configuration directory |
| `KUBECONFIG` | kubectl config file Helm uses |

---

## Key Differences: Helm v2 vs Helm v3

| Feature | Helm v2 | Helm v3 |
|---|---|---|
| Server component | Required **Tiller** in cluster | No Tiller — direct API access |
| Security | Tiller had full cluster access | Uses your kubeconfig RBAC |
| Release storage | ConfigMaps in `kube-system` | Secrets in release's namespace |
| Chart schema validation | Basic | Full `values.schema.json` support |
| Three-way merge | ❌ | ✅ |

---

## Next Steps

➡️ Move to [02-helm-charts](../02-helm-charts/README.md) to learn the chart structure.
