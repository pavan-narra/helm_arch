# 05 — Helm Repositories

> **Goal**: Learn how to discover, add, manage, and publish Helm charts using HTTP repositories and OCI-based registries.

---

## Repository Types

| Type | Protocol | Example |
|---|---|---|
| Classic HTTP Repo | HTTPS with `index.yaml` | `https://charts.bitnami.com/bitnami` |
| OCI Registry | OCI (Docker protocol) | `oci://ghcr.io/org/charts` |
| Artifact Hub | Web UI + API | `https://artifacthub.io` |
| Local | Filesystem | `./mychart` |

---

## Classic HTTP Repositories

### Managing Repos

```bash
# Add a repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add jetstack https://charts.jetstack.io

# Update the local index (like apt-get update)
helm repo update

# List all added repos
helm repo list

# Remove a repo
helm repo remove bitnami

# Show available charts in a repo
helm search repo bitnami

# Show available versions of a specific chart
helm search repo bitnami/nginx --versions
```

### How It Works

```
1. helm repo add → Downloads index.yaml from the URL
2. index.yaml lists all chart versions and their tarballs
3. helm install → Downloads the .tgz, renders templates, applies to cluster
```

---

## OCI Registries (Modern Approach)

OCI (Open Container Initiative) registries store Helm charts as container image artifacts.

### Supported Registries

| Registry | Push | Pull |
|---|---|---|
| GitHub Container Registry (ghcr.io) | `helm push` | `helm pull oci://` |
| AWS ECR | `helm push` | `helm pull oci://` |
| Azure ACR | `helm push` | `helm pull oci://` |
| Google Artifact Registry | `helm push` | `helm pull oci://` |
| Docker Hub | `helm push` | `helm pull oci://` |

### Using OCI Registries

```bash
# Login to OCI registry
helm registry login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin <<< $GITHUB_TOKEN

# Push a chart to OCI registry
helm package ./mychart
helm push mychart-0.1.0.tgz oci://ghcr.io/YOUR_ORG/helm-charts

# Pull a chart from OCI registry
helm pull oci://ghcr.io/YOUR_ORG/helm-charts/mychart --version 0.1.0

# Install directly from OCI registry
helm install my-release oci://ghcr.io/YOUR_ORG/helm-charts/mychart --version 0.1.0

# Inspect an OCI chart
helm show chart oci://ghcr.io/YOUR_ORG/helm-charts/mychart
helm show values oci://ghcr.io/YOUR_ORG/helm-charts/mychart

# Logout
helm registry logout ghcr.io
```

---

## Hosting Your Own Repository

### Using GitHub Pages

1. Package your chart: `helm package ./mychart`
2. Generate an index file: `helm repo index . --url https://YOUR_ORG.github.io/helm-charts`
3. Push `index.yaml` and `*.tgz` files to the `gh-pages` branch
4. Others can then: `helm repo add myrepo https://YOUR_ORG.github.io/helm-charts`

### Using chart-releaser (CR) — Recommended for GitHub

```yaml
# .github/workflows/release.yml
name: Release Charts
on:
  push:
    branches:
      - main

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0

      - name: Configure Git
        run: |
          git config user.name "$GITHUB_ACTOR"
          git config user.email "$GITHUB_ACTOR@users.noreply.github.com"

      - name: Run chart-releaser
        uses: helm/chart-releaser-action@v1.5.0
        env:
          CR_TOKEN: "${{ secrets.GITHUB_TOKEN }}"
```

---

## Artifact Hub

[Artifact Hub](https://artifacthub.io) is the official public Helm chart discovery platform.

```bash
# Search Artifact Hub from CLI
helm search hub nginx
helm search hub prometheus --max-col-width 50

# Install from Artifact Hub (find the repo name on the website first)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack
```

---

## Popular Community Charts

| Chart | Repo | Description |
|---|---|---|
| `bitnami/nginx` | bitnami | NGINX web server |
| `bitnami/postgresql` | bitnami | PostgreSQL database |
| `bitnami/redis` | bitnami | Redis cache |
| `ingress-nginx/ingress-nginx` | ingress-nginx | NGINX Ingress Controller |
| `cert-manager/cert-manager` | jetstack | TLS certificate manager |
| `prometheus-community/kube-prometheus-stack` | prometheus-community | Full monitoring stack |
| `grafana/grafana` | grafana | Grafana dashboards |
| `argo/argo-cd` | argo | GitOps CD controller |

---

## Next Steps

➡️ Move to [06-helm-advanced](../06-helm-advanced/README.md) to learn advanced patterns.
