# 06 — Advanced Helm Patterns

> **Goal**: Master advanced Helm patterns including library charts, umbrella charts, global values, subcharts, and Helmfile.

---

## 1. Library Charts

A **library chart** provides reusable named templates but does NOT produce any Kubernetes manifests by itself. Set `type: library` in `Chart.yaml`.

```yaml
# Chart.yaml
apiVersion: v2
name: common-lib
description: Shared Helm template library
type: library              # ← Key difference
version: 1.0.0
```

```yaml
# templates/_deployment.tpl
{{- define "common.deployment" -}}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "common.fullname" . }}
  labels:
    {{- include "common.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "common.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "common.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.port }}
{{- end -}}
```

**Consuming the library:**

```yaml
# In an application chart's Chart.yaml:
dependencies:
  - name: common-lib
    version: "1.0.0"
    repository: "https://my-charts.example.com"
```

```yaml
# templates/deployment.yaml
{{ include "common.deployment" . }}
```

---

## 2. Umbrella / Parent Charts (Subcharts)

An **umbrella chart** is a parent chart that groups multiple sub-charts (microservices) together.

```
myapp-umbrella/
├── Chart.yaml
├── values.yaml
└── charts/
    ├── frontend-0.1.0.tgz
    ├── backend-0.1.0.tgz
    └── worker-0.1.0.tgz
```

```yaml
# Chart.yaml (umbrella)
apiVersion: v2
name: myapp-umbrella
description: Full stack application
type: application
version: 1.0.0
dependencies:
  - name: frontend
    version: "0.1.x"
    repository: "oci://ghcr.io/myorg/charts"
  - name: backend
    version: "0.1.x"
    repository: "oci://ghcr.io/myorg/charts"
  - name: worker
    version: "0.1.x"
    repository: "oci://ghcr.io/myorg/charts"
    condition: worker.enabled
```

```yaml
# values.yaml (umbrella — scoped by subchart name)
frontend:
  replicaCount: 2
  image:
    tag: "v1.2.0"

backend:
  replicaCount: 3
  image:
    tag: "v1.2.0"
  service:
    port: 8080

worker:
  enabled: true
  replicaCount: 1
```

---

## 3. Global Values

Values under the `global` key are accessible to ALL subcharts:

```yaml
# umbrella values.yaml
global:
  imageRegistry: my-registry.example.com
  imagePullSecrets:
    - name: regcred
  environment: production
  storageClass: fast-ssd

frontend:
  image:
    repository: frontend      # Used as: global.imageRegistry/frontend
```

Access in templates:
```yaml
image: "{{ .Values.global.imageRegistry }}/{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

---

## 4. Helmfile — Managing Multiple Releases

**Helmfile** is a declarative spec for deploying multiple Helm releases. Think of it as `docker-compose` for Helm.

```yaml
# helmfile.yaml
repositories:
  - name: bitnami
    url: https://charts.bitnami.com/bitnami
  - name: ingress-nginx
    url: https://kubernetes.github.io/ingress-nginx

environments:
  development:
    values:
      - environments/dev/values.yaml
  production:
    values:
      - environments/prod/values.yaml

releases:
  - name: nginx-ingress
    namespace: ingress-nginx
    chart: ingress-nginx/ingress-nginx
    version: "4.9.0"
    values:
      - controller:
          replicaCount: {{ if eq .Environment.Name "production" }}3{{ else }}1{{ end }}

  - name: backend
    namespace: myapp
    chart: ./charts/backend
    values:
      - environments/{{ .Environment.Name }}/backend-values.yaml
    needs:
      - ingress-nginx/nginx-ingress    # dependency ordering

  - name: frontend
    namespace: myapp
    chart: ./charts/frontend
    needs:
      - myapp/backend
```

```bash
# Helmfile commands
helmfile sync                         # Deploy all releases
helmfile diff                         # Show pending changes
helmfile apply                        # diff + sync
helmfile destroy                      # Uninstall all
helmfile -e production sync           # Deploy to production env
```

---

## 5. Helm Secrets Plugin

Manage encrypted secrets with SOPS or Vault:

```bash
# Install plugin
helm plugin install https://github.com/jkroepke/helm-secrets

# Encrypt a values file with GPG
helm secrets enc secrets.yaml

# Install with encrypted secrets
helm secrets install my-release ./mychart -f secrets.yaml
```

---

## 6. Post-Render with Kustomize

Apply Kustomize patches on top of Helm-rendered output:

```bash
helm install my-release ./mychart --post-renderer kustomize
```

---

## 7. Best Practices Summary

| Practice | Recommendation |
|---|---|
| Chart versioning | Use SemVer strictly; bump `version` on any change |
| Image tags | Never use `latest`; always pin to a specific tag |
| Resource names | Use `{{ include "chart.fullname" . }}` pattern |
| Resource limits | Always set CPU/memory requests AND limits |
| RBAC | Create minimal ServiceAccount, Role, RoleBinding |
| Secrets | Use external secrets (Vault, SOPS, External Secrets Operator) |
| Schema validation | Always provide `values.schema.json` |
| Tests | Write `helm test` jobs for smoke tests |
| Labels | Follow `app.kubernetes.io/*` label conventions |
| Documentation | Keep `values.yaml` comments thorough |

---

## Next Steps

✅ You've completed all core Helm topics! Explore the `examples/` folder for real-world chart examples.
