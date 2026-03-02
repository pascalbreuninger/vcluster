# vCluster Architecture

This document describes the high-level architecture of the vCluster codebase.

## Overview

**vCluster** creates fully functional virtual Kubernetes clusters that run inside namespaces of a host Kubernetes cluster. Each virtual cluster has its own API server, controller manager, and data store, while workloads are scheduled on the host cluster's nodes. This enables strong multi-tenancy at lower cost than running dedicated physical clusters.

The repository contains two main binaries:

| Binary | Source | Purpose |
|--------|--------|---------|
| `vcluster` | `cmd/vcluster/` | The control plane that runs inside each virtual cluster |
| `vclusterctl` | `cmd/vclusterctl/` | The user-facing CLI for managing virtual clusters |

---

## Repository Layout

```
vcluster/
├── cmd/                    # Entry points for both binaries
│   ├── vcluster/           # Virtual cluster control plane
│   └── vclusterctl/        # CLI tool
├── pkg/                    # All shared application packages
├── config/                 # Default configuration (values.yaml) and config struct
├── chart/                  # Helm chart used to deploy a virtual cluster
├── test/                   # End-to-end and integration tests
├── conformance/            # Kubernetes conformance test configurations
├── docs/                   # Documentation source
├── hack/                   # Development and CI helper scripts
├── vendor/                 # Vendored Go dependencies
├── Dockerfile              # Development image (includes debugger)
├── Dockerfile.release      # Production image (vcluster binary)
├── Dockerfile.cli.release  # Production image (vclusterctl binary)
├── devspace.yaml           # DevSpace config for local development
├── Justfile                # Build targets (just build-snapshot, etc.)
└── go.mod / go.sum         # Go module definition
```

---

## cmd/ — Binary Entry Points

### `cmd/vcluster/` — Control Plane

Starts and manages a single virtual cluster instance. Key sub-commands:

| Sub-command | Description |
|-------------|-------------|
| `start` | Bootstraps the virtual cluster (in-cluster or standalone mode) |
| `node/` | Node upgrade utilities |
| `snapshot/` | Create, restore, list, and delete snapshots |
| `debug/` | Inspect etcd state and object mappings |

The startup sequence (`cmd/vcluster/cmd/start.go`) is:

1. Parse the vCluster config (`config/`)
2. Initialize Kubernetes clients for both the host and virtual clusters
3. Acquire leader election (`pkg/leaderelection/`)
4. Start controller-runtime managers for host and virtual clusters (`pkg/setup/`)
5. Register all resource sync controllers (`pkg/controllers/`)
6. Start the virtual Kubernetes API proxy (`pkg/server/`)

### `cmd/vclusterctl/` — CLI

A Cobra-based CLI with subcommands covering the full lifecycle:

| Category | Commands |
|----------|----------|
| Core lifecycle | `create`, `delete`, `list`, `connect`, `pause`, `resume`, `upgrade` |
| Snapshots | `snapshot create/restore/delete/list` |
| Certificates | `certs rotate`, `certs check` |
| Tokens | `token create`, `token delete` |
| Platform | `platform create/delete/list/connect/sleep/wakeup/login/logout/share` |
| Registry | `registry push/pull/proxy` |

---

## pkg/ — Core Packages

### Synchronization — `pkg/syncer/` and `pkg/controllers/`

The heart of vCluster is **bidirectional resource synchronization** between the virtual cluster and the host cluster.

```
Virtual Cluster                        Host Cluster
─────────────────                      ─────────────────
  Pod (vns/mypod)   ──[ToHost]──►   Pod (host-ns/vcluster-vns-mypod)
  Node              ◄─[FromHost]──   Node (real host node)
```

**Syncer interfaces** (`pkg/syncer/types/`):
- `Syncer` — Bidirectional sync (virtual ↔ host)
- `ToHostSyncer` — Virtual → host only
- `FromHostSyncer` — Host → virtual only

**Resource controllers** (`pkg/controllers/resources/`) implement one of these interfaces for each Kubernetes resource type, including: Pods, Services, Secrets, ConfigMaps, Namespaces, Ingresses, PersistentVolumes, PersistentVolumeClaims, NetworkPolicies, StorageClasses, Nodes, ServiceAccounts, CSI resources, VolumeSnapshots, and Events (25+ total).

**Sync context** (`pkg/syncer/synccontext/`) carries per-reconcile state including bidirectional object caches and the translation registry.

**Translation** (`pkg/translate/`, `pkg/mappings/`): Every resource crossing the cluster boundary has its name and namespace translated. For example, a Pod `mypod` in virtual namespace `team-a` becomes `vcluster-team-a-mypod` in the host namespace `vcluster-host-ns`. The `mappings` package maintains the registry of these mappings.

**Patching** (`pkg/patcher/`): Objects are mutated during sync to fix cross-references (e.g., a Pod's service account token secret name is updated to reflect the translated secret name on the host side).

### Virtual API Server — `pkg/server/`

vCluster does not run a fully separate `kube-apiserver` process for every virtual cluster. Instead it runs a lightweight **HTTP reverse proxy** that:

1. Authenticates requests (`pkg/authentication/`)
2. Authorizes them (`pkg/authorization/`)
3. Applies admission webhooks when needed
4. Forwards the request to the underlying API store (embedded etcd or external DB)

This proxy is what gives users a standard `kubectl` experience while keeping resource footprint low.

### Configuration — `pkg/config/` and `config/`

The `config/` directory at the repository root contains:
- `values.yaml` — Default Helm values (embedded into the binary via `//go:embed`)
- `config.go` — The `Config` struct and parsing logic
- `legacy_helper.go` — Backwards-compatibility helpers

Top-level config sections:

| Section | Purpose |
|---------|---------|
| `sync.fromHost` | Which host resources to import into the virtual cluster (nodes, services, PVs, …) |
| `sync.toHost` | Which virtual resources to export to the host (pods, services, ingresses, …) |
| `controlPlane` | Deployment topology (replicas, distro, standalone mode, etc.) |
| `networking` | Pod/service CIDR, DNS domain, upstream DNS |
| `policies` | Pod Security Standards, resource quotas, network policies, limit ranges |
| `privateNodes` | Private-node mode: dedicated CNI/CSI with external nodes |
| `integrations` | cert-manager, external-secrets, KubeVirt |
| `plugins` | vCluster plugin declarations |
| `telemetry` | Usage tracking |

### Plugin System — `pkg/plugin/`

vCluster is extensible through plugins loaded at startup:

- **v1** (`pkg/plugin/v1/`) — Legacy plugin interface
- **v2** (`pkg/plugin/v2/`) — Current interface; supports custom resource syncers, HTTP hooks, and config schema extensions

Plugins run as sidecar processes and communicate over gRPC using HashiCorp's go-plugin library.

### Other Notable Packages

| Package | Purpose |
|---------|---------|
| `pkg/etcd/` | Embedded etcd client or external database (PostgreSQL/MySQL) adapter |
| `pkg/leaderelection/` | Leader election for high-availability multi-replica deployments |
| `pkg/setup/` | Orchestrates manager and controller initialization |
| `pkg/pro/` | Pro-only features (standalone mode, advanced plugins) |
| `pkg/snapshot/` | Snapshot and restore of virtual cluster state |
| `pkg/integrations/` | Third-party operator integrations |
| `pkg/platform/` | vCluster Platform (Loft) API client |
| `pkg/helm/` | Helm chart templating helpers used by the CLI |
| `pkg/telemetry/` | Anonymous usage reporting |
| `pkg/log/` | Structured logging helpers |
| `pkg/util/` | Miscellaneous utilities (translation helpers, OS utilities, etc.) |

---

## Helm Chart — `chart/`

The Helm chart is the primary deployment mechanism. It creates:

- **StatefulSet** — Runs the `vcluster` binary (one or more replicas for HA)
- **etcd StatefulSet** — Embedded etcd (can be replaced with an external database)
- **Services** — Expose the virtual Kubernetes API server
- **RBAC** — ClusterRole/RoleBinding granting the vCluster service account access to host cluster resources needed for syncing
- **ConfigMap/Secret** — vCluster config passed into the pod
- **NetworkPolicy** — Optional default network isolation
- **PodDisruptionBudget** — Optional availability guarantees for HA setups

Key files:

| File | Purpose |
|------|---------|
| `chart/values.yaml` | Default chart values (mirrors `config/values.yaml`) |
| `chart/values.schema.json` | JSON Schema for values validation |
| `chart/templates/statefulset.yaml` | Main vCluster pod definition |
| `chart/templates/etcd-*.yaml` | etcd StatefulSet and services |
| `chart/templates/_rbac.tpl` | Shared RBAC template helpers |
| `chart/templates/_plugin.tpl` | Plugin sidecar injection |

---

## Testing — `test/`

| Directory | Scope |
|-----------|-------|
| `test/e2e/` | Core end-to-end scenarios |
| `test/e2e_ha/` | High-availability (multi-replica) tests |
| `test/e2e_certs/` | Certificate rotation |
| `test/e2e_cli/` | CLI command tests |
| `test/e2e_isolation_mode/` | Namespace isolation |
| `test/e2e_node/` | Node management |
| `test/e2e_plugin/` | Plugin system |
| `test/e2e_pause_resume/` | Sleep / wake mode |
| `test/e2e_scheduler/` | Custom scheduler |
| `test/e2e_metrics_proxy/` | Metrics proxy |
| `test/e2e_rootless/` | Rootless container mode |
| `test/framework/` | Shared test helpers and fixtures |
| `conformance/` | Kubernetes API conformance configurations |

Tests use **Ginkgo v2** (BDD) and **Gomega** matchers, running against real Kind clusters.

Unit tests live alongside the source code they cover (`pkg/**/*_test.go`).

---

## Data Flow — Resource Sync

The following walks through what happens when a user creates a Pod inside a virtual cluster:

```
1. User runs: kubectl create pod mypod -n team-a
       │
       ▼
2. Request hits the virtual API proxy (pkg/server)
   – Authenticated and authorized
   – Stored in the virtual etcd
       │
       ▼
3. controller-runtime watch in VirtualManager fires
       │
       ▼
4. Pod syncer Reconcile() called (pkg/controllers/resources/pods)
       │
       ▼
5. Translate names:
   virtual:  team-a / mypod
   host:     vcluster-host-ns / vcluster-team-a-mypod
       │
       ▼
6. patcher.Patch() mutates the Pod spec
   (service account tokens, image pull secrets, node name, etc.)
       │
       ▼
7. Host Pod created via host Kubernetes API
       │
       ▼
8. Kubernetes schedules Pod on a host node
       │
       ▼
9. Host Pod status changes trigger reverse sync:
   host Pod status → virtual Pod status updated
```

---

## Deployment Architectures

vCluster supports several deployment topologies:

| Mode | Description |
|------|-------------|
| **Shared Nodes** | Virtual cluster pods run on the same nodes as other tenants. Highest density, lowest cost. |
| **Dedicated Nodes** | Host nodes are labeled and tainted so only a specific virtual cluster's workloads land on them. |
| **Private Nodes** (v0.27+) | Fully isolated CNI/CSI with external nodes joined directly to the virtual cluster. |
| **Standalone** (v0.29+) | No host cluster required; vCluster runs directly on bare metal or VMs. |
| **Auto Nodes** (v0.28+) | Karpenter-powered node autoscaling driven by the virtual cluster's pod scheduling needs. |

---

## Build & Development

```bash
# Build the vcluster control-plane binary
just build-snapshot

# Build the vclusterctl CLI binary
just build-cli-snapshot

# Build the Docker image
just docker-build

# Create a local Kind cluster for development
just create-kind

# Run tests
just test
```

For hot-reload development, [DevSpace](https://devspace.sh) is configured in `devspace.yaml`. It syncs local code into the running container and attaches a Delve debugger on port `2345`.

Goreleaser configurations (`.goreleaser.yaml`, `.goreleaser.head_images.yaml`) drive the multi-arch release builds and image publishing to container registries.
