# Helm CLI Cheat Sheet

> Quick reference for the most commonly used Helm commands.

---

## Installation

```bash
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Windows
winget install Helm.Helm

helm version
```

---

## Repositories

```bash
helm repo add <name> <url>
helm repo update
helm repo list
helm repo remove <name>
helm repo index <dir>             # Generate index.yaml for hosting
```

---

## Search

```bash
helm search hub <keyword>         # Search Artifact Hub
helm search repo <keyword>        # Search local repos
helm search repo bitnami/nginx --versions
```

---

## Install / Upgrade / Rollback

```bash
helm install <release> <chart>
helm install <release> <chart> --namespace <ns> --create-namespace
helm install <release> <chart> -f values.yaml
helm install <release> <chart> --set key=val
helm install <release> <chart> --dry-run --debug
helm upgrade <release> <chart>
helm upgrade --install <release> <chart>          # Idempotent
helm rollback <release> <revision>
helm uninstall <release>
helm uninstall <release> --keep-history
```

---

## Status & Info

```bash
helm list
helm list --all-namespaces
helm list --all                   # Including failed/pending
helm status <release>
helm history <release>
helm get values <release>
helm get values <release> --all   # Including computed values
helm get manifest <release>
helm get notes <release>
helm get hooks <release>
```

---

## Chart Development

```bash
helm create <chart>
helm lint <chart>
helm template <release> <chart>
helm template <release> <chart> -s templates/deployment.yaml
helm package <chart>
helm dependency update <chart>
helm dependency list <chart>
helm show chart <chart>
helm show values <chart>
helm show all <chart>
```

---

## OCI / Registry

```bash
helm registry login <host>
helm registry logout <host>
helm push <chart.tgz> oci://<registry>/<org>/<repo>
helm pull oci://<registry>/<org>/<repo>/<chart> --version <ver>
```

---

## Plugins

```bash
helm plugin list
helm plugin install <url>
helm plugin update <name>
helm plugin uninstall <name>
```

---

## Testing

```bash
helm test <release>
helm test <release> --logs
```

---

## Environment

```bash
helm env                          # Show all Helm env vars
export HELM_NAMESPACE=mynamespace # Set default namespace
export KUBECONFIG=/path/to/config # Override kubeconfig
```

---

## Useful Flags

| Flag | Description |
|---|---|
| `--namespace` / `-n` | Target Kubernetes namespace |
| `--create-namespace` | Create namespace if it doesn't exist |
| `--values` / `-f` | Path to values file (can use multiple) |
| `--set` | Override individual values (`key=value`) |
| `--set-string` | Force a value to be a string |
| `--set-file` | Set value from file content |
| `--dry-run` | Simulate install/upgrade without applying |
| `--debug` | Verbose output |
| `--wait` | Wait until all resources are ready |
| `--timeout` | Timeout for `--wait` (default 5m0s) |
| `--atomic` | Rollback on failure (implies `--wait`) |
| `--force` | Force resource updates |
| `--cleanup-on-fail` | Delete new resources on upgrade failure |
| `--version` | Specify chart version |
| `--output` / `-o` | Output format: table, json, yaml |
