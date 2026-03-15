# ⛵ Helm — The Kubernetes Package Manager

> Helm is the package manager for Kubernetes. It helps you define, install, and upgrade even the most complex Kubernetes applications using **Charts** — pre-configured packages of Kubernetes resources.

---

## 📚 Table of Contents

1. [What is Helm?](#what-is-helm)
2. [Key Concepts](#key-concepts)
3. [Installation](#installation)
4. [Repository Management](#repository-management)
5. [Chart Management](#chart-management)
6. [Installing & Managing Releases](#installing--managing-releases)
7. [Upgrading & Rolling Back](#upgrading--rolling-back)
8. [Inspecting Releases](#inspecting-releases)
9. [Uninstalling Releases](#uninstalling-releases)
10. [Chart Development](#chart-development)
11. [Templating & Debugging](#templating--debugging)
12. [Values & Overrides](#values--overrides)
13. [Namespaces](#namespaces)
14. [Helm Plugins](#helm-plugins)
15. [OCI Registry Support](#oci-registry-support)
16. [Helm Hooks](#helm-hooks)
17. [Common Flags Reference](#common-flags-reference)
18. [Environment Variables](#environment-variables)
19. [Best Practices](#best-practices)

---

## What is Helm?

Helm streamlines the deployment and management of Kubernetes applications by packaging all resource definitions (Deployments, Services, ConfigMaps, etc.) into a single unit called a **Chart**.

**Core Benefits:**
- Package complex apps as versioned, shareable Charts
- Manage releases with install, upgrade, rollback, and uninstall
- Templatize Kubernetes manifests with Go templating
- Share and reuse charts from public/private repositories

---

## Key Concepts

| Term | Description |
|------|-------------|
| **Chart** | A Helm package containing Kubernetes resource templates |
| **Release** | A deployed instance of a Chart in a cluster |
| **Repository** | A place where Charts are stored and shared |
| **Values** | Configuration inputs used to render Chart templates |
| **Revision** | A version of a release (increments on each upgrade) |
| **Namespace** | Kubernetes namespace where a release is deployed |

---

## Installation

### Linux (Script)
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### macOS (Homebrew)
```bash
brew install helm
```

### Windows (Chocolatey)
```bash
choco install kubernetes-helm
```

### Windows (Scoop)
```bash
scoop install helm
```

### Verify Installation
```bash
helm version
```

---

## Repository Management

Helm uses repositories to find and download Charts.

```bash
# Add a repository
helm repo add <name> <url>

# Examples
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx

# Update all repositories (fetch latest chart lists)
helm repo update

# List configured repositories
helm repo list

# Remove a repository
helm repo remove <name>

# Search for charts in added repos
helm search repo <keyword>

# Search for charts on Artifact Hub (public hub)
helm search hub <keyword>
```

---

## Chart Management

```bash
# Show available chart versions
helm search repo <chart> --versions

# Show chart metadata
helm show chart <chart>

# Show default values of a chart
helm show values <chart>

# Show all chart info (chart + values + README)
helm show all <chart>

# Pull (download) a chart archive locally
helm pull <chart>

# Pull and extract it
helm pull <chart> --untar

# Pull a specific version
helm pull <chart> --version <version>
```

---

## Installing & Managing Releases

```bash
# Basic install
helm install <release-name> <chart>

# Install from a local directory
helm install <release-name> ./my-chart

# Install from a local .tgz archive
helm install <release-name> ./my-chart-1.0.0.tgz

# Install with custom values file
helm install <release-name> <chart> -f values.yaml

# Install with multiple values files (right-most takes precedence)
helm install <release-name> <chart> -f base.yaml -f override.yaml

# Install with inline value overrides
helm install <release-name> <chart> --set key=value
helm install <release-name> <chart> --set key1=val1,key2=val2

# Install into a specific namespace
helm install <release-name> <chart> -n <namespace>

# Create the namespace if it doesn't exist
helm install <release-name> <chart> -n <namespace> --create-namespace

# Install or upgrade if already installed (upsert)
helm upgrade --install <release-name> <chart>

# Wait until all pods are ready before marking install as successful
helm install <release-name> <chart> --wait

# Set a timeout for the install
helm install <release-name> <chart> --timeout 10m0s

# Rollback automatically on failure
helm install <release-name> <chart> --atomic

# List all releases
helm list
helm ls

# List releases in all namespaces
helm list -A
helm list --all-namespaces

# List releases in a specific namespace
helm list -n <namespace>

# List all releases including failed/uninstalled
helm list --all

# Get the status of a release
helm status <release-name>

# Get release history (revisions)
helm history <release-name>
```

---

## Upgrading & Rolling Back

```bash
# Upgrade an existing release
helm upgrade <release-name> <chart>

# Upgrade with new values
helm upgrade <release-name> <chart> -f values.yaml
helm upgrade <release-name> <chart> --set key=value

# Reuse previously set values during upgrade
helm upgrade <release-name> <chart> --reuse-values

# Reset values to chart defaults during upgrade
helm upgrade <release-name> <chart> --reset-values

# Upgrade and install if not already installed
helm upgrade --install <release-name> <chart>

# Upgrade with atomic rollback on failure
helm upgrade <release-name> <chart> --atomic

# Upgrade and wait for resources to be ready
helm upgrade <release-name> <chart> --wait --timeout 5m

# Rollback to the previous revision
helm rollback <release-name>

# Rollback to a specific revision number
helm rollback <release-name> <revision>

# Rollback and wait for completion
helm rollback <release-name> --wait

# View release history to find revision numbers
helm history <release-name>
```

---

## Inspecting Releases

```bash
# Get all Kubernetes manifests for a deployed release
helm get manifest <release-name>

# Get the computed values for a release
helm get values <release-name>

# Get all values including chart defaults
helm get values <release-name> --all

# Get release notes
helm get notes <release-name>

# Get full release information (manifests + values + hooks)
helm get all <release-name>

# Get a specific revision's manifests
helm get manifest <release-name> --revision <revision>
```

---

## Uninstalling Releases

```bash
# Uninstall a release (removes all associated resources)
helm uninstall <release-name>

# Uninstall from a specific namespace
helm uninstall <release-name> -n <namespace>

# Keep release history after uninstall (allows rollback)
helm uninstall <release-name> --keep-history

# Dry run an uninstall
helm uninstall <release-name> --dry-run
```

---

## Chart Development

```bash
# Scaffold a new chart
helm create <chart-name>

# Chart directory structure:
# my-chart/
# ├── Chart.yaml          # Chart metadata
# ├── values.yaml         # Default values
# ├── charts/             # Chart dependencies
# └── templates/          # Kubernetes manifest templates
#     ├── deployment.yaml
#     ├── service.yaml
#     ├── _helpers.tpl    # Template helpers
#     └── NOTES.txt       # Post-install notes

# Lint a chart for errors
helm lint <chart>

# Lint with custom values
helm lint <chart> -f values.yaml

# Package a chart into a .tgz archive
helm package <chart>

# Package with a specific version
helm package <chart> --version 2.0.0

# Update chart dependencies
helm dependency update <chart>

# Build chart dependencies (use local cache)
helm dependency build <chart>

# List chart dependencies
helm dependency list <chart>
```

---

## Templating & Debugging

```bash
# Render templates locally without installing
helm template <release-name> <chart>

# Render with custom values
helm template <release-name> <chart> -f values.yaml
helm template <release-name> <chart> --set key=value

# Render a specific template file
helm template <release-name> <chart> -s templates/deployment.yaml

# Dry run (simulates install against live cluster for full validation)
helm install <release-name> <chart> --dry-run

# Dry run with server-side validation
helm install <release-name> <chart> --dry-run --dry-run=server

# Enable verbose debug output
helm install <release-name> <chart> --debug

# Generate a name automatically (no release name needed)
helm install <chart> --generate-name
```

---

## Values & Overrides

Helm values follow a priority order (highest wins):

```
--set flags  >  -f values files (rightmost)  >  chart's values.yaml
```

```bash
# Override a simple value
helm install myapp ./chart --set replicaCount=3

# Override a nested value
helm install myapp ./chart --set image.tag=1.2.3

# Override a list value
helm install myapp ./chart --set env[0].name=DEBUG,env[0].value=true

# Use string type explicitly
helm install myapp ./chart --set-string port=8080

# Load a value from a file (e.g., a secret)
helm install myapp ./chart --set-file sshKey=~/.ssh/id_rsa

# Load a JSON value
helm install myapp ./chart --set-json 'config={"key":"value"}'

# Multiple -f files (last one wins on conflicts)
helm install myapp ./chart -f base.yaml -f prod.yaml
```

---

## Namespaces

```bash
# Install into a namespace
helm install myapp ./chart -n production

# Create namespace if missing
helm install myapp ./chart -n production --create-namespace

# List releases in a namespace
helm list -n production

# Upgrade in a namespace
helm upgrade myapp ./chart -n production

# Uninstall from a namespace
helm uninstall myapp -n production

# List across all namespaces
helm list -A
```

---

## Helm Plugins

```bash
# List installed plugins
helm plugin list

# Install a plugin
helm plugin install <url>

# Popular plugins:
helm plugin install https://github.com/databus23/helm-diff     # Show diffs before upgrade
helm plugin install https://github.com/jkroepke/helm-secrets   # Manage encrypted secrets
helm plugin install https://github.com/chartmuseum/helm-push    # Push charts to ChartMuseum

# Update a plugin
helm plugin update <name>

# Uninstall a plugin
helm plugin uninstall <name>
```

---

## OCI Registry Support

Helm 3.8+ supports OCI-compliant container registries for storing and distributing charts.

```bash
# Log in to an OCI registry
helm registry login <registry-url> --username <user> --password <pass>

# Log out of a registry
helm registry logout <registry-url>

# Push a chart to an OCI registry
helm push my-chart-1.0.0.tgz oci://<registry-url>/<repo>

# Pull a chart from an OCI registry
helm pull oci://<registry-url>/<repo>/<chart> --version <version>

# Install directly from an OCI registry
helm install myapp oci://<registry-url>/<repo>/<chart> --version <version>

# Show chart info from OCI
helm show chart oci://<registry-url>/<repo>/<chart>
```

---

## Helm Hooks

Hooks allow you to run Kubernetes Jobs at specific lifecycle points in a release.

### Available Hook Annotations

```yaml
annotations:
  "helm.sh/hook": pre-install         # Before first install
  "helm.sh/hook": post-install        # After first install
  "helm.sh/hook": pre-upgrade         # Before upgrade
  "helm.sh/hook": post-upgrade        # After upgrade
  "helm.sh/hook": pre-rollback        # Before rollback
  "helm.sh/hook": post-rollback       # After rollback
  "helm.sh/hook": pre-delete          # Before uninstall
  "helm.sh/hook": post-delete         # After uninstall
  "helm.sh/hook": test                # When `helm test` is run
```

### Hook Weights & Deletion Policy

```yaml
annotations:
  "helm.sh/hook-weight": "5"                    # Execution order (lower = first)
  "helm.sh/hook-delete-policy": hook-succeeded  # Delete pod after success
  "helm.sh/hook-delete-policy": hook-failed     # Delete pod after failure
  "helm.sh/hook-delete-policy": before-hook-creation  # Delete before next run
```

### Running Tests

```bash
# Run tests defined in templates/tests/
helm test <release-name>

# Show test logs
helm test <release-name> --logs
```

---

## Common Flags Reference

| Flag | Description |
|------|-------------|
| `-n, --namespace <ns>` | Target Kubernetes namespace |
| `-f, --values <file>` | Specify a values YAML file |
| `--set <key=value>` | Override a value inline |
| `--set-string <key=value>` | Override a value as a string |
| `--set-file <key=filepath>` | Set a value from file content |
| `--set-json <key=json>` | Set a value using raw JSON |
| `--dry-run` | Simulate without applying to cluster |
| `--debug` | Verbose output for troubleshooting |
| `--atomic` | Roll back on failure automatically |
| `--wait` | Wait until all resources are ready |
| `--timeout <duration>` | Timeout for `--wait` (e.g., `5m0s`) |
| `--create-namespace` | Create namespace if it doesn't exist |
| `--generate-name` | Auto-generate the release name |
| `--reuse-values` | Reuse last release's values on upgrade |
| `--reset-values` | Reset to chart defaults on upgrade |
| `--version <ver>` | Specify a chart version |
| `--output, -o` | Output format: `table`, `json`, `yaml` |
| `--all-namespaces, -A` | Apply across all namespaces |
| `--revision <n>` | Target a specific release revision |
| `--keep-history` | Keep history on uninstall |
| `--force` | Force resource update via delete/recreate |

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `HELM_CACHE_HOME` | Cache directory for Helm |
| `HELM_CONFIG_HOME` | Config directory for Helm |
| `HELM_DATA_HOME` | Data directory for Helm |
| `HELM_DEBUG` | Enable verbose debug output (`true/false`) |
| `HELM_NAMESPACE` | Default namespace for Helm operations |
| `HELM_NO_PLUGINS` | Disable plugins (`true/false`) |
| `HELM_PLUGINS` | Path to the plugins directory |
| `HELM_REGISTRY_CONFIG` | Path to the registry config file |
| `HELM_REPOSITORY_CACHE` | Path to the repository cache |
| `HELM_REPOSITORY_CONFIG` | Path to the repositories.yaml file |
| `KUBECONFIG` | Path to the Kubernetes config file |

---

## Best Practices

1. **Always use `--dry-run` before upgrading** to preview changes without risk.
2. **Use `--atomic`** in CI/CD pipelines to auto-rollback on failures.
3. **Pin chart versions** with `--version` for reproducible deployments.
4. **Separate values files per environment** (e.g., `values-dev.yaml`, `values-prod.yaml`).
5. **Use `helm diff`** (plugin) to review diffs before applying upgrades.
6. **Store secrets securely** using `helm-secrets` plugin with SOPS or Vault.
7. **Use `helm lint`** during development to catch template errors early.
8. **Enable `--keep-history`** on uninstall if you may need to roll back.
9. **Use namespaces** to isolate releases across environments.
10. **Use OCI registries** for secure, versioned chart distribution in production.
11. **Run `helm test`** to validate a deployed release using built-in test hooks.
12. **Use `helm template`** to inspect rendered manifests without touching the cluster.

---

## Quick Reference Cheatsheet

```bash
# Add repo & install
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install my-nginx bitnami/nginx

# Inspect & debug
helm show values bitnami/nginx
helm template my-nginx bitnami/nginx --dry-run

# Upgrade with new values
helm upgrade my-nginx bitnami/nginx --set replicaCount=2 --atomic --wait

# Check what's deployed
helm list -A
helm status my-nginx
helm history my-nginx

# Rollback if needed
helm rollback my-nginx 1

# Clean up
helm uninstall my-nginx
```

---

## Useful Resources

- 📖 [Official Helm Documentation](https://helm.sh/docs/)
- 🔍 [Artifact Hub — Find Charts](https://artifacthub.io/)
- 💬 [Helm GitHub Repository](https://github.com/helm/helm)
- 🛠️ [Helm Plugins Directory](https://helm.sh/docs/community/related/)
- 📦 [Bitnami Charts](https://github.com/bitnami/charts)

---

*Generated for Helm v3.x — the current stable major version.*
