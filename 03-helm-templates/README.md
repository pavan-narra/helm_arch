# 03 — Helm Templates

> **Goal**: Master Helm's Go-based templating engine, understand built-in objects, Sprig functions, and write reusable named templates.

---

## Template Basics

Helm templates use **Go's `text/template`** package, extended with Sprig functions.

A template file is any `.yaml` file inside `templates/`. Files prefixed with `_` (like `_helpers.tpl`) are **not** sent to Kubernetes — they're helper partial templates.

### Value Interpolation

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-myapp
  labels:
    app: {{ .Values.image.repository }}
    version: {{ .Chart.AppVersion }}
```

---

## Built-in Objects

| Object | Description | Example |
|---|---|---|
| `.Release.Name` | Release name | `my-release` |
| `.Release.Namespace` | Target namespace | `default` |
| `.Release.IsInstall` | True on first install | `{{ if .Release.IsInstall }}` |
| `.Release.IsUpgrade` | True on upgrade | `{{ if .Release.IsUpgrade }}` |
| `.Chart.Name` | Chart name | `mychart` |
| `.Chart.Version` | Chart version | `0.1.0` |
| `.Chart.AppVersion` | App version | `1.21.0` |
| `.Values` | Merged values | `.Values.replicaCount` |
| `.Files` | Access non-template files | `.Files.Get "config.ini"` |
| `.Capabilities` | Cluster capabilities | `.Capabilities.KubeVersion` |

---

## Control Flow

```yaml
# if/else
{{ if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
...
{{ end }}

# with (scoped context)
{{- with .Values.resources }}
resources:
  limits:
    cpu: {{ .limits.cpu }}
    memory: {{ .limits.memory }}
{{- end }}

# range (loops)
{{- range .Values.env }}
- name: {{ .name }}
  value: {{ .value | quote }}
{{- end }}
```

---

## Whitespace Control

Use `-` to trim whitespace:

```yaml
{{- /* Trim preceding whitespace */ -}}
name: {{ .Release.Name -}}   {{/* Trim trailing whitespace */}}
```

---

## Sprig Functions

Helm includes the **Sprig** library (~70+ functions):

```yaml
# String manipulation
{{ .Values.name | upper }}              # MYAPP
{{ .Values.name | lower }}              # myapp
{{ .Values.name | title }}              # Myapp
{{ .Values.name | replace "-" "_" }}   # my_app
{{ .Values.name | trunc 63 }}          # truncate to 63 chars
{{ .Values.name | trimSuffix "-" }}

# Type conversion
{{ .Values.port | toString }}
{{ "true" | toBool }}
{{ .Values.number | int }}

# Defaults
{{ .Values.tag | default .Chart.AppVersion }}
{{ .Values.replicas | default 1 }}

# Encoding
{{ .Values.secret | b64enc }}
{{ .Values.encoded | b64dec }}

# Date
{{ now | date "2006-01-02" }}

# Numeric
{{ max 10 .Values.minReplicas }}
{{ min 100 .Values.maxReplicas }}
```

---

## Named Templates (_helpers.tpl)

Named templates allow you to **reuse template snippets** across multiple files.

```yaml
# templates/_helpers.tpl

{{/*
Expand the name of the chart.
*/}}
{{- define "mychart.name" -}}
{{- .Chart.Name | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Create a default fully qualified app name.
*/}}
{{- define "mychart.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "mychart.labels" -}}
helm.sh/chart: {{ include "mychart.chart" . }}
{{ include "mychart.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "mychart.selectorLabels" -}}
app.kubernetes.io/name: {{ include "mychart.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

**Using a named template:**

```yaml
metadata:
  name: {{ include "mychart.fullname" . }}
  labels:
    {{- include "mychart.labels" . | nindent 4 }}
```

---

## Template Debugging

```bash
# Render templates locally (no cluster needed)
helm template my-release ./mychart

# Render with custom values
helm template my-release ./mychart -f override-values.yaml

# Render a specific template
helm template my-release ./mychart -s templates/deployment.yaml

# Dry-run with debug output (requires cluster connection)
helm install my-release ./mychart --dry-run --debug

# Lint the chart
helm lint ./mychart
```

---

## NOTES.txt — Post-Install Instructions

```
{{/* templates/NOTES.txt */}}
1. Get the application URL by running:
{{- if .Values.ingress.enabled }}
  http{{ if $.Values.ingress.tls }}s{{ end }}://{{ .Values.ingress.hosts[0].host }}
{{- else if contains "NodePort" .Values.service.type }}
  export NODE_PORT=$(kubectl get --namespace {{ .Release.Namespace }} -o jsonpath="{.spec.ports[0].nodePort}" services {{ include "mychart.fullname" . }})
  export NODE_IP=$(kubectl get nodes --namespace {{ .Release.Namespace }} -o jsonpath="{.items[0].status.addresses[0].address}")
  echo http://$NODE_IP:$NODE_PORT
{{- else if contains "ClusterIP" .Values.service.type }}
  kubectl port-forward service/{{ include "mychart.fullname" . }} 8080:{{ .Values.service.port }}
  Then visit http://127.0.0.1:8080
{{- end }}
```

---

## Next Steps

➡️ Move to [04-helm-hooks](../04-helm-hooks/README.md) to learn about lifecycle hooks.
