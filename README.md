# ⚓ Helm Architecture & Learning Project

> A structured, hands-on guide to understanding **Helm** — the Kubernetes Package Manager.
> This project covers Helm fundamentals, chart anatomy, templating engine, hooks, repositories, and advanced patterns, all illustrated with architecture diagrams.

---

## 📖 Table of Contents

- [What is Helm?](#what-is-helm)
- [Architecture Overview](#architecture-overview)
- [Helm Workflow](#helm-workflow)
- [Chart Structure](#chart-structure)
- [Helm Release Lifecycle](#helm-release-lifecycle)
- [Repository Architecture](#repository-architecture)
- [Templating Engine Flow](#templating-engine-flow)
- [Project Folder Structure](#project-folder-structure)
- [Getting Started](#getting-started)

---

## What is Helm?

**Helm** is the de-facto package manager for Kubernetes. It allows you to define, install, version, upgrade, and roll back complex Kubernetes applications using reusable packages called **Charts**.

| Concept | Analogy |
|---|---|
| Chart | Like an `apt` or `brew` package |
| Release | A running instance of a Chart |
| Repository | Like a package registry (e.g., npm, PyPI) |
| Values | Configuration injected at install/upgrade time |
| Templates | Go-templated Kubernetes manifests |

---

## Architecture Overview

The high-level view of how Helm v3 interacts with Kubernetes:

```mermaid
graph TB
    subgraph Developer["👨‍💻 Developer / CI-CD Pipeline"]
        CLI["⚙️ Helm CLI<br/>(helm install, upgrade, rollback)"]
    end

    subgraph HelmInternals["🔧 Helm Internals"]
        direction TB
        Engine["🧩 Template Engine<br/>(Go Templates)"]
        Resolver["📦 Dependency Resolver"]
        Renderer["📄 Manifest Renderer"]
        CLI --> Engine
        Engine --> Resolver
        Resolver --> Renderer
    end

    subgraph ChartSources["📚 Chart Sources"]
        LocalChart["📁 Local Chart"]
        RemoteRepo["🌐 Helm Repository<br/>(OCI / HTTP)"]
        OCI["🐳 OCI Registry<br/>(e.g. GHCR, ECR, ACR)"]
    end

    subgraph KubeCluster["☸️ Kubernetes Cluster"]
        direction TB
        APIServer["🔵 kube-apiserver"]
        Secrets["🔐 Secrets<br/>(Release State Store)"]
        Namespace["📦 Namespace Resources<br/>(Deployments, Services, ConfigMaps…)"]
        APIServer --> Secrets
        APIServer --> Namespace
    end

    Developer --> ChartSources
    ChartSources --> HelmInternals
    Renderer -->|kubectl-compatible YAML| APIServer
    APIServer -->|Stores release metadata| Secrets
```

> **Key insight (Helm v3):** There is no Tiller server. The Helm CLI communicates **directly** with the Kubernetes API server using your `kubeconfig` credentials. Release state is stored as Kubernetes Secrets in the target namespace.

---

## Helm Workflow

End-to-end flow from chart authoring to a running release:

```mermaid
flowchart LR
    A([🖊️ Author Chart]) --> B[helm create mychart]
    B --> C[Edit templates/ & values.yaml]
    C --> D{Lint & Test}
    D -- helm lint --> E{Pass?}
    E -- No --> C
    E -- Yes --> F[helm package mychart]
    F --> G[Push to Repo / OCI Registry]
    G --> H[helm repo add / helm pull]
    H --> I[helm install --namespace mynamespace]
    I --> J[(Release v1<br/>stored in Secret)]
    J --> K{Change Needed?}
    K -- helm upgrade --> L[(Release v2)]
    K -- helm rollback --> M[(Release v1 Restored)]
    L --> N[helm uninstall]
    M --> N
```

---

## Chart Structure

The anatomy of a Helm Chart directory:

```mermaid
graph TD
    Root["📁 mychart/"]
    Root --> ChartYaml["📄 Chart.yaml<br/><i>Chart metadata: name, version, appVersion</i>"]
    Root --> ValuesYaml["📄 values.yaml<br/><i>Default configuration values</i>"]
    Root --> ValuesLock["📄 Chart.lock<br/><i>Dependency lock file</i>"]
    Root --> Templates["📁 templates/<br/><i>Go-template Kubernetes manifests</i>"]
    Root --> Charts["📁 charts/<br/><i>Sub-chart dependencies</i>"]
    Root --> CRDs["📁 crds/<br/><i>Custom Resource Definitions (installed first)</i>"]
    Root --> Tests["📁 templates/tests/<br/><i>Helm test pods</i>"]

    Templates --> Deploy["📄 deployment.yaml"]
    Templates --> Svc["📄 service.yaml"]
    Templates --> Ing["📄 ingress.yaml"]
    Templates --> SA["📄 serviceaccount.yaml"]
    Templates --> Helpers["📄 _helpers.tpl<br/><i>Named template partials</i>"]
    Templates --> NOTES["📄 NOTES.txt<br/><i>Post-install instructions</i>"]
```

---

## Helm Release Lifecycle

State transitions of a Helm Release:

```mermaid
stateDiagram-v2
    [*] --> pending_install : helm install
    pending_install --> deployed : Install succeeds
    pending_install --> failed : Install fails

    deployed --> pending_upgrade : helm upgrade
    pending_upgrade --> deployed : Upgrade succeeds
    pending_upgrade --> failed : Upgrade fails

    deployed --> superseded : New revision deployed
    superseded --> deployed : helm rollback

    failed --> pending_upgrade : helm upgrade --force
    failed --> uninstalled : helm uninstall

    deployed --> uninstalled : helm uninstall
    uninstalled --> [*]
```

---

## Repository Architecture

How Helm Repositories and OCI Registries work:

```mermaid
graph LR
    subgraph PublicRepos["🌐 Public Repositories"]
        AH["artifact hub<br/>artifacthub.io"]
        BRepo["bitnami repo"]
        JRepo["jetstack repo"]
    end

    subgraph OCI["🐳 OCI Registries"]
        GHCR["GitHub Container Registry<br/>ghcr.io"]
        ECR["AWS ECR<br/>Public/Private"]
        ACR["Azure ACR"]
        GAR["Google Artifact Registry"]
    end

    subgraph LocalCache["💻 Local Cache (~/.cache/helm)"]
        Index["index.yaml<br/>(chart index)"]
        TarGz["*.tgz chart archives"]
    end

    Dev["👨‍💻 Developer"]
    Dev -->|helm repo add| PublicRepos
    Dev -->|helm pull oci://| OCI
    PublicRepos -->|Downloads index.yaml| LocalCache
    OCI -->|Downloads .tgz| LocalCache
    LocalCache -->|helm install| K8s["☸️ Kubernetes"]
```

---

## Templating Engine Flow

How Helm renders templates into Kubernetes manifests:

```mermaid
flowchart TD
    A["📄 values.yaml<br/>(default values)"] --> Merge
    B["📄 user-values.yaml<br/>(--values flag)"] --> Merge
    C["📝 --set key=val<br/>(CLI overrides)"] --> Merge
    Merge["🔀 Value Merge<br/>(CLI > --values > values.yaml)"] --> Engine

    D["📁 templates/*.yaml<br/>(Go templates)"] --> Engine
    E["📄 _helpers.tpl<br/>(named partials)"] --> Engine

    Engine["⚙️ Go Template Engine<br/>(Sprig functions available)"] --> Rendered

    subgraph Rendered["📄 Rendered Manifests (YAML)"]
        Dep["Deployment"]
        Svc["Service"]
        Ing["Ingress"]
        CM["ConfigMap"]
    end

    Rendered -->|kubectl apply| APIServer["☸️ kube-apiserver"]
```

---

## Project Folder Structure

```
helm_arch/
├── 📁 01-helm-basics/          # Core concepts: installation, CLI commands, kubeconfig
├── 📁 02-helm-charts/          # Chart anatomy, Chart.yaml, values.yaml, CRDs
├── 📁 03-helm-templates/       # Go templating, Sprig functions, _helpers.tpl
├── 📁 04-helm-hooks/           # Pre/post install, upgrade, rollback, delete hooks
├── 📁 05-helm-repositories/    # Repo management, OCI registries, Artifact Hub
├── 📁 06-helm-advanced/        # Library charts, subcharts, global values, Helmfile
├── 📁 docs/                    # Additional reference docs and cheat sheets
├── 📁 examples/                # Real-world chart examples (nginx, redis, full-stack)
└── 📄 README.md                # This file
```

| Folder | Topic | Key Commands |
|---|---|---|
| `01-helm-basics` | Installation & CLI | `helm version`, `helm help`, `helm env` |
| `02-helm-charts` | Chart Structure | `helm create`, `helm lint`, `helm package` |
| `03-helm-templates` | Templating Engine | `helm template`, `helm install --dry-run` |
| `04-helm-hooks` | Lifecycle Hooks | Hook annotations, weights, delete policies |
| `05-helm-repositories` | Repo & OCI | `helm repo add`, `helm pull oci://` |
| `06-helm-advanced` | Advanced Patterns | Library charts, Helmfile, umbrella charts |

---

## Getting Started

### Prerequisites

```bash
# Install Helm (v3.x recommended)
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Windows (winget)
winget install Helm.Helm
```

### Verify Installation

```bash
helm version
# version.BuildInfo{Version:"v3.x.x", ...}
```

### Quick First Chart

```bash
# Create a new chart
helm create my-first-chart

# Inspect the generated structure
ls my-first-chart/

# Dry-run to see rendered manifests
helm install my-release ./my-first-chart --dry-run --debug

# Install (requires a running cluster)
helm install my-release ./my-first-chart --namespace default

# Check status
helm status my-release

# Upgrade with new values
helm upgrade my-release ./my-first-chart --set replicaCount=3

# Rollback to previous revision
helm rollback my-release 1

# Uninstall
helm uninstall my-release
```

---

> 💡 **Pro Tip**: Use `helm template ./mychart | kubectl apply -f -` to understand what Helm actually sends to Kubernetes, without needing cluster access.

---

*Happy Helming! ⚓*
