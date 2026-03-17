# Examples

> Real-world Helm chart examples demonstrating best practices.

## Contents

| Example | Description |
|---|---|
| `nginx-chart/` | Simple single-service Nginx chart (great starter) |
| `fullstack-app/` | Umbrella chart with frontend + backend + redis sub-charts |
| `cronjob-chart/` | Chart deploying a Kubernetes CronJob |

---

## nginx-chart — Quick Start

```bash
# Create the chart
helm create nginx-chart
cd nginx-chart

# Dry run to inspect rendered manifests
helm template my-nginx . --set image.tag=1.25

# Install to cluster
helm install my-nginx . --namespace demo --create-namespace

# Check
helm status my-nginx -n demo
kubectl get pods -n demo

# Upgrade image tag
helm upgrade my-nginx . --set image.tag=1.26 -n demo

# Cleanup
helm uninstall my-nginx -n demo
kubectl delete namespace demo
```

---

## fullstack-app — Umbrella Chart Pattern

Structure:
```
fullstack-app/
├── Chart.yaml         # References frontend, backend, redis as deps
├── values.yaml        # Per-subchart values + global config
└── charts/
    ├── frontend/
    ├── backend/
    └── redis/         # From bitnami repo
```

```bash
# Add bitnami as a dependency source
helm dependency update ./fullstack-app

# Deploy entire stack
helm install mystack ./fullstack-app \
  --namespace production \
  --create-namespace \
  -f environments/production.yaml
```

---

## cronjob-chart Example

```yaml
# templates/cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: {{ include "cronjob-chart.fullname" . }}
spec:
  schedule: {{ .Values.schedule | quote }}
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: job
              image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
              command: {{ .Values.command }}
          restartPolicy: OnFailure
```

```yaml
# values.yaml
schedule: "0 2 * * *"    # 2 AM daily
image:
  repository: myapp/cleanup
  tag: latest
command: ["python", "cleanup.py"]
```
