# 02 — Helm Charts

> **Goal**: Understand the anatomy of a Helm Chart, how to create one, and how to manage dependencies.

---

## Creating Your First Chart

```bash
helm create mychart
```

This scaffolds the following structure:

```
mychart/
├── Chart.yaml           # Chart metadata
├── values.yaml          # Default configuration values
├── charts/              # Dependency sub-charts
├── crds/                # Custom Resource Definitions
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── serviceaccount.yaml
    ├── hpa.yaml
    ├── _helpers.tpl     # Named template helpers
    ├── NOTES.txt        # Post-install message
    └── tests/
        └── test-connection.yaml
```

---

## Chart.yaml — Chart Metadata

This file is **required**. It describes the chart itself.

```yaml
apiVersion: v2                  # Always v2 for Helm 3
name: mychart                   # Chart name (must match directory name)
description: A sample Helm chart for learning
type: application               # 'application' or 'library'
version: 0.1.0                  # Chart version (SemVer)
appVersion: "1.21.0"           # The app version being packaged

# Optional: chart icon, keywords, maintainers
icon: https://example.com/icon.png
keywords:
  - nginx
  - webserver
maintainers:
  - name: Your Name
    email: you@example.com

# Optional: chart dependencies
dependencies:
  - name: redis
    version: "17.x.x"
    repository: https://charts.bitnami.com/bitnami
    condition: redis.enabled     # Only install if redis.enabled=true
```

---

## values.yaml — Default Values

```yaml
# Replica count
replicaCount: 1

# Container image
image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: ""                        # Defaults to Chart.appVersion if empty

# Service configuration
service:
  type: ClusterIP
  port: 80

# Ingress
ingress:
  enabled: false
  className: ""
  hosts:
    - host: chart-example.local
      paths:
        - path: /
          pathType: Prefix

# Resource limits
resources:
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 100m
    memory: 128Mi

# Autoscaling
autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 100
  targetCPUUtilizationPercentage: 80
```

---

## values.schema.json — Value Validation

You can validate values with a JSON Schema:

```json
{
  "$schema": "https://json-schema.org/draft-07/schema",
  "type": "object",
  "required": ["replicaCount"],
  "properties": {
    "replicaCount": {
      "type": "integer",
      "minimum": 1,
      "description": "Number of pod replicas"
    },
    "image": {
      "type": "object",
      "required": ["repository"],
      "properties": {
        "repository": { "type": "string" },
        "tag": { "type": "string" }
      }
    }
  }
}
```

---

## Managing Dependencies

```bash
# Add a dependency in Chart.yaml, then:
helm dependency update ./mychart    # Download deps into charts/
helm dependency list ./mychart      # List dependencies
helm dependency build ./mychart     # Rebuild from Chart.lock
```

The `Chart.lock` file pins exact versions, similar to `package-lock.json`.

---

## CRDs (Custom Resource Definitions)

- CRDs placed in `crds/` are installed **before** any templates
- They cannot be templated (no Go templating in CRD files)
- Use Helm hooks for more complex CRD lifecycle management

---

## Packaging and Linting

```bash
helm lint ./mychart              # Validate chart
helm package ./mychart           # Creates mychart-0.1.0.tgz
helm show chart ./mychart        # Show Chart.yaml info
helm show values ./mychart       # Show default values
helm show all ./mychart          # Show all info
```

---

## Next Steps

➡️ Move to [03-helm-templates](../03-helm-templates/README.md) to master the Go templating engine.
