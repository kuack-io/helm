# Kuack Helm Chart

Helm chart deploying `kuack-node` and `kuack-agent` to Kubernetes (published to `oci://ghcr.io/kuack-io/charts/kuack`).

## Architecture and Key Paths

- `Chart.yaml`, `chart_schema.yaml` - Chart metadata and values schema.
- `values.yaml` - Default configuration for `auth.token`, `node`, and `agent` (images, ports, RBAC, NetworkPolicies, probes, security contexts, ingress, `cleanupOnUninstall`).
- `templates/` - Kubernetes manifests for Deployments, Services, ConfigMaps, Secrets, ServiceAccounts, RBAC, Ingress, NetworkPolicies, PDBs, and the uninstall cleanup hook.
- `ct.yaml`, `lintconf.yaml`, `.checkovignore.yaml`, `.trivyignore.yaml` - Chart testing and security scan configurations.

## Cross-Repo Contracts

- `node` defaults: public HTTP port `8080`, internal kubelet HTTPS port `10250`, read-only root filesystem with `/tmp` `emptyDir`, virtual node name `kuack-node`, and optional taint disabling (`node.config.disableTaint`).
- `auth.token.value` defaults to `kuack-demo-token` for dev/demos; recommend `auth.token.existingSecret` for real deployments.
- `node.cleanupOnUninstall` creates a `pre-delete` hook Job to stop the Deployment and delete the virtual `Node` object before Helm removes RBAC.
- Changes to env vars, flags, ports, or default image tags must match `../node` and `../agent`, and affect `../devspace` and `../e2e`.
- `../registry` and Redis are not yet templated in this chart.

## Development and Verification

- `make check` - Runs `validate` (`kubeconform`), `lint` (`ct lint`), `template`, `trivy`, and `checkov`.
- `make dry-run` - Runs `helm install --dry-run --debug`.
- Commits follow Conventional Commits (`commitlint` and `gitleaks` via `.pre-commit-config.yaml`).

## Kuack Ecosystem

| Repo | Role | Local Hint |
| --- | --- | --- |
| [kuack](https://github.com/kuack-io/kuack) | Umbrella home repo and quickstart | `../kuack` |
| [node](https://github.com/kuack-io/node) | Virtual Kubelet provider (Go) | `../node` |
| [agent](https://github.com/kuack-io/agent) | Browser agent library and demo UI (TypeScript) | `../agent` |
| [registry](https://github.com/kuack-io/registry) | Standalone OCI-to-WASM registry gateway (Go, Redis) | `../registry` |
| [helm](https://github.com/kuack-io/helm) | Helm chart deploying `kuack-node` and `kuack-agent` (this repo) | `.` |
| [checker](https://github.com/kuack-io/checker) | Dual-target example WASM workload (Rust) | `../checker` |
| [c2w-examples](https://github.com/kuack-io/c2w-examples) | Multi-arch `container2wasm` example images | `../c2w-examples` |
| [devspace](https://github.com/kuack-io/devspace) | Local DevSpace + Minikube dev environment | `../devspace` |
| [e2e](https://github.com/kuack-io/e2e) | Playwright + Cucumber BDD e2e test suite | `../e2e` |
| [docs](https://github.com/kuack-io/docs) | Docs-as-code source of truth (`public/`) | `../docs` |
| [.github](https://github.com/kuack-io/.github) | GitHub organization profile (`profile/README.md`) | `../.github` |
