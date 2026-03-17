# 04 — Helm Hooks

> **Goal**: Understand how Helm Hooks enable running jobs at specific lifecycle points — before/after installs, upgrades, rollbacks, and deletions.

---

## What Are Hooks?

Hooks are Kubernetes resources (typically Jobs or Pods) annotated to run at **specific points in the release lifecycle**. They let you:

- Run **database migrations** before deploying a new app version
- Send **Slack notifications** after a successful deployment
- Clean up resources **before uninstalling**
- Perform **smoke tests** after installation

---

## Hook Lifecycle Points

```
helm install    → pre-install  → [resources deployed] → post-install
helm upgrade    → pre-upgrade  → [resources updated]  → post-upgrade
helm rollback   → pre-rollback → [resources restored]  → post-rollback
helm uninstall  → pre-delete   → [resources deleted]   → post-delete
helm test       →                                        test
```

---

## Hook Annotation

Add this annotation to any Kubernetes resource to make it a hook:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "mychart.fullname" . }}-db-migrate
  annotations:
    "helm.sh/hook": pre-upgrade,pre-install    # When to run
    "helm.sh/hook-weight": "-5"                # Execution order (lower = first)
    "helm.sh/hook-delete-policy": hook-succeeded  # Cleanup policy
spec:
  template:
    spec:
      containers:
        - name: db-migrate
          image: myapp:{{ .Values.image.tag }}
          command: ["python", "manage.py", "migrate"]
      restartPolicy: Never
  backoffLimit: 0
```

---

## Hook Types

| Hook | When It Runs |
|---|---|
| `pre-install` | Before any resources are installed |
| `post-install` | After all resources are installed |
| `pre-upgrade` | Before any upgrade resources are applied |
| `post-upgrade` | After the upgrade completes |
| `pre-rollback` | Before a rollback is performed |
| `post-rollback` | After the rollback completes |
| `pre-delete` | Before any resources are deleted on uninstall |
| `post-delete` | After all resources are deleted |
| `test` | When `helm test` is executed |

---

## Hook Weights

Hooks within the same lifecycle event run in **weight order** (ascending). Resources with the same weight run in alphabetical order by resource kind and name.

```yaml
# Runs first (weight -10)
annotations:
  "helm.sh/hook": pre-install
  "helm.sh/hook-weight": "-10"

# Runs second (weight 0)
annotations:
  "helm.sh/hook": pre-install
  "helm.sh/hook-weight": "0"
```

---

## Hook Delete Policies

| Policy | Behavior |
|---|---|
| `before-hook-creation` | Delete previous hook resource before running new one *(default)* |
| `hook-succeeded` | Delete the hook resource after it succeeds |
| `hook-failed` | Delete the hook resource if it fails |

You can combine multiple policies:
```yaml
"helm.sh/hook-delete-policy": hook-succeeded,hook-failed
```

---

## Real-World Example: Database Migration

```yaml
# templates/hooks/pre-upgrade-migrate.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "mychart.fullname" . }}-migrate
  labels:
    {{- include "mychart.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    metadata:
      name: {{ include "mychart.fullname" . }}-migrate
    spec:
      restartPolicy: Never
      initContainers:
        - name: wait-for-db
          image: busybox
          command: ['sh', '-c', 'until nc -z {{ .Values.db.host }} {{ .Values.db.port }}; do echo Waiting...; sleep 2; done']
      containers:
        - name: migration
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          command: ["python", "manage.py", "migrate", "--noinput"]
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: {{ include "mychart.fullname" . }}-secrets
                  key: database-url
  backoffLimit: 3
```

---

## Test Hook Example

```yaml
# templates/tests/test-connection.yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "mychart.fullname" . }}-test-connection"
  labels:
    {{- include "mychart.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
spec:
  containers:
    - name: wget
      image: busybox
      command: ['wget']
      args: ['{{ include "mychart.fullname" . }}:{{ .Values.service.port }}']
  restartPolicy: Never
```

Run a test:
```bash
helm test my-release
```

---

## Next Steps

➡️ Move to [05-helm-repositories](../05-helm-repositories/README.md) to learn about chart repositories and OCI registries.
