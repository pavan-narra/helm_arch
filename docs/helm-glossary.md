# Helm Glossary

An A–Z reference of Helm terms and concepts.

---

| Term | Definition |
|---|---|
| **Artifact Hub** | Public platform to discover Helm charts (artifacthub.io) |
| **Chart** | A Helm package — a collection of templates, values, and metadata |
| **Chart.lock** | Dependency lock file — pins exact versions of sub-charts |
| **Chart.yaml** | Required metadata file describing the chart (name, version, etc.) |
| **CRD (Custom Resource Definition)** | Kubernetes extension placed in the `crds/` folder; installed before templates |
| **Dependency** | A sub-chart that a chart relies on; declared in `Chart.yaml` |
| **Global Values** | Values under the `global` key accessible to all sub-charts |
| **Helmfile** | Declarative spec for managing multiple Helm releases across environments |
| **Hook** | A special Kubernetes resource (Job/Pod) that runs at lifecycle events |
| **Hook Delete Policy** | Controls when a hook resource is cleaned up |
| **Hook Weight** | Integer controlling the execution order of hooks |
| **index.yaml** | Repository index file listing all chart versions and download URLs |
| **Library Chart** | A chart of `type: library` that provides named templates but no K8s resources |
| **Named Template** | A reusable template block defined with `define` and called with `include` |
| **NOTES.txt** | Template rendered and displayed to user after `helm install` |
| **OCI Registry** | Registry supporting the Open Container Initiative spec for storing charts |
| **Release** | A named instance of a chart deployed to a Kubernetes cluster |
| **Release Namespace** | The Kubernetes namespace where a release's resources live |
| **Repository** | A collection of packaged Helm charts accessible via HTTP or OCI |
| **Revision** | An integer incremented with each `helm install`, `upgrade`, or `rollback` |
| **Rollback** | Reverting a release to a previous revision |
| **Sprig** | A function library extending Go templates (string, math, date, crypto, etc.) |
| **Sub-chart** | A chart nested inside another chart's `charts/` directory |
| **Template** | A `.yaml` file inside `templates/` with Go template directives |
| **Tiller** | The server-side Helm v2 component; removed in Helm v3 |
| **Umbrella Chart** | A parent chart that groups multiple sub-charts (microservices) |
| **Values** | Configuration data merged from `values.yaml`, `-f` files, and `--set` flags |
| **values.schema.json** | JSON Schema file that validates user-provided values |
| **values.yaml** | Default configuration file for a chart |
